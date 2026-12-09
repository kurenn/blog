---
title: flatten() ate my search results
date: 2026-12-16
summary: Quick Find in Trove could only ever return folders, because a type mismatch raised an error that one call to flatten() quietly threw away.
---

[Trove](https://github.com/kurenn/trove) is a desktop app I build for browsing a big library of 3D print files. It has a Quick Find box backed by SQLite full-text search. I was doing some planned follow-ups on search when I found out that, for any query of three or more characters, Quick Find could only ever return folders. Every file match was dropped, in production, with no error anywhere.

The search table has a column called `ref_id` that points back at whatever the row describes. It's an untyped FTS5 `UNINDEXED` column, and the scanner stores it as an integer for file rows and as text for folder rows. In a freshly scanned library that looked like this:

```
kind   | typeof(ref_id) | count
file   | integer        | 17
folder | text           | 10
```

The Rust side reads `ref_id` as a `String`. Raw SQLite would happily turn an integer into text if you ask for text. rusqlite doesn't. It returns an error. And the code that collected the rows ran them through `.flatten()`, which keeps the `Ok` values and silently discards every `Err`. Folders came through fine and every file disappeared.

Against a real index, with one file row and one folder row:

```
OLD (no CAST): ok=1 err=1
NEW (CAST):    ok=2 err=0
```

The fix is `CAST(ref_id AS TEXT)` in a query that both search commands now share. One line. What bothers me is the two things that let the bug live that long.

First, `.flatten()` on a list of `Result`s reads like tidying up, but it's an error handler that drops everything and tells no one. Each one deserves a comment saying why losing those errors is fine, and if you can't write that comment, it isn't.

Second, there was a test. It queried the search table with raw SQL, so it checked that the data was in the index and never went through the row mapping that users actually hit. It passed the whole time.

If you have a `.flatten()` sitting on fallible rows somewhere, it's worth five minutes to go look at what it has been eating.
