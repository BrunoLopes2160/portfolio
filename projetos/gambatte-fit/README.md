# Gambatte Fit

**Status:** em uso pessoal · **Área:** web + IA · **Episódio 05** da série QA fora do expediente

## O problema
Abrir o app, escolher o treino e começar, sem planilha.

## O que eu fiz
Um app de treino com coach de IA e deploy protegido por quality gate.

- Quality gate: se teste, tipo ou lint falhar, nada é publicado.
- Contrato de entrega (AGENTS.md) que a IA lê antes de qualquer mudança.
- Testes de contrato, segurança de rotas e migração de dados.

**Técnica em destaque:** quality gates.
**Stack:** React, TypeScript, Cloudflare Workers, D1, Supabase Auth, Groq, Node test runner

**Código aberto (trechos):** [contrato de entrega](https://github.com/BrunoLopes2160/qa-fora-do-expediente/blob/main/codigo/05-gambatte-fit/AGENTS.md) e [quality gate](https://github.com/BrunoLopes2160/qa-fora-do-expediente/blob/main/codigo/05-gambatte-fit/publicar-quality-gate.cmd).
