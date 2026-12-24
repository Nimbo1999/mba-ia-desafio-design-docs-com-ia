# Ajustes finais: cobertura do tracker e ADRs

Instruções para o agente da próxima sessão. São dois itens: ampliar a cobertura do `docs/TRACKER.md` e ajustar os ADRs.

## Situação atual

- PRD, RFC, FDD, 7 ADRs e tracker estão prontos. A revisão geral foi feita, e as correções estão no commit `b6c5d6b`.
- O tracker tem 144 linhas: 131 com fonte `TRANSCRICAO` (91%) e 13 com fonte `CODIGO`. Os 100% de cobertura contam só os itens que têm ID nos documentos.
- O `README.md` ainda é o enunciado do desafio. A troca pelo README do processo é obrigatória, mas **não faz parte desta tarefa**. Use-o para consultar os critérios de aceite.

## Antes de começar

Leia:

- `README.md` (enunciado), `TRANSCRICAO.md`, todos os arquivos de `docs/` e `docs/adrs/`.
- As skills em `.claude/skills/`. Use `to-adr` para mexer em ADR e `to-tracker` para mexer no tracker.

O desafio não permite alterar `src/`, `prisma/`, `tests/`, configurações nem `TRANSCRICAO.md`. Também não permite requisito, decisão ou restrição sem origem na transcrição ou no código.

Regras das skills que afetam esta tarefa:

- IDs não são renumerados nem reaproveitados. `FDD-INTEG-05` e `PRD-NFR-09` não existem mais e continuam vagos.
- ADR, RFC e PRD não citam reunião, falas, horários nem pessoas no corpo. A origem fica só no tracker.
- Item sem fonte não ganha linha no tracker: relate ao usuário.

## Item 2 — Cobertura do tracker (recomendado)

**Problema:** 36 itens dos documentos não têm ID nem linha. Contando-os, a cobertura é de 144 em 180 (80%), no limite do critério de aceite.

### Passo 1: criar os IDs nas skills

Nomes sugeridos:

| Prefixo | Uso | Tipo no tracker | Quantidade |
| --- | --- | --- | --- |
| `PRD-RISCO-NN` | Risco do PRD | Risco | 9 |
| `RFC-RISCO-NN` | Risco do RFC | Risco | 7 |
| `FDD-RISCO-NN` | Risco do FDD | Risco | 7 |
| `FDD-ERRO-NN` | Código da matriz de erros | Contrato | 9 |
| `FDD-OBS-NN` | Métrica de observabilidade | Métrica | 4 |

Os tipos `Risco`, `Contrato` e `Métrica` já estão na lista permitida. Arquivos a mudar:

- `to-tracker/SKILL.md`: o catálogo de IDs e a tabela "Vira linha" do passo 2.
- `to-prd/SKILL.md` e `to-rfc/SKILL.md`: a tabela de IDs e a instrução da seção de riscos, que hoje diz "Sem ID". Ajuste também os exemplos.
- `to-fdd/SKILL.md`: a tabela de IDs e os exemplos da matriz de erros, da observabilidade e dos riscos.

### Passo 2: escrever os IDs nos documentos

- Nas tabelas (riscos do PRD e do FDD, matriz de erros), acrescente uma primeira coluna `ID`.
- Nas listas (riscos do RFC, métricas do FDD), ponha o ID em negrito no começo da linha.
- Não mude o texto dos itens.

### Passo 3: criar as linhas no tracker

Fontes sugeridas. Confira cada uma antes de usar.

**Riscos.** O mesmo risco pode aparecer em mais de um documento, e cada ocorrência tem seu próprio ID e linha.

