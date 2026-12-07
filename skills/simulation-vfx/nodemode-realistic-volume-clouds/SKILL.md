---
name: nodemode-realistic-volume-clouds
description: "Build a realistic volume cloud in Blender Geometry Nodes with Default Cube's free NodeMode library: SDF-remesh a Voronoi-inflated blob, run a density-only fire/smoke simulation molded by a collider, freeze one frame with the rest node, deform the volume at low resolution through grid-to-points and rasterized points, then render it with a Principled Volume material in Cycles with noise and a 0.4 to 0.6 Map Range. FULL on caption and comment evidence; no media download, no frames. Trigger when a Blender scene needs a still, realistic cloud volume. Distinct from the NodeMode introduction skill: a complete volume-cloud build, not a tool overview."
---

# Realistic Volume Clouds: Geometry Nodes Smoke Sim, Collider Molding, and Low-Resolution Deformation

## Purpose

This skill reconstructs the workflow from the video's full captions and comments, step by step, so another agent can follow the same process. Every phase has three parts: **Do** (the action), **Check** (how the human verifies it), and **Why** (the principle). The core method is: make a lumpy blob, run a density-only smoke sim on it, mold it with a collider, freeze one good frame, deform the volume at low resolution and reapply it at full resolution, then add material detail with noise.

## Source

Creator: Default Cube (CGMatter). YouTube video: "Realistic Clouds - Blender Geometry Nodes Tutorial", https://www.youtube.com/watch?v=XXuIxMq4NqE (uploaded 2026-12-01, 808 seconds, 10,727 views at scan time). Captions: 395 segments via the innertube extractor, read in full. Comments: 27 retrieved with yt-dlp metadata only. 2026-12-02 scout run, audit 8. Frame verification added 2026-12-07 (re-scan, scout audit): a media download succeeded and 12 frames were read firsthand, confirming the Rest node reads Frame 85.000 and the Volume Cube sampling integer reads 50 (see Phase 3 and Phase 4 notes). Distinct from the NodeMode introduction skill (frame-verified NodeMode nodes, 2026-11-09): that skill is a tool overview; this one is a complete volume-cloud build that uses NodeMode. Do not merge their node lists. The exact .blend setup is members-only at https://www.cgmatter.com/ and was not retrieved. No Blender version is stated.

## Tools used

