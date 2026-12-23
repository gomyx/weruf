# mesul

mesul is a linter that checks `.gemspec` files for runtime dependencies without an upper bound.

## Why
A dependency like `">= 2.0"` lets a future major release install and break your gem for users. Pessimistic constraints like `~> 2.0` keep updates safe. The check lists each open-ended range.

## Install
```sh
gem install mesul
```

## Usage
```sh
mesul *.gemspec
mesul --dev mygem.gemspec
```
```ruby
require "mesul"

Mesul.open_ranges("mygem.gemspec").each do |f|
  puts "#{f.path}:#{f.line} #{f.message}"
end
```
Problems make mesul exit with 1, and the summary line at the end counts them by rule. Output uses the familiar path:line format that most editors and CI annotators understand.

## Example
Running `mesul *.gemspec` on a tree with this mistake prints a line like:
```
mygem.gemspec:22  add_dependency "faraday", ">= 1.0" has no upper bound
```

## Options
| Flag | What it does |
|---|---|
| `--dev` | also check development dependencies |
| `--json` | output findings as JSON |
| `--allow GEM` | skip a gem you trust |

## In CI
A first run of mesul on an old repository can be noisy, so start with the report only and fail builds once the backlog is clear. Most teams run mesul as a pre-commit hook and again in CI, since catching the mistake before review saves a round trip.
```yaml
- repo: local
  hooks:
    - id: mesul
      name: mesul
      entry: mesul *.gemspec
      language: system
      pass_filenames: false
```

## Configuration
Defaults can live in a `.mesul.toml` file at the repository root, which mesul reads before parsing flags.
```toml
dev = true
json = true
```

## Limits
It does not check whether the bound is too tight.
