# ADR-007 — Payload renderizado e guardado na inserção do evento

## Status

Aceito

## Contexto

A mudança de status de um pedido gera um evento na outbox, enviado depois por um processo separado.
Entre a gravação e o envio há um intervalo, que pode chegar a horas quando há novas tentativas.
Nesse intervalo o pedido pode mudar de novo, e um pedido cancelado pode até ser excluído.
O evento notifica uma mudança de status específica, e é preciso definir de quando são os dados enviados.

## Decisão

**ADR-007** — Vamos renderizar o payload no momento em que o evento é inserido na outbox e guardá-lo pronto, na mesma transação que muda o status.
O envio, as novas tentativas e o reprocessamento usam esse conteúdo guardado, sem montá-lo de novo.
O motivo principal: o evento reflete o estado do pedido quando o status mudou, mesmo que o pedido mude depois.
A lista de campos e o limite de tamanho do payload ficam no FDD.

## Alternativas Consideradas

- **ADR-007-ALT-01** — Guardar só o `order_id` e renderizar o payload na hora do envio. Descartada: o evento passaria a mostrar o estado do pedido no envio, que pode já não corresponder à mudança notificada.

## Consequências

### Positivas

- Cada evento continua fiel à mudança que o gerou, mesmo com várias mudanças em sequência.
- O mesmo evento leva o mesmo conteúdo em todas as tentativas.
- Montar o envio não exige consultar o pedido de novo.

### Negativas

- A outbox ocupa mais armazenamento, pois cada linha guarda o payload completo.
- O arquivamento das linhas já entregues não faz parte desta entrega. Até existir, a tabela só cresce.
- Os dados podem estar desatualizados no momento do envio. Para o estado atual, o cliente consulta `GET /api/v1/orders/:id`.
- Eventos já gravados mantêm o formato antigo se o formato do payload mudar. É uma limitação em aberto.

### Trade-offs

- **ADR-007-TO-01** — Ganhamos um evento fiel ao momento da mudança de status, pagamos com dados que podem estar desatualizados no envio.

## Referências

- `src/modules/orders/order.service.ts`: `changeStatus` roda em uma transação, onde o payload será renderizado e gravado.
- `src/modules/orders/order.routes.ts`: expõe `GET /:id`, usado pelo cliente para obter o estado atual.
- `prisma/schema.prisma`: o modelo `Order` é a origem dos dados; a tabela da outbox será incluída aqui.
- `docs/FDD.md`: vai detalhar os campos e o limite de tamanho do payload.
- [ADR-001](ADR-001-outbox-no-mysql.md): define a outbox onde o payload é guardado.
- [ADR-003](ADR-003-retry-com-backoff-exponencial.md): define as novas tentativas que reenviam o mesmo conteúdo.
- [ADR-004](ADR-004-dead-letter-em-tabela-separada.md): define o destino e o reprocessamento dos eventos que falham.
