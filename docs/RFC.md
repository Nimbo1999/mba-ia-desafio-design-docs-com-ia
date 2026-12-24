# RFC — Webhooks de notificação de status de pedidos

## Metadados

| Campo | Valor |
| --- | --- |
| Autor | Larissa (Tech Lead) |
| Status | Em revisão |
| Data | 2026-12-24 |
| Revisores | Marcos (Product Manager), Bruno (Engenheiro Pleno, time de Pedidos), Diego (Engenheiro Sênior, time de Plataforma), Sofia (Engenheira de Segurança) |

## Resumo (TL;DR)

Clientes B2B consultam `GET /orders` de tempos em tempos para saber se um pedido mudou de status. Isso é lento e caro para eles.
Propomos enviar um webhook assinado ao cliente a cada mudança de status. O evento é gravado na mesma transação da mudança, e um worker separado faz o envio.

## Contexto e problema

Hoje três clientes B2B (Atlas Comercial, MaxDistribuição e Nova Cargo) fazem polling em `GET /orders` para acompanhar seus pedidos.
A integração fica lenta e cara, e a Atlas pode migrar para a concorrência se a entrega passar do fim do trimestre.
Para eles, "tempo real" significa avisar em menos de 10 segundos. Só a plataforma envia; os clientes não mandam eventos de volta.
A mudança de status em `OrderService.changeStatus` já é uma transação pesada: atualiza o pedido, grava o histórico e mexe no estoque.
O endpoint do cliente é externo e pode ficar lento ou fora do ar.
A equipe é pequena, e a aplicação só tem o MySQL, sem filas, workers ou notificações externas.
O prazo estimado é de três sprints, com a revisão de segurança incluída no fim.

## Proposta técnica

Ao mudar o status de um pedido, a mesma transação registra um evento em uma outbox no MySQL. Um worker separado lê a outbox e envia o webhook assinado ao cliente.

- **RFC-DEC-01** — Gravar o evento em uma tabela outbox no MySQL atual, na mesma transação da mudança de status. Se a gravação falhar, a mudança é desfeita. Só se grava o evento quando algum webhook do cliente quer aquele status. ([ADR-001](adrs/ADR-001-outbox-no-mysql.md))
- **RFC-DEC-02** — Enviar os eventos por um worker único, em processo separado da API, que consulta a outbox em intervalos curtos. A ordem é garantida só por pedido, enquanto houver um único worker, e o retry pode quebrá-la, ponto ainda a confirmar (veja `RFC-TO-05`). ([ADR-002](adrs/ADR-002-worker-unico-separado-com-polling.md))
- **RFC-DEC-03** — Repetir o envio com backoff exponencial quando falhar, com limite de tentativas e tempo máximo por chamada. Ao esgotar as tentativas, o evento sai da fila. ([ADR-003](adrs/ADR-003-retry-com-backoff-exponencial.md))
- **RFC-DEC-04** — Guardar os eventos esgotados em uma tabela separada (dead letter). Um endpoint exclusivo para `ADMIN` recoloca o evento na fila e registra quem fez o replay. ([ADR-004](adrs/ADR-004-dead-letter-em-tabela-separada.md))
- **RFC-DEC-05** — Assinar o corpo do envio com HMAC-SHA256, com uma secret própria por endpoint, gerada pela plataforma. A secret pode ser rotacionada, e a antiga continua válida por um período de transição. ([ADR-005](adrs/ADR-005-assinatura-hmac-sha256-por-endpoint.md))
- **RFC-DEC-06** — Garantir entrega at-least-once. Cada evento tem um UUID único, enviado em um header, para o cliente deduplicar. ([ADR-006](adrs/ADR-006-entrega-at-least-once-com-event-id.md))
- **RFC-DEC-07** — Renderizar o payload na hora de gravar na outbox e guardá-lo como snapshot do estado do pedido naquele momento. ([ADR-007](adrs/ADR-007-payload-renderizado-na-insercao.md))
- **RFC-DEC-08** — O cliente gerencia seus webhooks pela API: criar, listar, editar e remover, escolhendo quais status quer receber. Também consulta o histórico de entregas. Qualquer usuário autenticado acessa essa configuração. Só https é aceito, e o payload tem tamanho máximo.
- **RFC-DEC-09** — A feature entra como o módulo `src/modules/webhooks`, no mesmo padrão dos módulos atuais. Reaproveita `AppError`, os códigos de erro (com prefixo `WEBHOOK_`), o Pino, o error middleware e o `requireRole`. ([ADR-008](adrs/ADR-008-reuso-dos-padroes-do-projeto.md))

