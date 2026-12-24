# FDD — Webhooks de notificação de status de pedidos

## Metadados

| Campo | Valor |
| --- | --- |
| Autor | Larissa (Tech Lead) |
| Status | Rascunho |
| Data | 2026-12-24 |
| Revisores | Marcos (Product Manager), Bruno (Engenheiro Pleno, time de Pedidos), Diego (Engenheiro Sênior, time de Plataforma), Sofia (Engenheira de Segurança) |
| Versão | 1.0 |

## Contexto e motivação técnica

Hoje `OrderService.changeStatus` muda o status em uma transação (pedido, histórico, estoque). Nada avisa o cliente. Os clientes B2B fazem polling em `GET /api/v1/orders`.
Chamar o endpoint do cliente dentro dessa transação travaria a mudança de status quando ele ficasse lento ou fora do ar.
Por isso, a mesma transação grava o evento em uma outbox no MySQL. Um worker separado lê a outbox e envia o webhook assinado.
Decisões: [RFC](RFC.md) e ADR-001 a ADR-008.

## Objetivos técnicos

- Todo status confirmado tem evento na outbox, se algum webhook do cliente quer aquele status. Se a mudança desfaz, o evento some junto.
- Entrega em menos de 10 s no caminho feliz (até 2 s de espera do polling + envio de um cliente que responde normalmente).
- A API não depende do endpoint do cliente: nenhuma chamada HTTP externa dentro da transação.
- Todo envio é assinado com HMAC-SHA256 e leva `X-Event-Id` único.
- Todo evento esgotado fica na dead letter e pode ser reenviado por um `ADMIN`.

## Escopo e exclusões

**Dentro do escopo**
- Tabelas de endpoints, outbox, dead letter e entregas.
- `publishWebhookEvent` chamada dentro de `OrderService.changeStatus`.
- Worker único (`src/worker.ts`) com polling, retry e dead letter.
- CRUD de webhooks, rotação de secret, histórico de entregas e replay.

**Fora do escopo**
- Dashboard visual (projeto do time de frontend).
- Aviso por e-mail ao cliente quando o webhook falha (RFC-QA-02).
- Rate limit de saída por cliente (RFC-QA-01).
- Mais de um worker (RFC-QA-03).
- Arquivamento da outbox (RFC-QA-04).
- Evento na criação do pedido: `create` grava `PENDING` fora de `changeStatus` (RFC-QA-09).

## Fluxos detalhados

### FDD-FLUXO-01 — Criação do evento na outbox

1. `OrderService.changeStatus` valida a transição, mexe no estoque, atualiza o pedido e grava o histórico (já existente).
2. Ainda na mesma `prisma.$transaction`, chama `publishWebhookEvent(tx, order, from, to, requestId)`. O `requestId` é opcional (proposta deste FDD, ver FDD-INTEG-01).
3. A função busca os webhooks ativos do `customerId` do pedido cuja lista de status contém `to`.
4. Se nenhum quer o status, não grava nada e retorna.
5. Para cada webhook, renderiza o payload (FDD-CONTRATO-07), gera um UUID (`event_id`) e insere uma linha em `webhook_outbox` com `status = PENDING` e `next_attempt_at = agora`.
6. Se o payload passa de 64 KB, a função lança erro e a transação sofre rollback. **Pendente:** RFC-QA-12 ainda pergunta se o certo é recusar só o envio.
7. Se qualquer insert falhar, a transação inteira sofre rollback: o status não muda.

### FDD-FLUXO-02 — Processamento pelo worker

