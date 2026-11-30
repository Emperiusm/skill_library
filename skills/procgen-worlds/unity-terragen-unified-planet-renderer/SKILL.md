---
name: unity-terragen-unified-planet-renderer
description: "Build a unified planet renderer in Unity the TerraGen way: write terrain, ocean, clouds, and atmosphere as one codebase so they share depth, clip planes, and lighting; solve the orbit-to-ground descent with double precision, a floating origin forwarded to Cinemachine, and a confronted near/far ratio; and fix the black ocean at altitude with a diffuse water-body term weighted by (1 - fresnel) decoupled from scene ambient. Trigger when separate Unity terrain, ocean, and cloud systems fight over shared state on a planet-scale world."
---

# TerraGen Unified Planet Renderer (Unity)

## Purpose

This skill reconstructs the exact workflow Silent_Answer7889 describes for TerraGen, a unified planet renderer built over 6 months in Unity after separate terrain, ocean, and cloud systems kept fighting. Every phase has three parts: **Do** (the action), **Check** (how the human verifies it), and **Why** (the principle). The core method is: write terrain, ocean, clouds, and atmosphere as one codebase so they share depth, clip planes, and lighting, then fix the two places the unified stack still broke (orbit-to-ground descent and the ocean at altitude) with named, measured fixes.

## Source

Creator: Silent_Answer7889. Post: "I got frustrated gluing separate Unity terrain, ocean, and cloud systems together, so I spent 6 months building a unified planet renderer" — https://www.reddit.com/r/proceduralgeneration/comments/1y6z7c6/i_got_frustrated_gluing_separate_unity_terrain/ (score 118, 17 comments, all retrieved via Arctic Shift, each truncated to 800 characters). Video: https://v.redd.it/4sh3ewosy64i1. The post body is empty; all evidence is in the author's comments. The linked Unity forum thread was not opened in the scout run. Scout audit 2026-11-29, audit 4, PARTIAL. TerraGen is a different project from the El-Jomo Unity URP procedural planet (different author, different stack); do not conflate them.

## Tools used

Unity, URP and HDRP (per the linked Unity forum thread title; the thread was not opened). No Unity version is stated. TerraGen is "sitting in Asset Store review right now" (author comment, verbatim); do not treat it as obtainable. The author is turning it into a multiplayer survival game with ships and land vehicles. Do not invent code, shaders, or performance numbers: none is stated.
## AAA studio practice

**Cloud Imperium Games, Star Citizen (64-bit coordinates and object containers).** Star Citizen's engine was converted to 64-bit coordinates to support solar-system-sized game spaces: in a 32-bit engine the range-versus-precision tradeoff means that far from the origin, precision drops from millimetres to centimetres, then metres, then tens of metres, producing visible shaking, and the conversion to 64-bit vector math was, in Chris Roberts' account, "a big endeavor". Digital Foundry's technical analysis puts the scale at 536,870,912 times larger than a 32-bit float space, and describes the companion solution, object containers, as nested streaming volumes (a planet is a container, a station is a container, rooms inside it are containers) that load in and out in the background in a multithreaded manner so the player moves seamlessly with no loading screens. The transferable discipline for TerraGen is the pair, not either half alone: 64-bit or double-precision coordinates plus a floating origin fix jitter, and a streaming/container structure fixes what loads when, and conflating the two (as the author's Phase 2 warns against for clip planes) sends the fix to the wrong system. Sources: https://www.pcgamesn.com/star-citizen/how-star-citizen-is-going-to-happen-chris-roberts-on-the-grand-assembly-of-his-capital-ship and https://www.digitalfoundry.net/articles/digitalfoundry-2020-star-citizen-tech-focus-alpha-3-point-8

