# governanca-e-privacidade

> Skill para agentes de IA (Claude Code, Codex, Antigravity e outros que leem `SKILL.md`) · grupo **Dados e operação**
> Autor: **Dionatha Rodrigues - Club Martech** · licença MIT

Governança, acesso, risco, qualidade de dados, privacidade por jurisdição (LGPD, GDPR, CCPA/CPRA ou a lei do seu mercado) e uso de imagem: base legal ou aviso para e-mail e lead, consentimento e cookie, política e termos, retenção, direitos do titular, autorização de imagem, acesso e offboarding, catálogo leve de dados, segredo achado em acervo.

**Quando usar.** Use para "privacidade", "base legal", "consentimento", "cookie", "termos de uso", "dado pessoal", "posso usar essa imagem", "quem tem acesso a", "revogar acesso", "vazou", "risco".

**Quando não usar.** NÃO use para o número em si (`dados-e-metricas`) nem infraestrutura de e-mail (`infra-web`).

Funciona para qualquer empresa, nicho, mercado e país: o que é do seu negócio vem da configuração abaixo,
não do texto da skill.

## Como usar

1. Informe em quais países estão seus contatos e onde os dados são guardados.
2. Peça a checagem de uma prática concreta (formulário, e-mail frio, pixel, foto de cliente).
3. Valide o resultado com quem responde juridicamente pela empresa; a skill organiza o raciocínio, não substitui parecer.

## Exemplo

**Pedido ao agente:**

> Vamos enviar e-mails de promoção para uma lista com contatos do Brasil e de Portugal. O que precisamos ter?

**O que você recebe:**

Base legal por jurisdição (LGPD e GDPR/ePrivacy), o que o aviso e o consentimento precisam dizer, registro da origem e da data do consentimento, link de descadastro, retenção e quem responde por pedidos de titulares. Lista do que está faltando na prática descrita.

## O que vem no repositório

```
SKILL.md
references/
  checklist-apps-seguranca-e-conformidade.md
  contexto-do-projeto.md
  contratos-e-consumidor.md
  interface.md
  inventario-artefatos-ia.md
  jurisdicoes-de-privacidade.md
  politicas-de-acesso.md
  uso-de-imagem.md
```

## Configuração

## Contexto do projeto

A skill se adapta ao seu negócio, mercado e país pelo arquivo `CONTEXTO-DO-PROJETO.md` na raiz do projeto
(ou o caminho em `CONTEXTO_PROJETO`). O modelo completo vem neste repositório
(`CONTEXTO-DO-PROJETO.modelo.md`); a skill lê só os campos abaixo. Se faltar algum, o agente pergunta só o que
a tarefa precisa e oferece gravar — nunca inventa.

| Campo | O que é / exemplo |
| --- | --- |
| `mercado.jurisdicao_privacidade` | ex.: LGPD, GDPR, CCPA/CPRA, nenhuma específica |
| `mercado.paises` | ex.: Brasil; Portugal; México; Estados Unidos |
| `mercado.modelo` | B2B, B2C ou B2B2C |
| `publico.principal` | quem compra/usa, em uma frase |
| `oferta.plataforma_pagamento` | ex.: Stripe, Hotmart, Kajabi, Shopify, Mercado Pago |
| `canais.cms` | ex.: WordPress, Webflow, Ghost, Shopify, site estático |
| `canais.esp` | ferramenta de e-mail (ex.: Mailchimp, RD Station, Brevo, HubSpot) |
| `canais.crm` | ex.: HubSpot, Pipedrive, Salesforce, planilha |
| `dados.analytics` | ex.: GA4, Matomo, Plausible |
| `dados.tag_manager` | ex.: Google Tag Manager, server-side |
| `operacao.aprovacao` | quem aprova antes de publicar |
| `operacao.regras_do_projeto` | arquivo de regras/guardrails do projeto, se houver |
| `governanca.base_legal_email` | ver `references/contexto-do-projeto.md` da skill |
| `governanca.prazo_retencao` | ver `references/contexto-do-projeto.md` da skill |
| `governanca.banner_consentimento` | ver `references/contexto-do-projeto.md` da skill |
| `governanca.canal_do_titular` | ver `references/contexto-do-projeto.md` da skill |
| `governanca.responsavel_privacidade` | ver `references/contexto-do-projeto.md` da skill |
| `governanca.registro_de_acessos` | ver `references/contexto-do-projeto.md` da skill |
| `governanca.indice_de_autorizacoes_de_imagem` | ver `references/contexto-do-projeto.md` da skill |
| `governanca.pendencias_de_segredo` | ver `references/contexto-do-projeto.md` da skill |

Detalhes, exemplos e o que acontece sem cada campo: `references/contexto-do-projeto.md` dentro da skill.

### Variáveis de ambiente

Esta skill **não lê variável de ambiente**.

## Requisitos

Nenhum programa extra: a skill é método em Markdown que o agente lê e aplica.

## Instalação

```bash
gh repo clone clubmartech/skill-governanca-e-privacidade
cd skill-governanca-e-privacidade
./instalar.sh                                  # Claude Code, para você (~/.claude/skills)
./instalar.sh claude --projeto ~/meu-projeto   # só num projeto (recomendado: já prepara o contexto)
```

Outros agentes: `./instalar.sh codex` (`~/.agents/skills`), `./instalar.sh antigravity`
(`~/.antigravity/skills`) ou `./instalar.sh todos`. Qualquer agente que leia `SKILL.md` com frontmatter
`name` + `description` funciona: copie a pasta da skill para onde ele procura skills.

Versão já instalada é guardada ao lado como `.<nome>.antes-<data>`; nada é apagado.

Com `--projeto`, o instalador também cria no projeto o `CONTEXTO-DO-PROJETO.md` (a partir do modelo) e o
`marca.json` (a partir do exemplo), **só se ainda não existirem**. Preencha os dois com os dados do seu negócio.

Depois, abra uma sessão nova do agente.

## Como conferir

1. Abra uma sessão nova e peça algo que case com "Quando usar".
2. O agente deve carregar a skill `governanca-e-privacidade` (no Claude Code, `/skills` lista as instaladas).


## Skills relacionadas

Da mesma suíte (cada uma tem repositório próprio e todas estão em [`Skills`](https://github.com/clubmartech/Skills)). Sem elas, esta skill funciona e só não encaminha:

- [`automacoes-integracoes`](https://github.com/clubmartech/skill-automacoes-integracoes)
- [`dados-e-metricas`](https://github.com/clubmartech/skill-dados-e-metricas)
- [`ia-aplicada`](https://github.com/clubmartech/skill-ia-aplicada)
- [`infra-web`](https://github.com/clubmartech/skill-infra-web)
- [`redacao-editorial`](https://github.com/clubmartech/skill-redacao-editorial)
- [`roteador-de-skills`](https://github.com/clubmartech/skill-roteador-de-skills)
- [`simulacao-de-consequencia`](https://github.com/clubmartech/skill-simulacao-de-consequencia)
- [`stack-martech`](https://github.com/clubmartech/skill-stack-martech)

---

**Autor:** Dionatha Rodrigues - Club Martech · [clubmartech.com.br](https://clubmartech.com.br) · Licença [MIT](LICENSE): use, adapte e redistribua mantendo o aviso de copyright.
