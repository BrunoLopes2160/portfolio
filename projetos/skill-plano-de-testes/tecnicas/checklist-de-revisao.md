# Checklist de revisão do plano

Use antes de aceitar um plano gerado por IA (ou escrito por você).

## Antes do plano
- [ ] As dúvidas da especificação foram respondidas antes de gerar os cenários?
- [ ] Ficou combinado quais extras entram (navegadores, idiomas, mobile, temas)?

## Fidelidade
- [ ] Todo cenário tem respaldo num trecho da especificação?
- [ ] Nenhum "recomenda-se" virou obrigação ou bloqueio?
- [ ] Nenhuma mensagem, valor ou limite foi inventado?

## Cobertura
- [ ] Tem fluxos positivos, negativos e casos de borda?
- [ ] Testes não funcionais entram onde a mudança pede?
- [ ] A regressão só verifica o comportamento antigo?
- [ ] Cada perfil de usuário envolvido tem cobertura?

## Escrita
- [ ] Uma variável por caso de teste?
- [ ] Nenhum cenário repete outro com outra redação?
- [ ] Todo cenário tem o código de grupo no padrão (`CTX-` mais o módulo, sem acento nem espaço)?
- [ ] O resultado esperado é verificável?

## Plano de versão
- [ ] Toda correção e toda melhoria da versão virou um cenário?
- [ ] A verificação por ambiente de cliente cobre só os módulos que aquele cliente usa?
- [ ] A regressão cobre os módulos que a versão mexe, e só eles?

## Antes de gravar na ferramenta
- [ ] A pessoa viu o plano e disse sim?
- [ ] Já existe um plano com esse nome na mesma pasta?
- [ ] Pasta, nome e quantidade de cenários foram mostrados antes de criar?
- [ ] Depois de criar, a quantidade lida de volta bate com a enviada?
- [ ] O BDD saiu só dos cenários aprovados, na mesma ordem?