**Epic Games, Sky Atmosphere (SIGGRAPH 2020, Physically Based Shading in Theory and Practice).** Sebastien Hillaire's SIGGRAPH 2020 presentation describes Unreal Engine's atmosphere rendering as a lookup-table model (following Bruneton and others) with Rayleigh scattering, Mie scattering and absorption, and ozone absorption, plus a new multiple-scattering lookup table, built so that atmosphere rendering is decoupled from the final screen resolution (the same technique scales from mobile to high-end by tweaking LUT resolution and ray-marching sample count), supports views from space, and was shipped in Fortnite on mobile. The stated design goals were artistic freedom, ease of use in the editor, high quality close to ground truth, atmospheric effects for any time of day and weather, and support for views from space. The transferable discipline for TerraGen's truncated Phase 4 is the LUT-and-decoupling pattern: render the sky into low-resolution tables once, reuse them at any screen resolution and from any altitude, and judge the sky from orbit as a first-class view, not as a ground view stretched upward. The author's 64x64 per-face sky render is recorded as their own replacement, not as Epic's; no equivalence is claimed. Source: https://blog.selfshadow.com/publications/s2020-shading-course/hillaire/s2020_pbs_hillaire_slides.pdf

**Frontier Developments, Elite Dangerous (Stellar Forge).** Frontier's Stellar Forge generates the game's 1:1 Milky Way, over 400 billion star systems, by starting from catalog data for about 160,000 known star systems and extrapolating the rest from first principles: simulating planetesimal discs from the Big Bang forward, aggregating matter, and classifying each body by its resulting atmosphere, surface liquids, ground, and tidal activity, in a fraction of a second per system on the CPU. The studio validated the approach by checking that it reproduced known exoplanets and their orbits, and the art department then added fine material detail and injected custom topography at gameplay sites on top of the generated terrain. The transferable discipline for TerraGen is the anchor-and-extrapolate pattern plus the validation habit: pin the generation to known ground truth where it exists (the author's 20 km to 2,000 km scale range, the Fresnel 2% figure), extrapolate the rest by rule, and check the extrapolation against the anchors, with hand-authored overrides layered on top rather than baked into the generator. Source: https://www.polygon.com/2014/12/4/7333709/elite-dangerous-milky-way-stellar-forge-human-cruelty/

**Agent automation (agent-written checks, no creator values invented).** Write `planet-manifest.json` beside the project, recording the unified stack's shared decisions as found in the code: coordinate precision mode, floating-origin rebase behaviour, near and far plane values (including the author's 0.01 m near plane and 10,000 km far plane and the resulting 1e9 ratio, recorded as stated, with the truncated remainder of that comment flagged as unrecovered), ocean diffuse-term state, and sky render resolution. Then run these gates: (1) rebase-continuity gate, fly the camera through a rebase event in a scripted test and record the camera transform before and after, failing if the camera pops by more than the movement recorded in that frame, which verifies the author's "forwarding the rebase offset to Cinemachine" claim as a measurement; (2) descent-separation gate, record jitter, clip-plane, and collider-alignment results as three separate log entries per descent test, never merged into one pass/fail, so a fix to one cannot mask a failure in another; (3) ocean regression pair, capture the same open-water view from orbit and from sea level before and after the diffuse-term fix, and record both images with the Fresnel and ambient settings in force at capture time; (4) collider-alignment probe, sample recorded points on the GPU terrain and the collider mesh and log the maximum deviation found, with no pass threshold invented, because the author states the alignment "took forever" but gives no tolerance. Phase 4 stays marked incomplete in the manifest until the untruncated sky comment or the Unity forum thread is retrieved; no sky detail is filled in from Epic's presentation, which is cited as the pattern, not as the author's implementation.

## Phase 1: Unify the stack in one codebase

**Do**
1. "Every time I tried mixing separate terrain, ocean, cloud, and atmosphere setups in Unity, they fought over depth buffers, clip planes, and lighting. So I ended up writing the whole stack in one codebase" (author comment, verbatim).
2. Build it so "the planets and orbital sim" run "in one codebase I control", which "lets me run orbital time warp past 100x without messing up ground physics" (author comment, verbatim).

**Check**
- One continuous take from space to ground, in one scene, across worlds scaling "from 20 km radius moons up to 2,000 km radius planets" (author comment, verbatim), with no visible seams between the systems.

**Why**
Separate systems fight over shared state (depth, clip planes, lighting); a unified codebase makes those decisions in one place. The 100x time-warp requirement is the forcing function: orbital simulation and ground physics must stay consistent at warp speed.

