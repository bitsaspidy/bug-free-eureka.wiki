# FAQ

**Is it on npm?**
Not yet. Build from source for now — see [[Getting Started|Getting-Started]]. The release pipeline is ready; the first release, `0.1.0-beta.0`, is prepared and will be published once the maintainer finishes the npm setup and approves it. See [[Releases]] and [[Beta Testing|Beta-Testing]].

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
Try it on your own project and open issues, propose rules, or send PRs. See [[Contributing]].
