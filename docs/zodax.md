# zodax

zodax checks git repositories for files committed with Windows line endings where `.gitattributes` asks for LF.

## Why
Mixed line endings make diffs noisy and break shell scripts with `\r` errors. Settings like `core.autocrlf` differ between machines, so files slip in. The check reports files whose committed bytes contain CRLF.

## Install
```sh
python -m pip install --user zodax
```

## Usage
```sh
zodax .
zodax --ext .sh,.py
```
```python
from pathlib import Path
from zodax import crlf_files

problems = list(crlf_files(Path(".")))
print(len(problems), "problems")
```
Problems make zodax exit with 1, and the summary line at the end counts them by rule. Paths in the report are relative to the working directory, which keeps CI logs short.

## Example
When `zodax .` meets this mistake, the report reads:
```
scripts/deploy.sh: 37 lines end with CRLF; bash will fail with "$'\r': command not found"
```

## Options
| Flag | What it does |
|---|---|
| `--ext LIST` | only check these extensions |
| `--fix` | convert to LF in the working tree |
| `--json` | output findings as JSON |

## In CI
Point zodax at a single file while editing, or at the repository root in CI to audit everything at once. A first run of zodax on an old repository can be noisy, so start with the report only and fail builds once the backlog is clear.
```yaml
- repo: local
  hooks:
    - id: zodax
      name: zodax
      entry: zodax .
      language: system
      pass_filenames: false
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.zodax]`, so local runs and CI use the same settings.
```toml
[tool.zodax]
ext = ".sh,.py"
fix = true
json = true
```

## Limits
Binary files are skipped by git's detection rules. Files marked eol=crlf are left alone.
