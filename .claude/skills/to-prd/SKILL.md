---
name: to-prd
description: Use quando for criar, atualizar ou revisar o PRD (Product Requirements Document) em docs/PRD.md, ou quando o usuário pedir um documento de requisitos de produto de uma feature: problema, público, métricas, escopo e requisitos.
---

# Como escrever um PRD

Um PRD é o **documento de requisitos de produto** de uma feature. Ele responde a duas perguntas: **o que vamos entregar e por quê**, do ponto de vista do cliente e do negócio. Quem lê deve entender a feature em poucos minutos, sem saber nada de código.

O PRD fica no nível de produto. A arquitetura fica no RFC e o **como construir** fica no FDD.

Esta skill trata só de **como escrever o arquivo**.

## Arquivo

- **Caminho:** `docs/PRD.md`. É um arquivo único.
- **Primeira escrita:** se o arquivo só tiver título ou comentário, troque esse conteúdo pela estrutura abaixo.
- **Atualização:** edite o arquivo no lugar. Não crie um segundo PRD.

## Escrita

- Busque algo perto de **~250 linhas**. É uma sugestão, não um limite: se a feature pedir mais, tudo bem.
- Frases curtas e palavras simples. Prefira listas a parágrafos longos.
- O corpo do PRD fala só da feature. Não cite reuniões, conversas, falas nem horários. Nomes de pessoas aparecem só nos Metadados.
- Escreva apenas o que tem origem identificável na transcrição (`TRANSCRICAO.md`) ou no código. Se faltar conteúdo para uma seção obrigatória, avise o usuário em vez de inventar.
- Citar a reunião é proibido só no corpo do PRD. A ligação de cada item com a fala ou com o arquivo de origem fica no `docs/TRACKER.md`, que a skill `to-tracker` atualiza.

### O que fica no PRD, e não no RFC ou no FDD

| No PRD (o quê e por quê) | No RFC ou FDD (como) |
| --- | --- |
| "O leitor recebe um aviso quando o livro volta" | Tabela de avisos, processo separado, fila |
| "O aviso chega em até 5 minutos" | Intervalo de leitura, número de tentativas, timeout |
| "O aviso não pode atrasar a devolução no balcão" | Transação, índices, código |
| "Só avisamos por e-mail" | Endpoint, payload, headers |

Se o texto fala de tabela, endpoint, código ou de como o sistema funciona por dentro, ele é do RFC ou do FDD. No PRD, no máximo uma frase que aponta para o RFC.

## Antes de escrever: leia as fontes

1. Leia a `TRANSCRICAO.md` inteira. Anote quem falou o quê e quando: requisitos, números, metas, prazos, riscos e o que foi descartado ou adiado.
2. Leia o código em `src/` e `prisma/` só até entender o cenário atual (o que o sistema já faz e o que falta).
3. Leia os documentos que já existirem em `docs/` (ADRs, RFC, FDD). O PRD deve ser coerente com eles e não pode contradizê-los. Se o PRD vier por último, ele consolida o que esses documentos já decidiram, no nível de produto.
4. Não escreva requisito, meta, restrição ou risco sem origem nessas fontes. Se não achar a origem, pergunte ao usuário.

## Antes de escrever: tire as dúvidas

Fique atento quando a transcrição ou o usuário disser que algo **não entra**, **fica para depois** ou **não deve ser feito**. Esse item vai para **Fora de escopo**, com o motivo. Ele nunca vira requisito. Varra a transcrição inteira atrás desses itens, sem esperar o usuário apontar cada um.

Pergunte ao usuário quando:

- não estiver claro se um item entra ou não no escopo;
- um item saiu do escopo, mas o motivo não foi dito;
- faltar uma meta, um número ou outro dado de uma seção obrigatória.

Junte **todas** as dúvidas em **uma** rodada de perguntas curtas, antes de escrever. Se surgir uma dúvida nova depois, pergunte de novo.

## IDs

Todo item abaixo leva o ID visível, em negrito, no começo da linha. `NN` tem dois dígitos (`01`, `02`...).

