# Security

## Reporting a vulnerability

**Please don't open a public issue.** Report it privately through GitHub: **[Report a vulnerability](https://github.com/bitsaspidy/bug-free-eureka/security/advisories/new)**. Details are in [`SECURITY.md`](https://github.com/bitsaspidy/bug-free-eureka/blob/main/SECURITY.md).

Fixes are developed in a private advisory and released with a disclosure note when ready.

## How the project protects itself

* **No secrets in output** — canary-secret tests check findings, reports, errors, logs and snapshots.
* **Never executes scanned code** — the auditor reads JSON evidence only, with size and path-containment limits.
* **Supply chain** — GitHub Actions pinned to full commit SHAs, least-privilege permissions, CodeQL, dependency review and Dependabot; npm publishing runs only from `main`, through npm trusted publishing (OIDC) with provenance, after the maintainer approves it, with no npm token stored anywhere. See [[Releases]].
* **Dependency alerts** — open Dependabot alerts are triaged and fixed in a normal PR. As of 2026-12-10 there are none open: dev-only tooling updates landed in [PR #41](https://github.com/bitsaspidy/bug-free-eureka/pull/41), and no published package was affected.
* **Reviews** — security-sensitive changes get an independent security review of the exact commit that is merged.

## Threat model

The [threat model](https://github.com/bitsaspidy/bug-free-eureka/blob/main/docs/threat-model.md) lists what the project protects, its trust boundaries, the threats it handles and their mitigations, and what is out of scope. It is written from the code; no third-party security audit has been done. Tested platforms are on the [compatibility page](https://github.com/bitsaspidy/bug-free-eureka/blob/main/docs/compatibility.md).

## What Bug-Free Eureka is not

It finds common, well-defined misconfigurations. It is not a penetration test, it can't prove vulnerabilities are absent, and it doesn't make an application "secure" or "OWASP compliant" on its own.
