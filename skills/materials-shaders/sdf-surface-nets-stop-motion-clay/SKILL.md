---
name: sdf-surface-nets-stop-motion-clay
description: "Sculpt stop-motion clay in three.js with coding agents: SDF shapes meshed once with surface nets, fine clay detail in a fragment-shader bump sampled from rest position, 12 fps motion on twos with a per-frame vertex-jitter boil, a macro-lens post pass, and an Agent Skill loop that writes the scene, renders it, checks frames, and fixes what looks off. Trigger when a three.js scene needs handmade stop-motion clay driven by a coding agent."
---

# SDF Surface-Nets Stop-Motion Clay in three.js

## Purpose

This skill reconstructs the clay workflow from the author's comments,
step by step, so another agent can follow the same process. Every
phase has three parts: **Do** (the action), **Check** (how the human
verifies it), and **Why** (the principle). The core method is: mesh
once, deform in the shader, and let the surface crawl at 12 fps like
real stop-motion clay.

This is a variant of
`materials-shaders/clay-look-threejs-claybound`: a different workflow
(SDF meshing plus an agent-driven loop) for a different clay problem
(stop-motion animation rather than a game-world clay look).

## Source

Creator: fournarin. Reddit post:
https://www.reddit.com/r/threejs/comments/1yiaqfw/i_taught_coding_agents_to_sculpt_stopmotion_clay/
(r/threejs post 1yiaqfw, score 41, 6 comments; all 6 retrieved; post
selftext empty) | 2026-12-12 scout run, audit 6. Live demos:
https://fournarin.github.io/claymation/ (not inspected; no live
browser in this loop). Code, MIT: https://github.com/fournarin (repo
not inspected).

## Tools used

**three.js**; SDF (signed distance field) shapes; surface-nets
meshing; **MeshPhysicalMaterial** with an `onBeforeCompile` patch;
coding agents (Claude Code, Codex, Cursor) driving a packaged Agent
Skill. No three.js version, SDF resolution, noise amplitude, bump
scale, or shader code is stated in the retrieved evidence; none is
claimed here.

## Phase 1: Build each shape as an SDF, mesh it once with surface nets

**Do**
1. Start every shape as an SDF.
2. Mesh it with surface nets when the scene is built.
3. "Press" it at build time: random lumps, thumb dents, and baked
   ambient occlusion.
4. Never re-mesh while it animates: "Each piece is meshed once when
   the scene is built, and nothing is re-meshed while it animates."

**Check**
- The SDF carries only the coarse stuff: "low-frequency lumps and a
  couple of broad thumb dents per piece, baked in at build time." If
  a shape needs to change, it is a new piece meshed at build time,
  not a live re-mesh.

**Why**
- Meshing is the silhouette's job. Re-meshing during animation would
  make creases pop. The author's answer to that worry, verbatim in
  substance: "the meshing carries the silhouette and the shader does
  the clay character."

## Phase 2: Put the fine clay detail in the fragment shader

**Do**
1. Put finger smudges, small thumb cups, and fingerprint ridges in
   the fragment shader "as a bump on the normal."
2. Use a MeshPhysicalMaterial with an `onBeforeCompile` patch "for
   noise, faint fingerprints and bump."
3. Sample the bump detail from the rest position, "so the prints stay
   glued to the surface while it crawls."
4. Keep everything matte with fingerprints in the shader, except the
   eyes: "the eyes are the only shiny thing and everything else is
   matte."

**Check**
- Prints must stay glued while the surface crawls. Rest-position
  sampling is the mechanism; if prints slide, the sampling is wrong,
  not the noise.
- The read must be clay, not plastic. The author: "the hardest part
  was making it read as clay and not plastic."

**Why**
- Detail in the shader survives animation; detail baked into the SDF
  would re-mesh and pop. The division is explicit: coarse in the SDF,
  fine in the shader.

## Phase 3: Animate on twos with a shader boil, never re-meshing

**Do**
1. Pose with transforms plus "a volume-keeping squash on the group,
   so there's nothing to pop."
2. Run motion "on twos at 12 fps with a small boil, so the surface
   crawls between poses like real stop-motion."
3. Make the boil a vertex jitter after meshing: "On each new frame
   the vertex shader pushes the surface along its normal by a tiny
   amount of value noise seeded by the frame number." No jitter
   amplitude is stated; do not invent one.

**Check**
- The boil must crawl, not pop: vertex jitter after meshing, seeded
  per frame, keeps the surface moving without changing the mesh.

**Why**
- Stop-motion clay boils between frames. A post-meshing vertex
  jitter reproduces the crawl without the cost or the popping of
  re-meshing.

## Phase 4: Finish with a macro-lens post pass

**Do**
1. Add a post pass: "tilt-shift blur, vignette and grain for the
   macro-lens look."

**Check**
- The scene must read as a photographed miniature, not a clean
  render. No post-pass values are stated.

