# mapev

mapev is a validator that detects Go struct tags with syntax errors, such as missing quotes or repeated keys.

## Why
A tag like `json:name` without quotes is ignored by encoding/json. The field then uses its Go name and the API shape changes. The compiler does not complain.

## Install
```sh
go install codeberg.org/mapev/mapev@latest
```

## Usage
```sh
mapev ./...
mapev --keys json,yaml,db ./models
```
```go
findings, err := mapev.BadTags("./...")
if err != nil {
	log.Fatal(err)
}
for _, f := range findings {
	fmt.Println(f.Pos, f.Message)
}
```
mapev exits with 0 on a clean run, 1 when it detects problems and 2 when a file cannot be parsed. Each finding carries a file path and line number, so editors can jump straight to the mistake.

## Example
When `mapev ./...` meets this mistake, the report reads:
```
models/user.go:12  tag `json:email,omitempty` is missing quotes around the value
```

## Options
| Flag | What it does |
|---|---|
| `--keys LIST` | tag keys to check for duplicates |
| `--json` | output findings as JSON |
| `--unexported` | also flag tags on unexported fields |

## In CI
Point mapev at a single file while editing, or at the repository root in CI to audit everything at once. mapev is quick enough to run on every push, and it only reads files, so it never changes what it audits.
```yaml
mapev:
  stage: test
  script:
    - mapev ./...
```

## Configuration
Defaults can live in a `.mapev.toml` file at the repository root, which mapev reads before parsing flags.
```toml
keys = "json,yaml,db"
json = true
unexported = true
```

## Limits
It checks syntax only, not whether a name matches an API.
