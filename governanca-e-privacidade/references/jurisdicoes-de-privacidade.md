# Privacidade por jurisdição — como a mesma pergunta muda

Referência da skill `governanca-e-privacidade`. Abra quando precisar saber **qual lei vale** para o projeto ou como uma obrigação muda de um mercado para outro. O campo `mercado.jurisdicao_privacidade` do contexto diz por onde começar; `mercado.paises` diz quantas colunas abaixo importam.

**Não é parecer jurídico, e lei muda.** Os artigos, prazos e valores abaixo são o estado conhecido na data da última revisão desta skill: marcados como ponto de partida, sempre conferir a versão vigente na fonte oficial da autoridade antes de decidir ou de citar numa política.

## 1. Qual lei vale

- **Pelo titular, não pela sede.** GDPR, LGPD e CCPA/CPRA têm alcance extraterritorial: valem quando você oferece produto a pessoas no território, ou monitora o comportamento delas, mesmo sem empresa lá. Vendeu curso a um português ou a um brasileiro: GDPR ou LGPD entra, onde quer que a empresa esteja.
- **Mais de um mercado.** Padrão prático: use a regra mais exigente para formulário, banner e rodapé (assim você não mantém três versões do site) e trate por mercado só o que muda de verdade (prazos de resposta, texto do aviso, canal da autoridade).
- **Porte e limiares.** CCPA/CPRA só se aplica a quem passa de limiares (receita, volume de residentes, parcela da receita vinda de venda/compartilhamento de dados) e esses valores são reajustados: confirme. LGPD e GDPR não têm limiar de porte para se aplicar, mas preveem **alívios** para pequeno porte (ex.: dispensa de encarregado na LGPD por resolução da autoridade; dispensa parcial do registro de tratamento no GDPR para menos de 250 pessoas, com exceções).
- **Sem lei geral.** Muitos países ainda não têm lei geral de proteção de dados, ou a têm só em parte. Aplique o mínimo comum (finalidade, minimização, descadastro, retenção, canal do titular, roteiro de incidente) e diga que a lei local não foi conferida. Regras de plataforma (Google, Meta, Apple, provedor de e-mail e de pagamento) e de consumidor continuam valendo.

## 2. A diferença estrutural: base legal × aviso e opt-out

| Modelo | Onde | Em uma frase |
| --- | --- | --- |
| **Base legal** (precisa de fundamento *antes* de tratar) | LGPD (10 bases, art. 7º), GDPR e UK GDPR (6 bases, art. 6º) | consentimento, contrato, obrigação legal, legítimo interesse etc.; sem uma base, não se trata o dado |
| **Aviso e opt-out** (pode coletar com aviso claro; o titular recusa) | CCPA/CPRA (Califórnia) e a maioria das leis estaduais dos EUA | "notice at collection", política de privacidade, link de recusa de venda/compartilhamento, direito de apagar, corrigir e limitar uso de dado sensível |
| **Consentimento forte por padrão** | Canadá (PIPEDA e CASL para e-mail comercial), vários países da América Latina e da África | consentimento informado como regra, com exceções previstas |

Consequência prática: a pergunta "base legal do e-mail" existe em LGPD e GDPR e se transforma, em CCPA/CPRA, em "o aviso na coleta está claro e o opt-out funciona?".

## 3. Matriz de comparação (ponto de partida)

