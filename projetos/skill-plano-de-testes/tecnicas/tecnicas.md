# As 10 técnicas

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

## 8. Agrupar por contexto de dados

**Regra:** cenários que usam a mesma massa de dados e as mesmas pré-condições recebem o mesmo nome de grupo, escrito exatamente igual. Cenário sem par fica sem grupo.

**Por quê:** quem executa prepara o ambiente uma vez e roda o grupo inteiro. Na ferramenta de gestão de testes, o grupo vira filtro.

**Cuidado:** o grupo é definido pelos dados, não pela funcionalidade. Um grupo pode juntar cenários positivos, negativos e de perfis diferentes.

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
