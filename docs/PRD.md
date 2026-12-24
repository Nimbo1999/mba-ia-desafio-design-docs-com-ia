# PRD — Webhooks de notificação de status de pedidos

## Metadados

| Campo | Valor |
| --- | --- |
| Autor | Marcos (Product Manager) |
| Status | Em revisão |
| Data | 2026-12-24 |
| Revisores | Larissa (Tech Lead), Bruno (Engenheiro Pleno, time de Pedidos), Diego (Engenheiro Sênior, time de Plataforma), Sofia (Engenheira de Segurança) |

## Resumo e contexto

Clientes B2B passam a receber um aviso automático quando o status de um pedido deles muda.
Hoje eles consultam a lista de pedidos de tempos em tempos para descobrir se algo mudou, o que deixa a integração lenta e cara.
Esta feature envia o aviso direto para o sistema do cliente, de forma assinada e segura.
O cliente também configura o que quer receber e consulta o histórico de envios.

## Problema e motivação

- Três clientes B2B (Atlas Comercial, MaxDistribuição e Nova Cargo) pediram formalmente para ser avisados quando o status dos pedidos muda.
- Hoje eles consultam a plataforma repetidamente. Isso deixa a integração lenta e cara para eles.
- A Atlas avisou que pode migrar para a concorrência se a entrega passar do fim do trimestre.
- Para esses clientes, "tempo real" é receber o aviso em menos de 10 segundos, sem atualizar nada manualmente.
- Fazer agora protege uma conta em risco e tira o custo de consulta dos clientes.

## Público-alvo e cenários de uso

**Público-alvo:** clientes B2B que integram seus sistemas à plataforma e acompanham pedidos por API. Dentro da empresa, os administradores da plataforma reenviam os avisos que falharam.

- **Cenário 1:** a Atlas cadastra o endereço do seu sistema e escolhe receber só SHIPPED e DELIVERED. Quando um pedido é enviado, o sistema da Atlas recebe o aviso em segundos.
- **Cenário 2:** o sistema da MaxDistribuição fica fora do ar por algumas horas. A plataforma tenta de novo ao longo do tempo, e o aviso chega quando o sistema volta.
- **Cenário 3:** a Nova Cargo suspeita que perdeu um aviso. Ela consulta o histórico de envios e vê o resultado de cada tentativa.
- **Cenário 4:** um cliente passou por uma manutenção longa e perdeu avisos. Um administrador reenvia os avisos que esgotaram as tentativas.
- **Cenário 5:** um cliente teve a chave de segurança exposta. Ele gera uma chave nova e migra seus sistemas sem interromper o recebimento.

## Objetivos e métricas de sucesso

**Objetivos:** acabar com a consulta repetida dos clientes, avisar cada mudança de status em tempo real e manter a conta da Atlas.

- **PRD-MET-01** — Tempo entre a mudança de status e a chegada do aviso, com o sistema do cliente respondendo normalmente. Meta: abaixo de 10 segundos. Como medir: horário da mudança comparado ao horário da primeira entrega bem-sucedida, no histórico de entregas.
- **PRD-MET-02** — Mudanças de status sem aviso registrado, quando algum webhook do cliente quer aquele status. Meta: zero. Como medir: comparar o histórico de status dos pedidos com os eventos registrados.
- **PRD-MET-03** — Clientes que pediram a feature recebendo avisos. Meta: os 3 clientes (Atlas Comercial, MaxDistribuição e Nova Cargo) com webhook ativo, com a Atlas atendida até o fim de novembro. Como medir: webhooks ativos por cliente.

## Escopo

### Incluso

- Cadastro, listagem, edição e remoção de webhooks pela API.
- Escolha, por webhook, dos status que o cliente quer receber.
- Aviso a cada mudança de status do pedido, com assinatura que o cliente consegue validar.
- Novas tentativas automáticas quando o sistema do cliente falha.
- Guarda dos avisos que esgotaram as tentativas, com reenvio manual por administrador.
- Troca da chave de segurança pelo próprio cliente, com período de transição.
- Histórico de entregas por webhook.

### Fora de escopo

