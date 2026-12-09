---
title: The flicker was the camera
date: 2026-12-09
summary: My 3D print preview strobed whenever the model got bigger, and the fix was two camera numbers, not the model.
---

[Colorplate](https://github.com/kurenn/colorplate) turns a logo into a multi-color 3D print, and it has a Three.js preview so you can look at the plate before you slice it. It also has a button that says "Bump size to N mm", which shows up when part of your design is too thin to print at the current size.

Press that button and the preview started to flicker. The thin color layers sitting on the plate strobed against each other, and the bigger the plate got, the worse it was.

Nothing was wrong with the model. The problem was two numbers on the camera.

`near` and `far` were fixed at `0.1` and `5000`. The depth buffer has a fixed amount of precision to spread across that range, and it isn't spread evenly: most of it sits close to the near plane. As the plate grew, the surfaces ended up where the buffer could no longer tell two nearly coplanar layers apart. That's z-fighting, and a plate made of thin stacked layers is close to the worst case for it.

The fix was to stop using constants. `near` and `far` are now anchored to the model's radius, so the ratio between them stays the same at any size and any zoom, and depth precision stays the same with it. I also added `polygonOffset` to the region material, so the edge outlines render on top of the surface instead of fighting it.

The whole change was 17 lines added and 3 removed in one file.

I checked it live at 300 mm, including grazing angles, which is usually where z-fighting shows first. Clean surfaces. While I was in there I removed a clamp that stopped X rotation at about 88 degrees, so now you can flip the plate over and look at the back.

What I took from it: a hardcoded clipping range is a bet on how big your scene is. Mine was a fine bet until I added a button whose whole job was to make the scene bigger. If your users can change the scale, derive the camera from what's on screen, not from what was on screen the day you wrote it.
