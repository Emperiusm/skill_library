---
name: godot-gdextension-flow-field-crowd-sim
description: "Run 200k enemies in Godot 4.7 with a deterministic C++ GDExtension crowd sim: fixed 60 ticks per second, 16 px spatial grid, 32 px flow field, a GDScript bit-for-bit mirror checked by hash tests, and MultiMesh rendering with shape LOD by zoom. Trigger when a Godot game needs huge enemy counts and the sim cost must stay constant no matter where the camera is."
---

# Godot Crowd Sim: Deterministic GDExtension Flow-Field Sim to 200k Enemies

## Purpose

This skill reconstructs the crowd-sim workflow from H0LZ_Stamm's "Pushed my Godot crowd sim from 5k to 200k enemies" (r/godot, 2026-12-02) so another agent can build the same thing: a top-down mass-defense roguelite crowd sim in Godot 4.7, deterministic, with a native sim and a script mirror that must match bit for bit. Every phase has three parts: **Do** (the action), **Check** (how the human verifies it), and **Why** (the principle). The core method is: move the sim to native code, keep it deterministic with a bit-for-bit mirror, and let render LOD and zoom decide the frame rate.

## Source

Creator: H0LZ_Stamm, solo dev. Game: a top-down mass-defense roguelite in Godot 4.7; the post is a test scene running the actual game sim.

Source: https://www.reddit.com/r/godot/comments/1yb4exe/pushed_my_godot_crowd_sim_from_5k_to_200k_enemies/ (r/godot post 1yb4exe, score 83, 16 comments, posted 2026-12-02 12:15 ET).

Evidence: full post text read firsthand (exact tick, grid, and benchmark numbers) plus all 16 retrieved comments, including the author's replies on the flow-field bug, the 2D-only sim, and Steam Deck testing. The native Reddit clip was not frame-reviewed, and no workflow detail here depends on it. No code or GDExtension build detail is stated.

## Tools used

Tools used: **Godot 4.7**, **C++ as a GDExtension**, **GDScript mirror of the sim**, **MultiMesh rendering**. No GDExtension version or Godot build detail is stated.

## Phase 1: Run the sim every fixed tick, in C++, deterministically

**Do**
1. Run the sim at a fixed 60 ticks/s, with "no LOD on the sim side": every tick runs for all enemies, no matter where the camera is.
2. Each tick, run: neighbor search over a spatial grid (16 px cells, rebuilt every tick); separation against all neighbors, in parallel; movement over the game's flow field (32 px cells, line-of-sight paths).
3. Implement the sim in C++ as a GDExtension, deterministic, "with a GDScript mirror that has to match bit for bit (hash tests)".
4. Render from positions "written natively into a buffer, uploaded to a MultiMesh, shape LOD by zoom".

**Check**
- The GDScript mirror must match the C++ sim bit for bit, verified by hash tests. Determinism is the check, not just speed: a mirror that drifts is a second sim, not a test double.
- The sim tick must hold at a fixed 60 ticks/s while rendering is decoupled: "FPS can be higher than 60 and only about every second frame contains a tick".

**Why**
Fixed-tick, camera-independent simulation is what makes 200k enemies a sim problem instead of a visibility problem: the cost is the same whether the camera sees 3,000 or 200,000. The bit-for-bit mirror is what lets a native sim stay debuggable from GDScript. The author names the biggest single win plainly: "The biggest single win was moving the sim from GDScript to a GDExtension. Later I moved effect drawing to native too, which took a full scene with towers and effects from 38 to 13 ms per frame."

## Phase 2: Measure the cost honestly, on named hardware, with the real cap stated

**Do**
1. Measure on the named machine and say it is a best case: "Ryzen 7 9800X3D + RX 7900 XT, so i would consider a best case, not an average PC".
2. Record the tick cost: "200k: sim tick around 5.5-6.6 ms, always for all 200k, no matter where the camera is".
3. Record FPS by zoom: zoomed in (a few thousand visible), about 135 to 150 FPS; mid zoom (all 200k visible, still in the detailed shape), about 70 to 90 FPS, "the worst case"; zoomed out (simpler shape via LOD), about 160 FPS.
4. State the real-game cap separately from the test: "in the real game the unit cap is 25k right now (40k already tested for late game), it's only lifted for this scene to see where the limits are."
5. Test the real cap on weaker hardware: the author tests "regularly on a second mid range PC and a ROG Ally and tune the sim with those. Not with 200k of course ahah, but the actual game cap (25k right now and 50k later) is what I'm aiming for there". Controller support is already in; Steam Deck is on the list but the author has no Deck at home. This is a pure crowd-sim test: "no towers, no combat, no deaths or effects, one enemy type".

