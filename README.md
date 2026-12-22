# Privacy Filter

**Encontre, masque, classifique e monitore dados pessoais antes que virem passivo.**

API de conformidade GDPR/LGPD e proteção de dados que reúne, em um único motor de
detecção, cinco produtos: **PII Detect**, **PII Redact**, **GDPR/LGPD Score**,
**Sensitive Risk Classifier** e **Content Moderation**.

[Documentação](docs/getting-started.md) · [Referência da API](docs/api-reference.md) · [Como funciona](docs/how-it-works.md) · [Cobertura](docs/detection-coverage.md) · [Planos](docs/plans.md)

---

> **Sobre este repositório** — Este é o espaço público de documentação e landing page
> do Privacy Filter. O código-fonte do produto é proprietário e não é publicado aqui.

## O que é o Privacy Filter?

O Privacy Filter implementa **um único motor de detecção de dados pessoais e sensíveis**
— baseado em regex determinística, NLP em português, inglês, francês, espanhol, alemão e
italiano, e modelos spaCy — e o expõe por meio de diferentes produtos comerciais. Todos
os produtos reaproveitam o mesmo motor, o que mantém a cobertura consistente e o custo
marginal baixo.

A API foi desenhada para fluxos reais de produto: textos de usuários, atendimento,
tickets, logs, políticas de privacidade, contratos, formulários e integrações de chat.
Ela identifica dados pessoais, anonimiza conteúdo, gera parecer de conformidade,
classifica risco e modera conteúdo abusivo sem exigir que o time escreva regras ou
mantenha modelos próprios.

## Produtos

| Produto | Endpoint | O que faz |
| --- | --- | --- |
| **PII Detect** | `POST /v1/pii/detect` | Localiza entidades sensíveis no texto, com tipo, posição, valor e confiança |
| **PII Redact** | `POST /v1/pii/redact` | Anonimiza o texto usando máscara, tokenização ou generalização |
| **GDPR/LGPD Score** | `POST /v1/gdpr_lgpd/score` | Gera parecer de aderência à GDPR/LGPD com score 0–100, achados e recomendações |
| **Sensitive Risk Classifier** | `POST /v1/risk/classify` | Classifica o risco de um fluxo contínuo em LOW, MEDIUM, HIGH ou CRITICAL |
| **Content Moderation** | `POST /v1/moderation/analyze` | Detecta conteúdo abusivo via LLM, independentemente do idioma de entrada |

As rotas de produto exigem o header `X-API-Key` e respeitam rate limit por plano. Há
também rotas públicas para o fluxo de onboarding do Azure Marketplace.

## Para quem é

| Público | O problema | O que o Privacy Filter muda |
| --- | --- | --- |
| **Times de produto** | Dados pessoais aparecem em chats, tickets e formulários antes de qualquer revisão. | Detecção e anonimização em uma chamada de API, com cobertura multi-locale. |
| **DPO, jurídico e compliance** | Avaliar políticas, contratos e formulários manualmente não escala. | Parecer objetivo com score, achados e recomendações acionáveis em segundos. |
| **Plataformas de IA e atendimento** | Conteúdo sensível e abusivo exige triagem contínua. | Classificação de risco e moderação de conteúdo no mesmo núcleo de detecção. |
| **SaaS em marketplaces** | Vender para clientes globais exige billing, planos e limites por cliente. | Onboarding Azure Marketplace, API keys próprias e rate limit por plano. |

## Como funciona

1. **Envie o texto** — o conteúdo é processado em memória, sem persistência.
2. **Detecção determinística** — documentos nacionais, e-mail, telefone, passaporte,
   dados de saúde, opinião política, religião, gênero, endereço, nome e data de
   nascimento são localizados por regex e NLP, conforme o `locale` informado.
3. **Transformação e classificação** — os produtos PII Redact, Sensitive Risk Classifier
   e GDPR/LGPD Score reaproveitam o resultado da detecção.
4. **LLM para parecer e moderação** — o GDPR/LGPD Score gera o parecer textual via
   Anthropic ou DeepSeek; o Content Moderation usa o LLM para identificar conteúdo
   abusivo em qualquer idioma.
