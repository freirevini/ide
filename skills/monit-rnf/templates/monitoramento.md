<!-- Template: vira .rules/monitoramento.md no projeto. Slots {{...}} se preenchem; apague este comentário. -->

# Monitoramento — regras do domínio indicadores

Vinculante para qualquer agente, em qualquer ferramenta. Vale por cima de `AGENTS.md`, `.rules/escopo.md` e `.rules/testes.md`; não os repete.

## 1. Unidade: o indicador

- Cada indicador tem uma pasta com `FICHA.md`. Antes de tocar nele: leia a ficha e rode `grep -n "<id>" .rules/erros.md`.
- Estados: `nao-iniciado` · `em-migracao` · `portado` · `paridade-ok` · `sombra` · `aposentado`.
- O estado muda só quando o sinal existe: `portado` tem código e testes; `paridade-ok` tem, na tabela Paridade da ficha, ao menos {{3}} períodos de referência aprovados; `aposentado` tem uma `D-nnn`.
- Um indicador por sessão e por branch. Pedido novo, indicador novo, branch nova.

## 2. data-referencia

- Padrão: o período é o **mês calendário anterior** à data de execução. Execução em 2026-12-xx: `2026-11-01` a `2026-11-30`.
- Um dono: `janela_referencia` em `{{src/pacote/comum/data_referencia.py}}`. Nenhum indicador calcula período, lê o relógio, usa `date.today()` ou `CURRENT_DATE()` na lógica.
- A data entra como parâmetro: `--data-execucao`, ou widget `data_execucao`. SQL recebe `@data_inicio` e `@data_fim`.
- Janela diferente do padrão: só o usuário define. Vira estratégia nomeada em `ESTRATEGIAS`, com teste dos limites, campo `janela` da ficha e uma `D-nnn`. Nunca se infere.
- Execução atípica (outro período, pontual): código-mãe intacto, resultado em `output/atipica_<inicio>_<fim>_<run-id>.<ext>`, material temporário só em `.tmp-atipica/<run-id>/` e removido ao fim, `git status` igual ao de antes. Protocolo completo: skill `monit-rnf`, `references/data-referencia.md`.
- Filtro de timestamp: `>= inicio` e `< fim + 1 dia`. Nunca `<= fim`.

## 3. Política numérica

- Valor, percentual e taxa são `Decimal` (Python) ou `DecimalType(p, s)` (Spark) e `NUMERIC` no BigQuery. `float` só para estatística que nunca é conciliada.
- Precisão total em todo passo intermediário. Arredonda-se **uma vez**, na saída, com a regra fixada em `D-{{nnn}}` (modo e casas). Nunca `round()` em intermediário.
- Escala explícita: `9,94%` é `0.0994` ou `9.94`? Registre na ficha. Erro de 100x mora aí.
- Divisão por zero e `NULL`: comportamento escrito na ficha; nunca preenchido com zero em silêncio.
- Soma de partes que devem fechar 100%: a parte residual vem dos componentes sem arredondar.
- Leitura: numérico entra como texto e vira tipo exato por conversão explícita; confira `dtypes` depois de ler. Excel: valor armazenado, não o exibido.
- Divergência de último dígito: skill `calculos-python`.

## 4. Fontes, determinismo e saída

- Consulta com `ORDER BY` de desempate total. Sem `LIMIT`, `APPROX_*` ou `SEARCH` em consulta de indicador.
- Fuso explícito: `America/Sao_Paulo`.
- Escrita idempotente: rodar duas vezes o mesmo período dá o mesmo resultado, sem duplicar linha.
- Nenhuma escrita em produção por comando avulso. Produção é feita por rotina versionada, e a paridade só lê.
- Teto de custo em fonte paga (BigQuery): dry-run antes de rodar e limite de bytes no cliente.
- Resultados vão para `output/`. Esta pasta não é versionada.

## 5. Dado e sigilo

- Nada de dado real em ficha, log, fixture, commit ou prompt. Evidência é agregado: linhas, soma, mínimo, máximo, nulos por coluna numérica e contagem de chaves.
- Teste unitário usa dado sintético. A paridade roda no ambiente de dados e grava só agregados na ficha.
- Credencial vem de variável de ambiente ou cofre. Nunca no código nem na ficha.

