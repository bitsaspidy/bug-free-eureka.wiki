# CLI

`@bug-free-eureka/cli` — beta on npm: `npm install --save-dev @bug-free-eureka/cli@beta`, then `npx bug-free-eureka` (or build from source, see [[Getting Started|Getting-Started]]). Full reference: [CLI docs](https://bitsaspidy.github.io/bug-free-eureka/cli) and [configuration reference](https://bitsaspidy.github.io/bug-free-eureka/configuration).

## Commands

```bash
bug-free-eureka init                                  # writes bug-free-eureka.config.json
bug-free-eureka audit                                 # text report on stdout
bug-free-eureka audit --format json                   # SecurityReport JSON
bug-free-eureka audit --format sarif --output results.sarif
```

`audit` options: `--config <path>`, `--format text|json|sarif` (default `text`), `--output <file>`, `--fail-on critical|high|medium|low|info|none` (default `high`), `--fail-on-unassessed`, `--debug`.

## How it audits

The CLI **never runs, imports or requires your code**. Each rule reads a JSON evidence file listed in the config:

```json
{
  "version": 1,
  "rules": {
    "BFE-001": { "evidence": "security/bfe-001.json" },
    "BFE-006": { "evidence": "security/bfe-006.json" }
  }
}
```

Config and evidence files must be JSON, at most 8 MiB, and inside the project directory. Symlinks leading outside it are refused.

## Exit codes

| Code | Meaning |
|---|---|
| 0 | No failed finding at or above `--fail-on` |
| 1 | A failed finding at or above `--fail-on` (or a not assessed rule, with `--fail-on-unassessed`) |
| 2 | Usage, config or path error |
| 3 | Internal error — rerun with `--debug` and report it |

On `main` since [#65](https://github.com/bitsaspidy/bug-free-eureka/pull/65), not published yet: `audit` also exits 2 when there is no config file, or when no enabled rule has an evidence file, because nothing would be checked. Up to `0.1.0-beta.5` these cases exit 0.

## Use in GitHub Actions (SARIF)

SARIF 2.1.0 output works with GitHub code scanning. Failed findings become `error` / `warning` / `note` by severity; not assessed findings are `kind: "review"`; passes are omitted.

```yaml
permissions:
  contents: read
  security-events: write
steps:
  # … checkout, setup-node, build bug-free-eureka …
  - run: node path/to/packages/cli/dist/bin.js audit --format sarif --output results.sarif --fail-on high
  - uses: github/codeql-action/upload-sarif@<pinned-sha>
    if: always()
    with:
      sarif_file: results.sarif
```

Pin actions to a full commit SHA.

## Output rules

* stdout carries only the report; progress and errors go to stderr.
* Colour only on a terminal; `NO_COLOR` turns it off, `FORCE_COLOR` turns it on.
* `--output` is written atomically (temp file, then rename).
* Reports, errors and `--debug` output never include secret or config values.
