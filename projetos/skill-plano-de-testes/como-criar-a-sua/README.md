# Como criar a sua skill de plano de testes

Este é o passo a passo para você montar uma skill parecida com a que eu uso todo dia para escrever planos de teste. A minha skill e os planos reais ficam de fora, porque são da empresa. O que está aqui são os princípios que fazem ela funcionar e o texto que você pode escrever para chegar no mesmo resultado no seu contexto.

Feito no **#QAForaDoExpediente**. Voltar para o [projeto](../README.md), para as [15 técnicas](../tecnicas/README.md) ou para o [portfólio](../../../README.md).

![Passo a passo](passo-a-passo.png)

## O que é uma skill

Uma skill é um arquivo de instruções em Markdown (`SKILL.md`) que a IA lê antes de trabalhar, junto com os arquivos de apoio que você coloca na mesma pasta. No Claude ela é carregada sozinha quando o pedido combina com a descrição dela. Em outras IAs, o mesmo texto funciona como instrução de projeto, GPT personalizado ou Gem.

A ideia é simples: tudo o que você faria no automático como QA, a IA só faz se estiver escrito.

## Atalho: deixe a IA montar com você

Se você usa o Claude, cole o texto abaixo num chat novo. Ele faz a IA te entrevistar e montar a skill com as suas respostas, seguindo os mesmos princípios deste guia.

```text
Quero criar uma skill de plano de testes para o meu trabalho de QA.
Me entreviste uma pergunta por vez, nesta ordem, e só depois monte o SKILL.md:

1. Que documentos eu recebo para testar (requisito, história, proposta de solução, código, print, descrição)?
2. Como eu escrevo um caso de teste hoje? Vou colar 2 ou 3 exemplos reais, sem dados sensíveis.
3. Que colunas o plano precisa ter para entrar na minha ferramenta de gestão de testes?
4. Que tipos de teste o meu time cobre (funcional, usabilidade, segurança, regressão, performance)?
5. Que validações do meu sistema não podem ser esquecidas (permissões, logs, persistência, e-mails, campos vazios)?
6. Que testes extras custam caro e só devem entrar quando eu pedir (navegador, idioma, tema visual, mobile)?

Regras que a skill precisa ter:
- A primeira resposta tem só perguntas sobre as dúvidas da especificação. O plano só vem depois das minhas respostas.
- O que a especificação não diz vira pergunta, nunca cenário.
- O cenário tem a mesma firmeza do texto: "recomenda-se" não vira bloqueio.
- Testes extras só entram se eu escolher.
- Antes de entregar, revisar o próprio plano atrás de teste faltando, inventado ou repetido.
- Os exemplos servem de padrão de escrita, nunca de conteúdo para copiar.

No fim, me entregue o SKILL.md completo e uma lista de arquivos de apoio que eu devo colocar na pasta.
```

Se preferir montar na mão, siga os passos abaixo. Cada passo tem o que escrever no seu `SKILL.md`. O [modelo-SKILL.md](modelo-SKILL.md) junta todos eles num arquivo só, pronto para você preencher.

## Passo 1. Defina a entrada

A skill não começa sem fonte. Diga quais documentos ela aceita e o que fazer quando não tiver nenhum.

```markdown
## Entrada
Antes de qualquer coisa, peça a documentação da funcionalidade. Pode ser:
requisito, história de usuário, proposta de solução, trecho de código, print da tela
ou uma descrição escrita. Sem documentação, não gere plano: peça primeiro.
```

**Por quê:** sem fonte, a IA preenche o escopo com o que parece fazer sentido. É assim que nasce teste de regra que ninguém escreveu.

## Passo 2. Perguntas antes do plano

É a regra que mais muda o resultado. A primeira resposta tem só perguntas.

```markdown
## Regra de duas etapas
1. Primeira resposta: só perguntas. Liste as dúvidas da documentação (regra ambígua,
   caminho alternativo não descrito, perfil de acesso não claro, mensagem sem texto definido)
   e as perguntas obrigatórias (testes extras e ordem dos cenários). Nenhuma linha de plano.
2. Segunda resposta: o plano, só depois que eu responder.
Se surgir dúvida nova no meio, pare e pergunte antes de entregar.
```

**Técnica de QA:** shift-left. A dúvida do requisito aparece antes de virar teste errado.

## Passo 3. Monte as bases de conhecimento

Aqui entra o que só você sabe do seu sistema. Coloque em arquivos de apoio na pasta da skill e diga quando usar cada um.

- **Bases por tipo de teste:** o que você confere em funcional, usabilidade, segurança, regressão e performance.
- **Checklist de validações do sistema:** os pontos que sempre esquecem. Exemplos: permissões por perfil, log de operação, persistência depois de recarregar a página, e-mail automático, campo vazio, número com separador do idioma.
- **Exemplos reais do seu padrão:** 2 ou 3 planos que você escreveu, sem dado sensível.

```markdown
## Bases de apoio
- bases/tipos-de-teste.md: consulte para decidir a cobertura de cada funcionalidade.
- bases/checklist-do-sistema.md: no fim do plano, marque cada item como Incluído, Não se aplica ou Pendente.
- exemplos/: use como padrão de escrita e granularidade. Nunca copie cenário de um exemplo.
```

