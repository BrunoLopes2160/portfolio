# "Airbnb" da casa

**Status:** em uso pessoal · **Área:** web · **Episódio 03** da série QA fora do expediente

## O problema
Receber visita sem ter que mandar toda vez a senha do Wi-Fi e o endereço.

## O que eu fiz
Um app web para as visitas da casa, com hóspedes, anfitriões, galeria e avaliações.

- Análise de valor limite no upload de fotos.
- Bloqueio de travessia de diretório nos arquivos enviados.

**Técnica em destaque:** análise de valor limite.
**Stack:** React, Cloudflare Workers, Hono, D1, R2

**Código aberto (trecho):** [teste de upload](https://github.com/BrunoLopes2160/qa-fora-do-expediente/blob/main/codigo/03-airbnb/uploads.test.ts).
