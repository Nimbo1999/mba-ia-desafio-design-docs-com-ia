# ADR-003 — Retry de webhooks com backoff exponencial e limite de tentativas

## Status

Aceito

## Contexto

O endpoint do cliente, que está fora da nossa infraestrutura, pode estar lento ou fora do ar na hora do envio.
Já houve indisponibilidade de duas horas em manutenção planejada de cliente, e o evento não pode se perder nesse caso.
Por outro lado, um cliente que sumiu não pode deixar eventos pendentes para sempre.
Um envio sem resposta também não pode prender o processamento por tempo indeterminado.

## Decisão

**ADR-003** — Vamos reenviar o webhook que falhar com backoff exponencial e um número limitado de tentativas.

- São até 6 envios por evento: 1 envio inicial e 5 retries. O limite de 5 conta só os retries, sem o envio inicial.
- As esperas antes de cada retry são de 1 min, 5 min, 30 min, 2 h e 12 h.
- Cada chamada HTTP tem timeout de 10 segundos. Estourar o timeout conta como falha.
- Se o último retry falhar, o evento vai para a dead letter queue ([ADR-004](ADR-004-dead-letter-em-tabela-separada.md)).

O motivo principal é cobrir indisponibilidades de algumas horas sem deixar o evento pendente para sempre
(cerca de 15 horas entre a primeira falha e a última tentativa).

## Alternativas Consideradas

- **ADR-003-ALT-01** — Apenas 3 retries, desistindo mais cedo. Descartada: o evento morreria em cerca de meia hora, antes do fim de uma manutenção de duas horas.
- **ADR-003-ALT-02** — Retry indefinido com backoff. Descartada: se o cliente sumir, o evento fica pendente para sempre.

## Consequências

### Positivas

- Falhas passageiras e manutenções de algumas horas se resolvem sem ação manual.
- Todo evento tem um fim: é entregue ou vai para a dead letter queue.
- Um cliente que não responde ocupa no máximo 10 segundos por chamada.

### Negativas

- A entrega pode atrasar cerca de 15 horas, bem além da meta de 10 segundos. Passado esse prazo, só há reprocessamento manual.
- O retry pode quebrar a ordem por pedido: um evento mais novo pode chegar antes de um antigo que aguarda reenvio. Limitação identificada na análise, ainda a confirmar; a proposta é o cliente se orientar pelo status e pelo timestamp do payload (ver [ADR-002](ADR-002-worker-unico-separado-com-polling.md)).
- Um cliente que responde depois de 10 segundos pode ter processado o evento e recebê-lo de novo (ver [ADR-006](ADR-006-entrega-at-least-once-com-event-id.md)).
- Com um único worker, chamadas lentas podem atrasar os eventos de outros clientes.
- Em aberto: não está definido se algum tipo de resposta HTTP de erro deve dispensar o retry.

### Trade-offs

- **ADR-003-TO-01** — Ganhamos tolerância a indisponibilidades longas, pagamos com entregas que podem chegar cerca de 15 horas depois.
- **ADR-003-TO-02** — Ganhamos uma fila sem eventos pendentes para sempre, pagamos com reprocessamento manual quando os retries se esgotam.
- **ADR-003-TO-03** — Ganhamos um worker que não fica preso em cliente lento, pagamos tratando como falha uma resposta que chegaria depois de 10 segundos.

## Referências

- `src/modules/webhooks/webhook.processor.ts` (a criar): fará o envio, aplicará o timeout e agendará os retries.
- `prisma/schema.prisma`: receberá o modelo da outbox, que precisa guardar o controle das tentativas.
- [ADR-001](ADR-001-outbox-no-mysql.md): define a outbox de onde saem os eventos a enviar.
- [ADR-002](ADR-002-worker-unico-separado-com-polling.md): define o worker e a garantia de ordem por pedido.
- [ADR-004](ADR-004-dead-letter-em-tabela-separada.md): define o destino dos eventos que esgotam os retries.
- [ADR-006](ADR-006-entrega-at-least-once-com-event-id.md): define como o cliente lida com eventos repetidos.
