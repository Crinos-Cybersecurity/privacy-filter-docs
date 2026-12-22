# Frequently asked questions

## What exactly does Privacy Filter do?

It exposes an API that analyzes text to locate personal/sensitive data, anonymize PII,
generate GDPR/LGPD compliance opinions, classify risk and moderate abusive content. All
PII products share the same detection engine.

## Do I need an LLM to use the API?

Not for PII Detect, PII Redact and Sensitive Risk Classifier — those are 100%
deterministic (regex + spaCy + lexicons). Only **GDPR/LGPD Score** and **Content
Moderation** use an LLM, with DeepSeek as the primary provider and Anthropic as the
backup, configured by the administrator.

## Which AI provider is used?

The administrator chooses via an environment variable:

```env
LLM_PROVIDER=deepseek          # primary (default)
LLM_FALLBACK_PROVIDER=anthropic  # backup used if primary fails
```

If the primary provider is unavailable, rate limited, misconfigured or returns an error,
the request automatically falls back to the backup provider. Set
`LLM_FALLBACK_PROVIDER=` to disable fallback. The corresponding keys
(`DEEPSEEK_API_KEY`, `ANTHROPIC_API_KEY`) must be configured. An invalid provider name
returns a structured `500`.

## Is text stored?

The input text is not persisted to disk or a database, and access logs do not record
payloads. Audit is opt-in (`X-Enable-Audit-Log: true`) and records metadata only (count
and detected types), never the content.

Successful LLM responses (GDPR/LGPD Score and Content Moderation) can be cached for a
configurable TTL. The cache key is a SHA-256 hash of the text hash, locale, product and
provider/model — no raw input text is stored in the key. Moderation findings cached in
the response may include text excerpts. Set `RESPONSE_CACHE_TTL_SECONDS=0` to disable
the response cache.

## Is text sent externally?

Only for the products that use an LLM: **GDPR/LGPD Score** and **Content Moderation**
send the text to the configured provider order (DeepSeek primary, Anthropic backup) to
generate the response. Detect, Redact and Risk Classifier process everything locally.

## Which languages are supported?

PII detection covers 29 locales across 6 languages (`pt`, `en`, `fr`, `es`, `de`, `it`).
PII endpoints require `locale` and reject any unsupported locale with `422`. Content
moderation is performed via LLM and identifies abusive content **regardless of the input
language** — that is why it does not require `locale`.

## Can I send text of any size?

No. The `text` field is limited to 50,000 characters. Empty or oversized texts return
`422`.

## What is the compliance score?

It is an AI-generated opinion on the text's adherence to GDPR/LGPD: an integer from 0 to
100, up to 5 `findings` and up to 5 practical recommendations. The `risk_level`, however,
is always calculated deterministically from the detected entities.

## How does rate limiting work?

Per API key. Marketplace customers use their plan limits: `FREE` 1 req/s and 100
req/month; `BASIC` 10 req/s and 1,000 req/month; `PROFESSIONAL` 100 req/s and 10,000
req/month; `ENTERPRISE` 1,000 req/s and 100,000 req/month. The per-second window is
fixed at 1 second and the monthly quota resets at the beginning of each calendar month
(UTC). Static keys use `RATE_LIMIT_MAX_REQUESTS` / `RATE_LIMIT_WINDOW_SECONDS`. When
either limit is exceeded, the response is `429` with `Retry-After`. See
[plans.md](plans.md).

## Do I need Redis?

For normal product endpoint usage, no: without `REDIS_URL`, rate limiting uses an
in-memory counter (single replica). Redis is **required** for the marketplace onboarding
flow and recommended for multiple replicas.

## How does authentication work?

Every product request requires `X-API-Key`. The key can be in the static `API_KEYS` list
or belong to an active customer stored in Redis. The API is fail-closed: with no source
configured it returns `500`; a missing key returns `401`; an invalid key or inactive
customer returns `403`.

## Which marketplaces are supported?

Azure is implemented end to end. `AWS`, `GCP` and `RapidAPI` exist in the `Marketplace`
domain and plans, but onboarding integrations are still pending. See [plans.md](plans.md).

## Does Privacy Filter replace a legal team or DPO?

No. It automates technical triage, anonymization and the generation of opinions and
recommendations, but legal and business decisions remain with your team.

## Where can I find the endpoint reference?

In [api-reference.md](api-reference.md). With the API running, FastAPI interactive
documentation is also available at `/docs` and the OpenAPI schema at `/openapi.json`.

## How do I report a vulnerability?

See [SECURITY.md](../SECURITY.md). Do not open a public issue for security problems.
