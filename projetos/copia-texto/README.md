# Copia Texto

**Status:** em uso pessoal · **Área:** Android + QA

## O problema
Copiar texto de imagem e código de SMS na mão.

## O que eu fiz
OCR no próprio aparelho e cópia automática de códigos de verificação.

- OCR on-device com ML Kit: a imagem nunca sai do celular.
- Testes do extrator: ignora valores em R$, datas e decimais, e acha o código mais perto da palavra-chave.

**Técnica em destaque:** partição de entradas (classes de equivalência).
**Stack:** Kotlin, ML Kit, GitHub Actions, JUnit