- **PRD-FORA-01** — Aviso por e-mail ao cliente quando o webhook dele está falhando. Descartado nesta fase: pode voltar na próxima, depois de medir o impacto.
- **PRD-FORA-02** — Limite de envios por cliente. Adiado: não é problema hoje; vamos observar o uso e decidir se virar problema.
- **PRD-FORA-03** — Painel visual para o cliente ver seus webhooks. Descartado: é um projeto separado do time de frontend; esta fase entrega só a API.
- **PRD-FORA-04** — Garantia de ordem global entre pedidos. Descartado: os clientes só querem saber se cada pedido mudou, e a ordem vale só dentro de um mesmo pedido.
- **PRD-FORA-05** — Entrega exactly-once (exatamente uma vez). Descartado: exige coordenação dos dois lados e é muito mais complexa. O cliente trata repetições.
- **PRD-FORA-06** — Receber eventos dos clientes na plataforma. Descartado: os clientes querem apenas receber avisos, não enviar.
- **PRD-FORA-07** — Arquivamento de avisos já entregues. Fora do escopo desta feature.
- **PRD-FORA-08** — Mais de um processo de envio em paralelo. Adiado: é um problema futuro, quando houver necessidade de escala.
- **PRD-FORA-09** — Lista de itens do pedido dentro do aviso. Descartado para manter o aviso enxuto; o cliente consulta o pedido quando precisar do detalhe.

## Requisitos funcionais

- **PRD-FR-01** — O sistema deve permitir ao cliente cadastrar um webhook, informando o endereço (somente https) e a lista de status que quer receber.
- **PRD-FR-02** — O sistema deve gerar a chave de segurança do webhook e mostrá-la ao cliente na criação.
- **PRD-FR-03** — O sistema deve permitir listar os webhooks de um cliente, editá-los e removê-los.
- **PRD-FR-04** — O sistema deve avisar o webhook a cada mudança de status de um pedido do cliente, somente se o webhook pediu aquele status. A criação de um pedido não gera aviso.
- **PRD-FR-05** — O sistema não deve registrar uma mudança de status sem registrar o aviso correspondente. Se o aviso não puder ser registrado, a mudança não acontece.
- **PRD-FR-06** — O aviso deve conter o identificador do evento, o tipo, a data e hora, o pedido (id e número), o status anterior e o novo, o cliente e o valor total. O aviso não traz os itens do pedido.
- **PRD-FR-07** — O aviso deve refletir o estado do pedido no momento da mudança, mesmo que o pedido mude depois.
- **PRD-FR-08** — O sistema deve assinar cada aviso com uma chave própria do webhook, para o cliente confirmar a origem e que nada foi alterado.
- **PRD-FR-09** — O sistema deve enviar com cada aviso um identificador único, para o cliente descartar repetições, além da hora do envio e do identificador do webhook.
- **PRD-FR-10** — O sistema deve tentar de novo quando o sistema do cliente não responder com sucesso, com intervalos crescentes.
- **PRD-FR-11** — O sistema deve guardar o aviso que esgotou as tentativas, com o motivo e o horário da falha.
- **PRD-FR-12** — O sistema deve permitir que apenas um administrador reenvie um aviso que esgotou as tentativas, e deve registrar quem fez o reenvio.
- **PRD-FR-13** — O sistema deve permitir ao cliente gerar uma chave nova. A chave antiga continua válida por 24 horas.
- **PRD-FR-14** — O sistema deve mostrar ao cliente o histórico das últimas 100 entregas de um webhook, com sucesso ou falha, conteúdo enviado, resposta recebida e tempo de resposta.
- **PRD-FR-15** — O sistema deve recusar o cadastro de um endereço que não seja https.

## Requisitos não funcionais

- **PRD-NFR-01** — Com o sistema do cliente respondendo normalmente, o aviso deve chegar em menos de 10 segundos após a mudança de status.
- **PRD-NFR-02** — A mudança de status do pedido não pode depender de o sistema do cliente estar no ar, nem ficar mais lenta por causa dele.
- **PRD-NFR-03** — Se o sistema do cliente ficar fora do ar, o aviso deve continuar sendo tentado por cerca de 15 horas antes de ser considerado falha.
- **PRD-NFR-04** — Cada chamada ao sistema do cliente deve esperar no máximo 10 segundos pela resposta. Passado esse tempo, conta como falha.
- **PRD-NFR-05** — A chave de cada webhook deve ser única. Se uma vazar, os outros webhooks não são afetados.
- **PRD-NFR-06** — A chave de segurança não pode aparecer nos registros de log.
- **PRD-NFR-07** — O reenvio de avisos que esgotaram as tentativas só pode ser feito por usuários com papel ADMIN.
- **PRD-NFR-08** — O envio de avisos deve manter a ordem das mudanças de um mesmo pedido, em condições normais de envio.
- **PRD-NFR-10** — Nenhum aviso pode passar de 64 KB. Se passar, o envio é recusado com erro, e não há truncamento.

