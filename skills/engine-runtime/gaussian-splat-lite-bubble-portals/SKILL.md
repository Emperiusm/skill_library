---
name: gaussian-splat-lite-bubble-portals
description: "Build live portals between 3D Gaussian Splatting scenes in three.js with Gaussian Splat Lite (GSL) 2.0: procedural rim/halo/spark splats updated every frame by shader modifiers, three-pulse spring inflation, per-spark tear physics, and a destination scene rendered to a texture with a hard sphere clip. PARTIAL: full post text + 15 comments; no frame review; GSL 2.0 still in development. Trigger when a three.js scene needs a walk-through portal between two splat scans."
---

# Bubble Portals: GSL 2.0 Shader Modifiers, Per-Splat Physics, Live 3DGS Portals

## Purpose

This skill builds a bubble that is also a portal: the bubble is made of Gaussian splats, every splat has physics, and the destination scene renders live through the opening. Every phase has three parts: **Do** (the action), **Check** (how the human verifies it), and **Why** (the principle). The core method is: make the bubble out of splats, give every splat physics, and render the destination scene through the bubble as a live portal.

## Source

Post: "Bubble Portals: procedural splats, per-splat physics, and live portals between 3DGS scenes in Three.js" by PropertyPleasant4993 — https://www.reddit.com/r/threejs/comments/1yeq74u/ (score 103, 15 comments). Evidence: the full post text (1,637 characters) and 15 comments, read firsthand. The native Reddit clip was not frame-reviewed. Demo: https://gaussian-splat-lite-preview.vercel.app/examples/#bubble-portals. GitHub: https://github.com/WilliamLiu-1997/Gaussian-Splat-Lite. Scout audit 2026-12-07, audit 2.

## Tools used

Gaussian Splat Lite (GSL) 2.0 (open source, three.js, WebGPU + WebGL2, still in development per the author); shader modifiers. No three.js version stated; do not claim one.

## Phase 1: Build the bubble from procedural splats

**Do**
1. Render the bubble's rim, halo, and sparks as procedural Gaussian splats, about 15K total (author, comments).
2. Update every splat's position, scale, rotation, colour, and opacity every frame with GSL 2.0 shader modifiers.

**Check**
- Rim, halo, and sparks must all be splats, not meshes or sprites: the shader-modifier update is what moves them.

**Why**
If the bubble is splats, the same per-splat machinery that renders the scene also animates the portal. One representation, two jobs.

## Phase 2: Inflate in three pulses with a spring model

**Do**
1. Inflate the bubble in three pulses.
2. Drive the deformation with a spring model: it stretches as it darts, flattens on impact, wobbles as it settles.
3. Let GSL shader modifiers make the rim and halo splats follow the deforming film; thin-film interference gives the halo its shifting colours.

**Check**
- Dart, impact, settle: stretch, flatten, wobble must each read. A bubble that only scales is not this workflow.

**Why**
Three pulses plus a spring is what makes inflation read as a physical film instead of a growing sphere.

## Phase 3: Give each spark per-splat physics

**Do**
1. Each spark is a procedural splat that lags slightly behind the bubble's motion, so quick darts leave short trails.
2. On popping: three holes open in the film and grow until they merge; each spark breaks away as the tear reaches it, then slows under drag and falls under gravity.

**Check**
- The pop must show three holes growing and merging (commenter Any-Session-737: this is the detail that "sells the bubble as a physical object, not just a portal mask"). Sparks must trail, tear off, drag, and fall in that order.

**Why**
The tear sequence is the physics proof: a mask would just disappear, a film tears.

## Phase 4: Render the destination live through the portal

**Do**
1. Render the destination scan to a texture first, so the two scenes are sorted separately, with a sphere clip that drops destination splats in front of the exit; draw the rim and particles in both views so they line up at the portal edge (author, comments).
2. Use the same eye-position mapping for the preview and the crossing, so perspective lines up while strafing sideways through the opening.
3. Keep the extra pass cheap: crop the destination preview to the bubble's screen-space bounds, cap it at 400K splats, skip the preview pass once the bubble's bounds are off-screen. The preview keeps updating while the bubble is visible, even at a distance; a distant bubble gets a much smaller viewport.

**Check**
- Walk through sideways and strafing: the perspective must stay lined up.
- The author's clip is hard, by centre, at the far side of the exit. A hard sphere clip leaves a visible travelling edge where a splat centre sits just behind the exit (commenter plus2link). The fade-band fix plus2link proposes, "fading opacity over a thin band around the clip surface", is acknowledged by the author as "worth trying", not implemented in the evidence reviewed. Do not claim it exists.

**Why**
Sorting the scenes separately is what keeps two splat clouds from fighting over depth. Cropping to screen bounds is what keeps the second render affordable.

## Open issues from the thread

- A mobile-platform bug was found and fixed during the thread (author).
- An M4 iPad failure was reported (other examples work) and was unresolved in the retrieved comments. Do not claim mobile parity.
- Commenter Any-Session-737 asked what drops first on weaker hardware with the force-WebGL toggle (splat count, destination texture resolution, or physics step rate). No answer was retrieved. The demo's inspection panel exposes a force-WebGL option that runs the WebGL2 path, which the author says looks "almost the same" as the WebGPU version.
- The author notes English is not their first language and used AI to improve expression in replies; commenter jeff_tweedy raised bot suspicions about some comments. The post text and the author's technical answers are the evidence used here; no commenter identity is asserted.

## The human method, distilled

1. **One representation:** splats for the scene, splats for the portal.
2. **Physics in the tear:** three holes, merging, drag, gravity.
3. **Sort separately, clip hard, crop the pass.** And note the open edge case: the fade band.

**Depth status:** PARTIAL (full post text + 15 comments; no frame review of the native clip; GSL 2.0 still in development).
