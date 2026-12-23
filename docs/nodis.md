# nodis

nodis checks Pulumi programs for stack config keys read in code but missing from `Pulumi.<stack>.yaml`.

## Why
`config.require("dbSize")` throws only when that stack is deployed. A new stack copied from another misses keys that were added later. The check compares code with every stack file.

## Install
```sh
pnpm add -D nodis
```

## Usage
```sh
nodis .
nodis --stack prod .
```
```typescript
import { missingStackConfig } from "nodis";

for (const f of await missingStackConfig(".")) {
  console.warn(f.rule, f.location, f.message);
}
```
nodis returns 1 whenever it detects problems, so shell pipelines can stop on its findings. Reports can also be emitted as JSON for dashboards or pull request comments.

## Example
A run of `nodis .` that catches the mistake shows:
```
Pulumi.prod.yaml: key "app:dbSize" required in index.ts:22 but not set
```

## Options
| Flag | What it does |
|---|---|
| `--stack NAME` | only check one stack |
| `--json` | output findings as JSON |
| `--unused` | report keys set but never read |

## In CI
nodis needs no network access and no running services, which makes it safe for locked-down build agents. Point nodis at a single file while editing, or at the repository root in CI to audit everything at once.
```yaml
- repo: local
  hooks:
    - id: nodis
      name: nodis
      entry: nodis .
      language: system
      pass_filenames: false
```

## Configuration
Defaults can live in a `.nodisrc.json` file at the project root, so local runs and CI use the same settings.
```json
{
  "stack": "prod",
  "json": true,
  "unused": true
}
```

## Limits
It reads TypeScript and Python programs with simple patterns. Keys built from variables are skipped.