## 6. Legado é oráculo

- O legado é só leitura: não edite, não apague, não "arrume".
- Saída de referência por período: gerada rodando o legado, guardada fora do repositório; na ficha ficam só agregados e o hash do arquivo.
- Paridade: linhas, chaves nos dois sentidos, soma/mínimo/máximo/nulos por coluna numérica, diferença linha a linha. Tolerância **zero**, salvo `D-nnn`.
- Diferença: compare etapa a etapa (`calculos-python`). Duas tentativas sem achar a causa: `debug-ledger`.
- Aposentar o legado só por `D-nnn`, depois de rodar em sombra.

## 7. Erros: campo `Classe`

Cada entrada de `.rules/erros.md` tem a linha `- Classe: <classe>`, uma destas: `arredondamento` · `tipo` · `nulo` · `ordem` · `data-fuso` · `filtro` · `fonte` · `encoding-locale` · `desempenho` · `ambiente`.

- A mesma classe em dois indicadores: promova a lição para a seção 8 e, se for ampla, para "Não fazer" do `AGENTS.md`. A entrada em `erros.md` passa a apontar para lá.
- Buscar antes de tocar: `grep -n "Classe: data-fuso" .rules/erros.md` mostra tudo que já quebrou naquela classe.

## 8. Armadilhas promovidas

Nenhuma ainda. Cada linha nova: data · classe · regra · E-nnn de origem.

## 9. Pré-verificação das fontes e `log.md`

Antes de **toda** execução de indicador (inclusive atípica e de paridade), para cada tabela de consulta, nesta ordem. Como medir em cada motor: skill `monit-rnf`, `references/verificacao-fontes.md`.

1. **Acesso**: a identidade de execução lê a tabela? Sem acesso, ou acesso perdido: impedimento `acesso`.
2. **Colunas**: toda coluna usada existe? Se sumiu, procure correlata (mesmo tipo e nome equivalente). Sem correlata: impedimento `coluna-renomeada`. Com correlata: pergunte ao usuário e só use depois de confirmar e registrar o alias na ficha. Sem usuário no chat, é impedimento.
3. **Atualização recente**: última atualização da tabela (ou a maior data do dado, se a ficha declarar a coluna) dentro da defasagem máxima da ficha. Acima do limite: impedimento `desatualizada`. Limite não declarado: pergunte; não assuma, e relate "não verificado".
4. **Hash**: nas colunas importantes da ficha, no período de referência, valor com formato de hash (hexadecimal de 32, 40 ou 64 caracteres) ou valor mascarado constante onde a ficha diz que o dado é claro. A revogação de acesso é dinâmica: a coluna pode virar hash a partir de certo período. Achou: impedimento `hash`, com o primeiro mês afetado.

Impedimento: o indicador que depende da tabela **não executa**; os outros seguem. Só o usuário libera um indicador bloqueado, no chat, e o log registra a liberação.

`log.md`:

- Só existe se algum impedimento ocorreu no mês da execução. Nenhum impedimento: não crie o arquivo e não escreva "tudo ok".
- Caminho: `output/log.md`, não versionado. Uma seção por mês de execução (`## AAAA-MM`). Mês novo acrescenta seção; nada anterior é apagado.
- Uma linha por tabela e tipo. Repetição no mesmo mês atualiza a última verificação. Problema que sumiu ganha `resolvido em <data>`; a linha não é apagada.
- Evidência por tipo: `acesso` = uma linha da mensagem de erro e a identidade de execução; `coluna-renomeada` = coluna ausente e candidatas (ou "nenhuma"); `desatualizada` = última atualização, limite da ficha e data de execução; `hash` = coluna, percentual de valores com formato de hash e primeiro mês afetado.
- Nunca: valor de linha, amostra de dado, credencial.

```markdown
## 2026-12

| tabela | tipo | indicadores afetados | evidência | ação necessária | detectado → última verificação | situação |
|---|---|---|---|---|---|---|
| projeto.dataset.tabela | acesso | IND_001, IND_004 | Access Denied ...; identidade: conta-x | solicitar acesso de leitura | 2026-12-03 → 2026-12-03 | aberto |
```