1. A cada 2 s, o worker busca eventos `PENDING` com `next_attempt_at <= agora`, do mais antigo (`created_at`) para o mais novo, em lote. **Pendente:** o tamanho do lote não foi definido (FDD-REGRA-10).
2. Processa em série, um evento por vez. Marca `PROCESSING` com update condicional (`WHERE status = 'PENDING'`).
3. Carrega o webhook. Se foi removido (`deleted_at` preenchido) ou está inativo, move o evento para a dead letter com motivo `WEBHOOK_INACTIVE`.
4. Monta os headers (FDD-CONTRATO-08) e assina o corpo guardado, sem renderizar de novo.
5. Faz `POST` na URL com timeout de 10 s (FDD-REGRA-01).
6. Qualquer resposta `2xx` é sucesso: marca `DELIVERED` e grava a tentativa em `webhook_deliveries`.
7. Qualquer outra coisa (não `2xx`, timeout, erro de rede) é falha: grava a tentativa e segue o FDD-FLUXO-03.
8. No SIGINT/SIGTERM, o worker termina o envio em curso, não pega novos e fecha o Prisma.

### FDD-FLUXO-03 — Retry com backoff

1. Soma 1 em `attempts` e grava o erro em `last_error`.
2. Se `attempts < 6`, volta o status para `PENDING` e define `next_attempt_at` pela tabela da FDD-REGRA-02.
3. Se `attempts = 6`, segue o FDD-FLUXO-04.
4. Um evento reagendado pode ser ultrapassado por um mais novo do mesmo pedido (RFC-TO-05). Limitação identificada na análise, ainda a confirmar; a proposta é o cliente usar `to_status` e `timestamp` do payload.

### FDD-FLUXO-04 — Dead letter e replay

1. Na 6ª falha, uma transação insere a linha em `webhook_dead_letter` (payload, `event_id`, motivo, `failed_at`) e apaga o evento da outbox.
2. Um `ADMIN` chama `POST /api/v1/admin/webhooks/dead-letter/{id}/replay` (FDD-CONTRATO-06).
3. Em uma transação, o serviço recoloca o evento na outbox com `status = PENDING`, `attempts = 0` e `next_attempt_at = agora`, e registra `replayed_by` e `replayed_at` na dead letter.
4. O serviço registra no log `info` quem fez o replay (`userId`, `deadLetterId`, `eventId`).
5. O evento volta a ser processado pelo FDD-FLUXO-02.
6. **Pendente (RFC-QA-13):** manter ou não o `event_id` original, repetir o replay e o destino da linha após o replay. Esta versão propõe manter o `event_id` (o cliente reconhece a repetição) e confirmar com o time de Plataforma. Para a repetição, propõe o 409 do FDD-CONTRATO-06, também a confirmar.

### FDD-FLUXO-05 — Evento preso em `PROCESSING`

1. Se o worker cair no meio do envio, o evento fica `PROCESSING` e ninguém mais o lê.
2. **Pendente (RFC-QA-11):** falta definir o tempo limite e o tratamento. Ver FDD-REGRA-05.

## Contratos públicos

Prefixo de todas as rotas: `/api/v1`. Todas exigem `Authorization: Bearer <token>`; `X-Request-Id` é opcional. Erros seguem `{ "error": { "code", "message", "details?" } }`.

### FDD-CONTRATO-01 — `POST /api/v1/webhooks`

Cria um webhook. A secret é gerada pela plataforma e devolvida **só** nesta resposta e na rotação. Não é idempotente: cada chamada cria um webhook novo.

- **Headers:** `Authorization` (qualquer papel), `Content-Type: application/json`.
- Origem do `customerId`: body, não o JWT. A validação do vínculo com o usuário está em aberto (RFC-QA-06, RFC-QA-10).
- `url` sem https responde `WEBHOOK_INVALID_URL`, também no PATCH (proposta deste FDD, ver FDD-INTEG-11).

Request:

    { "customerId": "c0a8...", "url": "https://cliente.com/hooks", "statuses": ["SHIPPED", "DELIVERED"] }

Resposta `201`:

    { "id": "w1...", "customerId": "c0a8...", "url": "https://cliente.com/hooks",
      "statuses": ["SHIPPED", "DELIVERED"], "active": true, "secret": "whsec_...", "createdAt": "2026-12-24T12:00:00.000Z" }

