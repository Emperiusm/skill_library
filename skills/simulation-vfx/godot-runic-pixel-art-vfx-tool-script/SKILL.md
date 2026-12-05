---
name: godot-runic-pixel-art-vfx-tool-script
description: "Build 3D pixel-art runic VFX in Godot from one grid rule: floating runes and rings from a 3x3 corner grid (diagonal or L connections, one separate side dot), ground star runes with the same noise-texture layering, and all customization through one tool script in the inspector. No AI, shaders and scripts free. Trigger when a VFX pack needs a large family of consistent runes behind a single customization surface."
---

# Godot Runic 3D Pixel-Art VFX: One Grid Rule, One Noise Layer, One Tool Script

## Purpose

This skill reconstructs the runic VFX workflow from binbun3's "Made some runic 3D pixel-art VFX" (r/godot, 2026-12-03) so another agent can build the same family of effects: floating runes and rings plus customizable ground star runes, all in a 3D pixel-art style. Every phase has three parts: **Do** (the action), **Check** (how the human verifies it), and **Why** (the principle). The core method is: build every rune from one grid rule, texture every rune with the same noise layer, and expose all customization through one inspector script.

## Source

Creator: binbun3, returning to VFX after a few months away; the pack is on itch.io as Retro Runic FX.

Source: https://www.reddit.com/r/godot/comments/1ybvqxt/made_some_runic_3d_pixelart_vfx/ (r/godot post 1ybvqxt, score 25, 1 comment, posted 2026-12-03 09:41 ET).

Evidence: full post text read firsthand plus the single retrieved comment, which is about a bundle image's font, not technique. The native Reddit clip was not frame-reviewed, and no workflow detail here depends on it. No shader code, node names, or parameter values are stated. The itch.io page was not opened (no live browser in the scout loop); no claim depends on it.

## Tools used

Tools used: **Godot** (engine version not stated; the post is in r/godot and the pack is a Godot VFX pack). A 3x3 grid rule, a noise texture layer, and one tool script in the inspector. No AI was used, and "all the shaders/scripts are free".

## Phase 1: Draw floating runes from a 3x3 grid

