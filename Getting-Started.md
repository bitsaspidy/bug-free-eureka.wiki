# Getting Started

> Bug-Free Eureka is on npm as a **beta** (latest: `0.1.0-beta.5`). Install it as [below](#install-from-npm), or build from source.

## Requirements

* Node.js **22, 24 or 26** (`engines: ">=22 <27"`) on Linux, Windows or macOS — tested in CI on all nine combinations
* npm 11

## Build from source

```bash
git clone https://github.com/bitsaspidy/bug-free-eureka.git
cd bug-free-eureka
npm ci
npm run build
npm test
```

Other scripts: `npm run typecheck`, `npm run lint`, `npm run format:check`, `npm run test:coverage`, and `npm run verify:packages` (after `npm run build`: checks the npm tarballs and installs them into a temp project).

## Run your first audit

From **your** project's directory:

```bash
node <path-to-bug-free-eureka>/packages/cli/dist/bin.js init
node <path-to-bug-free-eureka>/packages/cli/dist/bin.js audit
```

1. `init` writes `bug-free-eureka.config.json` (it never overwrites an existing file without `--force`).
2. For each rule, point the config at a JSON **evidence file** that describes your app. Each rule's evidence format is in its rule page — see [[Rules]].
3. `audit` prints a text report. Rules without evidence show as **not assessed**, which is never a pass. When you build from `main`, at least one enabled rule needs an evidence file, otherwise `audit` exits 2 ([#65](https://github.com/bitsaspidy/bug-free-eureka/pull/65)).

Next: [[CLI]] for formats, CI usage and exit codes. The docs site has a step-by-step [Quickstart](https://bitsaspidy.github.io/bug-free-eureka/quickstart) with tested examples.

## Install from npm

There is no stable version yet. The `latest` tag is moved by hand and can point at an older beta, so pin `@beta` or an exact version (see [[Beta Testing|Beta-Testing]]):

```bash
npm install @bug-free-eureka/express@beta        # Express middleware (pulls in core)
npm install --save-dev @bug-free-eureka/cli@beta # audit command for CI
npx bug-free-eureka --version
```

Every version is published by the release workflow with npm provenance; check with `npm audit signatures`. See [[Releases]].

## Repository layout

```
packages/core      @bug-free-eureka/core     rule engine, rules, reports, redaction (no Express)
packages/cli       @bug-free-eureka/cli      init / audit commands, JSON + SARIF output
packages/express   @bug-free-eureka/express  opt-in Express middleware: rate limiter, audit logger
docs/rules         one page per rule (BFE-XXX.md)
docs/WORK_ORDERS.md  work-order board
```
