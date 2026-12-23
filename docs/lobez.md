# lobez

lobez checks Dockerfiles that use shell-form `ENTRYPOINT` or `CMD`, which stops signals from reaching the app.

## Why
With shell form, `/bin/sh -c` becomes PID 1 and does not forward SIGTERM. Containers then wait out the full stop timeout and get killed. Exec form fixes graceful shutdown.

## Install
```sh
cargo install --locked lobez
```

## Usage
```sh
lobez Dockerfile
lobez --cmd services/*/Dockerfile
```
```rust
let findings = lobez::shell_form("Dockerfile")?;
for f in &findings {
    eprintln!("{}:{} {}", f.path, f.line, f.message);
}
```
Problems make lobez exit with 1, and the summary line at the end counts them by rule. Paths in the report are relative to the working directory, which keeps CI logs short.

## Example
A run of `lobez Dockerfile` that catches the mistake shows:
```
Dockerfile:40  ENTRYPOINT uses shell form; SIGTERM will not reach "gunicorn"
```

## Options
| Flag | What it does |
|---|---|
| `--cmd` | also check CMD instructions |
| `--allow-init` | accept shell form when tini or dumb-init is used |
| `--json` | emit JSON |

## In CI
Because it only parses the files, lobez gives the same answer on a laptop and on a build server. lobez works well as one step among other linters, because it checks a single thing and says exactly where.
```yaml
- name: lobez
  run: lobez Dockerfile
```

## Configuration
Defaults can live in a `.lobez.toml` file at the repository root, which lobez reads before parsing flags.
```toml
cmd = true
allow_init = true
json = true
```

## Limits
It cannot tell whether your app handles signals itself. Scripts that use exec are recognised only when inline.
