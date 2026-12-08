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

## The human method, distilled

1. **The wallpaper is a window.** Host the scene, don't screenshot it.
2. **Cap everything:** 30 fps, half-resolution mist, three LOD tiers.
3. **Scenes are modules.** `setup(ctx)` in, parallax and hot reload out.

**Depth status:** PARTIAL (full post text, 0 comments; the engine repo and scenes site were not inspected; no frame review; the 30 fps figure is the author's claim, not a measurement).
