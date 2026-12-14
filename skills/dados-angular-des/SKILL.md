---
name: dados-angular-des
description: Prepares the data snapshot and deploy pipeline of an Angular + BFF app for DES/UAT. Builds an immutable Parquet snapshot plus manifest.json in GCS from BigQuery tables and Excel/CSV files, published by writing LATEST last; adds a quality gate, checksum reconciliation in the BFF, DuckDB aggregated views served as JSON per view with snapshot_id, a YAML metrics dictionary feeding Gemini agent tools (mode ANY with allowed_function_names in guided steps), a golden set, per-snapshot cache and Deep Chat streaming. Use when the user says "dados-angular-des", "snapshot de dados", "deploy DES", "deploy UAT", "publicar snapshot", "preparar dados para o Angular", "manifest.json", "LATEST", "DuckDB no BFF", "dicionário de métricas", "ferramentas do agente", "batimento", "golden dataset", "planilha para o snapshot" or "data snapshot deploy". Do not use for Gemini model settings (vertex-agent-config), BigQuery tuning alone (bigquery-optimization), Angular component work (angular-developer) or production release (release).
metadata:
  version: 1.0.0
  compatibility: "Agent Skills format (name + description frontmatter, markdown only). Works in Cursor and Antigravity; no tool-specific instructions."
---

# dados-angular-des - data snapshot and deploy for DES/UAT

An Angular screen and a Gemini agent read the same numbers. If they read live tables, they drift: tables move mid-query, CSV rounds money, the frontend gets raw rows, and the agent writes its own SQL. This skill makes one immutable, verified snapshot the only thing both read, and makes every number traceable to `snapshot_id`.

**Governs**: snapshot layout and publication, `manifest.json`, quality gate, load-time reconciliation, the BFF data layer (DuckDB, JSON per view, cache), the metrics dictionary and what is derived from it, the agent tool catalog, the golden set, chat streaming status.

**Does not touch**: the project's architecture, folder layout, language of the BFF, CI tool, or file sizes. The skill adapts its artifacts to the project; paths below are defaults for a project that has none.

## Non-negotiable rules

1. Project rules win over this skill's defaults. A real conflict (a rule forbids, or demands the opposite of, something here): stop before writing any file, quote both sides, ask which one applies, record the answer as a decision in the project's decision log.
2. The Angular app never receives raw table rows. Every BFF endpoint reads an aggregated view table; there is no generic query endpoint and no "export all" endpoint.
3. The LLM never writes SQL. Agent tools run SQL templated from the metrics dictionary, with every parameter checked against the dictionary before execution.
4. A snapshot is published only when the manifest exists, the quality gate passed, and the checksums were written. Otherwise `LATEST` keeps pointing to the last valid snapshot.
5. A snapshot folder is never edited, overwritten or deleted after it is written. A fix is a new snapshot.
6. Commands enter docs or scripts only after they ran on this machine or in the target environment. A step that could not run is reported as "not run", never as "ok".

## Inputs

Discover first; ask only what the repository does not answer, in one round.

| Input | Where to find it | If not found |
|---|---|---|
| Project rules | `AGENTS.md`, `.rules/`, `.cursor/rules/`, `.agent/rules/`, `.agents/rules/`, `GEMINI.md`, `CONTRIBUTING.md` | none: use this skill's defaults |
| Frontend, BFF, backend | `angular.json`, `package.json`, BFF folder (`bff/`, `server/`, `api/`), `pyproject.toml`, `Dockerfile` | ask |
| Output tables and files consumed | BFF queries, services calling BigQuery, dataform/dbt models, SQL files, `.xlsx` / `.csv` read by the BFF or loaded by hand | ask the user to confirm the list |
| Sources | BigQuery client code; Excel/CSV files and where they arrive | ask |
| Target environment | user | ask: `DES` or `UAT`, no default |
| Bucket and service account per environment | env files, Terraform, deploy config | ask; never invent a bucket name |
| Existing chat | `deep-chat` in `package.json` | Deep Chat assumed only if the user confirms |

## Workflow

### Step 1 - Map the repository and the rules

Read every rules file found, whole. List the frontend, BFF and backend entry points, how the BFF reads data today, how it is deployed (container image, Cloud Run, other), and where configuration per environment lives. Check each rule against the six non-negotiable rules above; on conflict, apply rule 1 now.

### Step 2 - Identify the output tables

Trace from the Angular services to the BFF endpoints to the tables they read. Present the list as a table (table, used by which screen or tool, key columns, money/decimal columns) and ask the user to confirm or correct it. Do not start step 4 with an unconfirmed list.