| Status | Quando |
| --- | --- |
| 201 | Webhook criado |
| 400 | `url` não é https ou `statuses` inválido (`WEBHOOK_INVALID_URL`, `VALIDATION_ERROR`) |
| 401 | Token ausente ou inválido |
| 404 | Cliente não existe (`NOT_FOUND`) |

### FDD-CONTRATO-02 — `GET /api/v1/webhooks?customerId={id}`

Lista os webhooks de um cliente. A paginação (`paginated()`, com `page` e `pageSize`) segue o padrão do código, não a reunião. Só leitura. A secret não aparece.

Resposta `200`:

    { "data": [ { "id": "w1...", "customerId": "c0a8...", "url": "https://cliente.com/hooks",
        "statuses": ["SHIPPED"], "active": true } ],
      "pagination": { "page": 1, "pageSize": 20, "total": 1, "totalPages": 1 } }

| Status | Quando |
| --- | --- |
| 200 | Lista devolvida (pode ser vazia) |
| 400 | `customerId` ausente |
| 401 | Token ausente ou inválido |

### FDD-CONTRATO-03 — `PATCH /api/v1/webhooks/{id}`

Edita `url`, `statuses` e `active`. Repetir a mesma chamada dá o mesmo resultado. Body vazio, ou com campo desconhecido, é recusado.

- **Headers:** `Authorization` (qualquer papel), `Content-Type: application/json`.

Request: `{ "statuses": ["DELIVERED"], "active": false }`

Resposta `200`: o webhook atualizado, no formato do FDD-CONTRATO-02 (sem `secret`).

    { "id": "w1...", "customerId": "c0a8...", "url": "https://cliente.com/hooks",
      "statuses": ["DELIVERED"], "active": false }

| Status | Quando |
| --- | --- |
| 200 | Atualizado |
| 400 | `url` não é https (`WEBHOOK_INVALID_URL`) ou body vazio, com campo desconhecido ou inválido (`VALIDATION_ERROR`) |
| 401 | Token ausente ou inválido |
| 404 | Webhook não existe (`WEBHOOK_NOT_FOUND`) |

### FDD-CONTRATO-04 — `DELETE /api/v1/webhooks/{id}`

Remove o webhook. **Proposta deste FDD** (a reunião só disse "DELETE pra remover"): soft delete, que grava `deleted_at` e `active = false`. A linha fica, para a FK da outbox continuar válida. Eventos pendentes dele vão à dead letter no processamento (FDD-FLUXO-02, passo 3). Todas as consultas ignoram webhooks com `deleted_at`. Body e response vazios. Chamar de novo responde 404.

- **Headers:** `Authorization` (qualquer papel).

| Status | Quando |
| --- | --- |
| 204 | Removido |
| 401 | Token ausente ou inválido |
| 404 | Webhook não existe (`WEBHOOK_NOT_FOUND`) |

### FDD-CONTRATO-05 — `GET /api/v1/webhooks/{id}/deliveries` e `POST /api/v1/webhooks/{id}/rotate-secret`

**Histórico:** devolve as últimas 100 entregas do webhook, da mais nova para a mais antiga (sem paginação). Só leitura.

- **Headers (as duas chamadas):** `Authorization` (qualquer papel).

Resposta `200`:

    { "data": [ { "eventId": "e5...", "attempt": 1, "success": true, "httpStatus": 200,
        "durationMs": 180, "payload": { "...": "..." }, "responseBody": "ok", "error": null,
        "createdAt": "2026-12-24T12:00:02.000Z" } ] }

**Decisão deste FDD** (não discutida na reunião): o `payload` não fica em `webhook_deliveries`; vem de `webhook_outbox` ou, se o evento esgotou, de `webhook_dead_letter`, pelo `event_id`.

