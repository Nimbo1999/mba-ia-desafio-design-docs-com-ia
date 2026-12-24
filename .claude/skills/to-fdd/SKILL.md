---
name: to-fdd
description: Use quando for criar, atualizar ou revisar o FDD (Feature Design Document) em docs/FDD.md, ou detalhar como implementar uma feature: fluxos, contratos HTTP, erros, retries e integração com o código.
---

# Como escrever um FDD

Um FDD é o documento **mais técnico** de uma feature. Ele responde a uma pergunta: **como implementar**. Um desenvolvedor deve conseguir ler o FDD e começar a codar sem precisar perguntar nada.

O RFC diz **o que** propomos e **por quê**. O FDD traz o **como**: números exatos, campos, endpoints, passo a passo e arquivos que mudam.

Esta skill trata só de **como escrever o arquivo**.

## Arquivo

- **Caminho:** `docs/FDD.md`. É um arquivo único.
- **Primeira escrita:** se o arquivo só tiver título ou comentário, troque esse conteúdo pela estrutura abaixo.
- **Atualização:** edite o arquivo no lugar. Não crie um segundo FDD.

## Escrita

- No máximo ~400 linhas.
- Frases curtas e palavras simples. Prefira listas, tabelas e passos numerados a parágrafos longos.
- Seja exato: "5 tentativas, 10 s de timeout", e não "algumas tentativas, timeout curto".
- O corpo do FDD fala só da feature. Nomes de pessoas aparecem só nos Metadados.
- Escreva só o que você sabe. Se faltar um dado para uma seção obrigatória (por exemplo, número de tentativas ou timeout), avise o usuário em vez de inventar.

## IDs

Todo item abaixo leva o ID visível, em negrito, no começo da linha ou do título. `NN` tem dois dígitos (`01`, `02`...).

| ID | Item | Seção |
| --- | --- | --- |
| `FDD-FLUXO-NN` | Cada fluxo | Fluxos detalhados |
| `FDD-CONTRATO-NN` | Cada endpoint, payload, header ou tabela | Contratos públicos |
| `FDD-REGRA-NN` | Cada regra (timeout, retry, backoff, limite) | Estratégias de resiliência |
| `FDD-INTEG-NN` | Cada arquivo do código que muda | Integração com o sistema existente |
| `FDD-ERRO-NN` | Cada código de erro | Matriz de erros previstos |
| `FDD-OBS-NN` | Cada métrica de observabilidade | Observabilidade |
| `FDD-RISCO-NN` | Cada risco | Riscos e mitigação |

Ao atualizar, mantenha os IDs. Item novo recebe o número seguinte ao maior já usado. ID removido não volta.

## Seções

Todas são obrigatórias, nesta ordem. O exemplo abaixo é **fictício** (sistema de uma biblioteca, com caminhos de arquivo inventados): copie o formato, nunca o conteúdo. Juntos, os trechos formam um FDD completo.

### Título

`# FDD — Nome da feature`

```markdown
# FDD — Aviso de livro disponível
```

### Metadados

**Inclua:** autor (nome e papel), status, data, revisores (nome e papel) e versão.

O status é um destes valores: `Rascunho`, `Em revisão` ou `Aprovado`. A data usa o formato `AAAA-MM-DD`.

```markdown
## Metadados

| Campo | Valor |
| --- | --- |
| Autor | Ana (Tech Lead) |
| Status | Em revisão |
| Data | 2026-03-15 |
| Revisores | Júlia (Engenheira Sênior), Caio (Engenheiro) |
| Versão | 1.0 |
```

### Contexto e motivação técnica

**Inclua:** como o sistema funciona hoje, o limite técnico que pede a mudança e a ideia da solução. De 3 a 6 linhas.

```markdown
## Contexto e motivação técnica

Hoje a devolução de um livro só muda o status do empréstimo. Nada avisa o leitor que reservou o livro.
Enviar o e-mail dentro da devolução deixaria o balcão lento e falharia quando o serviço de e-mail caísse.
Por isso, a devolução grava um aviso pendente na mesma transação, e um worker separado faz o envio.
```

### Objetivos técnicos

**Inclua:** metas que dá para medir ou testar. Uma por linha.

```markdown
## Objetivos técnicos

- Nenhum aviso se perde: todo aviso gravado é enviado ou vai para a fila de falhas.
- A devolução não fica mais lenta: no máximo 20 ms a mais no p95.
- O aviso sai em até 5 minutos após a devolução, em 99% dos casos.
```

