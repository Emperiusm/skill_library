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

## AAA studio practice

No named AAA studio ships GSL 2.0 bubble portals, and none is claimed here. What production practice does establish is how splat rendering is made shippable at scale: per-frame GPU sorting with a hard budget, streamed levels of detail instead of loading the whole capture, and relighting inside the engine's own lighting pipeline rather than as a separate overlay.

- **Magnopus, OKO Unreal splat renderer: sort every frame, budget the GPU.** Magnopus rebuilt its Unreal splat renderer around instanced rendering with a GPU-side sort on each frame to composite transparency in the right order, after its Niagara-based version capped out at around two million splats; the instanced version rendered about 7 million splats at 60 fps in its test. (https://www.magnopus.com/blog/how-i-ended-up-rendering-unlimited-gaussian-splats-in-unreal)
  The direct parallel to this skill: the portal's destination preview is a second splat render that must be sorted separately from the main scene (Phase 4). Sorting is not an optimisation here; it is the correctness mechanism, and the per-frame sort cost is part of the portal's budget, not free.
- **Magnopus, streamed SOG LODs: never hold the whole capture.** Magnopus hit a 16-million-splats-per-asset cap from Unreal's GPU Scene instance ledger, bypassed it with a classic indirect instanced draw fed by the sort-keygen shader, and used PlayCanvas Streamed SOG levels of detail so each visible region renders at the coarsest level within a screen-space error threshold, requested asynchronously and made drawable only once its GPU upload is confirmed. (https://www.magnopus.com/blog/gaussiansplats-part-3-theres-always-a-bigger-scene)
  The lesson for this skill: the 400K-splat cap and screen-bounds crop in Phase 4 are the web-scale version of the same rule. A portal that loads the whole destination scene at full detail to render a small preview repeats the mistake Magnopus removed; the cap and the crop are the budget, and the off-screen skip is the streaming rule.
- **CoSTAR StarLightGS / Epic UE 5.9: splats inside the engine pipeline.** StarLightGS renders relightable splats directly into Unreal's GBuffer so they receive the engine's own lights, shadows, and Lumen global illumination, with a 5,000,000-splat default ceiling raisable as far as VRAM allows; Epic's UE 5.9 preview added experimental native Gaussian splat import (PLY/SPZ, behind an opt-in plugin) with Niagara integration for creative manipulation. (https://radiancefields.com/starlightgs-relights-gaussian-splats-inside-unreal-engine ; https://radiancefields.com/unreal-engine-5-9-preview-adds-experimental-gaussian-splats)
  The discipline this adds: a splat scene that cannot sit in the engine's depth, lighting, and post pipeline is a backdrop, not a level. For this skill, the portal preview must share the main scene's eye-position mapping and depth behaviour (Phase 4); a preview that only looks right from one head position fails the same way a splat that ignores engine lighting does.

### Agent-executable upgrades

1. **Portal manifest JSON.** Keep `portal-manifest.json`: bubble splat count (about 15K per the author), destination splat cap (400K), preview viewport size at each recorded distance, render path (WebGPU or WebGL2 via the force-WebGL toggle), and the frame's sort order (destination pass, sphere clip, rim/particles in both views). A portal with no manifest has no budget to audit.
2. **Screen-bounds crop regression.** Record the destination preview viewport for a near, mid, and distant bubble, and verify the preview shrinks with screen bounds and is skipped entirely once the bubble is off-screen. A distant bubble rendering a full-size preview fails the Magnopus streaming rule above.
3. **Strafing parity check.** Record a sideways strafe through the portal at a fixed speed and verify, frame by frame, that the destination perspective stays lined up with the main view at the portal edge (same eye-position mapping, Phase 4). Any drift is recorded with the frame number; the check is the acceptance test for the portal, not a visual impression.
4. **Clip-edge acceptance pair.** Render the pop/edge case twice: once with the hard sphere clip as shipped, once with the proposed fade band (fading opacity over a thin band around the clip surface) if it is ever implemented. Until then, record the hard-clip travelling edge as a known defect with the frame evidence, and do not claim the fade band exists. The pair is the gate that decides whether the fix ships.
5. **Fallback ladder log.** On each run, record the hardware path taken and what dropped first on weaker hardware: splat count, destination texture resolution, or physics step rate. The thread's unanswered question (commenter Any-Session-737) stays open until this log answers it; a run that does not record its fallback has not tested the WebGL2 path.

## The human method, distilled

1. **One representation:** splats for the scene, splats for the portal.
2. **Physics in the tear:** three holes, merging, drag, gravity.
3. **Sort separately, clip hard, crop the pass.** And note the open edge case: the fade band.

**Depth status:** PARTIAL (full post text + 15 comments; no frame review of the native clip; GSL 2.0 still in development).
