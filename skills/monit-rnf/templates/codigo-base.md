# Código e configuração base

Blocos para a skill escrever no projeto. O caminho de destino vem antes de cada bloco. Preencha todo `{{...}}`. Arquivo que já existe com conteúdo diferente: não sobrescreva; levante uma pergunta.

Layout padrão de projeto novo (projeto existente mantém o seu e adapta os caminhos):

```
src/{{pacote}}/__init__.py          (vazio)
src/{{pacote}}/comum/__init__.py    (vazio)
src/{{pacote}}/comum/data_referencia.py
src/{{pacote}}/indicadores/<id>/    (código do indicador e FICHA.md)
tests/test_data_referencia.py
output/                             (resultados; não versionada)
```

## 1. `src/{{pacote}}/comum/data_referencia.py`

Requer Python 3.9 ou mais. Em Windows, depende de `tzdata` (está no `pyproject.toml` abaixo).

```python
"""Regra data-referencia: dono único do período de cada indicador."""

from __future__ import annotations

import argparse
import calendar
from dataclasses import dataclass
from datetime import date, datetime
from zoneinfo import ZoneInfo

FUSO = ZoneInfo("America/Sao_Paulo")


@dataclass(frozen=True)
class Janela:
    inicio: date
    fim: date  # inclusivo


def hoje() -> date:
    return datetime.now(FUSO).date()


def mes_anterior(data_execucao: date) -> Janela:
    ano, mes = data_execucao.year, data_execucao.month - 1
    if mes == 0:
        ano, mes = ano - 1, 12
    return Janela(date(ano, mes, 1), date(ano, mes, calendar.monthrange(ano, mes)[1]))


# Regra customizada: declare aqui com nome estável e registre a decisão D-nnn.
# Só o usuário define a janela; nunca infira.
ESTRATEGIAS = {"padrao": mes_anterior}


def janela_referencia(
    data_execucao: date | None = None,
    regra: str = "padrao",
    periodo: tuple[date, date] | None = None,
) -> Janela:
    """`periodo` é a execução atípica: substitui a regra, o código-mãe não muda."""
    if periodo is not None:
        inicio, fim = periodo
        if inicio > fim:
            raise ValueError(f"periodo invertido: {inicio} > {fim}")
        return Janela(inicio, fim)
    if regra not in ESTRATEGIAS:
        raise ValueError(
            f"regra desconhecida: {regra!r}; registradas: {sorted(ESTRATEGIAS)}"
        )
    return ESTRATEGIAS[regra](data_execucao or hoje())


def adicionar_argumentos(parser: argparse.ArgumentParser) -> None:
    parser.add_argument(
        "--data-execucao",
        type=date.fromisoformat,
        help="AAAA-MM-DD; padrão: hoje (America/Sao_Paulo)",
    )
    parser.add_argument("--periodo", help="AAAA-MM-DD:AAAA-MM-DD; execução atípica")


def janela_dos_argumentos(args: argparse.Namespace, regra: str = "padrao") -> Janela:
    if args.periodo and args.data_execucao:
        raise ValueError("use --periodo ou --data-execucao, não os dois")
    periodo = None
    if args.periodo:
        inicio, sep, fim = args.periodo.partition(":")
        if not sep:
            raise ValueError("--periodo precisa de AAAA-MM-DD:AAAA-MM-DD")
        periodo = (date.fromisoformat(inicio), date.fromisoformat(fim))
    return janela_referencia(args.data_execucao, regra, periodo)
```

Uso em um job: `adicionar_argumentos(parser)` no parser que o job já tem; depois `janela = janela_dos_argumentos(parser.parse_args(), regra="<regra da ficha>")`. Quem consome usa `janela.inicio` e `janela.fim`.

## 2. `tests/test_data_referencia.py`