### Escopo e exclusões

Duas listas: **Dentro do escopo** e **Fora do escopo**. Nas exclusões, diga o motivo em poucas palavras.

```markdown
## Escopo e exclusões

**Dentro do escopo**
- Gravar o aviso pendente na devolução.
- Worker que envia o e-mail, com novas tentativas e fila de falhas.
- Endpoints para listar e reenviar avisos com falha.

**Fora do escopo**
- Aviso por SMS (fica para uma próxima versão).
- Tela de preferências do leitor (outra feature).
```

### Fluxos detalhados

**Inclua:** cada fluxo com ID, em passos numerados. Diga quem faz cada passo e o que acontece quando ele falha. Cubra o caminho feliz e os caminhos de erro (retry, fila de falhas). Na feature de webhooks, no mínimo estes quatro fluxos: criação do evento na outbox, processamento pelo worker, retry e DLQ.

```markdown
## Fluxos detalhados

### FDD-FLUXO-01 — Gravar o aviso na devolução

1. `ReturnService.registerReturn` abre a transação.
2. Muda o empréstimo para `DEVOLVIDO`.
3. Se o livro tem reserva ativa, grava uma linha em `AvisoPendente` com status `PENDENTE`.
4. Faz o commit. Se algo falhar, nada é gravado, nem a devolução nem o aviso.

### FDD-FLUXO-02 — Worker envia o aviso

1. A cada 10 s, o worker busca até 50 avisos `PENDENTE` com `proximaTentativa <= agora`.
2. Marca cada aviso como `ENVIANDO` antes de enviar, para outro worker não pegar o mesmo.
3. Envia o e-mail. Se der certo, marca `ENVIADO`.
4. Se falhar, segue o FDD-FLUXO-03.

### FDD-FLUXO-03 — Nova tentativa e fila de falhas

1. Soma 1 em `tentativas` e grava o erro em `ultimoErro`.
2. Se `tentativas < 5`, volta para `PENDENTE` e calcula `proximaTentativa` (ver FDD-REGRA-02).
3. Se `tentativas = 5`, marca `FALHOU`. O aviso fica na fila de falhas até alguém reenviar.
```

### Contratos públicos

**Inclua:** cada endpoint com ID, método e caminho, headers, payload de exemplo de **request e de response** (se não há body, escreva "vazio"), status codes e semântica (o que a chamada faz e se pode ser repetida). Inclua também tabelas novas e payloads enviados para fora. Na feature de webhooks, documente **pelo menos 4 endpoints HTTP**.

```markdown
## Contratos públicos

### FDD-CONTRATO-01 — `POST /api/v1/avisos/{id}/reenviar`

Volta um aviso `FALHOU` para `PENDENTE`, com `tentativas = 0`. Chamar de novo não muda nada.

- **Headers:** `Authorization: Bearer <token>` (papel `ADMIN`), `X-Request-Id` (opcional).
- **Body:** vazio.

Resposta `200`:

    { "id": "a1b2", "status": "PENDENTE", "tentativas": 0 }

| Status | Quando |
| --- | --- |
| 200 | Aviso voltou para a fila |
| 404 | Aviso não existe (`AVISO_NAO_ENCONTRADO`) |
| 409 | Aviso não está `FALHOU` (`AVISO_STATUS_INVALIDO`) |

### FDD-CONTRATO-02 — Tabela `AvisoPendente`

| Coluna | Tipo | Regra |
| --- | --- | --- |
| id | UUID | PK |
| reservaId | UUID | FK para `Reserva` |
| status | ENUM | `PENDENTE`, `ENVIANDO`, `ENVIADO`, `FALHOU` |
| tentativas | INT | Começa em 0 |
| proximaTentativa | DATETIME | Índice junto com `status` |
| ultimoErro | TEXT | Pode ser nulo |
```

### Matriz de erros previstos

**Inclua:** uma tabela com todos os erros que a feature pode gerar ou receber. Colunas fixas: `ID | Código | HTTP status | Quando ocorre | Comportamento`.

**Regras dos códigos:**

- Em UPPER_SNAKE, sempre com o prefixo da feature. Na feature de webhooks, o prefixo é `WEBHOOK_` (ex.: `WEBHOOK_TIMEOUT`).
- Erros de API reusam a classe de erro que o projeto já tem. Não crie um formato de resposta novo.
- Erros internos do worker usam `—` no HTTP status e dizem se há retry ou fila de falhas.