**Por quê:** exemplo ensina o tom e o tamanho do cenário. Copiado, ele traz regra de outro projeto para dentro do seu plano.

## Passo 4. Escreva as técnicas de redação

É o jeito que um QA experiente escreve caso de teste, transformado em regra.

```markdown
## Como escrever os cenários
- Cubra fluxos positivos, negativos e casos de borda.
- Uma variável por caso de teste: um perfil, um navegador, um dado de borda por vez.
- Cubra cada perfil de acesso que a funcionalidade toca.
- Regressão só verifica o que já existia. Não reescreva a regra antiga.
- Passos curtos, verbos no infinitivo, separados por ">". Ex.: Acessar > Informar e-mail > Enviar.
- Resultado esperado objetivo e verificável.
- Agrupe os cenários com um código fixo por módulo, sem acento nem espaço (ex.: CTX-Login).
```

E o formato da saída, igual ao que a sua ferramenta importa:

```markdown
## Formato
Tabela com as colunas: Funcionalidade | Código de grupo | Contexto dos dados | Cenário de teste | Resultado esperado.
Um cenário por linha. Nada de explicação dentro da tabela.
```

**Técnicas de QA:** classes de equivalência, análise de valor limite, cobertura por perfil, regressão.

## Passo 5. Extras só quando pedidos

Teste de navegador, idioma, tema visual e mobile multiplicam o plano. Cada um vira mais cenário e mais token. A skill pergunta e só gera o que você escolher.

```markdown
## Testes extras
Na primeira resposta, pergunte quais destes eu quero: navegadores, idiomas, tema visual, mobile.
Se eu não escolher, não gere nenhum cenário desses tipos, mesmo que a tela seja nova.
```

**Por quê:** plano inchado ninguém executa. E economia de token também é decisão de quem planeja.

## Passo 6. Guardrails contra alucinação

A IA tende a ser mais específica e mais firme do que a documentação. Escreva o limite.

```markdown
## Fidelidade à documentação
- O que a documentação não diz vira pergunta, nunca cenário.
- Mesma firmeza do texto: "recomenda-se", "pode" e "preferencialmente" não viram bloqueio nem erro.
- Não invente texto de mensagem, nome de campo, limite numérico ou tempo de resposta.
- Documentação genérica gera cenário genérico.
```

**Por quê:** teste mais detalhado que a especificação falha por divergir da implementação, não por defeito.

## Passo 7. Revisão antes de entregar

Antes de mostrar o plano, a skill relê a documentação de outro jeito e procura três erros.

```markdown
## Revisão interna
Releia a documentação de trás para frente, depois pensando no impacto em telas vizinhas,
depois uma vez para cada perfil. Procure:
- teste faltando: regra ou exceção que não virou cenário;
- teste inventado: cenário sem base na documentação (remova);
- teste repetido: mesmo comportamento, mesmo dado, mesmo resultado (unifique).
Entregue só o plano já revisado.
```

## Passo 8. Leve o plano até a ferramenta (opcional)

Na minha, quando eu aprovo, o plano sobe direto pro meu gerenciador de testes e fica pronto para a execução do teste funcional. Se a sua ferramenta tem API ou MCP, dá para fazer igual. O cuidado é não deixar a IA gravar sem controle.

```markdown
## Envio para a ferramenta
Só envie depois do meu sim explícito.
Antes de gravar: confira se já existe um plano com o mesmo nome e me mostre pasta, nome e quantidade de cenários.
Depois de gravar: leia o plano de volta. Se a quantidade não bater, diga que não deu certo.
Nunca escreva token ou senha no chat.
```

Ordem e numeração ficam melhores com um script do que com a IA: o script sai sempre igual.

**Técnicas:** human-in-the-loop, idempotência, verificação de leitura de volta.

## Passo 9. Teste a sua skill

Ela é um produto, então passa por QA também.

1. Escreva uma especificação fictícia pequena, com uma lacuna de propósito.
2. Confira se a primeira resposta tem só perguntas e se a lacuna virou pergunta.
3. Responda e compare o plano com um que você escreveria.
4. Rode o [checklist de revisão](../tecnicas/checklist-de-revisao.md) no resultado.

O [exemplo de recuperação de senha](../tecnicas/exemplo/recuperacao-de-senha.md) mostra esse ciclo inteiro.

## Passo 10. Melhoria contínua

A skill nunca fica pronta. Toda vez que ela errar, o erro vira uma regra nova, e de tempos em tempos entra uma opção nova. Foi assim que a minha ganhou o plano de uma versão inteira e o envio direto pro gerenciador de testes.

```markdown
## Histórico (exemplo)
- v1: tabela simples.
- v2: perguntas antes do plano, porque o plano vinha com regra suposta.
- v3: revisão interna, porque chegava teste repetido.
(anote cada mudança e o erro que ela corrigiu)
```

## Estrutura de pasta sugerida

```text
minha-skill-plano-de-testes/
  SKILL.md
  bases/
    tipos-de-teste.md
    checklist-do-sistema.md
  exemplos/
    plano-exemplo-1.md
    plano-exemplo-2.md
  scripts/            (opcional: ordenar e numerar)
```

## Licença

Conteúdo sob [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.pt_BR): use, adapte e compartilhe, citando a fonte.

Feito por Bruno Lopes, QA. [LinkedIn](https://www.linkedin.com/in/bruno-l-0116bb197)
