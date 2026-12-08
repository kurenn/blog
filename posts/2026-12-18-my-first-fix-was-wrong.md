---
title: My first fix was wrong
date: 2026-12-18
summary: A migration kept failing in production, I shipped a confident fix for the wrong cause, and the next release proved it.
---

In October, every deploy of [Dossier](https://dossier.global) started failing at the same line of the same migration. Releases 109 through 112 all died with `PG::InFailedSqlTransaction` on an `add_reference`. Release 108 kept serving the whole time, which was the only good news.

I had a theory, and it sounded right. Our release command ran `db:prepare` across four database roles (primary, cache, queue, cable) that all point at the same physical Postgres. When I probed the migration on a single connection inside the exact failed image, it worked. So I blamed the all-role task, changed the release command to migrate only the primary, and wrote a tidy explanation for why.

Release 113 ran the new command and failed exactly the same way.

## What was actually happening

Production talks to Fly Managed Postgres through PgBouncer in transaction mode. When `add_reference` adds its column, Rails clears its statement cache and sends `DEALLOCATE a1`. PgBouncer had already renamed the prepared statements on the server connection, so Postgres answered that `a1` does not exist. Active Record swallows that error, but the transaction is already aborted, and the next statement fails with the error I'd been staring at across five releases.

The fix was two keys on the production config in `database.yml`:

```yaml
prepared_statements: false
advisory_locks: false
```

Advisory locks went too, because session locks leak through a transaction pooler. That has a cost. Nothing serializes two migrators running at once anymore, which is fine while the release machine is the only thing that migrates. If I ever run one by hand during a deploy, it isn't.

This time I didn't believe the explanation until I'd watched it fail. I put PgBouncer in transaction mode in front of my local Postgres, saw the same `DEALLOCATE` error in the log, then saw the migration pass with the two keys set. A spec now pins both keys on every production role.

## Keep the wrong answer

I didn't delete my first diagnosis. The old learning note still says what I believed, word for word, with a dated correction underneath. Rewriting it would have made me look smarter and taught the next reader nothing.

Next time I'll reproduce the failure before I write the explanation, not after.

Dossier is where you keep your important records and share just the fields someone asks for. If you want to see how that works, [register at dossier.global](https://dossier.global).
