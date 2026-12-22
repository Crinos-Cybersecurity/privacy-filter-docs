# Security Policy

Privacy Filter handles personal data and sensitive content, so we hold our own security
to the same standard we ask of our users. If you believe you have found a vulnerability
in Privacy Filter, the API or this repository, we want to hear about it.

## Reporting a vulnerability

**Please do not open a public issue for security problems.**

Report privately through either channel:

- GitHub Security Advisory: use the **Report a vulnerability** button in the **Security**
  tab of this repository.
- Crinos Cybersecurity contact: [Crinos-Cybersecurity](https://github.com/Crinos-Cybersecurity)
  (private GitHub message with "Security" in the subject).

Include as much of the following as you can:

- A clear description of the issue and its potential impact
- Steps to reproduce (proof of concept, request/response, screenshots)
- The affected component (API, infrastructure, LLM integration, marketplace, documentation)
- Any suggested remediation

## What to expect

- **Acknowledgement** within 2 business days.
- **Assessment and status update** within 7 business days.
- We will keep you informed as we work on a fix and will credit you in the resolution note
  if you would like.

## Scope

In scope:

- The Privacy Filter API and endpoints documented in `docs/api-reference.md`
- LLM integrations (Anthropic and DeepSeek) used by the LLM products
- The Azure Marketplace integration implemented by the application
- The content of this documentation repository

Out of scope:

- Denial-of-service testing, spam or social engineering against the maintainer
- Automated scanner output without a demonstrated, reproducible impact
- Third-party services we do not control (Anthropic, DeepSeek, Azure, GitHub)

## Our commitment

We will not pursue legal action against researchers who:

- Act in good faith
- Test only systems they own or have explicit permission to test
- Report findings privately and give us reasonable time to fix them before disclosure

Thank you for helping keep Privacy Filter — and everyone who depends on it — safe.
