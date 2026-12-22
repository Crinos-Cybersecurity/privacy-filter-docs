# Getting started

Privacy Filter is an HTTP API (FastAPI) that processes text in memory and returns
structured JSON. You do not need to install an agent, train a model or write detection
rules: configure the API key, start the service and make requests.

## Requirements

- Python 3.12+
- [uv](https://docs.astral.sh/uv/) (recommended dependency manager)
- Docker and Docker Compose (optional)
- Redis (optional for general use; **required** for marketplace onboarding)
- A DeepSeek key (primary) and optionally an Anthropic key (backup), only for GDPR/LGPD Score and Content Moderation

## 1. Configure the environment

Copy the example file and adjust the values:

```bash
cp .env.example .env
```

Main variables:

| Variable | Required? | Description |
| --- | --- | --- |
| `API_KEYS` | Yes | Comma-separated static API keys accepted via `X-API-Key` header |
| `ENVIRONMENT` | No | Logical environment (`development`, `production`, etc.) |
| `LOG_LEVEL` | No | Application log level (default `INFO`) |
| `RATE_LIMIT_MAX_REQUESTS` | No | Default global limit for static keys (default 60) |
| `RATE_LIMIT_WINDOW_SECONDS` | No | Global rate limit window in seconds (default 60) |
| `REDIS_URL` | No | Redis for shared rate limiting and marketplace customer registry |
| `LLM_PROVIDER` | No | Primary AI provider: `deepseek` (default) or `anthropic` |
| `LLM_FALLBACK_PROVIDER` | No | Backup AI provider (default `anthropic`); set empty to disable fallback |
| `ANTHROPIC_API_KEY` | If Anthropic is primary/backup | Key used by GDPR/LGPD Score and Content Moderation |
| `DEEPSEEK_API_KEY` | If DeepSeek is primary/backup | Key used by GDPR/LGPD Score and Content Moderation |
| `DEEPSEEK_MODEL` | No | DeepSeek model (default `deepseek-chat`) |
| `DEEPSEEK_API_BASE_URL` | No | DeepSeek OpenAI-compatible base URL (default `https://api.deepseek.com`) |
| `RESPONSE_CACHE_TTL_SECONDS` | No | LLM response cache TTL in seconds (default `3600`; `0` disables). Uses Redis when `REDIS_URL` is set, otherwise in-memory |
| `CORS_ALLOWED_ORIGINS` | No | Comma-separated allowed origins; empty closes CORS |
| `AZURE_TENANT_ID` | Azure Marketplace only | App Registration tenant |
| `AZURE_CLIENT_ID` | Azure Marketplace only | App Registration client ID |
| `AZURE_CLIENT_SECRET` | Azure Marketplace only | App Registration client secret |
| `AZURE_MARKETPLACE_API_BASE_URL` | No | Azure Marketplace API base URL |

Without `API_KEYS` (and without a marketplace customer registry in Redis), the API is
**fail-closed**: product endpoints return `500` explaining that no API key is configured.

## 2. Start the API locally

```bash
uv sync
uv run uvicorn src.interface.main:app --reload --port 8000
```

FastAPI interactive documentation is available at `http://localhost:8000/docs` and the
OpenAPI schema at `http://localhost:8000/openapi.json`.

## 3. Or use Docker

```bash
docker build -t privacy-filter .
docker run -p 8000:8000 -e API_KEYS=replace-with-a-strong-key privacy-filter
```

With Redis (shared rate limiting and marketplace):

```bash
API_KEYS=replace-with-a-strong-key docker compose up --build
```

## 4. Authentication

Every product endpoint requires the header:

```http
X-API-Key: your-api-key
```

The API accepts two key sources:

1. Static `API_KEYS` list from the environment (admin/dev use, always active).
2. Marketplace customer registry in Redis with `ACTIVE` status (issued during
   onboarding). A suspended or canceled customer loses access immediately.

## 5. First request — PII Detect

```bash
curl -X POST http://localhost:8000/v1/pii/detect \
  -H "Content-Type: application/json" \
  -H "X-API-Key: replace-with-a-strong-key" \
  -d '{"text": "My email is ana@company.com", "locale": "en-US"}'
```

Expected response (shortened):

```json
{
  "entities": [
    {
      "entity_type": "EMAIL",
      "value": "ana@company.com",
      "start": 12,
      "end": 27,
      "confidence": 0.95
    }
  ],
  "count": 1,
  "has_findings": true
}
```

The `locale` field is required and must be one of the 29 supported locales. A malformed
or unsupported locale returns `422`, never a response with reduced coverage.

## 6. Examples of the other products

### Redact PII

```bash
curl -X POST http://localhost:8000/v1/pii/redact \
  -H "Content-Type: application/json" \
  -H "X-API-Key: your-api-key" \
  -d '{"text": "My email is ana@company.com", "locale": "en-US", "strategy": "MASK"}'
```

Available strategies: `MASK` (replaces with `*`), `TOKENIZE` (e.g. `<EMAIL_1>`) and
`GENERALIZE` (e.g. `[EMAIL]`).

### Compliance score

```bash
curl -X POST http://localhost:8000/v1/gdpr_lgpd/score \
  -H "Content-Type: application/json" \
  -H "X-API-Key: your-api-key" \
  -d '{"text": "Privacy policy...", "locale": "en-US"}'
```

Requires `DEEPSEEK_API_KEY` for the primary provider and optionally `ANTHROPIC_API_KEY` for the backup provider.

### Risk classification

```bash
curl -X POST http://localhost:8000/v1/risk/classify \
  -H "Content-Type: application/json" \
  -H "X-API-Key: your-api-key" \
  -d '{"text": "Chat or ticket text", "locale": "en-US"}'
```

### Content moderation (any language)

```bash
curl -X POST http://localhost:8000/v1/moderation/analyze \
  -H "Content-Type: application/json" \
  -H "X-API-Key: your-api-key" \
  -d '{"text": "text in any language"}'
```

The moderation endpoint **does not require `locale`**: the LLM is instructed to classify
the content regardless of the input language.

## 7. Opt-in audit

The `X-Enable-Audit-Log: true` header enables audit logging for the request. Only
metadata is recorded (endpoint, customer, entity count and types); the original text is
never persisted or logged.

## 8. Common errors

| Status | When it occurs |
| --- | --- |
| `401` | Missing `X-API-Key` |
| `403` | Invalid API key or inactive/suspended subscription |
| `422` | Empty, missing or oversized (> 50,000 chars) text; invalid/unsupported locale |
| `429` | Rate limit exceeded (response includes `Retry-After`) |
| `500` | Missing/invalid server configuration (e.g. no API key, missing LLM key) |
| `502` | Unexpected AI provider error or upstream failure |
| `503` | AI provider unavailable, timeout or connection failure |

## Next steps

- [API reference](api-reference.md)
- [How it works and architecture](how-it-works.md)
- [Detection and moderation coverage](detection-coverage.md)
- [Plans, rate limits and marketplaces](plans.md)
- [FAQ](faq.md)
