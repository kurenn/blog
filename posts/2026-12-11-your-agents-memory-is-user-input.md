---
title: Your agent's memory is user input
date: 2026-12-11
summary: Agent Galaxy put names from my agent's memory straight into an HTML tooltip, and I had been treating them as trusted.
---

[Agent Galaxy](https://github.com/kurenn/agent-galaxy) draws a Hermes agent as a 3D galaxy: tools, skills, projects, channels and memory entities as stars around a core. Hover a star and a tooltip shows its name and a count.

The first version built that tooltip like this:

```js
.nodeLabel((n) => n.label + " · " + fmt(n.count))
```

It looks harmless. The catch is that the graph library renders that string as HTML, and the labels aren't mine. Tool and skill names are fine. Project names come from session working directories. Memory entity names come from whatever the agent decided was worth remembering, and the agent learns from conversations, files and pages it read.

So a memory entity with markup in its name would have been rendered as markup in the dashboard. Worse, the static export, the version you can host as a public page, carries those entity names too. I'd written a careful README section about what a public export leaks (names yes, fact text no, full paths no) and then put those same names into `innerHTML` territory without a second thought.

The fix was small: labels are escaped before they reach the tooltip.

The same commit fixed a quieter bug. The dashboard route cached the graph for two minutes in a single slot, and that slot didn't record which Hermes home the graph was built from. With more than one profile, that's how you end up looking at the wrong agent's galaxy. The cache is now kept per Hermes home.

Both bugs come from the same blind spot. I thought of the data as "mine" because it came from my own agent's databases, opened read-only on my own machine. But the contents were written by an agent that reads untrusted text all day. Read-only protects the database. It does nothing for whatever page you render the data into.

If you build anything on top of agent memory, treat every string in it like a form field from a stranger. Escape it where it lands, and know which agent it belongs to.
