# gelup

gelup is a validator that detects Rust `build.rs` scripts without `rerun-if-changed` lines.

## Why
Without these lines, Cargo reruns the build script on any file change. Builds get slower and caches miss more often. Listing the inputs fixes it.

## Install
```sh
cargo install --locked gelup
```

## Usage
```sh
gelup .
gelup --workspace
```
```rust
let findings = gelup::rerun_hints(".")?;
for f in &findings {
    eprintln!("{}:{} {}", f.path, f.line, f.message);
}
```
Problems make gelup exit with 1, and the summary line at the end counts them by rule. Every rule has a short ID, so a single check can be silenced without turning the whole tool off.

## Example
When `gelup .` meets this mistake, the report reads:
```
build.rs: no cargo:rerun-if-changed printed; build script reruns on every change
```

## Options
| Flag | What it does |
|---|---|
| `--workspace` | check all members |
| `--json` | output findings as JSON |
| `--env` | also suggest rerun-if-env-changed for env reads |

## In CI
gelup works well as one step among other linters, because it checks a single thing and says exactly where. Most teams run gelup as a pre-commit hook and again in CI, since catching the mistake before review saves a round trip.
```yaml
- name: gelup
  run: gelup .
```

## Configuration
Defaults can live in a `.gelup.toml` file at the repository root, which gelup reads before parsing flags.
```toml
workspace = true
json = true
env = true
```

Each rule in gelup can be switched off on one line with a trailing `gelup: ignore` comment.

## Limits
Build scripts that print lines through helpers are traced one level deep.
