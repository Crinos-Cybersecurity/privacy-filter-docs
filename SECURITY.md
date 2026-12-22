# Política de Segurança

O Privacy Filter lida com dados pessoais e conteúdo sensível, então tratamos a
segurança do próprio produto com o mesmo rigor que pedimos de quem o utiliza. Se você
encontrou uma vulnerabilidade no Privacy Filter, na API ou neste repositório, queremos
saber.

## Como reportar

**Não abra uma issue pública para problemas de segurança.**

Reporte de forma privada por um destes canais:

- GitHub Security Advisory: use o botão **Report a vulnerability** na aba **Security**
  deste repositório.
- Contato com a Crinos Cybersecurity: [Crinos-Cybersecurity](https://github.com/Crinos-Cybersecurity)
  (mensagem privada pelo GitHub, com "Security" no assunto).

Inclua, quando possível:

- Descrição clara do problema e impacto potencial
- Passos para reproduzir (prova de conceito, requisição/resposta, capturas)
- Componente afetado (API, infraestrutura, integração LLM, marketplace, documentação)
- Sugestão de correção, se houver

## O que esperar

- **Confirmação de recebimento** em até 2 dias úteis.
- **Avaliação e atualização de status** em até 7 dias úteis.
- Você será mantido informado durante a correção e poderá ser creditado na nota de
  resolução, se desejar.

## Escopo

Dentro do escopo:

- A API do Privacy Filter e endpoints documentados em `docs/api-reference.md`
- Integrações de LLM (Anthropic e DeepSeek) usadas pelos produtos de LLM
- Integração Azure Marketplace implementada pela aplicação
- O conteúdo deste repositório de documentação

Fora do escopo:

- Testes de negação de serviço, spam ou engenharia social contra o mantenedor
- Resultados automatizados de scanners sem impacto demonstrável e reproduzível
- Serviços de terceiros que não controlamos (Anthropic, DeepSeek, Azure, GitHub)

## Nosso compromisso

Não tomaremos ação legal contra pesquisadores que:

- Ajam de boa-fé
- Testem apenas sistemas próprios ou para os quais tenham autorização explícita
- Reportem os achados de forma privada e deem tempo razoável para correção antes da
  divulgação

Obrigado por ajudar a manter o Privacy Filter e quem depende dele em segurança.
