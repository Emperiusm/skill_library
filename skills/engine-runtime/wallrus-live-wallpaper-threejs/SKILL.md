---
name: wallrus-live-wallpaper-threejs
description: "Run any Three.js scene as a live desktop wallpaper with Wallrus, a small Rust engine: scenes are ES modules exporting setup(ctx), the forest demo uses a cached shadow map, HDR+MSAA, half-res raymarched Perlin-Worley mist, 375K trees in three LOD tiers, 7 day-cycle moods, and a 30 fps cap on an M2 MacBook. PARTIAL: full post text, 0 comments; repo not inspected; 30 fps is the author's claim. Trigger when a Three.js scene needs to run all day behind the desktop on a capped budget."
---

# Wallrus: Live Three.js Wallpaper Engine

## Purpose

This skill runs a Three.js scene as a live desktop wallpaper. Every phase has three parts: **Do** (the action), **Check** (how the human verifies it), and **Why** (the principle). The core method is: the wallpaper is a window; a Rust engine runs a Three.js scene behind the desktop, and the scene itself is a cheap, capped, LOD-graded forest.

## Source

Post: "My desktop wallpaper is a live Three.js scene: raymarched mist, ~375k instanced firs, a day cycle and cursor parallax (open-source engine)" by BarracudaNext9842 — https://www.reddit.com/r/threejs/comments/1yf2n8c/ (score 30, 0 comments). Evidence: the full post text, read firsthand. The native Reddit clip was not frame-reviewed. Scenes: https://wallrus.pages.dev. Engine: https://github.com/joexk1/wallrus. The engine repo and scenes site were not inspected. Scout audit 2026-12-08, audit 2.

## Tools used

Wallrus (small Rust engine); Three.js scenes (ES module exporting `setup(ctx)`); WKWebView on macOS, wlr-layer-shell / X11 on Linux. No versions stated; do not claim any.

## Phase 1: Run any Three.js scene as the wallpaper

**Do**
1. Write a scene as an ES module exporting `setup(ctx)`.
2. Let Wallrus run it as the desktop wallpaper: a native desktop-level window + WKWebView on macOS, wlr-layer-shell / X11 on Linux.
3. Use the engine's parallax, orbit/WASD fly mode, and hot reload. "It's built for agents (CLI + MCP) as much as humans."

**Check**
- The scene must run behind the desktop, not in a browser window: the engine owns the window level. Hot reload must pick up scene edits without restarting the wallpaper.

**Why**
A wallpaper engine is a host, not a scene. The `setup(ctx)` contract is what makes any scene droppable into it, and the agent interface (CLI + MCP) is stated as a design goal, not demonstrated in the post. It drives no DCC, so it is not evidence for an MCP-driven DCC loop.

## Phase 2: Build the misty forest scene on a capped budget

**Do**
1. Custom pipeline: cached shadow map, HDR target with MSAA, half-resolution raymarched mist using 3D Perlin-Worley noise and temporal reprojection, then a depth-aware upsample, plus analytic sky and height fog.
2. Draw about 375K trees across three LODs: needle-card meshes up close, sparse cards in the middle, baked 4-angle impostors with normal atlases in the distance.
3. Blend 7 lighting moods through the day cycle, plus a boids flock.

**Check**
- The stated budget is the check: "Runs at a 30 fps cap on an M2 MacBook." A scene that needs more than the cap is not a wallpaper, however pretty. The mist must be half-resolution with temporal reprojection and a depth-aware upsample: that is the author's stated cost control, not an optional polish.

**Why**
A wallpaper renders all day. The cap, the half-resolution mist, and the three-tier LOD (cards → sparse cards → impostors) are what make 375K trees affordable as a background process.

## Production practice

No AAA live-wallpaper case was found, so this section is labeled production practice, not AAA studio practice. The two transferable practices below are AAA impostor and shared-wind discipline, plus an indie always-on rendering pattern that supplies the pause-when-hidden rule Wallrus itself does not state.

Epic's impostor practice is the production form of Wallrus's distant tier. Epic's documentation describes full-sphere, upper-hemisphere and traditional billboard impostors, blending the three nearest captured frames, and parallax modes, through Ryan Brucks' Impostor Baker, covered in his GDC 2018 talk on realistic foliage impostors and forest rendering, including pixel depth offset for shadows and intersections and a more expensive ray-marched variant. The best-known openly documented production implementation is Epic's, and no shipped title's distance bands were verified in the source, so none are claimed here. Source: https://pulsarnative.com/blog/2026-12-05-smart-impostors

Sucker Punch's Ghost of Tsushima practice is the automation and shared-field discipline behind a capped all-day scene. With a two-person visual effects team for most of development on a world much larger than Infamous: Second Son, the team updated content through automated processes as much as possible, integrated one global wind direction into nearly every effect, and tuned trees, grass, cloth and ropes together so all moved appropriately under different wind conditions. Source: https://blog.playstation.com/2021/01/12/how-stunning-visual-effects-bring-ghost-of-tsushima-to-life/

The always-on rule comes from an indie Rust/wgpu live wallpaper, labeled as such. ChillDesk runs three frame tiers decided by motion: Sleep at 0 fps when nothing moves, Ambient at about 15 fps for slow details, and Active capped at 30 fps for real motion, and pauses completely when a window covers the desktop, the screen locks or sleeps, or macOS Low Power Mode is on. Source: https://dev.to/nothink_5df5c6106cd93acbd/a-live-wallpaper-that-draws-0-frames-when-nothing-moves-building-one-in-rust-and-wgpu-1ca9

**Agent automation**

Keep a `wallpaper-manifest.json` beside the scene, written by the agent, with: `fps_cap` (the cap actually configured), `lod_tiers` (per tier: mesh type, tree count, and switch distance, recorded from the scene), `mist_resolution` (full or half, plus temporal reprojection on or off), `moods` (the day-cycle mood list), `pause_conditions` (which hidden/covered/locked states pause rendering, as implemented, not as wished), and `frame_time_log` (measured frame times on the machine tested, with hardware named).

Agent-executable gates:

1. Cap gate: run the scene for a timed interval and record measured frame times. The 30 fps figure in the source is the author's claim on an M2 MacBook; on any other machine it is unverified until measured and logged.
2. Tier gate: capture acceptance renders at near, middle and far distances and record which tier each capture used. A tier that never appears in a capture is not a working tier.
3. Pause gate: cover the desktop with a fullscreen window, lock the screen if the test machine allows it, and record whether rendering stops in each state. A pause condition that was not observed stays listed as untested.
4. Hot-reload gate: edit the scene, confirm the wallpaper picks it up without a restart, and record the edit and the reload result. A scene that needs a restart fails the `setup(ctx)` contract check in Phase 1.

## The human method, distilled

1. **The wallpaper is a window.** Host the scene, don't screenshot it.
2. **Cap everything:** 30 fps, half-resolution mist, three LOD tiers.
3. **Scenes are modules.** `setup(ctx)` in, parallax and hot reload out.

**Depth status:** PARTIAL (full post text, 0 comments; the engine repo and scenes site were not inspected; no frame review; the 30 fps figure is the author's claim, not a measurement).
