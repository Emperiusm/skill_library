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

## AAA studio practice

No named AAA studio renders a Devonian pool diorama from a 26-sine sum, and none is claimed here. What AAA production does establish is the opposite pole this skill deliberately diverges from: real-time water as a shared simulation field that drives everything touching it, with flow, foam, and depth colouring as one system, artist-controlled. The divergence is the point, and it is stated as one: this skill trades the AAA simulation for an offline, exactly-looping sum, and the gates below prove the trade was worth it.

- **Rare, Sea of Thieves: one FFT field drives the ocean.** Sea of Thieves' ocean is an FFT implementation of Tessendorf 2001, with water colour blending deep and sub-surface colours by view angle, sun direction, and a wave-peak mask generated from FFT choppiness offsets, foam generated at wave peaks and around intersecting objects with depth-buffer comparisons, progressively blurred with feedback to simulate dispersion, and modified by calm/normal/stormy state. (https://history.siggraph.org/wp-content/uploads/2022/09/2018-Talks-Ang_The-Technical-Art-of-Sea-of-Thieves.pdf)
  The direct parallel to this skill: one field, many outputs. Rare's FFT field drives colour, foam, and peaks; this skill's sine sum drives surface heights and caustics. The consistency gate below is the same rule at diorama scale: caustics must come from the same sum's slopes, never from a second, independent pattern.
- **Naughty Dog, Uncharted: water types, flow fields, artist control.** Naughty Dog's GDC 2012 water talk describes a water system spanning puddles, streams, rivers, pools, lakes, and ocean, with flow scrolling normal-map UVs by a vector field, refraction as depth-based jitter and colouring, foam movement by a threshold on a gradient field, and churn for a pseudo-volumetric effect, with all parameters artist-controlled; the SIGGRAPH record adds that the system used different procedural render engines per water type, none using real-time physics simulation, with a hierarchical LOD system for open water. (https://www.gdcvault.com/play/1015309/Water-Technology-of ; https://www.slideshare.net/slideshow/water-technologyofunchartedgdc2012/12977478)
  The lesson for this skill: water is typed, and each type gets its own engine. A pool diorama is one type; the sine sum is its engine, and it must not be asked to do open-ocean work. The type check below records that the sum stays inside its type: still pool, looping, offline, with the FFT/Gerstner alternatives (asked about in the thread, declined by the author) recorded as the heavier route not taken, not as a missing feature.
- **Offline buys samples (contrast, labeled inference).** The thread's own rationale, stated by commenter ringsushy and adopted here as the skill's rationale, is that offline frame-by-frame rendering buys physical transmission samples without tanking interactive frame rates. No AAA source in this run states a 128-sample fixed pattern, and none is invented. The reproducibility gate below is the inference made executable: a fixed pattern that cannot reproduce the same frame twice is not a pattern, it is luck.

### Agent-executable upgrades

1. **Water manifest JSON.** Keep `water-manifest.json`: all 26 wave entries (train or ripple, wavelength band, near-twin split in degrees, gust behaviour for ripples), the 48 s loop period, the dispersion relation used, and the caustics derivation (slopes of the same sum). A wave whose frequency is not a whole number of cycles in 48 s fails the manifest before it is rendered.
2. **Loop-closure check.** Render the first and last frames of the 48 s loop and compare them pixel-for-pixel (hash comparison on the float target, before any display transform). Any difference is a broken loop, and the offending frequency is identified from the manifest, not hunted by eye.
3. **Caustics-consistency check.** For a sampled frame, verify the caustics pattern is derived from the same sum's slopes at that frame's time (same time value, same wave set). A caustics layer generated from a different time or a different sum fails, however good it looks; consistency by construction is the Phase 2 promise.
4. **Reproducibility gate.** Render the same frame twice with the fixed 128-sample pattern (same sun jitter, same half-pixel camera jitter, same 1/60 s shutter steps) and compare hashes. A fixed pattern that does not reproduce is recorded as non-deterministic, and the sample pattern is re-audited before any further frames are rendered.
5. **Sun-slider sweep.** Record acceptance renders across the sun-angle slider's range, flagging grazing angles that break (per SpecificDan's suggestion, adopted by the author), with normalScale 0.4 recorded as the adopted value. A sweep with no grazing-angle failures recorded has not been swept; the slider exists to catch them.

## The human method, distilled

1. **One sum, two outputs.** Water surface and caustics from the same 26 waves.
2. **Loop by construction.** Frequencies snapped to whole cycles in 48 s.
3. **Offline buys samples.** 128 fixed samples, additive blend, float target.
4. **Take the commenter's number.** normalScale 0.4, adopted on the record.

**Depth status:** PARTIAL (short post text + 25 comments with exact parameters; no frame review; code not inspected, not public).
