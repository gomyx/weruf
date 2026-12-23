# kafuf

kafuf checks `CODEOWNERS` files for patterns that match no file and owners that are written wrongly.

## Why
A pattern that matches nothing gives a false sense of ownership. A team written as `@org/Team Name` with a space is ignored entirely. Reviews then go to nobody without any warning.

## Install
```sh
go install codeberg.org/kafuf/kafuf@latest
```

## Usage
```sh
kafuf .github/CODEOWNERS
kafuf --root . docs/CODEOWNERS
```
```go
findings, err := kafuf.DeadOwners(".github/CODEOWNERS")
if err != nil {
	log.Fatal(err)
}
for _, f := range findings {
	fmt.Println(f.Pos, f.Message)
}
```
Problems make kafuf exit with 1, and the summary line at the end counts them by rule. Paths in the report are relative to the working directory, which keeps CI logs short.

## Example
Given a file with the mistake, `kafuf .github/CODEOWNERS` reports:
```
CODEOWNERS:18  pattern /services/billing/ matches no tracked file
```

## Options
| Flag | What it does |
|---|---|
| `--root DIR` | repository root |
| `--shadowed` | flag rules fully overridden by later lines |
| `--json` | output findings as JSON |

## In CI
Running kafuf in a pull request job keeps these problems out of the main branch without anyone having to remember the rule. kafuf works well as one step among other linters, because it checks a single thing and says exactly where.
```yaml
- repo: local
  hooks:
    - id: kafuf
      name: kafuf
      entry: kafuf .github/CODEOWNERS
      language: system
      pass_filenames: false
```

## Configuration
Defaults can live in a `.kafuf.toml` file at the repository root, which kafuf reads before parsing flags.
```toml
root = "."
shadowed = true
json = true
```

## Limits
Owner existence cannot be checked without API access. Only syntax and file matches are verified.
