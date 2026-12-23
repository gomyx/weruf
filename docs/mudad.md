# mudad

mudad checks `composer.json` files for autoload paths that do not exist.

## Why
A PSR-4 entry pointing at a renamed folder breaks class loading only for those classes. The error appears at run time as class not found. The check compares every autoload entry with the disk.

## Install
```sh
composer require --dev mudad/mudad
```

## Usage
```sh
mudad composer.json
mudad packages/*/composer.json
```
```php
$report = \Mudad\Checker::missing_autoload("composer.json");
foreach ($report->findings() as $f) {
    echo $f->line(), " ", $f->message(), PHP_EOL;
}
```
mudad exits with 0 on a clean run, 1 when it detects problems and 2 when a file cannot be parsed. Paths in the report are relative to the working directory, which keeps CI logs short.

## Example
Running `mudad composer.json` on a tree with this mistake prints a line like:
```
composer.json:22  autoload psr-4 "App\\Billing\\" points at src/Billing, which does not exist
```

## Options
| Flag | What it does |
|---|---|
| `--dev` | also check autoload-dev |
| `--json` | output findings as JSON |
| `--namespaces` | check that class namespaces match their folders |

## In CI
Because it only parses the files, mudad gives the same answer on a laptop and on a build server. mudad is quick enough to run on every push, and it only reads files, so it never changes what it audits.
```yaml
mudad:
  stage: test
  script:
    - mudad composer.json
```

## Configuration
Defaults can live in a `.mudad.toml` file at the repository root, which mudad reads before parsing flags.
```toml
dev = true
json = true
namespaces = true
```

## Limits
Classmap entries are checked only as paths.
