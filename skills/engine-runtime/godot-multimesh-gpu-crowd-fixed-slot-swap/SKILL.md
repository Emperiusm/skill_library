---
name: godot-multimesh-gpu-crowd-fixed-slot-swap
description: "Draw ~1,000 zombies in Godot 4 with one MultiMesh posed on the GPU following a flow field, and swap bodies within ~22 m into a fixed pool of 32 real animated zombies, inheriting exact spot, pose, and animation frame out of view so the swap never pops. Trigger when a top-down Godot game needs a huge crowd and only the bodies near the player deserve real animation. PARTIAL: post text and comments only; no frame rate, GPU, shader code, or flow-field construction stated."
---

# Godot Crowd: One MultiMesh, GPU Poses, and a 32-Slot Real-Zombie Swap

## Purpose

This skill builds the crowd from Last Flight, a top-down survival game in Godot 4: a thousand dead drawn cheaply, thirty-two real ones near the player, and a swap between the two that is never seen. Every phase has three parts: **Do** (the action), **Check** (how the human verifies it), and **Why** (the principle). The core method is: draw the crowd cheaply, promote only the few bodies near the player to real animated zombies, and swap them back out of view so the promotion is never seen.

**Depth status: PARTIAL.** Built from the author's full post text and the 25 retrieved comments (of 59 reported), including the author's slot-pool explanation. No frame rate, resolution, GPU, shader code, flow-field resolution, or pose data is stated, and the clip was not frame-reviewed. Measure frame time on your own scene before treating the counts as a budget.

## Source

- Post: "1.5 years into my snowy survival game in Godot 4: ~1,000 zombies on screen, a camp to come home to" by Howlbolt — https://www.reddit.com/r/godot/comments/1yd0oyc/15_years_into_my_snowy_survival_game_in_godot_4/ (r/godot post 1yd0oyc, score 496, posted 2026-12-04 17:00 ET).
- Game: Last Flight, top-down survival, 1.5 years in development, no Steam page yet at post time.
- Scout audit 2026-12-05. Distinct from `godot-gdextension-flow-field-crowd-sim` (200k native C++ sim with a GDScript mirror): this skill names no native code and uses a fixed-slot promotion pool instead of a native sim.

## Tools used

Godot 4 (version not stated beyond "Godot 4"); one MultiMesh; one shared water shader. No plugins, GDExtension, or external tools are stated.

## Phase 1: Draw ~1,000 dead in one MultiMesh, posed on the GPU

**Do**
1. Draw "around 1,000 dead drawn with a single MultiMesh, posed on the GPU, following a flow field toward noise".
2. Steer the crowd with the flow field; the crowd's target is noise, not the player, until a body is promoted (Phase 2).

**Check**
- The crowd reads as a crowd, not one repeated pose: GPU posing plus flow-field steering is the stated mechanism. No pose count or variation figure is stated; verify variation visually.
- Swaps never pop in front of the player: swaps happen "out of view" (Phase 2).

**Why**
One MultiMesh with GPU posing pays one draw path for a thousand bodies. A flow field keeps steering cost flat: the field decides direction, the bodies follow it.

## Phase 2: Promote at ~22 m into a fixed pool of 32 real zombies

