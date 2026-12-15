# Evolução Casal

**Status:** em uso pessoal · **Área:** web · **Episódio 01** da série QA fora do expediente

## O problema
Acompanhar metas e hábitos a dois, sem cara de sistema de empresa.

## O que eu fiz
Um app de metas diárias e recorrentes para o casal, com competição saudável e gamificação.

- Regras de negócio validadas no servidor, não na tela: ninguém marca a própria caixinha numa meta do casal.
- Testes automatizados das regras de data, de quem marca e do cálculo da disputa.

**Técnica em destaque:** shift-left.
**Stack:** Next.js, Cloudflare D1, Drizzle, Vitest

**Código aberto (trechos):** [regra no servidor](https://github.com/BrunoLopes2160/qa-fora-do-expediente/blob/main/codigo/01-evolucao-casal/registrarCumprimento.ts) e [testes](https://github.com/BrunoLopes2160/qa-fora-do-expediente/blob/main/codigo/01-evolucao-casal/stats.test.ts).