## Alternativas consideradas

- **RFC-ALT-01** — Chamar o cliente de forma síncrona dentro do service de pedidos. Descartada: um cliente lento travaria a mudança de status, e um cliente fora do ar forçaria a escolher entre desfazer a mudança e perder o aviso.
- **RFC-ALT-02** — Usar Redis Streams ou outra fila externa. Descartada: exige operar infraestrutura nova, excessiva para uma equipe pequena.
- **RFC-ALT-03** — Usar trigger do banco para acordar o worker. Descartada: a trigger só executa SQL e não avisa um processo externo.
- **RFC-ALT-04** — Rodar o worker dentro do processo da API. Descartada: reiniciar a API pararia o envio.
- **RFC-ALT-05** — Tentar de novo sem limite, ou com poucas tentativas. Descartada: o retry sem limite deixa evento pendente para sempre, e poucas tentativas desistem cedo demais diante de uma manutenção longa do cliente.
- **RFC-ALT-06** — Usar uma secret global da plataforma. Descartada: o vazamento de uma secret expõe todos os clientes.
- **RFC-ALT-07** — Garantir entrega exactly-once. Descartada: exige coordenação dos dois lados e é muito mais complexa.

## Questões em aberto

- **RFC-QA-01** — Precisamos limitar a taxa de envio por cliente? Muitos pedidos mudando de status ao mesmo tempo geram muitas chamadas. Decisão: observar o uso e decidir se virar problema.
- **RFC-QA-02** — Como avisar o cliente quando o webhook dele está falhando, por exemplo por e-mail? Fora desta fase. Pode voltar na próxima, depois de medir o impacto.
- **RFC-QA-03** — Como escalar para mais de um worker? Hoje a ordem por pedido depende de um único worker. Partição por pedido ou lock ficam para quando houver necessidade.
- **RFC-QA-04** — Quando e como arquivar os eventos já entregues? Fora do escopo desta feature.
- **RFC-QA-05** — Quando restringir o acesso à configuração de webhooks por papel? Hoje qualquer usuário autenticado acessa. Pode ser endurecido mais adiante, com a segurança.
- **RFC-QA-06** — Como ligar usuário e cliente? O usuário não tem vínculo com o cliente, então qualquer usuário autenticado poderia gerenciar webhooks e secrets de qualquer cliente. Levar à revisão de segurança.
- **RFC-QA-07** — O cadastro de usuário é público e aceita o papel `ADMIN`. Enquanto for assim, exigir `ADMIN` no replay não protege o endpoint. Levar à revisão de segurança.
- **RFC-QA-08** — Como evitar que a secret apareça nos logs? O logger não mascara esse campo hoje. Também falta definir como guardar a secret, que precisa ser recuperável para assinar.
- **RFC-QA-09** — A criação do pedido grava `PENDING` fora de `changeStatus` e não gera evento. Isso é aceito?
- **RFC-QA-10** — O `customer_id` do webhook é informado na requisição, não vem do token do usuário. Como validar que o usuário pode agir por aquele cliente? Relacionada à `RFC-QA-06`.
- **RFC-QA-11** — Um evento pode ficar preso em "processando" se o worker cair no meio do envio. Um cliente lento também atrasa os demais e ameaça a meta de 10 segundos. Falta definir o tratamento.
- **RFC-QA-12** — O que fazer quando o payload passa do limite: só recusar o envio ou desfazer a mudança de status?
- **RFC-QA-13** — Algum erro HTTP do cliente dispensa o retry? O replay da dead letter mantém o identificador original do evento? Também faltam definir a retenção da dead letter e o destino do registro após o replay.
- **RFC-QA-14** — Como assinar durante as 24 horas de rotação, com as duas secrets válidas? O timestamp do envio fica fora da assinatura e não protege contra replay. Falta decidir.

## Impacto e riscos

### Impacto

