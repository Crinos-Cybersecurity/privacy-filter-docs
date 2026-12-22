# API Reference

Local development base URL: `http://localhost:8000`  
All payloads and responses use JSON (`Content-Type: application/json`).

## Authentication and common rules

- **Required header on products:** `X-API-Key: <your-key>`
- **Public routes:** only `/v1/marketplace/azure/landing` and
  `/v1/marketplace/azure/webhook`.
- **Maximum `text` length:** 50,000 characters.
- **Opt-in audit:** `X-Enable-Audit-Log: true` records metadata only (endpoint,
  customer, count and detected types). The text itself is never stored.
- **Locale:** required in PII Detect, PII Redact, GDPR/LGPD Score and Sensitive Risk
  Classifier; it must be one of the 29 supported locales. It is not used by Content
  Moderation.

## 1. PII Detect

`POST /v1/pii/detect`

Finds occurrences of personal/sensitive data in the text.

**Request**

```json
{
  "text": "My email is ana@company.com",
  "locale": "en-US"
}
```

**Response `200`**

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

Each entity includes `entity_type`, the matched value, `start`/`end` offsets (end is
exclusive) and `confidence` between `0.0` and `1.0`.

## 2. PII Redact

`POST /v1/pii/redact`

Detects and anonymizes the entities found in the text.

**Request**

```json
{
  "text": "My email is ana@company.com",
  "locale": "en-US",
  "strategy": "MASK"
}
```

`strategy` is optional and accepts:

| Value | Effect |
| --- | --- |
| `MASK` (default) | Replaces each entity with `*` repeated to its original length |
| `TOKENIZE` | Replaces with a numbered token per type, e.g. `<EMAIL_1>` |
| `GENERALIZE` | Replaces with a type marker, e.g. `[EMAIL]` |

**Response `200`**

```json
{
  "redacted_text": "My email is ***************",
  "entities_found": 1,
  "entity_types": ["EMAIL"]
}
```

## 3. GDPR/LGPD Score

`POST /v1/gdpr_lgpd/score`

Generates a GDPR/LGPD compliance opinion about a text (privacy policy, form, contract,
etc.). The risk level is calculated **deterministically** from detected entities; the
LLM generates only `score`, `findings` and `recommendations`.

**Request**

```json
{
  "text": "Privacy policy text...",
  "locale": "en-US"
}
```

**Response `200`**

```json
{
  "score": 70,
  "risk_level": "MEDIUM",
  "findings": ["Email collected without an explicit purpose"],
  "recommendations": ["Add a specific-purpose clause"],
  "entities_found": 1
}
```

- `score`: integer between `0` and `100` (100 = fully compliant).
- `risk_level`: `LOW`, `MEDIUM`, `HIGH` or `CRITICAL`.
- `findings` and `recommendations`: up to 5 items each.
- Requires `DEEPSEEK_API_KEY` (primary) and optionally `ANTHROPIC_API_KEY` (backup), according to `LLM_PROVIDER` and `LLM_FALLBACK_PROVIDER`.

## 4. Sensitive Risk Classifier

`POST /v1/risk/classify`

Classifies the risk of a continuous stream snippet (chat, ticket, log) based on the
sensitive entities present.

**Request**

```json
{
  "text": "Patient reports an HIV diagnosis",
  "locale": "en-US"
}
```

**Response `200`**

```json
{
  "risk_level": "CRITICAL",
  "entities_found": 1,
  "entity_types": ["HEALTH_DATA"]
}
```

Classification is deterministic: the final level is the highest severity among the
detected types (`LOW` when no entity is found).

## 5. Content Moderation

`POST /v1/moderation/analyze`

Analyzes abusive/unlawful content via LLM. **Does not require `locale`** and detects
content regardless of the input language.

**Request**

```json
{
  "text": "text to analyze"
}
```

**Response `200`**

```json
{
  "flagged": true,
  "categories": ["HATE_SPEECH", "INSULT_PROFANITY"],
  "findings": [
    {
      "category": "HATE_SPEECH",
      "excerpt": "identified excerpt",
      "explanation": "brief explanation"
    }
  ]
}
```

