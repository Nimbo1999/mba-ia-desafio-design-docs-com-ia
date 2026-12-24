# Tracker de Rastreabilidade

Liga cada item dos documentos de design à sua origem na reunião (`TRANSCRICAO.md`) ou no código.

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
| --- | --- | --- | --- | --- | --- |
| ADR-001 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Decisão | Outbox no MySQL, com evento gravado na mesma transação da mudança de status | TRANSCRICAO | [09:06] Diego; [09:08] Larissa; [09:34] Bruno; [09:40] Bruno; [09:41] Bruno |
| ADR-001-ALT-01 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Alternativa | Chamada HTTP síncrona no service de pedidos, descartada | TRANSCRICAO | [09:04] Bruno; [09:06] Diego |
| ADR-001-ALT-02 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Alternativa | Redis Streams ou fila externa, descartada por exigir mais infraestrutura | TRANSCRICAO | [09:07] Larissa; [09:07] Diego |
| ADR-001-TO-01 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Trade-off | Consistência entre status e evento em troca de mais escrita na transação | TRANSCRICAO | [09:04] Bruno; [09:06] Diego; [09:40] Bruno |
| ADR-001-TO-02 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Trade-off | Nenhuma mudança sem evento; falha na outbox desfaz a mudança de status | TRANSCRICAO | [09:40] Bruno; [09:41] Diego |
| ADR-001-TO-03 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Trade-off | Sem infraestrutura nova; linhas entregues acumulam e o arquivamento fica fora do escopo | TRANSCRICAO | [09:07] Diego; [09:08] Diego |
| ADR-002 | `docs/adrs/ADR-002-worker-unico-separado-com-polling.md` | Decisão | Worker único em processo separado, polling de 2s na outbox, ordem só por order_id enquanto houver um worker | TRANSCRICAO | [09:09] Diego; [09:11] Diego; [09:12] Diego; [09:30] Bruno |
| ADR-002-ALT-01 | `docs/adrs/ADR-002-worker-unico-separado-com-polling.md` | Alternativa | Trigger no banco: descartada, só executa SQL e não notifica processo externo | TRANSCRICAO | [09:09] Bruno; [09:09] Diego |
| ADR-002-ALT-02 | `docs/adrs/ADR-002-worker-unico-separado-com-polling.md` | Alternativa | Worker dentro do processo da API: descartada, reiniciar a API pararia o envio | TRANSCRICAO | [09:11] Diego |
| ADR-002-ALT-03 | `docs/adrs/ADR-002-worker-unico-separado-com-polling.md` | Alternativa | Vários workers com partição por order_id ou lock: adiada | TRANSCRICAO | [09:12] Diego; [09:13] Diego |
| ADR-002-TO-01 | `docs/adrs/ADR-002-worker-unico-separado-com-polling.md` | Trade-off | Polling simples em troca de até 2s de atraso e consultas periódicas ao banco | TRANSCRICAO | [09:09] Diego; [09:10] Larissa |
| ADR-002-TO-02 | `docs/adrs/ADR-002-worker-unico-separado-com-polling.md` | Trade-off | Isolamento da API em troca de mais um processo para operar | TRANSCRICAO | [09:11] Diego; [09:11] Larissa |
| ADR-002-TO-03 | `docs/adrs/ADR-002-worker-unico-separado-com-polling.md` | Trade-off | Ordem por pedido sem coordenação em troca de não escalar nem ter ordem global | TRANSCRICAO | [09:12] Diego; [09:13] Larissa |
| ADR-003 | `docs/adrs/ADR-003-retry-com-backoff-exponencial.md` | Decisão | 1 envio + 5 retries (1m, 5m, 30m, 2h, 12h), timeout de 10s e DLQ ao esgotar | TRANSCRICAO | [09:17] Diego; [09:17] Larissa; [09:16] Diego; [09:42] Diego |
| ADR-003-ALT-01 | `docs/adrs/ADR-003-retry-com-backoff-exponencial.md` | Alternativa | Apenas 3 retries; descartada por desistir cedo demais | TRANSCRICAO | [09:16] Bruno; [09:16] Diego |
| ADR-003-ALT-02 | `docs/adrs/ADR-003-retry-com-backoff-exponencial.md` | Alternativa | Retry indefinido; descartada por deixar evento pendente para sempre | TRANSCRICAO | [09:15] Diego |
| ADR-003-TO-01 | `docs/adrs/ADR-003-retry-com-backoff-exponencial.md` | Trade-off | Tolera indisponibilidade longa, mas a entrega pode atrasar cerca de 15h | TRANSCRICAO | [09:17] Diego; [09:17] Marcos |
| ADR-003-TO-02 | `docs/adrs/ADR-003-retry-com-backoff-exponencial.md` | Trade-off | Sem evento pendente para sempre, mas exige replay manual ao esgotar os retries | TRANSCRICAO | [09:15] Diego; [09:18] Diego |
| ADR-003-TO-03 | `docs/adrs/ADR-003-retry-com-backoff-exponencial.md` | Trade-off | Worker não fica preso em cliente lento, mas resposta após 10s vira falha | TRANSCRICAO | [09:42] Diego |
| ADR-004 | `docs/adrs/ADR-004-dead-letter-em-tabela-separada.md` | Decisão | Dead letter em tabela separada; replay manual por endpoint ADMIN, com log de quem executou | TRANSCRICAO | [09:18] Diego; [09:36] Sofia; [09:36] Larissa |
| ADR-004-ALT-01 | `docs/adrs/ADR-004-dead-letter-em-tabela-separada.md` | Alternativa | Marcar o evento como failed na própria outbox | TRANSCRICAO | [09:17] Larissa; [09:18] Diego |
| ADR-004-TO-01 | `docs/adrs/ADR-004-dead-letter-em-tabela-separada.md` | Trade-off | Outbox mais limpa e evidência isolada, ao custo de mais uma tabela e movimentação entre tabelas | TRANSCRICAO | [09:18] Diego |
| ADR-004-TO-02 | `docs/adrs/ADR-004-dead-letter-em-tabela-separada.md` | Trade-off | Controle sobre o que é reenviado, ao custo de intervenção manual de um administrador | TRANSCRICAO | [09:18] Diego; [09:36] Sofia |
| ADR-005 | `docs/adrs/ADR-005-assinatura-hmac-sha256-por-endpoint.md` | Decisão | HMAC-SHA256 do corpo em X-Signature, secret por endpoint gerada pela plataforma, rotação com 24h | TRANSCRICAO | [09:20] Sofia; [09:21] Sofia; [09:22] Sofia; [09:31] Marcos |
| ADR-005-ALT-01 | `docs/adrs/ADR-005-assinatura-hmac-sha256-por-endpoint.md` | Alternativa | Secret global da plataforma, descartada porque o vazamento de uma expõe tudo | TRANSCRICAO | [09:21] Sofia |
| ADR-005-TO-01 | `docs/adrs/ADR-005-assinatura-hmac-sha256-por-endpoint.md` | Trade-off | Origem e integridade verificáveis, ao custo de secret compartilhada e verificação no cliente | TRANSCRICAO | [09:19] Sofia; [09:20] Sofia |
| ADR-005-TO-02 | `docs/adrs/ADR-005-assinatura-hmac-sha256-por-endpoint.md` | Trade-off | Vazamento isolado por endpoint, ao custo de gerir uma secret para cada um | TRANSCRICAO | [09:21] Sofia |
| ADR-005-TO-03 | `docs/adrs/ADR-005-assinatura-hmac-sha256-por-endpoint.md` | Trade-off | Rotação sem quebrar a integração, ao custo da secret antiga ativa por 24h | TRANSCRICAO | [09:21] Sofia |
| ADR-006 | `docs/adrs/ADR-006-entrega-at-least-once-com-event-id.md` | Decisão | Entrega at-least-once; UUID por evento gerado na outbox, enviado em X-Event-Id para dedup no cliente | TRANSCRICAO | [09:24] Diego; [09:25] Diego; [09:26] Larissa |
| ADR-006-ALT-01 | `docs/adrs/ADR-006-entrega-at-least-once-com-event-id.md` | Alternativa | Exactly-once, descartada por exigir coordenação dos dois lados e ser muito mais complexa | TRANSCRICAO | [09:25] Diego |
| ADR-006-TO-01 | `docs/adrs/ADR-006-entrega-at-least-once-com-event-id.md` | Trade-off | Entrega mais simples em troca de possíveis eventos duplicados | TRANSCRICAO | [09:24] Diego; [09:25] Diego |
| ADR-006-TO-02 | `docs/adrs/ADR-006-entrega-at-least-once-com-event-id.md` | Trade-off | Plataforma sem coordenação com o cliente em troca de ele ficar responsável por deduplicar | TRANSCRICAO | [09:25] Sofia; [09:25] Diego |
| ADR-007 | `docs/adrs/ADR-007-payload-renderizado-na-insercao.md` | Decisão | Renderizar o payload na inserção na outbox e guardá-lo como snapshot | TRANSCRICAO | [09:52] Larissa; [09:52] Diego; [09:52] Bruno |
| ADR-007-ALT-01 | `docs/adrs/ADR-007-payload-renderizado-na-insercao.md` | Alternativa | Guardar só o order_id e renderizar o payload na hora do envio | TRANSCRICAO | [09:51] Bruno; [09:52] Larissa |
| ADR-007-TO-01 | `docs/adrs/ADR-007-payload-renderizado-na-insercao.md` | Trade-off | Evento fiel ao momento da mudança, com dados que podem estar desatualizados no envio | TRANSCRICAO | [09:43] Diego; [09:52] Larissa |
| ADR-008 | `docs/adrs/ADR-008-reuso-dos-padroes-do-projeto.md` | Decisão | Reusar os padrões do projeto: módulos, AppError, prefixo WEBHOOK_, Pino, error middleware e requireRole | TRANSCRICAO | [09:27] Bruno; [09:28] Bruno; [09:29] Larissa; [09:29] Bruno; [09:30] Larissa; [09:36] Larissa |
| ADR-008-TO-01 | `docs/adrs/ADR-008-reuso-dos-padroes-do-projeto.md` | Trade-off | Módulo igual aos outros, ao custo de o worker tratar os próprios erros fora do error middleware | TRANSCRICAO | [09:29] Bruno; [09:30] Larissa |
| ADR-008-TO-02 | `docs/adrs/ADR-008-reuso-dos-padroes-do-projeto.md` | Trade-off | Validação e erro iguais aos da API, ao custo de contornar o validate para códigos próprios | CODIGO | src/middlewares/validate.middleware.ts:25-35 |
| RFC-DEC-01 | `docs/RFC.md` | Decisão | Outbox no MySQL gravada na mesma transação da mudança de status; só grava se algum webhook quer o status | TRANSCRICAO | [09:06] Diego; [09:34] Bruno; [09:40] Bruno; [09:41] Diego |
| RFC-DEC-02 | `docs/RFC.md` | Decisão | Worker único em processo separado da API, com polling na outbox; ordem só por pedido, que o retry pode quebrar | TRANSCRICAO | [09:09] Diego; [09:11] Diego; [09:12] Diego; [09:13] Larissa |
| RFC-DEC-03 | `docs/RFC.md` | Decisão | Retry com backoff exponencial, limite de tentativas e timeout por chamada | TRANSCRICAO | [09:15] Diego; [09:17] Larissa; [09:42] Diego |
| RFC-DEC-04 | `docs/RFC.md` | Decisão | Dead letter em tabela separada; replay só por ADMIN, com registro de quem executou | TRANSCRICAO | [09:18] Diego; [09:36] Sofia; [09:36] Larissa |
| RFC-DEC-05 | `docs/RFC.md` | Decisão | HMAC-SHA256 com secret por endpoint gerada pela plataforma e rotação com período de transição | TRANSCRICAO | [09:20] Sofia; [09:21] Sofia; [09:22] Sofia |
| RFC-DEC-06 | `docs/RFC.md` | Decisão | Entrega at-least-once com UUID por evento em header para dedup no cliente | TRANSCRICAO | [09:25] Diego; [09:26] Larissa |
| RFC-DEC-07 | `docs/RFC.md` | Decisão | Payload renderizado na gravação da outbox, como snapshot do pedido | TRANSCRICAO | [09:52] Larissa; [09:52] Diego; [09:52] Bruno |
| RFC-DEC-08 | `docs/RFC.md` | Decisão | CRUD de webhooks e histórico de entregas pela API, filtro de status, só https, limite de payload, qualquer role autenticada | TRANSCRICAO | [09:31] Marcos; [09:33] Bruno; [09:34] Marcos; [09:23] Sofia; [09:24] Larissa; [09:37] Sofia |
| RFC-DEC-09 | `docs/RFC.md` | Decisão | Módulo src/modules/webhooks no padrão atual, reusando AppError, Pino, error middleware e requireRole | TRANSCRICAO | [09:27] Bruno; [09:29] Larissa; [09:30] Larissa; [09:36] Larissa |
| RFC-ALT-01 | `docs/RFC.md` | Alternativa | Chamada HTTP síncrona no service de pedidos, descartada | TRANSCRICAO | [09:04] Bruno; [09:06] Diego |
| RFC-ALT-02 | `docs/RFC.md` | Alternativa | Redis Streams ou fila externa, descartada por exigir mais infraestrutura | TRANSCRICAO | [09:07] Larissa; [09:07] Diego |
| RFC-ALT-03 | `docs/RFC.md` | Alternativa | Trigger no banco para acordar o worker, descartada: só executa SQL | TRANSCRICAO | [09:09] Bruno; [09:09] Diego |
| RFC-ALT-04 | `docs/RFC.md` | Alternativa | Worker dentro do processo da API, descartada | TRANSCRICAO | [09:11] Diego |
| RFC-ALT-05 | `docs/RFC.md` | Alternativa | Retry indefinido ou com poucas tentativas, descartado | TRANSCRICAO | [09:15] Diego; [09:16] Bruno; [09:16] Diego |
| RFC-ALT-06 | `docs/RFC.md` | Alternativa | Secret global da plataforma, descartada: vazamento expõe todos | TRANSCRICAO | [09:21] Sofia |
| RFC-ALT-07 | `docs/RFC.md` | Alternativa | Exactly-once, descartada por exigir coordenação e ser mais complexa | TRANSCRICAO | [09:25] Diego |
| RFC-QA-01 | `docs/RFC.md` | Questão em Aberto | Limitar a taxa de envio por cliente: observar e decidir depois | TRANSCRICAO | [09:38] Diego; [09:39] Diego; [09:39] Larissa |
| RFC-QA-02 | `docs/RFC.md` | Questão em Aberto | Avisar o cliente por e-mail quando o webhook falha: adiado para próxima fase | TRANSCRICAO | [09:37] Marcos; [09:37] Larissa |
| RFC-QA-03 | `docs/RFC.md` | Questão em Aberto | Escalar para vários workers: partição por pedido ou lock, adiado | TRANSCRICAO | [09:13] Bruno; [09:13] Diego |
| RFC-QA-04 | `docs/RFC.md` | Questão em Aberto | Arquivar eventos já entregues: fora do escopo desta feature | TRANSCRICAO | [09:08] Diego |
| RFC-QA-05 | `docs/RFC.md` | Questão em Aberto | Restringir por papel o acesso à configuração de webhooks: adiado | TRANSCRICAO | [09:36] Marcos; [09:37] Sofia |
| RFC-QA-06 | `docs/RFC.md` | Questão em Aberto | Vincular usuário e cliente: hoje qualquer usuário autenticado gerenciaria webhooks de qualquer cliente | CODIGO | prisma/schema.prisma:25-36 |
| RFC-QA-07 | `docs/RFC.md` | Questão em Aberto | Cadastro público aceita o papel ADMIN, então exigir ADMIN no replay não protege o endpoint | CODIGO | src/modules/auth/auth.routes.ts:10; src/modules/auth/auth.schemas.ts:7 |
| RFC-QA-08 | `docs/RFC.md` | Questão em Aberto | Secret pode vazar nos logs, que não a mascaram; definir também como guardá-la | CODIGO | src/shared/logger/index.ts:4-11 |
| RFC-QA-09 | `docs/RFC.md` | Questão em Aberto | Criação do pedido grava PENDING fora de changeStatus e não gera evento | CODIGO | src/modules/orders/order.service.ts:50; src/modules/orders/order.service.ts:95-110 |
| RFC-QA-10 | `docs/RFC.md` | Questão em Aberto | customer_id vem na requisição, não do token: definir como validar que o usuário age pelo cliente | TRANSCRICAO | [09:32] Bruno; [09:32] Larissa |
| RFC-QA-11 | `docs/RFC.md` | Questão em Aberto | Evento preso em processando se o worker cair; cliente lento atrasa os demais e a meta de 10s | TRANSCRICAO | [09:08] Diego; [09:12] Diego; [09:42] Diego |
| RFC-QA-12 | `docs/RFC.md` | Questão em Aberto | Payload acima do limite: só recusar o envio ou desfazer a mudança de status | TRANSCRICAO | [09:23] Sofia; [09:24] Larissa; [09:40] Bruno |
| RFC-QA-13 | `docs/RFC.md` | Questão em Aberto | Erro HTTP que dispensa retry; replay mantém o event_id; retenção da dead letter | TRANSCRICAO | [09:15] Diego; [09:18] Diego; [09:25] Diego |
| RFC-QA-14 | `docs/RFC.md` | Questão em Aberto | Assinatura durante a rotação de 24h e X-Timestamp fora da assinatura, sem proteção contra replay | TRANSCRICAO | [09:21] Sofia; [09:44] Diego |
| RFC-TO-01 | `docs/RFC.md` | Trade-off | Consistência entre status e evento sem infra nova, ao custo de mais escrita na transação | TRANSCRICAO | [09:04] Bruno; [09:07] Diego; [09:40] Bruno |
| RFC-TO-02 | `docs/RFC.md` | Trade-off | Envio simples e API isolada, ao custo de atraso de segundos e mais um processo | TRANSCRICAO | [09:10] Larissa; [09:11] Diego |
| RFC-TO-03 | `docs/RFC.md` | Trade-off | Tolerância a clientes fora do ar, ao custo de atraso de horas e replay manual | TRANSCRICAO | [09:17] Diego; [09:17] Marcos; [09:18] Diego |
| RFC-TO-04 | `docs/RFC.md` | Trade-off | Entrega sem coordenação com o cliente, ao custo de eventos duplicados | TRANSCRICAO | [09:24] Diego; [09:25] Sofia; [09:25] Diego |
| RFC-TO-05 | `docs/RFC.md` | Trade-off | Ordem por pedido sem coordenação, sem ordem global nem escala, com retry podendo furar a ordem (a confirmar) | TRANSCRICAO | [09:12] Diego; [09:13] Larissa; [09:15] Diego |
| RFC-RISCO-01 | `docs/RFC.md` | Risco | Worker único é ponto único de falha no envio | TRANSCRICAO | [09:11] Diego; [09:12] Diego |
| RFC-RISCO-02 | `docs/RFC.md` | Risco | Outbox cresce, pois o arquivamento está fora do escopo | TRANSCRICAO | [09:07] Bruno; [09:08] Diego |
| RFC-RISCO-03 | `docs/RFC.md` | Risco | Falha na assinatura ou na geração de secret expõe dados de pedidos | TRANSCRICAO | [09:46] Sofia |
| RFC-RISCO-04 | `docs/RFC.md` | Risco | Acesso à configuração e ao replay desprotegido: registro aceita ADMIN e não há vínculo usuário e cliente | CODIGO | src/modules/auth/auth.routes.ts:10; src/modules/auth/auth.schemas.ts:7; prisma/schema.prisma:25-36 |
| RFC-RISCO-05 | `docs/RFC.md` | Risco | Secret pode vazar pelos logs, que não a mascaram | CODIGO | src/shared/logger/index.ts:4-11 |
| RFC-RISCO-06 | `docs/RFC.md` | Risco | Eventos presos ou atrasados por um cliente lento | TRANSCRICAO | [09:08] Diego; [09:12] Diego; [09:42] Diego |
| RFC-RISCO-07 | `docs/RFC.md` | Risco | Cliente pode não deduplicar eventos | TRANSCRICAO | [09:25] Sofia; [09:26] Marcos |
| FDD-FLUXO-01 | `docs/FDD.md` | Requisito Funcional | Criação do evento na outbox dentro da transação de changeStatus, só se o webhook quer o status | TRANSCRICAO | [09:34] Bruno; [09:40] Bruno; [09:41] Bruno |
| FDD-FLUXO-02 | `docs/FDD.md` | Requisito Funcional | Worker com polling de 2s, em série, envio com timeout de 10s e marcação do resultado | TRANSCRICAO | [09:10] Larissa; [09:12] Diego; [09:42] Diego |
| FDD-FLUXO-03 | `docs/FDD.md` | Requisito Funcional | Retry com backoff após falha; evento reagendado pode ser ultrapassado por um mais novo (a confirmar) | TRANSCRICAO | [09:15] Diego; [09:17] Diego |
| FDD-FLUXO-04 | `docs/FDD.md` | Requisito Funcional | Dead letter ao esgotar tentativas e replay manual por ADMIN com log de quem executou | TRANSCRICAO | [09:18] Diego; [09:36] Sofia |
| FDD-FLUXO-05 | `docs/FDD.md` | Questão em Aberto | Evento preso em PROCESSING se o worker cair; tempo limite e tratamento pendentes | TRANSCRICAO | [09:08] Diego; [09:12] Diego; [09:42] Diego |
| FDD-CONTRATO-01 | `docs/FDD.md` | Contrato | POST /webhooks: url https, lista de status, secret gerada e devolvida, customerId no body | TRANSCRICAO | [09:23] Sofia; [09:31] Marcos; [09:32] Larissa |
| FDD-CONTRATO-02 | `docs/FDD.md` | Contrato | GET /webhooks por cliente, sem expor a secret; paginação segue o padrão do código | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRATO-03 | `docs/FDD.md` | Contrato | PATCH /webhooks/:id para editar url, status e estado ativo | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRATO-04 | `docs/FDD.md` | Contrato | DELETE /webhooks/:id para remover o webhook; soft delete é proposta do FDD | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRATO-05 | `docs/FDD.md` | Contrato | GET /webhooks/:id/deliveries (últimas 100) e rotação com 24h; rota rotate-secret e payload lido da outbox são propostas do FDD | TRANSCRICAO | [09:21] Sofia; [09:34] Marcos |
| FDD-CONTRATO-06 | `docs/FDD.md` | Contrato | POST /admin/webhooks/dead-letter/:id/replay, só ADMIN; o 409 se já está na outbox é proposta do FDD | TRANSCRICAO | [09:35] Diego; [09:36] Sofia |
| FDD-CONTRATO-07 | `docs/FDD.md` | Contrato | Payload JSON enxuto, sem items, com limite de 64KB | TRANSCRICAO | [09:24] Diego; [09:43] Diego |
| FDD-CONTRATO-08 | `docs/FDD.md` | Contrato | Headers X-Event-Id, X-Webhook-Id, X-Signature, X-Timestamp e Content-Type | TRANSCRICAO | [09:44] Diego; [09:44] Sofia |
| FDD-CONTRATO-09 | `docs/FDD.md` | Contrato | Tabelas webhooks, webhook_outbox, webhook_dead_letter e webhook_deliveries | TRANSCRICAO | [09:06] Diego; [09:08] Diego; [09:18] Diego; [09:21] Bruno; [09:34] Marcos; [09:51] Larissa |
| FDD-INTEG-01 | `docs/FDD.md` | Decisão | changeStatus chama publishWebhookEvent(tx, ...) dentro da transação, sem injetar repository | TRANSCRICAO | [09:40] Bruno; [09:41] Bruno; [09:41] Diego |
| FDD-INTEG-02 | `docs/FDD.md` | Decisão | Novos modelos Prisma de webhook, com relação ao Customer | CODIGO | prisma/schema.prisma:40-53 |
| FDD-INTEG-03 | `docs/FDD.md` | Decisão | buildControllers monta Repository, Service e Controller de webhooks | CODIGO | src/app.ts:26-54 |
| FDD-INTEG-04 | `docs/FDD.md` | Decisão | Controllers e buildApiRouter registram as rotas; reuso de authenticate e requireRole('ADMIN') | CODIGO | src/routes/index.ts:13-30; src/middlewares/auth.middleware.ts:27; src/middlewares/auth.middleware.ts:49 |
| FDD-INTEG-06 | `docs/FDD.md` | Decisão | redactPaths passa a mascarar secret e signature | CODIGO | src/shared/logger/index.ts:4-11 |
| FDD-INTEG-07 | `docs/FDD.md` | Decisão | Novas variáveis do worker entram no envSchema Zod | CODIGO | src/config/env.ts:3-10 |
| FDD-INTEG-08 | `docs/FDD.md` | Decisão | Novo entry point src/worker.ts nos moldes do server.ts | TRANSCRICAO | [09:11] Larissa; [09:11] Diego |
| FDD-INTEG-09 | `docs/FDD.md` | Decisão | Novo script worker no package.json; uuid já existe | CODIGO | package.json:10-21; package.json:32 |
| FDD-INTEG-10 | `docs/FDD.md` | Decisão | beforeEach dos testes limpa também as tabelas de webhook | CODIGO | tests/setup.ts:8-16 |
| FDD-INTEG-11 | `docs/FDD.md` | Decisão | Erros do módulo estendem AppError com códigos WEBHOOK_* | CODIGO | src/shared/errors/app-error.ts:3-16; src/middlewares/validate.middleware.ts:25-35 |
| FDD-REGRA-01 | `docs/FDD.md` | Restrição | Timeout de 10s por chamada HTTP; estourar conta como falha | TRANSCRICAO | [09:42] Diego |
| FDD-REGRA-02 | `docs/FDD.md` | Restrição | 6 envios: 1 inicial e 5 retries com esperas de 1m, 5m, 30m, 2h e 12h | TRANSCRICAO | [09:17] Diego; [09:17] Larissa |
| FDD-REGRA-03 | `docs/FDD.md` | Restrição | Esgotadas as tentativas, o evento vai à dead letter e só volta por replay | TRANSCRICAO | [09:17] Larissa; [09:18] Diego |
| FDD-REGRA-04 | `docs/FDD.md` | Restrição | Polling de 2s, em série, worker único; cliente lento atrasa os demais | TRANSCRICAO | [09:10] Larissa; [09:12] Diego; [09:42] Diego |
| FDD-REGRA-05 | `docs/FDD.md` | Questão em Aberto | Tempo limite para evento preso em PROCESSING não definido | TRANSCRICAO | [09:08] Diego; [09:12] Diego |
| FDD-REGRA-06 | `docs/FDD.md` | Questão em Aberto | Erro HTTP do cliente que dispensa retry não definido | TRANSCRICAO | [09:15] Diego; [09:18] Diego |
| FDD-REGRA-07 | `docs/FDD.md` | Restrição | Payload acima de 64KB não é enviado | TRANSCRICAO | [09:23] Sofia; [09:24] Diego; [09:24] Larissa |
| FDD-REGRA-08 | `docs/FDD.md` | Restrição | Secret anterior vale 24h após a rotação | TRANSCRICAO | [09:21] Sofia; [09:22] Sofia |
| FDD-REGRA-09 | `docs/FDD.md` | Fora de Escopo | Sem rate limit de saída nesta fase | TRANSCRICAO | [09:38] Diego; [09:39] Larissa |
| FDD-REGRA-10 | `docs/FDD.md` | Questão em Aberto | Tamanho do lote buscado pelo worker a cada 2s não definido | TRANSCRICAO | [09:08] Diego |
| FDD-ERRO-01 | `docs/FDD.md` | Contrato | WEBHOOK_NOT_FOUND (404): webhook não existe | TRANSCRICAO | [09:28] Bruno; [09:29] Larissa |
| FDD-ERRO-02 | `docs/FDD.md` | Contrato | WEBHOOK_DEAD_LETTER_NOT_FOUND (404): item de replay não existe; nome proposto pelo FDD | TRANSCRICAO | [09:29] Larissa; [09:35] Diego |
| FDD-ERRO-03 | `docs/FDD.md` | Contrato | WEBHOOK_INVALID_URL (400): URL sem https | TRANSCRICAO | [09:23] Sofia; [09:28] Bruno |
| FDD-ERRO-04 | `docs/FDD.md` | Contrato | WEBHOOK_PAYLOAD_TOO_LARGE: payload acima de 64KB; nome e rollback propostos pelo FDD | TRANSCRICAO | [09:23] Sofia; [09:24] Larissa; [09:29] Larissa |
| FDD-ERRO-05 | `docs/FDD.md` | Contrato | WEBHOOK_REPLAY_CONFLICT (409): proposta do FDD, sobre o ConflictError existente | CODIGO | src/shared/errors/http-errors.ts:33-37 |
| FDD-ERRO-06 | `docs/FDD.md` | Contrato | WEBHOOK_TIMEOUT: cliente sem resposta em 10s; nome proposto pelo FDD | TRANSCRICAO | [09:29] Larissa; [09:42] Diego |
| FDD-ERRO-07 | `docs/FDD.md` | Contrato | WEBHOOK_DELIVERY_FAILED: resposta não 2xx ou falha de rede; nome proposto pelo FDD | TRANSCRICAO | [09:15] Diego; [09:29] Larissa |
| FDD-ERRO-08 | `docs/FDD.md` | Contrato | WEBHOOK_RETRIES_EXHAUSTED: tentativas esgotadas; nome proposto pelo FDD | TRANSCRICAO | [09:15] Diego; [09:17] Larissa; [09:29] Larissa |
| FDD-ERRO-09 | `docs/FDD.md` | Contrato | WEBHOOK_INACTIVE: webhook removido ou inativo vai à dead letter; nome e ação propostos pelo FDD | TRANSCRICAO | [09:21] Bruno; [09:29] Larissa |
| FDD-OBS-01 | `docs/FDD.md` | Métrica | webhook_outbox_pending: eventos pendentes; nome proposto pelo FDD | TRANSCRICAO | [09:07] Bruno; [09:08] Diego |
| FDD-OBS-02 | `docs/FDD.md` | Métrica | webhook_deliveries_total: entregas por resultado; nome proposto pelo FDD | TRANSCRICAO | [09:34] Marcos |
| FDD-OBS-03 | `docs/FDD.md` | Métrica | webhook_delivery_duration_ms: tempo de entrega; nome proposto pelo FDD | TRANSCRICAO | [09:34] Marcos |
| FDD-OBS-04 | `docs/FDD.md` | Métrica | webhook_dead_letter_total: eventos na dead letter; nome proposto pelo FDD | TRANSCRICAO | [09:18] Diego |
| FDD-RISCO-01 | `docs/FDD.md` | Risco | Worker único cai e nada é enviado até o reinício | TRANSCRICAO | [09:11] Diego; [09:12] Diego |
| FDD-RISCO-02 | `docs/FDD.md` | Risco | Evento preso em PROCESSING quebra o at-least-once | TRANSCRICAO | [09:08] Diego; [09:12] Diego |
| FDD-RISCO-03 | `docs/FDD.md` | Risco | Cliente lento atrasa os demais e estoura a meta de 10s | TRANSCRICAO | [09:12] Diego; [09:42] Diego |
| FDD-RISCO-04 | `docs/FDD.md` | Risco | Registro público aceita ADMIN e não há vínculo usuário e cliente | CODIGO | src/modules/auth/auth.routes.ts:10; src/modules/auth/auth.schemas.ts:7; prisma/schema.prisma:25-36 |
| FDD-RISCO-05 | `docs/FDD.md` | Risco | Secret vaza em log e terceiro assina eventos falsos | CODIGO | src/shared/logger/index.ts:4-11 |
| FDD-RISCO-06 | `docs/FDD.md` | Risco | Outbox cresce sem parar e as consultas ficam lentas | TRANSCRICAO | [09:07] Bruno; [09:08] Diego |
| FDD-RISCO-07 | `docs/FDD.md` | Risco | Cliente não deduplica e processa o evento duas vezes | TRANSCRICAO | [09:25] Sofia; [09:26] Marcos |
| PRD-MET-01 | `docs/PRD.md` | Métrica | Aviso em menos de 10s após a mudança de status, com o cliente respondendo normalmente | TRANSCRICAO | [09:02] Marcos; [09:09] Diego |
| PRD-MET-02 | `docs/PRD.md` | Métrica | Zero mudanças de status sem aviso registrado quando o webhook quer o status | TRANSCRICAO | [09:40] Bruno; [09:41] Diego |
| PRD-MET-03 | `docs/PRD.md` | Métrica | Os 3 clientes que pediram a feature (Atlas, MaxDistribuição, Nova Cargo) com webhook ativo, Atlas até o fim de novembro | TRANSCRICAO | [09:00] Marcos; [09:45] Marcos |
| PRD-FORA-01 | `docs/PRD.md` | Fora de Escopo | Aviso por e-mail ao cliente quando o webhook falha: próxima fase, após medir impacto | TRANSCRICAO | [09:37] Marcos; [09:37] Larissa |
| PRD-FORA-02 | `docs/PRD.md` | Fora de Escopo | Limite de envios por cliente: observar e decidir se virar problema | TRANSCRICAO | [09:38] Diego; [09:39] Larissa |
| PRD-FORA-03 | `docs/PRD.md` | Fora de Escopo | Painel visual para o cliente: projeto separado do time de frontend | TRANSCRICAO | [09:39] Marcos; [09:40] Larissa |
| PRD-FORA-04 | `docs/PRD.md` | Fora de Escopo | Ordem global entre pedidos: clientes só querem saber de cada pedido | TRANSCRICAO | [09:13] Larissa; [09:14] Marcos |
| PRD-FORA-05 | `docs/PRD.md` | Fora de Escopo | Entrega exactly-once: exige coordenação dos dois lados e é muito mais complexa | TRANSCRICAO | [09:25] Diego |
| PRD-FORA-06 | `docs/PRD.md` | Fora de Escopo | Receber eventos dos clientes: o fluxo é só de saída | TRANSCRICAO | [09:02] Marcos; [09:03] Sofia |
| PRD-FORA-07 | `docs/PRD.md` | Fora de Escopo | Arquivamento de avisos já entregues: fora do escopo desta feature | TRANSCRICAO | [09:08] Diego |
| PRD-FORA-08 | `docs/PRD.md` | Fora de Escopo | Vários workers em paralelo: problema do futuro | TRANSCRICAO | [09:13] Diego; [09:13] Larissa |
| PRD-FORA-09 | `docs/PRD.md` | Fora de Escopo | Itens do pedido no aviso: payload enxuto, cliente consulta o pedido | TRANSCRICAO | [09:43] Diego; [09:44] Bruno |
| PRD-FR-01 | `docs/PRD.md` | Requisito Funcional | Cadastrar webhook com URL https e lista de status | TRANSCRICAO | [09:23] Sofia; [09:31] Marcos |
| PRD-FR-02 | `docs/PRD.md` | Requisito Funcional | Secret gerada pela plataforma e devolvida na criação | TRANSCRICAO | [09:21] Sofia; [09:31] Marcos |
| PRD-FR-03 | `docs/PRD.md` | Requisito Funcional | Listar, editar e remover webhooks de um cliente | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-04 | `docs/PRD.md` | Requisito Funcional | Avisar a cada mudança de status, só dos status que o webhook escolheu; criação de pedido não gera aviso | TRANSCRICAO | [09:33] Marcos; [09:34] Bruno |
| PRD-FR-05 | `docs/PRD.md` | Requisito Funcional | Nenhuma mudança de status sem aviso: falha ao registrar desfaz a mudança | TRANSCRICAO | [09:40] Bruno; [09:41] Diego |
| PRD-FR-06 | `docs/PRD.md` | Requisito Funcional | Conteúdo do aviso: ids, tipo, data, status anterior e novo, cliente e total, sem itens | TRANSCRICAO | [09:43] Diego |
| PRD-FR-07 | `docs/PRD.md` | Requisito Funcional | Aviso reflete o estado do pedido no momento da mudança | TRANSCRICAO | [09:52] Larissa; [09:52] Diego |
| PRD-FR-08 | `docs/PRD.md` | Requisito Funcional | Aviso assinado com a chave própria do webhook | TRANSCRICAO | [09:19] Sofia; [09:20] Sofia; [09:21] Sofia |
| PRD-FR-09 | `docs/PRD.md` | Requisito Funcional | Identificador único por aviso, hora do envio e id do webhook nos headers | TRANSCRICAO | [09:25] Diego; [09:44] Diego; [09:44] Sofia |
| PRD-FR-10 | `docs/PRD.md` | Requisito Funcional | Novas tentativas com intervalos crescentes quando o cliente falha | TRANSCRICAO | [09:15] Diego; [09:17] Larissa |
| PRD-FR-11 | `docs/PRD.md` | Requisito Funcional | Guardar aviso que esgotou as tentativas, com motivo e horário | TRANSCRICAO | [09:18] Diego |
| PRD-FR-12 | `docs/PRD.md` | Requisito Funcional | Reenvio só por ADMIN, com registro de quem fez | TRANSCRICAO | [09:18] Diego; [09:36] Sofia; [09:36] Larissa |
| PRD-FR-13 | `docs/PRD.md` | Requisito Funcional | Gerar chave nova com a antiga válida por 24h | TRANSCRICAO | [09:21] Sofia; [09:22] Sofia |
| PRD-FR-14 | `docs/PRD.md` | Requisito Funcional | Histórico das últimas 100 entregas com resultado, conteúdo, resposta e tempo | TRANSCRICAO | [09:34] Marcos |
| PRD-FR-15 | `docs/PRD.md` | Requisito Funcional | Recusar cadastro de endereço que não seja https | TRANSCRICAO | [09:23] Sofia |
| PRD-NFR-01 | `docs/PRD.md` | Requisito Não Funcional | Aviso em menos de 10s com o cliente respondendo normalmente | TRANSCRICAO | [09:02] Marcos; [09:09] Diego |
| PRD-NFR-02 | `docs/PRD.md` | Requisito Não Funcional | Mudança de status independe do sistema do cliente e não fica mais lenta por ele | TRANSCRICAO | [09:04] Bruno; [09:06] Diego |
| PRD-NFR-03 | `docs/PRD.md` | Requisito Não Funcional | Tentativas por cerca de 15h antes da falha definitiva | TRANSCRICAO | [09:17] Diego; [09:17] Marcos |
| PRD-NFR-04 | `docs/PRD.md` | Requisito Não Funcional | Espera máxima de 10s por chamada ao cliente | TRANSCRICAO | [09:42] Diego; [09:42] Sofia |
| PRD-NFR-05 | `docs/PRD.md` | Requisito Não Funcional | Chave única por webhook: vazamento de uma não afeta as outras | TRANSCRICAO | [09:21] Sofia; [09:22] Diego |
| PRD-NFR-06 | `docs/PRD.md` | Requisito Não Funcional | Chave de segurança fora dos logs; o logger hoje não mascara o campo | CODIGO | src/shared/logger/index.ts:4-11 |
| PRD-NFR-07 | `docs/PRD.md` | Requisito Não Funcional | Reenvio da dead letter restrito ao papel ADMIN | TRANSCRICAO | [09:36] Sofia; [09:36] Larissa |
| PRD-NFR-08 | `docs/PRD.md` | Requisito Não Funcional | Ordem por pedido enquanto houver um único worker | TRANSCRICAO | [09:12] Diego; [09:13] Larissa |
| PRD-NFR-10 | `docs/PRD.md` | Requisito Não Funcional | Aviso acima de 64KB não é enviado: recusa com erro, sem truncar | TRANSCRICAO | [09:23] Sofia; [09:24] Diego; [09:24] Larissa |
| PRD-RESTR-01 | `docs/PRD.md` | Restrição | Entrega em 3 sprints, com a revisão de segurança no fim | TRANSCRICAO | [09:46] Larissa; [09:47] Larissa |
| PRD-RESTR-02 | `docs/PRD.md` | Restrição | Atlas quer a feature até o fim de novembro e pode migrar se a entrega passar do fim do trimestre | TRANSCRICAO | [09:00] Marcos; [09:45] Marcos |
| PRD-RESTR-03 | `docs/PRD.md` | Restrição | Equipe pequena, sem infraestrutura nova além do MySQL e de um processo de envio | TRANSCRICAO | [09:07] Diego; [09:11] Diego |
| PRD-RESTR-04 | `docs/PRD.md` | Restrição | Reaproveitar padrões atuais: AppError, Pino, error middleware, módulos e requireRole | TRANSCRICAO | [09:30] Larissa; [09:36] Larissa |
| PRD-RESTR-05 | `docs/PRD.md` | Restrição | Pelo menos 2 dias úteis reservados para a revisão de segurança antes do deploy | TRANSCRICAO | [09:46] Sofia; [09:47] Larissa |
| PRD-RISCO-01 | `docs/PRD.md` | Risco | Cadastro público aceita ADMIN e o reenvio não fica protegido | CODIGO | src/modules/auth/auth.routes.ts:10; src/modules/auth/auth.schemas.ts:7 |
| PRD-RISCO-02 | `docs/PRD.md` | Risco | Sem vínculo entre usuário e cliente: acesso a webhooks e chaves de outro cliente | CODIGO | prisma/schema.prisma:25-36 |
| PRD-RISCO-03 | `docs/PRD.md` | Risco | Chave de segurança aparece nos logs | CODIGO | src/shared/logger/index.ts:4-11 |
| PRD-RISCO-04 | `docs/PRD.md` | Risco | Serviço de envio único cai e nenhum aviso sai | TRANSCRICAO | [09:11] Diego; [09:12] Diego |
| PRD-RISCO-05 | `docs/PRD.md` | Risco | Cliente lento atrasa os avisos dos outros | TRANSCRICAO | [09:12] Diego; [09:42] Diego |
| PRD-RISCO-06 | `docs/PRD.md` | Risco | Cliente não descarta avisos repetidos | TRANSCRICAO | [09:25] Sofia; [09:26] Marcos |
| PRD-RISCO-07 | `docs/PRD.md` | Risco | Pedidos novos não geram aviso e o cliente pode estranhar | CODIGO | src/modules/orders/order.service.ts:95-110 |
| PRD-RISCO-08 | `docs/PRD.md` | Risco | Volume de avisos guardados cresce sem parar | TRANSCRICAO | [09:07] Bruno; [09:08] Diego |
| PRD-RISCO-09 | `docs/PRD.md` | Risco | Revisão de segurança, no fim do cronograma, atrasa a entrega | TRANSCRICAO | [09:46] Sofia; [09:47] Larissa |

## Cobertura

- Itens identificáveis: 185. Com linha no tracker: 184 (99,5%).
- Linhas com fonte TRANSCRICAO: 161 (88%).
- Linhas com fonte CODIGO: 23.