For each table, record the column types. `FLOAT64` holding money is a finding: report it and propose `NUMERIC` at the source; do not cast silently in the export. For Excel and CSV files, record sheet, header row, encoding, separators and the type of each column; nothing is inferred later.

### Step 3 - Agree on environment and local layout

Ask, in one message:

- Target: `DES` or `UAT`.
- UAT source: re-extract in UAT, or promote the exact snapshot already validated in DES (copy the folder, same `snapshot_id`). Promotion is the default recommendation, because UAT then tests the data DES approved.
- Where the snapshot lands in the container: downloaded at start to local disk, or a mounted volume. Network reads per request are not an option.
- Snapshot id time zone: UTC by default, unless a project rule fixes another.

Record the answers as decisions. Never write to the other environment's bucket.

### Step 4 - Build the artifacts

Adapt names and places to the project. Each artifact has its contract in a section below; read that section before writing the artifact.

| Artifact | Section | Default location |
|---|---|---|
| Extraction job (consistent instant, Parquet, manifest, gate, `LATEST`) | Snapshot | `pipeline/snapshot/` |
| Quality gate and load-time reconciliation | Quality gate and reconciliation | `pipeline/snapshot/gate`, BFF loader |
| BFF data layer: DuckDB, JSON per view, cache per snapshot | BFF data layer | BFF `data/` module |
| Metrics dictionary and derived artifacts | Metrics dictionary and agent | `metrics/metrics.yaml` |
| Agent tools, function calling, golden set | Metrics dictionary and agent | BFF `agent/`, `tests/golden/` |
| Chat streaming with step status | BFF data layer | Angular chat component + BFF SSE endpoint |
| Deploy order, configuration per environment, readiness, rollback | Deploy and operation | CI/CD files and deploy config of the project |

Order matters: dictionary first (tools, views and labels derive from it), then extraction, gate, BFF loader, views, tools, golden set, streaming, deploy.

### Step 5 - Verify and report

Run what can run locally: unit tests of the gate and of checksum recomputation, a load of a sample snapshot into DuckDB, a dry run of the export SQL (`bq query --dry_run`), the derivation check of the dictionary, and the golden set against the sample snapshot. Then report:

```
Ambiente: DES | UAT          Snapshot de teste: <snapshot_id ou "nenhum">
Arquivos criados:  <path> - <propósito>
Arquivos alterados: <path> - <o que mudou>
Decisões registradas: <id> <resumo>
Verificado: <comando> -> <resultado>
Não verificado: <passo> - <motivo> - <como o usuário valida>
Próximos passos para validar o pipeline:
1. <comando>
```

## Snapshot: extraction, layout, manifest, publication

### Layout in the bucket

```
gs://<bucket-do-ambiente>/snapshots/
├── 2026-12-14T0600/            # immutable; id = cutoff in UTC (or the project's zone, by decision)
│   ├── <tabela_a>/part-*.parquet
│   ├── <tabela_b>/part-*.parquet
│   ├── <arquivo_c>/part-0.parquet  # from an Excel or CSV source, typed by the job
│   ├── <visao_x>/part-*.parquet   # aggregated view tables, same folder rules
│   ├── origem/<arquivo_c>.xlsx    # copy of the pinned source file
│   └── manifest.json            # written after the files and after the gate
└── LATEST                       # one line: the snapshot_id in force; written last
```

- One folder per snapshot. Before writing, the job checks the prefix is empty (`gcloud storage ls gs://.../snapshots/<id>/`); not empty: abort. Never reuse an id.
- Each environment has its own bucket or prefix and its own service account. The job takes the environment as a required argument and refuses to run without it.

### Consistent instant

All sources of one snapshot are read at the same instant: BigQuery tables at one cutoff, files at one pinned version each.

### BigQuery tables

Capture the cutoff once, then reuse it in every statement.

```sql
-- 1. capture once (store the value in the job, then in the manifest)
SELECT CURRENT_TIMESTAMP() AS corte;

-- 2. one EXPORT per table, all with the same literal
EXPORT DATA OPTIONS (
  uri = 'gs://<bucket>/snapshots/<id>/<tabela>/part-*.parquet',
  format = 'PARQUET',
  overwrite = false
) AS
SELECT * FROM `<projeto>.<dataset>.<tabela>`
FOR SYSTEM_TIME AS OF TIMESTAMP '<corte>';
```

