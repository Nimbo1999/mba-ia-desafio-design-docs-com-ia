# Sobre o processo do desafio

Pacote de design docs do **Sistema de Webhooks de Notificação de Pedidos**, produzido a partir da transcrição de uma reunião técnica e do código de um Order Management System (OMS).

## Ferramentas de IA utilizadas

| Ferramenta | Papel no processo |
| --- | --- |
| **Claude Code** | Ambiente principal: leitura do código e da transcrição, criação das skills, escrita e revisão dos documentos |
| **Claude Sonnet (5.5 e 5.6)** | Escrita dos ADRs, FDD e PRD, primeiras revisões e ajustes finais do tracker e dos ADRs |
| **Claude Opus (5.5 e 5.6)** | Exploração inicial do código (`CLAUDE.md`), skill de PRD, revisão final entre os documentos e primeira versão deste README |
| **Skills do projeto** ([`.claude/skills/`](.claude/skills/)) | Uma por tipo de documento: `to-adr`, `to-rfc`, `to-fdd`, `to-prd` e `to-tracker`. Definem seções, IDs, limites e a conferência final |
| **Plugin Superpowers** (`writing-skills`) | Apoio na escrita das skills de RFC, FDD e PRD |

## Workflow adotado

A ideia foi não pedir os documentos direto. Primeiro criei uma skill para cada tipo de documento e só depois usei essas skills para escrever. Assim, as regras ficam em um arquivo versionado e valem para qualquer sessão, sem repetir instruções a cada prompt.

1. **Regras do tracker e dos ADRs.** Comecei pela skill do tracker, porque ela define o catálogo de IDs que os outros documentos usam. Depois veio a skill de ADR.
2. **Exploração do código.** Usei o `/init` para mapear stack, arquitetura e padrões no [`CLAUDE.md`](CLAUDE.md), que é carregado em toda sessão. Pedi para desconsiderar o `README.md` e a `TRANSCRICAO.md`, para a memória descrever só o projeto.
3. **Skills de RFC, FDD e PRD.** Cada uma traz as seções obrigatórias e um exemplo fictício de outro domínio, como few-shot.
4. **ADRs.** Pedi que o agente lesse a transcrição e o código e propusesse a lista de ADRs para eu revisar. Só depois da revisão, agentes em paralelo escreveriam um ADR cada.
5. **RFC → FDD → PRD.** Cada documento se apoia nos anteriores. O PRD ficou por último por ser uma consolidação em nível de produto.
6. **Tracker em paralelo.** As skills pedem a atualização do tracker sempre que um documento é criado ou alterado, então ele cresceu junto com o pacote.
7. **Revisão final.** Uma revisão cruzando todos os documentos, seguida de uma sessão de ajustes com instruções próprias ([`ajustes-finais-tracker-e-adrs.md`](prompts/ajustes-finais-tracker-e-adrs.md)).

O ciclo de cada documento foi: **ajustar a skill → gerar → revisar contra as fontes → corrigir → atualizar o tracker**.

## Prompts customizados

Os prompts guardados estão em [`prompts/`](prompts/). Os três abaixo estão reproduzidos como foram escritos.

### 1. Escrita dos ADRs

Define um papel para o agente, exige a leitura das fontes e cria uma **parada para revisão** antes da escrita. Também impede a leitura do `README.md`, que na época era o enunciado, para que as decisões viessem da reunião e não da lista pronta do desafio.

````markdown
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
````

Arquivo completo: [`prompts/criando-adrs.md`](prompts/criando-adrs.md)

### 2. Criação da skill de tracker

Trecho final do prompt. Os itens 5 e 6 fazem o tracker acompanhar cada documento e evitam que o agente crie um segundo arquivo.

````markdown
Crie uma skill que define o processo de criação de um documento Tracker que siga os requisitos acima. Requisitos para a skill:

1. A skill deve ser clara e deve seguir os requisitos do documento Tracker.
2. O documento Tracker deve possuir todas as seções obrigatórias.
3. O agente deve consultar o código existente e a transcrição da reunião antes de escrever o Tracker.
4. Evite palavras complexas e mantenha os padrões de uma leitura rápida e de fácil entendimento.
5. Essa skill deve ser invocada sempre que o agente estiver escrevendo um dos seguintes documentos:
 a. PRD
 b. RFC
 c. FDD
 d. ADR
