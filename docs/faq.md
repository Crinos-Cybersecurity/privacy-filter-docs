# Perguntas frequentes

## O que o Privacy Filter faz exatamente?

Ele expõe uma API que analisa textos para localizar dados pessoais/sensíveis, anonimizar
PII, gerar parecer de conformidade GDPR/LGPD, classificar risco e moderar conteúdo
abusivo. Todos os produtos de PII compartilham o mesmo motor de detecção.

## Preciso de LLM para usar a API?

Não para PII Detect, PII Redact e Sensitive Risk Classifier — esses são 100%
determinísticos (regex + spaCy + léxicons). Apenas **GDPR/LGPD Score** e **Content
Moderation** usam LLM, e o provedor pode ser Anthropic ou DeepSeek, escolhido pelo
administrador via `LLM_PROVIDER`.

## Qual provedor de IA é usado?

O administrador escolhe via variável de ambiente:

```env
LLM_PROVIDER=anthropic   # padrão
# ou
LLM_PROVIDER=deepseek
```

A chave correspondente (`ANTHROPIC_API_KEY` ou `DEEPSEEK_API_KEY`) precisa estar
configurada. Um valor inválido em `LLM_PROVIDER` gera `500` estruturado.

## Os textos são armazenados?

Não. O processamento acontece em memória e o texto não é persistido em disco ou banco.
Os logs de acesso não registram payload. A auditoria é opt-in
(`X-Enable-Audit-Log: true`) e grava apenas metadados (contagem e tipos detectados),
nunca o conteúdo.

## O texto é enviado para fora?

Somente nos produtos que usam LLM: **GDPR/LGPD Score** e **Content Moderation** enviam
o texto ao provedor configurado (Anthropic ou DeepSeek) para gerar a resposta. Detect,
Redact e Risk Classifier processam tudo localmente.

## Quais idiomas são suportados?

A detecção de PII cobre 29 locales em 6 idiomas (`pt`, `en`, `fr`, `es`, `de`, `it`). O
endpoint de PII exige `locale` e rejeita com `422` qualquer locale não suportado. A
moderação de conteúdo é feita via LLM e identifica conteúdo abusivo **independentemente
do idioma de entrada** — por isso não exige `locale`.

## Posso mandar texto em qualquer tamanho?

Não. O campo `text` tem limite de 50.000 caracteres. Textos vazios ou acima do limite
retornam `422`.

## O que é o score de conformidade?

É um parecer gerado por IA sobre a aderência do texto à GDPR/LGPD: um inteiro de 0 a
100, até 5 achados (`findings`) e até 5 recomendações práticas. O `risk_level`, porém,
é sempre calculado deterministicamente a partir das entidades detectadas.

## Como funciona o rate limit?

Por API key, em janela fixa. Keys estáticas usam `RATE_LIMIT_MAX_REQUESTS` /
`RATE_LIMIT_WINDOW_SECONDS`; clientes de marketplace usam o limite do plano (`BASIC`
60/60 s, `PROFESSIONAL` 600/60 s, `ENTERPRISE` 6.000/60 s). Ao exceder, a resposta é
`429` com `Retry-After`. Veja [plans.md](plans.md).

## Preciso de Redis?

Para uso normal dos endpoints de produto, não: sem `REDIS_URL`, o rate limit usa um
contador em memória (uma réplica). Redis é **obrigatório** para o fluxo de onboarding de
marketplace e é recomendado para múltiplas réplicas.

## Como a autenticação funciona?

Toda requisição de produto precisa de `X-API-Key`. A key pode estar na lista estática
`API_KEYS` ou pertencer a um cliente ativo cadastrado no Redis. A API é fail-closed:
sem nenhuma fonte configurada, responde `500`; key ausente retorna `401`; inválida ou
cliente inativo retorna `403`.

## Quais marketplaces são suportados?

Azure está implementado de ponta a ponta. `AWS`, `GCP` e `RapidAPI` existem no domínio
`Marketplace` e nos planos, mas as integrações de onboarding ainda estão pendentes. Veja
[plans.md](plans.md).

## O Privacy Filter substitui um time jurídico ou DPO?

Não. Ele automatiza a triagem técnica, a anonimização e a geração de pareceres e
recomendações, mas decisões jurídicas e de negócio ficam com o seu time.

## Onde encontro a referência dos endpoints?

Em [api-reference.md](api-reference.md). Com a API rodando, a documentação interativa
do FastAPI também fica em `/docs` e o schema OpenAPI em `/openapi.json`.

## Como reportar uma vulnerabilidade?

Veja [SECURITY.md](../SECURITY.md). Não abra issue pública para problemas de segurança.
