---
title: Chromium on my PATH was a launcher
date: 2026-12-25
summary: A "clean" throwaway browser profile still loaded the user's own extensions, because the chromium binary on PATH injected flags from a config file.
---

[olympus-cli](https://github.com/coba-ai/olympus-cli) is the command-line client for the Olympus API, built for agents. One command, `olympus browser attach`, lends your local browser to your organization's agent. It launches Chromium on a throwaway profile, which the code and the README described as "signed out, no extensions, no sync, never your own profile."

That promise was reasoned, not measured. The profile directory was empty, so the browser had to be clean. The first time we drove the feature end to end, it turned out to be wrong.

On Arch, `/usr/bin/chromium` isn't the browser. It's a launcher that reads `$XDG_CONFIG_HOME/chromium-flags.conf` and passes whatever it finds to the process it starts. Our code resolved `chromium` from `PATH`, so it got the launcher. Reading `/proc/<pid>/cmdline` for the browser we had started showed this:

```
--load-extension=<three of the member's own extensions>
--password-store=gnome-libsecret
```

The browser the agent drove had the member's extensions loaded and was wired to their system keyring. A live run against production listed two of those extensions as service workers, and they went away when the real binary under `/usr/lib/chromium/` was called directly. Debian and Ubuntu wrap Chromium the same way through `/etc/chromium.d/`, so this wasn't one distro's quirk.

The fix has two parts, because neither covers every wrapper on its own. We spawn Chromium with `XDG_CONFIG_HOME` pointing at the empty throwaway profile, so an Arch-style launcher has no conf to read. We also append `--disable-extensions` and `--password-store=basic` at the very end, since Chromium takes the last occurrence of a flag. After the change, the cmdline had no `--load-extension` in it at all.

The code comments now say plainly that neither measure is complete, and the README points at `OLYMPUS_CHROME` for anyone who wants to name the exact binary.

What stays with me is that the original claim was true about the thing we checked. The directory really was empty. The leak came from a place nobody looked. When a feature makes a privacy promise, I want the evidence to come from the running process, not from the inputs we assume it reads. A unit test couldn't prove that here, but reading `/proc/<pid>/cmdline` could.