**Rotação:** o caminho `rotate-secret` e a coluna `previous_secret` são propostas deste FDD (a reunião só disse "pela API" e "24 h em paralelo"). Body vazio. Cada chamada gera uma secret nova e a anterior segue válida por 24 h.

Resposta `200`: `{ "id": "w1...", "secret": "whsec_...", "previousSecretExpiresAt": "2026-12-25T12:00:00.000Z" }`

| Status | Quando |
| --- | --- |
| 200 | Histórico ou nova secret devolvidos |
| 401 | Token ausente ou inválido |
| 404 | Webhook não existe (`WEBHOOK_NOT_FOUND`) |

### FDD-CONTRATO-06 — `POST /api/v1/admin/webhooks/dead-letter/{id}/replay`

Recoloca o evento da dead letter na outbox (FDD-FLUXO-04). Exige papel `ADMIN`. Body vazio. Não é idempotente. **Proposta deste FDD** (não discutida na reunião): se já houver linha na outbox com aquele `event_id`, em qualquer status, inclusive `DELIVERED`, responde 409 e nada muda. Se o evento esgotar as tentativas de novo, sai da outbox e pode ter novo replay. A repetição do replay segue pendente (RFC-QA-13).

- **Headers:** `Authorization` (papel `ADMIN`).

Resposta `202`:

    { "eventId": "e5...", "status": "PENDING", "attempts": 0 }

| Status | Quando |
| --- | --- |
| 202 | Evento voltou para a fila |
| 401 | Token ausente ou inválido |
| 403 | Usuário não é `ADMIN` (`FORBIDDEN`) |
| 404 | Item não existe na dead letter (`WEBHOOK_DEAD_LETTER_NOT_FOUND`) |
| 409 | Evento já está na outbox (`WEBHOOK_REPLAY_CONFLICT`) |

### FDD-CONTRATO-07 — Payload enviado ao cliente

Renderizado na inserção (ADR-007). Sem `items`: o cliente consulta `GET /api/v1/orders/{id}`. Limite: 64 KB.

    { "event_id": "e5...", "event_type": "order.status_changed", "timestamp": "2026-12-24T12:00:00.000Z",
      "order_id": "o1...", "order_number": "ORD-000001", "from_status": "PAID", "to_status": "PROCESSING",
      "customer_id": "c0a8...", "total_cents": 15000 }

`from_status` e `to_status` usam o enum `OrderStatus`. Outros "campos básicos" além de `total_cents` não foram definidos.

### FDD-CONTRATO-08 — Headers do envio

| Header | Valor |
| --- | --- |
| `Content-Type` | `application/json` |
| `X-Event-Id` | UUID do evento, igual ao `event_id` do corpo |
| `X-Webhook-Id` | `id` do webhook |
| `X-Signature` | HMAC-SHA256 do corpo, em hex, com a secret do webhook |
| `X-Timestamp` | Hora do envio, ISO 8601. Fica **fora** da assinatura (RFC-QA-14) |

### FDD-CONTRATO-09 — Tabelas novas

**`webhooks`**

| Coluna | Tipo | Regra |
| --- | --- | --- |
| id | CHAR(36) | PK, UUID |
| customer_id | CHAR(36) | FK `customers`, índice |
| url | VARCHAR(2048) | Só https |
| statuses | JSON | Lista de `OrderStatus` |
| secret | VARCHAR(255) | Recuperável (não é hash). Forma de guardar em aberto (RFC-QA-08) |
| previous_secret | VARCHAR(255) | Nulo. Vale até `previous_secret_expires_at` |
| previous_secret_expires_at | DATETIME | Nulo. 24 h após a rotação |
| active | BOOLEAN | Padrão `true` |
| deleted_at | DATETIME | Nulo. Preenchido pelo `DELETE` (soft delete) |
| created_at, updated_at | DATETIME | |

**`webhook_outbox`**