- The URI needs exactly one `*`; the number of files is decided by BigQuery. List them after export (`gcloud storage ls`) to fill the manifest; never assume names.
- The cutoff must be inside the table's time travel window (2 to 7 days, dataset setting) and after the table's creation. A table recreated with `CREATE OR REPLACE` after the cutoff has no history before its recreation: the export fails; report it, do not fall back to "now".
- Views and external tables may not accept `FOR SYSTEM_TIME AS OF`. Validate every statement with `bq query --dry_run --use_legacy_sql=false`. Rejected: query the base tables with the same cutoff, or ask the user to materialize; never export that table without the cutoff.
- Aggregated view tables are computed in the same run, from the same cutoff, and exported the same way.

### Excel and CSV sources

Files have no time travel and no declared types. The job pins the exact file version and declares the types itself.

- Where the files come from (a GCS input folder, a shared drive, the repository) is asked in step 3. Files arriving by email or a personal folder are copied to an input folder first; the job never reads from a personal path.
- One entry per file in a source config (for example `pipeline/snapshot/fontes.yaml`): path, sheet (Excel), header row, encoding, delimiter, decimal and thousands separators, date format, and each column with its target type (`DECIMAL(18,2)`, `DATE`, `VARCHAR`). The job never infers types.
- Pin the version: record `sha256` and, in GCS, the object `generation`; read by generation (`gs://<bucket>/entradas/<arquivo>#<generation>`) so a file replaced during the run cannot mix versions. Copy the original file into the snapshot folder under `origem/`; the snapshot then reproduces itself without the input folder.
- A file changed after the cutoff belongs to the next snapshot. The cutoff of a file is its pinned generation, recorded in the manifest next to the BigQuery cutoff.

**CSV**: read every column as text, then convert each one explicitly; a value that does not convert is an error listed by line, never a silent null and never a dropped row.

```sql
SELECT * FROM read_csv('<arquivo>.csv',
    all_varchar = true, header = true,
    delim = ';', encoding = 'latin-1');   -- valores do fontes.yaml, não adivinhados
```

- Brazilian exports usually mean `;` delimiter, `,` decimal, `.` thousands, `dd/mm/aaaa` dates and Latin-1 / Windows-1252 encoding (or UTF-8 with BOM). Confirm on the file; never assume from the extension.
- Convert `"1.234,56"` by removing the thousands separator and swapping the decimal one, then to an exact decimal. A value with more decimals than the declared scale is an error, not a rounding.

**Excel (`.xlsx`)**: read the stored cell values, not the formatted text.

```sql
INSTALL excel; LOAD excel;
SELECT * FROM read_xlsx('<arquivo>.xlsx', sheet = '<aba>', header = true);
```

- Excel stores numbers as binary doubles and shows them rounded to 15 significant digits. Convert each number through its shortest representation (`Decimal(repr(valor))` in Python), then to the declared scale with the rounding mode recorded as a decision (`ROUND_HALF_UP` matches what the user sees in Excel); casting the double straight to decimal turns `2.675` into `2.67`.
- Formula cells hold the value cached at the last save. A file saved by a tool that does not compute formulas has empty caches: the cell reads as null, and the gate's null rule must catch it. Never recompute formulas in the job.
- Dates may arrive as serial numbers (days since 1899-12-30). Convert with that base, and only in columns declared `DATE`.
- Merged cells, totals rows, notes below the table and hidden sheets are excluded by the declared range and header row; a total row read as data doubles the sums, so the gate's checksum against the file's own total row, when it exists, is a required check.

After conversion, the job writes Parquet with the declared types to `snapshots/<id>/<nome>/part-0.parquet` and computes the checksums from the converted values, in the same run.

### Types

- Money and rates: `NUMERIC` at the BigQuery source, `DECIMAL` declared in `fontes.yaml` for files. A `FLOAT64` money column is reported in step 2; do not hide it with a cast in the export.
- `BIGNUMERIC` or `DECIMAL` with precision above 38: DuckDB does not keep it as decimal. Stop and ask: cast to `NUMERIC` in the export if the values fit, or keep and document the loss.
- After the first export, read the schema back with DuckDB and store it in the manifest:

```sql
DESCRIBE SELECT * FROM read_parquet('<pasta-local>/<tabela>/*.parquet');
```

### Checksums (written during the job)

For each BigQuery table, in the same query that uses the cutoff; for each file, from the converted values in the same run:

| Field | Definition |
|---|---|
| `linhas` | `COUNT(*)` |
| `somas` | `SUM(col)` for each control column (money, quantities), exact type, serialized as a decimal string |
| `chaves_distintas` | `COUNT(DISTINCT <chave>)` for the business key, when it exists |
| `min_max` | `MIN` / `MAX` of the reference date column |