6. Caso um documento desse tipo ja existir, a criação de um novo documento não deve ser feita. Utilize o documento existente realizando a atualização do mesmo para adicionar/remover/atualizar conteúdos desse documento.
````

Arquivo completo: [`prompts/criacao-da-skill-de-tracker.md`](prompts/criacao-da-skill-de-tracker.md)

### 3. Criação da skill de FDD

Trecho final do prompt. As skills de RFC e PRD seguiram o mesmo modelo: exemplo como few-shot e uma descrição que permite ao agente acionar a skill sozinho.

````markdown
Crie uma skill que define o processo de criação de um documento FDD que siga os requisitos apontados acima e os seguintes items:

1. A skill deve ser clara e deve seguir os requisitos do documento FDD.
2. O documento FDD deve possuir todas as seções obrigatórias descritas acima.
3. Evite palavras complexas e mantenha os padrões de uma leitura rápida e de fácil entendimento.
4. Adicione um exemplo ou template simples de um documento FDD como uma forma de few-shot prompting para o agente.
5. Utilize a skill /superpowers:writing-skills para escrever a skill.
6. A skill deve ser escrita no projeto, em `.claude/skills/to-fdd/SKILL.md`.
7. A skill deve ser invocada no chat automaticamente caso o usuário mencionar que precisa criar um document FDD, portando adicione uma descrição da skill que ajude com esse recurso
````

Arquivo completo: [`prompts/criacao-da-skill-de-fdd.md`](prompts/criacao-da-skill-de-fdd.md)

## Iterações e ajustes

Foram **6 rodadas principais** de correção até o resultado atual. Os commits indicados mostram o que mudou em cada uma.

### 1. Skills permissivas demais (`6b779aa`, `6141778`, `5b82c01`)

As primeiras versões das skills de RFC, FDD e PRD não cobravam tudo o que o desafio exige. A de RFC, por exemplo, aceitava qualquer alternativa "real", mesmo que não tivesse sido discutida. Antes de gerar cada documento, ajustei a skill correspondente. As de RFC e PRD passaram a exigir origem na transcrição ou no código, e as três ganharam os mínimos do enunciado, como 2 questões em aberto e 2 links para ADRs no RFC, 4 endpoints no FDD e 8 requisitos funcionais no PRD.

### 2. RFC superficial sobre os riscos (`a731544`)

A primeira versão do RFC não tratava problemas que só aparecem ao cruzar a proposta com o código, e o tracker não tinha nenhuma linha com fonte `CODIGO`. A revisão acrescentou 9 questões em aberto (`RFC-QA-06` a `RFC-QA-14`), entre elas:

- o cadastro público de usuário aceita o papel `ADMIN`, então exigir `ADMIN` no replay não protege o endpoint;
- não há vínculo entre usuário e cliente;
- o logger não mascara o campo `secret`.

O RFC também passou a avisar que um retry pode quebrar a ordem dos eventos de um mesmo pedido.

### 3. FDD com lacunas para quem vai implementar (`c37be8d`)

A primeira versão deixava perguntas sem resposta para o desenvolvedor: como remover um webhook sem quebrar os eventos que apontam para ele, o que responder a um replay repetido e de onde vem o payload do histórico de envios. A revisão respondeu a esses pontos, mas marcou como **proposta ou decisão do FDD** o que a reunião não discutiu, como o soft delete e o 409 no replay. O tamanho do lote do worker, que a reunião não definiu, virou item pendente em vez de um número inventado.

A conta da meta de 10 segundos também foi corrigida: ela somava 2 s de polling com um timeout de 10 s, o que já passa da meta.

### 4. PRD com itens no lugar errado (`759c76a`)

O limite de 64 KB estava como requisito funcional e virou não funcional (`PRD-NFR-10`). O prazo da revisão de segurança estava como requisito não funcional e virou restrição (`PRD-RESTR-05`). Também saíram termos de implementação, e os critérios vagos ficaram verificáveis: "todos os campos combinados" virou a lista dos campos.

