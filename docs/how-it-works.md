# Como funciona e arquitetura

O Privacy Filter é uma API FastAPI organizada em arquitetura limpa: o domínio não
depende de frameworks, HTTP ou SDKs externos; casos de uso orquestram regras de
negócio; infraestrutura implementa portas; a interface HTTP apenas traduz esquemas.

```
requisição HTTP
  → router FastAPI (valida schema Pydantic, exige API key e rate limit)
  → caso de uso (orquestra a regra de negócio com DTOs de aplicação)
  → porta (Protocol) implementada pela infraestrutura
  → domínio (entidades e value objects puros)
  → resposta JSON estruturada
```

## Camadas

| Camada | Responsabilidade |
| --- | --- |
| `domain/` | Entidades (`SensitiveEntity`, `DetectionResult`, `ComplianceReport`, `Customer`, `ContentModerationResult`) e value objects (`EntityType`, `RiskLevel`, `Locale`, `PlanTier`, `ContentCategory`) |
| `application/` | Casos de uso dos produtos e de marketplace, DTOs e portas (`EntityDetectorPort`, `AnonymizerPort`, `LlmGatewayPort`, `CustomerRepositoryPort`, `RateLimiterPort`) |
| `infrastructure/` | Detectores regex/spaCy, anonimizador, gateways Anthropic/DeepSeek, repositório Redis, integração Azure, configuração |
| `interface/` | Routers FastAPI, schemas HTTP, middlewares de auth/rate limit/log/audit/CORS e injeção de dependências |
| `shared/` | Constantes, logging e auditoria |

## Motor de detecção

Todos os produtos de PII usam o mesmo `EntityDetectorPort`, implementado pelo
`CompositeEntityDetector`, que combina duas implementações:

- **Regex determinística** — documentos e identificadores estruturados por país:
  CPF, CNPJ, CEP, NIF, SSN, NIN, SIN, NIR, DNI, CUIT, CURP, RFC, RUT, cédulas, RUC,
  AHV, codice fiscale, matrícula, postal code, além de e-mail, telefone, passaporte e
  data de nascimento com contexto.
- **NLP com spaCy** — `PERSON_NAME` e `ADDRESS` via NER do modelo do idioma, e
  `HEALTH_DATA`, `GENDER`, `POLITICAL` e `RELIGION` via `PhraseMatcher` sobre léxicons
  curados por idioma.

As detecções das duas estratégias são combinadas e mescladas, evitando duplicidade de
intervalos. Cada entidade carrega `entity_type`, `value`, `start`, `end` e `confidence`
(0.0–1.0).

### Locales e idiomas

Todo endpoint de PII exige `locale` no formato `xx-XX` (ISO 639-1 + ISO 3166-1). O
locale precisa existir no registry de locales suportados (29 locales em 6 idiomas:
`pt`, `en`, `fr`, `es`, `de`, `it`). Locales bem formados mas não suportados são
rejeitados com `422` — a API nunca degrada a cobertura silenciosamente.

Léxicons e palavras de contexto são compartilhados por idioma; os padrões regex de
documentos são específicos por país, pois o mesmo idioma pode ter documentos diferentes
(`SSN` x `NIN` x `SIN`, `DNI_AR` x `DNI_PE` etc.).

Para adicionar um novo locale de um idioma já suportado: incluir a entrada no registry
e os padrões regex do país. Para um idioma novo: incluir modelo spaCy, léxicons
traduzidos e prompts traduzidos no gateway de LLM.

## Produtos

### PII Detect

Executa a detecção e devolve a lista de entidades, a contagem e `has_findings`. É a
base reaproveitada pelos demais produtos.

### PII Redact

Executa a detecção e aplica `AnonymizationStrategy`:

- `MASK`: substitui cada entidade por `*` do mesmo tamanho;
- `TOKENIZE`: substitui por token numerado por tipo (`<EMAIL_1>`, `<CPF_1>`, ...),
  preservando repetições do mesmo tipo em sequência;
- `GENERALIZE`: substitui pelo marcador de tipo (`[EMAIL]`, `[CPF]`, ...).

Os intervalos são aplicados em ordem de posição, preservando o restante do texto.

### Sensitive Risk Classifier

Deriva o nível de risco determinísticamente das entidades distintas encontradas. O
nível final é a maior severidade entre os tipos; se nada for encontrado, o resultado é
`LOW`.

| Severidade | Tipos |
| --- | --- |
| `CRITICAL` | `HEALTH_DATA`, `RELIGION`, `POLITICAL` |
| `HIGH` | documentos/identificadores nacionais e `PASSPORT` |
| `MEDIUM` | `ADDRESS`, `PERSON_NAME`, `PHONE`, `BIRTHDAY`, `GENDER` |
| `LOW` | `CEP`, `POSTAL_CODE`, `EMAIL` |

### GDPR/LGPD Score

