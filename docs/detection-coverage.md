# Detection and moderation coverage

Privacy Filter recognizes **41 sensitive entity types** across **29 locales** in **6
languages**, plus **10 abusive content categories** via LLM.

## Sensitive entity types

### National documents and identifiers

| Type | Countries/locales |
| --- | --- |
| `CPF` | Brazil (`pt-BR`) |
| `CNPJ` | Brazil (`pt-BR`) |
| `CEP` | Brazil (`pt-BR`) |
| `NIF` | Portugal (`pt-PT`) |
| `SSN` | United States (`en-US`) |
| `NIN` | United Kingdom (`en-GB`) |
| `SIN` | Canada (`en-CA`, `fr-CA`) |
| `NIR` | France (`fr-FR`) |
| `DNI_AR` | Argentina (`es-AR`) |
| `CUIT_AR` | Argentina (`es-AR`) |
| `CURP_MX` | Mexico (`es-MX`) |
| `RFC_MX` | Mexico (`es-MX`) |
| `RUT_CL` | Chile (`es-CL`) |
| `CI_UY` | Uruguay (`es-UY`) |
| `CI_PY` | Paraguay (`es-PY`) |
| `DNI_PE` | Peru (`es-PE`) |
| `RUC_PE` | Peru (`es-PE`) |
| `CEDULA_PA` | Panama (`es-PA`) |
| `CEDULA_EC` | Ecuador (`es-EC`) |
| `RUC_EC` | Ecuador (`es-EC`) |
| `CEDULA_CO` | Colombia (`es-CO`) |
| `NIT_CO` | Colombia (`es-CO`) |
| `PPS_IE` | Ireland (`en-IE`) |
| `DNI_ES` | Spain (`es-ES`) |
| `ID_MT` | Malta (`en-MT`) |
| `PERSONALAUSWEIS_DE` | Germany (`de-DE`) |
| `STEUER_ID_DE` | Germany (`de-DE`) |
| `MATRICULE_LU` | Luxembourg (`fr-LU`, `de-LU`) |
| `CODICE_FISCALE_IT` | Italy (`it-IT`) |
| `AHV_CH` | Switzerland (`de-CH`, `fr-CH`, `it-CH`) |
| `POSTAL_CODE` | Locales with simple numeric postal codes |

### Universal / locale-independent

| Type | Description |
| --- | --- |
| `EMAIL` | Email address |
| `PHONE` | Phone number in international/local formats |
| `PASSPORT` | Passport (best-effort regex using 6–9 characters conditioned on context) |
| `PERSON_NAME` | Person name (spaCy NER for the language) |
| `ADDRESS` | Address (spaCy NER for the language) |
| `HEALTH_DATA` | Health data mentioned in free text (per-language lexicons) |
| `GENDER` | Gender (per-language lexicons) |
| `POLITICAL` | Political opinion/affiliation (per-language lexicons) |
| `RELIGION` | Religion (per-language lexicons) |
| `BIRTHDAY` | Date of birth conditioned on a context word |

## Supported locales

| Language | Locales |
| --- | --- |
| `pt` | `pt-BR`, `pt-PT` |
| `en` | `en-US`, `en-GB`, `en-CA`, `en-IE`, `en-MT` |
| `fr` | `fr-CA`, `fr-FR`, `fr-MC`, `fr-LU`, `fr-CH` |
| `es` | `es-AR`, `es-MX`, `es-CL`, `es-UY`, `es-PY`, `es-PE`, `es-PA`, `es-EC`, `es-CO`, `es-ES` |
| `de` | `de-DE`, `de-LI`, `de-LU`, `de-CH` |
| `it` | `it-IT`, `it-VA`, `it-CH` |

The `locale` is validated in two steps: `xx-XX` format and presence in the supported
locale list. Any failure returns `422`.

## Risk severity

| Level | Entity types |
| --- | --- |
| `CRITICAL` | `HEALTH_DATA`, `RELIGION`, `POLITICAL` |
| `HIGH` | `CPF`, `CNPJ`, `NIF`, `SSN`, `NIN`, `SIN`, `NIR`, `DNI_AR`, `CUIT_AR`, `CURP_MX`, `RFC_MX`, `RUT_CL`, `CI_UY`, `CI_PY`, `DNI_PE`, `RUC_PE`, `CEDULA_PA`, `CEDULA_EC`, `RUC_EC`, `CEDULA_CO`, `NIT_CO`, `PPS_IE`, `DNI_ES`, `ID_MT`, `PERSONALAUSWEIS_DE`, `STEUER_ID_DE`, `MATRICULE_LU`, `CODICE_FISCALE_IT`, `AHV_CH`, `PASSPORT` |
| `MEDIUM` | `ADDRESS`, `PERSON_NAME`, `PHONE`, `BIRTHDAY`, `GENDER` |
| `LOW` | `CEP`, `POSTAL_CODE`, `EMAIL` |

A text's risk is the **highest severity** among the distinct detected types; when no
entity is detected, the result is `LOW`.

## Content moderation categories (LLM)

Detected via LLM in any input language:

| Category | What it covers |
| --- | --- |
| `SUICIDE_SELF_HARM` | Encouragement, promotion or instruction of suicide or self-harm |
| `HOMOPHOBIA` | Homophobic content, slurs or discrimination against LGBTQ+ people |
| `XENOPHOBIA` | Xenophobic content or discrimination against foreigners/immigrants |
| `PEDOPHILIA` | Sexual content involving minors, child abuse or exploitation |
| `RACISM` | Racist content, slurs or discrimination based on race/ethnicity |
| `MISOGYNY` | Misogynistic content, hatred or discrimination against women |
| `VIOLENCE_INCITEMENT` | Incitement, encouragement or threats of violence |
| `HATE_SPEECH` | Hate speech, dehumanization or promotion of hostility against a group |
| `INSULT_PROFANITY` | Insults, offenses, cursing or profanity |
| `SEXUAL_CONTENT` | Explicit sexual content, pornography or sexual solicitation |

Multiple categories can be returned for the same text. Each finding may include an exact
`excerpt` and a brief `explanation`.

## Known limitations

- All endpoints accept texts up to **50,000 characters**.
- `PASSPORT` and `BIRTHDAY` combine pattern and context detection, so they are
  best-effort.
- PII detection is deterministic and local; content moderation depends on the configured
  LLM (DeepSeek primary, Anthropic backup).
- Unsupported locales are rejected with `422` instead of being processed with partial
  coverage.
