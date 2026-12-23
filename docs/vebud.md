# vebud

vebud checks package manifests for licence fields that are not valid SPDX expressions.

## Why
Values like `Apache 2` or `BSD` are ambiguous and many tools treat them as unknown. Compliance scanners then flag the package or skip it. The check suggests the matching SPDX id.

## Install
```sh
pip install vebud
```

## Usage
```sh
vebud pyproject.toml
vebud package.json Cargo.toml
```
```python
from vebud import spdx_fields

for f in spdx_fields("pyproject.toml"):
    print(f"{f.path}:{f.line} {f.message}")
```
Exit status 1 signals problems and 2 signals unreadable input, which keeps vebud easy to wire into scripts. Each finding carries a file path and line number, so editors can jump straight to the mistake.

## Example
Here is one finding from `vebud pyproject.toml` on a project that has the mistake:
```
package.json: license "Apache 2" is not SPDX; did you mean "Apache-2.0"?
```

## Options
| Flag | What it does |
|---|---|
| `--json` | output findings as JSON |
| `--deprecated` | flag deprecated ids like GPL-2.0 |
| `--file` | also check that a LICENSE file exists |

## In CI
vebud is quick enough to run on every push, and it only reads files, so it never changes what it audits. Point vebud at a single file while editing, or at the repository root in CI to audit everything at once.
```yaml
vebud:
  stage: test
  script:
    - vebud pyproject.toml
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.vebud]`, so local runs and CI use the same settings.
```toml
[tool.vebud]
json = true
deprecated = true
file = true
```

## Limits
It covers npm, PyPI, Cargo, Composer and gem manifests.
