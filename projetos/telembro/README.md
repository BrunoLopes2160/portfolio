# TeLembro

**Status:** em uso pessoal (Android, não publicado em loja) · **Área:** Android + QA · **Episódio 02** da série QA fora do expediente

## O problema
Lembrar das coisas e ter tudo num app só. Criar lembrete falando, sem digitar.

## O que eu fiz
Um app Android que virou o meu app principal: lembretes por voz, lista de mercado, aviso para beber água, notas e cofre de senhas com Autofill e TOTP.

- Um teste reescrito para imitar o uso real achou o bug do lembrete das 8h.
- Pipeline de CI: testes unitários primeiro, APK assinado só se tudo passar.

**Técnica em destaque:** testes automatizados no CI.
**Stack:** Kotlin, Jetpack Compose, Room, GitHub Actions, JUnit

**Código aberto (trechos):** [teste do agendamento](https://github.com/BrunoLopes2160/qa-fora-do-expediente/blob/main/codigo/02-telembro/RepeatScheduleTest.kt) e [pipeline](https://github.com/BrunoLopes2160/qa-fora-do-expediente/blob/main/codigo/02-telembro/build-release-apk.yml). O app é privado porque usa dados reais.
