---
name: governanca-e-privacidade
description: >-
  Governança, acesso, risco, qualidade de dados, privacidade por jurisdição (LGPD, GDPR, CCPA/CPRA
  ou a lei do seu mercado) e uso de imagem: base legal ou aviso para e-mail e lead, consentimento e
  cookie, política e termos, retenção, direitos do titular, autorização de imagem, acesso e
  offboarding, catálogo leve de dados, segredo achado em acervo. Use para "privacidade", "base
  legal", "consentimento", "cookie", "termos de uso", "dado pessoal", "posso usar essa imagem",
  "quem tem acesso a", "revogar acesso", "vazou", "risco". NÃO use para o número em si
  (`dados-e-metricas`) nem infraestrutura de e-mail (`infra-web`).
license: MIT
metadata:
  author: "Dionatha Rodrigues - Club Martech"
---

<!-- INTERFACE:BEGIN -->
## Interface de entrada e passagem

Consulte [o contrato desta skill](references/interface.md) quando precisar escolher contexto, formato ou encaminhar o resultado. Ele define entrada, saída, limites e relações; o método específico continua abaixo.
<!-- INTERFACE:END -->

## Antes de começar: contexto do projeto

Esta skill se adapta ao seu negócio pelo arquivo de contexto do projeto (`CONTEXTO-DO-PROJETO.md` na raiz do projeto, ou o caminho em `CONTEXTO_PROJETO`). Campos que ela usa: `mercado.jurisdicao_privacidade`, `mercado.paises`, `mercado.modelo`, `publico.principal`, `oferta.plataforma_pagamento`, `canais.cms`, `canais.esp`, `canais.crm`, `dados.analytics`, `dados.tag_manager`, `operacao.aprovacao`, `operacao.regras_do_projeto`, `governanca.base_legal_email`, `governanca.prazo_retencao`, `governanca.banner_consentimento`, `governanca.canal_do_titular`, `governanca.responsavel_privacidade`, `governanca.registro_de_acessos`, `governanca.indice_de_autorizacoes_de_imagem`, `governanca.pendencias_de_segredo`.
Se o arquivo não existir ou faltar um campo necessário, pergunte ao usuário só o que faltar para a tarefa atual e ofereça gravar no arquivo (modelo em `references/contexto-do-projeto.md`). Nunca invente valores. **A regra de privacidade que vale vem de `mercado.jurisdicao_privacidade`; sem ele, não assuma nenhuma lei: pergunte onde estão os titulares dos dados (e não só onde a empresa está).**

# Governança, privacidade e risco

A pergunta é sempre a mesma: **quem pode tocar neste dado, com que base, por quanto tempo, e quem responde se der errado.**

## Qual lei vale: o método não muda, a regra muda

A lei que importa é a do lugar **onde estão as pessoas cujos dados você trata**, não a do lugar da empresa. Quem vende para a UE e para o Brasil responde às duas. Antes de qualquer análise:

1. Liste os mercados (`mercado.paises`) e a jurisdição declarada (`mercado.jurisdicao_privacidade`). Mais de uma → adote a regra mais exigente como padrão do formulário, do banner e do rodapé e trate as diferenças pontuais (prazos, avisos) por mercado.
2. Abra [`references/jurisdicoes-de-privacidade.md`](references/jurisdicoes-de-privacidade.md) para ver como cada pergunta muda entre **LGPD** (Brasil), **GDPR / UK GDPR** (UE, EEE, Reino Unido), **CCPA/CPRA** (Califórnia, com os demais estados dos EUA como mosaico) e outras leis. A principal diferença estrutural: LGPD e GDPR são **modelos de base legal** (precisa de fundamento *antes* de tratar o dado); CCPA/CPRA é, em geral, **modelo de aviso e opt-out** (pode coletar com aviso claro, e o titular pode recusar venda, compartilhamento e uso de dado sensível).
3. Jurisdição sem lei específica ou desconhecida: aplique o mínimo comum (finalidade clara, coleta mínima, descadastro funcionando, retenção com prazo, canal para o titular, incidente com roteiro escrito) e diga que a lei local não foi conferida. Regra de plataforma (Google, Meta, Apple, provedor de e-mail) e de consumidor valem em qualquer lugar.

## Onde as skills instaladas entram

| Assunto | Use |
| --- | --- |
| Base legal por atividade, registro de tratamento (ROPA), avaliação de impacto (RIPD/DPIA), pedido do titular (DSAR), retenção, encarregado/DPO, transferência internacional, incidente, fornecedor, menores | as skills de privacidade da sua jurisdição, quando instaladas (por exemplo, um plugin de LGPD ou de GDPR), com o artigo da lei citado; sem elas, o método desta skill e as referências |
| Banner, Consent Mode, auditoria de cookie, tempo de vida, TCF, GPC, tag server-side | skills de consentimento e cookie (há versões por jurisdição, inclusive multi-jurisdição) |
| Acessibilidade como obrigação | skill de acessibilidade (WCAG) + revisão de acessibilidade |
| Segurança do CMS | revisão de segurança do CMS em uso |
| Fornecedor antes de contratar | avaliação de fornecedor + auditoria de privacidade de fornecedor |

Várias dessas skills foram escritas para projeto de software; quando o dado pessoal entra por formulário, newsletter, matrícula, checkout, comentário e ferramenta web, traduza o contexto — a árvore de decisão de base legal vale integralmente.

