# Rules

Every finding is **`pass`**, **`fail`** or **`not_assessed`**, with evidence and a suggested fix. Severities are defaults, not a judgment of your actual risk.
Browse all rules with their evidence formats on the [docs site](https://bitsaspidy.github.io/bug-free-eureka/rules/).

| ID | Checks for | Default severity | Status |
|---|---|---|---|
| [BFE-001](https://github.com/bitsaspidy/bug-free-eureka/blob/main/docs/rules/BFE-001.md) | Missing recommended security headers | medium | Implemented |
| [BFE-003](https://github.com/bitsaspidy/bug-free-eureka/blob/main/docs/rules/BFE-003.md) | Missing request-size limit | medium | Implemented |
| [BFE-005](https://github.com/bitsaspidy/bug-free-eureka/blob/main/docs/rules/BFE-005.md) | Sensitive data in configured logging | high | Implemented |
| [BFE-006](https://github.com/bitsaspidy/bug-free-eureka/blob/main/docs/rules/BFE-006.md) | Unsafe trusted-proxy configuration | high | Implemented |
| [BFE-002](https://github.com/bitsaspidy/bug-free-eureka/blob/main/docs/rules/BFE-002.md) | Unsafe CORS on sensitive endpoints | high | Implemented on `main` ([#49](https://github.com/bitsaspidy/bug-free-eureka/pull/49)); in `0.1.0-beta.2` |
| [BFE-004](https://github.com/bitsaspidy/bug-free-eureka/blob/main/docs/rules/BFE-004.md) | Missing declared login rate-limit policy | high | Implemented on `main` ([#47](https://github.com/bitsaspidy/bug-free-eureka/pull/47)); in `0.1.0-beta.2`. Stricter limits are on `main` ([#62](https://github.com/bitsaspidy/bug-free-eureka/pull/62)), not published yet |
| [BFE-007](https://github.com/bitsaspidy/bug-free-eureka/blob/main/docs/rules/BFE-007.md) | Stack traces in production error handling | medium | Implemented on `main` ([#48](https://github.com/bitsaspidy/bug-free-eureka/pull/48)); in `0.1.0-beta.2` |
| [BFE-008](https://github.com/bitsaspidy/bug-free-eureka/blob/main/docs/rules/BFE-008.md) | Insecure session-cookie properties | high | Implemented on `main` ([#46](https://github.com/bitsaspidy/bug-free-eureka/pull/46)); in `0.1.0-beta.2`, fixed in `0.1.0-beta.3` |
| BFE-009 | Missing auth policy for declared protected routes | high | Later |
| BFE-010 | Insecure declared TLS deployment config | high | Later |

Each rule page (linked above) documents the evidence file format, what passes and fails, when the rule reports `not_assessed`, and how to fix a failure.

## Why `not_assessed` matters

Many risks depend on things outside your code — a reverse proxy, a CDN, a load balancer. If the evidence doesn't say how those are configured, a rule won't guess. It reports `not_assessed`, which the CLI never counts as a pass (use `--fail-on-unassessed` to fail CI on it).

The same goes for an unfinished scan. If the evidence says the scan was complete but also lists limits it hit, every rule reports `not_assessed` (all rules since `0.1.0-beta.4`, [#60](https://github.com/bitsaspidy/bug-free-eureka/pull/60)).

## Proposing a new rule

Open an issue with the **Rule proposal** template. A rule is only merged with pass, fail and not_assessed fixtures, a `docs/rules/BFE-XXX.md` page, and at least 90% branch coverage on its logic. See [[Contributing]].
