---
name: flesh-dynamics-godot-soft-body-paint
description: "Add runtime soft-body flesh physics to an animated Godot character with Flesh Dynamics: paint which parts of the mesh are soft, let them jiggle, squash against colliders, and push rigid bodies back, ship one godot-cpp binary for Godot 4.3 to 4.7 built against the 4.3 API, weld seam vertices with a 26-neighbour check, and ship plain paths instead of uid:// paths. Trigger when a rigged Godot character needs localised soft-body secondary motion without building a solver."
---

# Flesh Dynamics: Soft-Body Flesh Physics in Godot (Paint Soft Regions, Runtime Solver)

## Purpose

This skill reconstructs the exact workflow Rudy_AA shows for Flesh Dynamics, a paid GDExtension addon that adds soft-body flesh physics directly to animated characters in Godot. Every phase has three parts: **Do** (the action), **Check** (how the human verifies it), and **Why** (the principle). The core method is: paint softness onto an already-rigged, already-animated mesh, and let a native solver do the jiggle at runtime.

## Source

Creator: Rudy_AA. Post: "I made a Godot plugin that adds soft-body flesh physics directly to animated characters" — https://www.reddit.com/r/godot/comments/1y6sn3t/i_made_a_godot_plugin_that_adds_softbody_flesh/ (score 1699, 67 comments, 25 retrieved). Video: https://v.redd.it/o4stvjyqh54i1. Store page: https://frostpunchgames.itch.io/flesh-dynamics-godot. Scout audit 2026-11-28, audit 2, PARTIAL.

## Tools used

Godot 4.3 to 4.7, godot-cpp / GDExtension, Flesh Dynamics (paid addon, also available on Unity and Unreal). No stiffness, damping, paint-brush, or performance numbers are stated. No price is stated in the retrieved text; check the store page before buying. The addon does not rig or retarget; it needs a rigged, animated mesh. It does not fill the rigging/skinning/retarget gap.
## AAA studio practice

**Epic Games / CD Projekt Red, Chaos Flesh, The Witcher IV tech demo (State of Unreal 2025).** The Chaos Flesh Solver physically simulates the movement of muscles under skin, and in the Witcher IV technical showcase it lets Kelpie's muscles move and stretch under the skin without compromising the game's performance, in a demo running at 60 frames per second on a base PlayStation 5. CD Projekt Red is explicit that the presentation is a tech demo and a first look at the technology powering The Witcher IV, not the game itself. The transferable discipline is the runtime-versus-baked split: a full flesh/muscle simulation is the reference, and shipping it at frame rate is a separate engineering decision from authoring it. This skill's addon is the runtime side of that split; the check that matters is whether the painted regions deform correctly against colliders at the shipped frame rate, not whether the solver exists. Sources: https://gameinformer.com/2025/06/03/get-a-new-look-at-the-witcher-iv-in-unreal-engine-technical-showcase and https://hothardware.com/news/witcher-4-unreal-engine-5-6-demo.

**AMD / Crystal Dynamics, TressFX and real-time FEM (GDC 2017).** Eric Larsen and Karl Hillesland's GDC 2017 presentation describes a real-time finite element method (FEM) simulation: the object is modelled as a mesh of tetrahedral elements, each with material parameters including Young's Modulus (stiffness), able to model rubber, metal, glass, wood, and animal tissue, with real-time use already proven in Star Wars: The Force Unleashed 1 and 2 via DMM middleware. TressFX 4.0 in the same presentation adds signed-distance-field collision, a sudden-shock handler, and bone-based skinning for hair and fur. TressFX is a hair/fur system, not a flesh system, so no flesh recipe is borrowed from it; the transferable discipline is material-parameter thinking (stiffness, damping, and collision as named, tunable properties of the simulated volume) and SDF collision for fast-moving simulated geometry. Source: https://gpuopen.com/wp-content/uploads/2017/03/GDC2017-Real-Time-Finite-Element-Method-And-TressFX-4.0.pdf.

