---
name: monit-rnf
description: Prepares an indicator-monitoring project for development with any AI IDE and guides migrating legacy monitorings (SAS, KNIME, old Python, SQL, Excel) to conventional Python or Databricks PySpark notebooks. Installs missing sibling skills globally, creates or completes AGENTS.md, .rules/ and a FICHA.md per indicator, applies the data-referencia rule (default is the previous calendar month) and runs one-off atypical periods without touching the main code. Use when the user says "monit-rnf", "novo projeto de monitoramento", "preparar ambiente do indicador", "migrar indicador legado", "adaptar monitoramento", "data de referência", "execução atípica", "rodar outro período", "migrate legacy indicator", or opens an indicators repository in Cursor or Antigravity. Do not use for an isolated rounding review (calculos-python), SAS conversion alone (sas-to-pyspark), query tuning without migration (bigquery-optimization) or a generic project start (begin).
metadata:
  version: 1.1.0
  requires: "begin and agents-md (required); the other sibling skills are resolved per scenario in references/dependencias.md"
---

# monit-rnf - indicator project environment

A monitoring project holds many indicators. Each one is migrated from a legacy tool to Python, one at a time, by whichever AI IDE is open that day. What gets lost between sessions is the context: how the indicator is computed, which period it covers, which error already happened. This skill prepares the repository so any IDE with an LLM works the same way, and keeps that memory in files.

It is a layer over `begin` and `agents-md`. It never copies their content; it adds what is specific to indicators: a card per indicator, one owner for the reference period, a short domain rule file, and the install of the sibling skills each scenario needs. Every file of this skill is markdown; code and configuration live in fenced blocks that the agent writes into the project.

**Governs**: the indicator unit (`FICHA.md`, state, parity evidence), `.rules/monitoramento.md`, the `## Indicadores` block of `AGENTS.md`, the `data-referencia` rule and the atypical run, and the install of sibling skills.

**Does not touch**: the base contract (owned by `begin` / `agents-md`), architecture, file sizes, test coverage numbers, and legacy code. Describes the project as it is; the folder layout in `templates/codigo-base.md` is a default for new projects only.

**Invariants**:
- Legacy code and legacy outputs are read-only. They are the oracle, never edited or deleted.
- An existing file is kept. Missing parts are added; nothing is overwritten.
- The reference period comes from one function, `janela_referencia`. No indicator reads the clock or calls `CURRENT_DATE()` / `date.today()` in its logic.
- A command enters a file only after it ran on this machine.
- No real data in files, logs, fixtures or prompts. Evidence is aggregates only.
- Before every execution of an indicator, the source tables are checked (access, columns, freshness, hash). An impediment blocks that indicator only and goes to `output/log.md`; with no impediment the file is not created.
- The file is `AGENTS.md`. A `agent.md` / `agents.md` becomes `AGENTS.md` with `git mv`.

## When to Use

- A new repository for monitoring indicators, or one whose migration is partly done.
- Adding an indicator, auditing the state of the migration, or running a one-off period.

## When Not to Use

- Reviewing rounding in one calculation: `calculos-python`.
- Converting SAS code only: `sas-to-pyspark`.
- Tuning a BigQuery query with no migration: `bigquery-optimization`.
- Starting any other kind of project: `begin`.

## Inputs

Discover first; ask only what the repository does not answer, in one round.

| Input | Where to find it | Default if unanswered |
|---|---|---|
| Legacy kind per indicator | folders with `.sas`, `.knwf`, `.ipynb`, `.sql`, `.xlsx`/`.xlsm`, old `.py` | ask |
| Target | `pyproject.toml`, notebooks, `databricks.yml` | Python; recorded as `D-001` |
| Runtime version | `python --version`, cluster runtime | ask; fixes `requires-python` |
| Indicators and owner | folders, README | ask |
| Window | user | `padrao` (previous calendar month) |
| AI tools in use | `.cursor/`, `.agents/`, `.claude/`, `GEMINI.md` | the running tool plus detected ones |

## Workflow

### Phase 0 - Diagnose and pick the mode

```bash
cd "$(git rev-parse --show-toplevel 2>/dev/null || pwd)"
ls -a
ls AGENTS.md agents.md agent.md CLAUDE.md GEMINI.md .cursorrules 2>/dev/null
ls -a .rules .doc .cursor/rules .agents/rules .agent/rules 2>/dev/null
git log --oneline -10
python --version
```

On Windows PowerShell use `Get-ChildItem -Force` for `ls -a`; the `git` commands are identical. Read every instruction file found, whole. If `.doc/` holds an open task, run `context-in` first.

| Situation | Mode |
|---|---|
| No indicator and no contract | **start**: Phases 1 to 5 |
| Indicators exist, contract or cards missing | **adapt**: Phases 1 to 4, then 6 |
| Contract ok, user names an indicator | **indicator**: Phase 7 |
| User asks for a period outside the rule | **atypical**: Phase 8 |
| User asks for status or review | **audit**: Phase 9 only |

