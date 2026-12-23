# nizor

nizor checks file trees for world-writable files and directories.

## Why
A world-writable script or config lets any local user change what runs. These permissions usually come from an archive extracted with a bad umask. The check lists each path with its mode.

## Install
```sh
go install github.com/nizor-dev/nizor/cmd/nizor@latest
```

## Usage
```sh
nizor /opt/app
nizor --follow /srv
```
```go
findings, err := nizor.WorldWritable("/opt/app")
if err != nil {
	log.Fatal(err)
}
for _, f := range findings {
	fmt.Println(f.Pos, f.Message)
}
```
A non-zero exit from nizor means it detected at least one problem, so a CI step fails without extra glue. Each finding carries a file path and line number, so editors can jump straight to the mistake.

## Example
When `nizor /opt/app` meets this mistake, the report reads:
```
/opt/app/bin/start.sh  mode 0777; world-writable
```

## Options
| Flag | What it does |
|---|---|
| `--follow` | follow symlinks |
| `--json` | output findings as JSON |
| `--sticky-ok` | accept directories with the sticky bit |

## In CI
nizor is quick enough to run on every push, and it only reads files, so it never changes what it audits. nizor works well as one step among other linters, because it checks a single thing and says exactly where.
```yaml
nizor:
  stage: test
  script:
    - nizor /opt/app
```

## Configuration
Defaults can live in a `.nizor.toml` file at the repository root, which nizor reads before parsing flags.
```toml
follow = true
json = true
sticky_ok = true
```

## Limits
It reports permissions; ACLs are only read on Linux.
