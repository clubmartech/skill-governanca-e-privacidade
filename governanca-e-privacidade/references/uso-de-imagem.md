# Uso de imagem, voz e nome

Referência da skill `governanca-e-privacidade`. Abra quando a pergunta for "posso usar essa imagem", depoimento, foto de cliente ou aluno, rosto em peça, ou imagem de IA que lembra alguém.

**Não é parecer jurídico.** Organiza a prática e diz quando chamar advogado. A lei de imagem é **local e muda muito de país para país**: o método abaixo vale em qualquer mercado; os fundamentos legais vêm de `mercado.paises`.

## Por que isto precisa estar escrito

A exposição do negócio é real em qualquer operação que use pessoas em material comercial: rosto do fundador ou do professor em conteúdo gravado, depoimentos de clientes em página de venda, fotos profissionais, banco de imagens e imagens geradas por IA. A resposta a "posso usar?" precisa ser sempre a mesma pergunta: **quem é a pessoa, para que uso, com que autorização, até quando.**

## O que costuma proteger a imagem (exemplos por jurisdição)

| Jurisdição | Fundamentos que costumam aparecer (confirmar texto vigente) |
| --- | --- |
| Brasil | Constituição, art. 5º, X (imagem como direito da personalidade); Código Civil, art. 20 (pode proibir uso para fim comercial sem autorização); Súmula 403 do STJ (uso para fim econômico sem autorização gera dano moral, mesmo sem ofensa e sem prova de prejuízo); LGPD (imagem e voz de pessoa identificável são dado pessoal); ECA e ECA Digital (menor exige autorização de responsável) |
| UE / EEE | GDPR (imagem e voz identificáveis são dado pessoal; dado biométrico quando tratado para identificar a pessoa) + direitos da personalidade nacionais (ex.: direito à imagem no Código Civil francês e em Portugal; exigência de consentimento para divulgar retrato na lei alemã de direitos autorais de obras de arte e fotografia) |
| Reino Unido | não há direito geral de imagem; entram UK GDPR, uso indevido de informação privada e a regra de publicidade enganosa (endosso falso) |
| EUA | *right of publicity* (direito de publicidade), de lei estadual: uso do nome, imagem, voz ou semelhança para fim comercial sem consentimento; alcance, prazo e pós-morte variam por estado; vários estados já tratam voz e réplica digital gerada por IA |
| Outros mercados | confira a lei geral de proteção de dados e o código civil local; na dúvida, trate como o mais exigente dos acima |

**A consequência que atravessa as jurisdições:** uso **comercial** sem autorização é o cenário de maior risco, e "não teve ofensa" raramente é defesa (no Brasil, é regra expressa da Súmula 403; em outros países o caminho é diferente, mas o risco existe). Página de venda, anúncio e peça de lançamento são uso comercial.

## Matriz de decisão

| Situação | O que se precisa |
| --- | --- |
| Depoimento de cliente em landing page, anúncio, carrossel | autorização **escrita**, com onde, por quanto tempo e a que título; a regra de endosso do país (ex.: depoimento real, comprovável, com conexão material divulgada) vale por cima |
| Cliente ou participante visível em aula ou evento gravado | aviso prévio de gravação **+** autorização. Alternativa melhor: não capturar câmera de participante |
| Foto de terceiro em artigo do blog | banco de imagem com licença arquivada, ou autorização |
| Foto do fundador, professor ou equipe | autorização própria, registrada (o negócio pode mudar de mãos e a pessoa pode sair) |
| Foto real de alguém editada por modelo de imagem | a autorização da foto continua valendo. A imagem pode sair com metadado de procedência e marca d'água invisível do provedor, então não se apresenta como foto sem edição onde isso importa (currículo, imprensa, prova de fato) |
| Imagem de IA que lembra pessoa real reconhecível | **não publicar** |
| Imagem de IA de pessoa fictícia | livre — mas não a apresente como cliente real |
| Menor de idade, em qualquer formato | autorização do responsável + regras de menores do mercado (ver `contratos-e-consumidor.md`) |
| Logo ou marca de terceiro (ex.: print de ferramenta) | uso informativo é aceitável; evocar parceria ou endosso não é |
| Print de conversa (app de mensagem, e-mail, DM) | tarja nome, foto e telefone. Conteúdo de conversa privada é dado de terceiro |

## O que a autorização precisa ter

Autorização genérica e por prazo indeterminado é a que mais gera problema depois — e é a que a maioria coleta.

| Campo | Por que não pode faltar |
| --- | --- |
| Quem autoriza | nome completo e um identificador |
| O que é autorizado | imagem · voz · nome · o texto do depoimento — item por item |
| **Onde** | site, redes, **anúncio pago**, material do produto, apresentação comercial. Liste |
| **Por quanto tempo** | prazo definido. "Por tempo indeterminado" é o que se questiona primeiro |
| A que título | gratuita ou remunerada; se houve permuta, diga qual |
| Direito de revogar | como a pessoa pede para sair, e em quanto tempo você remove |
| Data e assinatura | eletrônica serve, com registro de aceite |

## Onde arquivar

**Fora da pasta compartilhada de trabalho.** A autorização contém dado pessoal e uma pasta sincronizada replica em toda máquina com acesso.

Na pasta de gestão do projeto fica apenas um **índice sem o documento** (`governanca.indice_de_autorizacoes_de_imagem`): quem autorizou · o que · onde pode ser usado · até quando · onde está o arquivo assinado. Sem esse índice, em seis meses ninguém sabe se aquele depoimento na home pode continuar lá.

## Quando já há material publicado sem autorização

Ação mínima, na ordem: (1) levantar o que está no ar com pessoa identificável (depoimento, foto de cliente, aula com participante); (2) criar o índice acima; (3) pedir autorização escrita retroativa aos envolvidos, ou retirar a peça; (4) padronizar o formulário para os próximos. Não faça a fila de depoimentos esperar a perfeição: o risco é maior nos itens pagos (anúncio) e nos de menores, comece por eles.

## Direito autoral de conteúdo — o vizinho que confunde

Imagem **de pessoa** é direito de imagem. Imagem **feita por alguém** é direito autoral, e são coisas distintas:

- Foto de banco de imagem: a licença cobre o autor, **não** a pessoa retratada. Modelo com release e licença de uso são dois documentos.
- Trecho de livro ou relatório: citação curta com atribuição é aceitável (a extensão exata varia por país); reproduzir capítulo não é.
- Gráfico de relatório de terceiro: refaça com os dados e cite a fonte; não recorte a imagem.
- Conteúdo gerado por IA a partir de obra de terceiro: o risco não desaparece por ter passado pelo modelo.

Detalhe em [`contratos-e-consumidor.md`](contratos-e-consumidor.md).

## Quando chamar advogado

- A pessoa pediu remoção e há material impresso ou em anúncio pago rodando.
- Uso comercial já aconteceu sem autorização e alguém reclamou.
- Menor de idade envolvido, em qualquer dúvida.
- Contrato de permuta, patrocínio ou parceria com criador.

Nesses casos, o assistente organiza os fatos e para. Não redija defesa nem estime risco jurídico.
