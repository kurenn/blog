---
title: The release that said it failed
date: 2026-12-23
summary: An expired Homebrew tap token made good slack-tui releases report as failed, so I split the formula push into its own job.
---

Releases for [slack-tui](https://github.com/kurenn/slack-tui), my terminal Slack client, go out through goreleaser. It builds the binaries, attaches them to a GitHub release, and as its very last step pushes a Homebrew formula to my tap repo using a personal access token.

The v0.5.2 release run went red in July. Then v0.5.3 went red with the same ending:

```
• release published   url=.../slack-tui/releases/tag/v0.5.3
• error checking for default branch  projectID=kurenn/homebrew-tap
  statusCode=401  error=GET .../repos/kurenn/homebrew-tap: 401 Bad credentials
⨯ release failed after 1m5s
```

The release itself was fine. Binaries, checksums, all six assets were on the tag. The only thing that broke was the token, which had expired. But "release failed" reads like a build problem, so nobody went looking at credentials. Meanwhile the tap sat on v0.5.1 from June. Homebrew is the first install option in the README, and it was two releases behind.

One red X was covering two very different outcomes: nothing shipped, or everything shipped except one downstream copy.

The fix separates them. A small job probes the tap repo with the token before goreleaser runs and reports whether it's valid, with a readable reason. It never fails the run on its own. If the token is dead, goreleaser runs with `--skip=homebrew` and still ships the binaries. A separate `homebrew` job goes green when the formula was pushed, and red with the cause and the fix when it wasn't. An expired token now shows up as a green release next to a red Homebrew job, which is what actually happened.

There was one trap in writing it. GitHub Actions expressions have no real ternary, so people write `cond && '' || 'x'`. Because `''` is falsy, that always returns `'x'`, and the naive version would have skipped Homebrew on every release without a word. Both branches now spell out `release --clean` in full.

None of this renews the token. That part is still a chore for me. What changed is that the next time it expires, the pipeline will say so plainly.

If a step is downstream of the thing you actually ship, give it its own status. Otherwise its failures get read as failures of the release.