| Risco | Aparece em | Fonte sugerida |
| --- | --- | --- |
| Cadastro público aceita `ADMIN` | PRD, RFC*, FDD* | CODIGO: `src/modules/auth/auth.routes.ts:10`; `src/modules/auth/auth.schemas.ts:7` |
| Sem vínculo entre usuário e cliente | PRD, RFC*, FDD* | CODIGO: `prisma/schema.prisma:25-36` |
| Secret aparece nos logs | PRD, RFC, FDD | CODIGO: `src/shared/logger/index.ts:4-11` |
| Worker único cai | PRD, RFC, FDD | TRANSCRICAO: [09:11] Diego; [09:12] Diego |
| Cliente lento atrasa os demais | PRD, RFC**, FDD | TRANSCRICAO: [09:12] Diego; [09:42] Diego |
| Evento preso em `PROCESSING` | RFC**, FDD | TRANSCRICAO: [09:08] Diego; [09:12] Diego |
| Cliente não deduplica | PRD, RFC, FDD | TRANSCRICAO: [09:25] Sofia; [09:26] Marcos |
| Outbox cresce sem parar | PRD, RFC, FDD | TRANSCRICAO: [09:07] Bruno; [09:08] Diego |
| Pedido novo não gera aviso | PRD | CODIGO: `src/modules/orders/order.service.ts:95-110` |
| Revisão de segurança atrasa a entrega | PRD | TRANSCRICAO: [09:46] Sofia; [09:47] Larissa |
| Falha na assinatura ou na geração de secret | RFC | TRANSCRICAO: [09:46] Sofia |

\* No RFC e no FDD, os dois riscos de acesso são um item só. ** No RFC, evento preso e cliente lento são um item só.

**Códigos de erro.** O prefixo vem de [09:29] Larissa.

| Código | Fonte sugerida |
| --- | --- |
| `WEBHOOK_NOT_FOUND` | [09:28] Bruno |
| `WEBHOOK_INVALID_URL` | [09:23] Sofia; [09:28] Bruno |
| `WEBHOOK_DEAD_LETTER_NOT_FOUND` | [09:29] Larissa; [09:35] Diego |
| `WEBHOOK_PAYLOAD_TOO_LARGE` | [09:23] Sofia; [09:24] Larissa |
| `WEBHOOK_TIMEOUT` | [09:42] Diego |
| `WEBHOOK_DELIVERY_FAILED` | [09:15] Diego |
| `WEBHOOK_RETRIES_EXHAUSTED` | [09:15] Diego; [09:17] Larissa |
| `WEBHOOK_INACTIVE` | [09:21] Bruno (só o estado ativo; mandar à dead letter é proposta do FDD) |
| `WEBHOOK_REPLAY_CONFLICT` | CODIGO: `src/shared/errors/http-errors.ts:33-37` (`ConflictError`; o 409 é proposta do FDD) |

A reunião citou como exemplos só `WEBHOOK_NOT_FOUND`, `WEBHOOK_INVALID_URL` e `WEBHOOK_SECRET_REQUIRED`. Os demais nomes são do FDD, e as falas sustentam o comportamento, não o nome. Quando o item for proposta do FDD, diga isso no resumo, como já faz a linha `FDD-CONTRATO-06`.

**Métricas de observabilidade.** A reunião não definiu métricas, e o projeto não tem sistema de métricas. Os nomes são propostas do FDD; as falas abaixo só sustentam o que é medido:

| Métrica | Fonte sugerida |
| --- | --- |
| `webhook_outbox_pending` | [09:07] Bruno; [09:08] Diego |
| `webhook_deliveries_total` | [09:34] Marcos |
| `webhook_delivery_duration_ms` | [09:34] Marcos |
| `webhook_dead_letter_total` | [09:18] Diego |

### Passo 4: recalcular a seção "Cobertura"

Conte as linhas de fato. Com os 36 itens, o total passa a 180, sem contar o ADR-008.

## Item 3 — ADRs (opcional)

### 3.1 ADR-003: explicar "5 tentativas"

O resumo da reunião fala em "total 5 tentativas" ([09:48] Larissa), e o ADR-003 define 6 envios. Isso parece contradição, mas é uma leitura:

- São cinco esperas (1 min, 5 min, 30 min, 2 h e 12 h), que somam 14 h 36 min. Isso bate com "quase 15 horas entre primeira falha e última tentativa" ([09:17] Diego).
- Diego também diz que três tentativas seriam "retentaria três vezes em 30 minutos" ([09:16]), ou seja, conta os retries, não o envio inicial.

