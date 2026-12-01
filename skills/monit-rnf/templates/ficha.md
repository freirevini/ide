<!-- Template: vira <pasta dos indicadores>/<id>/FICHA.md. Campo desconhecido fica "a confirmar"; nunca invente fórmula, fonte ou janela. Apague este comentário. -->

# {{ID}} · {{nome do indicador}}

estado: {{nao-iniciado | em-migracao | portado | paridade-ok | sombra | aposentado}}
janela: {{padrao | custom: <nome> - <descrição>}}
dono: {{área}} · periodicidade: {{...}} · criticidade: {{...}}
legado: {{SAS | KNIME | Python | SQL | Excel | outro}} · destino: {{Python | Databricks | outro}}

## Regra de negócio

<!-- fórmula em português e pseudocódigo; filtros e exclusões -->
a confirmar

## Fontes e data-base

<!-- como `@data_inicio` e `@data_fim` entram. Uma linha por tabela. A pré-verificação (.rules/monitoramento.md §9) lê esta tabela; campo vazio = "não verificado", nunca presumido -->

| tabela | como medir a atualização | defasagem máxima | colunas usadas | colunas importantes (checar hash) | aliases confirmados |
|---|---|---|---|---|---|
| a confirmar | | | | | |

## Saída

<!-- destino em output/ ou tabela, schema, chave, modo de escrita, limites e semáforo -->
a confirmar

## Política numérica

<!-- tipos, escala (0.0994 ou 9.94), arredondamento (modo e casas, só na saída), divisão por zero, NULL; D-nnn -->
a confirmar

## Legado

<!-- onde está, como rodar (só leitura), onde fica a saída de referência (fora do repositório) -->
a confirmar

## Paridade

| período de referência | linhas | chaves | soma/mín/máx/nulos | resultado | commit |
|---|---|---|---|---|---|

<!-- só agregados, nunca os dados. paridade-ok exige as linhas aprovadas definidas em .rules/monitoramento.md §1 -->

## Execuções atípicas

| data | período | quem pediu | arquivo de resultado | código |
|---|---|---|---|---|

<!-- uma linha por execução; código sempre "inalterado" -->

## A confirmar

- 

## Ligações

E-nnn · D-nnn · `.doc/<task>.md`
