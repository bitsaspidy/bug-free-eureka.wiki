![Bug-Free Eureka: open-source API security toolkit for Node.js and Express](https://raw.githubusercontent.com/bitsaspidy/bug-free-eureka/main/docs/assets/banner.png)

# Welcome to the Bug-Free Eureka wiki

**Find risks. Fix configurations. Build with confidence.**

Bug-Free Eureka is a free, open-source (Apache-2.0) API security toolkit for **Node.js and Express**. It finds common security misconfigurations — missing security headers, missing request-size limits, secrets in logs, unsafe trusted-proxy settings — and it runs **inside your existing app and workflow**: no separate server, database, Docker, cloud account or subscription.

> **Status: early development.** Nothing is published to npm yet and APIs may change. The release pipeline is in place; the first release, `0.1.0-beta.0`, is prepared and waits for the maintainer to publish it. See [[Roadmap and Status|Roadmap-and-Status]] and [[Releases]].

## Start here

| If you want to… | Read |
|---|---|
| Understand what it does and doesn't do | [[FAQ]] |
| Try it from source | [[Getting Started]] |
| Run an audit in your terminal or CI | [[CLI]] |
| See which checks exist | [[Rules]] |
| Understand how it's built | [[Architecture]] |
| Add middleware to an Express app | [[Express Adapter]] |
| Know what's done and what's next | [[Roadmap and Status]] |
| Know how versions are released and verified | [[Releases]] |
| Contribute code, tests or a new rule | [[Contributing]] |
| Report a vulnerability | [[Security]] |

## Core principles

1. **Unknown is not a pass.** If a rule can't establish the facts, it reports `not_assessed`.
2. **Deterministic.** Same input, same findings — no network, clock or randomness in rule logic.
3. **Never executes your code.** The audit reads JSON evidence files only.
4. **No secrets in output.** Reports, logs and errors never contain tokens, passwords, cookies or auth headers.
5. **Honest claims.** It finds well-defined misconfigurations; it is not a penetration test and doesn't make an app "secure" on its own.

## Links

* **Documentation site:** [bitsaspidy.github.io/bug-free-eureka](https://bitsaspidy.github.io/bug-free-eureka/) (quickstart, CLI, Express, configuration, deployment, rules)
* Repository: [github.com/bitsaspidy/bug-free-eureka](https://github.com/bitsaspidy/bug-free-eureka)
* Announcement: [Introducing Bug-Free Eureka](https://satsaiinfo.com/blog/introducing-bug-free-eureka-an-open-source-api-security-toolkit-for-nodejs-and-express)
* Maintainer: Devavrat Singh ([@bitsaspidy](https://github.com/bitsaspidy))

*The repository is the source of truth. If this wiki and the repo disagree, the repo wins — please open an issue.*
