# Automação de testes com agentes e Playwright

**Status:** piloto em andamento · **Área:** automação + IA · **Posts:** série de 2 posts prevista

## O problema
Automatizar um sistema web grande, cheio de iframes e comportamentos fora do padrão, gastava muito tempo e muitos tokens quando a IA trabalhava sem método.

## O que eu fiz
Montei um time de agentes no Claude Code que trabalha dentro do próprio projeto de automação:

- **Cartógrafo:** navega pelo Playwright MCP, mapeia as telas e guarda o que aprendeu para gastar menos tokens na próxima vez.
- **Estrategista:** parte dos fluxos do regressivo e propõe os testes que faltam, sem duplicar o que já existe.
- **Desenvolvedor Playwright:** escreve os testes nos padrões do projeto.
- **Executor e revisor:** rodam e conferem, com limite de 3 tentativas por cenário.
- **Coordenador:** pula o que não tem dado ou documentação, prioriza CRUD e testes principais e gera um relatório com tempo, gastos e cobertura.

Cada execução faz backup do banco exclusivo da automação, roda os testes e restaura o banco no fim. Os agentes criam uma branch por automação, e os commits ficam com uma pessoa.

## O que é público aqui
A estrutura dos agentes e o método. Nenhum código, tela ou dado do sistema da empresa.

**Stack:** Node.js, TypeScript, Playwright, Playwright MCP, Claude Code, BDD
