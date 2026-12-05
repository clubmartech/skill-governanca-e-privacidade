# Produto digital, consumidor e direito autoral

Referência da skill `governanca-e-privacidade`. Abra quando o assunto for termos de uso, direito de arrependimento, reembolso, renovação, acesso vitalício, cobrança, menores como público provável, ou uso de obra de terceiro no conteúdo.

**Não é parecer jurídico.** Organiza o que a operação precisa ter escrito e diz onde a dúvida vira caso de advogado. Direito do consumidor e direito autoral são **locais**: as regras abaixo são exemplos por jurisdição (confirmar a versão vigente), e o método vale em qualquer mercado.

## Por que isto importa

Quem **vende produto digital (curso, assinatura, software, comunidade, consultoria) para consumidor pessoa física, pela internet**, ativa de uma vez o direito do consumidor do país do cliente, as regras de responsabilidade por conteúdo e o direito autoral. Se o cliente é pessoa jurídica, boa parte do direito do consumidor sai, mas o contrato passa a pesar mais. Se `mercado.modelo` é B2B, leia a seção de contrato; se é B2C, todas.

## Direito do consumidor — o que costuma se aplicar à venda online

| Tema | O que significa na prática | Exemplos por jurisdição (confirmar) |
| --- | --- | --- |
| **Direito de arrependimento** | prazo para desistir de compra feita à distância, sem motivo, com devolução do valor | Brasil: 7 dias (CDC, art. 49). UE e Reino Unido: 14 dias; para conteúdo digital, o direito pode ser perdido se o consumidor pede acesso imediato e reconhece expressamente a perda. EUA: sem direito geral de arrependimento (a regra federal de 3 dias vale para vendas fora do estabelecimento); vale a política do vendedor e a da plataforma de pagamento |
| **Informação clara e prévia** | preço total, o que está incluído, carga horária ou escopo, formato, prazo de acesso e suporte **antes** da compra | Brasil: CDC art. 6º, III. UE: diretiva de direitos do consumidor. EUA: regras da FTC contra omissão enganosa |
| **A oferta vincula** | o que a página promete integra o contrato: "aulas práticas de cada ferramenta" obriga a entregar | Brasil: CDC art. 30. UE: diretiva de práticas comerciais desleais. EUA: deceptive practices (FTC Act, leis estaduais) |
| **Publicidade enganosa** | promessa de resultado ("você vai faturar X") é o terreno mais arriscado; omitir que algo ainda não existe também | Brasil: CDC art. 37. UE/Reino Unido: autoridade de publicidade (ex.: ASA no Reino Unido) e lei de práticas desleais. EUA: FTC, com guias específicos para alegações de renda |
| **Cláusula abusiva** | proibir o reembolso no prazo legal, ou dar ao vendedor o direito de mudar o produto unilateralmente, tende a ser nula | Brasil: CDC art. 51. UE: diretiva sobre cláusulas abusivas |

**O prazo de arrependimento é de ordem pública:** cláusula que retira o direito é nula em vários países, mesmo aceita pelo cliente. A tensão real de produto digital gravado: o cliente pode consumir tudo no prazo e pedir reembolso. Isso é risco de negócio a mitigar por **liberação progressiva de conteúdo** e por boa seleção de público, não por cláusula — cláusula que remove o direito não vale. Se uma plataforma de pagamento ou de infoproduto (Hotmart, Kajabi, Gumroad, Stripe etc.) vende por você, a garantia dela pode ser **maior** que a do mínimo legal: registre a regra mais favorável ao cliente como a que vale.

## O que precisa estar escrito

| Documento | O que precisa responder |
| --- | --- |
| **Termos de uso / contrato do produto** | o que se vende, prazo de acesso, o que acontece se a plataforma mudar ou encerrar, se há certificado ou garantia, o que é proibido (compartilhar login, redistribuir conteúdo), lei e foro aplicáveis |
| **Política de reembolso** | o prazo legal do mercado + o que vale depois disso (a política própria, se houver) |
| **Política de privacidade** | ver a skill de política de privacidade da jurisdição e [`jurisdicoes-de-privacidade.md`](jurisdicoes-de-privacidade.md) |
| **Política de cookies** | ver as skills de consentimento e cookie |
| **Identificação do vendedor** | razão social, registro empresarial (CNPJ, VAT, EIN etc.), endereço e contato em lugar visível: é exigência de lei de comércio eletrônico em muitos países |

Ordem de prioridade: termos e reembolso primeiro, porque são os que aparecem numa reclamação; cookie depois. Estado de cada documento no projeto: `governanca.*` do contexto.

## Renovação, assinatura e cobrança recorrente

Se o modelo é (ou vira) assinatura (`oferta.preco_e_modelo`):

- Aviso claro **antes** de cada renovação, com valor e data.
- Cancelamento pelo mesmo canal da compra, sem fricção deliberada. Em vários mercados já há regra expressa: leis estaduais americanas de renovação automática e a regra federal de "negative option" (ROSCA), diretivas europeias que passam a exigir função de cancelamento/desistência acessível no próprio site, normas setoriais no Brasil. Confirme o que vale onde você vende.
- Reajuste comunicado com antecedência.
- Nunca mais barreiras para sair do que para entrar. Padrão escuro em cancelamento é o que mais gera autuação de órgão de defesa do consumidor.
- Teste grátis que vira cobrança: mostre valor, data e como cancelar antes da primeira cobrança.

## Responsabilidade por conteúdo de terceiro e guarda de logs

