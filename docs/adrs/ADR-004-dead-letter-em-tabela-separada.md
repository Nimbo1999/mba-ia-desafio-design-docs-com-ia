# ADR-004 — Dead letter em tabela separada, com replay manual

## Status

Aceito

## Contexto

A entrega de um webhook pode esgotar as tentativas e virar falha permanente.
Esse evento precisa continuar disponível para investigação e para um novo envio depois que o problema for corrigido.
A outbox é lida a cada ciclo de envio e deve continuar simples de consultar.
Reenviar eventos mexe na entrega de dados de pedidos a sistemas externos, então precisa de controle de acesso e auditoria.

## Decisão

**ADR-004** — Vamos mover as falhas permanentes para uma tabela de dead letter separada da outbox, `webhook_dead_letter`, com o payload, o motivo da falha e o timestamp.
Isso deixa a leitura da outbox mais limpa e guarda a evidência para depuração e reprocessamento.

- O reprocessamento é manual, pelo endpoint `POST /admin/webhooks/dead-letter/:id/replay`, que recoloca o evento na outbox como pendente.
- O endpoint exige a role `ADMIN`, reaproveitando o `requireRole` existente.
- Cada replay registra em log quem o executou, para auditoria.

## Alternativas Consideradas

- **ADR-004-ALT-01** — Marcar o evento como "failed" na própria outbox. Descartada: mistura falhas permanentes com a fila de trabalho e deixa a leitura da outbox menos limpa.

## Consequências

### Positivas

- A outbox principal fica focada nos eventos em processamento.
- Cada falha permanente fica guardada com payload e motivo.
- Um evento pode ser reenviado sem alterar o banco à mão.

### Negativas

- Há mais uma tabela para modelar e manter, e mover o evento passa a envolver duas tabelas.
- Nada é reenviado sozinho: alguém precisa perceber a falha e acionar o replay.
- Um evento reenviado pode chegar depois de eventos mais novos do mesmo pedido.
- Em aberto: retenção da dead letter, o destino do registro após o replay, o reinício da contagem de tentativas e a repetição do replay.
- **Risco em aberto, a levar à revisão de segurança:** `POST /auth/register` não exige autenticação e aceita `role`. Qualquer pessoa pode se registrar como `ADMIN`, então a exigência de `ADMIN` no replay não protege o endpoint.
- **Risco em aberto, a levar à revisão de segurança:** não há vínculo entre usuário e cliente (`User` não tem `customerId`). Qualquer usuário autenticado poderia gerenciar webhooks de qualquer cliente.

### Trade-offs

- **ADR-004-TO-01** — Ganhamos uma outbox mais limpa e evidência isolada das falhas, pagamos com uma tabela a mais e a movimentação entre tabelas.
- **ADR-004-TO-02** — Ganhamos controle sobre o que é reenviado, pagamos com intervenção manual de um administrador.

## Referências

- `src/middlewares/auth.middleware.ts`: `authenticate` e `requireRole`, usados no endpoint de replay.
- `src/shared/logger/index.ts`: logger usado para registrar quem fez o replay.
- `src/modules/auth/auth.routes.ts`: expõe o registro sem autenticação.
- `src/modules/auth/auth.schemas.ts`: o schema de registro aceita `role`.
- `prisma/schema.prisma`: receberá a tabela de dead letter; hoje `User` não tem vínculo com `Customer`.
- `src/modules/webhooks` (a criar): módulo que receberá o endpoint de replay.
- [ADR-001](ADR-001-outbox-no-mysql.md): define a outbox para onde o evento volta.
- [ADR-002](ADR-002-worker-unico-separado-com-polling.md): define o worker que processa a outbox.
- [ADR-003](ADR-003-retry-com-backoff-exponencial.md): define quando uma falha vira permanente.
