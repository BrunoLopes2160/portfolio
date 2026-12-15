# BulbiAI

**Status:** no ar · **Área:** web + IA · **Demo:** https://bulbiai.pages.dev

## O problema
Esquecer regas e adubações, e não saber o que a planta tem.

## O que eu fiz
Um PWA offline-first para cuidar de plantas, com diagnóstico por foto via IA.

- Os dados ficam no aparelho (IndexedDB). A IA só é chamada quando a pessoa pede.
- Gateway de IA com limite de requisições e Turnstile contra abuso.
- Testes unitários, roteiro de teste exploratório e revisão de projeto versionada no repositório.
- É o primeiro caso real do [Pronto para agentes](../pronto-para-agentes/README.md).

**Técnica em destaque:** privacidade por padrão.
**Stack:** React 19, TypeScript, Vite, Tailwind, Dexie, Service Worker, Cloudflare Workers, Durable Objects, Vitest
