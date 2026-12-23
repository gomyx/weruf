# pugal

pugal checks HTML for buttons and links that have no accessible name.

## Why
An icon-only button with no text or aria-label is announced as just "button". Keyboard and screen reader users cannot tell what it does. The check computes the accessible name for each control.

## Install
```sh
pnpm add -D pugal
```

## Usage
```sh
pugal dist/
pugal --components src/
```
```javascript
import { nameless } from "pugal";

const report = await nameless("dist");
process.exitCode = report.findings.length ? 1 : 0;
```
pugal returns 1 whenever it detects problems, so shell pipelines can stop on its findings. Every rule has a short ID, so a single check can be silenced without turning the whole tool off.

## Example
Running `pugal dist/` on a tree with this mistake prints a line like:
```
dist/app.html:301  <button class="icon-close"> has no accessible name
```

## Options
| Flag | What it does |
|---|---|
| `--components DIR` | also scan component templates |
| `--json` | output findings as JSON |
| `--svg-title` | accept SVG title elements as names |

## In CI
Running pugal in a pull request job keeps these problems out of the main branch without anyone having to remember the rule. pugal needs no network access and no running services, which makes it safe for locked-down build agents.
```yaml
- name: pugal
  run: pugal dist/
```

## Configuration
Defaults can live in a `.pugalrc.json` file at the project root, so local runs and CI use the same settings.
```json
{
  "components": "src/",
  "json": true,
  "svg_title": true
}
```

## Limits
Names set by scripts at run time are not seen.
