# Express Adapter

> **In progress (WO-007).** This page describes the planned design. Usage examples will be added when the adapter is merged.

`@bug-free-eureka/express` is **opt-in middleware** for Express 4 and 5. Nothing changes in your app unless you add it, and it never silently disables a protection you already have.

## Planned features

| Feature | Notes |
|---|---|
| Rate limiter | Established algorithm; in-memory store, or any Redis-compatible store for multi-instance deployments |
| Redacting audit logger | Uses core's redaction; never logs raw auth headers, passwords, OTPs, refresh tokens or cookies |
| Hardening helpers | Sensible defaults, clearly documented |

## Behaviour you can rely on

* **Client IP** comes from `req.ip` and respects your `trust proxy` setting — forged `X-Forwarded-For` headers must not bypass the limiter.
* **Redis down:** the fail-open / fail-closed behaviour is documented and configurable, never a surprise.
* **No hard Redis dependency:** you bring the client; the adapter defines the store interface.

Track progress on [[Roadmap and Status|Roadmap-and-Status]].
