# ADR-001 — Outbox no MySQL para eventos de webhook

## Status

Aceito

## Contexto

Clientes B2B precisam ser avisados, em menos de 10 segundos, quando o status de um pedido muda.
A mudança de status já é uma transação pesada: atualiza o pedido, grava o histórico e pode mexer no estoque.
O endpoint do cliente é externo e pode estar lento ou fora do ar.
Não pode haver status alterado sem o evento registrado, nem evento de uma mudança que foi desfeita.
A equipe é pequena e a aplicação só tem o MySQL, sem filas nem workers.

## Decisão

**ADR-001** — Vamos usar o padrão Outbox no MySQL que já existe.
`OrderService.changeStatus` vai inserir o evento em uma tabela de outbox, na mesma transação que muda o status,
por uma função que recebe o client da transação (por exemplo, `publishWebhookEvent`), sem injetar um repository de webhooks.
Se a inserção falhar, a mudança de status sofre rollback. Se nenhum webhook do cliente quiser aquele status, nada é inserido.
O envio HTTP acontece depois, fora da transação, por um worker separado.
O motivo principal é garantir a consistência entre status e evento sem infraestrutura nova.

## Alternativas Consideradas

- **ADR-001-ALT-01** — Chamada HTTP síncrona dentro do service de pedidos. Descartada: um cliente lento
  travaria a mudança de status, e um cliente fora do ar forçaria a escolher entre rollback e perder o aviso.
- **ADR-001-ALT-02** — Redis Streams ou outra fila externa. Descartada: exige operar mais infraestrutura, excessivo para a equipe.

## Consequências

### Positivas

- Se a mudança de status é confirmada, o evento fica registrado. Se é desfeita, o evento some junto.
- A lentidão ou queda do cliente não afeta a mudança de status.
- Nenhum serviço novo para operar.

### Negativas

- A transação de `changeStatus` passa a fazer mais trabalho no banco.
- Um erro na outbox impede a mudança de status, mesmo com o restante da operação correto.
- As linhas entregues se acumulam. O arquivamento está fora do escopo e segue em aberto.
- `OrderService.create` grava `PENDING` sem passar por `changeStatus`; por esta decisão, a criação não gera evento.
- O payload tem limite de 64 KB. Está em aberto se estourar o limite na inserção deve desfazer a mudança de status.

### Trade-offs

- **ADR-001-TO-01** — Ganhamos consistência entre status e evento, pagamos com mais escrita na transação.
- **ADR-001-TO-02** — Ganhamos a certeza de que não há mudança sem evento, pagamos com a mudança de status
  desfeita quando a outbox falha.
- **ADR-001-TO-03** — Ganhamos não ter infraestrutura nova, pagamos com uma tabela no MySQL que acumula
  linhas entregues.

## Referências

- `src/modules/orders/order.service.ts`: `changeStatus` abre a transação onde o evento será inserido.
- `prisma/schema.prisma`: receberá a tabela de outbox.
- `src/modules/webhooks/` (a criar): conterá a função que grava o evento com o client da transação.
- [ADR-002](ADR-002-worker-unico-separado-com-polling.md): define o worker que lê a outbox.
- [ADR-007](ADR-007-payload-renderizado-na-insercao.md): define o que é gravado no evento.
