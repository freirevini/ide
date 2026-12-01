# data-referencia - the reference period rule

One function owns the period of every indicator: `janela_referencia` in `comum/data_referencia.py` (code in `templates/codigo-base.md`). Indicators receive the window; none computes it.

## 1. Default rule

The reference period is the previous calendar month of the execution date.

| Execution date | Window |
|---|---|
| 2026-12-01 | 2026-11-01 to 2026-11-30 |
| 2026-12-31 | 2026-11-01 to 2026-11-30 |
| 2027-01-15 | 2026-12-01 to 2026-12-31 |
| 2028-03-10 | 2028-02-01 to 2028-02-29 |

- The end of the month comes from `calendar.monthrange`, never from a fixed table.
- "Execution date" is the clock date when the job runs, in `America/Sao_Paulo`. A scheduler that passes another date passes it as `--data-execucao` (or the widget); same function.
- The window is inclusive on both ends. A `TIMESTAMP` column is filtered with `>= inicio` and `< fim + 1 day`, never `<= fim`, which drops the last day.
- Tests inject the date. No test depends on today.

## 2. Custom rule

Only the user defines it. Never infer a window from the indicator name, history or frequency.

1. The user states the window ("last 3 closed months", "year to date", "quarter closed", ...).
2. Add a named strategy to `ESTRATEGIAS` in `data_referencia.py`: a function from execution date to `Janela`, stable name, a test with the edge cases (year boundary, leap day, short month).
3. The card says `janela: custom: <name> - <description>`.
4. Record the choice in a `D-nnn`.

The default stays as it is. A custom window never changes `padrao`.

## 3. Atypical run

The user asks for a period outside the rule ("run March again", "give me 2026-01-01 to 2026-02-15"). The main code stays untouched; the result is produced apart; the temporary material disappears.

Steps:

1. **Confirm** period (`AAAA-MM-DD:AAAA-MM-DD`) and indicator(s). Do not infer.
2. **Run id**: `AAAAMMDDTHHMMSS`. Scratch folder: `.tmp-atipica/<run-id>/`, git-ignored. Everything temporary lives only there.
3. **Baseline and manifest**: save the output of `git status --porcelain` (the tree may already have unrelated changes). Write `.tmp-atipica/<run-id>/MANIFESTO.txt` listing each temporary file the run will create, before creating it.
4. **Execute through the same code**, changing only the input: `--periodo` for a Python job, the `periodo` widget for a notebook. This needs no code change; that is why the parameter exists.
   - The job cannot take the period or needs different behavior: write a wrapper inside the scratch folder that imports the main code and calls or overrides it. Never edit a file of the main code. The main code cannot be reused without an edit: stop and tell the user.
5. **Result**: `output/atipica_<inicio>_<fim>_<run-id>.<ext>`, next to the conventional results. If that name exists, stop and ask. A conventional result is never overwritten. Project writes tables instead of files: ask the user once where the atypical table goes; never the standard table.
6. **Cleanup**: list the scratch folder content, compare with the manifest, remove the folder `.tmp-atipica/<run-id>/` and nothing else. Anything outside the manifest stays and goes into the report.
7. **Prove integrity**:
   - `git status --porcelain` equals the baseline saved in step 3 (results in `output/` and the scratch folder are git-ignored).
   - No tracked file of the main code changed since the baseline: `git diff --stat` shows nothing new.
   - `.tmp-atipica/<run-id>/` does not exist.
8. **Register**: add one line to the card's "Execuções atípicas" table: date, period, who asked, result file, `código inalterado`. No code, no data.

Report:

```
atypical: <indicator> <inicio>..<fim> run <run-id>
result: output/atipica_...
main code: unchanged (git status equals baseline)
temporary: removed (manifest N of N)
```

Step 7 fails: do not delete more to "fix" it. Show the user `git status`; revert only files this run created, listed by name.
