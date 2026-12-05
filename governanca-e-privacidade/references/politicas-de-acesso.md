# Políticas de acesso e offboarding

Referência da skill `governanca-e-privacidade`. Abra quando a pergunta for "quem tem acesso a", "revoga o acesso", "alguém saiu", "2FA", "quem pode apagar isso".

Escrito para a escala que a maioria dos projetos de marketing tem, porque **toda skill pública de IAM assume AWS, Azure ou Okta**: uma pessoa dona, alguns colaboradores, uma pasta compartilhada e um punhado de contas SaaS. O risco também é outro — e é maior, porque não existe camada que segure erro.

## O princípio que resolve 80%

**Acesso é por pessoa, com o menor papel que resolve, e sai no dia em que a pessoa sai.**

Conta compartilhada quebra os três: não dá para saber quem fez, não dá para dar menos, e não dá para revogar sem trocar a senha de todos.

## Inventário — o que existe e o que falta decidir

Preencha por categoria, com os sistemas do projeto (`governanca.registro_de_acessos`). A coluna "o que precisa ser decidido" é a tarefa; enquanto ela estiver vazia, não existe política — existe hábito.

| Categoria (exemplos) | Como o acesso costuma funcionar | O que precisa ser decidido |
| --- | --- | --- |
| **CMS / site** (WordPress, Webflow, Shopify, Ghost) | papéis nativos (admin, editor, autor) | quantos admins? quem é só editor? 2FA ativo? |
| **Hospedagem / servidor** (painel + SSH) | conta do painel + chave SSH | quem tem a chave? códigos de recuperação fora da pasta compartilhada? |
| **E-mail e suíte de trabalho** (Google Workspace, Microsoft 365) | conta do dono + contas de equipe | há outras contas? delegação de caixa? |
| **Analytics, tag manager, search console** | permissão por e-mail | acesso individual ou conta compartilhada? |
| **Data warehouse** (BigQuery, Snowflake, Postgres) | usuário, conta de serviço, chave | chave de serviço guardada fora da pasta; usar login pessoal onde for possível; rotacionar |
| **Plataformas de anúncio e redes** (Google Ads, Meta, LinkedIn) | gerenciador de negócios, papéis | quem é admin do negócio? parceiro/agência com acesso expirado? |
| **Conectores OAuth e ferramentas de produtividade** (Notion, automação, IA) | autorização por conta | revisão periódica do que está autorizado |
| **Pasta compartilhada** (Drive, Dropbox, SharePoint) | permissão por pasta | quem pode apagar? há backup fora dela? |
| **Registrador de domínio** | conta do domínio | é o ativo mais crítico e o menos discutido |
| **Plataforma de pagamento / infoproduto** (Stripe, Hotmart, Kajabi, Gumroad) | papéis e chaves de API | quem acessa saque e reembolso? webhook assinado? |

### Script de terceiro é acesso ao site

Teste A/B, analytics, pop-up, chat e tag de anúncio rodam no navegador do visitante com a confiança do código próprio. Já houve incidente público em que um terceiro explorou falha de uma plataforma de experimentação e escreveu JavaScript malicioso no código de projetos de clientes, servido pelo CDN oficial do fornecedor: troca de carteira de cripto e captura de cartão digitado em campo do próprio site. A lição geral:

- **Inventário de scripts de terceiros** do site com: quem pediu, para quê, quem pode editar o código no painel do fornecedor (usuários, tokens de API, integrações com escrita) e data da última revisão. Entra na rotina trimestral abaixo; script sem dono sai.
- **Conta de fornecedor de tag com permissão de escrita** recebe o mesmo tratamento de painel do site: 2FA, acesso individual, revogação no offboarding, troca de credencial após incidente do fornecedor.
- **CSP** limitando origem de script (`script-src`) e destino de dados (`connect-src`), sem `unsafe-eval` quando possível, com relatório ligado. Fornecedor que exige `unsafe-eval` é risco a registrar.
- Campo de cartão só em iframe do meio de pagamento, nunca em campo do próprio site.
- Em incidente do fornecedor: abrir o código personalizado de cada projeto, procurar o que não foi escrito pela equipe e tratar sessão e cartão do dia como potencialmente expostos.

## Os quatro papéis que bastam

Não invente matriz de 12 perfis. Para uma operação de pequeno ou médio porte:

| Papel | O que pode | Exemplo |
| --- | --- | --- |
| **Dono** | tudo, inclusive faturamento e domínio | fundador ou responsável legal. **Uma pessoa** (com substituto nomeado) |
| **Operador** | publica, edita, mexe em conteúdo e campanha | quem produz |
| **Colaborador** | cria rascunho, não publica | freelancer de conteúdo |
| **Leitor** | vê relatório e acervo | consultor, parceiro |

Regra: quem não precisa publicar, não recebe permissão de publicar. Colaborador com acesso de admin é o padrão de falha mais comum em CMS.

## O que exige 2FA sem exceção

Domínio · hospedagem · conta de e-mail/suíte de trabalho · admin do CMS · qualquer conta com meio de pagamento · gerenciador de senhas.

Perder o domínio ou a conta de e-mail é o único cenário que derruba a operação inteira e não tem desfazer rápido — o e-mail é o que recupera todo o resto. Prefira chave de segurança ou aplicativo autenticador a SMS.

## Offboarding — o checklist que ninguém faz na hora

É o ponto que mais falha, porque acontece num dia atarefado. **No mesmo dia:**

1. Remover da **pasta compartilhada** (é onde está tudo).
2. Remover do CMS — ou rebaixar para leitor, se o histórico de autoria precisa ficar.
3. Remover de analytics, tag manager, search console, plataformas de anúncio e ferramentas de produtividade.
4. **Rotacionar** o que estava na máquina dela: chave SSH, `.env`, token de API, senha compartilhada.
5. Suspender a conta de e-mail (não apagar — transferir a caixa).
6. Conferir se alguma automação ou workflow roda com a credencial dela.

O passo 4 é o que se esquece. Remover o acesso não invalida a chave que já foi copiada.

## Rotina trimestral, 20 minutos

- Listar acesso por sistema e comparar com quem trabalha no projeto hoje.
- Conferir 2FA nos sistemas críticos.
- Revisar conector OAuth autorizado e revogar o que não se usa.
- Confirmar que existe **um** backup fora da pasta compartilhada.
- Rodar a varredura de segredos do projeto (se houver; senão, busca por `.env`, `*.pem`, `*recovery*`, chaves de API na pasta) e exigir resultado zero.

## Backup — o acesso que protege de você mesmo

A pasta compartilhada não é backup: quem tem acesso pode apagar, e a lixeira tem prazo. O que precisa existir em cópia fora dela:

| O quê | Por quê |
| --- | --- |
| O produto e seus materiais (aulas, escopo, transcrições, entregáveis) | é o que se vende |
| Identidade da marca e o registro de marca | ativo intangível que não se refaz |
| Banco e uploads do site | o site inteiro |
| A camada de automação e de IA (prompts, skills, workflows) | é o que faz a operação rodar |

Se o site tem plugin ou serviço de backup instalado, confirmar **para onde** ele manda e **quando foi o último** é diferente de saber que ele existe. Teste a restauração ao menos uma vez.

## Registro de acesso concedido

Uma linha por concessão, no registro de acessos do projeto (`governanca.registro_de_acessos`, fora da pasta compartilhada se tiver dado sensível): quem · qual sistema · qual papel · quem autorizou · quando · quando revisar. Sem isso, "quem tem acesso a quê" é resposta de memória — e memória não sobrevive a seis meses nem a uma troca de time.
