# telav

telav checks Gradle build files for repositories declared with plain http URLs.

## Why
Gradle refuses insecure repositories in newer versions, but older builds still accept them. Dependencies fetched over http can be swapped in transit. The check lists every insecure repository block.

## Install
```sh
brew install telav
```

## Usage
```sh
telav .
telav --settings settings.gradle.kts
```
```java
var report = Telav.insecureRepos(Path.of("."));
for (var f : report.findings()) {
    System.out.println(f.file() + ":" + f.line() + " " + f.message());
}
```
telav returns 1 whenever it detects problems, so shell pipelines can stop on its findings. Every rule has a short ID, so a single check can be silenced without turning the whole tool off.

## Example
Running `telav .` on a tree with this mistake prints a line like:
```
build.gradle:12  maven { url "http://repo.internal/maven" } uses plain http
```

## Options
| Flag | What it does |
|---|---|
| `--settings FILE` | also read repositories from settings files |
| `--json` | output findings as JSON |
| `--allow HOST` | accept a trusted host |

## In CI
Because it only parses the files, telav gives the same answer on a laptop and on a build server. telav needs no network access and no running services, which makes it safe for locked-down build agents.
```yaml
telav:
  stage: test
  script:
    - telav .
```

## Configuration
Defaults can live in a `.telav.toml` file at the repository root, which telav reads before parsing flags.
```toml
settings = "settings.gradle.kts"
json = true
```

## Limits
Repositories added by plugins at run time are not seen.
