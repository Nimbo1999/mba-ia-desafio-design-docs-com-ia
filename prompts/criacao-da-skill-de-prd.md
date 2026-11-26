# Criação da skill de PRD

## Contexto

Esse projeto faz parte de um desafio acadêmico sobre Design Docs. O objetivo é criar documentos de design com base em uma reunião virtual entre as engenheiros, POs, desse projeto. A transcrição da reunião está disponível no arquivo @TRANSCRICAO.md.

## Requisitos

### PRD da feature

Produza o arquivo `docs/PRD.md` cobrindo uma nova feature do sistema. O PRD deve seguir o formato apresentado abaixo, contendo no mínimo, as seguintes seções:

- Resumo e contexto da feature
- Problema e motivação
- Público-alvo e cenários de uso
- Objetivos e métricas de sucesso
- Escopo (incluso e fora de escopo)
- Requisitos funcionais
- Requisitos não funcionais
- Decisões e trade-offs principais
- Dependências
- Riscos e mitigação
- Critérios de aceitação
- Estratégia de testes e validação

Quando o usuário clarificar que um item ou alguma funcionalidade deve estar fora do escopo, ou que não deve ser implementada, a seção "Fora de escopo" deve listar explicitamente esses itens. Informe que foram descardados e por que foram descartados.

---

Crie uma skill que define o processo de criação de um documento PRD que siga os requisitos apontados acima e os seguintes items:

1. A skill deve ser clara e deve seguir os requisitos do documento PRD.
2. O documento PRD deve possuir todas as seções obrigatórias descritas acima.
3. Evite palavras complexas e mantenha os padrões de uma leitura rápida e de fácil entendimento.
4. Adicione um exemplo ou template simples de um documento PRD como uma forma de few-shot prompting para o agente.
5. Utilize a skill /superpowers:writing-skills para escrever a skill.
6. A skill deve ser escrita no projeto, em `.claude/skills/to-prd/SKILL.md`.
7. A skill deve ser invocada no chat automaticamente caso o usuário mencionar que precisa criar um document PRD, portando adicione uma descrição da skill que ajude com esse recurso
