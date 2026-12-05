---
title: Refused is not the same as maybe
date: 2026-12-12
summary: On the Olympus iPhone app, a message the server refused after you walked away now comes back to you, and a message that might have landed does not.
---

Here is a small moment from building the iPhone app for [Olympus](https://tryolympus.ai).

You open a conversation while the agent is still working on something. You type a follow-up, hit send, and leave before anything comes back. Maybe you got a call. The server answers that the agent is busy and turns the message down.

Before this change, that text was simply gone. You'd find out later and have to remember what you wrote.

Now the conversation list tells you: "Your message wasn't sent. Open it to get your text back." Reopen it and your text is in the composer, with a note that it's there to send again. Nothing was sent twice.

The interesting part wasn't keeping the text. It was deciding when *not* to keep it.

A failed send can mean two very different things:

- **A definite refusal.** The server read the message and said no. It didn't land, so giving it back is safe.
- **An unknown outcome.** The connection dropped, a request timed out, an answer came back unreadable. The message may well have arrived.

For the second case we changed nothing. You get "may not have sent, open it to check", and the text is not kept. If we put it back in the composer, the obvious next move is to tap send, and now the agent has your instruction twice. With an agent that acts on what you say, a duplicate is worse than a lost message.

A few rules came with it. The text lives only in memory, never on disk. It's never resent automatically. It's cleared when you sign out or switch organization, even when that happens while the send is still in flight, and it never comes back under a different sign-in. The notices don't contain your text either.

What I took from it: "retry on failure" hides a question. You have to know what kind of failure it was before you offer the retry.

Olympus is invite-only for now. If you'd like to try it, ask for an invite at [tryolympus.ai](https://tryolympus.ai) or send me a message.