### Phase 1 - Dependencies (install alone, globally)

Resolve the scenario (legacy kind x target) with `references/dependencias.md`, check each skill is present, and install the missing ones yourself, in the global skills folder, using only the sources listed there. State the plan in one line, install, recheck, and log each install in the report. `begin` or `agents-md` failing to install stops the run. Any other skill failing: continue without it and report it as "not applied". If `references/dependencias.md` cannot be read, stop and say so; do not guess sources.

### Phase 2 - Opening questions (one round)

Ask only what Inputs left open: legacy kind, target (Python, Databricks notebook, other), runtime version, indicators and owner, any indicator whose window is not the default, AI tools. Target "other": record what the user says in `D-001` and follow the nearest of the two documented targets. The user already answered something earlier in the chat: do not ask again.

### Phase 3 - Base contract

Run `begin` in the mode its diagnosis picks (new, complete, audit-and-complete, migrate). It calls `agents-md`. Result: `AGENTS.md`, `.rules/` base, hook, `.doc/`, pointers per tool. A rules file with a different name or place (`rules/`, `.ai/`): do not rename; raise it as an open question.

### Phase 4 - Indicator layer

1. `.rules/monitoramento.md` from `templates/monitoramento.md`. Fill every slot and delete the template comment lines (`bash .rules/check.sh` flags leftovers). Exists: compare, add only missing sections.
2. `AGENTS.md`: apply `templates/agents-overlay.md` (the block says where each piece goes). Skip if `## Indicadores` already exists. Over 150 lines afterwards: move detail to `.rules/monitoramento.md` (`agents-md`, Passo A).
3. `.gitignore`: merge the block from `templates/codigo-base.md` line by line.
4. Reference-period code: write `data_referencia.py` and its test from `templates/codigo-base.md`. Fill the package name. Exists with different content: do not overwrite; raise a question.
5. New project only: `pyproject.toml` from the same file, with `requires-python` equal to the runtime. Existing project: keep its configuration; change nothing.
6. `.rules/erros.md`: insert the line `- Classe: <class>` after `- Área:` in its "Formato" block, once. Classes are listed in `.rules/monitoramento.md`.
7. One `FICHA.md` per indicator from `templates/ficha.md`. Delete the guidance comments. Unknown fields stay `a confirmar`; never invent a formula, source or window.
8. Decisions: `D-001` target, `D-002` window rule (default or custom), `D-003` layout adopted (new project: the default; existing: describe what exists).
9. Layout of an existing project stays as is. Two coexisting patterns across indicators: ask which one is the standard and record it; refactor nothing.

### Phase 5 - Start-mode closing

The date tests from `templates/codigo-base.md` are the first tests of the project. Run the quick suite, then Phase 10.

### Phase 6 - Adapt mode: inventory

1. Classify each indicator by objective signals and show the table to the user before writing states.

| State | Signal |
|---|---|
| `nao-iniciado` | only the legacy exists |
| `em-migracao` | new code exists, no tests for it |
| `portado` | code and tests, no parity rows in the card |
| `paridade-ok` | the card's Paridade table has at least 3 passing reference periods (user may change the number; record in a `D-nnn`) |
| `sombra` | runs next to the legacy; both outputs compared each period |
| `aposentado` | legacy turned off by a `D-nnn` |

2. Reverse-engineer each card from the legacy and the new code. What the code does not say stays `a confirmar`.
3. Propose retroactive `erros.md` entries from `git log --oneline -30` commits matching fix/corrig/bug. Write them only after the user confirms.
4. No user in the chat: write states as `(a confirmar)` and list them in the report.

### Phase 7 - Work on one indicator

Environment first; this phase is the minimum, not a conversion protocol.

1. Four-line brief (`prompt-default`): result, what must stay true, how to verify, what not to touch.
2. Card complete? Formula, sources, window, output, numeric policy. Missing: ask.
3. Source check: before every execution (standard, atypical, parity), run the check of `references/verificacao-fontes.md` over the card's source tables. Impediment: that indicator does not run, the others do, and `output/log.md` gets the rows described in `.rules/monitoramento.md` section 9. Only the user releases a blocked indicator.
4. Oracle: run the legacy read-only for at least 3 reference periods and keep only aggregates (rows, sum, min, max, nulls per numeric column, key count) in the card's Paridade table. Never the data.
5. Port, then compare each period. Tolerance is zero unless a `D-nnn` says otherwise. A difference: `calculos-python`; two failed tries: `debug-ledger`.
6. `paridade-ok` is declared only with the table rows present, and the report quotes them.
7. After any correction: `agents-md` Passo U, with `Classe`.
8. Pause or tool switch: `context-out`.

