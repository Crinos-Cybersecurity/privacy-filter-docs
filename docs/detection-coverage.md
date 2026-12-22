# Cobertura de detecção e moderação

O Privacy Filter reconhece **41 tipos de entidade sensível** em **29 locales** de **6
idiomas**, além de **10 categorias de conteúdo abusivo** via LLM.

## Tipos de entidade sensível

### Documentos e identificadores nacionais

| Tipo | Países/locales |
| --- | --- |
| `CPF` | Brasil (`pt-BR`) |
| `CNPJ` | Brasil (`pt-BR`) |
| `CEP` | Brasil (`pt-BR`) |
| `NIF` | Portugal (`pt-PT`) |
| `SSN` | Estados Unidos (`en-US`) |
| `NIN` | Reino Unido (`en-GB`) |
| `SIN` | Canadá (`en-CA`, `fr-CA`) |
| `NIR` | França (`fr-FR`) |
| `DNI_AR` | Argentina (`es-AR`) |
| `CUIT_AR` | Argentina (`es-AR`) |
| `CURP_MX` | México (`es-MX`) |
| `RFC_MX` | México (`es-MX`) |
| `RUT_CL` | Chile (`es-CL`) |
| `CI_UY` | Uruguai (`es-UY`) |
| `CI_PY` | Paraguai (`es-PY`) |
| `DNI_PE` | Peru (`es-PE`) |
| `RUC_PE` | Peru (`es-PE`) |
| `CEDULA_PA` | Panamá (`es-PA`) |
| `CEDULA_EC` | Equador (`es-EC`) |
| `RUC_EC` | Equador (`es-EC`) |
| `CEDULA_CO` | Colômbia (`es-CO`) |
| `NIT_CO` | Colômbia (`es-CO`) |
| `PPS_IE` | Irlanda (`en-IE`) |
| `DNI_ES` | Espanha (`es-ES`) |
| `ID_MT` | Malta (`en-MT`) |
| `PERSONALAUSWEIS_DE` | Alemanha (`de-DE`) |
| `STEUER_ID_DE` | Alemanha (`de-DE`) |
| `MATRICULE_LU` | Luxemburgo (`fr-LU`, `de-LU`) |
| `CODICE_FISCALE_IT` | Itália (`it-IT`) |
| `AHV_CH` | Suíça (`de-CH`, `fr-CH`, `it-CH`) |
| `POSTAL_CODE` | Locales com código postal numérico simples |

### Universais / independentes de locale

| Tipo | Descrição |
| --- | --- |
| `EMAIL` | Endereço de e-mail |
| `PHONE` | Telefone em formatos internacionais/locais |
| `PASSPORT` | Passaporte (regex best-effort 6–9 caracteres condicionada a contexto) |
| `PERSON_NAME` | Nome de pessoa (NER spaCy do idioma) |
| `ADDRESS` | Endereço (NER spaCy do idioma) |
| `HEALTH_DATA` | Dado de saúde mencionado em texto livre (léxicons por idioma) |
| `GENDER` | Gênero (léxicons por idioma) |
| `POLITICAL` | Opinião/filiação política (léxicons por idioma) |
| `RELIGION` | Religião (léxicons por idioma) |
| `BIRTHDAY` | Data de nascimento condicionada a palavra de contexto |

## Locales suportados

| Idioma | Locales |
| --- | --- |
| `pt` | `pt-BR`, `pt-PT` |
| `en` | `en-US`, `en-GB`, `en-CA`, `en-IE`, `en-MT` |
| `fr` | `fr-CA`, `fr-FR`, `fr-MC`, `fr-LU`, `fr-CH` |
| `es` | `es-AR`, `es-MX`, `es-CL`, `es-UY`, `es-PY`, `es-PE`, `es-PA`, `es-EC`, `es-CO`, `es-ES` |
| `de` | `de-DE`, `de-LI`, `de-LU`, `de-CH` |
| `it` | `it-IT`, `it-VA`, `it-CH` |

O `locale` é validado em duas etapas: formato `xx-XX` e presença na lista de locales
suportados. Qualquer falha retorna `422`.

## Severidade de risco

| Nível | Tipos de entidade |
| --- | --- |
| `CRITICAL` | `HEALTH_DATA`, `RELIGION`, `POLITICAL` |
| `HIGH` | `CPF`, `CNPJ`, `NIF`, `SSN`, `NIN`, `SIN`, `NIR`, `DNI_AR`, `CUIT_AR`, `CURP_MX`, `RFC_MX`, `RUT_CL`, `CI_UY`, `CI_PY`, `DNI_PE`, `RUC_PE`, `CEDULA_PA`, `CEDULA_EC`, `RUC_EC`, `CEDULA_CO`, `NIT_CO`, `PPS_IE`, `DNI_ES`, `ID_MT`, `PERSONALAUSWEIS_DE`, `STEUER_ID_DE`, `MATRICULE_LU`, `CODICE_FISCALE_IT`, `AHV_CH`, `PASSPORT` |
| `MEDIUM` | `ADDRESS`, `PERSON_NAME`, `PHONE`, `BIRTHDAY`, `GENDER` |
| `LOW` | `CEP`, `POSTAL_CODE`, `EMAIL` |

O risco de um texto é a **maior severidade** entre os tipos distintos encontrados;
quando nenhuma entidade é detectada, o resultado é `LOW`.

## Categorias de moderação de conteúdo (LLM)

Detectadas via LLM em qualquer idioma de entrada:

| Categoria | O que cobre |
| --- | --- |
| `SUICIDE_SELF_HARM` | Incentivo, promoção ou instrução de suicídio ou automutilação |
| `HOMOPHOBIA` | Conteúdo homofóbico, insultos ou discriminação contra pessoas LGBTQ+ |
| `XENOPHOBIA` | Conteúdo xenofóbico ou discriminação contra estrangeiros/imigrantes |
| `PEDOPHILIA` | Conteúdo sexual envolvendo menores, abuso ou exploração infantil |
| `RACISM` | Conteúdo racista, insultos ou discriminação por raça/etnia |
| `MISOGYNY` | Conteúdo misógino, ódio ou discriminação contra mulheres |
| `VIOLENCE_INCITEMENT` | Incentivo, encorajamento ou ameaça de violência |
| `HATE_SPEECH` | Discurso de ódio, desumanização ou promoção de hostilidade contra um grupo |
| `INSULT_PROFANITY` | Xingamentos, ofensas, palavrões ou linguagem obscena |
| `SEXUAL_CONTENT` | Conteúdo sexual explícito, pornografia ou solicitação sexual |

Múltiplas categorias podem ser retornadas para o mesmo texto. Cada achado pode incluir
um trecho exato (`excerpt`) e uma explicação breve (`explanation`).

## Limitações conhecidas

- Todos os endpoints recebem textos de até **50.000 caracteres**.
- `PASSPORT` e `BIRTHDAY` usam detecção combinada de padrão + contexto, por isso são
  best-effort.
- A detecção de PII é determinística e local; a moderação de conteúdo depende do LLM
  configurado (Anthropic ou DeepSeek).
- Locales não suportados são rejeitados com `422` em vez de processados com cobertura
  parcial.
