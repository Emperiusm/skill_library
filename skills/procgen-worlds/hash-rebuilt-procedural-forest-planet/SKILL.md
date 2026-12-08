---
name: hash-rebuilt-procedural-forest-planet
description: "Build a fully forested procedural planet that stores nothing: rebuild ~900K trees per frame from density tiles plus a hash in a custom C++/WebGPU engine (Google Dawn native, emscripten WASM), draw them as impostors, keep the same forest on both targets. DEPTH-LIMITED: 407-character post + 5 comments; tutorial video and code not inspected. Trigger when a planetary-scale forest cannot afford stored geometry."
---

# Hash-Rebuilt Procedural Forest Planet: Nothing Stored, 900K Trees per Frame

## Purpose

This skill builds a whole forested planet without storing the forest: trees are rebuilt from a hash every frame. Every phase has three parts: **Do** (the action), **Check** (how the human verifies it), and **Why** (the principle). The core method is: rebuild the forest from a hash every frame instead of storing it.

## Source

Post: "Procedural planet, 900k trees per frame, nothing stored" by project_nervland — https://www.reddit.com/r/proceduralgeneration/comments/1yeyypf/ (score 37, 5 comments). Evidence: the full post text (407 characters) and 5 comments, read firsthand. The native Reddit clip was not frame-reviewed. Tutorial video (https://youtu.be/72vK_TkI1Ho) was not summarized and no code was inspected. Scout audit 2026-12-07, audit 5.

## Tools used

Own engine in C++ on WebGPU; Google Dawn library (native build); emscripten (WASM build). No engine name or version stated; do not claim one. Distinct from the per-frame planet geometry clipmap and meshlet-forest skills: this one rebuilds from density tiles + a hash with nothing stored, rather than streaming clipmap geometry or voxel LODs.

## Phase 1: Rebuild trees from density tiles and a hash, every frame

