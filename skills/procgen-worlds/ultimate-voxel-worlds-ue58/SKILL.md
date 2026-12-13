---
name: ultimate-voxel-worlds-ue58
description: "Design voxel worlds in Unreal Engine 5.8 with Ultimate Voxel Worlds, a free C++ plugin: decide biomes with a graph, paint trees and buildings block by block in a 3D feature editor with variations, blend biome borders in both visuals and height, and explore and edit the same world in-game. Trigger when a UE voxel world needs visual biome design instead of code-only generation."
---

# Ultimate Voxel Worlds in Unreal Engine 5.8

## Purpose

This skill reconstructs the voxel-world workflow from the author's
post and comments, step by step, so another agent can follow the same
process. Every phase has three parts: **Do** (the action), **Check**
(how the human verifies it), and **Why** (the principle). The core
method is: design the world visually with a graph and a 3D feature
editor, then explore and edit that same world in-game.

## Source

Creator: Lord_GkZ. Reddit post:
https://www.reddit.com/r/unrealengine/comments/1yhm28h/free_voxel_plugin/
(r/unrealengine post 1yhm28h, score 21, 10 comments; 8 retrieved on a
second fetch after the first returned an Arctic Shift 422; full post
text recovered) | 2026-12-12 scout run, audit 2. Demo and plugin
link: https://www.fab.com/listings/78cd3a13-7a32-47e1-a4ef-7d05b0ea5a4d
(Fab page not inspected; no live browser in this loop).

## Tools used

**Ultimate Voxel Worlds**, a free C++ plugin for **Unreal Engine
5.8**. No plugin version beyond "for UE 5.8," no graph node names,
and no numeric rule values are stated in the retrieved evidence; none
are claimed here.

## Phase 1: Decide biomes with a graph

**Do**
1. "Use a graph to decide where oceans, mountains, and forests form
   [or any biome imaginable]."
2. "Set rules for details like where snow starts appearing on a slope
   or which rock can contain an ore vein."

**Check**
- The stated check is visual: the world is designed visually, then
  explored in-game. No graph node names, rule values, or preview
  mechanism are stated.

**Why**
- The author's stated goal: "a way to design a world visually and
  then explore and edit that same world in-game." Design-time and
  play-time are the same world, not an export step.

## Phase 2: Paint features block by block in the 3D feature editor

**Do**
1. Open the 3D feature editor and "paint a tree or building block by
   block and give it variations."

**Check**
- Variations are the check: a painted feature must read as varied,
  not stamped identical. No variation parameter is stated.

**Why**
- Hand-painted features plus graph rules: the graph places biomes,
  the editor authors the things inside them. (Inference, labelled,
  from the post's structure.)

## Phase 3: Blend biome transitions in visuals and height

**Do**
1. Apply biome blending rules at transition zones: per the author's
   reply to a commenter, "we have biome blending rules that allow
   you to do that specifically, blend the visual cubes and blend
   height how you want it."

**Check**
- The commenter's stated failure mode: "harsh stair-step walls along
  biome borders" where coastlines or riverbeds meet steep mountains.
  Both the cubes and the height must blend, or the border still
  reads as a wall. No blend distance or falloff value is stated.

**Why**
- Transitions are where voxel worlds betray their grid. Blending
  both the look and the height is the author's answer to the
  stair-step problem.

## Phase 4: Explore and edit the same world in-game

**Do**
1. Explore the designed world in-game, and edit it there. The
   author's pitch is that the designed world and the played world
   are one world, not a baked export.

**Check**
- An edit made in-game must be the same world the graph designed.
  No round-trip or persistence mechanism is stated.

**Why**
- If design and play diverge into separate copies, every edit
  becomes a re-export. One world keeps authoring and playing in the
  same loop.

## Platform note

- The listing states Windows only, per a commenter's question. The
  author: "I havent tested it thats why, but should work on other
  platforms too." Treat Windows-only as the listing's stated
  position and cross-platform as untested author expectation, not a
  verified claim. A commenter also asked for deterministic seeds
  with a fast biome-map preview for large worlds; the author does
  not answer that request in the retrieved comments, so seed
  determinism is not claimed for this plugin.

## AAA studio practice

- **Voxel Plugin 2 (Unreal Engine).** The established voxel
  terrain plugin authors worlds with stamps (height or volume,
  driven by static data, splines, or graphs) layered onto a
  Voxel World, states that all procedural generation is
  deterministic rather than random, and applies materials
  through Surface Types, including Smart Surface Types that
  apply a cliff material on steep slopes or snow above a
  height automatically. Foliage is not handled by the plugin
  directly; it integrates with Unreal's PCG framework, which
  can query voxel terrain and metadata. That is the
  production shape of this skill's graph-plus-editor split:
  graphs decide placement and material rules, a separate
  system scatters the things that live on the terrain. Source:
  https://docs.voxelplugin.com/2.0p8%20-%20v2/design-docs/overview
- **Planetation (2Bit Studios), 80 Level.** The voxel survival
  game redefined its biomes on a single world-spanning Voronoi
  diagram: each cell links to a biome, blending happens between
  neighbouring biomes along shared edges, and perturbing the
  sample locations breaks up predictable straight edges. The
  properties the team relied on were determinism and
  parallelism, and the fix for stale edge data was to
  pre-calculate edges, neighbours, and relations at load.
  That is the direct precedent for this skill's Phase 3: blend
  along shared borders, and compute the border data once
  rather than re-deriving it per sample. Source:
  https://80.lv/articles/learn-how-space-survival-planetation-redefined-voxel-biomes

**Agent-executable upgrades**

1. **Seed-locked regeneration gate.** Record the graph, the
   seed (if the plugin exposes one; the skill's source
   evidence does not state that Ultimate Voxel Worlds is
   deterministic, so determinism is a check to run, not a
   claim), and the generated biome map hash. Regenerate and
   require the same hash. A changed hash on identical inputs
   is logged as non-deterministic generation, and the
   commenter's deterministic-seed request in the platform
   note stays open.
2. **Biome-border transect check.** Sample a line across each
   biome border and record, per sample, the visual material
   and the height. Flag any border where height steps by more
   than one voxel in one cell while the visual material has
   already blended: that is the stair-step wall from Phase 3,
   caught as data rather than by eye.
3. **Feature-variation audit.** For each feature painted in
   the 3D feature editor, count the distinct variations
   stored and record the count in the world manifest. A
   feature with one variation fails the Phase 2 check and is
   logged as stamped identical.
4. **In-game round-trip log.** Record each in-game edit with
   the world state hash before and after, and verify the
   edited world is the same world the graph designed (same
   graph hash, same world identifier). An edit that lands in
   a separate copy fails the Phase 4 rule.
5. **Platform record.** Record the tested platform (Windows,
   per the listing) and mark any other platform untested
   until a run on it is logged. The author's cross-platform
   expectation stays labelled as expectation, per the
   platform note.

## The human method, distilled

1. **Design visually, play in the same world**: no separate export
   step between authoring and exploring.
2. **Rules for placement, painting for features**: graphs decide
   where biomes and details go; the editor authors the features
   themselves.
3. **Blend both look and height at biome borders**, or the grid
   shows.

**Depth status:** PARTIAL (full post text + 8 of 10 comments; no demo
breakdown, no graph node names, no numeric rules, Fab page not
inspected).
