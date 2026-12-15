# Time de agentes de IA para QA

**Status:** desenho fechado, em construção no Claude Code · **Área:** QA + IA · **Post:** 3 da série

## O problema
Uma entrega precisa ser validada em várias frentes ao mesmo tempo (funcional, acessibilidade, performance, segurança), e um único agente de IA não dá conta de tudo com qualidade.

## O que eu fiz
Desenhei, debatendo com a IA e pedindo que ela discordasse de mim, um time de agentes de qualidade:

- **Líder:** fica na sessão principal, faz perguntas para fechar o escopo e coordena os outros.
- **Documentador:** escreve plano de testes e cenários BDD.
- **Usuário insistente:** testa como alguém que repete, volta e tenta de novo.
- **Especialista de borda:** limites, permissões, concorrência, integridade de dados e efeitos colaterais.
- **Automatizador:** transforma os cenários em testes Playwright para regressão e para retestar bugs corrigidos.

## Decisões de desenho
- As áreas de qualidade não viraram agentes. Viraram **lentes** (funcional, usabilidade e acessibilidade, performance, segurança, resiliência, compatibilidade, integridade de dados) que cada entrega liga conforme precisa.
- Entrega simples passa por um processo leve. Entrega crítica ganha critérios extras.
- **Bug sem evidência não é bug:** só vira bug o que foi reproduzido com evidência. Correção vem como sugestão.
- O líder entrega só fatos: o que passou, o que falhou e como reproduzir. A decisão de liberar continua sendo do QA.

## Técnicas de QA
Testes baseados em risco, testes exploratórios, BDD, análise de valor limite, automação para regressão.

**Stack:** Claude Code (subagentes), Playwright, Gherkin
