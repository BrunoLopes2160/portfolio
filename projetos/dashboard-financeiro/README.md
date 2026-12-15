# Dashboard Financeiro

**Status:** em uso pessoal · **Área:** web + segurança · **Episódio 04** da série QA fora do expediente

## O problema
Finanças da casa espalhadas em planilhas.

## O que eu fiz
As finanças num lugar só, com várias camadas de proteção.

- Defesa em profundidade: Cloudflare Access, Turnstile e validação na API.
- Banco falso para testar gravação em lote: centavos certos, nenhuma linha perdida, falha nunca vira sucesso pela metade.

**Técnica em destaque:** defesa em profundidade.
**Stack:** React 19, Cloudflare Workers, D1, R2, Drizzle, Node test runner

**Código aberto (trecho):** [teste de sincronização](https://github.com/BrunoLopes2160/qa-fora-do-expediente/blob/main/codigo/04-dashboard-financeiro/movements-sync.test.mjs).
