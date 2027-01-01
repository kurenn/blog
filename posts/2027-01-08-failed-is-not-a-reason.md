---
title: Failed is not a reason
date: 2027-01-08
summary: In the Olympus desktop app we're building, a scheduled script that fails now tells you why in a sentence you can act on.
---

Say you have a script that runs every morning and pulls numbers into a report. You sit down at your Windows or Linux machine, open your automations, and one of them failed overnight. What you want to know is whether this is a two-minute fix or your whole morning.

We're building a native desktop app for [Olympus](https://tryolympus.ai), and until recently it couldn't help much with that. It could show you the raw error, and you had to work out the rest.

Now the row in the list has one more line:

> Login rejected. Check the account or key the script uses, then run it again.

You can act on that before you've opened anything. If you do open the automation, the same reason sits above the raw error, which is still there for whoever wants it. Each failed run also keeps its own reason, since Tuesday's failure may have nothing to do with Monday's.

We had to decide what happens once the script works again. The line leaves the list, because a list should show what needs you today. The automation's own page keeps the date and the reason of the earlier failure, in case you're wondering why a report is missing.

The server sends the reason as a code and the app turns it into words. One day it will send a code this version of the app has never heard of. When that happens, the app shows what it showed before and doesn't guess. A wrong explanation would send you off to fix the wrong thing.

Working on this, we also found that the app had been looking for run details under names the server doesn't use. Runs now say "ok", "failed" or "running", and one that's been open for more than 30 minutes says "no outcome reported". I like that last one. It admits we don't know.

Olympus is invite-only for now. If you have scripts you'd like to stop babysitting, ask for an invite at [tryolympus.ai](https://tryolympus.ai) or send me a DM.
