# How it works and architecture

Privacy Filter is a FastAPI application organized with clean architecture: the domain
does not depend on frameworks, HTTP or external SDKs; use cases orchestrate business
rules; infrastructure implements ports; the HTTP interface only translates schemas.

```
HTTP request
  → FastAPI router (validates Pydantic schema, requires API key and rate limit)
  → use case (orchestrates business rules with application DTOs)
  → port (Protocol) implemented by infrastructure
  → domain (pure entities and value objects)
  → structured JSON response
```

## Layers

| Layer | Responsibility |
| --- | --- |
| `domain/` | Entities (`SensitiveEntity`, `DetectionResult`, `ComplianceReport`, `Customer`, `ContentModerationResult`) and value objects (`EntityType`, `RiskLevel`, `Locale`, `PlanTier`, `ContentCategory`) |
| `application/` | Product and marketplace use cases, DTOs and ports (`EntityDetectorPort`, `AnonymizerPort`, `LlmGatewayPort`, `CustomerRepositoryPort`, `RateLimiterPort`) |
| `infrastructure/` | Regex/spaCy detectors, anonymizer, Anthropic/DeepSeek gateways, Redis repository, Azure integration, configuration |
| `interface/` | FastAPI routers, HTTP schemas, auth/rate limit/log/audit/CORS middlewares and dependency injection |
| `shared/` | Constants, logging and audit helpers |

## Detection engine

All PII products use the same `EntityDetectorPort`, implemented by
`CompositeEntityDetector`, which combines two implementations:

- **Deterministic regex** — structured documents and identifiers by country: CPF, CNPJ,
  CEP, NIF, SSN, NIN, SIN, NIR, DNI, CUIT, CURP, RFC, RUT, national IDs, RUC, AHV,
  codice fiscale, matricule, postal code, plus email, phone, passport and birthday with
  context.
- **NLP with spaCy** — `PERSON_NAME` and `ADDRESS` through the language model's NER, and
  `HEALTH_DATA`, `GENDER`, `POLITICAL` and `RELIGION` through `PhraseMatcher` over curated
  language lexicons.

Detections from both strategies are merged to avoid overlapping intervals. Each entity
carries `entity_type`, `value`, `start`, `end` and `confidence` (0.0–1.0).

### Locales and languages

Every PII endpoint requires `locale` in `xx-XX` format (ISO 639-1 + ISO 3166-1). The
locale must exist in the supported registry (29 locales across 6 languages: `pt`, `en`,
`fr`, `es`, `de`, `it`). Well-formed but unsupported locales are rejected with `422` —
the API never silently degrades coverage.

Lexicons and context words are shared by language; document regex patterns are
country-specific because the same language can use different documents (`SSN` vs `NIN`
vs `SIN`, `DNI_AR` vs `DNI_PE`, etc.).

To add a new locale for an existing language: add the registry entry and the country's
regex patterns. For a new language: add the spaCy model, translated lexicons and
translated LLM prompts.

## Products

### PII Detect

Runs detection and returns the entity list, count and `has_findings`. It is the base
reused by the other products.

### PII Redact

Runs detection and applies `AnonymizationStrategy`:

- `MASK`: replaces each entity with `*` of the same length;
- `TOKENIZE`: replaces with a numbered token by type (`<EMAIL_1>`, `<CPF_1>`, ...),
  preserving repeated occurrences of the same type sequentially;
- `GENERALIZE`: replaces with a type marker (`[EMAIL]`, `[CPF]`, ...).

Spans are applied in position order, preserving the rest of the text.

### Sensitive Risk Classifier

Deterministically derives the risk level from the distinct entities found. The final
level is the highest severity among the types; if nothing is found, the result is `LOW`.

| Severity | Types |
| --- | --- |
| `CRITICAL` | `HEALTH_DATA`, `RELIGION`, `POLITICAL` |
| `HIGH` | national documents/identifiers and `PASSPORT` |
| `MEDIUM` | `ADDRESS`, `PERSON_NAME`, `PHONE`, `BIRTHDAY`, `GENDER` |
| `LOW` | `CEP`, `POSTAL_CODE`, `EMAIL` |

### GDPR/LGPD Score

Reuses deterministic detection and uses generative AI only for the opinion: a `score`
from 0 to 100, up to 5 `findings` and up to 5 `recommendations`. The `risk_level` remains
derived deterministically from detection, never from the LLM.

The provider order is configured by the administrator via `LLM_PROVIDER` and
`LLM_FALLBACK_PROVIDER`:

- `deepseek` (default primary) — OpenAI-compatible API via `httpx`, with
  `response_format: json_object`;
