# As 15 técnicas

# Parte 1: escrever o plano

## 1. Perguntas antes do plano

**Regra:** a primeira resposta da IA tem só perguntas. Nenhum caso de teste, nenhum rascunho. O plano vem depois das respostas.

**Por quê:** é shift-left aplicado à IA. Quanto mais cedo a dúvida aparece, mais barato é resolver (testar cedo economiza tempo e dinheiro é um dos 7 princípios do ISTQB). Uma IA que entrega o plano direto preenche cada lacuna com uma suposição, e suposição vira teste errado.

**O que ela pergunta:** regra de negócio ambígua, caminho alternativo sem comportamento definido, exceção não descrita, perfil de acesso que ninguém citou, pré-condição de ambiente, dependência de outro módulo.

**Dica:** peça as perguntas agrupadas numa rodada só, cada uma com o trecho da especificação que gerou a dúvida.

## 2. Omissão vira pergunta, não cenário

**Regra:** se a especificação não diz o que acontece, a IA pergunta. Ela não decide qual regra "faz sentido".

**Por quê:** o teste passa a falhar por divergir da suposição da IA, não por defeito real. Isso gera bug falso e discussão inútil com o time de desenvolvimento.

**Exemplo:** a especificação diz "o link de recuperação expira". Não diz em quanto tempo. A IA não escreve "Validar que o link expira em 30 minutos". Ela pergunta.

## 3. Mesma firmeza da especificação

**Regra:** o cenário afirma o que a especificação afirma, no mesmo grau de firmeza e no mesmo nível de detalhe.

- "Recomenda-se", "preferencialmente", "pode" não viram campo obrigatório, bloqueio ou erro.
- Mensagem, valor, limite, nome de botão ou tempo de resposta que a especificação não define não aparecem inventados no teste.
- Se a especificação diz "exibir mensagem de erro", o resultado esperado é "exibir mensagem de erro", não um texto que a IA criou.

**Por quê:** especificação genérica pede teste genérico. Detalhar demais um ponto vago cria teste que quebra à toa.

## 4. Cobertura por padrão

**Regra:** todo plano cobre, sem precisar pedir:

- fluxos positivos (o caminho esperado);
- fluxos negativos (entrada inválida, erro, falha);
- casos de borda (limites, extremos, situações raras);
- testes não funcionais quando a mudança pede (desempenho, segurança, compatibilidade).

**Por quê:** IA sem essa regra entrega o caminho feliz bem escrito e para por aí.

## 5. Uma variável por caso de teste

**Regra:** um perfil, um navegador, um dado de borda por caso de teste. Nada de "Validar com Gestor e Administrador no Chrome e no Firefox".

**Por quê:** quando o teste falha, você sabe exatamente qual variável causou a falha. E o resultado na ferramenta de gestão de testes fica rastreável.

## 6. Regressão que só verifica

**Regra:** teste de regressão só confirma que o comportamento que já existia continua igual. Ele não reescreve nem reinterpreta a regra antiga.

**Por quê:** é comum a IA "melhorar" a regra antiga no texto do teste. Aí a regressão passa a testar uma regra nova que ninguém aprovou.

## 7. Extras só quando pedidos

**Regra:** antes de gerar, a IA pergunta se o time quer testes de navegadores, idiomas, mobile ou temas visuais. Se ninguém pediu, ela não cria.

**Por quê:** essas variações multiplicam o plano. Um plano de 20 cenários vira 80 e ninguém executa tudo.

## 8. Código de grupo padronizado

**Regra:** todo cenário recebe um código de grupo com padrão fixo: `CTX-` mais o nome do módulo, sem acento nem espaço (`CTX-RecuperacaoDeSenha`, `CTX-Login`). Cenário que não pertence a nenhum módulo vai para um grupo geral. No plano de versão, o código segue o bloco (técnica 11).

**Por quê:** o código vira o agrupador quando o plano entra na ferramenta de gestão de testes. Com padrão fixo, a IA não inventa nome de grupo a cada plano, e uma letra diferente não cria um grupo novo sem querer.

**Evolução:** numa versão anterior eu agrupava pela massa de dados. Troquei pelo módulo de propósito, pra compor a estrutura nova, em que o plano entra direto na ferramenta.

## 9. Exemplos como referência, nunca como cópia

**Regra:** dê para a IA o modelo do time e alguns planos reais já aprovados (few-shot). Deixe escrito que eles servem para estilo, granularidade e vocabulário, nunca para copiar cenários.

**Por quê:** a IA aprende como o time escreve olhando exemplos, do mesmo jeito que qualquer pessoa nova no time. Sem a regra de não copiar, cenários de outra funcionalidade aparecem no plano novo.

## 10. Revisão com três leituras

**Regra:** antes de entregar, a IA relê a especificação de três jeitos diferentes da primeira leitura:

1. **De trás para frente**, ou fora de ordem, para quebrar o viés da leitura linear.
2. **Pelo produto:** o que essa mudança impacta e a especificação não cita (telas vizinhas, dados antigos, fluxos que usam a mesma informação).
3. **Por perfil:** uma leitura para cada perfil de usuário envolvido.

