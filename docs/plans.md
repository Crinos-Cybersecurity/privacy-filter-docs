# Planos, rate limit e marketplaces

O Privacy Filter combina planos comerciais genéricos com integração de marketplaces de
nuvem. O plano define o limite de requisições do cliente; o marketplace define como o
cliente é cadastrado, cobrado e controlado.

## Planos e limites

| Plano (`PlanTier`) | Limite de requisições | Janela | Indicado para |
| --- | --- | --- | --- |
| `BASIC` | 60 | 60 s | Pilotos, testes e baixo volume |
| `PROFESSIONAL` | 600 | 60 s | Produtos em produção e fluxos de atendimento |
| `ENTERPRISE` | 6.000 | 60 s | Volume alto, múltiplas réplicas e integrações críticas |

O rate limit é contado por API key em janela fixa. Quando excedido, a API responde
`429` com o header `Retry-After`.

### Key estática x cliente de marketplace

- **Key estática** (`API_KEYS` no ambiente): usa o limite global configurado por
  `RATE_LIMIT_MAX_REQUESTS` / `RATE_LIMIT_WINDOW_SECONDS` (padrão 60 req / 60 s). É
  pensada para uso administrativo e desenvolvimento.
- **Cliente de marketplace**: usa o limite do próprio plano (`Customer.rate_limit_policy`).
  Uma assinatura suspensa ou cancelada perde acesso imediatamente, mesmo com a key
  correta.

O contador usa **Redis** quando `REDIS_URL` está configurada — necessário para
implantação com múltiplas réplicas. Sem Redis, o limite fica em memória do processo
(adequado apenas para uma instância).

## Marketplaces

| Marketplace | Situação |
| --- | --- |
| `AZURE` | Integração completa implementada: landing page, resolução de token, ativação, webhook de operações e confirmação |
| `AWS` | Presente no domínio (`Marketplace`); integração de onboarding pendente |
| `GCP` | Presente no domínio (`Marketplace`); integração de onboarding pendente |
| `RAPIDAPI` | Presente no domínio (`Marketplace`); integração de onboarding pendente |

Os planos (`PlanTier`) são compartilhados entre marketplaces; cada integração traduz os
`planId` do marketplace para o tier correspondente. Na Azure, o mapeamento atual é:

| `planId` na Azure | `PlanTier` |
| --- | --- |
| `basic` | `BASIC` |
| `professional` | `PROFESSIONAL` |
| `enterprise` | `ENTERPRISE` |

Um `planId` sem mapeamento gera `UnsupportedPlanError`.

## Fluxo Azure Marketplace

### Landing page (onboarding)

`GET /v1/marketplace/azure/landing?token=<x-ms-marketplace-token>`

1. A Azure entrega um token de compra opaco à Landing Page URL cadastrada no Partner
   Center.
2. O serviço resolve o token na SaaS Fulfillment API, obtendo `subscriptionId`,
   `planId`, `offerId` e `quantity`.
3. O `planId` é traduzido para `PlanTier`.
4. Se a assinatura já existe no Redis, o cliente existente é reaproveitado; caso
   contrário, cria-se um `Customer` com `customer_id` e `api_key` gerados por
   `secrets`.
5. A assinatura é ativada na Azure e a resposta devolve `api_key`, `plan` e
   `subscription_id`.

A rota é pública de propósito: o cliente ainda não possui API key no momento do
onboarding. Ela exige `REDIS_URL` e credenciais Azure (`AZURE_TENANT_ID`,
`AZURE_CLIENT_ID`, `AZURE_CLIENT_SECRET`).

### Webhook de operações

`POST /v1/marketplace/azure/webhook`

A Azure envia apenas `id` da operação e `subscriptionId`. O serviço busca os detalhes
completos da operação, aplica a transição e confirma o processamento (`acknowledge`).

| Operação | Efeito no cliente |
| --- | --- |
| `Subscribe` | `ACTIVE` |
| `Reinstate` | `ACTIVE` |
| `Suspend` | `SUSPENDED` |
| `Unsubscribe` | `UNSUBSCRIBED` |
| `ChangePlan` | Atualiza `plan` pelo `planId` mapeado |
| `ChangeQuantity` | Reconhecida e ignorada (não há licenciamento por assento) |

A rota também é pública, pois a Azure não envia a nossa API key.

### Armazenamento de clientes

O `RedisCustomerRepository` guarda o cliente em JSON e mantém dois índices auxiliares:
por `api_key` e por `marketplace_subscription_id`. As atualizações são feitas em
pipeline transacional para manter os índices consistentes.

O modelo de domínio tem:

- `Customer`: `customer_id`, `api_key`, `marketplace`, `marketplace_subscription_id`,
  `plan`, `status`;
- `Marketplace`: `AZURE`, `AWS`, `GCP`, `RAPIDAPI`;
- `PlanTier`: `BASIC`, `PROFESSIONAL`, `ENTERPRISE`;
- `CustomerStatus`: `PENDING_ACTIVATION`, `ACTIVE`, `SUSPENDED`, `UNSUBSCRIBED`.

## Variáveis de ambiente relacionadas

```env
# Limite global para keys estáticas
RATE_LIMIT_MAX_REQUESTS=60
RATE_LIMIT_WINDOW_SECONDS=60

# Redis: rate limit compartilhado + cadastro de clientes de marketplace
REDIS_URL=redis://localhost:6379/0

# Azure Marketplace
AZURE_TENANT_ID=
AZURE_CLIENT_ID=
AZURE_CLIENT_SECRET=
AZURE_MARKETPLACE_API_BASE_URL=https://marketplaceapi.microsoft.com/api
```

## Notas de implementação

- O gateway Azure também expõe a chamada de Metered Billing (`usageEvent`), mas o
  envio de eventos de uso ainda não está conectado a um caso de uso/endpoint.
- A integração Azure deve ser validada contra a documentação vigente da Microsoft e
  testada com uma assinatura real no Partner Center antes de ir para produção.
- Para adicionar AWS, GCP ou RapidAPI, o padrão é replicar a estrutura de porta,
  gateway, casos de uso e rotas do marketplace, reaproveitando `Customer`, `PlanTier`,
  `CustomerStatus` e o repositório de clientes.
