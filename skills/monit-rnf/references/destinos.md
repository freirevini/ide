# Targets - where the window plugs in and what each one needs

Pick the target in Phase 2 and record it in `D-001`. The rule in `references/data-referencia.md` is the same for all of them; only how the dates arrive changes.

## Python (conventional)

- Version: read `python --version`; set `requires-python` and the ruff `target-version` to it. Write only syntax that version runs.
- Windows needs the time-zone database: dependency `tzdata; sys_platform == 'win32'` (already in the `pyproject.toml` block). Without it `ZoneInfo("America/Sao_Paulo")` fails.
- Window: each indicator job calls `adicionar_argumentos(parser)` and `janela_dos_argumentos(args)` from `data_referencia.py`, so `--data-execucao` and `--periodo` work everywhere the same way. Job with its own parser: add to it; do not create a second parser.
- SQL: dates reach queries as parameters (`@data_inicio`, `@data_fim`), never as text pasted into the statement, never `CURRENT_DATE()`.
- Numbers: `Decimal` for money, percentages and rates; `float` only for statistics that are never reconciled. Read numerics as `Decimal` and check `dtypes` after every read. Round only at the output (`calculos-python`).
- Excel in: read the stored value (`data_only=True`), not the displayed one. Excel out: values, not formulas.
- Tests: `python -m pytest -q`. Marker `paridade` for the tests that need the legacy reference; the quick suite excludes it: `python -m pytest -q -m "not paridade"`.
- Windows PowerShell: quote arguments with spaces in double quotes; call tools as `python -m <tool>` so the right interpreter runs.
- Outputs go to `output/`.

## Databricks (PySpark notebook)

- Logic lives in modules under `src/`, as functions that take and return DataFrames. Notebooks only read widgets, call the functions and write. This is what `pyspark-testing` and `databricks-local-loop` expect.
- Window: notebook widgets feed the same function.

  ```python
  dbutils.widgets.text("data_execucao", "")
  dbutils.widgets.text("periodo", "")  # AAAA-MM-DD:AAAA-MM-DD, atypical only
  ```

  Build `argparse.Namespace`-like input or call `janela_referencia(data_execucao, regra, periodo)` directly, parsing the two widgets with `date.fromisoformat`. Empty widget means `None`. Both filled: fail, as in the module.
- Names: Unity Catalog three-level names. Ask the user for the catalog and schema mapping; never guess a catalog.
- Numbers: `DecimalType(p, s)` explicit; never `inferSchema=True`, never `.cast("double")` on money or rates, no Python UDF returning `float` on a decimal column. Load rules: `numeric-ingestion`.
- Do not do math after `toPandas()`; `DECIMAL` mixed with `double` becomes `double`.
- Tests: `pyspark-testing`; reconciliation against the legacy reference: tests marked `workspace`, or a validation notebook the user runs.
- Outputs follow the project convention; a file output goes to `output/` as in Python. A table output keeps its schema; an atypical result never goes to the standard table (see the atypical run).

## Other target

Ask four things: language and version, how a job is scheduled and started, where outputs go, how tests run. Record them in `D-001`. Follow the nearest of the two sections above for the window (parameters, never the clock), numbers (exact types, round at output) and layout (logic in modules, entry points thin).
