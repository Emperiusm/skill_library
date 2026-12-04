---
name: planet-forest-meshlet-voxel-lod-odin
description: "Design reference for planet-scale forest rendering in a custom engine: nanite-like meshlets up close, LODed voxel trees at mid distance, GPU-built cached chunk voxels far away, VSM far shadows plus CSM close shadows for animated trees, in Odin with a d3d12 backend. States up front that the source is closed, AI-assisted, and unmeasured, and that no tier distance, voxel resolution, or frame figure is stated. Trigger when a forest renderer must cover a whole planet and the shadow problem must be split in two."
---

# Planet Forest Rendering: Meshlet / Voxel Tiers and Split Shadows in Odin and d3d12

## Purpose

This skill is a design document, not a build procedure. It reconstructs the rendering architecture parrin states for a planet renderer, so another agent can reuse its decisions when designing a forest renderer that must cover planetary scales. Every phase has three parts: **Decision** (what must be decided), **Check** (the criterion that verifies the decision), and **Why** (the rationale). Nothing in this skill is an executable build workflow, and no phase pretends otherwise. Cross-read `voxel-hierarchy-aggregate-forest-rendering` (the Chlorophyll Engine design reference) before building: it covers the same family of ideas (virtualized geometry, voxel far field, tile streaming) from a different author and engine, with its own stated limits for Godot 4.7.2.

Read these limits first, because they bound everything below:

- **The source is closed and AI-assisted.** The author states the project is "heavily AI assisted" and "a fine mess of mostly AI generated code", and that it is currently not open source. No code is available to copy.
- **No performance number in this skill is a measurement.** "Remarkably fast" and "not tanking the frame rate too much" are the author's reports. The only hardware named is an RTX 5080 in a comment reply, with the author adding "I have some optimization to do". The performance overlay visible in the video's final frame is unreadable at frame resolution; no number is claimed from it.
- **No tier distance, voxel resolution, shadow-map size, tri count, or cascade count is stated** anywhere in the post, the video description, or the comments.

## Source

Creator: parrin, a game developer of over 25 years, working on a pet project.

- Reddit post: https://www.reddit.com/r/proceduralgeneration/comments/1ybw98m/massive_forests_on_my_planet/ (r/proceduralgeneration post 1ybw98m, score 31, 8 comments, posted 2026-12-03 10:03 ET).
- Video: "Vegetation", https://www.youtube.com/watch?v=crkwVmo4DgE (243 s, uploader panz0r, no caption tracks). The video was downloaded under the scout's pre-approved allowance and 12 frames were reviewed firsthand: close canopy, aerial forest plain, planet limb from space, and a mountain vista. No code, editor UI, or parameter is visible in any sampled frame.

Evidence: full post text, video description, all 8 retrieved comments, the downloaded video, and the 12 frames. The description matches the post text on every technical claim.

## Tools used

Tools used: **custom engine**, **d3d12 rendering backend**, **Odin**. No engine version, Odin version, or toolchain detail is stated.

## Phase 1: Render the forest in three distance tiers

**Do**
1. Up close, use "a nanite-like approach for rendering high poly meshesh up close" (author's spelling). The description version: "Streamed meshlets up close".
2. At middle distance, use "lodded voxel representations of individual trees".
3. At far distance, fall "back on voxel representation of large chunks of trees, which are built in sections on the GPU and cached".

**Check**
- Frames reviewed firsthand confirm the tiers exist as views, not as code: close canopy, an aerial forest plain to the horizon, and the whole planet limb from space. No frame shows a tier boundary, a pop, or a voxel structure, and no boundary distance is stated.
- The author's own check is speed: "Got it to run remarkebly fast." No frame rate, resolution, or scene size is stated, so speed is a report, not a measurement.

**Why**
Each tier pays only for what its distance needs: full meshlets where the eye can see detail, per-tree voxels where shape matters more than leaves, chunk voxels where the forest is texture. Building the chunk voxels in GPU sections and caching them moves the voxelization cost out of the frame.

## Phase 2: Split shadows into far VSM and close CSM

**Do**
1. Use VSM for far shadows and CSM up close. The author: "I'm using a combination of VSM for far-shadows and CSM up close to deal with animated trees." The description matches: "Combination of VSM for far shadows and CSM for close animated shadows."
2. Add "lots of nifty occulsion culling, shadow lodding and other stuff" (author's spelling). No culling method, shadow-map resolution, or cascade count is stated.

**Check**
- The stated hard problem was shadows at scale: "The biggest challange have been getting shadows performant as I wanted to have high resolution shadows that worked on massive scales."
- The check is the frame rate holding: "it's finally not tanking the frame rate too much." No before/after figure is stated. A dusk frame shows long shadows through trees with no visible shadow acne or peter-panning at frame resolution, but that is a visual note, not a measurement.

**Why**
Far shadows and close shadows are different problems: far shadows need coverage over massive scales, close shadows need to follow animated trees. One shadow technique for both either smears the close trees or costs the whole map; splitting them lets each technique do only its half.

## Phase 3: Direct the AI-assisted code as the architect, and keep it closed until it is clean

**Do**
1. Write the engine in Odin with a d3d12 backend, as a pet project. The author: "It's my little pet project, d3d12 rendering backend, written using Odin."
2. Direct the AI code generation as the architect. The author: "This project is heavily AI assisted of course, unlike everyone else I won't even attempt to hide it. I'm the architect, I know what I need and I know the tech behind it. But I wouldn't be able to write the code this performant in this life time."
3. Keep it closed for now. Asked whether it is open source, the author answers: "Currently not. It's a fine mess of mostly AI generated code even if it started out as something original. At some point I might clean it up and put it up for everyone if anyone would be interested".

**Check**
- The author's experience is the stated authority for the architecture: "I am a game developer and have been for over 25 years. But achieving something like this manually in this short time I would say is near impossible."
- The hardware check is a comment reply: asked "What's your GPU?", the author answers "This is running on a 5080. So yeah.. I have some optimization to do". The 5080 is the only hardware named anywhere in the evidence, and the author frames it as a caveat, not a benchmark.

**Why**
The author's stated division of labor is architecture by the human, implementation speed by the model: the human knows what the renderer must do and what the tech behind it is, the model writes the performant code faster than the human could. The closed-source state follows from that division: the code is a fine mess, and cleanup is the price of publishing it.

## The human method, distilled

1. **Three tiers, one forest.** Meshlets close, per-tree voxels mid, chunk voxels far, GPU-built and cached.
2. **Split the shadow problem.** VSM far, CSM close, because animated trees and massive scales are not the same problem.
3. **Architect, don't hide.** State the AI assistance, state the hardware caveat, keep the code closed until it is cleaned up.
4. **"Remarkably fast" is not a number.** No FPS, tri count, or voxel resolution is stated; treat the speed claim as the author's report, not a measurement.

**Depth status:** PARTIAL. Full post text, video description, all 8 comments, one downloaded video, and 12 frames reviewed firsthand. No code, no voxel resolution, no tier distances, no shadow-map sizes, and no readable performance figure. What would reach FULL: the tier thresholds, the voxel build parameters, the shadow-map configuration, and a measured frame table on stated hardware.