| Coluna | Tipo | Regra |
| --- | --- | --- |
| id | CHAR(36) | PK. É o `event_id` |
| webhook_id | CHAR(36) | FK `webhooks` |
| order_id | CHAR(36) | Ordem por pedido |
| payload | JSON | Snapshot (ADR-007) |
| status | ENUM | `PENDING`, `PROCESSING`, `DELIVERED` |
| attempts | INT | Começa em 0 |
| next_attempt_at | DATETIME | Índice junto com `status` |
| last_error | TEXT | Nulo |
| request_id | VARCHAR(64) | Nulo. `requestId` da mudança de status, cortado em 64 caracteres (proposta deste FDD) |
| created_at | DATETIME | Índice |

**`webhook_dead_letter`**: `id` (PK), `event_id`, `webhook_id`, `order_id`, `payload` (JSON), `reason` (VARCHAR), `failed_at`, `replayed_by` (nulo), `replayed_at` (nulo).

**`webhook_deliveries`**: `id` (PK), `event_id`, `webhook_id` (índice com `created_at`), `attempt` (INT), `success` (BOOLEAN), `http_status` (nulo), `duration_ms`, `response_body` (TEXT, truncado), `error` (nulo), `created_at`. Guarda o que o histórico (FDD-CONTRATO-05) mostra, menos o `payload`, lido por `event_id`. O truncamento de `response_body` não foi definido.

## Matriz de erros previstos

| ID | Código | HTTP status | Quando ocorre | Comportamento |
| --- | --- | --- | --- | --- |
| **FDD-ERRO-01** | `WEBHOOK_NOT_FOUND` | 404 | Webhook não existe (PATCH, DELETE, deliveries, rotação) | Responde erro, nada muda |
| **FDD-ERRO-02** | `WEBHOOK_DEAD_LETTER_NOT_FOUND` | 404 | Replay de item que não existe | Responde erro, nada muda |
| **FDD-ERRO-03** | `WEBHOOK_INVALID_URL` | 400 | URL cadastrada não é https | Responde erro, nada é gravado |
| **FDD-ERRO-04** | `WEBHOOK_PAYLOAD_TOO_LARGE` | — | Payload acima de 64 KB na inserção | Rollback da mudança de status; a chamada de `changeStatus` falha e nada é gravado (a confirmar, RFC-QA-12) |
| **FDD-ERRO-05** | `WEBHOOK_REPLAY_CONFLICT` | 409 | Replay de evento que já está na outbox | Responde erro, nada muda |
| **FDD-ERRO-06** | `WEBHOOK_TIMEOUT` | — | Cliente não responde em 10 s | Conta como falha, retry com backoff |
| **FDD-ERRO-07** | `WEBHOOK_DELIVERY_FAILED` | — | Cliente responde não `2xx` ou a rede falha | Retry com backoff |
| **FDD-ERRO-08** | `WEBHOOK_RETRIES_EXHAUSTED` | — | 6ª tentativa falhou | Evento vai à dead letter, log `error` |
| **FDD-ERRO-09** | `WEBHOOK_INACTIVE` | — | Webhook removido ou inativo no envio | Evento vai à dead letter sem tentar |

Erros de API usam `AppError` e as classes de `http-errors.ts`. `FORBIDDEN`, `UNAUTHORIZED` e `VALIDATION_ERROR` já existem.

## Estratégias de resiliência

