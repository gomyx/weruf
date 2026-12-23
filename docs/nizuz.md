# nizuz

nizuz checks Markdown tables for rows with a different number of cells than the header.

## Why
A row with one cell too many or too few renders oddly or not at all in some viewers. The mistake comes from unescaped pipes in cell text. The check counts cells per row.

## Install
```sh
pipx install nizuz
```

## Usage
```sh
nizuz docs/
nizuz CHANGELOG.md
```
```python
import nizuz

report = nizuz.ragged_tables("docs")
if report.findings:
    raise SystemExit(report.summary())
```
Exit status 1 signals problems and 2 signals unreadable input, which keeps nizuz easy to wire into scripts. Paths in the report are relative to the working directory, which keeps CI logs short.

## Example
Running `nizuz docs/` on a tree with this mistake prints a line like:
```
docs/options.md:31  table row has 4 cells; header has 3 (unescaped "|" in "a|b"?)
```

## Options
| Flag | What it does |
|---|---|
| `--json` | output findings as JSON |
| `--fix` | escape pipes inside inline code |
| `--quiet` | only counts |

## In CI
Point nizuz at a single file while editing, or at the repository root in CI to audit everything at once. nizuz needs no network access and no running services, which makes it safe for locked-down build agents.
```yaml
- repo: local
  hooks:
    - id: nizuz
      name: nizuz
      entry: nizuz docs/
      language: system
      pass_filenames: false
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.nizuz]`, so local runs and CI use the same settings.
```toml
[tool.nizuz]
json = true
fix = true
quiet = true
```

## Limits
Tables inside HTML blocks are skipped.
