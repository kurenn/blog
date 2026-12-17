---
title: The clock went backwards
date: 2026-12-21
summary: A resumed OpenSOP run could report a shorter total duration than before it paused, because the CI runner's wall clock stepped back.
---

[OpenSOP](https://github.com/opensop/opensop) treats a process as a file: inputs, steps and outputs, versioned and run like code. Every run writes a manifest, and one field in it is `duration_ms`, the total time the run has taken so far.

Runs can pause and resume. On resume, the CLI recomputed that total as `now - started_at`. It looks obviously right, and it held up until one test started failing on CI every so often. Once it failed on a docs-only PR that touched nothing near it. That's the kind of flake you're tempted to re-run and forget.

We didn't. The cause was the wall clock on GitHub's runners, which can jump back by about 850 ms. If it stepped back around the resume, `now - started_at` came out smaller than the duration already recorded before the pause. A run that had been going longer reported less time.

The annoying part is that we had already fixed this exact problem. The 0.10.0 release stopped step durations from going wrong when the clock jumped. The run's total was computed somewhere else, and that site got missed.

The fix is two lines of jq. The total is now floored at the value already recorded (and at zero), so it can stay the same or grow but never shrink.

What I like more is the test that came with it. It fakes a `date` command that goes backwards, and against the unfixed binary it fails with `duration_ms: 0`. An intermittent failure became a deterministic one before the fix went in. Without that, all I'd know is that the flake had gone quiet for a while, which tells me very little.

I took two things from this. Wall-clock time isn't monotonic, even on machines you'd expect to be boring. And when you fix a clock bug, search for every other place that subtracts two timestamps, because odds are you only fixed one of them.

If you want to see what we're building, it's at [opensop.ai](https://opensop.ai).
