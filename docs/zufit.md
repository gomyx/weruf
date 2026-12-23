# zufit

zufit audits repositories for private key files committed to git, such as `.pem`, `id_rsa` and `.p12`.

## Why
Private keys in git are copied to every clone and live in history forever. Test keys are often committed and then reused in real systems. The check scans tracked files by name and content.

## Install
```sh
python -m pip install --user zufit
```

## Usage
```sh
zufit .
zufit --history
```
```python
import zufit

report = zufit.committed_keys(".")
if report.findings:
    raise SystemExit(report.summary())
```
zufit returns 1 whenever it detects problems, so shell pipelines can stop on its findings. Each finding carries a file path and line number, so editors can jump straight to the mistake.

## Example
Given a file with the mistake, `zufit .` reports:
```
certs/server.key  PEM private key tracked in git
```

## Options
| Flag | What it does |
|---|---|
| `--history` | also scan earlier commits |
| `--allow PATH` | accept a test key you have marked |
| `--json` | output findings as JSON |

## In CI
Point zufit at a single file while editing, or at the repository root in CI to audit everything at once. A first run of zufit on an old repository can be noisy, so start with the report only and fail builds once the backlog is clear.
```yaml
- name: zufit
  run: zufit .
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.zufit]`, so local runs and CI use the same settings.
```toml
[tool.zufit]
history = true
json = true
```

## Limits
It detects common key formats. Encrypted keys are flagged as lower risk.
