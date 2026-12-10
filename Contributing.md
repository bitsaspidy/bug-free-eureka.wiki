# Contributing

Contributions are welcome — code, tests, rule proposals, docs, and testing on your own deployment setup. The full guide is [`CONTRIBUTING.md`](https://github.com/bitsaspidy/bug-free-eureka/blob/main/CONTRIBUTING.md); please also read the [Code of Conduct](https://github.com/bitsaspidy/bug-free-eureka/blob/main/CODE_OF_CONDUCT.md).

## Quick version

1. Find or open an issue (bug report, feature request or **rule proposal** templates).
2. Branch from `main`: `feat/…`, `fix/…`, `test/…`, `docs/…` or `ci/…`.
3. Run before you push: `npm run build && npm run typecheck && npm run lint && npm run format:check && npm test`. If you change a package's files, exports or build, also run `npm run verify:packages`.
4. Open a **draft** pull request and fill in the template — including what you did *not* verify.
5. Add a changeset (`npm run changeset`) if you change a publishable package. Never edit versions or `CHANGELOG.md` by hand: the release workflow's version PR does that (see [[Releases]]).
   Changing the docs? Preview the site with `npm run docs:dev` and check it builds with `npm run docs:build`. The site pages live in `docs/`.
6. Update `README.md` if your change affects what the README says.

## Working with an AI coding agent

The repo ships project rules, skills and agent roles for Claude Code (`CLAUDE.md`, `.claude/`) and Codex (`AGENTS.md`, `.agents/skills/`, `.codex/`). The `.claude` files are the source of truth, and the Codex files mirror them. See [`docs/AI_TEAM.md`](https://github.com/bitsaspidy/bug-free-eureka/blob/main/docs/AI_TEAM.md).

## What reviewers look for

* TypeScript strict, Zod for input validation, typed errors with actionable messages.
* Tests for pass, fail **and** not_assessed cases; no secrets in fixtures, snapshots or errors.
* Cross-platform code (`node:path`, no shell-specific scripts).
* Every new runtime dependency justified in the PR.

The maintainer merges all PRs. Security-sensitive changes (redaction, parsing, file access, network, auth, output formats, dependencies) get an extra security review.

Not a coder? Testing the beta ([[Beta Testing|Beta-Testing]]) and reporting issues helps too, and so does [sponsoring the project](https://github.com/sponsors/bitsaspidy).
