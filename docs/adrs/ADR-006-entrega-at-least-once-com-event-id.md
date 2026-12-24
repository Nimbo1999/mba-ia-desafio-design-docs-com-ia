# ADR-006 — Entrega at-least-once com X-Event-Id

## Status

Aceito

## Contexto

Os webhooks avisam sistemas externos sobre mudanças de status de pedidos, por HTTP.
O envio pode falhar de forma ambígua: o cliente processa o evento, mas a confirmação não chega.
Nesse caso, não dá para saber se é seguro desistir, e reenviar pode repetir o evento.
É preciso definir qual garantia de entrega os clientes recebem. A equipe é pequena.

## Decisão

**ADR-006** — Vamos garantir entrega at-least-once: o cliente pode receber o mesmo evento mais de uma vez.
Cada evento recebe um UUID quando entra na outbox, único por evento.
Esse identificador vai no header `X-Event-Id`, e o cliente o usa para descartar os duplicados.
O motivo principal é a simplicidade: não exige coordenação entre os dois lados e é um padrão comum de mercado.

## Alternativas Consideradas

- **ADR-006-ALT-01** — Garantia exactly-once. Descartada: exige coordenação entre a plataforma e o cliente e é muito mais complexa.

## Consequências

### Positivas

- Um envio com resultado incerto pode ser repetido, porque o cliente consegue reconhecer a repetição.
- Não há protocolo de confirmação entre os dois lados além da chamada HTTP.

### Negativas

- O cliente pode receber eventos duplicados.
- O cliente fica responsável por guardar os identificadores já recebidos e descartar as repetições. Se não fizer isso, pode processar o mesmo evento duas vezes.
- A garantia e o uso do `X-Event-Id` precisam ser documentados de forma destacada para os clientes.
- As tentativas automáticas têm limite (ver [ADR-003](ADR-003-retry-com-backoff-exponencial.md)). Esgotado o limite, o evento só volta a ser enviado por reprocessamento manual.
- Em aberto: não está definido se o reprocessamento a partir da dead letter mantém o `X-Event-Id` original. Se gerar outro, o cliente não reconhece a repetição.
- Em aberto: não está definido por quanto tempo o cliente deve guardar os identificadores recebidos.
- O risco de um evento ficar preso em "processando", sem novo envio, é tratado no [ADR-002](ADR-002-worker-unico-separado-com-polling.md).

### Trade-offs

- **ADR-006-TO-01** — Ganhamos uma entrega muito mais simples de construir, pagamos com a possibilidade de eventos duplicados.
- **ADR-006-TO-02** — Ganhamos uma plataforma sem coordenação de estado com o cliente, pagamos transferindo a ele o trabalho de deduplicar.

## Referências

- `src/modules/orders/order.service.ts`: `changeStatus` é a transação em que o evento passará a entrar na outbox.
- `src/modules/webhooks` (a criar): módulo que gerará o identificador do evento e o enviará no header.
- `package.json`: a dependência `uuid` já está no projeto e pode gerar o identificador.
- [ADR-001](ADR-001-outbox-no-mysql.md): define a outbox em que o evento entra.
- [ADR-002](ADR-002-worker-unico-separado-com-polling.md): define o worker que envia os eventos.
- [ADR-003](ADR-003-retry-com-backoff-exponencial.md): define as novas tentativas, que reenviam o mesmo evento.
- [ADR-004](ADR-004-dead-letter-em-tabela-separada.md): define a dead letter e o reprocessamento.