**Epic Games, Chaos Flesh and the ML Deformer bake (community and Epic-forum practice, labeled).** The production pattern for shipping a flesh simulation without paying its runtime cost is to record the simulation and train an ML Deformer from the recorded deformation, so the jiggle runs as a learned deformation at runtime. Epic-forum discussion of exactly this workflow for Chaos Flesh records the steps (record the simulation with the Chaos Cache Manager, generate a geometry cache from the recording, train the ML Deformer on matching animation and cache frames) and the failure mode (a skeletal mesh edited with the engine's own mesh tools can be rejected by the ML Deformer). This is forum advice, not Epic documentation, and it is labeled as such. The transferable discipline is to decide explicitly, per character, whether the flesh effect ships as a live solver or as a baked/learned deformation, and to record that decision, since the two have different costs, failure modes, and version-compatibility behaviour. Source: https://forums.unrealengine.com/t/cant-get-chaos-cache-manager-to-record-character-with-chaos-flesh-deformation-properly/2841908.

**Agent automation (agent-written checks, no creator values invented).** Write `flesh-manifest.json` beside every character, with exactly these fields: painted-region list (region names discovered from the addon's paint data, never asserted), solver settings as found (recorded, or "unstated" where the addon exposes none in the retrieved evidence), the runtime-versus-baked decision (live solver or baked/learned deformation, with the reason), and one version-matrix record per Godot version. Then run these gates in order: (1) paint-coverage gate, every region named in the manifest must exist on the mesh, and unpainted regions must be recorded as rigid; (2) version-matrix gate, the single DLL must be recorded as loading from a fresh project in each of 4.3, 4.4, 4.5, 4.6, and 4.7, re-tested rather than quoted from the author's post; (3) seam-regression gate, BoxMesh and CylinderMesh must be recorded as deforming without torn faces after the 26-neighbour weld, using the author's named repro meshes; (4) path-audit gate, shipped model files are scanned for `uid://` paths and the run fails if any is found, since the plain path is the only form that behaves identically across 4.3 to 4.7. No stiffness, damping, paint-brush, price, or frame-time number from outside this skill may be entered into the manifest: none is stated in the retrieved evidence.

## Phase 1: Paint which parts are soft

**Do**
1. Take an animated character mesh with an existing rig and animations.
2. "You paint which parts of a mesh are soft" (post text, verbatim). No brush name, falloff, or paint-value range is stated.

**Check**
- Painted regions are the ones that move in the clip (the demonstration centers on a belly). Unpainted regions stay rigid with the animation.

**Why**
Painting softness per region keeps the effect local: the animator's keyframed motion stays authoritative everywhere except where softness was painted.

## Phase 2: Run the solver at runtime

**Do**
1. At runtime the painted parts "jiggle, squash against colliders and push rigid bodies back" (post text, verbatim).

**Check**
- Squash reads against colliders in the clip, and rigid bodies react to the soft body pushing back. No frame-time or solver-iteration number is given.

**Why**
Two-way response (squash and push-back) is what separates a soft-body solver from a cosmetic jiggle bone: the soft body affects the world, not only itself.

## Phase 3: Ship one binary for Godot 4.3 to 4.7

**Do**
1. Build godot-cpp against the 4.3 API. "Building godot-cpp against the 4.3 API gave me a single DLL that loads in 4.3, 4.4, 4.5, 4.6 and 4.7. I tested each version from a fresh project." (post text, verbatim).
2. Test each version from a fresh project, not from the development project.

**Check**
- The single DLL loads in each of 4.3, 4.4, 4.5, 4.6, and 4.7. The author states all five were tested.

**Why**
Building against the oldest supported API is the compatibility decision; testing from fresh projects proves the DLL carries no development-project dependency with it. Inference, labeled: the "no hidden dependency" reading is the auditor's inference from the author's stated method.

## Phase 4: Weld split seam vertices with a 26-neighbour check

**Do**
1. Join split seam vertices by rounding positions into grid buckets.
2. Check the 26 neighbouring cells too. The edge case: "Two copies of the same corner that differ by floating-point noise can round into neighbouring cells and never get joined. On Godot's BoxMesh and CylinderMesh that tore faces apart under deformation. The fix is to check the 26 neighbouring cells too." (post text, verbatim).

**Check**
- BoxMesh and CylinderMesh no longer tear faces apart under deformation. Those two primitive meshes are the author's named repro cases.

**Why**
Floating-point noise at a seam is invisible in a static mesh and catastrophic under deformation. The weld has to be robust to noise, not merely to exact duplicates.

## Phase 5: Ship plain paths, not uid:// paths

**Do**
1. If shipping models with "Save to File", ship the plain path. "Godot 4.5+ writes that path as `uid://`. Godot 4.3 fails the import outright, and 4.4 quietly embeds the mesh instead. Ship the plain path." (post text, verbatim).

**Check**
- The model imports in 4.3 (no outright failure) and in 4.4 (no silent embedding).

**Why**
A path format that is convenient in the newest version silently breaks the oldest supported version in two different ways. The plain path is the only form that behaves the same across the range.

## Failure modes

- Painting softness onto an unrigged or unanimated mesh and expecting the addon to animate it. It operates on animated characters.
- Welding seam vertices by exact position only, then watching BoxMesh and CylinderMesh tear under deformation.
- Shipping `uid://` paths and failing imports on Godot 4.3, or silently embedding meshes on 4.4.

## The human method, distilled

1. "Upfront: this is a paid addon" (post text, verbatim). Disclosure first, before the demo.
2. Build against the oldest API in the supported range, then prove it in a fresh project per version.
3. Fix the seam case that only deformation reveals, and name the exact repro meshes.
4. Ship the path form that behaves identically across versions, not the form the newest editor writes by default.

**Depth status:** PARTIAL. The paint-softness concept, the five-version binary method, the welding fix, and the uid:// gotcha are all stated by the author with named repro cases. Solver parameters, paint controls, price, license terms, and performance numbers are unknown, and 42 of 67 comments were not retrieved. What would reach FULL: the store page's parameter list and price, or the author's answers in the unretrieved comments.
