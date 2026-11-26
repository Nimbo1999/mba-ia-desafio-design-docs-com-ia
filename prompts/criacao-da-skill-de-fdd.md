# Criação da skill de FDD

## Contexto

Esse projeto faz parte de um desafio acadêmico sobre Design Docs. O objetivo é criar documentos de design com base em uma reunião virtual entre as engenheiros, POs, desse projeto. A transcrição da reunião está disponível no arquivo @TRANSCRICAO.md.

## Requisitos

### FDD da feature

Produza o arquivo `docs/FDD.md` detalhando o "como implementar" da feature. O FDD é o documento mais técnico e precisa estar acionável o suficiente para um desenvolvedor pegar e começar a codar. Deve seguir o formato apresentado no curso e incluir, no mínimo:

- Contexto e motivação técnica
- Objetivos técnicos
- Escopo e exclusões
- Fluxos detalhados (Exemplo: criação do evento na outbox, processamento pelo worker, retry, DLQ)
- Contratos públicos (Exemplo: endpoints HTTP com payloads de exemplo, headers, status codes, semântica)
- Matriz de erros previstos com códigos no padrão `WEBHOOK_*`
- Estratégias de resiliência (Exemplo: timeouts, retries, backoff, fallback)
- Integração com o sistema existente
- Observabilidade (Exemplo: métricas, logs, tracing)
- Dependências e compatibilidade
- Critérios de aceite técnicos
- Riscos e mitigação

**"Integração com o sistema existente"**: Esta seção deve nomear pelo menos 4 caminhos de arquivo reais do código base e descrever como o módulo de webhooks vai se integrar com cada um (por exemplo, como o método `changeStatus` será estendido, como as classes de erro existentes serão reutilizadas).

---

Crie uma skill que define o processo de criação de um documento FDD que siga os requisitos apontados acima e os seguintes items:

1. A skill deve ser clara e deve seguir os requisitos do documento FDD.
2. O documento FDD deve possuir todas as seções obrigatórias descritas acima.
3. Evite palavras complexas e mantenha os padrões de uma leitura rápida e de fácil entendimento.
4. Adicione um exemplo ou template simples de um documento FDD como uma forma de few-shot prompting para o agente.
5. Utilize a skill /superpowers:writing-skills para escrever a skill.
6. A skill deve ser escrita no projeto, em `.claude/skills/to-fdd/SKILL.md`.
7. A skill deve ser invocada no chat automaticamente caso o usuário mencionar que precisa criar um document FDD, portando adicione uma descrição da skill que ajude com esse recurso