**Do**
1. Base each floating rune or ring on a 3x3 grid "where each corner is connected by a line either diagonally or in an L shape, with a seperate dot in the side" (author's wording, including the spelling).
2. Vary the rune by varying which corners connect, and how: diagonal or L-shaped.
3. Layer "a noise texture on top to give it texture". No noise type, scale, or texture is named.

**Check**
- The rune must read as a rune, not as a scribble: the grid constrains every line to corner-to-corner connections, so variation stays inside a readable alphabet.
- The noise layer must texture without breaking the line: it sits on top of the grid shape, not in place of it.

**Why**
A grid rule is a generator: a small set of connection choices produces a large family of runes that still look like they belong to one writing system. Freehand runes would drift; grid runes stay consistent across the whole pack.

## Phase 2: Make the ground star runes from the same layering

**Do**
1. Build "the star runes on the ground" as fully customizable, "also with the noise texture layering thing" (author's wording).
2. Reuse the same noise layering for ground and floating effects, so the pack reads as one material family.

**Check**
- A ground rune must stay customizable after placement: the author states it is "fully customizable", but no customized property is named, so no specific check is claimed beyond that statement.
- Ground and floating runes must match: same noise layering on both is the stated unifier.

**Why**
One layering rule for every effect in the pack means a new rune costs a grid choice, not a new material. The pack's value is the family, not any single effect.

## Phase 3: Customize everything through one tool script

**Do**
1. Put all customization in one place: "because all the effects consist of multiple meshes and animations I've made it so you can customize the effects fully through one tool script in the inspector!"
2. Ship the shaders and scripts free, with no AI in the work: "No AI was used for these and all the shaders/scripts are free."

**Check**
- The check is the author's design constraint: multiple meshes plus multiple animations per effect would otherwise mean editing many places; one tool script means one place. No property list is stated, so no per-property check is claimed.
- The single retrieved comment does not test the script: it reports confusion because bundle 2's image looks like "bundle 8" in the font used, and calls the assets "the best value on itch". No technique follows from it.

**Why**
A VFX pack lives or dies on how fast a buyer can make it theirs: one inspector script turns a multi-mesh, multi-animation effect into one customization surface. The grid rule makes the effects, the tool script makes them usable.

## AAA studio practice

Riot Games is the AAA anchor. The SideFX material is a vendor tutorial for the promoted-parameter pattern, labeled as such; no Godot claim is made from it.

- **Readability first, with primary and secondary elements (Riot Games, League of Legends VFX Style Guide, via VFX Apprentice).** "Clear visual effects prioritize immediate clarity over artistic complexity, utilizing distinct primary and secondary shapes." Every spell must split into primary elements, which "carry the critical gameplay signals," with "high color values, clear silhouettes, high opacity, and a sharp focal point," and secondary elements, which "exist strictly to inject flavor," with "lower color values, decreased opacity, simpler blurred shapes, and subtle movement so they never fight the primary element for attention." Source: https://www.vfxapprentice.com/blog/10-league-of-legends-vfx-design-tips
- **Hand-drawn shapes, one readable silhouette, no stacked noise (Riot Games, League of Legends VFX Style Guide).** Artists must "explicitly avoid photographic textures or visuals with superfluous, noisy procedural details," combine "clean soft and hard hand-painted shapes," and "don't stack or layer too many alpha shapes, as over-layering creates messy, illegible shapes that lose their structural silhouette." Value extremes (0% pure black, 100% pure white) are avoided, with the highest value spikes saved for the instantaneous primary flash. Source: https://www.vfxapprentice.com/blog/10-league-of-legends-vfx-design-tips
- **Silhouette, hierarchy, and hitbox match (Riot Games, Clarity in League).** "Silhouettes are the single most important thing for champion recognition," and for abilities, "hitboxes don't line up with their effects" is a named failure. "The amount of attention an ability grabs should match its level of importance," and projectiles "should convey the direction they're traveling, even without motion," often by blurring the tail end. Source: https://www.leagueoflegends.com/en-au/news/dev/clarity-in-league/
- **Three-stage timing, and linger kept short (Riot Games, League of Legends VFX Style Guide).** The handbook's lifetime curve is anticipation, impact, then dissipation, with non-linear timing: "Lead the brain with anticipation and then overload the brain in that moment that it's been waiting for, and then you want to give the brain time to process what just happened." Lingering effects are a technical cost too: "Lingering particles cause severe Overdraw Costs," and a dissipation phase dragging "even a few frames past its mechanical usefulness" hides silhouettes and drags frame rates. Source: https://www.vfxapprentice.com/blog/10-league-of-legends-vfx-design-tips
- **Promote the parameters to one interface (SideFX, Houdini Digital Asset pattern, vendor tutorial).** To make an HDA ready for level builders, "you will promote parameters from key nodes to build an interface for the tool," and "the controls available on the Houdini Digital Asset are available in the game editor." Source: https://www.sidefx.com/tutorials/sci-fi-panel-generator/?collection=68
- **What this changes here (inference, labeled).** The grid lines are the primary element and the noise layer is secondary: the noise must texture without breaking the line, and if it does, the noise is demoted, never the grid. The noise is one layer, shared by floating and ground runes, not a stack of layers. No timing duration, color value, or noise parameter is stated in the source for this skill, and none is added here; the gates below record what is present, they do not invent values.

Write `runic-manifest.json`, one record per pack revision, before shipping. Fields: the grid rule as stated (3x3, corner connections diagonal or L-shaped, one separate side dot), one entry per rune with its connection choices as authored, the noise layer identifier as present in the project, the tool script path with its exported properties listed as found in the script, a timing record per effect, and a hitbox record per effect. Agent-executable gates:

- **Single-surface gate.** List the exported properties of the one tool script, then search the child meshes and animations for any customizable property not among them. Fail and list the orphans if any exist; a property reachable only by editing a child is not "fully customizable through one tool script."
- **Silhouette gate.** For each rune, record a small-size readability check (the rune viewed small, as a player would see it at distance). Record pass or fail per rune, with the failing connection choice named. No size threshold is invented; the record is the judgment, kept per rune so a failing rune cannot hide inside a passing pack.
- **Noise gate.** The same noise layer identifier must appear on both floating runes and ground star runes. Fail if the two families diverge to different layers; the shared layer is what makes the pack one material family.
- **Timing gate.** Each effect must carry an anticipation, main, and dissipation record, or the explicit word "unstated" for a missing stage. No duration is invented; a stage with no record and no "unstated" fails the gate.
- **Hitbox gate.** Each effect must record either that its visible radius matches its gameplay radius, or the explicit words "decorative only, no hitbox claim." A ground rune whose visible star is larger than its gameplay area fails the Riot hitbox rule, and must be recorded as such, not shipped as if it matched.

## The human method, distilled

1. **One grid, many runes.** 3x3 corners, diagonal or L connections, one separate side dot.
2. **One noise layer, every effect.** The same layering textures floating runes and ground stars alike.
3. **One script, all customization.** Multiple meshes and animations behind a single inspector surface.

**Depth status:** PARTIAL. Full post text plus the single comment. No engine version, no shader or script text, no noise parameters, and the clip was not frame-reviewed. What would reach FULL: the tool script's properties, the noise texture and its settings, and the mesh/animation construction.
