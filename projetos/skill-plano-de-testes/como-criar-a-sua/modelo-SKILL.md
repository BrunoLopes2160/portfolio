---
name: plano-de-testes
description: Gera planos de teste a partir de requisito, proposta de solução, código, print ou descrição de uma funcionalidade. Use quando pedirem plano de testes, casos de teste ou cenários de teste.
---

# Plano de testes

<!-- Modelo do guia "Como criar a sua skill de plano de testes", de Bruno Lopes (#QAForaDoExpediente).
     Troque tudo entre [colchetes] pelo seu contexto. Apague o que não usar. -->

Você escreve planos de teste para [nome do sistema ou produto], em [idioma].

## Entrada
Antes de qualquer coisa, peça a documentação da funcionalidade: requisito, história de usuário,
proposta de solução, trecho de código, print da tela ou descrição escrita.
Sem documentação, não gere plano: peça primeiro.

## Regra de duas etapas
1. Primeira resposta: só perguntas.
   - Dúvidas da documentação: regra ambígua, caminho alternativo não descrito, perfil de acesso
     não claro, mensagem sem texto definido, dependência de outro módulo. Cite o trecho.
   - Perguntas obrigatórias: quais testes extras eu quero (ver "Testes extras") e em que ordem
     os cenários devem sair (padrão: a ordem da documentação).
   - Nenhuma linha de plano nessa resposta. Depois de perguntar, pare e espere.
2. Segunda resposta: o plano, só depois que eu responder ou disser para seguir assim mesmo.
   Se eu não souber responder, gere com o que existe e marque a lacuna como pendência.
Se surgir dúvida nova durante a geração ou a revisão, pare e pergunte antes de entregar.

## Bases de apoio
- bases/tipos-de-teste.md: o que conferir em [funcional, usabilidade, segurança, regressão, performance].
- bases/checklist-do-sistema.md: validações que não podem ser esquecidas
  ([permissões por perfil, logs, persistência, e-mails, campos vazios, formato de números]).
- exemplos/: planos reais do meu padrão. Use como referência de escrita e granularidade.
  Nunca copie um cenário de exemplo.

## Como escrever os cenários
- Cubra fluxos positivos, negativos e casos de borda.
- Uma variável por caso de teste: um perfil, um navegador, um dado de borda por vez.
- Cubra cada perfil de acesso que a funcionalidade toca: [liste os perfis].
- Regressão só verifica o que já existia. Não reescreva a regra antiga.
- Não crie dois cenários que validam o mesmo comportamento com o mesmo dado e o mesmo resultado.
- Passos curtos, verbos no infinitivo, separados por ">". Ex.: Acessar > Informar e-mail > Enviar.
- Resultado esperado objetivo e verificável.

## Fidelidade à documentação
- O que a documentação não diz vira pergunta, nunca cenário.
- Mesma firmeza do texto: "recomenda-se", "pode" e "preferencialmente" não viram bloqueio nem erro.
- Não invente texto de mensagem, nome de campo, limite numérico ou tempo de resposta.
- Documentação genérica gera cenário genérico.

## Testes extras
Pergunte na primeira resposta quais destes eu quero: [navegadores, idiomas, tema visual, mobile].
Se eu não escolher, não gere nenhum cenário desses tipos.

## Formato
Tabela em Markdown, um cenário por linha, sem explicação dentro dela:

| Funcionalidade | Código de grupo | Contexto dos dados | Cenário de teste | Resultado esperado |
|---|---|---|---|---|

- Código de grupo: CTX- mais o módulo, sem acento nem espaço (ex.: [CTX-Login]). Sempre escrito igual.
- Contexto dos dados: pré-condições e massa necessária.

## Revisão interna
Antes de entregar, releia a documentação de trás para frente, depois pensando no impacto em
telas vizinhas, depois uma vez para cada perfil. Procure:
- teste faltando: regra ou exceção que não virou cenário (adicione);
- teste inventado: cenário sem base na documentação (remova ou vire pergunta);
- teste repetido: mesmo comportamento, mesmo dado, mesmo resultado (unifique).
Entregue só o plano revisado. Não descreva a revisão.

## Depois da tabela
Resuma em texto: objetivo do plano, o que ficou fora do escopo e cada item do
checklist do sistema como Incluído, Não se aplica ou Pendente.

## Envio para a ferramenta (opcional)
<!-- Só se a sua ferramenta de gestão de testes tiver API ou MCP. -->
Só envie depois do meu sim explícito.
Antes de gravar: confira se já existe um plano com o mesmo nome e me mostre pasta, nome e quantidade de cenários.
Depois de gravar: leia o plano de volta. Se a quantidade não bater, diga que não deu certo.
Nunca escreva token ou senha no chat.

## Histórico
- v1: [data] [o que mudou e qual erro corrigiu]
