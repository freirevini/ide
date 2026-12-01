# Source check before each run - how to measure, per engine

The rule is `.rules/monitoramento.md` section 9. This file holds the measuring part. The check runs before every execution of an indicator (standard, atypical, parity). Order: access, columns, freshness, hash. Access first: without it nothing else can be read.

Source of the inputs: the table in the card's "Fontes e data-base" (`FICHA.md`): freshness measure, maximum lag, columns used, important columns, confirmed aliases. A blank cell means "not checked": say so in the report; never assume a limit or a column list.

These are check queries, separate from the indicator query. They have their own rules: metadata first, a partition filter on any data read, a dry run and a bytes cap on paid engines, no data values in the output.

## BigQuery

Pass `--project_id` on every command. Skill `bigquery-basics` covers `bq`.

| Check | How |
|---|---|
| Access | `bq query --use_legacy_sql=false --dry_run 'SELECT 1 FROM <table> WHERE FALSE'`. A table the identity cannot read fails with `accessDenied` (403). `bq show <table>` failing is a metadata denial; passing while the dry run fails is a data denial. Confirm this once on a real table and record which one the error means |
| Columns | `bq show --schema --format=prettyjson <table>`: names and types |
| Freshness | `bq show --format=prettyjson <table>`, field `lastModifiedTime` (epoch milliseconds). Partitioned and the window is one partition: `INFORMATION_SCHEMA.PARTITIONS`, `last_modified_time`. A view or external table has no useful time: use the largest value of the date column the card names, or the base tables |
| Hash | the query below |

```sql
SELECT
  DATE_TRUNC(<date_col>, MONTH) AS mes,
  COUNTIF(REGEXP_CONTAINS(CAST(<col> AS STRING),
    r'^([0-9a-fA-F]{32}|[0-9a-fA-F]{40}|[0-9a-fA-F]{64})$')) / COUNT(*) AS parte_hash,
  COUNT(DISTINCT <col>) AS distintos
FROM <table>
WHERE <date_col> BETWEEN @inicio_historico AND @data_fim
GROUP BY mes
ORDER BY mes
```

## Databricks (Spark SQL)

| Check | How |
|---|---|
| Access | `SELECT 1 FROM <t> WHERE 1 = 0`. Errors `PERMISSION_DENIED` or `INSUFFICIENT_PERMISSIONS`. Unity Catalog also needs `USE CATALOG` and `USE SCHEMA`: record the securable the error names |
| Columns | `DESCRIBE TABLE <t>` or `spark.table("<t>").columns` plus dtypes |
| Freshness | `DESCRIBE HISTORY <t>`: take the latest `WRITE`, `MERGE`, `UPDATE`, `DELETE` or `STREAMING UPDATE`. `OPTIMIZE` and `VACUUM` move `lastModified` without new data; do not count them. A view: base tables or the card's date column |
| Hash | the query below |

```sql
SELECT
  date_trunc('MONTH', <date_col>) AS mes,
  avg(CASE WHEN CAST(<col> AS STRING)
    RLIKE '^([0-9a-fA-F]{32}|[0-9a-fA-F]{40}|[0-9a-fA-F]{64})$' THEN 1 ELSE 0 END) AS parte_hash,
  count(DISTINCT <col>) AS distintos
FROM <t>
WHERE <date_col> BETWEEN :inicio_historico AND :data_fim
GROUP BY 1
ORDER BY 1
```

## Other engines

Ask the user for three statements and record them in the card: how to read the schema, how to read the last update, a read probe with no rows. Some engines give the same error for "no privilege" and "does not exist" (Oracle `ORA-00942`): log it as `acesso` and write "indistinguishable from a missing table" in the evidence.

## Reading the results

| Type | It is an impediment when |
|---|---|
| `acesso` | the probe or the schema read fails with a permission error. Other errors (timeout, network, quota) are not this type: report them as failures, not as revoked access |
| `coluna-renomeada` | a used column is absent and no correlate exists. A correlate is one candidate with an equivalent name (case, accents, `_`, `-`, common prefix such as `dt_` or `vl_` ignored) or a very similar one, **and** the same type. Two candidates or more: ambiguous, ask. One candidate: ask, use only after the user confirms and the alias goes in the card |
| `desatualizada` | measured last update is older than the card's maximum lag at the execution date |
| `hash` | in the history window, a column the card marks as important has `parte_hash` above zero where the card says it is in clear, or `distintos = 1` over many rows (a constant mask). The first month with `parte_hash > 0` is the first affected month. History window: the reference window plus the 6 months before it |

A column that legitimately holds hexadecimal keys must not be listed as important for the hash check; say so in the card.

## What happens

- The indicator that depends on the failing table does not run. The others continue. The run ends reporting which were blocked.
- Write or update `output/log.md` as described in `.rules/monitoramento.md` section 9. No impediment: no file.
- A blocked indicator is released only by the user in the chat. Add the release to the log row: who, when.
- A check that could not be done (blank card cell, engine without a documented probe) goes in the report as "not checked", never as passed.