### Restrições

- **PRD-RESTR-01** — A entrega deve caber em 3 sprints, com a revisão de segurança incluída no fim.
- **PRD-RESTR-02** — A Atlas espera a feature no ar até o fim de novembro. Ela pode migrar para a concorrência se a entrega passar do fim do trimestre.
- **PRD-RESTR-03** — A equipe é pequena e não vai operar infraestrutura nova além do banco que já existe e do serviço de envio dos avisos.
- **PRD-RESTR-04** — A feature deve reaproveitar os padrões atuais do projeto (módulos, erros, logs e controle de acesso).
- **PRD-RESTR-05** — A revisão de segurança deve ter pelo menos 2 dias úteis reservados antes de a feature ir ao ar.

## Decisões e trade-offs principais

- **Aviso gravado junto com a mudança de status.** Ganhamos a certeza de que toda mudança gera aviso, pagamos com um pouco mais de trabalho em cada mudança.
- **Envio em segundos, não instantâneo.** Ganhamos uma solução simples e sem infraestrutura nova, pagamos com até poucos segundos de atraso.
- **Novas tentativas por cerca de 15 horas.** Ganhamos tolerância a manutenções longas do cliente, pagamos com entregas que podem chegar muito atrasadas e com reenvio manual quando esgotam.
- **Aviso pode chegar repetido.** Ganhamos a garantia de que o aviso sai, pagamos com a chance de o cliente receber o mesmo aviso duas vezes. O cliente deve descartar repetições, e o portal de desenvolvedores vai explicar isso em destaque.
- **Ordem só dentro do mesmo pedido.** Ganhamos simplicidade, pagamos com a falta de ordem global. Um aviso em nova tentativa pode chegar depois de um mais novo do mesmo pedido, e o cliente se orienta pelo status e pela hora do aviso. Esse efeito das novas tentativas ainda está a confirmar.
- **Qualquer usuário autenticado configura webhooks.** Ganhamos rapidez de entrega, pagamos com um controle de acesso mais frouxo, que pode ser endurecido depois.

A arquitetura está no RFC (`docs/RFC.md`) e nos ADRs em `docs/adrs/`. O desenho detalhado está no FDD (`docs/FDD.md`).

## Dependências

- Time de Segurança, para a revisão do código de assinatura e geração de chaves antes do deploy.
- Banco MySQL que o sistema já usa.
- Cadastro de clientes e usuários da plataforma, que representam os clientes B2B.
- Time de Produto, para documentar a integração e o comportamento de avisos repetidos no portal de desenvolvedores.
- Sistema de cada cliente, com endereço https acessível e capaz de descartar avisos repetidos.

## Riscos e mitigação

| ID | Risco | Probabilidade | Impacto | Mitigação |
| --- | --- | --- | --- | --- |
| **PRD-RISCO-01** | O cadastro de usuário é público e aceita o papel ADMIN, então o reenvio não fica protegido. | Alta | Alto | Resolver na revisão de segurança, antes do deploy. |
| **PRD-RISCO-02** | Não há vínculo entre usuário e cliente, e qualquer usuário autenticado poderia ler ou mudar webhooks e chaves de outro cliente. | Alta | Alto | Definir o vínculo na revisão de segurança, antes do deploy. |
| **PRD-RISCO-03** | A chave de segurança aparece nos logs, que hoje não a mascaram. | Média | Alto | Incluir o campo na lista de dados mascarados e validar na revisão de segurança. |
| **PRD-RISCO-04** | O serviço de envio é único. Se cair, nenhum aviso sai. | Média | Alto | Reinício automático e monitoramento dos avisos pendentes. |
| **PRD-RISCO-05** | Um cliente lento atrasa os avisos dos outros e ameaça a meta de 10 segundos. | Média | Médio | Limite de 10 segundos por chamada e acompanhamento do tempo de entrega. |
| **PRD-RISCO-06** | O cliente não descarta avisos repetidos e processa o mesmo evento duas vezes. | Média | Médio | Documentar o comportamento no portal de desenvolvedores. |
| **PRD-RISCO-07** | Pedidos novos não geram aviso, só as mudanças de status. O cliente pode estranhar. | Média | Baixo | Confirmar o comportamento com os clientes e documentar no portal. |
| **PRD-RISCO-08** | O volume de avisos guardados cresce sem parar, pois o arquivamento está fora do escopo. | Média | Médio | Acompanhar o tamanho e tratar o arquivamento na próxima fase. |
| **PRD-RISCO-09** | A revisão de segurança pode atrasar a entrega, pois ela fecha o cronograma. | Média | Alto | Agendar a revisão de segurança com antecedência, com 2 dias úteis reservados. |

