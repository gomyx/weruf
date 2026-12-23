# zenas

zenas validates Kubernetes manifests for containers with no CPU or memory requests.

## Why
Without requests, the scheduler packs pods onto nodes with no room to spare. Under load they get evicted first and the node runs hot. Setting requests makes scheduling predictable.

## Install
```sh
pipx install zenas
```

## Usage
```sh
zenas k8s/
zenas --limits manifests/*.yaml
```
```python
import zenas

report = zenas.missing_requests("k8s")
if report.findings:
    raise SystemExit(report.summary())
```
zenas returns 1 whenever it detects problems, so shell pipelines can stop on its findings. Every rule has a short ID, so a single check can be silenced without turning the whole tool off.

## Example
Given a file with the mistake, `zenas k8s/` reports:
```
k8s/api.yaml:34  container "api" in Deployment api has no resources.requests
```

## Options
| Flag | What it does |
|---|---|
| `--limits` | also require memory limits |
| `--init` | include init containers |
| `--json` | output findings as JSON |

## In CI
zenas works well as one step among other linters, because it checks a single thing and says exactly where. Point zenas at a single file while editing, or at the repository root in CI to audit everything at once.
```yaml
- name: zenas
  run: zenas k8s/
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.zenas]`, so local runs and CI use the same settings.
```toml
[tool.zenas]
limits = true
init = true
json = true
```

## Limits
Defaults injected by LimitRange objects are not applied. Rendered output from Helm or Kustomize must be passed in.