```python
import argparse
from datetime import date

import pytest

from {{pacote}}.comum.data_referencia import (
    Janela,
    adicionar_argumentos,
    janela_dos_argumentos,
    janela_referencia,
)


def nov_2026():
    return Janela(date(2026, 11, 1), date(2026, 11, 30))


def test_dezembro_usa_novembro():
    assert janela_referencia(date(2026, 12, 1)) == nov_2026()


def test_ultimo_dia_do_mes_de_execucao_usa_novembro():
    assert janela_referencia(date(2026, 12, 31)) == nov_2026()


def test_janeiro_usa_dezembro_do_ano_anterior():
    assert janela_referencia(date(2027, 1, 15)) == Janela(
        date(2026, 12, 1), date(2026, 12, 31)
    )


def test_fevereiro_bissexto():
    assert janela_referencia(date(2028, 3, 10)).fim == date(2028, 2, 29)


def test_fevereiro_nao_bissexto():
    assert janela_referencia(date(2026, 3, 10)).fim == date(2026, 2, 28)


def test_periodo_atipico_substitui_a_regra():
    j = janela_referencia(
        date(2026, 12, 1), periodo=(date(2026, 3, 1), date(2026, 3, 31))
    )
    assert j == Janela(date(2026, 3, 1), date(2026, 3, 31))


def test_periodo_invertido_falha():
    with pytest.raises(ValueError):
        janela_referencia(periodo=(date(2026, 3, 31), date(2026, 3, 1)))


def test_regra_desconhecida_falha():
    with pytest.raises(ValueError):
        janela_referencia(date(2026, 12, 1), regra="inventada")


def _args(argv):
    p = argparse.ArgumentParser()
    adicionar_argumentos(p)
    return p.parse_args(argv)


def test_argumentos_data_execucao():
    assert janela_dos_argumentos(_args(["--data-execucao", "2026-12-01"])) == nov_2026()


def test_argumentos_periodo():
    j = janela_dos_argumentos(_args(["--periodo", "2026-03-01:2026-03-31"]))
    assert j == Janela(date(2026, 3, 1), date(2026, 3, 31))


def test_argumentos_conflitantes_falham():
    with pytest.raises(ValueError):
        janela_dos_argumentos(
            _args(
                ["--periodo", "2026-03-01:2026-03-31", "--data-execucao", "2026-12-01"]
            )
        )


def test_periodo_sem_dois_pontos_falha():
    with pytest.raises(ValueError):
        janela_dos_argumentos(_args(["--periodo", "2026-03-01"]))
```

Cada regra customizada acrescenta aqui seus testes (virada de ano, ano bissexto, mês curto).

## 3. `pyproject.toml` (somente projeto novo)

Projeto existente mantém a sua configuração. Em projeto novo: `requires-python` e `target-version` iguais à versão do runtime; depois de instalar, fixe `pytest` e `ruff` na versão instalada.

```toml
[build-system]
requires = ["setuptools>=61"]
build-backend = "setuptools.build_meta"

[project]
name = "{{nome-do-projeto}}"
version = "0.1.0"
requires-python = ">={{3.x}}"
dependencies = [
  "tzdata; sys_platform == 'win32'",
]

[project.optional-dependencies]
dev = ["pytest", "ruff"]

[tool.setuptools.packages.find]
where = ["src"]

[tool.ruff]
target-version = "py{{3xx}}"

[tool.ruff.lint]
select = ["E", "F", "I", "B", "UP"]

[tool.pytest.ini_options]
testpaths = ["tests"]
markers = ["paridade: precisa da saída de referência do legado; fora da suíte rápida"]
```

Lint e formatação, os mesmos comandos localmente e no CI: `python -m ruff check .` e `python -m ruff format --check .`. O `check` somente lê; só o `format` sem `--check` altera arquivo.

## 4. `.gitignore` (merge linha a linha, nunca substitui)

```gitignore
# --- monit-rnf ---
output/
.tmp-atipica/
dados/
```

Não ignore `AGENTS.md`, `.rules/`, `.doc/`, `.githooks/`, nem as `FICHA.md`.