| ID | Item | Seção |
| --- | --- | --- |
| `PRD-MET-NN` | Cada métrica de sucesso | Objetivos e métricas de sucesso |
| `PRD-FORA-NN` | Cada item fora de escopo | Escopo |
| `PRD-FR-NN` | Cada requisito funcional | Requisitos funcionais |
| `PRD-NFR-NN` | Cada requisito não funcional | Requisitos não funcionais |
| `PRD-RESTR-NN` | Cada restrição | Requisitos não funcionais → Restrições |
| `PRD-RISCO-NN` | Cada risco | Riscos e mitigação |

As outras seções não levam ID.

Ao atualizar, mantenha os IDs. Item novo recebe o número seguinte ao maior já usado. ID removido não volta.

## Seções

Todas são obrigatórias, nesta ordem. O exemplo é **fictício** (sistema de uma biblioteca): copie o formato, nunca o conteúdo. Juntos, os trechos formam um PRD completo.

### Título

`# PRD — Nome da feature`

```markdown
# PRD — Aviso de livro disponível
```

### Metadados

**Inclua:** autor (nome e papel), status, data e revisores (nome e papel). Use os participantes da reunião como revisores, os mesmos do `docs/RFC.md` se ele existir.

O status é um destes valores: `Rascunho`, `Em revisão` ou `Aprovado`. A data é a do dia em que o documento é criado ou atualizado, no formato `AAAA-MM-DD`.

```markdown
## Metadados

| Campo | Valor |
| --- | --- |
| Autor | Pedro (Product Manager) |
| Status | Em revisão |
| Data | 2026-03-08 |
| Revisores | Ana (Tech Lead), Júlia (Engenheira Sênior) |
```

### Resumo e contexto

**Inclua:** o que é a feature e o cenário atual, em 3 a 5 linhas. Quem ler só esta seção deve saber o que será entregue.

**Não inclua:** requisitos, detalhes técnicos ou números exatos.

```markdown
## Resumo e contexto

Leitores podem reservar um livro que está emprestado.
Hoje eles não sabem quando o livro volta e precisam conferir no site várias vezes.
Esta feature avisa o leitor por e-mail assim que o livro reservado é devolvido.
```

### Problema e motivação

**Inclua:** a dor, quem sofre com ela, o custo de não resolver e por que fazer agora.

**Não inclua:** a solução.

```markdown
## Problema e motivação

- O leitor volta ao site muitas vezes para saber se o livro chegou.
- Muitos desistem, e o livro fica parado na estante com a reserva vencida.
- Livros parados reduzem os empréstimos do mês, que é a meta da biblioteca.
- A biblioteca de outro bairro já oferece o aviso, e alguns leitores estão migrando.
```

### Público-alvo e cenários de uso

**Inclua:** quem usa a feature e de 2 a 4 cenários curtos, no formato "quem faz o quê e o que acontece".

**Não inclua:** telas ou fluxos técnicos.

```markdown
## Público-alvo e cenários de uso

**Público-alvo:** leitores com cadastro ativo que fazem reservas.

- **Cenário 1:** Carla reserva um livro emprestado. Ele é devolvido, e Carla recebe um e-mail avisando que pode retirá-lo.
- **Cenário 2:** Carla tem duas reservas. Cada livro que volta gera o seu próprio aviso.
- **Cenário 3:** Carla cancela a reserva antes da devolução. Ela não recebe aviso.
```

### Objetivos e métricas de sucesso

**Inclua:** de 1 a 3 objetivos, sem ID. Depois, cada métrica com ID, meta numérica e forma de medir.

**Não inclua:** métrica sem meta ou sem forma de medir.

```markdown
## Objetivos e métricas de sucesso

**Objetivos:** reduzir as reservas perdidas e aumentar os empréstimos.

- **PRD-MET-01** — Reservas que vencem sem retirada. Meta: cair de 40% para 15% em 3 meses. Como medir: relatório mensal de reservas.
- **PRD-MET-02** — Tempo entre a devolução e o aviso. Meta: 95% em até 5 minutos. Como medir: horário da devolução comparado ao horário do envio.
```

### Escopo

Duas partes, as duas obrigatórias:

- **Incluso:** o que esta versão entrega. Sem ID.
- **Fora de escopo:** o que foi descartado ou adiado, com ID e com o motivo. Todo item que a reunião ou o usuário deixou de fora entra aqui. Liste **pelo menos 2** itens descartados ou adiados na reunião.

