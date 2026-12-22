# Primeiros passos

O Privacy Filter é uma API HTTP (FastAPI) que processa textos em memória e devolve
resultados estruturados em JSON. Você não precisa instalar agente, treinar modelo nem
escrever regras de detecção: configure a chave de API, suba o serviço e faça chamadas.

## Requisitos

- Python 3.12+
- [uv](https://docs.astral.sh/uv/) (gerenciador de dependências recomendado)
- Docker e Docker Compose (opcional)
- Redis (opcional para uso geral; **obrigatório** para onboarding de marketplace)
- Chave da Anthropic **ou** da DeepSeek (apenas para GDPR/LGPD Score e Content Moderation)

## 1. Configure o ambiente

Copie o exemplo e ajuste os valores:

```bash
cp .env.example .env
```

Variáveis principais:

| Variável | Obrigatória? | Descrição |
| --- | --- | --- |
| `API_KEYS` | Sim | Lista separada por vírgula de API keys estáticas aceitas pelo header `X-API-Key` |
| `ENVIRONMENT` | Não | Ambiente lógico (`development`, `production` etc.) |
| `LOG_LEVEL` | Não | Nível de log da aplicação (padrão `INFO`) |
| `RATE_LIMIT_MAX_REQUESTS` | Não | Limite global padrão para keys estáticas (padrão 60) |
| `RATE_LIMIT_WINDOW_SECONDS` | Não | Janela do rate limit global em segundos (padrão 60) |
| `REDIS_URL` | Não | Redis para rate limit compartilhado e cadastro de clientes de marketplace |
| `LLM_PROVIDER` | Não | `anthropic` (padrão) ou `deepseek` |
| `ANTHROPIC_API_KEY` | Se `LLM_PROVIDER=anthropic` | Chave usada pelo GDPR/LGPD Score e Content Moderation |
| `DEEPSEEK_API_KEY` | Se `LLM_PROVIDER=deepseek` | Chave usada pelo GDPR/LGPD Score e Content Moderation |
| `DEEPSEEK_MODEL` | Não | Modelo DeepSeek (padrão `deepseek-chat`) |
| `DEEPSEEK_API_BASE_URL` | Não | Base URL OpenAI-compatible da DeepSeek (padrão `https://api.deepseek.com`) |
| `CORS_ALLOWED_ORIGINS` | Não | Origens permitidas, separadas por vírgula; vazio fecha CORS |
| `AZURE_TENANT_ID` | Só Azure Marketplace | Tenant do App Registration |
| `AZURE_CLIENT_ID` | Só Azure Marketplace | Client ID do App Registration |
| `AZURE_CLIENT_SECRET` | Só Azure Marketplace | Client secret do App Registration |
| `AZURE_MARKETPLACE_API_BASE_URL` | Não | Base URL da API do Azure Marketplace |

Sem `API_KEYS` (e sem cadastro de clientes via Redis), a API é **fail-closed**: os
endpoints de produto respondem `500` explicando que nenhuma API key está configurada.

## 2. Suba a API localmente

```bash
uv sync
uv run uvicorn src.interface.main:app --reload --port 8000
```

A documentação interativa do FastAPI fica disponível em
`http://localhost:8000/docs` e o schema OpenAPI em `http://localhost:8000/openapi.json`.

## 3. Ou use Docker

```bash
docker build -t privacy-filter .
docker run -p 8000:8000 -e API_KEYS=troque-por-uma-chave-forte privacy-filter
```

Com Redis (rate limit compartilhado e marketplace):

```bash
API_KEYS=troque-por-uma-chave-forte docker compose up --build
```

## 4. Autenticação

Todos os endpoints de produto exigem o header:

```http
X-API-Key: sua-api-key
```

A API aceita duas fontes de key:

1. Lista estática `API_KEYS` do ambiente (uso administrativo/dev, sempre ativa).
2. Cadastro de clientes de marketplace no Redis, com status `ACTIVE` (emitida no
   onboarding). Cliente suspenso ou cancelado perde acesso imediatamente.

## 5. Primeira requisição — PII Detect

```bash
curl -X POST http://localhost:8000/v1/pii/detect \
  -H "Content-Type: application/json" \
  -H "X-API-Key: troque-por-uma-chave-forte" \
  -d '{"text": "Meu e-mail é ana@empresa.com", "locale": "pt-BR"}'
```

Resposta esperada (resumida):

```json
{
  "entities": [
    {
      "entity_type": "EMAIL",
      "value": "ana@empresa.com",
      "start": 13,
      "end": 28,
      "confidence": 0.95
    }
  ],
  "count": 1,
  "has_findings": true
}
```

O campo `locale` é obrigatório e deve estar entre os 29 locales suportados. Locale
malformado ou não suportado retorna `422`, nunca uma resposta com cobertura reduzida.

## 6. Exemplos dos outros produtos

### Mascarar PII

```bash
curl -X POST http://localhost:8000/v1/pii/redact \
  -H "Content-Type: application/json" \
  -H "X-API-Key: sua-api-key" \
  -d '{"text": "Meu e-mail é ana@empresa.com", "locale": "pt-BR", "strategy": "MASK"}'
```

Estratégias disponíveis: `MASK` (substitui por `*`), `TOKENIZE` (ex.: `<EMAIL_1>`) e
`GENERALIZE` (ex.: `[EMAIL]`).

### Score de conformidade

```bash
curl -X POST http://localhost:8000/v1/gdpr_lgpd/score \
  -H "Content-Type: application/json" \
  -H "X-API-Key: sua-api-key" \
  -d '{"text": "Política de privacidade...", "locale": "pt-BR"}'
```

Requer `ANTHROPIC_API_KEY` ou `DEEPSEEK_API_KEY` conforme `LLM_PROVIDER`.

### Classificação de risco

```bash
curl -X POST http://localhost:8000/v1/risk/classify \
  -H "Content-Type: application/json" \
  -H "X-API-Key: sua-api-key" \
  -d '{"text": "Texto de chat ou ticket", "locale": "pt-BR"}'
```

### Moderação de conteúdo (qualquer idioma)

```bash
curl -X POST http://localhost:8000/v1/moderation/analyze \
  -H "Content-Type: application/json" \
  -H "X-API-Key: sua-api-key" \
  -d '{"text": "texto em qualquer idioma"}'
```

O endpoint de moderação **não exige `locale`**: o LLM é instruído a classificar o
conteúdo independentemente do idioma de entrada.

## 7. Auditoria opt-in

O header `X-Enable-Audit-Log: true` ativa o registro de auditoria para a requisição.
Somente metadados são gravados (endpoint, cliente, quantidade e tipos de entidade);
o texto original nunca é persistido nem logado.

## 8. Erros comuns

| Status | Quando ocorre |
| --- | --- |
| `401` | `X-API-Key` ausente |
| `403` | API key inválida ou assinatura inativa/suspensa |
| `422` | Texto vazio, ausente ou maior que 50.000 caracteres; locale inválido/não suportado |
| `429` | Rate limit excedido (responde com `Retry-After`) |
| `500` | Configuração ausente/inválida no servidor (ex.: nenhuma API key, chave LLM ausente) |
| `502` | Erro inesperado do provedor de IA ou erro upstream |
| `503` | Provedor de IA indisponível, timeout ou falha de conexão |

## Próximos passos

- [Referência da API](api-reference.md)
- [Como funciona e arquitetura](how-it-works.md)
- [Cobertura de detecção e moderação](detection-coverage.md)
- [Planos, rate limit e marketplaces](plans.md)
- [Perguntas frequentes](faq.md)