- **FDD-REGRA-01** — Timeout de 10 s por chamada HTTP. Estourar conta como falha.
- **FDD-REGRA-02** — 6 envios por evento: 1 inicial e 5 retries. Esperas antes de cada retry: 1 min, 5 min, 30 min, 2 h e 12 h (cerca de 15 h até a última tentativa).
- **FDD-REGRA-03** — Esgotadas as 6 tentativas, o evento sai da outbox e vai à dead letter. Só o replay manual o reenvia.
- **FDD-REGRA-04** — Polling de 2 s, processamento em série, um único worker. Um cliente lento (até 10 s) atrasa os demais; isso ameaça a meta de 10 s (RFC-QA-11).
- **FDD-REGRA-05** — **Pendente.** Evento preso em `PROCESSING` depois de queda do worker: o tempo limite e a ação não foram definidos. Não inventamos o número.
- **FDD-REGRA-06** — **Pendente.** Erros HTTP do cliente (ex.: 4xx) sem retry: não decidido (RFC-QA-13). Hoje todo não `2xx` tem retry.
- **FDD-REGRA-07** — Limite de payload: 64 KB.
- **FDD-REGRA-08** — A secret anterior vale 24 h após a rotação. Como assinar nesse período está em aberto (RFC-QA-14).
- **FDD-REGRA-09** — Sem rate limit de saída nesta fase (RFC-QA-01).
- **FDD-REGRA-10** — **Pendente.** Tamanho do lote que o worker busca a cada 2 s: a reunião disse só "batch pequeno". Não inventamos o número.

## Integração com o sistema existente

| ID | Arquivo | O que muda |
| --- | --- | --- |
| **FDD-INTEG-01** | `src/modules/orders/order.service.ts` | `changeStatus` chama `publishWebhookEvent(tx, order, from, to, requestId)` dentro da `$transaction`, depois de `tx.orderStatusHistory.create`. Usa o `tx` já existente; não injeta repository. `create` não muda. **Proposta deste FDD:** `src/modules/orders/order.controller.ts` passa `req.id` a `changeStatus` no parâmetro opcional `requestId`, que o repassa a `publishWebhookEvent`. O `X-Request-Id` pode vir do cliente com qualquer tamanho, então o valor é cortado em 64 caracteres, para o insert não falhar e desfazer a mudança de status |
| **FDD-INTEG-02** | `prisma/schema.prisma` | Novos modelos `Webhook`, `WebhookOutbox`, `WebhookDeadLetter`, `WebhookDelivery` e enum de status da outbox, com relação a `Customer`. Nova migração em `prisma/migrations/` |
| **FDD-INTEG-03** | `src/app.ts` | `buildControllers()` cria `WebhookRepository` → `WebhookService` → `WebhookController` |
| **FDD-INTEG-04** | `src/routes/index.ts` | `Controllers` ganha `webhooks`. `buildApiRouter` registra `/webhooks` e `/admin/webhooks`. As rotas reusam `authenticate` e, no replay, `requireRole('ADMIN')` de `src/middlewares/auth.middleware.ts`, sem mudar esse arquivo (ID FDD-INTEG-05 removido) |
| **FDD-INTEG-06** | `src/shared/logger/index.ts` | `redactPaths` ganha `*.secret`, `*.previousSecret` e `*.signature` (RFC-QA-08) |
| **FDD-INTEG-07** | `src/config/env.ts` | Novas variáveis no `envSchema` Zod (ver Dependências) |
| **FDD-INTEG-08** | `src/server.ts` | Modelo do bootstrap e do shutdown para o novo `src/worker.ts`, que usa `createPrismaClient()` de `src/config/database.ts` |
| **FDD-INTEG-09** | `package.json` | Novo script `worker` e `build` já cobre `src/worker.ts`. `uuid` 11.0.3 já existe para o `event_id` |
| **FDD-INTEG-10** | `tests/setup.ts` | `beforeEach` apaga também as 4 tabelas novas, antes de `customer` e `order` (FKs) |
| **FDD-INTEG-11** | `src/shared/errors/app-error.ts` | `WebhookNotFoundError` e demais erros do módulo estendem `AppError` (em `src/modules/webhooks/`). Cliente inexistente reusa `NotFoundError` de `http-errors.ts`. **Proposta deste FDD:** `validate` (`src/middlewares/validate.middleware.ts`) troca todo `ZodError` por `VALIDATION_ERROR`, mas repassa outros erros ao error middleware. Por isso, a checagem de https continua no schema Zod do módulo, em um refinamento que lança `WebhookInvalidUrlError` (estende `AppError`, 400, `WEBHOOK_INVALID_URL`). Vale no POST e no PATCH. O middleware não muda |