Reaproveita a detecção determinística e usa IA generativa apenas para gerar o parecer:
`score` de 0 a 100, até 5 `findings` e até 5 `recommendations`. O `risk_level` continua
sendo derivado deterministicamente da detecção, nunca do LLM.

O provedor de IA é escolhido pelo administrador via `LLM_PROVIDER`:

- `anthropic` (padrão) — SDK oficial `AsyncAnthropic`, modelo configurado no gateway;
- `deepseek` — API OpenAI-compatible via `httpx`, com `response_format: json_object`.

Os prompts são localizados por idioma (`pt`, `en`, `fr`, `es`, `de`, `it`) e exigem
que o parecer nunca reproduza o conteúdo sensível original.

### Content Moderation

Analisa conteúdo abusivo/ilícito via LLM em **qualquer idioma** — o endpoint não exige
`locale`. O prompt instrui o modelo a classificar o texto no idioma de entrada e
responder com JSON estruturado usando apenas as categorias conhecidas.

Categorias: `SUICIDE_SELF_HARM`, `HOMOPHOBIA`, `XENOPHOBIA`, `PEDOPHILIA`, `RACISM`,
`MISOGYNY`, `VIOLENCE_INCITEMENT`, `HATE_SPEECH`, `INSULT_PROFANITY`,
`SEXUAL_CONTENT`.

O gateway valida a resposta contra um schema Pydantic; categorias desconhecidas ou
respostas malformadas viram `LlmGatewayError` (`502`). O resultado expõe `flagged`,
`categories` ordenadas e `findings` com trecho/explicação.

## LLM: erros e resiliência

Ambos os gateways (Anthropic e DeepSeek) normalizam falhas para as mesmas exceções de
aplicação:

| Condição | Exceção | HTTP |
| --- | --- | --- |
| Rate limit do provedor | `LlmRateLimitedError` (+ `Retry-After`) | `429` |
| Credencial inválida/sem permissão/modelo ausente | `LlmMisconfiguredError` | `500` |
| Requisição inválida/resposta malformada | `LlmGatewayError` | `502` |
| Timeout ou falha de conexão | `LlmUnavailableError` | `503` |

O gateway é criado sob demanda pela injeção de dependência, com cliente HTTP
compartilhado para DeepSeek.

## Marketplace, clientes e planos

Clientes de marketplace têm identidade própria: `Customer` com `api_key` emitida por
nós, `marketplace`, `marketplace_subscription_id`, `plan` (`BASIC`, `PROFESSIONAL`,
`ENTERPRISE`) e `status` (`PENDING_ACTIVATION`, `ACTIVE`, `SUSPENDED`, `UNSUBSCRIBED`).
O cadastro fica em Redis (`RedisCustomerRepository`) com índices por API key e por
assinatura.

- **API key:** aceita se estiver em `API_KEYS` ou pertencer a um cliente `ACTIVE`.
- **Rate limit:** usa o limite do plano do cliente quando existir; para keys estáticas,
  usa o limite global do ambiente.
- **Azure Marketplace:** implementado com landing page, resolução de token, ativação,
  webhook de operações e confirmação. `Subscription`/`Reinstate`/`Suspend`/`Unsubscribe`
  e `ChangePlan` são aplicados; `ChangeQuantity` é reconhecido e ignorado.
- **Outros marketplaces:** `AWS`, `GCP` e `RapidAPI` existem no domínio `Marketplace`,
  mas suas integrações de onboarding ficam atrás de portas próprias e ainda não foram
  implementadas.

Detalhes completos em [plans.md](plans.md).

## Privacidade e segurança

- **Zero retenção:** o texto é processado em memória e descartado; não há gravação em
  disco/banco de dados.
- **Logs sem payload:** o middleware de acesso registra só método, rota, status e
  duração.
- **Auditoria opt-in:** header `X-Enable-Audit-Log: true` grava apenas metadados.
- **Auth fail-closed:** sem API key válida/cliente ativo, a requisição é negada; sem
  configuração de keys, o servidor responde `500`.
- **CORS fechado por padrão:** apenas origens configuradas e método `POST` são
  permitidos para chamadas de navegador.
- **Segredos em ambiente:** todas as chaves vêm de variáveis de ambiente/`.env` e não
  são commitadas.

Nota: os produtos GDPR/LGPD Score e Content Moderation enviam o texto ao provedor de
LLM escolhido para gerar a resposta. Detect, Redact e Risk Classifier não usam LLM.

## Stack e operação

- Python 3.12+, FastAPI, Pydantic v2, Uvicorn
- spaCy com modelos pequenos para os 6 idiomas
- Redis opcional (rate limit compartilhado e cadastro de clientes)
- `uv` para dependências determinísticas (`uv.lock`)
- `ruff` para lint/format e `mypy` estrito em `domain/` e `application/`
- Docker multi-stage e Docker Compose com API + Redis
- Testes unitários, de integração e e2e (`e2e` mocka o gateway de LLM)