## Critérios de aceitação

- [ ] (PRD-FR-01) Um cliente cadastra um webhook com endereço https e uma lista de status, e ele aparece na listagem.
- [ ] (PRD-FR-02) A resposta da criação mostra a chave de segurança, e a listagem não a mostra.
- [ ] (PRD-FR-03) O cliente lista, edita e remove um webhook. Depois de removido, ele não recebe mais avisos.
- [ ] (PRD-FR-04) Um pedido muda para um status que o webhook escolheu, e o cliente recebe o aviso. Para um status que ele não escolheu, ou na criação do pedido, não recebe nada.
- [ ] (PRD-FR-05) Se o registro do aviso falhar, o status do pedido continua o mesmo.
- [ ] (PRD-FR-06) O aviso recebido traz o identificador do evento, o tipo, a data e hora, o id e o número do pedido, o status anterior e o novo, o cliente e o valor total, e não traz os itens do pedido.
- [ ] (PRD-FR-07) Se o pedido mudar de novo antes do envio, o aviso antigo mostra o estado de quando o status mudou.
- [ ] (PRD-FR-08) O cliente valida a assinatura do aviso com a sua chave e confirma que o conteúdo não foi alterado.
- [ ] (PRD-FR-09) Todo aviso traz um identificador único. Nas novas tentativas automáticas, o identificador é o mesmo. O aviso também traz a hora do envio e o identificador do webhook.
- [ ] (PRD-FR-10) Com o sistema do cliente fora do ar, o aviso é tentado de novo em intervalos crescentes e chega quando ele volta.
- [ ] (PRD-FR-11) Depois de esgotar as tentativas, o aviso fica guardado com o motivo e o horário da falha.
- [ ] (PRD-FR-12) Um ADMIN reenvia um aviso guardado, e o reenvio fica registrado com a identificação de quem o fez. Um usuário OPERATOR recebe recusa.
- [ ] (PRD-FR-13) Depois de gerar uma chave nova, a chave antiga continua válida por 24 horas e deixa de valer depois disso.
- [ ] (PRD-FR-14) O histórico mostra no máximo 100 entregas, com resultado, conteúdo, resposta e tempo de cada uma.
- [ ] (PRD-FR-15) O cadastro de um endereço http é recusado com mensagem de erro clara.
- [ ] (PRD-NFR-01) Com um cliente de teste respondendo normalmente, o aviso chega em menos de 10 segundos.
- [ ] (PRD-NFR-02) Com o sistema do cliente fora do ar, a mudança de status do pedido continua funcionando.
- [ ] (PRD-NFR-03) Com o sistema do cliente fora do ar, o aviso é tentado por cerca de 15 horas antes de ir para a falha definitiva.
- [ ] (PRD-NFR-04) Um cliente que não responde em 10 segundos gera uma falha e uma nova tentativa.
- [ ] (PRD-NFR-05) Cada webhook tem chave diferente, e a chave de um não assina o aviso de outro.
- [ ] (PRD-NFR-06) Nenhum log, depois de criar, rotacionar e enviar, contém a chave de segurança.
- [ ] (PRD-NFR-07) O reenvio feito por quem não é ADMIN é recusado.
- [ ] (PRD-NFR-08) Três mudanças seguidas no mesmo pedido chegam na ordem em que ocorreram.
- [ ] (PRD-NFR-10) Um aviso acima de 64 KB não é enviado e gera erro.
- [ ] (PRD-RESTR-05) A revisão de segurança tem pelo menos 2 dias úteis reservados antes do deploy.

## Estratégia de testes e validação

- **Testes automáticos:** cobrir cada critério de aceitação, como testes de integração contra um MySQL real, no padrão do projeto.
- **Teste de falha:** simular um cliente fora do ar, lento e com resposta de erro. Conferir que a mudança de status não é afetada e que nenhum aviso se perde.
- **Teste de assinatura:** um cliente de teste valida a assinatura com a chave atual e com a chave antiga durante a transição.
- **Teste de segurança:** a revisão de segurança cobre a assinatura, a geração de chaves e os riscos de acesso listados acima antes do deploy.
- **Depois do lançamento:** acompanhar PRD-MET-01, PRD-MET-02 e PRD-MET-03, e observar o volume de envios por cliente para decidir sobre o limite (PRD-FORA-02).