## As três decisões que precisam estar escritas

1. **Base legal (ou aviso) do e-mail/newsletter** — em LGPD e GDPR: consentimento ou legítimo interesse? Muda o formulário, o rodapé e o descadastro. Para lead de material gratuito, consentimento específico é o mais defensável. Em CCPA/CPRA e leis de estado americanas: o que muda é o aviso na coleta, o opt-out de venda/compartilhamento e a regra de e-mail marketing (CAN-SPAM). Em Canadá (CASL) e vários países da UE, o consentimento prévio para e-mail comercial é exigido por lei específica de comunicação eletrônica, além da lei de dados.
2. **Retenção** — por quanto tempo fica quem baixou e nunca voltou? Sem prazo escrito, a resposta prática é "para sempre". Retenção vale também para backup e para ferramentas de terceiros.
3. **Cookie e consentimento no site** — onde há regra de consentimento prévio (UE/UK, Brasil na prática da autoridade), sem banner com bloqueio prévio a coleta acontece antes do consentimento. Onde o modelo é opt-out (Califórnia), o que se exige é link de recusa de venda/compartilhamento e respeito ao sinal GPC.

Cada decisão vira documento datado e é **decisão do usuário**; o assistente monta análise e recomendação.

## Qualidade de dados

Cinco perguntas para qualquer tabela ou relatório: **completo** (falta linha, falta dia?) · **consistente** (o mesmo número dá igual em dois lugares?) · **atual** (última carga?) · **único** (duplicata?) · **rastreável** (de onde veio, quem transforma?). Dado sem resposta para "quando foi a última carga" não sustenta decisão. Um **catálogo leve** — métrica → definição em uma frase → fonte → dono → última verificação — resolve a maior parte sem ferramenta: precisa existir e ser mantido. Se o projeto já tem análise de qualidade de dados feita, leia-a antes de propor melhoria; não invente framework.

## Segredo em acervo compartilhado

Arquivo com senha, chave, token, conta de serviço ou código de recuperação achado numa pasta compartilhada: enquanto não for resolvido, **nenhuma skill ou automação lê, copia ou transmite** o arquivo. Ação correta: mover para gerenciador de senhas e **rotacionar** — mover sem rotacionar não resolve, porque o segredo já esteve replicado em toda máquina com acesso. Registre a pendência em `governanca.pendencias_de_segredo` (só o caminho e a ação, nunca o valor).

## Procedimento complementar

Quando precisar inventariar prompts, agentes e automações de IA e revisar seu ciclo de uso, use a [ficha operacional](references/inventario-artefatos-ia.md). Carregue apenas neste caso; os princípios e as políticas existentes continuam nas suas fontes.

## Referências

| Se a pergunta é… | Abra |
| --- | --- |
| qual lei vale, como a mesma obrigação muda entre LGPD, GDPR, CCPA/CPRA e outras (base legal, direitos, prazos, incidente, cookies, menores, multas) | [`references/jurisdicoes-de-privacidade.md`](references/jurisdicoes-de-privacidade.md) |
| "posso usar essa imagem?", depoimento, rosto em peça, imagem de IA que lembra alguém | [`references/uso-de-imagem.md`](references/uso-de-imagem.md) |
| "quem tem acesso a", revogar, alguém saiu, 2FA, backup, script de terceiro no site | [`references/politicas-de-acesso.md`](references/politicas-de-acesso.md) |
| termos de uso, reembolso, arrependimento, renovação, obra de terceiro, serviço de acesso provável por menores | [`references/contratos-e-consumidor.md`](references/contratos-e-consumidor.md) |
| revisar um app, ferramenta, add-on ou webhook antes de abrir ao público: falhas de segurança comuns em app feito com IA, privacidade, consumidor, sorteio e lojas | [`references/checklist-apps-seguranca-e-conformidade.md`](references/checklist-apps-seguranca-e-conformidade.md) |
| as decisões pendentes, o registro de acessos, as pendências de segredo e as fontes de qualidade de dado do seu projeto | [`references/contexto-do-projeto.md`](references/contexto-do-projeto.md) |

## Conecta com

| Quando o trabalho for… | Vá para |
| --- | --- |
| O número, a view, a query | [`dados-e-metricas`](../dados-e-metricas/SKILL.md) |
| DNS, e-mail, servidor, backup técnico | [`infra-web`](../infra-web/SKILL.md) |
| Avaliar fornecedor | [`stack-martech`](../stack-martech/SKILL.md) |
| Escrever política ou termo como texto do site | skill de política de privacidade da jurisdição + [`redacao-editorial`](../redacao-editorial/SKILL.md) |
| Limites de IA, disclosure, alucinação | [`ia-aplicada`](../ia-aplicada/SKILL.md) |
| Risco de dado num lançamento | [`simulacao-de-consequencia`](../simulacao-de-consequencia/SKILL.md) |

## Guard-rails

Analisar, mapear, redigir minuta e recomendar: livre. Publicar política ou termo, ativar banner, alterar permissão, apagar dado de titular, declarar conformidade: pergunte antes — e as três primeiras são decisão do usuário. Esta skill organiza a prática e cita a lei; **não é parecer jurídico** — decisão de risco relevante, contrato, incidente com autoridade e processo pedem advogado da jurisdição. Lei muda: toda citação de artigo, prazo ou valor desta skill é ponto de partida a **conferir na versão vigente** antes de decidir.
