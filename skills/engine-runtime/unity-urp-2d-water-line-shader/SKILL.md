---
name: unity-urp-2d-water-line-shader
description: "Build a 2D water shader in Unity URP the way AltruisticFox6486 tests it for a giant mech entrance: a small script tells each leg's shader every frame where the water line is and how wet the leg is, the shader hides everything below the line, wobbles the edge like little waves, and snaps everything to the pixel grid so the edge stays crisp pixel art. Trigger when a 2D character or mech must wade through water with a per-part waterline under URP lighting."
---

# 2D Water Line Shader (Unity, URP)

## Purpose

This skill reconstructs the exact workflow AltruisticFox6486 shows for a custom 2D water shader with URP lighting and rain effects in Unity, tested with a giant mech entrance. Every phase has three parts: **Do** (the action), **Check** (how the human verifies it), and **Why** (the principle). The core method is: tell each leg's shader, every frame, where the water line is and how wet the leg is, and let the shader hide, wobble, and snap the result to the pixel grid.

## Source

Creator: AltruisticFox6486. Post: "Testing out my custom 2D water shader, URP lighting, and rain effects with a giant mech entrance in Unity." — https://www.reddit.com/r/unity/comments/1y7uann/testing_out_my_custom_2d_water_shader_urp/ (score 31, 2 comments, both retrieved, neither technical). Video: https://v.redd.it/hfzls4lzle4i1. The game is Diseased (Steam demo page linked in the post, not opened in the scout run). Scout audit 2026-11-29, audit 3, PARTIAL.

## Tools used

Unity, URP lighting, a custom 2D water shader (shader code not given), a small per-frame script. No Unity version, shader language detail, or lighting settings are stated. Do not invent shader code, wetness values, wobble parameters, or grid sizes: none is stated.

## Phase 1: Feed the water line and wetness to each leg, every frame

**Do**
1. "Each frame a small script tells each leg's shader where the water line is and how wet the leg is" (post text, verbatim). No script code, variable names, or wetness range is stated.

**Check**
- Each leg knows its own water line and wetness independently: a leg deeper in the water reads wetter than a leg above it.

**Why**
Per-leg, per-frame data makes the waterline follow the mech instead of sitting at a fixed height: the shader cannot know where the water is unless the script tells it, every frame, for every leg.

## Phase 2: Hide below the line, wobble the edge, snap to the pixel grid

**Do**
1. "The shader hides everything below that line" (post text, verbatim).
2. "Makes the line wobble a bit so it looks like little waves" (post text, verbatim).
3. "Snaps everything to the pixel grid, so the edge stays crisp pixel art" (post text, verbatim).

**Check**
- The hidden part reads as submerged, the edge reads as small waves, and the edge stays crisp instead of blurring across pixels. No wobble amplitude, frequency, or grid size is stated.

**Why**
Hiding, wobbling, and snapping are three separate jobs: hiding sells submersion, wobble sells water movement, and pixel snapping sells the art style. A shader that only hid below the line would read as a flat cut.

## Phase 3: Light it with URP and add rain

**Do**
1. Light the scene with URP lighting (title, verbatim). No URP settings are stated.
2. Add rain effects (title, verbatim). No rain implementation is stated.

**Check**
- The giant mech entrance reads under URP lighting with rain in the clip. No lighting or rain detail is given in the retrieved text.

**Why**
The title claims URP lighting and rain as part of the test, but the post text only evidences the water shader. The lighting and rain are reported as present, not as explained; no claim is made here about how either is built.

## Failure modes

- Using one global water height for the whole character, so the waterline does not follow individual legs.
- Hiding below the line without the wobble, so the cut reads as flat instead of water.
- Skipping the pixel-grid snap, so the edge blurs and breaks the pixel-art look.

## The human method, distilled

1. Drive the shader with per-frame, per-part data (water line and wetness per leg), not with a global water height.
2. Make the waterline do three things at once: hide, wobble, snap to the grid.

**Depth status:** PARTIAL. The per-frame script contract and the three shader behaviours are stated exactly by the author. Shader code, wetness values, wobble parameters, grid size, URP settings, and rain implementation are all unknown. What would reach FULL: the shader source and the per-frame script, with the wetness and wobble values.