| Pergunta | LGPD (Brasil) | GDPR / UK GDPR (UE, EEE, Reino Unido) | CCPA/CPRA (Califórnia) |
| --- | --- | --- | --- |
| Autoridade | ANPD | autoridade de cada país (a "líder" quando há várias); ICO no Reino Unido | CPPA (agência) e Procuradoria-Geral do estado |
| Fundamento do tratamento | 10 bases (art. 7º); dado sensível, rol próprio (art. 11) | 6 bases (art. 6º); categorias especiais (art. 9º) | não exige base legal; exige aviso, finalidade compatível e coleta "razoavelmente necessária e proporcional" |
| Consentimento | livre, informado, inequívoco, específico; revogável | idem, com ônus da prova do controlador; "tão fácil de retirar quanto de dar" (art. 7(3)) | exigido em casos pontuais (ex.: venda/compartilhamento de dado de menor de 16 anos; dado sensível para uso além do permitido) |
| Direitos do titular | art. 18: acesso, correção, anonimização, portabilidade, eliminação, informação sobre compartilhamento, revogação, oposição | arts. 15–22: acesso, retificação, apagamento, restrição, portabilidade, oposição, decisão automatizada | saber, apagar, corrigir, optar por não vender/compartilhar, limitar uso de dado sensível, não sofrer discriminação por exercer direito |
| Prazo para atender | resposta simplificada imediata e declaração completa em 15 dias (art. 19) | 1 mês, prorrogável por até 2 meses em caso complexo (art. 12(3)) | confirmar o recebimento em 10 dias úteis; responder em 45 dias, prorrogáveis por mais 45 |
| Incidente com risco | comunicar autoridade e titulares; regulamento da ANPD fixa 3 dias úteis | autoridade em até 72 horas (art. 33); titulares "sem demora injustificada" se alto risco (art. 34) | lei de notificação de violação de cada estado (prazos variam); a CCPA dá ação privada por vazamento de certos dados |
| Encarregado / DPO | encarregado (art. 41), com dispensa para pequeno porte por resolução | DPO obrigatório em casos do art. 37 (autoridade pública, monitoramento sistemático em larga escala, dado sensível em larga escala) | não exige DPO; exige canal(is) de pedido (negócio só online pode oferecer só e-mail) |
| Transferência internacional | art. 33: adequação, cláusulas-padrão da ANPD, consentimento específico etc. | capítulo V: decisão de adequação, cláusulas contratuais padrão, regras corporativas; EUA via Data Privacy Framework para quem aderiu | sem restrição geral; exige contrato com prestador/terceiro e limites de uso |
| Cookies e rastreio | guia da ANPD: consentimento prévio para cookie não essencial | Diretiva ePrivacy (art. 5(3)) + guias das autoridades: consentimento prévio, recusar tão fácil quanto aceitar | opt-out de "venda/compartilhamento" (inclui publicidade comportamental): link visível e **respeito ao sinal GPC** (Global Privacy Control) |
| Menores | art. 14 (melhor interesse; consentimento de um dos pais para criança); ECA Digital para serviço de acesso provável | art. 8: idade de consentimento digital de 13 a 16 anos conforme o país; no Reino Unido, Age Appropriate Design Code | opt-in para venda/compartilhamento de dado de menor de 16; COPPA (federal) para menor de 13 |
| E-mail marketing | descadastro gratuito e facilitado; sem lei específica de e-mail marketing | ePrivacy art. 13 / PECR no Reino Unido: consentimento prévio, com exceção para cliente existente ("soft opt-in") | CAN-SPAM (federal): opt-out funcional, endereço físico, cabeçalho verdadeiro |
| Sanção (ordem de grandeza) | até 2% do faturamento do grupo no Brasil, limitado por infração (valor fixado em lei) | até 20 mi de euros ou 4% do faturamento mundial (o maior) | multa por violação fixada em lei e reajustada; ação privada limitada |

## 4. Outras leis frequentes (confirmar o texto vigente)

| Mercado | Lei geral (nome usual) | O que costuma pesar |
| --- | --- | --- |
| Portugal e demais países da UE | GDPR + lei nacional de execução | consentimento prévio para cookie; autoridade nacional (ex.: CNPD em Portugal) |
| Reino Unido | UK GDPR + Data Protection Act 2018; PECR para comunicação eletrônica | ICO; idêntico ao GDPR no essencial, com regras próprias de transferência |
| Canadá | PIPEDA (federal), leis provinciais (ex.: Quebec, Lei 25); CASL para e-mail | consentimento forte; notificação de incidente com "risco real de dano significativo" |
| EUA (fora da Califórnia) | mosaico de leis estaduais (ex.: Virgínia, Colorado, Texas) e leis setoriais (saúde, crianças, finanças) | modelo de opt-out com variações; muitas exigem aceitar GPC; confira o estado de cada cliente |
| México | lei federal de proteção de dados de particulares | aviso de privacidade obrigatório; direitos ARCO (acesso, retificação, cancelamento, oposição) |
| Argentina, Colômbia, Chile, Peru, Uruguai | lei geral de cada país (a do Chile foi reformada recentemente) | registro de bases de dados em alguns países; consentimento forte |
| África do Sul, Angola, outros países africanos | leis gerais recentes (ex.: POPIA na África do Sul) | autoridade própria; transferência internacional sujeita a regras |
| Austrália, Singapura, Japão, Índia | Privacy Act, PDPA, APPI, DPDP Act | aviso, consentimento e regras de transferência com variações importantes |

Para qualquer linha acima, o próximo passo é o mesmo: abrir a fonte oficial da autoridade, conferir a versão vigente e registrar a data da consulta no documento da decisão.

## 5. O que fazer com isto no trabalho

1. **Escreva o enquadramento em três linhas** no início de qualquer entrega de privacidade: mercados atendidos · lei(s) aplicáveis · o que foi assumido e não conferido.
2. **Cite o artigo da lei do mercado em questão**, nunca da lei de outro país por conveniência.
3. **Política de privacidade e banner são decisão do usuário** e saem em versão por mercado só quando a diferença é material (direitos específicos de Califórnia, aviso de transferência, dados do DPO/representante local).
4. Pedido do titular, incidente e fornecedor: o **prazo mais curto entre os mercados atendidos** vira o prazo interno do processo.