**Blender**, **Geometry Nodes** (simulation zone, fire/smoke solver, SDF remesh, Voronoi, rest node, grid-to-points, rasterized points, volume cube, get named grid / sample grid), **NodeMode** (the author's free Blender node library; see the NodeMode note in Phase 1), **Cycles**, **HDRI** world lighting, **Principled Volume** material. No Blender version is stated; do not claim one.

## AAA studio practice

This skill builds one still cloud by freezing a simulated frame. AAA cloud systems do the opposite at the system level: they keep clouds parametric and animated, authored through coverage and weather models rather than baked from one sim. The practices below are borrowed as discipline for the still build, and the divergence is stated plainly: freezing one frame is this skill's method, not the AAA method.

- **Author clouds as instructions, not assets.** Guerrilla's Nubis system for Horizon: Zero Dawn used no assets, only sets of instructions from an authoring system defining where to draw clouds, what type, and transitions and detail characteristics, with a density model, Perlin-Worley noise generation, and a weather simulation; the prototype rendered a variety of cloud types in under 2 milliseconds on PlayStation 4, and the SIGGRAPH 2017 talk framed authoring on a regional scale, animation and transitions, and integration into the atmospheric system as the production problems. Nubis, Evolved (SIGGRAPH 2022) pushed the same system into skies, environments, and VFX for Horizon Forbidden West, and Nubis3 (SIGGRAPH 2023) moved to voxel-based clouds that hold up when flown through. The discipline to borrow: keep the cloud defined by its parameters (emission, vorticity, rest frame, resolution, Map Range) in a record that can regenerate it, so the frozen frame is a chosen output of a repeatable setup, not a one-off bake that cannot be remade. Sources: https://advances.realtimerendering.com/s2017/index.html and https://advances.realtimerendering.com/s2022/index.html
- **Low resolution for feedback, full resolution for the final, with regions of interest.** On The Good Dinosaur, Pixar built storm clouds from roughly 1,000 curve primitives with layered fluid simulations, used layers of 4D noise for advection and evolution, drove clustered Houdini Pyro simulations from the procedural volume in selected areas, and relied on a microvoxel rasterization representation whose scalability meant low resolutions gave fast, trustworthy feedback while memory stayed controlled at high resolutions, with per-curve shading rates and ROI controls for quick final-quality feedback. That is the same ladder as this skill's 100, then 200, then 300 resolution steps, and the same reason the deformation is designed at low resolution and applied at full resolution in Phase 4. Source: https://research.pixar.com/docs/2016.SiggraphTalks.WR.pdf
- **Cache sims at several speeds, layers, and frequencies, and let light scatter through them.** For The Avengers, Weta Digital built about 5 km of volumetric clouds in every direction in Houdini, cached "quite a few sims running at different speeds and different layers that had volumetrics at different frequencies," and used a light-scattering approximation so light bled through the cloud and lit other parts of it. The lesson is that one sim at one speed and one frequency is a thin cloud: if the frozen frame reads flat, the missing ingredient is layered frequency (the sim plus the material noise in Phase 5), not a higher single resolution. Source: https://www.fxguide.com/fxfeatured/vfx-roll-call-for-the-avengers/
- **Volumetric clouds as part of the sky system, not a lone volume.** Epic's Unreal Engine 4.26 Volumetric Cloud component interacts with Sky Atmosphere, Sky Light, and up to two directional lights, receives volumetric shadows from meshes and clouds, and updates lighting and shadowing in real time with time of day. The check to borrow is the lighting integration check: a cloud rendered against a flat background proves the volume, not the shot, so the acceptance render must use the scene's HDRI and sun direction, as Phase 5 does, and a cloud that only reads under one light is not finished. Source: https://www.unrealengine.com/blog/unreal-engine-4-26-released

**Agent automation (this skill only, no settings imported)**

1. Write a `cloud-manifest.json` before baking: Blender version as read from the file (record "unstated" if absent), NodeMode node names used, density emission (5 to 0 over 12 frames), vorticity (3), substep and cell-size values as set (record "unstated" if the author never states them, do not invent numbers), collider name and keyframe range, rest-node frame, grid size as read from the spreadsheet editor, resolution ladder values (100, 200, 300), and Map Range (0.4 to 0.6). Refuse to bake until the manifest lists every value the captions do state and marks every unstated value as unstated.
2. Resolution-ladder gate: render the frozen frame at resolution 100, then 200, then 300, saving each render with its resolution in the filename, and record a sharpness verdict per step in the manifest. Do not raise the resolution until the low-resolution deformation (flat bottom, noise breakup, brightness) reads correctly; raising it first hides a deformation error behind voxel density.
3. Brightness round-trip check: record the density grid statistics (minimum, maximum, mean) from the spreadsheet editor before the grid-to-points round trip and after it, and record that the division step from Phase 4 was applied. If the after statistics differ beyond a visual parity check on the two renders, the round trip failed and the division step must be re-examined; do not record the author's forum-sourced fix as verified.
4. NodeMode drift gate: list every NodeMode node used, check each against the currently installed NodeMode library, and record any missing or renamed node in the manifest with the date checked. The author states the nodes keep fundamentally changing and docs are pending, so a node list without a check date is stale by definition. Also record the unresolved collider critique in the manifest as an open question (how much of the final shape comes from the base blob versus the collider), with the author's judgment, not a measured split, until a collider-disabled bake is run as a deliberate experiment.

## Phase 1: Make a cloudlike base shape in NodeMode

**Do**
1. Start with a cylinder, "quite short", and transform it into a longer shape.
2. Apply a remesh: "I like SDF remsh cuz what it does is create a uh uniform type of geometry. Bring up the resolution." No resolution number is stated.
3. Inflate outward along the normal with a Voronoi-based inflation: "we want to go outwards along the normal. In other words, we want to use a inflation based on a Vorono." Bring the scale down until it reads bulbous, invert the 0-to-1 range to 1-to-0 ("a quick inversion where 0 to 1 turns to one to zero"), and lower it a bit.
4. Apply another SDF remesh, then blur the position (smoothing). Turn the whole chain into a node group called "base cloud."
5. Work in NodeMode: "Everything I'm going to be doing here is using Blender node mode. If you see something you don't have, that's what's going on." At the end: "under node mode the software is available to everybody for free if you want to follow along. But if you want this exact setup that you can tinker around with and create clouds yourself, check out cgmatter.com."

**Check**
- The shape reads bulbous and cloudlike before any simulation. The inversion check is visual: after inverting, the bulbous read appears. The second remesh plus blur is the smoothing check.

**Why**
The sim needs a plausible starting volume, not a perfect cloud. Uniform SDF-remeshed geometry gives the solver an even starting point, and the Voronoi inflation gives the lumps the sim will break up. Detail is added after the sim (Phase 3), not before it.

NodeMode note (comments, corrections): commenter verebellus states "all of this can be done in normal blender, even with the stock nodes. But his free node library makes it a lot more streamlined. NodeMode is entirely optional i think." Commenter enderprism calls the video promotion for a "vibe-coded fork". Commenter filip.wikstrom asks for documentation on how the APIC solver works; the author replies "ya i gotta bruteforce all the docs eventually - once many of the nodes settle down - they keep fundamentally changing atm." Treat NodeMode as the author's free, still-changing node library with docs pending, optional per one commenter, not as stock Blender. The APIC solver is named only in that comment; the captions name the fire/smoke solver for the sim in Phase 2, and no APIC role in this cloud is stated.

## Phase 2: Run a density-only smoke simulation, molded by a collider

**Do**
1. Build a simulation zone with the fire/smoke solver, with delta time set to DT ("what our time interval is between frames"). Do not connect the base geometry directly: it is the emitter. The volume goes to the output and back into the simulation; the geometry is used as the emitter.
2. Set the simulation to calculate density only: "no need for temperature or fuel there. There's no fire involved in any sense." The author states this makes the sim run "a tiny bit faster."
3. Emit density 5, keyframed to 0 over 12 frames: "I'm going to start off by emitting a certain density. Call it five. Key frame this. And then over I don't know 12 frames this goes to zero." Interpretation, author: "we're adding adding and then there will be no more left. So there's a limited amount."
4. Kill the initial velocity so it does not shoot up, except for buoyancy force. Turn vorticity up to 3 ("verticity is how much it kind of curls on itself"). Turn substeps up and use a lower cell size: "this is where you increase the quality." No substep count or cell size is stated.
5. Add a collider object (a cube, renamed "collider"), brought in under colliders and set to relative, and move it through the cloud to mold it: "it would be much easier to just create an object, some kind of cube over here, hitting the cloud. We're going to in a sense mold it to where it needs to go."
6. Save the collider motion: keyframe the first frame and enable auto keyframing ("That's very important"), then swipe and rotate the collider to make interesting shapes. The author notes playback freezes because the setup is not fully optimized, and calls the result "almost good enough."

**Check**
- Playback shows a basic smoke simulation, made to be as close to real time as possible, then stationary-ish and broken up by the density-only setting. The collider check is visual: the cloud interacts with the collider "in a nice way." The motion is saved in keyframes, so the sim can be baked.

**Why**
Density-only is a deliberate simplification: a cloud needs density, not fire, so temperature and fuel are wasted computation. A limited emission (5 to 0 over 12 frames) gives a finite cloud instead of a continuous plume. The collider replaces custom forces: pushing a volume with an object is easier to direct than inventing a force field, and the keyframed collider motion is what makes the molding repeatable.

Unresolved critique (comment): TheMCFisk asks, "if your going to beat the smoke up with a collider then whats the point of making a lumpy blob that has zero influence on the final shape of the cloud." No author reply is in the retrieved comments. The critique is recorded, not resolved: the captions do not state how much of the final shape comes from the base blob versus the collider.

## Phase 3: Bake, freeze one frame with the rest node, and add detail after the fact

**Do**
1. Bake the simulation: "with our simulation, I can bake this. It's going to go pretty dang quickly." A higher-resolution simulation could have been used to begin with; the author instead adds detail after the fact, "which is a cool little trick."
2. Hide the collider, then pick a frame to keep, around frame 84. Use the rest node to extract and freeze a frame: "use the new rest node, which you could think of as saying, I'm going to extract a frame and freeze it. If I set this to 10, it will look at frame 10." The author sets it to "frame 80ish." Frame verification 2026-12-07: the on-screen Rest node reads Frame 85.000.
3. Check the density grid in the spreadsheet editor: the volume grid "has a size of half a gigabyte. It's simulating really, really densely."

**Check**
- The frozen frame is a good cloud shape. Frame 50 and frame 100 give different clouds: "I could go back to like frame 50. This will give a different cloud. I can go to frame 100. This will give an even more different cloud. We kind of get many of them for free." The rest node is the check that the chosen frame stays frozen while the sim is scrubbed.

**Why**
Baking separates the sim from the shape choice. Freezing one frame turns a moving simulation into a still asset, and the rest node makes the frame choice reversible: many clouds for free from one bake, instead of one cloud per sim run.

## Phase 4: Deform the volume at low resolution, then reapply it at full resolution

**Do**
1. Build a volume cube from the bounding box of the volume, with minimum and maximum set to match, so the resolution can be controlled: "we could do 100 by 100 by 100."
2. Transfer the density data in: use get named grid for the density grid, then sample the grid (volume to field to volume) at a lower resolution. The author adds an integer set to 50 for the sampling resolution.
3. Convert the grid to points: "grid to points... it creates this very dense like every voxil is a point basically. But it also stores this density value." Deform the points, then send the data back with a rasterized points node, which "takes points and it kind of samples them into a volume," connecting the density field to turn it back into a grid.
4. Correct the brightness change from the round trip: rasterization changes brightness because density is accumulated or averaged, and the fix, which the author "read on a forum, I didn't figure this out myself," is to get a second grid adding one, then divide one grid by the other, so the result is "just a resolution change, but they're the same brightness overall." The author is explicit about the limit of his understanding: "I'm going to be honest, I don't really get it." Record the division step as an author-reported forum tip, not as a verified mechanism.
5. Flatten the bottom with a position function, not a transform: scaling on Z with transform geometry "ends up looking super weird." Use generated coordinates, a custom field that "normalizes the X, Y, and Z" and "increases linearly as you go up the Z-axis, starting at zero and going up to one." Multiply the position by a custom XYZ (X and Y equal to 1, Z from the function), mixed with the default value of 1, so the bottom (generated coordinate 0) is multiplied by roughly 0 and the top is unchanged.
6. Add noise breakup: a noise texture with normalize off, so it can be positive or negative in any direction, at a scale and strength that are not stated, kept low so it is not too strong and "makes it look fluffier."
7. Turn the sampling integer into a resolution parameter defaulting to 100, then raise it: 200 looks "instantly looking sharper," 300 "even better." Store the result as a named grid called density back onto a volumetric. The author: "remember we did all this stuff on the down sampled version. So, if I get rid of that, which is going to be expensive, we should in theory get the exact same thing but at a higher resolution."

**Check**
- The low-resolution deformation reads correctly (flat bottom, noise breakup) before the resolution is raised. The brightness check is the division step: same brightness after the round trip. The resolution check is visual sharpness at 100, 200, and 300.

**Why**
A high-resolution volume is hard to deform directly, so the deformation is designed cheap and applied expensive. Volumes cannot be transformed directly, so the points workflow is the medium that carries a position function into the volume. Flattening by a Z function, rather than a uniform Z scale, is what keeps the top unchanged while the bottom flattens, which matches how real clouds are flat on the bottom (the author's stated observation: "clouds are fairly flat on the bottom, and we didn't really capture this in our simulation").

## Phase 5: Render the cloud with a Principled Volume material in Cycles

**Do**
1. Render in Cycles with HDRI world lighting, "cuz the cloud needs to catch the sun."
2. Turn the volume into a material: set the material to inherit the material "cloud," then use a Principled Volume node, which reads the density grid and "multiplies by whatever value" to thicken it.
3. Make the cloud perfectly white. Play with anisotropy: the author states "I don't quite understand what it does, but I think a negative value makes it look slightly more cloudlike." Record the negative-anisotropy claim as author speculation, not a verified setting.
4. Add material detail with a noise texture: normalize on, coordinates set to 3D position so it is uniform, connected into density. Replace a greater-than threshold with a Map Range from 0.4 to 0.6 around the noise center of 0.5 for higher contrast. Bring the scale "very low," the detail "very high," roughness up, detail up, and overall density up. No numeric values for scale, detail, roughness, or density are stated beyond the Map Range 0.4 to 0.6.

**Check**
- Before/after comparison: "Can you tell that there's more detail in here? Especially if I bring up the roughness all the way up. This makes it look super super soft." The check is the softness and detail in the render, not a number.

**Why**
Material noise is the second detail pass after the sim: the sim gives the shape, the noise gives the soft, broken-up surface that a smooth volume lacks. Map Range around the noise center is the contrast control that keeps the detail from washing out or clipping.

## The human method, distilled

1. Start lumpy, sim briefly, mold with an object. The blob, the density-only sim, and the collider each do one job; none is asked to do all three.
2. Limit the emission, then freeze one frame. 5 to 0 over 12 frames, then the rest node. One bake, many clouds.
3. Design the deformation cheap, apply it expensive. Low-resolution points workflow first, full resolution after, with a brightness correction for the round trip.
4. Flatten with a function, not a scale. Generated Z coordinates move the bottom and leave the top alone; a uniform Z scale looks wrong.
5. Add detail in the material, not the sim. Noise plus Map Range contrast is the softness pass, after the shape is locked.
6. Say what you do not understand. The brightness-division fix and the anisotropy value are both stated as borrowed or speculative. That honesty is what keeps them from being copied as verified settings.

## Failure modes

- **Collider erasing the base blob's contribution.** Raised by a commenter, unresolved in the retrieved comments. Do not claim a split of influence between blob and collider.
- **Brightness shift after the grid-to-points round trip.** The author's forum-sourced division fix is recorded as reported, not verified. Check brightness after the round trip before raising resolution.
- **Expecting NodeMode docs or stable nodes.** The author states the nodes keep fundamentally changing and docs are pending. Expect the exact node set to move.
- **Expecting the exact .blend file for free.** The exact setup is members-only on cgmatter.com; NodeMode itself is free, the setup file is not.

**Depth status:** FULL on caption and comment evidence. Full captions (395 segments), 27 comments, exact parameters where the author states them (density 5 to 0 over 12 frames, vorticity 3, rest frame around 80, 0.5 GB grid, 100/200/300 resolution, Map Range 0.4 to 0.6). No media download, no frames. What would add detail: the members-only .blend file, the NodeMode docs (pending per the author), and the unstated node values (remesh resolution, noise scale/strength, substep/cell-size numbers).
