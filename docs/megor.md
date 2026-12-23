# megor

megor checks TypeScript code for non-null assertions (`!`) on values that come from lookups that can fail.

## Why
`map.get(id)!` tells the compiler to trust you, and then crashes at run time when the key is missing. These assertions hide exactly the errors types should catch. The check flags them on find, get and querySelector results.

## Install
```sh
npm install -g megor
```

## Usage
```sh
megor src/
megor --all src/
```
```javascript
const { riskyAssertions } = require("megor");

const findings = await riskyAssertions("src");
findings.forEach(f => console.log(`${f.file}:${f.line} ${f.message}`));
```
Problems make megor exit with 1, and the summary line at the end counts them by rule. Paths in the report are relative to the working directory, which keeps CI logs short.

## Example
Running `megor src/` on a tree with this mistake prints a line like:
```
src/store/users.ts:19  users.find(u => u.id === id)! asserts a result that may be undefined
```

## Options
| Flag | What it does |
|---|---|
| `--all` | flag every non-null assertion |
| `--json` | output findings as JSON |
| `--tests-ok` | skip test files |

## In CI
Point megor at a single file while editing, or at the repository root in CI to audit everything at once. megor is quick enough to run on every push, and it only reads files, so it never changes what it audits.
```yaml
- repo: local
  hooks:
    - id: megor
      name: megor
      entry: megor src/
      language: system
      pass_filenames: false
```

## Configuration
Defaults can live in a `.megorrc.json` file at the project root, so local runs and CI use the same settings.
```json
{
  "all": true,
  "json": true,
  "tests_ok": true
}
```

## Limits
It recognises common lookup methods only. Custom getters are not known.