Use only aggregates DuckDB can recompute with the same result. A fingerprint function of one engine (`FARM_FINGERPRINT`) cannot be checked by the BFF; do not use it as the reconciliation key.

String formats differ across engines (`123.45` vs `123.450000000`). Compare by parsing both sides as exact decimals (`Decimal` in Python, `BigDecimal` in Java, a decimal library in Node), never as floats and never as raw strings.

### manifest.json

```json
{
  "snapshot_id": "2026-12-14T0600",
  "ambiente": "DES",
  "corte": "2026-12-14T06:00:00Z",
  "data_referencia": "2026-11-30",
  "origem": {
    "bigquery": {"projeto": "<projeto>", "corte": "2026-12-14T06:00:00Z"},
    "arquivos": [{"nome": "<arquivo_c>.xlsx", "aba": "<aba>", "sha256": "<hash>", "generation": "<geracao>", "copia": "origem/<arquivo_c>.xlsx"}]
  },
  "versao_schema": "3",
  "tabelas": {
    "<tabela_a>": {
      "arquivos": [{"caminho": "<tabela_a>/part-000000000000.parquet", "crc32c": "<valor>"}],
      "schema": [{"coluna": "valor_liquido", "tipo": "DECIMAL(38,9)"}],
      "linhas": 120345,
      "somas": {"valor_liquido": "98765432.120000000"},
      "chaves_distintas": {"id_contrato": 120345},
      "min_max": {"data_ref": ["2026-11-01", "2026-11-30"]}
    }
  },
  "qualidade": {
    "status": "aprovado",
    "verificacoes": [{"tabela": "<tabela_a>", "regra": "variacao_volume", "valor": "1.8%", "limite": "20%", "ok": true}]
  },
  "gerado_por": {"job": "<nome>", "commit": "<sha>", "em": "2026-12-14T06:07:12Z"}
}
```

- `versao_schema` changes whenever a column is added, removed or changes type. The BFF declares which versions it accepts and refuses the others.
- `data_referencia` is the business date the numbers describe; `corte` is the technical instant of extraction. Both go to the frontend.
- No data values other than aggregates. No credentials, no personal data.

### Publication order

1. Check the destination prefix is empty.
2. Export every table and view table with the same cutoff.
3. List files and their `crc32c` (`gcloud storage ls -L` or the client library).
4. Run the quality gate (section "Quality gate and reconciliation").
5. Write `manifest.json` with the gate result (approved or failed). A failed snapshot keeps its folder and manifest for diagnosis; it is never published.
6. Approved only: read the current `LATEST` and its generation, then write the new id with a precondition so a concurrent job cannot interleave:

```bash
gcloud storage cp LATEST gs://<bucket>/snapshots/LATEST --if-generation-match=<geracao-lida>
# first publication ever: --if-generation-match=0 (object must not exist)
```

Any failure before step 6 leaves `LATEST` untouched; the job exits non-zero and says which step failed.

### Promotion DES to UAT

When the decision is "promote": copy the folder as is (`gcloud storage cp -r gs://<des>/snapshots/<id> gs://<uat>/snapshots/<id>`), compare every file's `crc32c` with the manifest, run the BFF load-time reconciliation against the UAT copy, and only then write UAT's `LATEST` with the same precondition. No re-export and no edit to the manifest: its `ambiente` field stays `DES` as the origin record, and the promotion is logged in the project's decision log.

## Quality gate and reconciliation

Two checks, two owners. The job checks the data before publishing; the BFF checks what it actually loaded. Neither trusts the other.

### Pre-publish gate (job)

Runs on the exported files, not on the source tables, so it checks what will be served. Load the candidate folder into a temporary DuckDB database and run:

| Rule | Check | Fails when |
|---|---|---|
| Schema | columns and types per table vs the expected schema of `versao_schema` | a column missing, extra, or with another type |
| Nulls | null count on key and control columns | above the table's limit (default 0 for keys) |
| Ranges | min/max per control column, dates inside the reference period | outside the declared range |
| Volume | rows vs the last approved snapshot (read through `LATEST`) | variation above the table's limit |
| Checksums | sums, distinct keys and row counts recomputed from the files vs the values captured at the source | any difference (exact decimal comparison) |
| Files | rows in the source file (inside the declared range) vs rows in Parquet; conversion errors; file total row vs computed sum, when the file has one | any difference or any conversion error |
| Views | each aggregated view table total vs the same total from its base table | any difference beyond the view's declared rounding |

