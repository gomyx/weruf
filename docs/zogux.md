# zogux

zogux is a linter that detects Kubernetes liveness probes that are identical to readiness probes.

## Why
When liveness and readiness hit the same endpoint, a slow dependency makes pods fail both. The kubelet then restarts healthy pods and the outage gets worse. Separate, lighter liveness checks avoid this.

## Install
```sh
python -m pip install --user zogux
```

## Usage
```sh
zogux k8s/
zogux rendered/*.yaml
```
```python
from zogux import twin_probes

for f in twin_probes("k8s"):
    print(f"{f.path}:{f.line} {f.message}")
```
Exit status 1 signals problems and 2 signals unreadable input, which keeps zogux easy to wire into scripts. Output uses the familiar path:line format that most editors and CI annotators understand.

## Example
Given a file with the mistake, `zogux k8s/` reports:
```
k8s/web.yaml:58  liveness and readiness probes both GET /healthz:8080 with the same thresholds
```

## Options
| Flag | What it does |
|---|---|
| `--allow-different-thresholds` | only flag fully identical probes |
| `--startup` | also suggest a startupProbe for slow starters |
| `--json` | output findings as JSON |

## In CI
zogux works well as one step among other linters, because it checks a single thing and says exactly where. Because it only parses the files, zogux gives the same answer on a laptop and on a build server.
```yaml
- name: zogux
  run: zogux k8s/
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.zogux]`, so local runs and CI use the same settings.
```toml
[tool.zogux]
allow_different_thresholds = true
startup = true
json = true
```

## Limits
It cannot see what the endpoint actually checks. Probes on different paths are assumed to be different.
