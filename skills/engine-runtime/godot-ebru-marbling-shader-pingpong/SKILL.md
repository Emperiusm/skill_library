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

## The human method, distilled

1. **One surface, one pass.** The whole game writes into one paint texture, warped in one shader pass between two SubViewports.
2. **The run is the painting.** Combat history is paint history; the end-of-run print is the score screen.
3. **Color is the kit.** Nine weapons, three base colors, three mixes, three rare; mixing is how you get new tools.
4. **Keep the artifact.** Gallery plus notes on the back of each paper; the story is read in run order.

**Depth status:** PARTIAL. Full post text plus all 7 comments, with exact engine version, renderer, weapon list, and run length. No shader code, no texture resolution, no frame figures, and the clip was not frame-reviewed. What would reach FULL: the warp shader itself, the SubViewport setup, and the code-generated mesh construction.
