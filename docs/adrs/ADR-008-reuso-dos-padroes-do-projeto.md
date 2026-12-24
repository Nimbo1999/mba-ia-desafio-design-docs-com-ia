# ADR-008 — Reuso dos padrões do projeto no módulo de webhooks

## Status

Aceito

## Contexto

Os webhooks acrescentam endpoints, erros, logs, controle de acesso e um segundo processo à aplicação.
O projeto já tem um padrão para cada um desses pontos, em módulos por domínio.
A equipe é pequena e precisa entregar a feature em três sprints.

## Decisão

**ADR-008** — Vamos reusar ao máximo o que o projeto já tem, e o módulo de webhooks será igual aos outros.

- Código em `src/modules/webhooks` (a criar), com controller, service, repository, routes e schemas Zod.
- Erros estendem `AppError`, com códigos em UPPER_SNAKE e prefixo `WEBHOOK_`.
- Logs com o logger Pino atual, e o error middleware atual sem mudança.
- O replay da dead letter usa o `requireRole` existente.

O motivo principal é entregar com o que a equipe já conhece, sem componente novo para as mesmas funções.

## Alternativas Consideradas

- **ADR-008-ALT-01** — Criar padrões próprios para o módulo, com estrutura, erros e logs separados. Descartada: duplica o que já existe e deixa a API com dois jeitos de responder e registrar.

## Consequências

### Positivas

- O módulo segue uma estrutura que a equipe já conhece.
- Os erros `WEBHOOK_` saem no formato de resposta atual, sem mudar o error middleware.
- Nenhuma biblioteca nova de log ou de validação.

### Negativas

- O error middleware só cobre requisições HTTP. O worker precisa tratar os próprios erros.
- O logger não mascara campos `secret` hoje. A lista de campos mascarados precisa ser ampliada.
- O `validate` transforma todo `ZodError` em `VALIDATION_ERROR`. Um código `WEBHOOK_` vindo do schema exige lançar um erro próprio no refinamento.

### Trade-offs

- **ADR-008-TO-01** — Ganhamos um módulo igual aos outros, pagamos adaptando ao worker padrões pensados para a API.
- **ADR-008-TO-02** — Ganhamos validação e resposta de erro iguais às do resto da API, pagamos contornando o `validate` quando o erro precisa de código próprio.

## Referências

- `src/shared/errors/app-error.ts` e `src/shared/errors/http-errors.ts`: classes de erro reusadas.
- `src/middlewares/error.middleware.ts`: trata `AppError`, `ZodError` e erros do Prisma.
- `src/middlewares/auth.middleware.ts`: `authenticate` e `requireRole`.
- `src/middlewares/validate.middleware.ts`: aplica os schemas Zod.
- `src/shared/logger/index.ts`: logger Pino e campos mascarados.
- `src/app.ts` e `src/routes/index.ts`: onde o módulo é montado e registrado.
- [ADR-002](ADR-002-worker-unico-separado-com-polling.md): define o worker, fora do ciclo HTTP.
- [ADR-004](ADR-004-dead-letter-em-tabela-separada.md): define o replay restrito a `ADMIN`.
