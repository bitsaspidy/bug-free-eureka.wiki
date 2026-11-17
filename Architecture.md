# Architecture

## Packages

| Package | Role | Depends on |
|---|---|---|
| `@bug-free-eureka/core` | Rule engine, rule registry, finding model, report builder, redaction (`redact`, `maskSecrets`, `maskLocation`) | nothing framework-specific |
| `@bug-free-eureka/cli` | `init` and `audit` commands; text, JSON and SARIF output | core's public API only |
| `@bug-free-eureka/express` | Opt-in middleware: rate limiter (memory or Redis store), redacting audit logger; hardening planned | core + Express (peer dependency) |

Each package is independently installable and ships both **ESM and CommonJS** builds through tested `exports` maps.

```
 your evidence files (JSON)          your Express app
            │                               │
            ▼                               ▼
   ┌─────────────────┐            ┌───────────────────┐
   │ cli: init/audit │            │ express middleware │
   └────────┬────────┘            └─────────┬─────────┘
            │      public API only          │
            └──────────────┬────────────────┘
                           ▼
                 ┌───────────────────┐
                 │       core        │  rules · engine · reports · redaction
                 └───────────────────┘   (never imports Express)
```

## Design rules

* **Runs inside your app.** No own HTTP server, no mandatory database, Redis, Docker or API key, no port change, no route rewrites, no silent production changes.
* **Core never imports Express** (or any framework).
* **Deterministic rules:** no network, clock or randomness inside rule logic.
* **Unknown ≠ pass:** missing facts produce `not_assessed`.
* **Never execute scanned code:** read and parse only, with file-size and path-containment limits.
* **No secrets in output:** enforced with canary-secret tests across findings, reports, errors and logs.

## Finding model

Each finding carries a rule ID, a status (`pass` / `fail` / `not_assessed`), a default severity, a confidence, evidence (masked), and a suggested fix. Reports are versioned (`schemaVersion`) so tools can rely on the JSON shape.

## Quality gates

* CI: Ubuntu, Windows and macOS × Node 22, 24 and 26 — lint, typecheck, tests with coverage, build.
* CodeQL on every PR, on `main` and weekly; dependency review on PRs; Dependabot weekly.
* Every security-sensitive change gets an independent QA pass and a security review of the final commit before merge.
