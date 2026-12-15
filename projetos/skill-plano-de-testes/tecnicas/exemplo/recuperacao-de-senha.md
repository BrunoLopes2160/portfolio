# Exemplo fictício: recuperação de senha

Caso inventado para mostrar as técnicas de ponta a ponta. Não vem de nenhum produto real.

## 1. A especificação

> O usuário que esqueceu a senha informa o e-mail na tela de login e recebe um link para criar uma nova senha. O link expira. A nova senha deve seguir a política de senha do sistema. Recomenda-se exibir um indicador de força da senha.

## 2. Primeira resposta da IA: só perguntas (técnicas 1, 2 e 7)

1. "O link expira": em quanto tempo? E o que o usuário vê ao abrir um link expirado?
2. E-mail que não está cadastrado: o sistema mostra erro ou uma mensagem neutra (para não revelar quais e-mails existem)?
3. O mesmo link pode ser usado mais de uma vez?
4. Ao pedir um link novo, o anterior deixa de valer?
5. Quais regras formam a política de senha?
6. Entram testes de navegadores, idiomas ou mobile?

## 3. Respostas do time (fictícias)

1. Expira em 1 hora; ao abrir expirado, o sistema oferece pedir um link novo.
2. Mensagem neutra, igual para e-mail cadastrado ou não.
3. Não, o link vale uma vez.
4. Sim, só o último link vale.
5. Mínimo de 8 caracteres, com letra e número.
6. Não.

## 4. O plano

| Funcionalidade | Código de grupo | Contexto dos dados | Cenário de teste | Resultado esperado |
|---|---|---|---|---|
| Recuperação de senha (Pedir link) | CTX-RecuperacaoDeSenha | Usuário ativo com e-mail cadastrado | Acessar login > Clicar em Esqueci a senha > Informar e-mail cadastrado > Enviar | Exibir mensagem neutra e enviar o link para o e-mail |
| Recuperação de senha (Pedir link) | CTX-RecuperacaoDeSenha | E-mail que não existe no sistema | Acessar login > Clicar em Esqueci a senha > Informar e-mail não cadastrado > Enviar | Exibir a mesma mensagem neutra e não enviar e-mail |
| Recuperação de senha (Pedir link) | CTX-RecuperacaoDeSenha | Usuário ativo com e-mail cadastrado | Pedir o link duas vezes > Abrir o primeiro link | Recusar o primeiro link |
| Recuperação de senha (Nova senha) | CTX-RecuperacaoDeSenha | Link pedido há menos de 1 hora e não usado | Abrir o link > Informar senha com 8 caracteres, letra e número > Salvar | Salvar a nova senha e permitir login com ela |
| Recuperação de senha (Nova senha) | CTX-RecuperacaoDeSenha | Link pedido há menos de 1 hora e não usado | Abrir o link > Informar senha com 7 caracteres > Salvar | Bloquear e exibir a regra da política de senha |
| Recuperação de senha (Nova senha) | CTX-RecuperacaoDeSenha | Link pedido há menos de 1 hora e não usado | Abrir o link > Informar senha só com letras > Salvar | Bloquear e exibir a regra da política de senha |
| Recuperação de senha (Nova senha) | CTX-RecuperacaoDeSenha | Link pedido há menos de 1 hora e não usado | Abrir o link > Digitar uma senha | Exibir o indicador de força, se implementado |
| Recuperação de senha (Link) | CTX-RecuperacaoDeSenha | Link pedido há mais de 1 hora | Abrir o link | Informar que o link expirou e oferecer pedir um novo |
| Recuperação de senha (Link) | CTX-RecuperacaoDeSenha | Link já usado para trocar a senha | Abrir o mesmo link de novo | Recusar o link |
| Login (Regressão) | CTX-Login | Usuário que não pediu recuperação | Acessar login > Informar e-mail e senha atuais > Entrar | Entrar normalmente, como antes da mudança |

Repare:

- **Técnica 3:** o indicador de força só aparece "se implementado", porque a especificação diz "recomenda-se".
- **Técnica 5:** as senhas inválidas estão em casos separados (curta e só letras), uma variável por caso.
- **Técnica 8:** todos os cenários da funcionalidade usam o mesmo código, `CTX-RecuperacaoDeSenha`, escrito igual. A regressão de login fica em `CTX-Login`, o grupo do módulo que ela confere.

## 5. Revisão com três leituras (técnica 10)

- **Faltando:** a leitura de trás para frente mostrou que "só o último link vale" não tinha cenário. Entrou a linha 3.
- **Alucinado:** uma versão anterior tinha "Exibir a mensagem Senha fraca". A especificação não define esse texto. Virou "exibir a regra da política de senha".
- **Redundante:** "Informar e-mail com espaço no fim" repetia o caso do e-mail cadastrado sem variável nova e foi removido.

## 6. O mesmo plano em BDD (trecho)

```gherkin
Funcionalidade: Recuperação de senha

  Contexto:
    Dado um link de recuperação pedido há menos de 1 hora e ainda não usado

  @positivo
  Cenário: T004 - Nova senha dentro da política
    Quando abro o link
    E informo uma senha com 8 caracteres, letra e número
    E salvo
    Então a nova senha é salva
    E consigo entrar com ela

  @negativo
  Cenário: T005 - Senha mais curta que a política
    Quando abro o link
    E informo uma senha com 7 caracteres
    E salvo
    Então o sistema bloqueia e exibe a regra da política de senha
```
