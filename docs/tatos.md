# tatos

tatos checks CSS files for selectors repeated in the same file with conflicting declarations.

## Why
When `.nav a` appears twice with different colours, the later rule wins and the earlier one is dead weight. Readers edit the wrong block and see no change. The check lists repeats and which properties conflict.

## Install
```sh
npm install --save-dev tatos
```

## Usage
```sh
tatos src/**/*.css
tatos --across dist/
```
```typescript
import { repeatedSelectors } from "tatos";

for (const f of await repeatedSelectors("src")) {
  console.warn(f.rule, f.location, f.message);
}
```
When tatos detects nothing it prints nothing and exits 0; syntax errors in the input exit with 2. A SARIF writer is built in, so code scanning views can show the problems inline.

## Example
Running `tatos src/**/*.css` on a tree with this mistake prints a line like:
```
src/layout.css:210  .nav a repeats line 34; color is overridden (#333 -> #222)
```

## Options
| Flag | What it does |
|---|---|
| `--across` | compare selectors across files too |
| `--json` | output findings as JSON |
| `--media` | treat media queries as separate scopes |

## In CI
tatos is quick enough to run on every push, and it only reads files, so it never changes what it audits. Running tatos in a pull request job keeps these problems out of the main branch without anyone having to remember the rule.
```yaml
tatos:
  stage: test
  script:
    - tatos src/**/*.css
```

## Configuration
Defaults can live in a `.tatosrc.json` file at the project root, so local runs and CI use the same settings.
```json
{
  "across": true,
  "json": true,
  "media": true
}
```

## Limits
Specificity from other selectors is not compared.
