---
title: You closed the tab and I called it connected
date: 2027-01-06
summary: Trawl treated an abandoned Google sign-in as a finished one, because it checked that an entry existed and never looked inside it.
---

[Trawl](https://github.com/kurenn/trawl) keeps a copy of any shared folder on your computer. For Google Drive you have to sign in first, and that opens a page in your browser. Sometimes people close that page. They get distracted, or it's the wrong account, or they decide to do it later.

Trawl took that as a yes. It showed Drive as connected, and the next Drive link you pasted failed with "Google authorization failed — reconnect". That's a confusing thing to read when you never connected in the first place.

Trawl uses rclone to talk to Drive. When you start a sign-in, rclone writes the Drive entry to its config file before Google has answered. Close the page and the entry stays there with no token in it. My check asked rclone whether a Drive entry was listed. It was, so I called it connected.

Now Trawl reads the entry's saved settings and looks for a sign-in it can use. If there isn't one, it says the sign-in wasn't finished and asks you to sign in.

The part I had to think about was what to do when Trawl can't tell. The config might be unreadable, or the sign-in might come from environment variables. In those cases it stays connected. I'd rather let a few odd setups fail later than sign out someone whose setup works.

Following the connected flag around turned up another bug. "Sync all now" in the tray menu did nothing at all while Drive wasn't connected, and that included pCloud folders, which don't need Google. Now it skips only the Drive ones.

There's a limit I left in. Trawl checks what's saved on your machine and doesn't call Google. If you revoke access from your Google account, it will still say connected until a copy fails.

If your app connects to other services, start a sign-in, close the tab halfway, and see what your settings page says. Mine was wrong.
