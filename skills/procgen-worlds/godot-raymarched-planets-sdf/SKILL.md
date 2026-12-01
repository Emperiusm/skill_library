---
name: godot-raymarched-planets-sdf
description: "Render whole planets in Godot by ray marching signed distance functions in fragment shaders on box bounds: sphere-assisted surface marching with a normal computed at tolerance, a separate Rayleigh and Mie scattering atmosphere shader, and a baked SDF better than stock 8-bit Godot noise. Trigger when a planet must render from orbit to close-up in one shader pass without a mesh. PARTIAL: post text only; no shader code, SDF definition, or named hardware."
---

# Godot Ray-Marched SDF Planets

## Purpose

This skill reconstructs the author's exact technique, step by step, so another agent can follow the same process. Every phase has three parts: **Do** (the action), **Check** (how the human verifies it), and **Why** (the principle). The video's core method is: render whole planets, from afar and up close, by ray marching signed distance functions in fragment shaders on box bounds, with a separately marched scattering atmosphere, and measure the cost before optimizing anything.

## Source

- Post: "Ray marched planets!" by dmikulic — https://www.reddit.com/r/GraphicsProgramming/comments/1y89v2k/ (score 54, 3 comments, all retrieved, none technical). Video: https://v.redd.it/de8hx4h3ji4i1. Scout audit 2026-11-30, audit 1.
- The author discloses: "Per rule 5, no AI was used."

## Tools used

Godot (fragment shaders; stock Godot noise textures, 8-bit per the author). No Godot version stated. No compute shaders used; the author is unsure whether compute shaders would give more control. Clouds and CPU collision evaluation are planned, not implemented.

## Phase 1: March the surface with sphere-assisted ray marching

**Do**
1. Render planetary surfaces using sphere-assisted ray marching. Per the author: "It marches as closely as it can, and once it's within a tolerance, it computes the normal."
2. Put the surface fragment shader on a box mesh used as its bound.
3. Build the SDF from stock Godot noise textures for now. The author flags this as needing work: "Should bake something better than stock godot noise textures (which are 8 bit, among other issues)."

**Check**
- The planet reads well from afar even with stock noise textures; the author says "I think it looks really nice already from afar, even with just stock godot noise textures." No close-up quality check is reported; the SDF is explicitly unfinished.

**Why**
Sphere-assisted marching gets the ray close before the normal is computed, so the surface is evaluated where it matters instead of stepping blindly. The 8-bit stock noise is the known weak link: the SDF's quality caps the surface's quality, and baking a better SDF is the stated next step, not more marching steps.

## Phase 2: March the atmosphere separately, accumulating scattering