**Do**
1. Derive every tree from density tiles plus a hash, rebuilt every frame. Nothing is stored.
2. Draw about 900K trees at most at a time, out of a whole planet that is forested: roughly 3.5 trillion trees in total (author's figures).

**Check**
- The same view must rebuild the same trees every frame: determinism is the check, since there is no stored data to compare against. A tree that moves between frames is a hash or tile bug.

**Why**
Storage is the bottleneck at planetary scale. A hash is cheaper than 3.5 trillion stored trees, and rebuilding trades memory for compute on every frame.

## Phase 2: Draw the forest as impostors

**Do**
1. Draw trees as impostors. Author's distinction (comments): "There are no billboards here: I'm using impostors (but yeah: I guess we could argue this is still some kind of billboard in the end)."

**Check**
- Impostors must hold up as the camera moves: the author's own caveat is the check to run, not a claim to accept. No camera-move evidence was reviewed in this run.

**Why**
900K full tree meshes per frame is not the budget; impostors are the representation that makes the count affordable.

## Phase 3: Ship one engine to native and to the web

**Do**
1. Build natively on Google Dawn (author: Dawn is the C++-suitable library; WGPU is the Rust one with C bindings).
2. Compile the same engine to WASM with emscripten.

**Check**
- Native and WASM builds must show the same forest: the hash rebuild is shared, the platform layer is not.

**Why**
One deterministic forest, two targets. The platform choice (Dawn vs WASM) must not change what grows where.

## AAA studio practice

No named AAA studio ships a hash-rebuilt forest planet in this exact form, and none is claimed here. What AAA production does establish is the governing rule this skill states outright: at planetary scale, the world is not stored, it is recomputed from a seed, and the proof is that the same seed rebuilds the same world on every machine. The two shipped precedents below differ in representation (voxels and authored trees, not hash-rebuilt impostors), and that difference is stated, not blurred.

- **Hello Games, No Man's Sky: deterministic, nothing stored.** No Man's Sky's universe is deterministic: a planet's terrain, weather, plants, creatures, and resources are computed on demand from its seed, so any player visiting the same coordinates sees the same world and nothing needs to be saved between visits; the 18-quintillion-planet scale comes from a 64-bit system identifier, and Sean Murray's and Innes McKendrick's 2017 GDC talks describe the pipeline as voxel-based world generation, polygonization, texturing, population, and simulation. (https://guhhammer.dev/blog/post/no-man-s-sky-the-infinite-simulation-7fc39cc4)
  The direct parallel to this skill: determinism is the whole contract. A hash-rebuilt forest that moves a tree between frames, or grows a different forest on the WASM build than on native, has broken the contract, whatever its frame rate. The hash gate below is the No Man's Sky rule applied per frame.
- **Sucker Punch, Ghost of Tsushima: 3 million procedurally placed trees, procedural grass.** Ghost of Tsushima populated its island with roughly 3 million procedurally generated trees, and its procedural grass system considered just over 1 million blades and rendered about 83,000 individually animated blades in roughly 2.5 milliseconds, with blade geometry generated procedurally from Bezier curves, tiles carrying textures that decide terrain height, material, and grass type, and grass types stored as 8-bit indices into artist parameter data. (https://www.thegamer.com/gaming-detail-3-million-trees-in-ghost-of-tsushima/ ; https://youtubesummary.com/summary/Ibe1JBF5i5Y)
  The lesson for this skill: density comes from data, not from stored geometry. Sucker Punch's trees and grass are placed and generated from tile data and parameters, the same shape as this skill's density tiles plus hash. The tile audit below checks that the density tiles, not hand placement, decide where trees grow.
- **Sucker Punch, Ghost of Tsushima: one wind, every system (contrast).** Ghost of Tsushima integrated one global wind direction into nearly every effect, with trees, grass, cloth, ropes, and particles all tuned together under different wind conditions, and the wind later became the quest-direction indicator. (https://blog.playstation.com/2021/01/12/how-stunning-visual-effects-bring-ghost-of-tsushima-to-life/)
  The contrast this adds: a forest that is rebuilt per frame but does not share its environmental state (wind, weather, time) across its systems will read as separate layers. No wind or weather system is stated for this skill, and none is invented; the shared-state check below records whether one exists, so the gap stays visible instead of assumed away.

### Agent-executable upgrades

1. **Determinism hash manifest.** Keep `forest-manifest.json`: seed, density-tile set hash, hash function identifier as stated by the author (record "unstated" if the tutorial does not name it; do not invent one), camera position and frame number, and a hash of the rebuilt tree set for that view. Rebuild the same view twice and compare hashes; any difference is a hash or tile bug, per Phase 1, and the build does not ship until the hashes match.
2. **Native/WASM parity gate.** Render the same seed and camera on the Dawn native build and the emscripten WASM build, hash both tree sets, and record match or mismatch. Phase 3's promise (same forest, two targets) is the gate; a parity failure is a platform-layer bug, not a rendering difference to eyeball.
3. **Impostor acceptance renders.** Record acceptance renders at three camera distances (near, mid, far) and at two camera angles for the same view, and verdict each on whether the impostors hold up as the camera moves. The author's own caveat (Phase 2) is the standard; an impostor set with no camera-move evidence has not passed, whatever a still frame shows.
4. **Tile audit.** Record, for a sampled set of tiles, the density value and the tree count rebuilt from it, and verify tree count follows density (denser tile, more trees; empty tile, none). A forest whose counts do not follow its tiles is not density-driven, whatever the architecture claims.
5. **Frame-budget log.** Record measured frame time and tree count drawn (about 900K at most, per the author) for each acceptance view, on each target, with no frame-rate figure claimed in advance. The log is the budget; a run that records no timings has not proven the count affordable.

## The human method, distilled

1. **Hash, don't store.** Density tiles plus a hash are the forest.
2. **Impostors are the budget.** 900K drawn is an impostor count, not a mesh count.
3. **Trees are ugly for now.** The author's own next step is a better tree designer; the system is proven, the art is not.

## Limits, stated plainly

No density-tile format, hash function, impostor construction, frame-rate figure, or tree-designer detail is stated in the evidence reviewed. The tutorial video, which the author says explains how it works, was not summarized. Do not present this skill as an implementation guide: it records the architecture and its checks, and the tutorial is the next read for anyone building it.

**Depth status:** DEPTH-LIMITED (407-character post + 5 comments; tutorial and code not inspected).
