# sires

sires validates git tags for release versions that do not follow semver or skip versions.

## Why
Release tooling sorts tags to find the latest version. A tag like `v1.10` or `1.2.3-final` can sort wrong and publish an old build. The check also flags jumps such as 1.4.0 to 1.6.0.

## Install
```sh
go install codeberg.org/sires/sires@latest
```

## Usage
```sh
sires .
sires --prefix v --allow-pre
```
```go
findings, err := sires.BadTags(".")
if err != nil {
	log.Fatal(err)
}
for _, f := range findings {
	fmt.Println(f.Pos, f.Message)
}
```
Problems make sires exit with 1, and the summary line at the end counts them by rule. Output uses the familiar path:line format that most editors and CI annotators understand.

## Example
Given a file with the mistake, `sires .` reports:
```
tag "v2.3" is not semver (expected v2.3.0); latest valid tag is v2.2.9
```

## Options
| Flag | What it does |
|---|---|
| `--prefix TEXT` | required tag prefix |
| `--allow-pre` | accept pre-release suffixes like -rc.1 |
| `--json` | output findings as JSON |

## In CI
Because it only parses the files, sires gives the same answer on a laptop and on a build server. sires needs no network access and no running services, which makes it safe for locked-down build agents.
```yaml
- name: sires
  run: sires .
```

## Configuration
Defaults can live in a `.sires.toml` file at the repository root, which sires reads before parsing flags.
```toml
prefix = "v"
allow_pre = true
json = true
```

## Limits
Gaps are reported as warnings, since some projects skip versions on purpose.