### 5. Inconsistências entre os documentos (`b6c5d6b`)

A revisão final cruzou o pacote inteiro com a transcrição e o código. Exemplos do que foi corrigido:

- o PRD ligava o risco de perder a Atlas ao fim de novembro, mas na reunião o risco está ligado ao fim do trimestre;
- o FDD previa o erro `WEBHOOK_INVALID_URL`, mas o middleware `validate` transforma todo `ZodError` em `VALIDATION_ERROR`. O documento passou a explicar como lançar o código certo;
- o RFC tratava a origem do `customer_id` como dúvida, mas a reunião já tinha decidido que ele vem na requisição.

### 6. Cobertura do tracker menor do que parecia (`895dad5`)

O tracker indicava 100%, mas contava só os itens que já tinham ID. Riscos, códigos de erro e métricas somavam 36 itens de fora, o que levava a cobertura real para 80%, no limite do critério. Todos ganharam ID e linha. Na mesma rodada:

- foi criado o ADR-008, sobre o reuso dos padrões do projeto, a única das 6 decisões principais que estava sem ADR;
- o ADR-003 passou a dizer que o limite de 5 tentativas conta só os retries, sem o envio inicial;
- o efeito do retry na ordem dos eventos, antes descrito como "limitação aceita", passou a constar como ponto a confirmar.

**Resultado:** 184 de 185 itens têm linha no tracker (99,5%), sendo 161 com fonte `TRANSCRICAO` (88%) e 23 com fonte `CODIGO`. O único item sem linha é a alternativa `ADR-008-ALT-01`: ela é plausível, mas não foi discutida na reunião, então não tem fonte para citar.

## Como navegar a entrega

Ordem sugerida de leitura, do problema para a implementação:

| Ordem | Documento | O que responde |
| --- | --- | --- |
| 1 | [`docs/PRD.md`](docs/PRD.md) | Por que fazer e o que entra no escopo? |
| 2 | [`docs/RFC.md`](docs/RFC.md) | Como pretendemos resolver e o que ainda está em aberto? |
| 3 | [`docs/adrs/`](docs/adrs/) | Por que cada decisão foi tomada? |
| 4 | [`docs/FDD.md`](docs/FDD.md) | Como construir, em detalhe? |
| 5 | [`docs/TRACKER.md`](docs/TRACKER.md) | De onde veio cada item? |

Para conferir a origem de um item, busque o ID dele (ex.: `PRD-FR-04`) no tracker. A coluna "Localização" aponta a fala na [transcrição](TRANSCRICAO.md) ou o arquivo no código.

### ADRs

- [ADR-001](docs/adrs/ADR-001-outbox-no-mysql.md): Outbox no MySQL para eventos de webhook
- [ADR-002](docs/adrs/ADR-002-worker-unico-separado-com-polling.md): Worker único, em processo separado, com polling da outbox
- [ADR-003](docs/adrs/ADR-003-retry-com-backoff-exponencial.md): Retry de webhooks com backoff exponencial e limite de tentativas
- [ADR-004](docs/adrs/ADR-004-dead-letter-em-tabela-separada.md): Dead letter em tabela separada, com replay manual
- [ADR-005](docs/adrs/ADR-005-assinatura-hmac-sha256-por-endpoint.md): Assinatura HMAC-SHA256 com secret por endpoint
- [ADR-006](docs/adrs/ADR-006-entrega-at-least-once-com-event-id.md): Entrega at-least-once com X-Event-Id
- [ADR-007](docs/adrs/ADR-007-payload-renderizado-na-insercao.md): Payload renderizado e guardado na inserção do evento
- [ADR-008](docs/adrs/ADR-008-reuso-dos-padroes-do-projeto.md): Reuso dos padrões do projeto no módulo de webhooks

### Material de apoio

- [`prompts/`](prompts/): prompts usados na exploração, na criação das skills, na escrita dos ADRs e nos ajustes finais.
- [`.claude/skills/`](.claude/skills/): skills que definem como cada documento é escrito.
- [`CLAUDE.md`](CLAUDE.md): resumo da stack, dos comandos e da arquitetura da aplicação.
