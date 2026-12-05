---
name: threejs-gaussian-splat-city-renderer
description: "Render a 90s-style top-down browser crime game in three.js from CC0 3D scanned models turned into Gaussian splats with CRT and pixel-style shading: 5 reused block designs, a 9-block streaming ring loaded in the background with fade-in fallback, opaque splats ordered by the depth buffer with dithered fades and no sorting, 5-7M splats per block at 480p and ~9 ms a frame. Trigger when a browser game needs scanned-model detail at city scale without mesh rendering. PARTIAL: post text and comments only; no splat converter, shader code, or GPU model stated."
---

# Gaussian-Splat City Renderer: CC0 Scans to Splats in Three.js

## Purpose

This skill renders a city the way Rainy Corner does it: scan the world once into splats, reuse five block designs across the whole city, and stream a 9-block ring around the player at a fixed low resolution. Every phase has three parts: **Do** (the action), **Check** (how the human verifies it), and **Why** (the principle). The core method is: scan the world once into splats, reuse five block designs across the whole city, and stream a 9-block ring around the player at a fixed low resolution.

**Depth status: PARTIAL.** Built from the author's full post text and all 25 retrieved comments, including the author's renderer replies. No splat converter, shader code, GPU model, or repetition check is stated, and the clip was not frame-reviewed. Distinct from the 3DGS-preview watchlist row: that row is splats as a fast preview before a mesh commit; this skill is splats as the shipped renderer.

## Source

- Post: "I made a 90s-style top-down crime game that runs in the browser with three.js!" by Rudy_AA — https://www.reddit.com/r/threejs/comments/1yd1r2m/ (r/threejs post 1yd1r2m, score 255, posted 2026-12-04 17:47 ET).
- Game: Rainy Corner, free in the browser on desktop at frostpunchgames.itch.io (link in the post, not opened in this run), no mobile, needs a reasonably modern GPU.
- Scout audit 2026-12-05.

## Tools used

three.js ("basically just doing the webgl plumbing"); a custom renderer; CC0 3D scanned models from the internet turned into Gaussian splats; CRT and pixel-style shading. No three.js version, splat tool or converter, or GPU model is stated.

## Phase 1: Turn CC0 scans into Gaussian splats, shade them CRT/pixel

**Do**
1. "I used CC0 3D scanned models from the internet and then I turned them into gaussian splats and added a CRT and pixel style shading".
2. The author does not name the look further: "I'm not sure if it has a name it's kind of a mix of pixel art and 3D."

**Check**
- The look reads as 90s top-down crime: Gaussian splats plus CRT/pixel shading is the stated combination. No converter, splat count per model, or shader code is stated; verify the conversion step yourself.
- The source models are CC0: the author states CC0 scans from the internet, with no source site named. Verify the licence of each source before shipping.

**Why**
Scanned models give the city real-world detail no hand modelling pass could afford at this scale, and splats let that detail render as soft volume rather than hard mesh. CRT/pixel shading is what makes the splats read as a period style instead of as a tech demo: the shading, not the geometry, sells the 90s.

## Phase 2: Build the city from 5 block designs, reused everywhere

**Do**
1. "The city is built from only about 5 different block designs reused across the map, and once one is loaded, every copy of it is ready instantly."

**Check**
- Reuse does not read as repetition. A commenter asks whether reused blocks "ever read as repeats when you drive a long straight, or does the pixel shading hide it?" No author answer is in the retrieved comments; drive a long straight and check.
- Loading is instant after the first copy: "every copy of it is ready instantly" is the stated behaviour.

**Why**
Five designs is a memory decision disguised as a design decision: the city can be large because the variety is placement, not assets. Streaming cost collapses to placement cost when every copy of a block is already in memory, which is what makes the 9-block ring (Phase 3) affordable.

## Phase 3: Stream a 9-block ring in the background, fade instead of pop

**Do**
1. "It loads ahead of you in the background, so you don't really feel it... if you somehow get ahead of the loading, the buildings fade in instead of popping. mostly smooth."
2. "Each city block is like 5-7M splats, but only the 9 blocks around you are loaded and off-screen chunks get culled, plus it renders at 480p, so it runs at around 9ms a frame on my machine."

**Check**
- Loading stays ahead of the player: background loading is the mechanism, fade-in the fallback. "Mostly smooth" is the author's own qualification; test by outrunning the stream deliberately.
- The ring is the only loaded geometry: 9 blocks around the player, off-screen chunks culled. No culling method is stated.
- The frame budget holds: about 9 ms a frame at 480p on the author's machine (GPU unstated). No frame-time distribution or low-end figure is given; measure on your target hardware.

**Why**
A city of 5-7M splats per block cannot all be resident, and cannot all be drawn. A 9-block ring bounds both memory and draw cost to the player's neighbourhood, background streaming hides the load, and a fade-in fallback turns the one visible failure (outrunning the stream) into a soft transition instead of a pop.

## Phase 4: Render opaque splats with no sorting, dithered fades

**Do**
1. "No sorting at all actually, the splats are opaque so the depth buffer handles it and fades are just dithered. renderer's custom, three.js is basically just doing the webgl plumbing."

**Check**
- Order is correct without sorting: opaque splats plus the depth buffer is the stated mechanism. No sorting artifact or edge case is described.
- Fades need no blending: dithered fades are the stated mechanism. No dither pattern or threshold is stated.

**Why**
Sorting millions of splats per frame is the cost that kills a splat renderer. Making the splats opaque hands ordering to the depth buffer, which the GPU already does for free, and dithering the fades keeps the no-blending property through the one transition that would otherwise need it.

## The human method, distilled

1. **Scans in, splats out.** CC0 scanned models become the city; no hand modelling at city scale.
2. **Five designs, placed everywhere.** Variety is placement, not assets; loading is instant after the first copy.
3. **Nine blocks, streamed ahead.** Only the neighbourhood is resident; the player never waits for a load.
4. **Fade, never pop.** If the player outruns the stream, buildings fade in; popping would break the CRT look instantly.
5. **Opaque splats, no sorting.** The depth buffer orders; dither fades. Three.js does the plumbing, the custom renderer does the work.

## Failure modes

- **Repetition on long straights.** Asked, unanswered. The pixel shading may hide it; verify by driving one.
- **Outrunning the stream.** Fade-in covers it "mostly". The residual case is a visible fade where a pop would have been; accept it or widen the ring.
- **Unstated hardware.** 9 ms at 480p is one machine, GPU unnamed. Do not quote it as a budget for low-end laptops or mobile (the game does not support mobile).
