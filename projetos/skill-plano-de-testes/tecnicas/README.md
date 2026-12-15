# Técnicas para uma IA escrever planos de teste confiáveis

15 regras que eu uso para fazer uma IA montar planos de teste que um QA consegue revisar e executar sem retrabalho, e levar esses planos até a ferramenta de gestão de testes sem perder o controle. Servem para qualquer IA (Claude, ChatGPT, Gemini) e para qualquer QA que escreve casos de teste no braço.

Na prática, são guardrails e critérios de avaliação de resposta de LLM (LLM evaluation) aplicados à geração de casos de teste, mais um fluxo human-in-the-loop para a IA gravar dados na ferramenta via MCP.

Aqui não tem a minha skill, nem nada da empresa onde trabalho. Tem o método por trás dela, escrito de um jeito que você pode copiar para o seu contexto.

Feito no **#QAForaDoExpediente**. Voltar para o [projeto](../README.md) ou para o [portfólio](../../../README.md). Quer montar a sua skill? Veja o [passo a passo](../como-criar-a-sua/README.md).

## As 15 técnicas

![As 15 técnicas](as-15-tecnicas.png)

### Parte 1: escrever o plano

| # | Técnica | O problema que ela evita |
|---|---|---|
| 1 | Perguntas antes do plano | IA preenchendo lacuna do requisito com suposição |
| 2 | Omissão vira pergunta, não cenário | Teste que valida uma regra que ninguém escreveu |
| 3 | Mesma firmeza da especificação | "Recomenda-se" virando bloqueio no teste |
| 4 | Cobertura por padrão | Plano só com caminho feliz |
| 5 | Uma variável por caso de teste | Teste que falha e ninguém sabe por quê |
| 6 | Regressão que só verifica | Regressão que reescreve a regra antiga |
| 7 | Extras só quando pedidos | Plano inchado com navegador, idioma e mobile que ninguém pediu |
| 8 | Código de grupo padronizado | Grupo com nome inventado a cada plano, ou duplicado por uma letra diferente |
| 9 | Exemplos como referência, nunca como cópia | IA que não escreve no padrão do time, ou copia plano antigo |
| 10 | Revisão com três leituras | Teste faltando, teste alucinado e teste redundante chegando ao QA |

### Parte 2: do plano à ferramenta

| # | Técnica | O problema que ela evita |
|---|---|---|
| 11 | Plano de versão em camadas | Regressão de uma versão inteira que ou testa tudo, ou testa pouco |
| 12 | Coleta num bloco só | Dez perguntas soltas e respostas pela metade |
| 13 | A IA escreve, o código organiza | Ordem, numeração e grupos mudando a cada execução |
| 14 | Gravar na ferramenta com trava | Plano duplicado, gravado sem aval ou dado como salvo sem estar |
| 15 | BDD que deriva, não inventa | Documentação BDD que conta outra história que não a do plano |

Cada técnica está explicada em [tecnicas.md](tecnicas.md), com a regra, o porquê e um exemplo.

## Como usar

1. Leia as técnicas e escolha as que fazem sentido para o seu time.
2. Escreva as escolhidas nas instruções da sua IA (prompt, projeto, GPT personalizado ou skill).
3. Antes de aceitar um plano, rode o [checklist de revisão](checklist-de-revisao.md).

## Exemplo completo

Em [exemplo/](exemplo/recuperacao-de-senha.md) tem um caso **fictício** de ponta a ponta: uma recuperação de senha, da especificação às perguntas, à tabela de casos de teste, à revisão e ao BDD em Gherkin. As técnicas 11 e 12 trazem um exemplo fictício de plano de versão.

## Formato de saída que eu uso

Uma tabela com 6 colunas, um cenário por linha:

| ID | Funcionalidade | Código de grupo | Contexto dos dados | Cenário de teste | Resultado esperado |
|---|---|---|---|---|---|

- **ID:** em branco quando a ferramenta de gestão de testes gera o identificador. No plano de versão, T001, T002...

- **Cenário de teste:** passos curtos, verbos no infinitivo, separados por `>`. Ex.: `Acessar > Informar e-mail > Clicar em Enviar > Validar`.
- **Resultado esperado:** objetivo e verificável.
- **Código de grupo:** `CTX-` mais o módulo, sem acento nem espaço (técnica 8).

Quando o time pede, a mesma tabela vira BDD em Gherkin: contexto dos dados em `Dado`, passos em `Quando`, resultado em `Então`.

## Licença

Conteúdo sob [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.pt_BR): use, adapte e compartilhe, citando a fonte.

Feito por Bruno Lopes, QA. [LinkedIn](https://www.linkedin.com/in/bruno-l-0116bb197)