- Limits live in one config file per table (for example `pipeline/snapshot/qualidade.yaml`). No limit given by the user: propose one from the last snapshots, show it, and record the accepted value as a decision. Never invent a silent default.
- First snapshot ever: the volume rule has no base; record `sem_base` and pass that rule only.
- Every check result, passed or not, goes to `manifest.json` under `qualidade.verificacoes` with the measured value and the limit.
- Any failure: `qualidade.status = "reprovado"`, `LATEST` untouched, exit code non-zero, a one-line summary per failed rule in the job log.

### Load-time reconciliation (BFF)

Runs every time the BFF loads a snapshot: at start, and when it detects a new `LATEST`.

1. Read `LATEST`, then the manifest of that id.
2. Refuse when `qualidade.status` is not `aprovado`, or `versao_schema` is not in the accepted list.
3. Download every file listed; compare `crc32c`. Missing or different file: refuse.
4. Load into a new DuckDB database file (section "BFF data layer").
5. Recompute, per table, the manifest's `linhas`, `somas`, `chaves_distintas`, `min_max`. Compare as exact decimals.
6. All equal: swap to the new database. Any difference: refuse.

Sketch in Python (adapt to the BFF's language; the rule is the same: recompute from what was loaded, compare as exact decimals):

```python
from decimal import Decimal

def divergencias(con, tabela: str, esperado: dict) -> list[str]:
    erros = []
    linhas = con.execute(f'SELECT COUNT(*) FROM "{tabela}"').fetchone()[0]
    if linhas != esperado["linhas"]:
        erros.append(f"{tabela}.linhas: manifest={esperado['linhas']} carregado={linhas}")
    for col, valor in esperado["somas"].items():
        soma = con.execute(f'SELECT SUM("{col}") FROM "{tabela}"').fetchone()[0]  # DECIMAL -> Decimal
        if Decimal(str(soma)) != Decimal(valor):
            erros.append(f"{tabela}.{col}: manifest={valor} carregado={soma}")
    for col, valor in esperado.get("chaves_distintas", {}).items():
        n = con.execute(f'SELECT COUNT(DISTINCT "{col}") FROM "{tabela}"').fetchone()[0]
        if n != valor:
            erros.append(f"{tabela}.{col} distintos: manifest={valor} carregado={n}")
    return erros  # vazio = aprovado; qualquer item = recusar o snapshot inteiro
```

Table and column names in this check come from the manifest, which the BFF already validated against the accepted `versao_schema`; never from a request.

On refusal:

- If a previous snapshot is loaded, keep serving it, log the reason with both values, and expose the refusal in the health endpoint (`snapshot_atual`, `snapshot_recusado`, `motivo`).
- If none is loaded (cold start), the data endpoints answer `503` with a clear message; never serve a partial load.
- Never "fix" the snapshot in the BFF. A fix is a new snapshot.

### Tests to write

- Gate: one test per rule with a synthetic table that passes and one that fails.
- Reconciliation: a sample snapshot that loads, one with a changed sum (refused), one with a missing file (refused), one with `reprovado` status (refused).
- Decimal comparison: `"123.45"` equals `"123.450000000"`; `"0.1" + "0.2"` sums to exactly `"0.3"`.

All with synthetic data generated in the test; no copy of real rows.

## BFF data layer, JSON per view, cache, streaming

### DuckDB in the BFF

- Snapshot files live on local disk of the container (downloaded at start or mounted, per the step 3 decision). Requests never read Parquet over the network.
- One DuckDB database file per snapshot (for example `/data/snapshot_<id>.duckdb`): `CREATE TABLE <t> AS SELECT * FROM read_parquet('<pasta>/<t>/*.parquet')` for each table and view table, then reconciliation, then open it read-only for serving.
- Swap: keep a reference to the current database; after a new one passes reconciliation, replace the reference in one assignment, let in-flight requests finish on the old one, then close it. The old file may be removed from local disk only after it is closed; the bucket copy is never touched.
- Concurrency: one connection per process, one cursor per request or thread (Python `con.cursor()`; in Node, one connection per worker). Never write to the serving database.
- Queries take parameters as bound values. Identifiers (column chosen for a breakdown) come only from the metrics dictionary's allowed list, never from request text.

### JSON per view

One endpoint per screen view (chart or table), reading only that view's aggregated table. No endpoint returns base table rows; no endpoint accepts SQL or column lists from the client.

```json
{
  "snapshot_id": "2026-12-14T0600",
  "data_referencia": "2026-11-30",
  "visao": "receita_por_mes",
  "colunas": [
    {"nome": "mes", "rotulo": "Mês", "tipo": "date"},
    {"nome": "valor", "rotulo": "Receita líquida", "tipo": "decimal", "unidade": "BRL", "escala": 2}
  ],
  "linhas": [{"mes": "2026-11-01", "valor": "1234567.89"}]
}
```

- `snapshot_id` and `data_referencia` are mandatory in every response; Angular shows the reference date next to each chart or table.
- Decimals travel as strings with `unidade` and `escala`. A JSON number becomes a 64-bit float in the browser and loses digits above about 15 significant figures; format for display only at the edge (Angular pipe). A project rule that says otherwise wins.
- Labels come from the metrics dictionary (derived file), not hard-coded in components.
- Response headers: `ETag` = `snapshot_id` + view + parameters; the response is immutable for that key, so long cache headers are safe.

### Cache per snapshot

- Key: `snapshot_id` + flow (or view) + normalized parameters. A new snapshot changes the key; no TTL and no manual invalidation needed.
- Warm-up: right after a successful swap, run the most used guided flows (list kept in config, ordered by use) and store their results, including the generated narrative text of guided flows. Warm-up failures are logged and do not block serving.
- Free questions always go live to Gemini; their tool results may still hit the cache.
- Storage: the project's existing cache (Redis, Memorystore, in-memory). In-memory only works with a single instance or sticky sessions; say so if the deploy scales out.

### Streaming in the chat (Deep Chat)

BFF: one SSE endpoint for the chat. Event types:

| Event | Payload | When |
|---|---|---|
| `status` | `{"etapa": "consultando_metrica", "texto": "Consultando receita líquida..."}` | before each step (cache hit, tool call, model call) |
| `texto` | `{"texto": "<pedaço>"}` | answer chunks as the model streams |
| `fim` | `{"snapshot_id": "...", "data_referencia": "..."}` | once, at the end |
| `erro` | `{"texto": "<mensagem para o usuário>"}` | on failure; details only in server logs |

Angular (standalone component: `schemas: [CUSTOM_ELEMENTS_SCHEMA]`, `import 'deep-chat';`): configure `connect` with `stream: true` and a `handler` that reads the SSE stream.

```ts
chat.connect = {
  stream: true,
  handler: (body, signals) => {
    const controller = new AbortController();
    signals.stopClicked.listener = () => controller.abort();
    // abrir o SSE com fetch-event-source ou equivalente, usando controller.signal
    // onopen ok  -> signals.onOpen()
    // status     -> signals.onResponse({ role: 'status', text: ev.texto, overwrite: true })
    // texto      -> signals.onResponse({ text: ev.texto })
    // fim        -> rodapé com data de referência; signals.onClose()
    // erro       -> signals.onResponse({ error: ev.texto })
  },
};
```

- Status lines use `overwrite: true` so one status bubble updates in place instead of stacking. Check that behavior in the installed Deep Chat version with the chosen transport before relying on it; if it does not update in place, render status in a component outside the chat and keep only the answer in the bubble.
- The stop button must abort the request in the BFF too (the abort reaches the server and the model call is cancelled), or the user pays for tokens nobody reads.
- The final footer shows `data_referencia` and `snapshot_id`, so every answer is traceable.

## Metrics dictionary and agent

Model, `thinking_level` and other generation settings belong to `vertex-agent-config`. This section covers what the agent can ask and how its answers are checked.

### Dictionary (single source of truth)

One YAML file, versioned in the repository, reviewed like code.

```yaml
versao: 1
metricas:
  receita_liquida:
    rotulo: "Receita líquida"
    definicao: "Soma do valor líquido das vendas faturadas no período."
    unidade: BRL
    escala: 2
    dono: "time-financas"
    tabela: vendas
    sql: |
      SELECT {quebra} AS quebra, SUM(valor_liquido) AS valor
      FROM vendas
      WHERE data_ref BETWEEN $inicio AND $fim
      GROUP BY 1
      ORDER BY 1
    quebras:                     # nome aceito -> expressão SQL
      total: "'total'"
      mes: "date_trunc('month', data_ref)"
      produto: produto
    filtros:
      regiao: {coluna: regiao, valores: [N, NE, CO, SE, S]}
fluxos_guiados:
  resumo_mensal: {passos: [{ferramentas: [consultar_metrica]}, {ferramentas: [comparar_periodos]}]}
```

- `sql` is DuckDB SQL: it runs in the BFF over the snapshot, not in BigQuery. Test each metric on the sample snapshot.
- `{quebra}` and filter columns are replaced only by the expressions listed in the dictionary; values (`$inicio`, `$fim`, filter values) are bound parameters. No string formatting of values, ever.
- Adding a metric: add it here, regenerate, run the golden set. Nothing else is edited by hand.

### Derived artifacts (generated, never edited)

A generator script reads the YAML and writes:

| Output | Content |
|---|---|
| Tool declarations | `metrica` and `quebra` parameters as `enum` of the dictionary keys; filters as enums of their `valores` |
| System instructions section | one line per metric: key, label, definition, unit; the rule "answer only with tool results; never estimate" |
| BFF validation | a schema that rejects any metric, breakdown, filter or date outside the dictionary before SQL runs |
| UI labels | key to `rotulo` and unit, consumed by Angular |

Each generated file starts with a "gerado a partir de metrics.yaml, não editar" line. A check (test or CI step) regenerates into a temporary folder and fails when the committed output differs.

### Tool catalog (5 to 15)

Specialized, read-only, each returning `snapshot_id`, `data_referencia`, `unidade` and decimal strings.

| Tool | Parameters | Returns |
|---|---|---|
| `listar_metricas` | none | keys, labels, units |
| `explicar_metrica` | `metrica` | definition, owner, valid breakdowns and filters |
| `consultar_metrica` | `metrica, inicio, fim, quebra, filtros?` | rows of `quebra, valor` |
| `comparar_periodos` | `metrica, inicio_a, fim_a, inicio_b, fim_b, quebra` | both values, absolute and relative difference |
| `serie_temporal` | `metrica, inicio, fim, granularidade` | ordered series |
| `ranking` | `metrica, inicio, fim, quebra, n, ordem` | top or bottom n |

Add tools only when a recurring question cannot be answered by composing these; past 15, merge or cut. A tool error (invalid parameter, empty period) returns a structured error to the model, not an exception, so the model can correct the call.

### Function calling per step

- Guided flow step that must query: `tool_config.function_calling_config` with `mode = "ANY"` and `allowed_function_names` = the tools of that step from `fluxos_guiados`.
- Disable automatic function calling in the SDK for these calls (Python `google-genai`: `automatic_function_calling=AutomaticFunctionCallingConfig(disable=True)`; with plain Python callables as tools it otherwise executes them in a loop by itself). The BFF validates, executes, logs and caches each call.
- After the tool results are in, the next call to write the answer uses `mode = "AUTO"` (or `"NONE"`). `ANY` forces a function call on every turn; left on, the agent never answers.
- Free questions: `mode = "AUTO"` with the full catalog.
- Log per call: step, tool, parameters, `snapshot_id`, cache hit or miss, latency. No data rows in logs.

### Golden set (30 to 50 questions)

```yaml
- id: G001
  pergunta: "Qual foi a receita líquida total de novembro?"
  fluxo: livre                 # ou o nome do fluxo guiado
  ferramenta: consultar_metrica
  parametros: {metrica: receita_liquida, quebra: total, filtros: {}, inicio: "2026-11-01", fim: "2026-11-30"}
  valor_esperado: calculado    # executa o sql da métrica no snapshot sob teste
  tolerancia: "0"
  resposta_deve: [citar a unidade, citar a data de referência]
```

- Expected values are computed from the metric SQL on the snapshot under test, never copied as numbers; hard-coded numbers break on every new snapshot and hide real errors.
- Dates in questions are relative to `data_referencia` when the question is ("mês passado"); the runner resolves them from the manifest.
- Cover every metric at least once, every guided flow, and the refusals (metric that does not exist, period outside the snapshot, request for raw rows): the expected result is a refusal, not an answer.
- Scores: tool and parameters exact match, value match within tolerance, text checks. Guided flows must reach 100% on tool and parameters; the threshold for free questions is agreed with the user and recorded as a decision.
- Runs: on every new snapshot (against the candidate, before `LATEST`), every change of prompt, dictionary or model. Below threshold: report per question and block publication unless the user overrides; the override is a recorded decision.
- Cost and determinism: use record/replay for model calls in CI and a live run only on the triggers above (`llm-in-tests` has the seam and cache pattern).

## Deploy and operation

Two things deploy on different clocks: the code (BFF image, Angular build) and the data (snapshots). Neither waits for the other; the manifest's `versao_schema` is the contract between them.

### Pipeline order

| Change | Pipeline | Order |
|---|---|---|
| Code only | CI/CD of the project | tests, derivation check, golden set on recorded calls, build image, deploy to the target environment |
| Data only | snapshot job (scheduler of the project: Cloud Scheduler, Composer, Cloud Run jobs) | export, gate, manifest, golden on candidate, `LATEST` |
| New `versao_schema` | both | deploy the BFF that accepts the old and the new version first, then publish the first snapshot of the new version, then remove the old version from the accepted list in a later deploy |

A BFF that does not accept the new version refuses the snapshot and keeps serving the previous one; that is the expected safe failure, not a bug to bypass.

### Configuration per environment

One configuration per environment (`DES`, `UAT`), in the project's existing mechanism (env files, deploy variables, secret manager for anything sensitive):

| Key | Example |
|---|---|
| `AMBIENTE` | `DES` |
| `SNAPSHOT_BUCKET` | `gs://<bucket-des>` |
| `SNAPSHOT_PREFIX` | `snapshots/` |
| `VERSOES_SCHEMA_ACEITAS` | `3,4` |
| `SNAPSHOT_DIR_LOCAL` | `/data` |
| `INTERVALO_VERIFICACAO_LATEST` | `60s` |

The BFF fails to start if `AMBIENTE` is missing or does not match the bucket configured for it. Bucket names are never hard-coded in code.

### Container runtime

- Readiness: the BFF reports ready only after the first snapshot passed reconciliation. Liveness stays independent, so a refused snapshot does not trigger a restart loop.
- Disk: on Cloud Run the writable filesystem lives in memory and counts against the instance's memory limit. Size memory for the Parquet files plus the DuckDB file plus the process, for two snapshots at once during a swap; or mount a volume. Measure the sizes on the first real snapshot and record them.
- Cold start: download plus load plus reconciliation happens at every new instance. Measure it; if it exceeds the startup timeout, keep a minimum number of instances warm or shrink the snapshot to the aggregated tables the BFF actually serves.
- New snapshot detection: poll `LATEST` metadata (generation) at the configured interval, or subscribe to bucket notifications; load in the background, swap only after reconciliation. Never block requests while loading.
- Several instances may serve different snapshots for a few seconds after a publication. Every response carries `snapshot_id`, and a guided flow keeps the `snapshot_id` of its first step; if that snapshot is no longer loaded, the flow restarts on the current one and says so.

### Rollback

- Data: write the previous approved `snapshot_id` to `LATEST` with the same generation precondition. Instances pick it up on the next poll. The bad snapshot folder stays, for diagnosis.
- Code: the platform's revision rollback. Check the previous revision accepts the `versao_schema` of the current `LATEST` before rolling back.
- Record every rollback in the project's decision or incident log, with the reason.

## Safety

- Every write, move or delete stays inside the repository root (`git rev-parse --show-toplevel`) and, in the bucket, inside the agreed `snapshots/` prefix of the target environment.
- Never delete snapshot folders. Retention is out of scope unless the user asks; then list what would be removed and wait for confirmation.
- No service account keys, tokens or bucket credentials in files. Use Application Default Credentials or the platform's workload identity.
- No real data in tests, fixtures, golden answers or logs: use a synthetic sample snapshot; golden expectations are computed, not copied from production.

## Common Pitfalls

| Pitfall | Do instead |
|---|---|
| `CURRENT_TIMESTAMP()` inside each export query | Capture one cutoff timestamp once; pass it to every `FOR SYSTEM_TIME AS OF` |
| Checksum as `SUM` of a `FLOAT64` column, compared with `==` | Checksums on exact types, serialized as decimal strings, compared as exact decimals |
| BFF compares the manifest against itself | BFF recomputes from the Parquet files it loaded, then compares with the manifest |
| Money sent to Angular as JSON number | Decimal string plus unit and scale in the view contract, or the project's rule |
| `mode="ANY"` left on for the final answer turn | `ANY` only on steps that must query; the answer turn uses `AUTO` or `NONE` |
| SDK auto-executes tools in `ANY` mode | Disable automatic function calling; the BFF executes and logs each call |
| Golden answers hard-coded as numbers | Store question, expected tool and parameters; compute the expected value from the metric SQL on the snapshot under test |
| Cache keyed by question only | Key by `snapshot_id` + flow + parameters; a new snapshot invalidates by key |
| CSV or Excel read with type inference | All text, then explicit conversion per `fontes.yaml`; failures listed by line |
| Excel double cast straight to decimal | Shortest representation first, then the declared scale and rounding mode |
| Input file replaced during the run | Read by pinned generation; copy the original into `origem/` |
| `LATEST` overwritten with no precondition | Conditional write on the generation read at start |
| New column published before the BFF accepts it | Deploy the BFF accepting both schema versions first, then publish |
| BFF ready before the snapshot is loaded | Readiness waits for the first reconciled snapshot |
| Snapshot sized without measuring the container's in-memory disk | Measure Parquet + DuckDB sizes and size memory for two snapshots during the swap |