```markdown
## Escopo

### Incluso

- Aviso por e-mail quando um livro reservado é devolvido.
- Uma opção para o leitor desligar os avisos.

### Fora de escopo

- **PRD-FORA-01** — Aviso por SMS. Descartado: custo alto por mensagem; fica para uma próxima versão.
- **PRD-FORA-02** — Aviso de livros novos no acervo. Descartado: é outra feature, com outro público.
- **PRD-FORA-03** — Reservar pelo próprio e-mail de aviso. Descartado: pede um login seguro que não existe hoje.
```

### Requisitos funcionais

**Inclua:** o que o sistema deve fazer, um item por linha, no formato "O sistema deve...". Cubra **pelo menos 8** requisitos funcionais discutidos na reunião. O exemplo abaixo é curto de propósito; o PRD real tem mais itens.

**Não inclua:** como o sistema faz por dentro.

```markdown
## Requisitos funcionais

- **PRD-FR-01** — O sistema deve enviar um e-mail ao leitor quando um livro que ele reservou for devolvido.
- **PRD-FR-02** — O sistema deve informar no e-mail o título do livro e o prazo para retirada.
- **PRD-FR-03** — O sistema não deve enviar aviso de uma reserva cancelada.
- **PRD-FR-04** — O sistema deve permitir que o leitor desligue os avisos no seu perfil.
```

### Requisitos não funcionais

**Inclua:** qualidades que dá para medir (tempo, %, volume, segurança). Todo requisito tem um número ou um critério claro. Depois, a subseção **Restrições**, com os limites que não se negociam (prazo, equipe, orçamento, infraestrutura).

**Não inclua:** requisito vago, como "o sistema deve ser rápido".

```markdown
## Requisitos não funcionais

- **PRD-NFR-01** — 95% dos avisos devem sair em até 5 minutos após a devolução.
- **PRD-NFR-02** — A devolução no balcão não pode ficar mais lenta do que hoje.
- **PRD-NFR-03** — Nenhum aviso pode se perder, mesmo se o serviço de e-mail ficar fora do ar.

### Restrições

- **PRD-RESTR-01** — A feature deve estar no ar até o fim do semestre.
- **PRD-RESTR-02** — A equipe não vai operar nenhum serviço novo.
```

### Decisões e trade-offs principais

**Inclua:** as decisões de produto e o que cada uma custa, no formato "Ganhamos X, pagamos Y". Sem ID.

**Não inclua:** decisões de arquitetura. Elas ficam no RFC; aqui, no máximo uma frase que aponta para lá.

```markdown
## Decisões e trade-offs principais

- **Só e-mail na primeira versão.** Ganhamos entrega rápida, pagamos com leitores que não leem e-mail.
- **Aviso em até 5 minutos, não na hora.** Ganhamos uma solução simples, pagamos com um pequeno atraso.
- **Possível aviso repetido.** Ganhamos a garantia de que o aviso sai, pagamos com a chance de o leitor receber o mesmo e-mail duas vezes.

A arquitetura está no RFC (`docs/RFC.md`).
```

### Dependências

**Inclua:** sistemas, equipes, fornecedores ou dados de que a feature precisa. Sem ID.

```markdown
## Dependências

- Serviço de e-mail que a biblioteca já contrata.
- Cadastro de leitores com e-mail válido.
- Equipe de atendimento, para explicar o aviso aos leitores.
```

### Riscos e mitigação

**Inclua:** uma tabela com o risco, a probabilidade (`Baixa`, `Média` ou `Alta`), o impacto (`Baixo`, `Médio` ou `Alto`) e a mitigação. A primeira coluna é o ID. Liste **pelo menos 2** riscos, com origem na reunião ou no código.

```markdown
## Riscos e mitigação

| ID | Risco | Probabilidade | Impacto | Mitigação |
| --- | --- | --- | --- | --- |
| **PRD-RISCO-01** | E-mails podem cair no spam. | Média | Alto | Usar um remetente verificado. |
| **PRD-RISCO-02** | Leitores com e-mail errado não recebem o aviso. | Alta | Médio | Pedir a confirmação do e-mail na reserva. |
```