- `anthropic` (default backup) — official `AsyncAnthropic` SDK, model configured in the
  gateway.

If the primary provider raises any LLM error (rate limit, timeout, connection failure,
misconfiguration or upstream error), the request is automatically retried on the backup
provider. If the backup also fails, its error is returned to the client. If only the
backup key is configured, the service uses the backup directly.

Prompts are localized by language (`pt`, `en`, `fr`, `es`, `de`, `it`) and require the
opinion never to reproduce the original sensitive content.

### Content Moderation

Analyzes abusive/unlawful content via LLM in **any language** — the endpoint does not
require `locale`. The prompt instructs the model to classify the text in its input
language and respond with structured JSON using only known categories.

Categories: `SUICIDE_SELF_HARM`, `HOMOPHOBIA`, `XENOPHOBIA`, `PEDOPHILIA`, `RACISM`,
`MISOGYNY`, `VIOLENCE_INCITEMENT`, `HATE_SPEECH`, `INSULT_PROFANITY`,
`SEXUAL_CONTENT`.

The gateway validates the response against a Pydantic schema; unknown categories or
malformed responses become `LlmGatewayError` (`502`). The result exposes `flagged`,
sorted `categories` and `findings` with excerpt/explanation.

## LLM: errors and resilience

Both gateways (Anthropic and DeepSeek) normalize failures into the same application
exceptions:

| Condition | Exception | HTTP |
| --- | --- | --- |
| Provider rate limit | `LlmRateLimitedError` (+ `Retry-After`) | `429` |
| Invalid credential/no permission/missing model | `LlmMisconfiguredError` | `500` |
| Invalid request/malformed response | `LlmGatewayError` | `502` |
| Timeout or connection failure | `LlmUnavailableError` | `503` |

The gateway is created on demand by dependency injection, with a shared HTTP client for
DeepSeek.

## Marketplace, customers and plans

Marketplace customers have their own identity: `Customer` with our issued `api_key`,
`marketplace`, `marketplace_subscription_id`, `plan` (`FREE`, `BASIC`, `PROFESSIONAL`,
`ENTERPRISE`) and `status` (`PENDING_ACTIVATION`, `ACTIVE`, `SUSPENDED`, `UNSUBSCRIBED`).
The registry lives in Redis (`RedisCustomerRepository`) with indexes by API key and by
subscription.

- **API key:** accepted if it is in `API_KEYS` or belongs to an `ACTIVE` customer.
- **Rate limit:** uses the customer's plan limit when present; static keys use the
  environment global limit.
- **Azure Marketplace:** implemented with landing page, token resolution, activation,
  operations webhook and acknowledgement. `Subscribe`/`Reinstate`/`Suspend`/`Unsubscribe`
  and `ChangePlan` are applied; `ChangeQuantity` is acknowledged and ignored.
- **Other marketplaces:** `AWS`, `GCP` and `RapidAPI` exist in the `Marketplace` domain,
  but their onboarding integrations sit behind their own ports and are not implemented
  yet.

Full details in [plans.md](plans.md).

## Privacy and security

- **Zero retention of input text:** input text is processed in memory and discarded;
  nothing is written to disk or a database.
- **Optional LLM response cache:** successful LLM outputs are cached by a SHA-256 key
  (text hash + locale + provider/model) for `RESPONSE_CACHE_TTL_SECONDS` seconds (Redis
  when configured, otherwise in memory). The raw input text is not stored in the key;
  set the TTL to `0` to disable caching.
- **Payload-free logs:** the access middleware records only method, route, status and
  duration.
- **Opt-in audit:** the `X-Enable-Audit-Log: true` header records metadata only.
- **Fail-closed auth:** without a valid API key/active customer the request is denied;
  without configured keys the server returns `500`.
- **Closed CORS by default:** only configured origins and the `POST` method are allowed
  for browser calls.
- **Secrets in the environment:** every key comes from environment variables/`.env` and
  is never committed.

Note: GDPR/LGPD Score and Content Moderation send the text to the chosen LLM provider to
generate the response. Detect, Redact and Risk Classifier do not use an LLM.

## Stack and operations

- Python 3.12+, FastAPI, Pydantic v2, Uvicorn
- spaCy small models for the 6 languages
- Optional Redis (shared rate limiting and customer registry)
- `uv` for deterministic dependencies (`uv.lock`)
- `ruff` for lint/format and strict `mypy` in `domain/` and `application/`
- Multi-stage Dockerfile and Docker Compose with API + Redis
- Unit, integration and e2e tests (`e2e` mocks the LLM gateway)