**Check**
- The worst case is mid zoom, not max zoom out: all 200k visible in the detailed shape costs more than 200k visible in the simple shape. The zoom ladder is the check that LOD, not count alone, sets the frame rate.
- The test-scene numbers must not be read as game numbers: 200k is a limit probe, 25k is the game.

**Why**
A benchmark without the hardware, the zoom, and the cap is a headline. The author gives all three, plus the best-case disclaimer, so the numbers can be used as a ceiling rather than a promise. Tuning on the mid-range PC and ROG Ally is the portability check the headline machine cannot provide.

## Phase 3: Name the flow-field bug and the cheap fix, do not ship the fix untested

**Do**
1. Note the visible defect: "the straight dark line through the middle is a flow field bug I haven't fixed yet ahah" (post), and "Separation is soft, so units overlap a bit, that's why the crowd gets through the gap almost at full speed."
2. Take the commenter diagnosis seriously: commenter R-500 suggests the line is a symptom of flow maps (all units know the optimal path and take the same horizontal line through the gap) and asks about adjacent-cell directions and density as path cost.
3. Use the author's stated cheapest fix, as a plan, not a result: "Bilinear interpolation of the flow direction between neighbouring cells instead of only using the own cell is probably the cheapest fix, maybe plus a small random offset per unit so the crowd doesn't look that 'perfect'." Density as path cost "would look really nice too, but recomputing the field with dynamic costs gets expensive with this many units, so I'd only do that every few ticks or in a smaller area if at all."
4. Keep the sim pure 2D: the author confirms "the sim is pure 2D, top down. Positions, grid and flow field are all 2D which helps a lot with keeping it this cheap".

**Check**
- The line through the gap must disappear or break up without the crowd losing the gap. Bilinear interpolation plus a small per-unit random offset is the proposed check; neither is stated as implemented.
- The fix must stay cheap: dynamic density costs are explicitly rationed (every few ticks, or a smaller area) because recomputing the field at 200k scale is expensive.

**Why**
A flow field is optimal by construction, so every unit taking the same optimal line is the field working, not failing. The fix is to blur the field (interpolation) and break the perfection (per-unit offset), not to replace the field. Density-as-cost is the better-looking fix that the author deliberately rations, because at this scale the field recompute is the budget.

## Failure modes

- **The straight line through the gap.** Author-stated flow-field bug, unfixed in the post. The bilinear interpolation fix is a plan, not a result; do not present it as implemented.
- **Soft separation lets units overlap.** Stated by the author as the reason the crowd passes the gap at almost full speed. It is a tuning choice, not a bug report from a viewer.
- **200k is a limit probe, not the game.** The real cap is 25k, tuned on mid-range hardware. Quoting 200k without the cap and the best-case hardware disclaimer misquotes the post.
- **No code.** The GDExtension source, the hash-test setup, and the flow-field construction are not in the evidence. This skill records the architecture and the author's numbers, not a copy of his code.

## The human method, distilled

1. **Move the hot sim to native code, keep a bit-for-bit mirror.** The GDExtension jump was the biggest single win; the hash-tested mirror is what keeps it trustworthy.
2. **Simulate everything, every tick, regardless of camera.** No sim-side LOD: the tick cost is constant, and only the render LOD changes with zoom.
3. **Report the ceiling and the cap separately.** 200k is the limit probe on best-case hardware; 25k is the game, tuned on mid-range hardware.
4. **Name the bug and price the fix before doing it.** The flow-field line is stated, the cheap fix is named, the expensive fix is rationed, and none of it is claimed as done.

**Depth status:** PARTIAL. Full post text with exact numbers plus all 16 comments including author replies. No code, no GDExtension build detail, no frame capture, and the clip was not frame-reviewed. What would reach FULL: the sim source or a profiling capture showing the tick breakdown (grid rebuild, separation, flow-field movement) separately. Distinct from the library's vertex-animation-texture crowd skill (baked textures, no bones) and from the Unity flow-field watchlist row (different engine, different implementation).