- Os clientes passam a receber o status em segundos, sem polling, desde que o endpoint deles responda. Com falhas, a entrega pode atrasar horas (`RFC-TO-03`).
- `OrderService.changeStatus` ganha uma gravação na outbox dentro da transação.
- A equipe passa a operar um processo novo (o worker), com um novo entry point e script próprio, além da API.
- Pedidos novos não geram evento: só as mudanças de status geram (veja `RFC-QA-09`).
- Surgem novas tabelas e um novo módulo de webhooks na API. O dashboard visual para o cliente fica fora do escopo: só há endpoints.
- A segurança precisa de dias reservados para revisar o código antes do deploy.

### Riscos

- **RFC-RISCO-01** — Um único worker é ponto único de falha no envio. Reduzir com monitoramento e reinício automático do processo.
- **RFC-RISCO-02** — A outbox pode crescer, já que o arquivamento está fora do escopo. Reduzir acompanhando o tamanho e tratando o arquivamento na próxima fase.
- **RFC-RISCO-03** — Falhas de segurança na assinatura ou na geração de secret expõem dados de pedidos. Reduzir com a revisão de segurança antes do deploy.
- **RFC-RISCO-04** — Hoje o acesso à configuração e ao replay não está protegido: o cadastro público aceita `ADMIN` e não há vínculo entre usuário e cliente (`RFC-QA-06`, `RFC-QA-07`). Reduzir resolvendo os dois pontos antes do deploy.
- **RFC-RISCO-05** — A secret pode vazar pelos logs, que não a mascaram (`RFC-QA-08`). Reduzir incluindo o campo na lista de máscaras.
- **RFC-RISCO-06** — Eventos podem ficar presos ou atrasados por um cliente lento (`RFC-QA-11`). Reduzir com monitoramento da outbox.
- **RFC-RISCO-07** — O cliente pode não deduplicar eventos. Reduzir documentando o comportamento at-least-once no portal de desenvolvedores.

### Trade-offs

- **RFC-TO-01** — Ganhamos consistência entre status e evento sem infraestrutura nova, pagamos com mais escrita na transação de mudança de status.
- **RFC-TO-02** — Ganhamos um envio simples, com isolamento da API, pagamos com até alguns segundos de atraso e um processo a mais para operar.
- **RFC-TO-03** — Ganhamos tolerância a clientes fora do ar por longos períodos, pagamos com entregas que podem atrasar muitas horas e com replay manual para o que esgotar as tentativas.
- **RFC-TO-04** — Ganhamos entrega sem coordenação com o cliente, pagamos com a chance de eventos duplicados, que o cliente precisa deduplicar.
- **RFC-TO-05** — Ganhamos a ordem por pedido sem coordenação, pagamos com a falta de ordem global, a falta de escala horizontal do worker e a chance de um evento em retry ser ultrapassado por um mais novo do mesmo pedido. O efeito do retry é uma limitação identificada na análise, ainda a confirmar; a proposta é o cliente se orientar pelo status e pelo timestamp do payload.

## Decisões relacionadas

- [ADR-001](adrs/ADR-001-outbox-no-mysql.md): outbox no MySQL, gravada na mesma transação da mudança de status.
- [ADR-002](adrs/ADR-002-worker-unico-separado-com-polling.md): worker único em processo separado, com polling.
- [ADR-003](adrs/ADR-003-retry-com-backoff-exponencial.md): retry com backoff exponencial e envio à dead letter ao esgotar.
- [ADR-004](adrs/ADR-004-dead-letter-em-tabela-separada.md): dead letter em tabela separada, com replay manual restrito a `ADMIN`.
- [ADR-005](adrs/ADR-005-assinatura-hmac-sha256-por-endpoint.md): assinatura HMAC-SHA256 com secret por endpoint e rotação.
- [ADR-006](adrs/ADR-006-entrega-at-least-once-com-event-id.md): entrega at-least-once, com identificador único por evento.
- [ADR-007](adrs/ADR-007-payload-renderizado-na-insercao.md): payload renderizado e guardado como snapshot na inserção.
- [ADR-008](adrs/ADR-008-reuso-dos-padroes-do-projeto.md): reuso dos padrões do projeto no módulo de webhooks.
