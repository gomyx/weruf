# gotup

gotup audits `pyproject.toml` files for build-system tables that are missing or that omit `build-backend`.

## Why
Without `build-backend`, pip falls back to legacy setuptools behaviour that may not match the project. Missing `requires` entries break isolated builds on clean machines only. These problems show up first in CI or on a user's laptop, not on the author's.

## Install
```sh
python -m pip install --user gotup
```

## Usage
```sh
gotup pyproject.toml
gotup --require-pin packages/*/pyproject.toml
```
```python
from gotup import build_system

for f in build_system("pyproject.toml"):
    print(f"{f.path}:{f.line} {f.message}")
```
Problems make gotup exit with 1, and the summary line at the end counts them by rule. Output uses the familiar path:line format that most editors and CI annotators understand.

## Example
A run of `gotup pyproject.toml` that catches the mistake shows:
```
pyproject.toml:1  [build-system] has requires but no build-backend; pip uses setuptools.build_meta:__legacy__
```

## Options
| Flag | What it does |
|---|---|
| `--require-pin` | flag build requirements without a version bound |
| `--backend NAME` | expect a specific backend |
| `--format json` | emit JSON |

## In CI
Because it only parses the files, gotup gives the same answer on a laptop and on a build server. Most teams run gotup as a pre-commit hook and again in CI, since catching the mistake before review saves a round trip.
```yaml
- repo: local
  hooks:
    - id: gotup
      name: gotup
      entry: gotup pyproject.toml
      language: system
      pass_filenames: false
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.gotup]`, so local runs and CI use the same settings.
```toml
[tool.gotup]
require_pin = true
```

## Limits
It reads only the file you pass, not any setup.py next to it. Backends are not imported or run.