5. **Resposta estruturada** — cada endpoint devolve JSON tipado, com erros padronizados
   e status HTTP apropriados.

Detalhes completos em [docs/how-it-works.md](docs/how-it-works.md).

## O que a API detecta

- **41 tipos de entidade sensível**, incluindo CPF, CNPJ, CEP, NIF, SSN, NIN, SIN, NIR,
  documentos nacionais de toda a América Latina, Europa e Suíça, além de `EMAIL`,
  `PHONE`, `PASSPORT`, `PERSON_NAME`, `ADDRESS`, `HEALTH_DATA`, `GENDER`, `POLITICAL`,
  `RELIGION` e `BIRTHDAY`.
- **29 locales** em 6 idiomas: `pt`, `en`, `fr`, `es`, `de` e `it`.
- **10 categorias de conteúdo abusivo**, incluindo incentivo ao suicídio/automutilação,
  homofobia, xenofobia, pedofilia, racismo, misoginia, incentivo a violência, discurso
  de ódio, xingamentos/palavrões e conteúdo sexual.
- **4 níveis de risco** determinísticos: `LOW`, `MEDIUM`, `HIGH` e `CRITICAL`.

Lista completa em [docs/detection-coverage.md](docs/detection-coverage.md).

## Privacidade e segurança por design

- **Zero retenção por padrão**: o texto não é gravado em disco nem em banco.
- **Logs sem payload**: logs de acesso registram apenas método, rota, status e duração.
- **Auditoria opt-in**: o header `X-Enable-Audit-Log: true` registra apenas metadados
  (contagem e tipos), nunca o conteúdo.
- **Autenticação fail-closed**: sem `API_KEYS` ou cliente ativo, a requisição é negada.
- **CORS fechado por padrão**: origens precisam ser explicitamente configuradas.
- **Provedor de IA configurável**: o admin escolhe entre Anthropic e DeepSeek via
  `LLM_PROVIDER`; as chaves ficam apenas em variáveis de ambiente.

Veja [SECURITY.md](SECURITY.md) para o canal de reporte de vulnerabilidades.

## Planos e rate limit

| Plano | Limite padrão | Indicado para |
| --- | --- | --- |
| **BASIC** | 60 requisições / 60 s | Pilotos, validação e baixo volume |
| **PROFESSIONAL** | 600 requisições / 60 s | Produtos em produção e fluxos de atendimento |
| **ENTERPRISE** | 6.000 requisições / 60 s | Volume alto, múltiplas réplicas e integrações críticas |

Marketplaces suportados no domínio: **Azure**, **AWS**, **GCP** e **RapidAPI**. A
integração completa de onboarding está implementada para Azure; os demais estão
preparados no modelo de cliente/plano. Detalhes em [docs/plans.md](docs/plans.md).

## Começando

O guia completo está em [docs/getting-started.md](docs/getting-started.md). Em resumo:

1. Configure `API_KEYS` e, se for usar LLM, `LLM_PROVIDER` e a chave do provedor.
2. Suba a API com `uv run uvicorn src.interface.main:app --port 8000` ou Docker.
3. Envie uma requisição com os headers `X-API-Key` e `Content-Type: application/json`.

## Documentação

- [Primeiros passos](docs/getting-started.md)
- [Referência da API](docs/api-reference.md)
- [Como funciona e arquitetura](docs/how-it-works.md)
- [Cobertura de detecção e moderação](docs/detection-coverage.md)
- [Planos, rate limit e marketplaces](docs/plans.md)
- [Perguntas frequentes](docs/faq.md)
- [Política de segurança](SECURITY.md)

## Contato

- Organização: [Crinos Cybersecurity](https://github.com/Crinos-Cybersecurity)
- Repositório de documentação: [privacy-filter-docs](https://github.com/Crinos-Cybersecurity/privacy-filter-docs)

---

© Crinos Cybersecurity. Privacy Filter é um produto da Crinos Cybersecurity. Todos os
direitos reservados — veja [LICENSE](LICENSE).
