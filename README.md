# Privacy Filter

**Find, redact, classify and monitor personal data before it becomes a liability.**

A GDPR/LGPD compliance and data protection API that brings five products together in a
single detection engine: **PII Detect**, **PII Redact**, **GDPR/LGPD Score**,
**Sensitive Risk Classifier** and **Content Moderation**.

[Documentation](docs/getting-started.md) · [API Reference](docs/api-reference.md) · [How it works](docs/how-it-works.md) · [Coverage](docs/detection-coverage.md) · [Plans](docs/plans.md)

---

> **About this repository** — This is the public home for Privacy Filter documentation
> and landing material. The product source code is proprietary and not published here.

## What is Privacy Filter?

Privacy Filter implements **a single detection engine for personal and sensitive data**
— based on deterministic regex, NLP in Portuguese, English, French, Spanish, German and
Italian, and spaCy models — and exposes it through different commercial products. Every
product reuses the same engine, keeping coverage consistent and marginal cost low.

The API is designed for real product workflows: user text, customer support, tickets,
logs, privacy policies, contracts, forms and chat integrations. It identifies personal
data, anonymizes content, generates compliance opinions, classifies risk and moderates
abusive content without requiring your team to write rules or maintain models.

## Products

| Product | Endpoint | What it does |
| --- | --- | --- |
| **PII Detect** | `POST /v1/pii/detect` | Finds sensitive entities in text with type, position, value and confidence |
| **PII Redact** | `POST /v1/pii/redact` | Anonymizes text using mask, tokenization or generalization |
| **GDPR/LGPD Score** | `POST /v1/gdpr_lgpd/score` | Generates a GDPR/LGPD compliance opinion with a 0–100 score, findings and recommendations |
| **Sensitive Risk Classifier** | `POST /v1/risk/classify` | Classifies continuous stream risk as LOW, MEDIUM, HIGH or CRITICAL |
| **Content Moderation** | `POST /v1/moderation/analyze` | Detects abusive content via LLM, regardless of the input language |

Product routes require the `X-API-Key` header and respect plan-based rate limits. There
are also public routes for the Azure Marketplace onboarding flow.

## Who it is for

| Audience | The problem | What Privacy Filter changes |
| --- | --- | --- |
| **Product teams** | Personal data appears in chats, tickets and forms before any review. | Detection and anonymization in one API call, with multi-locale coverage. |
| **DPOs, legal and compliance** | Reviewing policies, contracts and forms manually doesn't scale. | Objective opinion with score, findings and actionable recommendations in seconds. |
| **AI and support platforms** | Sensitive and abusive content requires continuous triage. | Risk classification and content moderation on the same detection core. |
| **Marketplace SaaS** | Selling to global customers requires billing, plans and per-customer limits. | Azure Marketplace onboarding, service-issued API keys and plan-based rate limits. |

## How it works

1. **Send the text** — content is processed in memory, without persistence.
2. **Deterministic detection** — national documents, email, phone, passport, health data,
   political opinion, religion, gender, address, name and date of birth are located by
   regex and NLP, according to the provided `locale`.
3. **Transformation and classification** — PII Redact, Sensitive Risk Classifier and
   GDPR/LGPD Score reuse the detection result.
4. **LLM for opinion and moderation** — GDPR/LGPD Score generates the textual opinion via
   Anthropic or DeepSeek; Content Moderation uses the LLM to identify abusive content in
   any language.
5. **Structured response** — every endpoint returns typed JSON, with standardized errors
   and appropriate HTTP status codes.

Full details in [docs/how-it-works.md](docs/how-it-works.md).

## What the API detects

- **41 sensitive entity types**, including CPF, CNPJ, CEP, NIF, SSN, NIN, SIN, NIR,
  national documents across Latin America, Europe and Switzerland, plus `EMAIL`,
  `PHONE`, `PASSPORT`, `PERSON_NAME`, `ADDRESS`, `HEALTH_DATA`, `GENDER`, `POLITICAL`,
  `RELIGION` and `BIRTHDAY`.
- **29 locales** across 6 languages: `pt`, `en`, `fr`, `es`, `de` and `it`.
- **10 abusive content categories**, including encouragement of suicide/self-harm,
  homophobia, xenophobia, pedophilia, racism, misogyny, incitement to violence, hate
  speech, insults/profanity and sexual content.
- **4 deterministic risk levels**: `LOW`, `MEDIUM`, `HIGH` and `CRITICAL`.

Full list in [docs/detection-coverage.md](docs/detection-coverage.md).

## Privacy and security by design

- **Zero retention of input text**: input text is never written to disk or a database.
- **Configurable LLM response cache**: successful LLM outputs are cached using a hash of
  the text + locale + provider/model (no raw input text in the key). Set
  `RESPONSE_CACHE_TTL_SECONDS=0` to disable.
- **Payload-free logs**: access logs record only method, route, status and duration.
- **Opt-in audit**: the `X-Enable-Audit-Log: true` header records metadata only (count
  and types), never the content.
- **Fail-closed authentication**: without `API_KEYS` or an active customer, the request is
  denied.
- **Closed CORS by default**: origins must be explicitly configured.
- **Resilient AI provider order**: DeepSeek is the primary provider and Anthropic is the
  backup used when DeepSeek fails; configurable via `LLM_PROVIDER` and
  `LLM_FALLBACK_PROVIDER`; keys live only in environment variables.

See [SECURITY.md](SECURITY.md) for the vulnerability reporting channel.

## Plans and rate limits

| Plan | Rate limit | Monthly quota | Best for |
| --- | --- | --- | --- |
| **FREE** | 1 request / s | 100 requests / month | Evaluation and prototyping |
| **BASIC** | 10 requests / s | 1,000 requests / month | Pilots, validation and low volume |
| **PROFESSIONAL** | 100 requests / s | 10,000 requests / month | Production products and support workflows |
| **ENTERPRISE** | 1,000 requests / s | 100,000 requests / month | High volume, multiple replicas and critical integrations |

Marketplaces supported in the domain: **Azure**, **AWS**, **GCP** and **RapidAPI**. Full
onboarding integration is implemented for Azure; the others are prepared in the
customer/plan model. Details in [docs/plans.md](docs/plans.md).

## Getting started

The complete guide is in [docs/getting-started.md](docs/getting-started.md). In short:

1. Configure `API_KEYS` and, if using LLM features, `LLM_PROVIDER` and the provider key.
2. Start the API with `uv run uvicorn src.interface.main:app --port 8000` or Docker.
3. Send a request with the `X-API-Key` and `Content-Type: application/json` headers.

## Documentation

- [Getting started](docs/getting-started.md)
- [API reference](docs/api-reference.md)
- [How it works and architecture](docs/how-it-works.md)
- [Detection and moderation coverage](docs/detection-coverage.md)
- [Plans, rate limits and marketplaces](docs/plans.md)
- [FAQ](docs/faq.md)
- [Security policy](SECURITY.md)

## Contact

- Organization: [Crinos Cybersecurity](https://github.com/Crinos-Cybersecurity)
- Documentation repository: [privacy-filter-docs](https://github.com/Crinos-Cybersecurity/privacy-filter-docs)

---

© Crinos Cybersecurity. Privacy Filter is a Crinos Cybersecurity product. All rights
reserved — see [LICENSE](LICENSE).
