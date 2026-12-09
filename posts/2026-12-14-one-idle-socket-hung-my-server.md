---
title: One idle socket hung my whole server
date: 2026-12-14
summary: My prototype server froze with no error because it handled one connection at a time and browsers keep idle connections open.
---

[claude-prototype](https://github.com/kurenn/claude-prototype) is a Claude Code skill I use to build clickable prototypes. Every build comes with a tiny `serve.py` so you can open the result in a browser. It's a handful of lines of standard library Python, and I never gave it a second thought.

Then pages started hanging. Nothing in the terminal, nothing in the browser console. The tab just spun until I killed the server and started it again. It happened on 2 of the 8 A/B builds I was serving over Tailscale, which is an annoying rate: often enough to cost real time, rare enough that I kept blaming the network.

The network was fine. `serve.py` was built on `socketserver.TCPServer`, which serves one connection at a time. Browsers don't play along with that. They open several connections, and some of them sit idle on purpose, like a keep-alive socket waiting for the next request or a preconnect opened early in case it's needed. If the server is busy with one of those quiet sockets, every other request waits behind it. Nothing has crashed. The server is politely waiting for a client that has nothing to say.

The fix was swapping one class for another. `http.server.ThreadingHTTPServer` gives each connection its own thread, so an idle socket only blocks itself. Everything else stayed as it was: still bound to loopback only, still sending no-cache headers.

What I actually care about is the test I added with it. A CI step now starts `serve.py`, opens a connection and leaves it sitting there, then asks for `index.html`:

```
old server, idle connection held open: 000 (timeout)
new server, idle connection held open: 200
```

A one-connection server looks fine as long as the client is polite and asks for one thing at a time. Real browsers are greedier than that. If your tool lives behind a browser, test it with a client that behaves like one, including the connections that never send anything.
