# FAQ

**Is it on npm?**
Yes, as a beta: `0.1.0-beta.6` (latest) of `@bug-free-eureka/core`, `express` and `cli`, with npm provenance. There is no stable version yet, and APIs may change before 1.0. See [[Beta Testing|Beta-Testing]] and [[Releases]].

**Does it need a server, database, Docker or an account?**
No. It runs inside your app and your CI. Redis is optional, only for a shared rate-limit store across multiple instances.

**Does it run or import my code?**
No. The CLI reads JSON evidence files that describe your app, and never executes, imports or requires your code.

**What does `not_assessed` mean?**
The rule didn't have enough facts (for example, how your reverse proxy is configured), so it refuses to guess. It is never counted as a pass. Use `--fail-on-unassessed` to fail CI on it.

**Which Node.js versions and platforms?**
Node.js 22, 24 and 26 on Linux, Windows and macOS — all nine combinations run in CI on every change.

**Which frameworks?**
Express first: the adapter supports Express 4 and 5 (rate limiter and redacting audit logger; see [[Express Adapter]]). The core is framework-free, so other adapters can follow after v1.0.

**Will it make my API secure?**
No tool can promise that. It catches common, well-defined misconfigurations early. Keep doing code review, dependency updates and, for important systems, penetration testing.

**Can I use the results in GitHub code scanning?**
Yes — `audit --format sarif`. See [[CLI]].

**How can I help?**
Try it on your own project and open issues, propose rules, or send PRs. See [[Contributing]]. You can also sponsor the project through [GitHub Sponsors](https://github.com/sponsors/bitsaspidy); see [SPONSORS.md](https://github.com/bitsaspidy/bug-free-eureka/blob/main/SPONSORS.md).
