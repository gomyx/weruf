# godek

godek checks Dockerfiles for `apt-get install` lines missing `--no-install-recommends` and cleanup of the package lists.

## Why
Without the flag, apt pulls in recommended packages you never asked for. Leaving `/var/lib/apt/lists` behind adds tens of megabytes to every image. Both problems are easy to fix in the same RUN line.

## Install
```sh
python -m pip install --user godek
```

## Usage
```sh
godek Dockerfile
godek docker/
```
```python
from godek import apt_bloat

for f in apt_bloat("Dockerfile"):
    print(f"{f.path}:{f.line} {f.message}")
```
Problems make godek exit with 1, and the summary line at the end counts them by rule. Reports can also be emitted as JSON for dashboards or pull request comments.

## Example
Here is one finding from `godek Dockerfile` on a project that has the mistake:
```
Dockerfile:9  apt-get install without --no-install-recommends; lists not removed in the same RUN
```

## Options
| Flag | What it does |
|---|---|
| `--ignore-recommends` | only check list cleanup |
| `--apk` | also check Alpine apk add for --no-cache |
| `--json` | emit JSON |

## In CI
Point godek at a single file while editing, or at the repository root in CI to audit everything at once. Most teams run godek as a pre-commit hook and again in CI, since catching the mistake before review saves a round trip.
```yaml
godek:
  stage: test
  script:
    - godek Dockerfile
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.godek]`, so local runs and CI use the same settings.
```toml
[tool.godek]
ignore_recommends = true
apk = true
json = true
```

## Limits
It reads RUN lines as text and may miss commands hidden in scripts. Cleanup in a later layer does not count.
