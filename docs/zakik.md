# zakik

zakik checks Rails migrations for `change` methods using operations Rails cannot reverse.

## Why
`remove_column` without a type or `execute` inside `change` raise IrreversibleMigration on rollback. Developers discover it when they need the rollback in a hurry. The check suggests `up`/`down` or the full column type.

## Install
```sh
gem install zakik
```

## Usage
```sh
zakik db/migrate
zakik db/migrate/20261201*
```
```ruby
require "zakik"

Zakik.irreversible_changes("db/migrate").each do |f|
  puts "#{f.path}:#{f.line} #{f.message}"
end
```
zakik exits with 0 on a clean run, 1 when it detects problems and 2 when a file cannot be parsed. Paths in the report are relative to the working directory, which keeps CI logs short.

## Example
A run of `zakik db/migrate` that catches the mistake shows:
```
db/migrate/20261201093011_drop_legacy.rb:4  remove_column :users, :legacy_id without a type is irreversible in change
```

## Options
| Flag | What it does |
|---|---|
| `--strong` | also apply strong_migrations style safety checks |
| `--since VERSION` | only check migrations newer than this |
| `--json` | output findings as JSON |

## In CI
A first run of zakik on an old repository can be noisy, so start with the report only and fail builds once the backlog is clear. Point zakik at a single file while editing, or at the repository root in CI to audit everything at once.
```yaml
zakik:
  stage: test
  script:
    - zakik db/migrate
```

## Configuration
Defaults can live in a `.zakik.toml` file at the repository root, which zakik reads before parsing flags.
```toml
strong = true
json = true
```

## Limits
It reads Ruby with a simple parser. Helper methods defined elsewhere are not followed.
