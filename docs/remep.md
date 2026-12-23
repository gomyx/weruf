# remep

remep checks protobuf files for field numbers reused after a field was removed.

## Why
Reusing a field number makes old messages decode into the new field with the wrong type. Removed fields should be listed as `reserved`. The check compares with the previous version.

## Install
```sh
go install codeberg.org/remep/remep@latest
```

## Usage
```sh
remep proto/ --against origin/main
remep --against-dir old/ proto/
```
```go
findings, err := remep.ReusedNumbers("proto")
if err != nil {
	log.Fatal(err)
}
for _, f := range findings {
	fmt.Println(f.Pos, f.Message)
}
```
Problems make remep exit with 1, and the summary line at the end counts them by rule. Each finding carries a file path and line number, so editors can jump straight to the mistake.

## Example
A run of `remep proto/ --against origin/main` that catches the mistake shows:
```
order.proto:22  field 7 "note" reuses a number removed from Order (was "discount_cents")
```

## Options
| Flag | What it does |
|---|---|
| `--against REF` | git ref of the old version |
| `--against-dir DIR` | old files on disk |
| `--json` | output findings as JSON |

## In CI
Running remep in a pull request job keeps these problems out of the main branch without anyone having to remember the rule. Most teams run remep as a pre-commit hook and again in CI, since catching the mistake before review saves a round trip.
```yaml
remep:
  stage: test
  script:
    - remep proto/ --against origin/main
```

## Configuration
Defaults can live in a `.remep.toml` file at the repository root, which remep reads before parsing flags.
```toml
against = "origin/main"
against_dir = "old/"
json = true
```

## Limits
Names are compared too, so a reserved name that comes back is flagged.
