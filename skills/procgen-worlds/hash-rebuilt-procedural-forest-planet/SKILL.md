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

## The human method, distilled

1. **Hash, don't store.** Density tiles plus a hash are the forest.
2. **Impostors are the budget.** 900K drawn is an impostor count, not a mesh count.
3. **Trees are ugly for now.** The author's own next step is a better tree designer; the system is proven, the art is not.

## Limits, stated plainly

No density-tile format, hash function, impostor construction, frame-rate figure, or tree-designer detail is stated in the evidence reviewed. The tutorial video, which the author says explains how it works, was not summarized. Do not present this skill as an implementation guide: it records the architecture and its checks, and the tutorial is the next read for anyone building it.

**Depth status:** DEPTH-LIMITED (407-character post + 5 comments; tutorial and code not inspected).