**Do**
1. Render the atmosphere by stepping through it at small steps, accumulating Rayleigh and Mie scattering "for the final albedo and alpha" (author's words).
2. Put the atmosphere fragment shader on its own box mesh bound, separate from the surface shader.

**Check**
- The atmosphere reads as a separate layer over the surface; no scattering coefficients, step counts, or visual targets are stated.

**Why**
Surface and atmosphere are different optical problems (opaque SDF surface vs. participating medium), so they get separate shaders and separate bounds. Keeping them apart lets each be tuned and costed on its own.

## Phase 3: Measure first, optimize later, and doubt the approach openly

**Do**
1. Run the demo unoptimized and record the cost: "around 0.75-1ms per frame" (author's words). No hardware is named.
2. Do not optimize yet. The author expects the cost to balloon as "bells and whistles" (clouds among them) are added, and expects "a lot of performance magic to be done" later.
3. Plan clouds as a later addition ("I want to add clouds later but haven't looked into how yet") and plan to evaluate the same SDF on the CPU for collision checks, which is "evidently not implemented yet".
4. Decide fragment vs. compute shaders later: the author has "heard compute shaders might give more control" and is unsure whether that control is needed.

**Check**
- The sanity check the author asked the subreddit for: whether ray marching SDFs is the right approach at all, given that "there aren't really any big commercial games that go for this approach" (author's words). No commenter answered the technical question in the retrieved comments.

**Why**
An unoptimized measurement is the honest baseline: 0.75-1 ms with nothing optimized tells the author how much headroom the bells and whistles actually have. Asking the approach question before committing to optimization is the decision the post is really making; the demo exists to make that question answerable.

## Failure modes

- **Stock-noise SDF.** Stock Godot noise textures are 8-bit, among other issues the author does not enumerate. Fix (author's plan): bake a better SDF. Do not add marching steps to compensate for a weak field.
- **Cost ballooning.** Every added feature (clouds first) is expected to raise the 0.75-1 ms figure. Fix: keep the unoptimized figure as the baseline and re-measure per feature; do not optimize before the features exist.
- **Fragment vs. compute uncertainty.** The author does not know whether compute shaders are needed. Fix: decide after the fragment-shader version's costs are measured, not before.

## AAA studio practice

The author's open question, whether any big commercial game uses ray-marched SDFs, has a partial answer, and the partial answer is the useful one: a shipped game did build its world from SDFs, but it meshed them rather than ray marching them in a fragment shader. No shipped title was found ray marching whole planets in fragment shaders the way this skill does, and none is claimed here.

- **A shipped SDF world exists, and it meshed the field on compute shaders.** Media Molecule's *Dreams* built sculptures from lists of simple SDF elements, stored the compound SDF function in 83-cubed fp16 volume texture blocks, and meshed each block independently with marching cubes on a compute shader, in a prototype by Alex Evans presented at Umbra Ignite 2015. That is a different rendering choice from this skill's fragment-shader ray marching, and the difference matters: *Dreams* paid the meshing cost once per edit and then rasterized triangles, while this skill pays a marching cost per pixel per frame. The production lesson is to keep the two costs separate in any comparison, and to decide fragment vs compute only after the fragment version's cost is measured, as the author already plans. Source: https://www.slideshare.net/slideshow/umbra-ignite-2015-alex-evans-learning-from-failure-prototypes-rd-iteration-and-arriving-at-great-by-throwing-away-lots-of-almostgreat/52801357
- **Shipped planet games generate continuously and store nothing, with one seed defining the planet.** Hello Games' *No Man's Sky* runs a continuous pipeline of voxel-based world generation, polygonization, texturing, population, and simulation as the player approaches, from a single seed per planet, and its GDC 2017 presentation describes flying off a planet, to another, and back as the primary design goal, with distances given real meaning. The discipline to borrow is the nothing-stored contract: the same SDF evaluated from the same inputs must return the same surface at orbit distance and at close range, or the planet has two different surfaces and the approach question is unanswered. Source: http://www.polygon.com/2017/3/2/14790028/no-mans-sky-was-flat-procedural-world-generation-maths
- **Seamless orbit-to-surface needs 64-bit positioning and streamed detail tiers, not one shader doing everything.** Cloud Imperium's *Star Citizen* converted its engine to 64-bit coordinates for solar-system-sized spaces, and streams nested object containers (a planet, a station, points of interest on the surface) in the background, with physically based atmospheres using multiple light scattering. The parallel for this skill is a warning, labeled as an inference: a single fragment shader on a box bound is the demo, and a production version would split the problem into distance tiers with streamed detail, because one marching loop cannot cheaply serve both a whole planet and a close-up surface. Source: https://www.digitalfoundry.net/articles/digitalfoundry-2020-star-citizen-tech-focus-alpha-3-point-8
- **Production atmosphere rendering separates the scattering problem from the surface and precomputes the expensive parts.** Epic's Sky Atmosphere technique (Sebastien Hillaire, SIGGRAPH 2020 / EGSR 2020) renders a planet's atmosphere from ground to space views with Rayleigh and Mie scattering plus ozone absorption, using lookup tables to evaluate the expensive parts of the lighting integral at lower resolution, decoupled from screen resolution, with multiple scattering approximated in real time. This skill already separates the atmosphere into its own shader; the next production step, labeled as an inference, is to move the scattering accumulation into precomputed tables instead of stepping through the atmosphere at small steps per pixel, and to record the step count and table resolution beside the frame cost so the trade is visible. Source: https://blog.selfshadow.com/publications/s2020-shading-course/hillaire/s2020_pbs_hillaire_slides.pdf

**Agent automation**

Write `planet-perf-manifest.json` beside every run, before declaring the run done, with exactly these fields: hardware name, Godot version (recorded, never assumed), frame time in milliseconds unoptimized, marching tolerance value as used, SDF source and bit depth, surface step count as used, atmosphere step count as used, and the distance bands tested (afar and close-up, at minimum). Fail the run if any field is empty, because the author's 0.75-1 ms figure is meaningless without hardware and without the settings that produced it. Then run these gates in order: (1) baseline gate, record the unoptimized frame time and hardware before any optimization, and re-measure after every added feature (clouds first), never optimizing before the feature exists; (2) SDF bake gate, record the SDF bit depth and flag 8-bit stock noise as the known weak link, and do not add marching steps to compensate for a weak field; (3) continuity gate, render the same SDF from orbit distance and from close range and record whether the surface matches at both, with any pop or mismatch logged as a continuity failure; (4) CPU-parity gate, when CPU collision evaluation is implemented, evaluate the same SDF on the CPU at recorded sample points and record the distance between the CPU surface point and the GPU marched point against the recorded tolerance, or record the gate as not yet implemented; (5) fragment-vs-compute gate, record the fragment-shader frame cost at each distance band before deciding on compute shaders, so the decision is made from measured costs, not from the author's uncertainty. No shader code, SDF formula, scattering coefficient, step count, tolerance value, or hardware figure may be written into this manifest unless it was read from the shader or the run actually used.

## The human method, distilled

1. **Demo the risky approach first, at small scale.** A little demo that renders planets from afar and up close is enough to ask whether the approach is sound.
2. **Name the weak link yourself.** The SDF (stock 8-bit Godot noise) is flagged by the author before anyone else has to find it.
3. **Measure before optimizing.** One unoptimized frame-time figure, stated with its limits, beats an optimized number with no baseline.
4. **Keep the hard parts separate.** Surface shader, atmosphere shader, and (later) CPU collision evaluation of the same SDF are three problems, not one.
5. **Ask the approach question in public.** If no big commercial game uses the approach, say so and invite correction, rather than building further on an unexamined bet.

**Depth status:** PARTIAL. The marching method, the two-shader box-bound structure, the scattering model, the SDF weakness, and the unoptimized frame cost are all stated exactly by the author. No Godot version, shader code, SDF definition, scattering coefficients, step counts, tolerance value, or hardware is stated, and the comments add nothing technical. What would reach FULL: the shader sources, the SDF construction, and the frame cost on named hardware, plus the author's answer on fragment vs. compute shaders. Do not invent shader code, SDF formulas, or hardware figures: none is stated.
