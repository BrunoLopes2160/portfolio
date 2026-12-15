# Pronto para agentes

**Status:** em andamento (fase 0 concluída) · **Área:** QA + IA

## A pergunta
Seu site ou software está preparado para receber um agente de IA, com qualidade e segurança?

## A ideia
Um método de QA, com três agentes isolados que só conversam por arquivos:

- **Auditor:** simula um agente pesquisando e uma automação usando o site, e dá a nota.
- **Implementador:** aplica as melhorias (só nos meus projetos).
- **Revisor:** confere se a melhoria realmente mudou a nota.

O diferencial não é ser mais um scanner. É provar o antes e o depois com método de QA: tarefas visíveis e tarefas guardadas (holdout), defeitos plantados para medir se o auditor acha o que deveria, e segurança como portão, não como nota.

## Onde está
- Primeiro caso real: o [BulbiAI](../bulbiai/README.md).
- Em sites de terceiros, só análise passiva e sugestões.
- A metodologia e a skill vão para um repositório público próprio quando a fase 1 terminar.

## Técnicas de QA
GQM (Goal, Question, Metric), ISO/IEC 25010, OWASP Top 10 para aplicações agênticas, defect seeding, holdout.

**Stack:** Claude Code, JSON Schema, Python