Acrescente na Decisão uma frase dizendo que o limite de 5 conta os retries e não inclui o envio inicial, sem citar a reunião. Acrescente `[09:16] Diego` à linha `ADR-003` do tracker.

### 3.2 ADR-002 e ADR-003: "limitação aceita"

Os dois dizem que é uma limitação aceita o retry quebrar a ordem por pedido (ADR-002, linha 43; ADR-003, linha 42). A reunião aceitou a ordem só por `order_id` e só com um worker ([09:13] Larissa), mas não discutiu o efeito do retry.

Não se sabe se a aceitação foi decisão do usuário. **Pergunte a ele:**

- Se foi, mantenha o texto.
- Se não foi, troque por uma limitação identificada na análise e ainda a confirmar. Nesse caso, confira se `RFC-DEC-02`, `RFC-TO-05`, o `FDD-FLUXO-03` e as decisões do PRD continuam coerentes.

### 3.3 Criar o ADR-008: reuso dos padrões do projeto

É a única das 6 decisões principais do enunciado sem ADR. O mínimo de 5 já está cumprido, e o limite é de 8 ADRs. Nome sugerido: `docs/adrs/ADR-008-reuso-dos-padroes-do-projeto.md`.

- **Decisão e fontes:** reuso máximo do que existe ([09:30] Larissa); módulo em `src/modules/webhooks` ([09:27] Bruno); `AppError` e códigos no padrão atual ([09:28] Bruno); prefixo `WEBHOOK_` ([09:29] Larissa); Pino e error middleware sem mudança ([09:29] Bruno); `requireRole` no replay ([09:36] Larissa).
- **Código a referenciar:** `src/shared/errors/app-error.ts`, `src/shared/errors/http-errors.ts`, `src/middlewares/error.middleware.ts`, `src/middlewares/auth.middleware.ts`, `src/middlewares/validate.middleware.ts`, `src/shared/logger/index.ts`, `src/app.ts` e `src/routes/index.ts`.
- **Alternativas:** a reunião não discutiu nenhuma. O enunciado aceita alternativa "plausível", como criar padrões próprios para o módulo. Não a apresente como discutida, e avise o usuário que ela não tem fala de origem. Pela regra "sem fonte, sem linha", combine com ele como tratá-la no tracker.
- **Consequências negativas já verificadas no código:**
  - O error middleware só cobre requisições HTTP. O worker precisa tratar os próprios erros.
  - O logger não mascara `secret` hoje (RFC-QA-08).
  - O `validate` transforma todo `ZodError` em `VALIDATION_ERROR`. Por isso o FDD-INTEG-11 propõe lançar `WebhookInvalidUrlError` no refinamento.

Depois de criar o ADR-008, atualize:

- `docs/RFC.md`: a lista "Decisões relacionadas". O reuso aparece só no texto da Proposta técnica, sem ID; avalie criar `RFC-DEC-09`.
- `docs/FDD.md`: a linha 18 ("ADR-001 a ADR-007") e a lista de Referências.
- `docs/TRACKER.md`: linhas do ADR-008 (decisão, alternativas e trade-offs) e do `RFC-DEC-09`, se for criado.

**Tamanho:** a skill `to-adr` pede no máximo ~60 linhas. ADR-001, ADR-002 e ADR-003 já têm 60, então prefira ajustar frases existentes.

## Conferência final

- [ ] IDs do tracker únicos, presentes nos documentos e com 6 colunas por linha.
- [ ] Todo `[hh:mm] Nome` existe na `TRANSCRICAO.md`, e a fala sustenta o resumo.
- [ ] Todo `caminho:linha` existe e mostra o que o resumo diz.
- [ ] Pelo menos 70% das linhas com fonte `TRANSCRICAO` e números da "Cobertura" corretos.
- [ ] Links entre documentos funcionando e no máximo 8 ADRs.
- [ ] `docs/FDD.md` com no máximo ~400 linhas (hoje tem 378).
- [ ] `git diff` sem mudanças em `src/`, `prisma/`, `tests/`, `TRANSCRICAO.md` e `README.md`.

No fim, relate ao usuário o que mudou, os novos números de cobertura e os itens sem fonte direta.
