---
name: godot-ebru-marbling-shader-pingpong
description: "Make every run of a Godot game produce a marbled painting: one paint texture warped in a single shader pass, ping-ponging between two SubViewports, with code-generated shader-shaped meshes and nine paint weapons (3 base, 3 mixes, 3 rare) in Godot 4.7.2, GDScript, Mobile renderer. Trigger when a game needs a living paint surface that accumulates the run's history and prints as the run's artifact."
---

# Godot Ebru Marbling: One Paint Texture, One Shader Pass, Ping-Pong SubViewports

## Purpose

This skill reconstructs the marbling workflow from cubithon_mamaG's "finally shipped my first game: every run turns into a marbled painting (Godot 4.7.2)" (r/godot, 2026-12-03) so another agent can build the same thing: a game based on ebru, the traditional Turkish art of floating paint on water, dragging it with combs and needles, then laying paper on top to print it. Every phase has three parts: **Do** (the action), **Check** (how the human verifies it), and **Why** (the principle). The core method is: treat the whole paint surface as one texture that every game action warps, then print the finished texture at the end of the run.

## Source

Creator: cubithon_mamaG, from Turkey; first shipped game, free on iOS.

Source: https://www.reddit.com/r/godot/comments/1yc4fn4/finally_shipped_my_first_game_every_run_turns/ (r/godot post 1yc4fn4, score 66, 7 comments, posted 2026-12-03 15:24 ET).

Evidence: full post text read firsthand plus all 7 retrieved comments, most of them the author's own answers on the weapon list, the gallery, and the iOS release. The native Reddit clip was not frame-reviewed, and no workflow detail here depends on it. No shader code, texture resolution, or frame figure is stated.

## Tools used

Tools used: **Godot 4.7.2**, **GDScript**, **Mobile renderer**. The marbling runs in one shader pass ping-ponging between two SubViewports. No shader code or texture resolution is stated.

## Phase 1: Build the game on the ebru premise

**Do**
1. Base the game on ebru: float paint on water, drag it with combs and needles, lay paper on top to print it. The author: "I'm from Turkey and always thought it would make a cool game."
2. Cast the player as "the last drop of paint left in an old master's tray". Ink blots attack; the color that kills a blot splashes into the water.
3. Run each run to about 10 minutes: "by the end of a 10 min run the water is a total mess of swirls and flowers, and then the master's ghost hands show up and print it on paper."

**Check**
- Every run must end with a painting, win or lose: "every run you basically make your own painting, win or lose."
- The painting must be worth keeping: each painting "gets hung up in the masters workshop", and each paper "has a note from the old master on the back. read them in order and you slowly get his story".

**Why**
The painting is the run's artifact, not a screenshot: the game state and the artwork are the same object, so a lost run still produces something the player keeps. The workshop gallery and the notes turn that artifact into progression and story without a separate reward system.

## Phase 2: Warp one paint texture in a single shader pass

**Do**
1. Keep the marbling "all on the GPU". The author: "every drop/comb/swirl warps the whole paint texture in one shader pass, ping-ponging between two SubViewports."
2. Make the drop, the blots, the cat, and the ghost hands as "code-generated meshes shaped in shaders". No mesh assets are named.
3. Let every combat action write into the same texture: a kill splashes its color into the water, so the swirls and flowers at the end of a run are the run's combat history.

**Check**
- The warp must read as paint on water, not as a screen effect: drops, combs, and swirls all act on the same whole texture, so a comb sweep visibly drags paint laid down earlier in the run.
- The shader pass must carry the whole surface every time: one pass, two SubViewports, ping-ponging. No per-object paint state is described.

**Why**
One texture, one pass, ping-ponged: the previous frame's paint is the next frame's input, so history accumulates for free and every action stays in the same visual language. Splitting the paint across objects or passes would break the one-surface illusion that ebru depends on.

## Phase 3: Express combat as nine paint weapons

**Do**
1. Give every color its own weapon. The author: "every color is its own weapon. theres 9 total: 3 base ones (red = needles, blue = a ring that slows blots, thats why some turn blue in the vid, yellow = big comb sweep), 3 mixes (red+yellow = orange tulip petals, red+blue = purple whirlpool, blue+yellow = green vine trail) and 3 rare ones (foam bubbles, chain sparks, spinning roses)."
2. Let a maxed-out weapon evolve: "max one out with the right tool and it evolves into a 'master work' version too".
3. Do not tie damage to complementary colors. A commenter suggested complementary colors doing bonus damage; the author answers that colors are weapons, not a damage-type system, and calls the suggestion "a cool idea" without adopting it.

