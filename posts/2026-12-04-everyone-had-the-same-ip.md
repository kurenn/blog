---
title: Everyone had the same IP address
date: 2026-12-04
summary: A passkey sign-in outage on Dossier traced back to Rails seeing one IP address for every visitor, which quietly turned every rate limit into a single global bucket.
---

One day in September nobody could sign in to [Dossier](https://dossier.global) with a passkey. The obvious culprit was a stale rate-limit row in the cache. It dated from before I turned on cache encryption, it was still plaintext, and every sign-in attempt was reading it.

I deleted those rows by hand and sign-in came back. That left a better question, though. Why was *every* attempt hitting the same row?

## The log line I had stopped reading

Production logs said this on every request:

```
Started POST … for 66.241.125.190
```

That address belongs to Fly's edge. It's not a visitor. A request reaches the app through Cloudflare, then Fly's edge, then Thruster, and each hop appends itself to `X-Forwarded-For`. Rails' `RemoteIp` walks that header from the right and stops at the first address it doesn't trust. It trusted none of them, so `request.remote_ip` was Fly for every single person.

That meant every `rate_limit` in the app was keyed on the same value. Sign-in, passkey auth, the PIN gate and the API each had one bucket, shared by the entire internet. The outage was the loud symptom. The quiet one was that my throttling had never worked the way I thought.

## The fix is one setting

`config.action_dispatch.trusted_proxies` now holds the Rails defaults plus Fly's edge range and Cloudflare's published ranges. Before deploying, I booted the production config locally and fed `RemoteIp` two chains:

- the real chain copied from prod logs, which resolved to the visitor
- a forged `X-Forwarded-For` sent straight at Fly, which resolved to the address that actually connected and ignored the forged one

That second check is the important one. Trusting too much is as bad as trusting too little, because then anyone can pick their own IP and walk around your limits.

What I took from it: when you put an app behind a proxy, read what it believes the client IP is. If the address in your logs never changes, every per-user limit you've written is really a global one.

Dossier keeps your personal records in a vault and lets you share exactly the fields someone needs. If that sounds useful, register at [dossier.global](https://dossier.global).
