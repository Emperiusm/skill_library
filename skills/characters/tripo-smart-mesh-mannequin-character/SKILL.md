---
name: tripo-smart-mesh-mannequin-character
description: "Make a game character with Tripo from a ChatGPT turn sheet: Smart Mesh, Smart UV, Texture, and Rig for Unreal Mannequin all inside Tripo, import into UE5 on default mannequin animations, about 16k tris mostly quads, retopology still owed. Trigger when a custom 3D character is needed fast and the stock-animation read is an acceptable known defect."
---

# Tripo Smart Mesh Character: Turn Sheet to Unreal Mannequin

## Purpose

This skill reconstructs the character workflow from selfish_meme's "How cute is this little fella? A Sporeling for my game" (r/aigamedev, 2026-12-02) so another agent can follow the same process: generate a character inside one tool from a turn sheet, rig it for the Unreal Mannequin inside the same tool, and ship it on stock animations while knowing the walk reads wrong. Every phase has three parts: **Do** (the action), **Check** (how the human verifies it), and **Why** (the principle). The core method is: turn sheet first, one tool for the whole character, stock animations with the defect named, retopology deferred and not hidden.

## Source

Creator: selfish_meme. Game: Bowels Dungeon (itch.io link in the post, not opened in this run). Character: a Sporeling, "ready to spread some shit", a coprophilous-fungi creature that shovels crap and plants mushrooms (per the author's comment replies).

Source: https://www.reddit.com/r/aigamedev/comments/1ybj86i/how_cute_is_this_little_fella_a_sporeling_for_my/ (r/aigamedev post 1ybj86i, score 21, 4 comments, posted 2026-12-02 22:16 ET).

Evidence: full post text read firsthand (about 700 characters) plus all 4 retrieved comments, none of which add technique. The native Reddit clip was not frame-reviewed, and no workflow detail here depends on it. No Tripo version, UE5 version, retopology tool, or texture resolution is stated.

## Tools used

Tools used: **Tripo** (Smart Mesh, Smart UV, Texture, Rig for Unreal Mannequin), **ChatGPT** (original concept and turn sheet), **Unreal Engine 5** (import, default UE5 mannequin animations). No versions are stated.

## Phase 1: Make the concept and turn sheet in ChatGPT

**Do**
1. Make the original concept and the turn sheet in ChatGPT. The author: "Original concept and turn sheet was in ChatGPT".
2. Use the turn sheet as the Tripo input. The author lists it in the Tripo step: "I used Smart Mesh, a turn sheet, did Smart UV, Texture, Rig for Unreal Mannequin".

**Check**
- The turn sheet shows the character from enough angles for Smart Mesh to rebuild it. No view count or sheet layout is stated.

**Why**
The turn sheet is the control surface for a multi-view generator: what the generator cannot see in the sheet, it invents. The author credits the sheet, not a prompt, as the input that made this attempt work.

## Phase 2: Build, UV, texture, and rig entirely inside Tripo

**Do**
1. Build the character with Tripo Smart Mesh from the turn sheet.
2. Do Smart UV and Texture inside Tripo.
3. Rig for Unreal Mannequin inside Tripo: "Rig for Unreal Mannequin".
4. Stay inside Tripo for the whole build. The author: "I've made him a few times, trying different methods but doing it all inside Tripo seems to give the best result."

**Check**
- The result is "about 16k tris but mostly in quads". The tri count is the stated cost check; the quad-major note is the stated quality check, and it is also the reason retopology is deferred rather than skipped: "I could go back and do retopology to get the mesh complexity down."
- The rig fits the Unreal Mannequin, so stock animations apply in Phase 3.

**Why**
One tool for mesh, UV, texture, and rig removes the handoff where generated characters usually break (a mesh from one tool, a rig from another, UVs from a third). The author's bake-off across methods is the evidence: the all-inside-Tripo route won on result, not on principle.

## Phase 3: Import into UE5 and use default mannequin animations

**Do**
1. Import the rigged character into UE5.
2. Add the default UE5 mannequin animations. The author: "then imported him into UE5 and added the animations. The animations are default UE5 mannequin animations, which are not fantastic, you can tell that walk a mile away."

**Check**
- The walk reads as stock: the author himself names the failure ("you can tell that walk a mile away"). The check is the author's own eye, and it fails openly. No custom animation, retarget tuning, or animation fix is stated.

**Why**
Stock animations prove the rig works (the mannequin skeleton drives the character) while also proving the rig is generic: a character built for a game, moving with another character's walk, reads as borrowed. The author posts the result anyway because the method question ("how to make custom 3d characters") is what he is answering: "I thought I would post this because of all the questions around method to make custom 3d characters, well this one works."

## Failure modes

- **The stock walk reads as stock.** Author-stated. Do not present default mannequin animations as a finished character animation.
- **Retopology is owed, not done.** 16k tris, mostly quads. The mesh is shippable as a demo, not as a production asset, until the retopology pass happens.
- **No settings.** No Tripo version, Smart Mesh settings, texture resolution, or turn-sheet layout is stated. This skill records the route and the author's numbers, not a copy of his job settings.

## The human method, distilled

1. **Turn sheet first, generator second.** The sheet is the input that controls the build.
2. **Do the whole character inside one tool.** Mesh, UV, texture, and rig in Tripo beat splitting the work across methods, in the author's own repeated attempts.
3. **Ship on stock animations, and name the defect.** The rig is proven by the default walk; the walk is also the visible failure. Both are stated, neither is hidden.
4. **Defer retopology, do not pretend it is done.** 16k tris, mostly quads, retopology still owed.

**Depth status:** PARTIAL. Full post text plus all 4 comments. No Tripo version, no Smart Mesh settings, no texture resolution, no retopology step, and the clip was not frame-reviewed. What would reach FULL: the Tripo job settings, the turn sheet itself, and the retopology pass the author has not done. Distinct from the library's clockwork_blue Smart Mesh P2.0 demo skill: this is a full character route ending in UE5 with stock mannequin animations, not a demo render.
