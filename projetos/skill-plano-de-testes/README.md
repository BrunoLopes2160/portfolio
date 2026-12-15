# Skill de planos de teste com IA

**Status:** em uso no dia a dia · **Área:** QA + IA · **Posts:** 1 e 2 da série #QAForaDoExpediente

## O problema
Montar um plano de testes a partir de uma proposta de solução levava quase um dia de trabalho, e cada QA escrevia de um jeito.

## O que eu fiz
Criei uma skill no Claude que transforma a documentação de uma funcionalidade num plano de testes no padrão do time, e que eu vou melhorando de tempos em tempos.

- **Começa pela fonte:** pede um requisito, uma proposta de solução, um trecho de código, um print ou uma descrição escrita. Sem documentação, não tem plano.
- **Pergunta antes de planejar:** a primeira resposta tem só perguntas. O plano só vem depois que as dúvidas do requisito são respondidas (shift-left).
- **Tem bases próprias:** bases por tipo de teste (funcional, usabilidade, segurança, regressão, performance), um checklist de validações do sistema e exemplos reais de como eu redijo os casos de teste.
- **Aplica técnicas de QA:** fluxos positivos, negativos e de borda, uma variável por caso de teste, cobertura por perfil de acesso, regressão que só verifica e código de grupo padronizado.
- **Extras só quando eu escolho:** navegador, idioma, tema visual e mobile entram só se eu pedir. Cada um custa cenário e token.
- **Guardrails contra alucinação:** o que a especificação não diz vira pergunta, e "recomenda-se" nunca vira bloqueio.
- **Revisa antes de entregar:** procura teste faltando, inventado ou repetido.
- **Plano de versão:** monta o plano de uma release inteira em camadas (correções, melhorias, verificação por ambiente e regressão só dos módulos afetados), com ordem e numeração feitas por script.
- **Sobe pro QA Hub:** com o meu sim, o plano vai direto pro [QA Hub](../qa-hub/README.md), o gerenciador de testes que eu criei, pronto para a execução do teste funcional.

## Resultado
- Cerca de **8 horas devolvidas por plano**, quase um dia de trabalho.
- Usada por **12 testers** do time, e virou ferramenta frequente para metade deles.

## O que é público aqui
A skill em si e os planos reais são da empresa e ficam de fora. O que está aberto:

- **[Como criar a sua](como-criar-a-sua/README.md):** passo a passo para montar uma skill parecida, com o texto para colar no chat e um [modelo de SKILL.md](como-criar-a-sua/modelo-SKILL.md).
- **[As 15 técnicas](tecnicas/README.md):** a regra, o porquê e um exemplo de cada uma.
- **[Checklist de revisão](tecnicas/checklist-de-revisao.md)** e um **[exemplo fictício completo](tecnicas/exemplo/recuperacao-de-senha.md)**, da especificação ao BDD em Gherkin.

## Técnicas de QA
Shift-left, classes de equivalência, análise de valor limite, test design, análise de impacto, BDD, guardrails, LLM evaluation e human-in-the-loop.

**Stack:** Claude (skills), Markdown, Python, MCP, Gherkin
