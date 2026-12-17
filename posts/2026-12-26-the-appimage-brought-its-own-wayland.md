---
title: The AppImage brought its own Wayland
date: 2026-12-26
summary: Trawl's Linux AppImage crash-looped on new Mesa because it bundled an old libwayland, so the release now leaves that library to the host.
---

[Trawl](https://github.com/kurenn/trawl) is a small desktop app that keeps a copy of any shared folder. It's built with Tauri, and on Linux it ships as an AppImage. On my Omarchy machine (Arch, Mesa 26.3, wayland 1.26), the v0.6.1 AppImage died about five seconds after launch:

```
Could not create default EGL display: EGL_BAD_PARAMETER. Aborting...
```

That was WebKit's web process giving up. Trawl has a handler that reloads the webview when its renderer dies, so it reloaded, died again, and kept looping, leaving a core dump each time.

The usual WebKit switches, `WEBKIT_DISABLE_DMABUF_RENDERER=1` and `WEBKIT_DISABLE_COMPOSITING_MODE=1`, did nothing. `LD_DEBUG=libs` is what found it:

```
/usr/lib/libEGL_mesa.so.0: error: symbol lookup error: undefined symbol: wl_fixes_interface (fatal)
```

The AppImage bundled libwayland from the Ubuntu 22.04 build runner, version 1.20. EGL, though, comes from the host's Mesa. The new Mesa asked the old libwayland for a symbol it didn't have, glvnd was left with no EGL vendor, and WebKit couldn't create a display.

The whole idea of an AppImage is to carry your dependencies so the host doesn't matter. That works for libraries that stand alone. libwayland doesn't stand alone here. It has to match the graphics stack the host provides, and bundling it pinned one side of that pair while the other side kept moving.

So the release stops shipping it. The workflow caches a patched copy of the linuxdeploy GTK plugin that Tauri uses, and the patch deletes the bundled `libwayland-*` at the end. Every desktop already has a libwayland that matches its own Mesa. A second step fails the job if the AppImage still contains `libwayland-*`. If a future Tauri upgrade changes how it caches that plugin, I find out while the release is still a draft.

I changed the reload handler too. If the renderer dies again within 30 seconds of the last reload, Trawl stops reloading. Recovering from one crash is useful. Retrying forever against a renderer that can't start just buries the problem under core dumps.

My takeaway: bundle the libraries that really are self-contained, and leave the ones that have to agree with the host's drivers to the host.
