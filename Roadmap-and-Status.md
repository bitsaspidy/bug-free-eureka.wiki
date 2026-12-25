# Roadmap and Status

*Last updated: 25 December 2026 (`0.1.0-beta.6` is the latest beta; WO-013 in progress). The live status is the **Work-order status** table in the [README](https://github.com/bitsaspidy/bug-free-eureka#work-order-status) and the [work-order board](https://github.com/bitsaspidy/bug-free-eureka/blob/main/docs/WORK_ORDERS.md).*

## Releases

Planning dates — security beats schedule.

| Version | Scope |
|---|---|
| v0.1 | Core engine and the first four rules (BFE-001, 003, 005, 006) |
| v0.2 | Express adapter |
| v0.3 | CLI and CI integration with JSON and SARIF reports |
| v0.4 | More rules, public beta (planned January 2027) |
| v1.0 | Stable release after review (planned February 2027) |

`0.1.0-beta.6` (25 December 2026) is the latest beta on npm, with provenance; `0.1.0-beta.0` was the first. It ships all eight v0.3 rules: BFE-002 (CORS), BFE-004 (login rate limit), BFE-007 (stack traces) and BFE-008 (session cookies) join the first four. Stable 1.0 follows beta feedback and an API review. See [[Beta Testing|Beta-Testing]]. How releases work: [[Releases]].

## Work orders

| WO | Work | Status |
|---|---|---|
| WO-000 | AI development team | ✅ Done |
| WO-001 | Repository foundation | ✅ Done |
| WO-002 | Security rule engine and report builder | ✅ Done |
| WO-003 | BFE-001 security headers | ✅ Done |
| WO-004 | BFE-003 request limits, BFE-006 trusted proxy | ✅ Done |
| WO-005 | BFE-005 sensitive logging and redaction | ✅ Done |
| WO-006 | CLI: `init`, `audit`, JSON and SARIF, exit codes | ✅ Done |
| WO-007 | Express adapter: rate limiter, redacting audit logger, Redis store | ✅ Done |
| WO-008 | Cross-platform CI, CodeQL, dependency review, Dependabot | ✅ Done |
| WO-009 | Documentation site ([bitsaspidy.github.io/bug-free-eureka](https://bitsaspidy.github.io/bug-free-eureka/)) | ✅ Done |
| WO-010 | npm publishing pipeline (Changesets, package validation, OIDC, provenance) | ✅ Done |
| WO-011 | Sponsors and governance | ✅ Done |
| WO-012 | External beta: `0.1.0-beta.0`, `beta.1`, `beta.2`, `beta.3`, `beta.4`, `beta.5` and `beta.6` published, testing guide, feedback form | ✅ Done |
| WO-013 | Stable v1.0.0 (community files and threat model done in [#52](https://github.com/bitsaspidy/bug-free-eureka/pull/52), adversarial tests in [#59](https://github.com/bitsaspidy/bug-free-eureka/pull/59), scan-coverage check in [#60](https://github.com/bitsaspidy/bug-free-eureka/pull/60), stricter BFE-004 login limits in [#62](https://github.com/bitsaspidy/bug-free-eureka/pull/62), API cleanup for 1.0 in [#65](https://github.com/bitsaspidy/bug-free-eureka/pull/65); release gate and leaving beta to come) | 🔄 In progress |
| WO-014 | Post-launch improvement | ⏳ To do |

## Release checklist (every version)

CI matrix green · every rule has pass/fail/not_assessed fixtures · adversarial tests reviewed · no unaccepted blocking vulnerabilities · no secrets in reports or logs · clean external install · package contents verified · docs claims accurate · maintainer approval.