### Critérios de aceitação

**Inclua:** uma lista de verificação. Cada item aponta para um requisito e descreve algo que dá para observar. Todo `PRD-FR` tem pelo menos um critério.

```markdown
## Critérios de aceitação

- [ ] (PRD-FR-01) Ao devolver um livro reservado, o leitor recebe um e-mail.
- [ ] (PRD-FR-02) O e-mail mostra o título do livro e o prazo para retirada.
- [ ] (PRD-FR-03) Uma reserva cancelada antes da devolução não gera e-mail.
- [ ] (PRD-FR-04) Com os avisos desligados no perfil, o leitor não recebe e-mail.
- [ ] (PRD-NFR-01) Em um teste com 100 devoluções, ao menos 95 avisos saem em até 5 minutos.
```

### Estratégia de testes e validação

**Inclua:** como vamos saber que funciona antes e depois de lançar: tipos de teste, teste com usuários e acompanhamento das métricas.

**Não inclua:** código de teste.

```markdown
## Estratégia de testes e validação

- **Testes automáticos:** cobrir cada critério de aceitação.
- **Teste de falha:** desligar o serviço de e-mail e conferir que nenhum aviso se perde.
- **Piloto:** liberar para uma unidade da biblioteca por 2 semanas antes de liberar para todas.
- **Depois do lançamento:** acompanhar PRD-MET-01 e PRD-MET-02 todo mês.
```

Os nomes, datas e números acima também são fictícios.

## Erros comuns

| Erro | Correção |
| --- | --- |
| Item que o usuário tirou do escopo aparece como requisito | Mova para Fora de escopo, como `PRD-FORA-NN`, com o motivo |
| Item fora de escopo sem motivo | Escreva "Descartado: <motivo>". Se não souber o motivo, pergunte |
| Métrica sem meta ou sem forma de medir | Escreva "Meta: <valor>. Como medir: <fonte>" |
| Requisito não funcional vago ("rápido", "seguro") | Troque por um número ou um critério claro |
| Tabela, endpoint ou detalhe técnico no PRD | Descreva o efeito para o usuário. O detalhe vai para o RFC ou o FDD |
| Requisito funcional sem critério de aceitação | Adicione pelo menos um item `- [ ] (PRD-FR-NN)` |
| Seção obrigatória inventada por falta de dados | Avise o usuário e pergunte |
| Risco sem probabilidade ou sem impacto | Preencha as duas colunas da tabela |
| Requisito, meta ou risco sem origem na transcrição ou no código | Remova, ou pergunte ao usuário de onde veio |

## Confira antes de terminar

- [ ] O arquivo é `docs/PRD.md`.
- [ ] Título, Metadados, Resumo e contexto, Problema e motivação, Público-alvo e cenários de uso, Objetivos e métricas de sucesso, Escopo (Incluso e Fora de escopo), Requisitos funcionais, Requisitos não funcionais (com Restrições), Decisões e trade-offs principais, Dependências, Riscos e mitigação, Critérios de aceitação e Estratégia de testes e validação, nesta ordem.
- [ ] Os Metadados têm autor, status, data e revisores.
- [ ] Métricas, itens fora de escopo, requisitos, restrições e riscos têm ID visível e sem repetição.
- [ ] Todo item que a reunião ou o usuário deixou de fora está em Fora de escopo, com o motivo.
- [ ] Há pelo menos **8** requisitos funcionais, pelo menos **2** itens em Fora de escopo e pelo menos **2** riscos, cada risco com probabilidade, impacto e mitigação.
- [ ] Cada requisito, métrica, restrição, item fora de escopo e risco tem origem na transcrição ou no código.
- [ ] O PRD não contradiz os ADRs, o RFC nem o FDD que já existem.
- [ ] Toda métrica tem meta e forma de medir.
- [ ] Todo `PRD-FR` tem pelo menos um critério de aceitação.
- [ ] Nenhum detalhe de arquitetura ou implementação.
- [ ] Nenhuma menção a reunião, conversa, falas ou horários fora dos Metadados.

## Depois de escrever

Depois de criar ou atualizar o PRD, invoque a skill `to-tracker` para atualizar o `docs/TRACKER.md`.