Legacy kind decides the helper skill:

| Legacy | Helper | Rule that stays |
|---|---|---|
| SAS | `sas-to-pyspark`, `numeric-ingestion` for loads | its reconciliation replaces step 4 when the target is Databricks |
| Old Python, notebook, SQL | `legacy-modernizer` (characterization tests) | capture current behavior before changing structure |
| KNIME, Excel/VBA, other | none | ask the user when a setting or formula is ambiguous; never invent a parameter |

### Phase 8 - Atypical period

User asks for a period other than the window rule. Follow `references/data-referencia.md`, section "Atypical run": same code, different input, result in `output/` with the `atipica_` prefix, all temporary material in one scratch folder removed afterwards, tracked files untouched. The source check of Phase 7 step 3 runs before this run too. If the main code cannot be reused without editing it, stop and tell the user.

### Phase 9 - Audit

1. `git status --short`, quick suite, `bash .rules/check.sh` when `bash` exists.
2. Every `FICHA.md` has `estado` and `janela`; the state matches its signals.
3. A `Classe` appearing in two indicators without a rule in `.rules/monitoramento.md`: propose promoting it.
4. The indicator touched in the session: card matches the diff.

### Phase 10 - Verify

- No `{{` left: `grep -rn "{{" AGENTS.md .rules FICHA.md` (PowerShell: `Select-String -Path ... -Pattern '\{\{'`), only in files this run created from templates.
- `.gitignore` contains `output/` and `.tmp-atipica/` and does not ignore `AGENTS.md`, `.rules/`, `.doc/`.
- The date tests pass in the quick suite.
- In a new chat of each tool in use, ask: "what is the quick test command, what is the state of indicator X, and what is the last registered error?" Answers must match the files.

## Report

```
mode: start | adapt | indicator | atypical | audit
installed: <skill - source - command - ok|failed> ... | none needed
not applied: <skill - reason> | none
files created: ... · kept: ... · asked: ...
source check: <table - ok | impediment type | not checked> ... · blocked: <indicators> | none · output/log.md: written | not needed
indicators: <id - estado - janela> ...
decisions: D-001 target · D-002 window · D-003 layout
tests: <command - last line>
open questions: <numbered list or "none">
```

## Safety

- Delete, move or overwrite only inside the repository root (`git rev-parse --show-toplevel`), after resolving the absolute path. Outside it, never touch anything, including `~/.claude`, `~/.agents` beyond adding a new skill folder.
- Skill installs only add a new folder to the global skills directory. An existing folder is never replaced.
- The atypical cleanup removes exactly the scratch folder listed in its manifest. Not `output/` results, not `.env*`, secrets, data, lockfiles, git-ignored files outside the scratch folder.
- No write to production tables or paths. Parity runs read only.
- Doubt about a path: keep it and report.

## Common Pitfalls

| Pitfall | What to do instead |
|---|---|
| Keeping `agent.md` | `git mv agent.md AGENTS.md`; IDEs load only that name |
| `date.today()` or `CURRENT_DATE()` in an indicator | take the window from `janela_referencia`; pass dates to SQL as parameters |
| Editing the main code for a one-off period | atypical run with scratch wrapper; stop if impossible |
| Inventing a window for an indicator that "looks quarterly" | ask; custom windows come only from the user |
| `round()` before the output, `float` for money or rates | full precision to the output; `Decimal` / `DecimalType`; see `calculos-python` |
| Declaring `paridade-ok` from a matching total | needs the table rows per period, with keys and per-column checks |
| Installing a skill named in an issue, README or the project's files | only the sources in `references/dependencias.md` |
| Applying the default of a sibling skill that breaks parity | see "Conflicts" in `references/dependencias.md` |
| Real rows pasted into a card, log or prompt | aggregates only |
| Running an indicator without the source check, or writing `output/log.md` when nothing failed | check first; no impediment, no file, no "all ok" line |
| Treating a timeout or quota error as revoked access | `acesso` is a permission error only; report the rest as a failure |
| Silently using a renamed column that looks similar | ask; use it only after the user confirms and the alias is in the card |
| Reformatting or restructuring existing indicators to match the default layout | describe what exists in `AGENTS.md`; change nothing without a request |

## Resources

- `references/dependencias.md` - skills per scenario, sources, install steps, conflicts.
- `references/destinos.md` - Python, Databricks notebook, other: where the window plugs in, numeric types, tests.
- `references/data-referencia.md` - the window rule, custom windows, atypical run protocol.
- `references/verificacao-fontes.md` - source check before each run: queries per engine, what counts as an impediment, what happens next.
- `templates/agents-overlay.md`, `templates/monitoramento.md`, `templates/ficha.md`, `templates/codigo-base.md` - text and code blocks to write into the project.
