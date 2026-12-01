<!-- Template: três pedaços que a skill monit-rnf acrescenta ao AGENTS.md do projeto. Slots {{...}} se preenchem com comando que rodou. Apague este comentário. -->

## 1. Seção nova, antes de `## Código e estilo`

```markdown
## Indicadores

Cada indicador vive em `{{pasta dos indicadores}}/<id>/` com `FICHA.md` (estado, fórmula, fontes, janela, saída, paridade).
Antes de tocar num indicador: leia a ficha e rode `grep -n "<id>" .rules/erros.md`.
Período de referência: padrão é o mês calendário anterior; um dono só, `janela_referencia`. Regras do domínio: `.rules/monitoramento.md`.
Período fora da regra (execução atípica): código-mãe intacto, resultado em `output/`, temporários removidos. Siga `.rules/monitoramento.md` §2.
Legado é só leitura. `paridade-ok` exige linhas na tabela Paridade da ficha.
Antes de executar um indicador: pré-verificação das fontes (acesso, colunas, atualização, hash), `.rules/monitoramento.md` §9. Impedimento vai para `output/log.md`; o indicador afetado não executa.
```

## 2. Linhas novas em `## Comandos`

```markdown
- Suíte rápida, sem fonte externa: `{{python -m pytest -q -m "not paridade"}}`
- Paridade de um indicador: `{{python -m pytest -q -m paridade -k <id>}}`
- Rodar um indicador: `{{comando}} --indicador <id> [--data-execucao AAAA-MM-DD | --periodo AAAA-MM-DD:AAAA-MM-DD]`
```

## 3. Linha no índice de regras e itens em `## Não fazer`

Índice, junto das demais regras:

```markdown
- `.rules/monitoramento.md` — unidade indicador, data-referencia, política numérica, legado como oráculo, classes de erro.
```

Em `## Não fazer`:

```markdown
- Não usar a data de hoje dentro da lógica de indicador; o período vem de `janela_referencia`.
- Não editar o código-mãe para rodar um período atípico; usar `--periodo` e pasta temporária removida ao fim.
- Não arredondar antes da saída; não usar `float` em valor, percentual ou taxa.
- Não editar nem apagar código ou saída do legado.
- Não declarar `paridade-ok` sem as linhas na ficha.
- Não executar indicador sem a pré-verificação das fontes; não criar `output/log.md` quando não houve impedimento.
- Não colocar dado real em ficha, log, fixture, commit ou prompt.
```
