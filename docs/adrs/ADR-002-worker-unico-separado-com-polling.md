# ADR-002 — Worker único, em processo separado, com polling da outbox

## Status

Aceito

## Contexto

Os eventos de mudança de status gravados na outbox precisam ser lidos e enviados por HTTP aos clientes.
A meta é entregar em menos de 10 segundos. O banco é MySQL, que não notifica processos externos.
A equipe é pequena e quer manter a mesma stack, sem infraestrutura nova.
Um mesmo pedido pode mudar de status várias vezes em sequência, e a ordem de envio importa.
Hoje o projeto tem um único ponto de entrada, o da API.

## Decisão

**ADR-002** — Vamos consumir a outbox com um único worker, em processo separado da API
(`src/worker.ts` (a criar), script `npm run worker`), com a mesma `DATABASE_URL` e um `PrismaClient` próprio.
A cada 2 segundos, busca os eventos pendentes mais antigos (por `created_at`), processa e marca o resultado.
A ordem de envio é garantida apenas por `order_id` e somente enquanto houver um único worker.
O motivo principal é atender a meta de tempo do jeito mais simples, sem que reiniciar a API derrube o envio.

## Alternativas Consideradas

- **ADR-002-ALT-01** — Trigger no banco para reagir a cada evento. Descartada: a trigger do MySQL só executa SQL; avisar o worker exigiria um improviso, como escrever em arquivo ou chamar um endpoint.
- **ADR-002-ALT-02** — Rodar o worker dentro do processo da API. Descartada: reiniciar a API pararia também o envio.
- **ADR-002-ALT-03** — Vários workers em paralelo, com partição por `order_id` ou lock pessimista. Descartada por ora: sem essa coordenação a ordem se perde, e a complexidade não se justifica agora.

## Consequências

### Positivas

- A API e o envio reiniciam e falham de forma independente.
- Nenhuma infraestrutura nova: mesmo banco, mesma linguagem e mesmo ORM.
- Com um só consumidor, a ordem por pedido sai do próprio `created_at`, sem lock nem partição.

### Negativas

- O polling soma até 2 segundos de atraso à entrega e consulta o banco mesmo sem eventos.
- Há um segundo processo para subir e monitorar.
- Não escala horizontalmente. Uma segunda instância do worker quebra a garantia de ordem.
- Não há ordem global entre pedidos diferentes.
- O retry com backoff pode quebrar a ordem por pedido: um evento reagendado pode ser ultrapassado por um posterior do mesmo pedido. Limitação identificada na análise, ainda a confirmar; a proposta é o cliente se orientar pelo status e pelo timestamp do payload.
- Em aberto: com processamento em série, um cliente lento (timeout de 10 segundos) atrasa os demais e pode estourar a meta de entrega abaixo de 10 segundos.
- Em aberto: se o worker cair no meio de um envio, o evento pode ficar preso no estado "processando" e não ser mais lido, o que ameaça a garantia at-least-once.

### Trade-offs

- **ADR-002-TO-01** — Ganhamos simplicidade com polling, pagamos com até 2 segundos de atraso e consultas periódicas ao banco.
- **ADR-002-TO-02** — Ganhamos isolamento em relação à API, pagamos com mais um processo para operar.
- **ADR-002-TO-03** — Ganhamos ordem por pedido sem coordenação, pagamos sem escala horizontal e sem ordem global.

## Referências

- `src/server.ts`: ponto de entrada da API, com bootstrap e shutdown gracioso; modelo para o worker.
- `src/worker.ts` (a criar): ponto de entrada do worker.
- `src/config/database.ts`: `createPrismaClient()` dá ao worker sua própria instância; `package.json` receberá o script `worker`.
- [ADR-001](ADR-001-outbox-no-mysql.md): define a outbox que o worker consome.
- [ADR-003](ADR-003-retry-com-backoff-exponencial.md): o reagendamento afeta a ordem por pedido.
- [ADR-006](ADR-006-entrega-at-least-once-com-event-id.md): define a garantia afetada por eventos presos.
