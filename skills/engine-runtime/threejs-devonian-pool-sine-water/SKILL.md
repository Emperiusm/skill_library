---
name: threejs-devonian-pool-sine-water
description: "Render a Devonian pool diorama offline in three.js: water as a plain sum of 26 sine waves (heights only) looping exactly in 48 s, caustics from the same sum's slopes, a fixed 128-sample render pattern with sun jitter and half-pixel camera jitter, Tripo animal models, code written with Claude Code. PARTIAL: short post + 25 comments with exact parameters; code not public, not inspected. Trigger when an offline three.js water shot needs a looping, reproducible render."
---

# Devonian Pool Diorama: Sine-Wave Water, Fixed-Sample Offline Render

## Purpose

This skill renders a still, looping pool diorama offline: water from a sum of sine waves, light from a fixed sample pattern, animals from generated models. Every phase has three parts: **Do** (the action), **Check** (how the human verifies it), and **Why** (the principle). The core method is: render offline, frame by frame, with water made from a sum of sine waves and light sampled on a fixed pattern.

## Source

Post: "A Devonian pool diorama, drawn in Three.js" by evorjh — https://www.reddit.com/r/threejs/comments/1ydxgf6/ (score 419, 37 comments; 25 retrieved). Evidence: the short post text and 25 comments, read firsthand, including the author's exact water parameters and fixed-sample pattern shared in comments. The native Reddit clip was not frame-reviewed. Code is not public and was not inspected. Scout audit 2026-12-07, audit 6. Noted (not analyzed) in the 2026-12-06 scout run.

## Tools used

three.js; Tripo (animal models); Claude Code (code written with it). No three.js version stated; do not claim one.

## Phase 1: Model the animals, write the code with an agent

**Do**
1. Take the animal models from Tripo.
2. Write the code with Claude Code. The author offers to share how any part works.

**Check**
- The models are Tripo outputs, not hand-modelled: judge them as generated assets. Tripo use here is image-to-3D animal models only; no Tripo rigging is claimed, so this is not evidence for any rigging workflow.

**Why**
Generated models plus agent-written code is the production route here; the craft is in the water and light math, not the modelling.

## Phase 2: Build the water as a sum of 26 sine waves

**Do**
1. Use "a plain sum of 26 sine waves, heights only" (author, comments): eight wave trains between 15 and 90 cm, each split into two near-twins a few degrees apart "so the crests come in groups instead of ruled lines", plus ten short wind ripples (4 to 12 cm) that come and go in gusts.
2. Follow the real dispersion relation for speeds.
3. Snap every frequency to a whole number of cycles in 48 s, "so the water loops exactly."
4. Work the caustics out from the same sum's slopes, so water and caustics agree.

**Check**
- The water must loop exactly at 48 s: a frequency that is not a whole number of cycles in 48 s breaks the loop. Crests must arrive in groups, not ruled lines: the near-twin split is the check.

**Why**
Heights-only sine sums are the simplest water that still loops. One sum driving both surface and caustics keeps them consistent by construction; FFT or Gerstner would be the heavier alternatives (commenter OutOfTokensStudios asked about both; the author chose the plain sum).

## Phase 3: Render offline with a fixed 128-sample pattern

**Do**
1. Render offline, frame by frame, "with real refraction through the glass-sided water."
2. Use the author's fixed 128-sample pattern (shared in comments, quoted in part): "for each of the n samples, tilt the sun direction inside its disc by sun[0], sun[1] (times the disc's radius), point one shadow-casting sky/ground light along sky, move time by shutter x the shutter length (1/60 s), and shift the camera by jitter x half a pixel; render, add into a float target with additive blending."
3. Keep the cards' own flat normals plus a normal map from the spray; adopt normalScale 0.4 from the comments (SpecificDan: "Id start around 0.4 since it keeps the detail without making the cards look waxy in direct sun"; author: "Thanks, 0.4 it is, and a slider's a good shout"). Put a sun-angle slider next to it to catch dodgy grazing angles while tweaking (SpecificDan).

**Check**
- Offline rendering is what buys the sample count: "Going offline frame by frame lets you crank up physical transmission samples on that glass water wall without tanking interactive framerates" (commenter ringsushy). Whether the refraction is MeshPhysicalMaterial transmission or a custom screen-space refraction pass was asked and not answered in the retrieved comments: do not claim either.
- Performance was asked and not answered in the retrieved comments. Do not claim a frame rate.

**Why**
A fixed sample pattern makes the render reproducible: same 128 samples, same image. The sun slider is the control that makes the pattern tunable instead of frozen.

## Open suggestions (not adopted in the evidence)

- Transfer normals from a sphere onto the cards to stop quads catching harsh light as the camera orbits (SpecificDan). The author did not do this here; the cards keep flat normals plus the spray normal map, and the averaged multi-direction film light "hides most of that harshness". Treat sphere normals as an untested fix for the orbiting-camera case.
- Code is not public (commenter realitysballs criticizes this; no reply from the author in the retrieved comments). No code-level step in this skill is verified against source.

## The human method, distilled

1. **One sum, two outputs.** Water surface and caustics from the same 26 waves.
2. **Loop by construction.** Frequencies snapped to whole cycles in 48 s.
3. **Offline buys samples.** 128 fixed samples, additive blend, float target.
4. **Take the commenter's number.** normalScale 0.4, adopted on the record.

**Depth status:** PARTIAL (short post text + 25 comments with exact parameters; no frame review; code not inspected, not public).