**Check**
- Each weapon must read as its paint action in the texture: needles, a slowing ring, a comb sweep, petals, a whirlpool, a vine trail. The blue ring is the check the author names: blots caught in it turn blue in the video.
- The mix colors must be earned combinations, not palette swaps: red+yellow makes orange tulip petals, not orange needles.

**Why**
Color is both the weapon and the paint: mixing colors to get a new weapon is the same act as mixing paint to get a new color, so the combat system teaches the art premise instead of sitting beside it.

## AAA studio practice

Rare is the AAA anchor. The NVIDIA document is a vendor sample, labeled as such; it is not a shipped title, and no shipped-title claim is made from it.

- **Sim state lives in a texture, and the previous frame is the next frame's input (Rare, Sea of Thieves, SIGGRAPH 2018).** Rare's abstract names "baking simulation data to textures and real-time surface fluid simulations to model incidental water behaviour on the GPU." For shallow water, Rare used "a GPU water surface simulation," and projected the depth buffer into the texture space of that simulation so a character in a stream got foam interacting at the feet. Source: https://history.siggraph.org/wp-content/uploads/2022/09/2018-Talks-Ang_The-Technical-Art-of-Sea-of-Thieves.pdf
- **Feedback is the accumulation mechanism (Rare, Sea of Thieves).** Rare generated foam at wave peaks and around intersecting objects, then "progressively blur the result of the foam buffer with feedback to simulate the foam dispersing and to give us a softer mask." The paint texture here works the same way: history accumulates because the last frame feeds the next, and a comb sweep must visibly drag paint laid down earlier in the run. If the paint does not carry history, the ebru premise is broken, however good a single frame looks.
- **Two render targets, ping-ponged (NVIDIA Water Interaction sample, vendor sample, not a shipped game).** The sample stores the physical state in a single texture, one texel per simulation point, and uses "two texture render targets used in a ping-pong fashion, where the previous frame's texture result is used to render to the other texture render target. In this way, rendering back and forth between textures produces an endless non-repeating simulation of rippling water." Displacements rendered into the simulation "will spread out into naturalistic ripples and waves." Source: https://developer.download.nvidia.com/SDK/9.5/Samples/DEMOS/Direct3D9/src/WaterInteraction/docs/WaterInteraction.pdf
- **What this changes here (inference, labeled).** The two SubViewports are the ping-pong pair, and their swap order is load-bearing, not an implementation detail. Every combat action is a displacement written into the shared texture at its position in the water, not a screen-space overlay pasted on top. No second paint-state texture may be introduced outside the pair without breaking the one-surface rule in Phase 2. No texture resolution, frame figure, or shader parameter is stated in the source for this skill, and none is added here.

Write `ebru-manifest.json`, one record per build, before playtesting. Fields: the paint texture identifier, the two SubViewport names as they appear in the project, the weapon-to-paint mapping for all nine weapons as authored in Phase 3, and the end-of-run print record. Agent-executable gates:

- **Swap gate.** Inspect the SubViewport setup in the project and record that the two viewports alternate as read and write targets each frame. Fail if a frame renders a texture into itself, or if only one viewport is present; one viewport cannot ping-pong.
- **Single-surface gate.** Search the project for paint-state textures. Fail if any texture other than the one paint texture in the pair carries paint state. A second surface is a second painting, not an optimization.
- **History gate.** Capture the paint texture early in a run and again late in the same run, after a comb sweep crosses paint laid down earlier. Record both captures in the manifest. Fail if the late capture shows no dragged earlier paint; the sweep must move history, not just draw a new mark.
- **Print gate.** At the end of a run, the print artifact exists and matches the final paint texture, and the gallery entry and the note on the back of the paper are recorded. A run with no print artifact has produced no painting, win or lose, and fails the Phase 1 check.

## The human method, distilled

1. **One surface, one pass.** The whole game writes into one paint texture, warped in one shader pass between two SubViewports.
2. **The run is the painting.** Combat history is paint history; the end-of-run print is the score screen.
3. **Color is the kit.** Nine weapons, three base colors, three mixes, three rare; mixing is how you get new tools.
4. **Keep the artifact.** Gallery plus notes on the back of each paper; the story is read in run order.

**Depth status:** PARTIAL. Full post text plus all 7 comments, with exact engine version, renderer, weapon list, and run length. No shader code, no texture resolution, no frame figures, and the clip was not frame-reviewed. What would reach FULL: the warp shader itself, the SubViewport setup, and the code-generated mesh construction.