Em cada leitura ela caça três erros:

- **Teste faltando:** regra, exceção ou caminho que não virou cenário. Ação: adicionar.
- **Teste alucinado:** cenário sem respaldo na especificação. Ação: remover, ou virar pergunta.
- **Teste redundante:** dois cenários com os mesmos passos e o mesmo resultado, só com outra redação. Ação: unificar. (Variar perfil, navegador ou dado de borda não é redundância.)

**Por quê:** é a revisão que um QA experiente faria no plano de outra pessoa, feita antes do plano chegar até você.


# Parte 2: do plano à ferramenta

As técnicas 1 a 10 cuidam de escrever um plano confiável. As de 11 a 15 cuidam do que vem depois: planejar uma versão inteira e colocar o plano na ferramenta de gestão de testes sem perder o controle.

## 11. Plano de versão em camadas

**Regra:** quando o pedido é o plano de uma versão inteira, e não de uma funcionalidade, o plano sai em quatro blocos, sempre nesta ordem:

1. **Correções:** cada item corrigido da release note vira um cenário que confirma a correção.
2. **Melhorias:** cada melhoria vira um cenário.
3. **Ambientes de clientes:** uma verificação geral rápida (smoke test) de cada módulo afetado, só nos clientes que usam aquele módulo.
4. **Regressão:** os fluxos principais, só dos módulos que a versão mexe.

**Por quê:** é teste baseado em risco (risk-based testing) com análise de impacto. Testar tudo em toda versão não cabe no prazo. Testar só o que mudou deixa passar efeito colateral. As camadas ficam no meio do caminho, e a ordem coloca primeiro o que tem mais chance de quebrar.

**Exemplo fictício:** a versão 3.2 de um app de tarefas mexe em Lembretes e Listas. Entram as correções e a melhoria da versão, a verificação geral de Lembretes e Listas em cada ambiente de cliente que usa esses módulos e os fluxos de regressão dos dois módulos. Relatórios, que a versão não tocou, fica de fora.

## 12. Coleta num bloco só

**Regra:** em vez de perguntar item por item, a IA manda um modelo pronto para a pessoa copiar, editar e colar de volta. Se não tiver correção ou melhoria, a pessoa escreve "nenhuma". Pergunta extra só sobre o item raso demais para virar teste: sem dizer o que mudou, onde ou como validar.

```
Versão: 3.2.0
Módulos: Lembretes, Listas
Correções:
- #1234 | Lembretes | Lembrete repetido não disparava depois de editar o horário
Melhorias:
- Listas | Arrastar para reordenar itens
```

**Por quê:** dez perguntas soltas cansam e voltam respondidas pela metade. Um formulário em texto se responde em um minuto, e a IA recebe tudo no mesmo formato.

## 13. A IA escreve, o código organiza

**Regra:** a IA escreve o texto dos cenários. A ordem dos blocos, a numeração (T001, T002...) e os códigos de grupo saem de um script simples e determinístico, que também guarda a base fixa de fluxos de regressão e de quais módulos cada cliente usa.

- Os códigos de grupo seguem o padrão da técnica 8, aplicado por bloco: `CTX-Correcao`, `CTX-Melhoria` e `CTX-<módulo>` na regressão.
- O plano sai em tabela no chat. Planilha só quando alguém pede.

**Por quê:** ordenar, numerar e padronizar é trabalho mecânico. Na mão da IA, trabalho mecânico varia de uma execução pra outra. No script, sai sempre igual, e a IA fica com a parte que precisa de interpretação.

## 14. Gravar na ferramenta com trava

**Regra:** a IA cadastra o plano na ferramenta de gestão de testes por MCP (Model Context Protocol), mas só como última etapa, depois que a pessoa viu o plano e disse sim. Antes de criar:

- procura se já existe um plano com o mesmo nome naquela pasta; se existir, pergunta se reaproveita ou se muda o nome;
- mostra o caminho da pasta, o nome exato do plano e quantos cenários vão subir.

Depois de criar, ela lê o plano de volta. Se a quantidade de cenários não bater com a que foi enviada, ela avisa e não diz que deu certo. A chave de acesso fica configurada no ambiente e nunca aparece no texto.

**Por quê:** é human-in-the-loop com verificação. Ler de volta é o que um QA faria com qualquer sistema: não confiar no "salvo com sucesso" e conferir o dado gravado.

## 15. BDD que deriva, não inventa

**Regra:** junto com o plano, a IA gera a documentação BDD em Gherkin só a partir dos cenários aprovados:

- cada cenário vira um `Cenário`, com o ID dele no título;
- cenários do mesmo contexto ficam juntos, com as pré-condições comuns no bloco `Contexto`;
- a ordem é a mesma do plano;
- o que ficou ambíguo vai para uma lista de pontos a confirmar.

Se a importação do BDD na ferramenta falhar, o plano não trava: ela entrega o Gherkin no chat para anexar à mão e diz o que impediu a importação.

**Por quê:** BDD escrito à parte se descola do plano rapidinho. Saindo da mesma fonte, plano e documentação contam a mesma história. E a falha parcial com plano B (graceful degradation) evita perder o trabalho todo por causa de um passo.
