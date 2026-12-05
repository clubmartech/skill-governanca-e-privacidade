# Interface — governanca-e-privacidade

**Quando entra:** Governança, acesso, risco, qualidade de dados, privacidade por jurisdição (LGPD, GDPR, CCPA/CPRA ou a lei do seu mercado) e uso de imagem: base legal ou aviso para e-mail e lead, consentimento e cookie, política e termos, retenção, direitos do titular, autorização de imagem, acesso e offboarding, catálogo leve de dados, segredo achado em acervo. Use para "privacidade", "base legal", "consentimento", "cookie", "termos de uso", "dado pessoal", "posso usar essa imagem", "quem tem acesso a", "revogar acesso", "vazou", "risco". NÃO use para o número em si (`dados-e-metricas`) nem infraestrutura de e-mail (`infra-web`).

**Recebe:** dado ou operação, titulares, finalidade e responsabilidades

**Entrega:** orientação contextual de acesso, privacidade e tratamento

**Fronteira:** Aplica o método transferível. Contexto específico vem das referências; uma peça de canal usa a skill de produção do canal, quando houver. Não reabre decisões nem amplia a autorização.

## Componentes de contexto

Os caminhos abaixo são relativos à pasta desta skill (as skills da suíte ficam lado a lado na pasta de skills); se a skill citada não estiver instalada, siga sem ela. Abra somente o componente necessário ao pedido. A instrução atual do usuário e as permissões do ambiente prevalecem sobre estes contratos.

- **Contrato comum** — `../roteador-de-skills/references/interfaces/contrato.md`. Para preservar objetivo, autorização, fontes e passagem de trabalho.
- **Interlocutor** — `../roteador-de-skills/references/interfaces/interlocutor.md`. Ao conversar com o usuário ou distinguir interlocutor de autor da peça.
- **Ambiente e ferramentas** — `../roteador-de-skills/references/interfaces/ambiente.md`. Antes de escolher conector, CLI, configuração ou agendador.
- **Aprendizados e memória** — `../roteador-de-skills/references/interfaces/aprendizado.md`. Quando uma descoberta puder alterar memória, documentação ou skill.
- **Crenças e princípios documentados** — `../roteador-de-skills/references/interfaces/crencas.md`. Quando uma afirmação representar opinião, convicção, posicionamento ou limite.
- **Evidência de mercado e decisão** — `../roteador-de-skills/references/interfaces/mercado.md`. Quando conteúdo, planejamento, análise ou sistema depender de mercado, comportamento, oferta ou delegação de tarefas; dispensar pesquisa em tarefa simples.

## Relações

- **Se o processo precisar ser conectado a sistemas → automacoes-integracoes** (`propria:automacoes-integracoes`). Entregue: orientação contextual de acesso, privacidade e tratamento; decisões, fontes, restrições e pendências preservadas. Localização: `../automacoes-integracoes/SKILL.md`.
- **Se for necessário obter diagnóstico e correção de infraestrutura com evidência → infra-web** (`propria:infra-web`). Entregue: orientação contextual de acesso, privacidade e tratamento; decisões, fontes, restrições e pendências preservadas. Localização: `../infra-web/SKILL.md`.

## Passagem e verificação

Passe objetivo, fatos com fonte, decisões já tomadas, artefatos, restrições e pendências. Reutilize o briefing; pergunte somente o que ainda muda materialmente a execução. Encaminhamento não é autorização para delegar a outro agente, publicar, enviar, gastar ou alterar outro sistema.

Aplicar regras pertinentes ao caso e preservar autorização existente; não criar uma aprovação por mera palavra-chave.

A skill seguinte preserva a distinção entre fato, hipótese, exemplo e proposta. Memória pessoal, voz assinada e fatos do negócio permanecem nas respectivas fontes.
