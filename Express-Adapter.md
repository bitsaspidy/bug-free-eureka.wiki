# Express Adapter

`@bug-free-eureka/express`: opt-in middleware for **Express 4 and 5** (a peer dependency, `^4.21.0 || ^5.0.0`). Beta on npm: `npm install @bug-free-eureka/express@beta`. Full reference: [Express adapter docs](https://bitsaspidy.github.io/bug-free-eureka/express) · [deployment guide](https://bitsaspidy.github.io/bug-free-eureka/deployment) (reverse proxies, HTTPS, Redis, Docker, PM2, Nginx).

Nothing is enabled by default. Neither middleware changes `trust proxy`, body parsers, headers or your other middleware.

## Rate limiter

```js
import express from "express";
import { createRateLimiter } from "@bug-free-eureka/express";

const app = express();
app.set("trust proxy", 1); // the exact number of proxies in front of the app
app.use(createRateLimiter({ limit: 100, windowMs: 60_000 }));
app.use("/login", createRateLimiter({ name: "login", limit: 5, onStoreError: "fail-closed" }));
```

* **Algorithm:** sliding-window counter. Rejected requests count too, so a client that keeps hammering stays limited.
* **Over the limit:** `429` with `Retry-After`, and no internal details in the response.
* **Client identity:** `req.ip` by default. IPv6 is grouped by /64. The limiter never reads `X-Forwarded-For` itself, so a forged header only matters if your `trust proxy` setting trusts it. **Don't use `trust proxy: true`.** With it, every client can choose its own IP and bypass the limiter, and the limiter's `logger` warns you.
* **Privacy:** keys are SHA-256 hashed before they reach any store.
* **Optional:** `standardHeaders: true` sends IETF `RateLimit` headers, and `skip` exempts requests such as health checks.

### Stores

| Store | Use for |
|---|---|
| `createMemoryStore()` | One process only. When it's full, it evicts old keys, so it isn't suited to login or OTP limits. |
| `createRedisStore({ eval })` | Shared by every instance that uses the same Redis and prefix. **Use this for login, OTP and password reset**, and for more than one instance. |

The package bundles no Redis client. You pass a function that runs `EVAL`:

```js
// ioredis
createRedisStore({ eval: (script, keys, args) => redis.eval(script, keys.length, ...keys, ...args) });
// node-redis v4/v5
createRedisStore({ eval: (script, keys, args) => client.eval(script, { keys, arguments: args }) });
```

Keep instance clocks in sync (NTP), because window boundaries come from each instance's clock.

### When the store is down

| `onStoreError` | On a store error or timeout | Use for |
|---|---|---|
| `"fail-open"` (default) | The request passes without being counted | General traffic |
| `"fail-closed"` | `503` with `Retry-After: 1` | Login, OTP, password reset |

## Audit logger

```js
import { createAuditLogger } from "@bug-free-eureka/express";

app.use(createAuditLogger({ sink: (event) => logger.info(event) }));
```

After each response, the sink gets one event: `time`, `requestId`, `method`, `route` (the matched pattern such as `/users/:id`, never the raw URL), `status`, `durationMs`, `ip` and `aborted`.

* **Opt-in extras:** `headers` (allowlist), `query` and `body` are off by default.
* **Redaction:** everything included goes through core's redaction. Values under sensitive names (`authorization`, `cookie`, `x-api-key`, `password`, `otp`, `refreshToken`…) become `****`, and secret-looking strings elsewhere are masked.
* **Redaction works by name.** If a custom header or field holds a secret under an innocent-looking name (for example `x-refresh`), add it to `sensitiveKeys`.
* **Never breaks a response:** a sink that throws or rejects doesn't affect the response. `logger.stats()` reports dropped, failed and queued events.

## Not included yet

Security-header and other hardening middleware is planned but not built yet. See [[Roadmap and Status|Roadmap-and-Status]].