**Do**
1. "Within ~22 m they swap out for real animated zombies (capped at 32), out of view so nothing pops in front of the player."
2. Keep the real ones "in a fixed pool of slots. When one dies, the slot frees up, and the next crowd body that gets close enough is swapped for a real one in the exact same spot, pose and animation frame, so you never see anyone pop in." (author's comment reply)
3. Send bodies back the same way: "Ones that wander far away and haven't noticed you go back into the crowd the same way."

**Check**
- The swap is invisible: same spot, same pose, same animation frame, out of view. Test the boundary by walking the promotion distance slowly and watching for a pop.
- The cap holds: 32 real zombies maximum, in fixed slots. No slot-allocation failure mode is described; test what happens when all 32 slots are live and a 33rd body closes in.

**Why**
Only bodies near the player can be seen well enough to deserve real animation, and only 32 are ever needed at once. A fixed pool bounds the expensive part, and inheriting exact state makes the boundary between the two representations unobservable.

## Phase 3: Share one water shader everywhere

**Do**
1. Use "one shared shader used everywhere (tunnels, a dam, ice holes, a creek): flow-direction ripples, foam, cheap lamp reflections without SSR, and a wet mask that slowly dries after a pump drains a flooded tunnel".

**Check**
- The water reads in every context from the same shader: tunnels, dam, ice holes, creek. No shader code or parameter is stated.
- The wet mask dries over time after a pump drains a flooded tunnel. No drying duration is given.
- Lamp reflections stay cheap: "without SSR" is the stated constraint.

**Why**
One shader for all water keeps the look consistent and maintenance in one place. Cheap reflections keep the frame budget for the crowd, and a drying wet mask turns a state change into visible world state without a separate system.

## Phase 4: Cut buildings open for the isometric camera

**Do**
1. "Buildings use a cutaway so you can see interiors from the isometric camera."

**Check**
- Interiors are visible from the fixed isometric view. No cutaway construction detail is stated.

**Why**
A top-down isometric camera cannot see inside a closed roof. Cutting the building open is cheaper than a dynamic roof-hiding system and keeps the interior readable from the one camera the game has.

## AAA studio practice

- **Ubisoft, GDC 2015: Massive Crowd on Assassin's Creed Unity, AI Recycling (Francois Cournoyer).** The talk that defines this exact pattern: a pooling system that swaps from low-res NPCs to high-res NPCs without the player noticing, built on 40 real AIs and 120 high-resolution models to create scenes where 10,000 crowd NPCs are on screen at the same time, with a simplistic AI brain animating the thousands. (https://www.gamedeveloper.com/programming/get-coding-advice-from-insomniac-riot-and-ubisoft-at-gdc-2015)
  The direct parallel to this skill: Last Flight's 1,000-body MultiMesh plus 32 real zombies is AC Unity's 10,000-plus-40 at indie scale, and the fixed-slot pool is Cournoyer's recycling pool. The numbers differ; the architecture is the same: cheap bodies everywhere, real AI only where the player can see it, and a swap the player never notices.
- **Ubisoft, Assassin's Creed Unity bolt crowd.** Two systems cooperate: the bolt crowd, a complex series of algorithms simulating how people move inside a crowd (like birds flocking), and individual complex AI that dip in and out of it. "If they go away from you they become part of that bolt crowd, and when they step out, boom, full AI." A firecracker creates a zone of real AI that contaminates others around it. (https://www.techradar.com/news/gaming/inside-assassin-s-creed-unity-ubisoft-s-leap-of-faith-1268435/2)
  The lesson for this skill: the promotion boundary is not a distance, it is a behaviour change. The flow field in Phase 1 is the bolt crowd; the 22 m promotion is the dip-out. The upgrade to carry over is contamination: a body that notices the player should promote even outside the distance, and a body that loses the player should demote even inside it.
- **SIE Bend Studio, Days Gone horde tech.** Hordes of 50 to 500 freakers roam the open world in 40 hordes, migrating, hibernating in buildings by day, and coming out at night. The optimization is a behaviour shift: freakers show more individual functionality when alone and horde behaviour when in the horde, built from eight meshes whose size, height, and speed are randomized. Every creature makes its own decisions while thinking as one, on a heavily modified Unreal Engine 4. (https://www.altchar.com/game-news/days-gone-will-have-40-hordes-roaming-the-open-world-ajD6C6l4KfWG ; https://www.gamespot.com/articles/in-ps4s-days-gone-there-are-many-ways-to-take-out-/1100-6441001/)
  The direct parallel: eight meshes randomized into hundreds of bodies is the same variation problem as the skill's GPU posing. The horde's individual-vs-swarm shift is the same promotion logic: cheap behaviour far away, individual behaviour close.

### Agent-executable upgrades

1. **Crowd manifest JSON.** Keep `crowd-manifest.json`: crowd count, promotion distance (~22 m), slot count (32), flow-field parameters, pose variation count, and the overflow behaviour (queue, nearest-first, or cap) decided before shipping.
2. **Promotion-boundary test.** Walk the promotion distance slowly in both directions and record frame diffs at the boundary. A swap that pops in view fails the test; the fix is the out-of-view rule or the state inheritance, not a wider distance.
3. **State-inheritance check.** On every promotion, record spot, pose, and animation frame before and after the swap and require them identical. A promoted body that changes pose or frame is a visible pop, even if it happens out of view and the player only catches the aftermath.
4. **Slot-exhaustion decision record.** Test all 32 slots live and record what the 33rd body does. The source leaves this untested; the record is the decision, made before shipping rather than discovered by a player.
5. **Frame-time log.** Log frame time with the full crowd, with 32 promoted, and with zero promoted. The skill states no frame rate; the log is what turns "~1,000 zombies" from a count into a budget.

## The human method, distilled

1. **One draw path for the crowd, 32 slots for the real thing.** A thousand bodies are cheap; 32 animated ones are the budget.
2. **Swap out of view, inherit exact state.** Same spot, same pose, same animation frame, or the swap is visible.
3. **One shader for all water.** Ripples, foam, cheap reflections, a drying wet mask: one place to maintain.
4. **Cut the building open.** The camera is fixed, so the architecture adapts to it.

## Failure modes

- **A visible pop at the promotion boundary.** Caused by a swap in view, or by a promoted body not inheriting exact pose/frame. The author's fix is out-of-view swaps with exact state inheritance.
- **Slot exhaustion.** Untested in the source: what happens when all 32 slots are live. Decide the overflow behaviour (queue, nearest-first, or cap) before shipping.
- **Snow reading as feathers.** A commenter notes the snow drifts horizontally and reads like feathers on calm days; the author agrees and plans to tie it to the game's weather flow. A look note, not a crowd defect, but the same "tie the effect to the weather system" fix applies to any ambient effect.