```markdown
## Matriz de erros previstos

| ID | Código | HTTP status | Quando ocorre | Comportamento |
| --- | --- | --- | --- | --- |
| **FDD-ERRO-01** | `AVISO_NAO_ENCONTRADO` | 404 | Reenvio de um aviso que não existe | Responde erro, nada muda |
| **FDD-ERRO-02** | `AVISO_STATUS_INVALIDO` | 409 | Reenvio de um aviso que não está `FALHOU` | Responde erro, nada muda |
| **FDD-ERRO-03** | `AVISO_ENVIO_TIMEOUT` | — | Serviço de e-mail não responde em 10 s | Nova tentativa com backoff |
| **FDD-ERRO-04** | `AVISO_ENVIO_RECUSADO` | — | Serviço de e-mail responde 4xx | Vai direto para `FALHOU`, sem retry |
| **FDD-ERRO-05** | `AVISO_TENTATIVAS_ESGOTADAS` | — | 5ª tentativa falhou | Marca `FALHOU` e gera log de erro |
```

### Estratégias de resiliência

**Inclua:** cada regra com ID e número exato: timeouts, quantidade de tentativas, backoff, limites e fallback. Diga o que acontece quando o limite é atingido.

```markdown
## Estratégias de resiliência

- **FDD-REGRA-01** — Timeout de 10 s por envio de e-mail.
- **FDD-REGRA-02** — Até 5 tentativas, com backoff exponencial: 30 s, 1 min, 2 min, 4 min, 8 min.
- **FDD-REGRA-03** — Erro 4xx do serviço de e-mail não tem retry; erro 5xx e timeout têm.
- **FDD-REGRA-04** — Aviso preso em `ENVIANDO` por mais de 5 min volta para `PENDENTE` (worker caiu no meio).
- **FDD-REGRA-05** — Fallback: se o serviço de e-mail cair, os avisos ficam na tabela e saem quando ele voltar.
```

### Integração com o sistema existente

**Inclua:** pelo menos **4 caminhos de arquivo reais** do repositório, um `FDD-INTEG-NN` por arquivo. Para cada um, diga o que muda nele: qual método é estendido, qual classe é reusada, qual registro é adicionado.

**Regras:**

- Todo caminho citado precisa existir no repositório. Confira antes de escrever.
- Use o nome real do método ou da classe, entre crases.
- Diga o que muda, não só o nome do arquivo.

```markdown
## Integração com o sistema existente

| ID | Arquivo | O que muda |
| --- | --- | --- |
| **FDD-INTEG-01** | `src/loans/return.service.ts` | `registerReturn` grava o `AvisoPendente` dentro da transação que já existe |
| **FDD-INTEG-02** | `src/errors/base-error.ts` | `AvisoNaoEncontradoError` e `AvisoStatusInvalidoError` estendem `BaseError` |
| **FDD-INTEG-03** | `src/config/settings.ts` | Novas variáveis `AVISO_TIMEOUT_MS` e `AVISO_MAX_TENTATIVAS`, validadas no schema atual |
| **FDD-INTEG-04** | `db/schema.sql` | Nova tabela `AvisoPendente` e migração |
| **FDD-INTEG-05** | `src/routes/index.ts` | Registra o router de avisos |
```

### Observabilidade

Três partes: **Métricas**, **Logs** e **Tracing**. Dê o nome exato de cada métrica e os campos de cada log.

```markdown
## Observabilidade

**Métricas**
- **FDD-OBS-01** — `avisos_enviados_total` (contador, por status final).
- **FDD-OBS-02** — `avisos_pendentes` (gauge): avisos esperando envio.
- **FDD-OBS-03** — `aviso_envio_duracao_ms` (histograma).

**Logs**
- `info` a cada envio: `avisoId`, `tentativa`, `duracaoMs`.
- `error` ao marcar `FALHOU`: `avisoId`, `ultimoErro`.
- Nunca logar o e-mail do leitor.

**Tracing**
- O `X-Request-Id` da devolução é gravado no aviso e repetido nos logs do worker.
```

### Dependências e compatibilidade

**Inclua:** bibliotecas e serviços novos (com versão), variáveis de ambiente novas, migrações e o que acontece com quem já usa o sistema. Diga se há quebra de contrato.

```markdown
## Dependências e compatibilidade

- **Nova biblioteca:** `nodemailer` 6.x para o envio.
- **Novas variáveis de ambiente:** `AVISO_TIMEOUT_MS` (padrão 10000), `AVISO_MAX_TENTATIVAS` (padrão 5).
- **Migração:** só cria a tabela `AvisoPendente`. Não altera tabelas existentes.
- **Compatibilidade:** nenhum endpoint atual muda. Clientes antigos seguem funcionando.
```

