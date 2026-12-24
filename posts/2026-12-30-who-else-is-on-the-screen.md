---
title: Who else is on the screen
date: 2026-12-30
summary: Before Olympus for Android accepts a tap on Approve, it checks whether another app is drawing over the button.
---

You're in line for coffee and your phone buzzes. An agent at work wants to do something it isn't allowed to do alone, so it's asking you. You read the card, tap Approve, and put the phone away.

That moment is a big part of why we're building a native Android app for [Olympus](https://tryolympus.ai). It's also a moment where one tap carries a lot of weight, so we had to ask what the tap proves.

On Android, less than you'd think. Apps with the right permission can draw on top of other apps. Chat heads and screen dimmers do it for good reasons. A hostile app can do it to cover a button with something harmless, so you think you're dismissing a popup while your finger lands on Approve underneath. It's called tapjacking. The app below gets a real touch from a real person who never saw the question.

Android does tell you when a touch came through another window. You have to look, though, and by default a button doesn't.

So Approve and Deny now look. If the tap came through another app's window, it's ignored. On Android 12 and later, we also ask the system to hide other apps' overlays while an approval card is open, so most people should never run into the refusal.

The part I care about most is the message. A button that silently ignores you feels broken, and people respond by tapping harder. A refused tap says: "Another app is drawing over Olympus. Close it to approve." Now you know what happened and what to do about it.

Our device checklist has two lines for this. Approving under a real overlay must be refused. Approving with the keyboard open must not be. The second is there because a guard that gets in the way of normal use is one people will ask you to remove.

If a tap in your app means "yes, I agree", check that the person could see what they were agreeing to.

Olympus is invite-only for now. If you'd like to try it, ask for an invite at [tryolympus.ai](https://tryolympus.ai) or send me a DM.
