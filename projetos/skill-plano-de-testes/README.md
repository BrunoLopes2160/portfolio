# Skill de planos de teste com IA

**Status:** em uso no dia a dia · **Área:** QA + IA · **Posts:** 1 e 2 da série QA fora do expediente

## O problema
Montar um plano de testes a partir de uma proposta de solução levava quase um dia de trabalho, e cada QA escrevia de um jeito.

## O que eu fiz
Criei uma skill no Claude que transforma a especificação de uma funcionalidade num plano de testes no padrão do time.

- A primeira resposta tem só perguntas. O plano só vem depois que as dúvidas do requisito são respondidas (shift-left).
- O plano cobre fluxos positivos, negativos e de borda, com uma variável por caso de teste.
- Antes de entregar, a skill revisa o próprio plano atrás de teste faltando, alucinado ou redundante.
- A saída é uma tabela pronta para a ferramenta de gestão de testes, que pode virar BDD em Gherkin.

## Resultado
- Cerca de **8 horas devolvidas por plano**, quase um dia de trabalho.
- Usada por **12 testers** do time, e virou ferramenta frequente para metade deles.

## O que é público aqui
A skill em si e os planos reais são da empresa e ficam de fora. O que está aberto é o método: [as 10 técnicas](tecnicas/README.md), o [checklist de revisão](tecnicas/checklist-de-revisao.md) e um [exemplo fictício completo](tecnicas/exemplo/recuperacao-de-senha.md).

## Técnicas de QA
Shift-left, classes de equivalência, análise de valor limite, BDD, guardrails e avaliação de resposta de LLM.

**Stack:** Claude (skills), Markdown, Gherkin