Arquivos novos: `src/worker.ts`, `src/modules/webhooks/` (`webhook.routes.ts`, `.controller.ts`, `.service.ts`, `.repository.ts`, `.schemas.ts`, `webhook.processor.ts`, `publish-webhook-event.ts`).

## Observabilidade

**Métricas** (o projeto não tem sistema de métricas hoje; definir o destino antes de implementar)
- **FDD-OBS-01** — `webhook_outbox_pending` (gauge): eventos `PENDING`.
- **FDD-OBS-02** — `webhook_deliveries_total` (contador, por `success`).
- **FDD-OBS-03** — `webhook_delivery_duration_ms` (histograma).
- **FDD-OBS-04** — `webhook_dead_letter_total` (contador).

**Logs** (Pino)
- `info` a cada entrega: `eventId`, `webhookId`, `attempt`, `httpStatus`, `durationMs`.
- `warn` a cada falha: `eventId`, `attempt`, `error`, `nextAttemptAt`.
- `error` ao ir para a dead letter: `eventId`, `reason`.
- `info` no replay: `userId`, `deadLetterId`, `eventId`.
- Nunca logar `secret` nem `X-Signature`.

**Tracing**
- O `X-Request-Id` da mudança de status (`req.id`) vai para `webhook_outbox.request_id`, cortado em 64 caracteres, e aparece nos logs do worker (proposta deste FDD, FDD-INTEG-01).

## Dependências e compatibilidade

- **Nova biblioteca:** nenhuma obrigatória. `crypto` do Node faz o HMAC, e `fetch`/`AbortController` (Node >= 20) fazem o envio.
- **Novas variáveis de ambiente** (padrão): `WEBHOOK_POLL_INTERVAL_MS` (2000), `WEBHOOK_TIMEOUT_MS` (10000), `WEBHOOK_MAX_PAYLOAD_BYTES` (65536).
- **Migração:** só cria tabelas. Não altera tabelas existentes.
- **Compatibilidade:** nenhum endpoint atual muda. Há um segundo processo para subir (`npm run worker`).
- **Custo em `changeStatus`:** mais um insert por webhook interessado dentro da transação.

## Critérios de aceite técnicos

