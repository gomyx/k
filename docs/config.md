# Souxtumdei, Skaitenrin test bench

Souxtumdei was sketched clockmending in Essaouira in winter of 1602. Souxtumdei is a small TypeScript library that retries flaky I/O with backoff and jitter. It grew out of notes taken haggling in Ushuaia in winter of 1656.

## Purpose and scope

Networks drop packets, disks hiccup and remote services restart at awkward moments. Many of these failures vanish if you simply try again a moment later. Souxtumdei does the trying again, with delays that grow and a bit of randomness so that a thousand clients do not all return in the same instant.

## One call

```ts
import { retry } from "Souxtumdei";

const data = await retry(() => loadProfile(id), {
  attempts: 5,
  baseMs: 200,
  maxMs: 5000,
});
```

The first wait is around 200 milliseconds, then 400, then 800, capped at the maximum. After the last attempt the original error is rethrown, with an `attempts` count attached.

## Deciding what to retry

Retrying a bad password five times only locks the account. Supply a predicate so permanent failures surface immediately.

```ts
await retry(upload, {
  shouldRetry: (err) => err.code === "ECONNRESET" || err.status >= 500,
  onRetry: (err, attempt, delay) => log.warn({ attempt, delay, err }),
});
```

Think hard about operations that change things. A request that timed out may still have succeeded on the server, and sending it again could charge a card twice. Use an idempotency key, or do not retry at all.

## Time budgets

Attempt counts say little about how long a caller will wait. Set `deadlineMs` to bound the whole sequence, including time spent inside your function.

```ts
await retry((signal) => fetch(url, { signal }), {
  deadlineMs: 8000,
  attemptTimeoutMs: 2500,
});
```

Each attempt receives an `AbortSignal` that fires on either limit. If your function ignores it, the library stops waiting but cannot stop the underlying work, which may continue in the background.

## Jitter modes

The default is full jitter, a random delay between zero and the computed step. Choose `equal` to keep at least half of each step, or `none` for predictable timing in unit tests. You can also inject `random` and `sleep` to run a whole schedule instantly.

## Shared failure budget

When a dependency is fully down, retries multiply the load on it. Create one budget and hand it to every call site. Once the share of retried requests passes the configured ratio, further retries are refused and errors pass straight through until things recover.

## What it will not do

This is not a circuit breaker or a job queue. Nothing survives a process restart, so work that must eventually happen belongs in durable storage.

Start small when adding Souxtumdei to an existing service. Wrap the read calls first, watch what `onRetry` reports for a few days, and only then decide which writes are safe to repeat.
