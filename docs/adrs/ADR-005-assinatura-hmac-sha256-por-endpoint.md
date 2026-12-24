# ADR-005 — Assinatura HMAC-SHA256 com secret por endpoint

## Status

Aceito

## Contexto

Os webhooks levam dados de pedidos para endpoints fora da nossa infraestrutura.
O cliente precisa confirmar que a requisição veio da plataforma e que o corpo não foi alterado no caminho.
Uma secret pode vazar, por exemplo em logs do próprio cliente.
Trocar a secret não pode obrigar o cliente a atualizar os sistemas dele no mesmo instante.

## Decisão

**ADR-005** — Vamos assinar cada envio com HMAC-SHA256 sobre o corpo do request e mandar a assinatura no header `X-Signature`.
Cada endpoint de webhook terá uma secret única, gerada pela plataforma.
O cliente poderá rotacionar a secret pela API. A antiga e a nova convivem por 24 horas e, depois disso, a antiga deixa de valer.
HMAC-SHA256 é amplamente suportado, e a secret por endpoint limita o estrago de um vazamento.

## Alternativas Consideradas

- **ADR-005-ALT-01** — Uma secret global da plataforma, usada em todos os envios. Descartada: se ela vazar, todos os endpoints ficam comprometidos.

## Consequências

### Positivas

- O cliente confirma a origem e a integridade do corpo com bibliotecas comuns.
- O vazamento de uma secret afeta um só endpoint.
- O cliente migra para a secret nova dentro das 24 horas, sem quebrar a integração.

### Negativas

- O cliente precisa implementar a verificação e tratar a rotação. Em aberto: como os envios são assinados durante as 24 horas em que as duas secrets valem; isso deve ser definido no contrato.
- A secret antiga continua em uso por 24 horas, mesmo que a troca seja por vazamento. Não há revogação imediata definida.
- O logger não mascara campos `secret`: `src/shared/logger/index.ts` cobre senha, token e headers de autenticação. Registrar um objeto com a secret a expõe no log.
- Em aberto: o `X-Timestamp` não entra na assinatura, então não protege contra replay. Quem capturar um envio pode repeti-lo com outro horário. Os demais headers também ficam sem assinatura.
- Em aberto: não está definido como armazenar a secret. O HMAC exige que ela seja recuperável, então guardar apenas um hash, como se faz com senhas, não serve.
- Em aberto, para a revisão de segurança: não há vínculo entre usuário e cliente (`User` não tem `customerId`). Assim, qualquer usuário autenticado poderia ver ou rotacionar secrets de qualquer cliente. O registro de usuários hoje é público.

### Trade-offs

- **ADR-005-TO-01** — Ganhamos verificação de origem e integridade, pagamos com trabalho de verificação do lado do cliente e uma secret compartilhada pelos dois lados.
- **ADR-005-TO-02** — Ganhamos isolamento entre endpoints, pagamos com uma secret para gerar, guardar e rotacionar em cada um.
- **ADR-005-TO-03** — Ganhamos rotação sem quebrar a integração, pagamos com a secret antiga ainda ativa por 24 horas.

## Referências

- `src/modules/webhooks/` (a criar): módulo que guardará a secret, fará a rotação e assinará os envios.
- `prisma/schema.prisma`: o modelo `User` não tem vínculo com `Customer`; receberá a configuração dos endpoints.
- `src/shared/logger/index.ts`: lista os campos mascarados nos logs.
- `src/middlewares/auth.middleware.ts`: autentica o usuário e informa só `id`, `email` e `role`.
- `src/modules/auth/auth.routes.ts`: expõe o registro público de usuários.
- [ADR-006](ADR-006-entrega-at-least-once-com-event-id.md): trata de envios repetidos e do identificador do evento.
- [ADR-007](ADR-007-payload-renderizado-na-insercao.md): define o corpo que será assinado.