- [ ] Mudar o status de um pedido com webhook que quer aquele status grava 1 linha em `webhook_outbox` na mesma transação (FDD-FLUXO-01).
- [ ] Se nenhum webhook do cliente quer o status, a outbox fica vazia (FDD-FLUXO-01).
- [ ] Se o insert na outbox falhar, o status do pedido não muda (FDD-FLUXO-01).
- [ ] Um evento `PENDING` é enviado em até 2 s com `X-Event-Id`, `X-Webhook-Id`, `X-Signature` e `X-Timestamp` (FDD-FLUXO-02, FDD-CONTRATO-08).
- [ ] `X-Signature` bate com o HMAC-SHA256 do corpo e da secret (FDD-CONTRATO-08).
- [ ] Resposta `2xx` marca o evento `DELIVERED` e grava 1 linha em `webhook_deliveries` (FDD-FLUXO-02).
- [ ] Cliente que não responde em 10 s gera falha e reagenda para 1 min depois (FDD-REGRA-01, FDD-REGRA-02).
- [ ] A 6ª falha move o evento para `webhook_dead_letter` e o apaga da outbox (FDD-FLUXO-04, FDD-REGRA-03).
- [ ] `POST /api/v1/webhooks` com `http://` responde 400 `WEBHOOK_INVALID_URL` (FDD-CONTRATO-01).
- [ ] `GET /api/v1/webhooks/{id}/deliveries` devolve no máximo 100 itens (FDD-CONTRATO-05).
- [ ] O replay com papel `OPERATOR` responde 403; com `ADMIN` responde 202 e o evento volta `PENDING` com `attempts = 0` (FDD-CONTRATO-06).
- [ ] O log não contém a secret nem `X-Signature` (FDD-INTEG-06).
- [ ] Payload acima de 64 KB não grava evento e a mudança de status sofre rollback (FDD-FLUXO-01, FDD-REGRA-07; pendente RFC-QA-12).
- [ ] `POST /api/v1/webhooks/{id}/rotate-secret` devolve secret nova e a anterior continua válida por 24 h (FDD-CONTRATO-05, FDD-REGRA-08). A forma de assinar nesse período está pendente (RFC-QA-14).
- [ ] `PATCH` com campo desconhecido responde 400; `DELETE` responde 204 e uma segunda chamada responde 404 (FDD-CONTRATO-03, FDD-CONTRATO-04).
- [ ] Evento de webhook removido ou inativo vai à dead letter com `WEBHOOK_INACTIVE`, sem chamada HTTP (FDD-FLUXO-02).
- [ ] O replay grava no log `info` `userId`, `deadLetterId` e `eventId` (FDD-FLUXO-04).
- [ ] Replay de evento já na outbox responde 409 `WEBHOOK_REPLAY_CONFLICT` (FDD-CONTRATO-06).
- [ ] No SIGTERM, o worker termina o envio em curso, não pega novos e fecha o Prisma (FDD-FLUXO-02).

## Riscos e mitigação

| ID | Risco | Impacto | Mitigação |
| --- | --- | --- | --- |
| **FDD-RISCO-01** | Worker único cai | Nenhum envio até o reinício | Reinício automático e monitorar `webhook_outbox_pending` |
| **FDD-RISCO-02** | Evento preso em `PROCESSING` (FDD-REGRA-05) | At-least-once quebrada para esse evento | Definir tempo limite antes do deploy |
| **FDD-RISCO-03** | Cliente lento atrasa os demais | Meta de 10 s estourada | Timeout de 10 s; acompanhar `webhook_delivery_duration_ms` |
| **FDD-RISCO-04** | Registro público aceita `ADMIN` e não há vínculo usuário–cliente (RFC-QA-06, RFC-QA-07) | Qualquer um faz replay ou lê webhooks de outro cliente | Resolver na revisão de segurança, antes do deploy |
| **FDD-RISCO-05** | Secret vaza em log | Terceiro assina eventos falsos | `redactPaths` (FDD-INTEG-06) e revisão de segurança |
| **FDD-RISCO-06** | Outbox cresce sem parar | Consultas lentas | Índice `(status, next_attempt_at)` e acompanhar o tamanho; arquivar na próxima fase |
| **FDD-RISCO-07** | Cliente não deduplica | Processa o evento duas vezes | Documentar at-least-once e `X-Event-Id` no portal |

## Referências

- [PRD](PRD.md)
- [RFC](RFC.md)
- [ADR-001](adrs/ADR-001-outbox-no-mysql.md): outbox no MySQL.
- [ADR-002](adrs/ADR-002-worker-unico-separado-com-polling.md): worker único com polling.
- [ADR-003](adrs/ADR-003-retry-com-backoff-exponencial.md): retry com backoff.
- [ADR-004](adrs/ADR-004-dead-letter-em-tabela-separada.md): dead letter e replay.
- [ADR-005](adrs/ADR-005-assinatura-hmac-sha256-por-endpoint.md): assinatura HMAC.
- [ADR-006](adrs/ADR-006-entrega-at-least-once-com-event-id.md): at-least-once e `X-Event-Id`.
- [ADR-007](adrs/ADR-007-payload-renderizado-na-insercao.md): payload renderizado na inserção.
- [ADR-008](adrs/ADR-008-reuso-dos-padroes-do-projeto.md): reuso dos padrões do projeto.