## Phase 2: Solve the orbit-to-ground descent

**Do**
1. Use double-precision coordinates and a floating origin, forwarding "the rebase offset to Cinemachine so cameras don't pop" (author comment, verbatim). These fix jitter, explicitly not near-plane clipping: "double-precision coordinates and floating origin ... fix jitter, not near-plane clipping on close-up geometry" (author comment, verbatim).
2. Face the clip-plane ratio directly: "Pulling the URP main near plane in to 0.01 m against a 10,000 km far plane creates a 1e9 ratio that" (author comment, truncated at 800 characters; the rest was not retrieved and is not guessed here).
3. Treat collider alignment as its own job: "Getting down to the surface was the worst part. Shadows and depth kept breaking the closer I got and lining up the collider mesh with the GPU terrain took forever" (author comment, verbatim).

**Check**
- The descent reads smooth, "without obvious LOD pops or clip-plane glitches" (author comment, verbatim), and the collider mesh lines up with the GPU terrain. No frame rate or pop metric is given.

**Why**
Jitter, clipping, and collider alignment are three different descent failures, and the author separates them. Conflating them would send the fix to the wrong place. Inference, labeled: the "three failures" framing is the auditor's summary of the author's three separately stated problems.

## Phase 3: Fix the black ocean at altitude

**Do**
1. Diagnose: "Looking steeply down at open water, Fresnel sits around 2%, so if the refracted water body doesn't have its own diffuse scattering (or gets multiplied by near-black space ambient at altitude), everything outside the sun glint goes dark" (author comment, verbatim).
2. Apply the fix: "keeping that diffuse water-body term weighted by (1 - fresnel) and cutting it loose from scene ambient on the way up" (author comment, verbatim).
3. Record the earlier mistake: "Early on I tied deep water to scene ambient and fog to match the sky at sea level, which looked fine on the ground and then turned the ocean into dark grey mud from orbit once space ambient dropped near zero" (author comment, verbatim).

**Check**
- Open ocean outside the sun glint reads as water, not dark grey mud, from orbit. No measurement is given.

**Why**
At 2% Fresnel, reflection contributes almost nothing at steep angles, so the water body must carry its own diffuse term, and that term must not depend on scene ambient, which drops to near zero in space.

## Phase 4: Render the sky inside the atmosphere (truncated evidence)

**Do**
1. "Static skyboxes and flat sky tints never held up over a curved planet either. Inside the atmosphere I render a 64x64 per-face" (author comment, truncated at 800 characters; the rest was not retrieved and is not guessed here).

**Check**
- Unknown beyond the truncated statement. No further sky detail is claimed here.

**Why**
The stated reason for abandoning static skyboxes and flat tints is the curved planet: a flat tint cannot hold up over curvature. The 64x64 per-face render is recorded as the author's replacement, with its details lost to truncation.

## Failure modes

- Mixing separate terrain, ocean, cloud, and atmosphere systems and letting them fight over depth buffers, clip planes, and lighting.
- Treating double precision and floating origin as a clip-plane fix, when the author states they fix jitter, not near-plane clipping.
- Tying the water body to scene ambient, so the ocean turns to dark grey mud from orbit.
- Using a static skybox or flat sky tint over a curved planet.

## The human method, distilled

1. When separate systems fight over shared state, write the stack as one codebase you control, and name the forcing requirement (100x time warp without breaking ground physics).
2. Separate the descent failures: jitter, clipping, collider alignment.
3. State the earlier mistake plainly alongside the fix, so the fix reads as a correction, not as the first design.
4. Report the number that decides the fix (Fresnel around 2% at steep angles), not only the symptom.

**Depth status:** PARTIAL. The unification decision, descent fixes, Fresnel diagnosis and fix, scale range, and release plans are stated by the author in comments. Two key passages are cut by comment truncation, no code or shader is given, and no performance number is stated. What would reach FULL: the untruncated comments, the linked Unity forum thread, and the shader or code for the ocean and sky passes. The two-camera fallback split question raised by a commenter stays open in the retrieved evidence and is not answered here.