Se o site recebe comentário, avaliação ou upload de usuário:

| Ponto | Exemplos por jurisdição (confirmar) |
| --- | --- |
| Responsabilidade por conteúdo de terceiro | Brasil (Marco Civil da Internet): responsabilidade só após ordem judicial de remoção, mas notificação extrajudicial obriga a analisar. UE (Digital Services Act): mecanismo de notificação e ação, com resposta fundamentada. EUA: isenção do art. 230 e procedimento de notificação de direito autoral (DMCA), com agente registrado |
| Guarda de registro de acesso | Brasil: aplicação de internet deve guardar log de acesso por 6 meses, sob sigilo. Em outros mercados, prazos de retenção vêm da lei de dados e de sigilo: confirme |
| Sigilo da comunicação | não inspecionar nem repassar conteúdo de comunicação de usuário sem base legal |

Se o site tem comentário aberto, ter um canal de denúncia e um processo de análise vale mais que a discussão jurídica.

## Menores e serviço de "acesso provável"

Várias jurisdições passaram a regular o serviço digital que **crianças e adolescentes provavelmente acessam**, mesmo que o produto seja para adultos:

| Jurisdição | O que olhar (confirmar) |
| --- | --- |
| Brasil | ECA Digital (Lei 15.211/2025, em vigor desde 17/03/2026, regulamentada pelo Decreto 12.880/2026), com a ANPD como autoridade |
| UE | art. 8º do GDPR (idade de consentimento digital de 13 a 16 conforme o país) e o Digital Services Act (proteção de menores em plataformas) |
| Reino Unido | Age Appropriate Design Code (ICO) |
| EUA | COPPA (menor de 13 anos, consentimento parental verificável) e leis estaduais sobre design para menores |

**Exemplo detalhado: Brasil.** O guia orientativo da ANPD sobre fornecedores de produtos e serviços de TI (v1.0, out/2026) diz que a lei alcança produto ou serviço de TI direcionado a crianças e adolescentes ou de **acesso provável** por eles (probabilidade de uso + facilidade de acesso + significativo grau de risco). Para oito categorias o acesso provável é **presumido** e o teste é, em regra, desnecessário: redes sociais · lojas de aplicações · sistemas operacionais · serviços com controle editorial · jogos eletrônicos · conteúdo adulto · sistemas de geração de conteúdo e interação por instruções em linguagem natural (IA generativa) · e-commerce que intermedeia produto ou serviço proibido a menores.

Como aplicar em qualquer mercado:

1. Antes de lançar produto, ferramenta ou chat, confira se ele cai em categoria de acesso presumido do mercado. Fora delas, rode o teste da lei local (probabilidade de uso + facilidade de acesso + grau de risco, onde houver).
2. **Registre a análise** com data e evidência: a autoridade tende a pedir evidência documentada da eficácia das medidas. Público autodeclarado não vincula a autoridade; aferição de idade decorre do enquadramento, não o afasta.
3. Ferramenta web ou chat próprio que gera conteúdo a partir de texto do usuário pode estar na categoria de IA generativa: enquadramento é decisão com o jurídico, não desta skill.
4. Publicidade e design atrativos a crianças são indícios auxiliares no teste, não gatilho sozinhos: revise criativo e interface com isso em mente.
5. Pergunte às plataformas usadas (redes, e-commerce, lojas de app) como elas tratam o próprio enquadramento.

## Direito autoral no conteúdo

O que um negócio de conteúdo publica todo dia esbarra nisto (Brasil: Lei 9.610/1998; UE: diretivas de direito autoral e exceções nacionais; EUA: *fair use*, avaliado caso a caso; confirmar a regra do país):

| Uso | Regra prática |
| --- | --- |
| **Citação** de livro ou relatório | em geral permitida para estudo e crítica, **curta**, com autor e obra identificados. Não é permitido reproduzir capítulo |
| **Gráfico ou tabela** de relatório de terceiro | refaça com os dados e cite a fonte. Não recorte a imagem |
| **Dado de mercado** | número é fato, não obra — mas **cite a fonte e o ano**, que é boa regra editorial de qualquer forma |
| **Imagem de banco** | licença arquivada. E licença de autor ≠ autorização da pessoa retratada (ver [`uso-de-imagem.md`](uso-de-imagem.md)) |
| **Trilha de áudio e fonte tipográfica** | só com licença arquivada (royalty-free ou comprada), com a licença junto do arquivo |
| **Conteúdo gerado por IA** | o risco de derivar de obra protegida não desaparece por ter passado pelo modelo. Não peça "no estilo de <autor vivo>" |
| **Material do próprio produto** | é obra do negócio. Os termos precisam proibir redistribuição, e a proibição precisa estar escrita para valer |

Relatórios e livros de terceiros servem para **fundamentar**, não para reproduzir: dado com fonte e ano, no texto, refeito na sua forma.

## Quando chamar advogado

- Redigir ou revisar termos, contrato e política de reembolso — **antes de publicar**.
- Notificação extrajudicial, reclamação em órgão de defesa do consumidor, ou pedido de remoção de conteúdo.
- Modelo de cobrança recorrente, ou venda para pessoa jurídica com nota e contrato.
- Venda em mercado novo (as regras acima mudam).
- Uso de obra de terceiro em que a resposta não é obviamente "sim, com citação".

Nesses casos o assistente organiza os fatos, monta a minuta se pedirem, e **diz que precisa de revisão jurídica antes de publicar**. Não estima risco nem afirma conformidade.
