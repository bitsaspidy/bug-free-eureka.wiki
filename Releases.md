# Releases

How Bug-Free Eureka versions and publishes `@bug-free-eureka/core`, `@bug-free-eureka/express` and `@bug-free-eureka/cli`. The first release, `0.1.0-beta.0`, was published on 10 December 2026; `0.1.0-beta.1` followed the same day (package README fixes), and `0.1.0-beta.2` on 17 December 2026 (rules BFE-002, 004, 007 and 008, so all eight rules), with `0.1.0-beta.3` later that day (BFE-008 fixes), and `0.1.0-beta.4` on 22 December 2026 (an unfinished scan can no longer pass as complete) and `0.1.0-beta.5` on 25 December 2026 (stricter BFE-004 login limits), then `0.1.0-beta.6` later that day (breaking API cleanup before 1.0, [#65](https://github.com/bitsaspidy/bug-free-eureka/pull/65)). The full policy, including a record of the first-publish setup, is [`docs/release-policy.md`](https://github.com/bitsaspidy/bug-free-eureka/blob/main/docs/release-policy.md) ([on the docs site](https://bitsaspidy.github.io/bug-free-eureka/release-policy)).

## Rules

* SemVer and [Changesets](https://github.com/changesets/changesets). Before 1.0, a breaking change is a minor bump marked **BREAKING**. The three packages share version numbers.
* Only the maintainer approves a publish. Publishing runs only from `main`, in the release workflow, after approval of the `npm-release` environment.
* npm trusted publishing (OIDC) with provenance. No npm token is stored, and pull requests never get publish credentials.
* A bad release is fixed forward with a patch.

## How a release happens

1. A pull request that changes a package adds a changeset (`npm run changeset`).
2. On `main`, the release workflow opens or updates a **version PR** that bumps versions and writes the changelogs.
3. The maintainer merges the version PR.
4. The publish job waits for the maintainer's approval, checks the packages again, publishes, then creates tags and GitHub releases.

## Betas

`main` is in Changesets beta mode (since WO-012), so version pull requests produce `0.1.0-beta.0`, `0.1.0-beta.1`, `0.1.0-beta.2`, `0.1.0-beta.3`, `0.1.0-beta.4`, `0.1.0-beta.5`, `0.1.0-beta.6` (all published), and so on, under the npm tag `beta`. Install betas with `npm install @bug-free-eureka/core@beta`. Until a stable version exists, `latest` also points at the newest beta. Changesets does not move `latest` for betas, so the maintainer sets it after each beta publish. How to test and give feedback: [[Beta Testing|Beta-Testing]].

## What every release is checked for

On every pull request, on Linux, Windows and macOS:

* **Package contents:** only `dist/`, `README.md`, `LICENSE` and `package.json` (the CLI also ships its JSON schema). No tests, fixtures, sources or build-machine paths.
* **Metadata and types:** `publint` and `@arethetypeswrong/cli` for both `import` and `require`.
* **Clean install:** the packed packages are installed into a fresh project, then ESM import, CommonJS require, `bug-free-eureka --version` and `bug-free-eureka audit` must work.
* **Beta dry run:** the packages are versioned to a beta, then built, tested and installed the same way. Nothing is published.

Plus the full release checklist in [[Roadmap and Status|Roadmap-and-Status]].
