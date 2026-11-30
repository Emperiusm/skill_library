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

## The human method, distilled

1. **Demo the risky approach first, at small scale.** A little demo that renders planets from afar and up close is enough to ask whether the approach is sound.
2. **Name the weak link yourself.** The SDF (stock 8-bit Godot noise) is flagged by the author before anyone else has to find it.
3. **Measure before optimizing.** One unoptimized frame-time figure, stated with its limits, beats an optimized number with no baseline.
4. **Keep the hard parts separate.** Surface shader, atmosphere shader, and (later) CPU collision evaluation of the same SDF are three problems, not one.
5. **Ask the approach question in public.** If no big commercial game uses the approach, say so and invite correction, rather than building further on an unexamined bet.

**Depth status:** PARTIAL. The marching method, the two-shader box-bound structure, the scattering model, the SDF weakness, and the unoptimized frame cost are all stated exactly by the author. No Godot version, shader code, SDF definition, scattering coefficients, step counts, tolerance value, or hardware is stated, and the comments add nothing technical. What would reach FULL: the shader sources, the SDF construction, and the frame cost on named hardware, plus the author's answer on fragment vs. compute shaders. Do not invent shader code, SDF formulas, or hardware figures: none is stated.
