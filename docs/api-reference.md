# Referência da API

Base URL local de desenvolvimento: `http://localhost:8000`  
Todos os payloads e respostas usam JSON (`Content-Type: application/json`).

## Autenticação e comum a todos os endpoints

- **Header obrigatório nos produtos:** `X-API-Key: <sua-key>`
- **Rotas públicas:** apenas `/v1/marketplace/azure/landing` e
  `/v1/marketplace/azure/webhook`.
- **Tamanho máximo do campo `text`:** 50.000 caracteres.
- **Auditoria opt-in:** `X-Enable-Audit-Log: true` registra apenas metadados
  (endpoint, cliente, contagem e tipos detectados). O texto nunca é armazenado.
- **Locale:** obrigatório em PII Detect, PII Redact, GDPR/LGPD Score e Sensitive Risk
  Classifier; deve estar na lista de 29 locales suportados. Não é usado em Content
  Moderation.

## 1. PII Detect

`POST /v1/pii/detect`

Localiza ocorrências de dados pessoais/sensíveis no texto.

**Request**

```json
{
  "text": "Meu e-mail é ana@empresa.com",
  "locale": "pt-BR"
}
```

**Response `200`**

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

Cada entidade traz `entity_type`, o valor encontrado, os índices `start`/`end`
(intervalo exclusivo no fim) e `confidence` entre `0.0` e `1.0`.

## 2. PII Redact

`POST /v1/pii/redact`

Detecta e anonimiza as entidades encontradas no texto.

**Request**

```json
{
  "text": "Meu e-mail é ana@empresa.com",
  "locale": "pt-BR",
  "strategy": "MASK"
}
```

`strategy` é opcional e aceita:

| Valor | Efeito |
| --- | --- |
| `MASK` (padrão) | Substitui cada entidade por `*` repetidos pelo tamanho original |
| `TOKENIZE` | Substitui por token numerado por tipo, ex.: `<EMAIL_1>` |
| `GENERALIZE` | Substitui por marcador de tipo, ex.: `[EMAIL]` |

**Response `200`**

```json
{
  "redacted_text": "Meu e-mail é ***************",
  "entities_found": 1,
  "entity_types": ["EMAIL"]
}
```

## 3. GDPR/LGPD Score

`POST /v1/gdpr_lgpd/score`

Gera parecer de aderência à GDPR/LGPD sobre um texto (política de privacidade,
formulário, contrato etc.). O nível de risco é calculado **deterministicamente** a
partir das entidades detectadas; o LLM gera apenas `score`, `findings` e
`recommendations`.

**Request**

```json
{
  "text": "Texto da política de privacidade...",
  "locale": "pt-BR"
}
```

**Response `200`**

```json
{
  "score": 70,
  "risk_level": "MEDIUM",
  "findings": ["Coleta de e-mail sem finalidade explícita"],
  "recommendations": ["Adicionar cláusula de finalidade específica"],
  "entities_found": 1
}
```

- `score`: inteiro entre `0` e `100` (100 = totalmente aderente).
- `risk_level`: `LOW`, `MEDIUM`, `HIGH` ou `CRITICAL`.
- `findings` e `recommendations`: até 5 itens cada.
- Requer `ANTHROPIC_API_KEY` ou `DEEPSEEK_API_KEY` conforme `LLM_PROVIDER`.

## 4. Sensitive Risk Classifier

`POST /v1/risk/classify`

Classifica o risco de um trecho de fluxo contínuo (chat, ticket, log) a partir das
entidades sensíveis presentes.

**Request**