- `flagged`: `true` when there is at least one finding.
- `categories`: sorted list of unique categories.
- `findings`: individual findings with `category`, optional `excerpt` and optional
  `explanation`.

Possible categories: `SUICIDE_SELF_HARM`, `HOMOPHOBIA`, `XENOPHOBIA`, `PEDOPHILIA`,
`RACISM`, `MISOGYNY`, `VIOLENCE_INCITEMENT`, `HATE_SPEECH`, `INSULT_PROFANITY`,
`SEXUAL_CONTENT`.

## 6. Azure Marketplace — landing

`GET /v1/marketplace/azure/landing?token=<x-ms-marketplace-token>`

**Public** route used as the Landing Page URL in Partner Center. It resolves the opaque
Azure token, maps `planId` to `PlanTier` (`FREE`, `BASIC`, `PROFESSIONAL`, `ENTERPRISE`), creates
or reuses the customer, issues the API key and activates the subscription.

**Response `200`**

```json
{
  "api_key": "service-issued-key",
  "plan": "PROFESSIONAL",
  "subscription_id": "azure-subscription"
}
```

Requires `REDIS_URL` and Azure credentials. An unmapped `planId` returns a domain error
(`UnsupportedPlanError`).

## 7. Azure Marketplace — webhook

`POST /v1/marketplace/azure/webhook`

**Public** route used as the Webhook URL in Partner Center. Receives the operation
notification, fetches the full details from Azure, updates the customer and acknowledges
processing.

**Request**

```json
{
  "id": "operation-id",
  "subscriptionId": "subscription-id"
}
```

**Response `204`** (no body)

Handled operations:

- `Subscribe` / `Reinstate` → customer `ACTIVE`
- `Suspend` → customer `SUSPENDED`
- `Unsubscribe` → customer `UNSUBSCRIBED`
- `ChangePlan` → updates `plan` according to the mapped `planId`
- `ChangeQuantity` → acknowledged and ignored (the product is not seat-licensed)

## Error codes

| Status | Meaning |
| --- | --- |
| `400` | Domain error (e.g. unknown subscription, unmapped planId) |
| `401` | Missing `X-API-Key` |
| `403` | Invalid API key or inactive/suspended customer |
| `422` | Invalid payload, empty text, text > 50,000 characters or invalid locale |
| `429` | Rate limit exceeded; `Retry-After` header gives the seconds to wait |
| `500` | Missing/invalid server configuration (e.g. API key or LLM key) |
| `502` | Unexpected AI provider error or upstream failure |
| `503` | AI provider unavailable, timeout or connection failure |

Error format:

```json
{
  "detail": "descriptive message"
}
```

## Rate limit

The limit is counted per API key in a fixed window:

- Static keys (`API_KEYS`): use `RATE_LIMIT_MAX_REQUESTS` /
  `RATE_LIMIT_WINDOW_SECONDS` (default 60 req / 60 s).
- Marketplace customers: use their plan limits:
  - `FREE`: 1 request/s and 100 requests/month
  - `BASIC`: 10 requests/s and 1,000 requests/month
  - `PROFESSIONAL`: 100 requests/s and 10,000 requests/month
  - `ENTERPRISE`: 1,000 requests/s and 100,000 requests/month

The per-second limit uses a fixed 1-second window. The monthly quota is counted per
calendar month (UTC); exceeding either limit returns `429` with `Retry-After`.

The counter uses Redis when `REDIS_URL` is configured; otherwise it stays in memory
(suitable for a single replica only).

## LLM (GDPR/LGPD Score and Content Moderation)

The provider order is configured by the admin via `LLM_PROVIDER` (default `deepseek`)
and `LLM_FALLBACK_PROVIDER` (default `anthropic`). When the primary provider is
unavailable, rate limited, misconfigured or returns an error, the request is retried
automatically on the backup provider. Calls use structured output and map errors to the
HTTP statuses above. No detection, redaction or risk result depends on an LLM.

Successful LLM responses are cached by a SHA-256 key derived from the text hash, locale
(when applicable), product, and provider/model identity. The cache TTL is controlled by
`RESPONSE_CACHE_TTL_SECONDS` (default 3600 seconds; `0` disables caching). Redis is used
when `REDIS_URL` is configured, otherwise an in-memory cache is used.
