Você é um arquiteto de software especializado em Typescript, banco de dados relacional, comunicação asyncrona de serviços, e sobre princípios e conceitos de engenharia de software, como por exemplo, SOLID, KISS, DRY, YAGNI.

Faça a leitura do arquivo @TRANSCRICAO.md e realizar uma investigação no código do sistema atual em @src/ , @prisma/ , @tests/ , @.env.example, @.eslintrc.json , @docker-compose.yml , @package.json . O arquivo `TRANSCRICAO.md` contém uma transcrição de uma reunião técnica feita entre 5 participantes do projeto OMS. Nessa reunião, foi discutida a implementação de um novo sistema de webhooks de notificação de pedidos.

Seu objetivo como arquiteto de software é de entender o que foi discutido e avaliar as condições atuais do sistema para escrever ADRs para documentar quais serão as decições arquiteturais que precisamos realizar no sistema para a implementação do novo sistema de webhooks de notificação de pedidos.

Leia a transcrição com atenção, pois, existe a possibilidade da criação de mais de 5 ADRs com base no que foi discutido.

Sugiro que o agente se organize para seguir os seguintes passos:

1. Leitura do arquivo `TRANSCRICAO.md`
2. Investigação do código do projeto @src/ , @prisma/ , @tests/ , @.env.example, @.eslintrc.json , @docker-compose.yml , @package.json, **IMPORTANTE** Não leia o arquivo `README.md`.
3. Interpretação do que foi discutido na reunião para pontuar ao menos 5 ADRs.
4. Sugerir quais serão os ADRs que você vai escrever para eu fazer uma revisão.
5. Após a revisão da proposta, dispare agentes em parallelo utilizando o modelo Sonnete 5.5 para que cada um escreva um ADR utilizando a skill /to-adr
6. Garanta que cada agente fique ciente de que outros agentes também estão trabalhando em paralelo com seus outros ADRs, portanto, devem ficar atentos quando forem atualizar o arquivo tracker, para que não aconteça nenhum problema de um agente tentar escrever o arquivo ao mesmo tempo que outro.

---

Modelo utilizado: Sonnet 5.5
Plataforma: Claude Code