```json
{
  "text": "Paciente relata diagnóstico de HIV",
  "locale": "pt-BR"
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

A classificação é determinística: o nível final é a maior severidade entre os tipos
encontrados (`LOW` quando nenhuma entidade é detectada).

## 5. Content Moderation

`POST /v1/moderation/analyze`

Analisa conteúdo abusivo/ilícito via LLM. **Não exige `locale`** e detecta conteúdo
independentemente do idioma de entrada.

**Request**

```json
{
  "text": "texto a ser analisado"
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
      "excerpt": "trecho identificado",
      "explanation": "breve explicação"
    }
  ]
}
```

- `flagged`: `true` quando há pelo menos um achado.
- `categories`: lista ordenada de categorias únicas.
- `findings`: achados individuais com `category`, `excerpt` (opcional) e
  `explanation` (opcional).

Categorias possíveis: `SUICIDE_SELF_HARM`, `HOMOPHOBIA`, `XENOPHOBIA`,
`PEDOPHILIA`, `RACISM`, `MISOGYNY`, `VIOLENCE_INCITEMENT`, `HATE_SPEECH`,
`INSULT_PROFANITY`, `SEXUAL_CONTENT`.

## 6. Azure Marketplace — landing

`GET /v1/marketplace/azure/landing?token=<x-ms-marketplace-token>`

Rota **pública** usada como Landing Page URL no Partner Center. Resolve o token opaco
da Azure, mapeia o `planId` para `PlanTier` (`BASIC`, `PROFESSIONAL`, `ENTERPRISE`),
cria ou reaproveita o cliente, emite a API key e ativa a assinatura.

**Response `200`**

```json
{
  "api_key": "chave-gerada-pelo-servico",
  "plan": "PROFESSIONAL",
  "subscription_id": "assinatura-azure"
}
```

Requer `REDIS_URL` e credenciais Azure configuradas. Um `planId` sem mapeamento
retorna erro de domínio (`UnsupportedPlanError`).

## 7. Azure Marketplace — webhook

`POST /v1/marketplace/azure/webhook`

Rota **pública** usada como Webhook URL no Partner Center. Recebe a notificação de
operação, busca os detalhes completos na Azure, atualiza o cliente e confirma o
processamento.

**Request**

```json
{
  "id": "operation-id",
  "subscriptionId": "subscription-id"
}
```

**Response `204`** (sem corpo)

Operações tratadas:

- `Subscribe` / `Reinstate` → cliente `ACTIVE`
- `Suspend` → cliente `SUSPENDED`
- `Unsubscribe` → cliente `UNSUBSCRIBED`
- `ChangePlan` → atualiza `plan` conforme mapeamento do `planId`
- `ChangeQuantity` → reconhecido e ignorado (o produto não é licenciado por assento)

## Códigos de erro

| Status | Significado |
| --- | --- |
| `400` | Erro de domínio (ex.: assinatura desconhecida, planId sem mapeamento) |
| `401` | `X-API-Key` ausente |
| `403` | API key inválida ou cliente inativo/suspenso |
| `422` | Payload inválido, texto vazio, texto > 50.000 caracteres ou locale inválido |
| `429` | Rate limit excedido; header `Retry-After` informa os segundos |
| `500` | Configuração do servidor ausente/inválida (ex.: API key ou chave LLM) |
| `502` | Erro inesperado do provedor de IA ou erro upstream |
| `503` | Provedor de IA indisponível, timeout ou falha de conexão |

Formato de erro:

```json
{
  "detail": "mensagem descritiva"
}
```

## Rate limit

O limite é contado por API key em janela fixa:

- Keys estáticas (`API_KEYS`): usam `RATE_LIMIT_MAX_REQUESTS` /
  `RATE_LIMIT_WINDOW_SECONDS` (padrão 60 req / 60 s).
- Clientes de marketplace: usam o limite do plano (`BASIC` 60/60 s, `PROFESSIONAL`
  600/60 s, `ENTERPRISE` 6.000/60 s).

O contador usa Redis quando `REDIS_URL` está configurado; caso contrário, fica em
memória (adequado apenas para uma réplica).

## LLM (GDPR/LGPD Score e Content Moderation)

O provedor é escolhido pelo admin via `LLM_PROVIDER=anthropic|deepseek`. As chamadas
usam saída estruturada e mapeiam erros para os status HTTP acima. Nenhum resultado de
detecção/redação/risco depende de LLM.