**Why**
- The post pass sells the scale. Tilt-shift, vignette, and grain are
  what make a rendered scene read as tabletop macro photography.

## Phase 5: Package it as an Agent Skill

**Do**
1. Package the workflow as an Agent Skill: "you can ask Claude Code,
   Codex or Cursor for 'a snail on a mossy log' and it writes the
   scene, renders it, checks the frames and fixes what looks off."
2. Ship worked examples: "The clips in the video are the worked
   examples in the repo."
3. Invite the loop the author uses: "Drop something you'd like to see
   in clay and I'll sculpt it and reply with a clip."

**Check**
- The agent loop verifies against rendered frames, not against code.
  No prompt text, check criteria, or fix rules are stated beyond
  "checks the frames and fixes what looks off."

**Why**
- The skill is the product as much as the clay: the workflow is
  meant to be driven by a coding agent, with the rendered frame as
  the verification step.

## AAA studio practice

- **Surface nets as the meshing algorithm.** Surface Nets
  extracts an isosurface mesh from a signed distance field
  sampled on a regular grid, placing one vertex per cube that
  contains the surface and connecting adjacent vertices, with
  normals estimated from SDF derivatives by central differencing
  and interpolation along voxel cube edges. Chunks must be
  padded with a 1-voxel border copied from neighbours so chunk
  seams join. That padding rule is the production detail this
  skill's "mesh once" rule needs at chunk boundaries, if the
  scene ever grows past a single SDF volume. Source:
  https://docs.rs/fast-surface-nets/0.2.1/src/fast_surface_nets/lib.rs.html
- **SDF voxel engines re-mesh only what changed.** In a
  procedural SDF voxel engine, the SDF values are written back
  and only affected chunks get re-meshed, and the mesh is
  smooth with no staircase artifacts because the surface is
  interpolated between grid samples. The author's stricter rule
  (never re-mesh during animation) is therefore a deliberate
  stylistic choice for stop motion, not a technical limit of
  SDF meshing: re-meshing is available, and the skill rejects
  it because re-meshing would make creases pop. Source:
  https://drewridley.com/blog/building-a-voxel-engine
- **Aardman CG clay: fingerprints are the material.** Aardman's
  CGI Shaun the Sheep work engineered the clay look back in:
  baked fingerprint textures, surface irregularities, slightly
  off geometry, matte chalky response rather than plastic
  sheen, stepped timing referencing the 12 fps stop-motion
  cadence, and custom shaders simulating clay's light
  scattering. In physical claymation, Aardman preserves
  fingertip impressions in Wallace and Gromit as a deliberate
  stylistic choice, and Laika pairs physical puppets with
  3D-printed replacement faces for expression range. This
  skill's shader-bump fingerprints and matte-except-eyes rule
  are the browser equivalent of that same discipline. Sources:
  http://videocue.io/looks/aardman-cg-shaun and
  https://www.toolsforfilm.com/glossary/claymation

**Agent-executable upgrades**

1. **Mesh-once hash gate.** Hash the built geometry buffer
   after the build-time mesh pass and again after an animation
   run. The hashes must be identical: any difference means a
   re-mesh happened during animation and the run fails the
   skill's core rule.
2. **Rest-position print test.** Render the same pose twice
   with the surface crawled to two different boil frames. The
   fingerprint bump must stay glued to the same surface
   points in both renders; sliding prints mean the bump is
   not sampled from rest position, and the run stops for a
   shader fix, not a noise tweak.
3. **Matte-and-eyes check.** Record per piece: roughness and
   shininess settings, with eyes as the only shiny material.
   A render pair (full scene, eyes isolated) verifies the
   rationing in Phase 2 rather than trusting the material
   names.
4. **Boil frame-diff gate.** Compare consecutive frames: the
   difference must be confined to the small per-frame vertex
   jitter along normals, with no silhouette jump. A large
   silhouette change between adjacent frames is a pop, and
   the frame is rejected.
5. **Agent-loop manifest (`clay-run.json`).** For every agent
   iteration, record the scene description hash, the rendered
   frame hash, the defect found on the frame, and the fix
   applied. The loop's verification is the rendered frame,
   per Phase 5, so a fix with no frame hash is not recorded
   as verified.

## The human method, distilled

1. **Mesh once, never during animation**: the SDF carries only coarse
   lumps and broad dents.
2. **Shader carries the character**: fingerprints, smudges, and thumb
   cups live in bump, sampled from rest position.
3. **Boil after meshing**: per-frame vertex jitter along the normal,
   so the surface crawls without popping.
4. **Matte everywhere except the eyes**: shininess is rationed to read
   as clay, not plastic.
5. **Render, check the frame, fix**: the agent loop verifies against
   frames, not against code.

**Depth status:** PARTIAL (author's full technical breakdown in
comments; no numeric parameters: no SDF resolution, noise amplitude,
bump scale, or shader code; post text empty; clip not frame-reviewed).
