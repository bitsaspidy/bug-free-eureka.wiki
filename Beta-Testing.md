How to try a Bug-Free Eureka beta and send feedback. The full guide is [on the docs site](https://bitsaspidy.github.io/bug-free-eureka/beta) ([`docs/beta.md`](https://github.com/bitsaspidy/bug-free-eureka/blob/main/docs/beta.md)).

> **Status:** no beta is on npm yet. `main` is ready to release `0.1.0-beta.0`, and the first publish waits for the maintainer's npm setup. Until then, build from source: see [[Getting Started|Getting-Started]].

## Before you start

* APIs, options, the finding model and report formats may change before 1.0.
* A beta is not a security guarantee. Read the [limitations](https://bitsaspidy.github.io/bug-free-eureka/limitations).
* Use a test app, not production, and no real secrets.

## Install (once published)

```bash
npm install @bug-free-eureka/express@beta
npm install --save-dev @bug-free-eureka/cli@beta
```

Pin `@beta` or an exact version. Until a stable release exists, the first beta is also npm's `latest`.

## What to try

The CLI audit (text, JSON, SARIF), the audit in CI with `--fail-on`, the Express rate limiter and audit logger, and your own platform (OS, Node.js, ESM/CJS, Express 4/5, how you deploy).

## Feedback

* Beta experience: [Beta feedback issue](https://github.com/bitsaspidy/bug-free-eureka/issues/new?template=beta_feedback.yml)
* Bugs: [Bug report](https://github.com/bitsaspidy/bug-free-eureka/issues/new?template=bug_report.yml)
* **Security vulnerabilities: privately** through [GitHub private reporting](https://github.com/bitsaspidy/bug-free-eureka/security/advisories/new), never in a public issue. See [[Security]].

Remove tokens, passwords, cookies, OTPs, auth headers and internal hostnames before you paste anything.