### Critérios de aceite técnicos

**Inclua:** uma lista que dá para testar, no formato "dado / quando / então" ou em frases verificáveis. Cada critério cita o fluxo, contrato ou regra que valida.

```markdown
## Critérios de aceite técnicos

- [ ] Devolver um livro reservado grava 1 `AvisoPendente` na mesma transação (FDD-FLUXO-01).
- [ ] Se a devolução falhar, nenhum aviso é gravado (FDD-FLUXO-01).
- [ ] Um envio com timeout é tentado de novo após 30 s (FDD-REGRA-01, FDD-REGRA-02).
- [ ] Após 5 falhas, o aviso fica `FALHOU` (FDD-FLUXO-03).
- [ ] `POST /api/v1/avisos/{id}/reenviar` em aviso `ENVIADO` responde 409 (FDD-CONTRATO-01).
```

### Riscos e mitigação

**Inclua:** uma tabela com o risco, o impacto e como reduzir. Pelo menos 2 riscos.

```markdown
## Riscos e mitigação

| ID | Risco | Impacto | Mitigação |
| --- | --- | --- | --- |
| **FDD-RISCO-01** | Dois workers pegam o mesmo aviso | Leitor recebe 2 e-mails | Marcar `ENVIANDO` com update condicional (FDD-FLUXO-02) |
| **FDD-RISCO-02** | Tabela cresce sem parar | Consultas lentas | Apagar avisos `ENVIADO` com mais de 30 dias |
| **FDD-RISCO-03** | Serviço de e-mail fora do ar por horas | Avisos atrasam | Backoff e alerta quando `avisos_pendentes` > 500 |
```

### Referências

**Inclua:** links para os documentos ligados à feature (PRD, RFC, ADRs). Os links partem de `docs/`. Todo link precisa existir no repositório. Se não houver, escreva `Nenhuma.`

```markdown
## Referências

- [PRD](PRD.md)
- [RFC](RFC.md)
- [ADR-003](adrs/ADR-003-avisos-pendentes-no-banco.md): avisos pendentes no banco atual.
```

## Erros comuns

| Erro | Correção |
| --- | --- |
| "Algumas tentativas", "timeout curto" | Escreva o número exato, ou avise o usuário que o dado falta |
| Endpoint sem payload de exemplo ou sem status codes | Todo contrato tem headers, exemplo de JSON e tabela de status |
| Menos de 4 arquivos na Integração, ou caminho que não existe | Pelo menos 4 caminhos conferidos no repositório |
| Integração que só lista o arquivo | Diga o método ou a classe e o que muda nele |
| Código de erro fora do padrão (`timeoutError`, `ERR_1`) | UPPER_SNAKE com o prefixo da feature (`WEBHOOK_*`) |
| Fluxo só com o caminho feliz | Inclua falha, retry e fila de falhas |
| Critério de aceite vago ("funciona bem") | Frase testável, ligada a um ID |
| Copiar o conteúdo do exemplo da biblioteca | Use só o formato |

## Confira antes de terminar

- [ ] O arquivo é `docs/FDD.md` e tem no máximo ~400 linhas.
- [ ] Título, Metadados e as 12 seções, nesta ordem: Contexto e motivação técnica, Objetivos técnicos, Escopo e exclusões, Fluxos detalhados, Contratos públicos, Matriz de erros previstos, Estratégias de resiliência, Integração com o sistema existente, Observabilidade, Dependências e compatibilidade, Critérios de aceite técnicos, Riscos e mitigação. Depois, Referências.
- [ ] Fluxos, contratos, regras, integrações, erros, métricas e riscos têm ID visível e sem repetição.
- [ ] Todo endpoint tem headers, payload de exemplo (request e response), status codes e semântica. Webhooks: pelo menos 4 endpoints.
- [ ] Todo código de erro segue o padrão `WEBHOOK_*` (ou o prefixo da feature).
- [ ] Toda regra de resiliência tem número exato.
- [ ] A Integração cita pelo menos 4 caminhos, e todo caminho citado existe no repositório.
- [ ] Nenhum número foi inventado. O que faltou foi avisado ao usuário.

## Depois de escrever

Depois de criar ou atualizar o FDD, invoque a skill `to-tracker` para atualizar o `docs/TRACKER.md`.
