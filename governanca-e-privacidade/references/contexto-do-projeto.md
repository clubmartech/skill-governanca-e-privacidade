# Contexto do projeto — campos usados por `governanca-e-privacidade`

Lidos de `CONTEXTO-DO-PROJETO.md` (ou do caminho em `CONTEXTO_PROJETO`). Modelo completo em `_contrato/CONTEXTO-DO-PROJETO.modelo.md`. Campo ausente: pergunte só o que a tarefa atual exige e ofereça gravar. Não grave segredo nem dado pessoal aqui.

| Campo | Para que serve aqui | Exemplo neutro | Obrigatório? |
| --- | --- | --- | --- |
| `mercado.jurisdicao_privacidade` | decide qual lei e qual coluna das tabelas valem | GDPR; LGPD; CCPA/CPRA; nenhuma específica | **sim** |
| `mercado.paises` | onde estão os titulares; define se há mais de uma jurisdição | Portugal; Brasil | sim |
| `mercado.modelo` | B2B ou B2C: define o peso do direito do consumidor | B2C | recomendado |
| `publico.principal` | risco de menores e de dado sensível | adultos profissionais | recomendado |
| `oferta.plataforma_pagamento` | quem é operador do dado de compra; webhook e reembolso | Stripe, Kajabi, Hotmart | recomendado |
| `canais.cms`, `canais.esp`, `canais.crm` | onde o dado pessoal entra e fica | WordPress; Brevo; HubSpot | recomendado |
| `dados.analytics`, `dados.tag_manager` | cookies, pixels e transferência internacional | GA4; GTM | recomendado |
| `operacao.aprovacao`, `operacao.regras_do_projeto` | quem decide e quais guardrails o projeto já tem | "responsável legal aprova política" | recomendado |
| `governanca.base_legal_email` | decisão escrita da base legal (ou aviso) do e-mail/newsletter, com data | "consentimento, decidido em 2026-03-10" | recomendado |
| `governanca.prazo_retencao` | prazos por categoria (lead frio, cliente, backup) | lead sem interação: 24 meses | recomendado |
| `governanca.banner_consentimento` | estado do banner e do bloqueio prévio | "ativo, bloqueio prévio, GPC respeitado" | opcional |
| `governanca.canal_do_titular` | e-mail ou formulário público para pedidos | `privacidade@exemplo.com` | recomendado |
| `governanca.responsavel_privacidade` | quem responde pelo tema (encarregado/DPO ou responsável) | nome e papel, sem dado pessoal sensível | recomendado |
| `governanca.registro_de_acessos` | onde está o registro de acesso concedido (sistema, papel, autorizador, revisão) | planilha privada | recomendado |
| `governanca.indice_de_autorizacoes_de_imagem` | índice (sem o documento) de quem autorizou uso de imagem, voz e nome | planilha privada | recomendado |
| `governanca.pendencias_de_segredo` | caminhos de arquivos com segredo a mover e rotacionar (nunca o valor) | `pasta/.env` | opcional |

## Sem o campo

- Sem `mercado.jurisdicao_privacidade`: **não assuma lei**. Pergunte onde estão os titulares; sem resposta, aplique o mínimo comum e declare que a lei local não foi conferida.
- Sem `governanca.base_legal_email`, `governanca.prazo_retencao` ou decisão sobre banner: são as três decisões da skill; ofereça montar a análise e deixe a decisão com o usuário.
- Sem `governanca.registro_de_acessos`: comece pelo inventário da tabela de `politicas-de-acesso.md`.
- Sem `governanca.indice_de_autorizacoes_de_imagem`: trate todo depoimento ou rosto publicado como "autorização não documentada" até provar o contrário.

## Qualidade de dados no projeto

Se o projeto já tem análise de qualidade de dados, documentação de queries ou validações (por exemplo, no repositório do data warehouse), leia-as antes de propor melhoria. O catálogo leve (métrica, definição, fonte, dono, última verificação) mora onde o projeto indicar; sem lugar definido, proponha um e pergunte.
