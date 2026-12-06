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

## AAA studio practice

- **Magnopus, Gaussian splats in production Unreal (blog series, part 3).** Magnopus rebuilt its Unreal splat renderer for production photogrammetry captures and hit three walls that define the practice. First, Unreal's GPU Scene caps a mesh at 16 million instances, so tens of millions of splats cannot be registered as instances at all; the fix is bypassing GPU Scene for classic indirect instanced draws (`DrawIndexedInstancedIndirect`) with splat attributes in GPU textures and a custom vertex factory. Second, VRAM: even at about 32 bytes per splat, hundreds of millions cannot stay resident, so scenes are carved into spatial chunks with decimated LOD levels in PlayCanvas's Streamed SOG format, and a screen-space error metric picks the coarsest acceptable chunk by projected pixel density. Third, streaming: chunks stream asynchronously coarse-to-fine, and a chunk is only marked drawable the frame after its GPU upload completes, to avoid drawing garbage frames. Their test asset of about 30 million splats rendered happily after the rebuild. (https://www.magnopus.com/blog/gaussiansplats-part-3-theres-always-a-bigger-scene ; https://labs.grupomiau.co/signals/bypassing-unreal-engine-limits-to-render-massive-gaussian-splats)
  The direct parallel to this skill: Rainy Corner's 9-block ring is the Streamed SOG chunking idea at city scale, and its background loading plus fade-in is the async coarse-to-fine stream. The upload fence is the rule to steal: a block must not be drawable until its upload is complete, or the player sees one garbage frame.
- **Epic Games, experimental Gaussian Splats in Unreal Engine 5.9.** Splats are on the UE 5.9 preview roadmap as an experimental engine feature, and the plugin ecosystem around it is already production-shaped: CoSTAR National Lab's MIT-licensed plugin renders splats into Unreal's GBuffer so they relight under the engine's own lights including Substrate materials, cast native shadows onto meshes and other splats through Virtual Shadow Maps, and receive shadows and Lumen GI from meshes. Magnopus's own OKO plugin streams SOG LODs inside a user-set GPU memory budget. (https://radiancefields.com/3d-gaussian-splatting-engine-support)
  The lesson for this skill: the engine vendors are converging on splats as a first-class renderer, not a preview trick. The GBuffer relighting point is the one to watch: Rainy Corner shades its splats CRT/pixel-style by choice, but any splat renderer that wants engine lighting must solve relighting, and the CoSTAR plugin is the documented shape of that solution.
- **The sorting cost, and why opaque splats skip it.** Magnopus's renderer invokes a GPU-side sort on each frame to composite transparency in the right order; that per-frame sort is the cost transparent splats pay. Rainy Corner's splats are opaque, so the depth buffer orders them and no sort runs at all. (https://www.magnopus.com/blog/gaussiansplats-part-3-theres-always-a-bigger-scene)
  The discipline this adds: opaque-vs-transparent is a renderer-level decision with a frame-time consequence, not a shading preference. If a future effect needs transparent splats (smoke, glass, ghosts), the sort comes back, and the frame budget must be re-measured with it on.

### Agent-executable upgrades

1. **Splat manifest JSON.** Keep `splat-manifest.json`: block designs (5), splats per block (5-7M), ring size (9), render resolution (480p), frame budget (about 9 ms), GPU model, and the fade-in fallback. The manifest is what turns "around 9 ms on my machine" into a budget with a named machine.
2. **Streaming-ahead test.** Deliberately outrun the stream (fastest movement, longest straight) and record whether buildings fade or pop, and how far ahead loading stays. "Mostly smooth" is the author's qualification; the test measures the residual case.
3. **Repetition check.** Drive a long straight through repeated blocks and record whether the reuse reads as repetition. The commenter's question is unanswered in the source; the check answers it before players do.
4. **Opaque-vs-transparent decision record.** Record the renderer as opaque-only with the no-sort justification, and require a re-measurement if any transparent splat is added. A transparent splat added without the sort is a rendering bug; added with the sort, it is a budget change.
5. **Frame-time log per block count.** Log frame time at 9 blocks loaded and at the ring's edge cases (fast turn, teleport). The 9 ms figure is one machine at 480p; the log is what proves the ring holds on the target hardware.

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
