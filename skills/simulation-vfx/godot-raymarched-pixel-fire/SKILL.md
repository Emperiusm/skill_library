---
name: godot-raymarched-pixel-fire
description: "Build walk-into-it raymarched pixel fire in Godot the way nklbdev does it: a fire volume in a cylinder or sphere rendering only back faces with depth testing disabled, the depth buffer carving out the flame centre around barrels and canisters, brightness accumulated in sequential foreground-to-background steps, and noise anchored to a world-space voxel grid so pseudo-texels match wall texel density, plus the gas-cylinder state machine (valve knock-off, gas jet, torch, burst). PARTIAL: no frame review of the native Reddit clip; workflow reconstructed from the author's full written breakdown plus the comment thread. Trigger when fire must be a volume the player can stand inside, not a billboard."
---

# Godot Raymarched Pixel Fire You Can Walk Into

## Purpose

This skill builds volumetric pixel fire in Godot the way nklbdev does it: a
fire volume the camera can stand inside, carved by the depth buffer around
the objects in it, with a gas-cylinder state machine (hiss, torch, boom)
driving the explosions. Every phase has three parts: **Do** (the action),
**Check** (how the human verifies it), and **Why** (the principle). The core
method is: render the volume from the inside out, let the depth buffer do
the carving, and drive the fire with a state machine, not a particle burst.

**Depth status: PARTIAL.** The source is a native Reddit video clip, which
was not frame-reviewed. The workflow below is reconstructed from the
author's full written breakdown in the post (the shader method is stated
step by step) plus the comment thread. No shader code is published in the
post, so no code is quoted here; the method is the author's words, kept
close to the original.

## Source

- Post: "Raymarched pixel fire you can walk into, and gas cylinders that
  hiss, torch, then BOOM!!!" by nklbdev —
  https://www.reddit.com/r/godot/comments/1ydu510/ (r/godot post 1ydu510,
  score 72, posted 2026-12-05). Scout audit 2026-12-06, audit 1.
- Setting: an FPS in an alternate 1990s America, following a catastrophe
  whose nature remains a mystery; two weeks of work at the time of posting.
- Devlog: Bluesky [@nklbdev](https://bsky.app/profile/farworlds.bsky.social),
  Mastodon [@nklbdev](https://mastodon.gamedev.place/@nklbdev).

## Tools used

Godot (everything except maps and models); TrenchBroom for maps; Blockbench
for models. No Godot version is stated. The author also uses standard
sprite-based fire alongside the raymarched volume (see Phase 5).

## Phase 1: Build the level pipeline (TrenchBroom + Blockbench + Godot)

**Do**
1. Author maps in TrenchBroom, models in Blockbench, and do everything
   else in Godot (post text: "Tools: TrenchBroom for maps, Blockbench for
   models, and Godot for everything else.").

**Check**
- The pipeline is three tools with no overlap: maps, models, engine. If a
  model needs a map change, the change happens in TrenchBroom, not in
  Godot.

**Why**
Brush-based maps and boxy models fit the alternate-1990s FPS look, and
keeping each tool to its job means the level stays editable at the source
instead of baked into the engine scene.

## Phase 2: Give every surface a type with matching feedback

**Do**
1. Assign a surface type to every surface (wood, metal, glass, concrete,
   etc.).
2. Per type, wire three feedback channels: distinct sounds when walked or
   jumped upon; damage signs (decals, particles, sound effects) tailored
   to the type; and substance-specific shatter fragments when the object
   is destroyed (post text).

**Check**
- Walk on wood, then on metal: the sound must change. Shoot a glass
  object, then a concrete one: the damage decal, particles, and fragments
  must differ. If two types feel the same, the type is not wired through
  all three channels.

**Why**
Surface typing is what makes the world feel physical instead of painted.
The fire in Phase 4 is the spectacle; the surface system is what makes
the player believe the room before the fire starts.

## Phase 3: Drive barrels and gas cylinders with a state machine

**Do**
1. Barrels: they do not ignite from knife and wrench strikes, but they do
   ignite from gunshots. The more you shoot them, the sooner they explode
   (post text).
2. Gas cylinders, in order (post text):
   a. The first hit knocks off the valve, causing gas to jet out.
   b. A shot ignites the stream, turning it into something like a
      blowtorch.
   c. If the gas in the cylinder does not run out in time, then in a few
      seconds the cylinder will burst, and there will be an explosion of
      flying gas.

**Check**
- Hit a cylinder once with a wrench: gas jets, no fire. Shoot the jet: it
  becomes a torch. Wait: the cylinder bursts after a few seconds unless
  the gas runs out first. Each state must be reachable and visible on its
  own; if the cylinder jumps straight from hit to explosion, a state is
  missing.

**Why**
A state machine with visible intermediate states (jet, torch, burst) is
what makes the explosion feel earned instead of random. The hiss-then-torch
delay is the telegraph that lets the player react, and the gas-running-out
branch is the escape hatch that keeps the system fair.

## Phase 4: Build the walk-into-it fire volume

**Do**
1. Contain the fire in a volume: a cylinder or a sphere.
2. Render only the back faces of the volume, with depth testing disabled.
   "This ensures the shader triggers for every fragment that intersects
   with the volume - even when the camera is inside it." (post text,
   quoted).
3. Use the depth buffer to calculate how much of the fire volume is
   actually visible: "Objects like barrels or canisters 'carve out' the
   center of the flames, and walls occlude them too. This keeps the fire
   visible - even from within its own shape - without any visual
   artifacts." (post text, quoted).
4. Calculate the brightness of the flames in several sequential steps,
   from the foreground to the background: "Consequently, the flames in the
   foreground partially overlap those behind them." (post text, quoted).
5. Anchor the noise to a voxel grid in world space: "which makes
   'pseudo-texels' visible. Their density matches that of the texels on
   the walls." (post text, quoted).
6. Make the sphere of fire a hollow shell: "It appears brighter at the
   edges because the expanding gas burns along its surface. The noise
   sample varies from layer to layer, creating a sense of boiling motion."
   (post text, quoted).

**Check**
- Stand inside the fire: it must still render, with no missing fragments
  and no artifacts where the camera crosses the volume boundary.
- Put a barrel in the fire: the flame centre must be carved out around
  the barrel, and a wall between the player and the fire must occlude it.
- Look at the walls next to the fire: the pseudo-texel density of the
  noise must match the wall texels, or the fire will read as a different
  resolution from the world.

**Why**
Back faces plus disabled depth testing is the trick that makes the volume
work from the inside: a normal front-face render would clip the fire the
moment the camera entered it. The depth buffer is what keeps the fire
honest about occlusion, so it reads as a volume in the room instead of a
screen-space overlay. Matching the noise to the wall texel density is what
sells "pixel" fire: the flame is made of the same size of texel as the
world around it.

## Phase 5: Keep sprite fire alongside, and sweep the scene for test leftovers

**Do**
1. Use standard sprite-based fire where it fits: the author has it as well
   (comment by nklbdev, quoted): "I'd have standard sprite-based fire as
   well; you can see it on the floor (without any visible fire source)
   near one of the columns in the video. It was left there from a test,
   and I forgot to remove it before recording."
2. Before recording or shipping, sweep the scene for test objects: a
   sourceless flame on the floor is the tell.

**Check**
- Every visible flame must have a visible source (barrel, cylinder, torch).
  A flame with no source is a leftover, not a feature.

**Why**
Two fire systems are fine; a third, accidental one is not. The author's
own leftover is the lesson: the test flame shipped in the video because
nobody swept the scene. A pre-record checklist (every flame has a source)
costs a minute and saves exactly this embarrassment.

## AAA studio practice

The live raymarch in this skill is a deliberate divergence from the AAA real-time norm, and the research makes the contrast, not a pedigree, the useful part: shipped games usually bake fire and play it back, while nklbdev marches the volume live so the camera can stand inside it.

- **NVIDIA, Perlin Fire (white paper, Andrei Tatarinov, 2007).** NVIDIA's volumetric fire approach ray-marches through a volume filled with fire, using three-dimensional simplex flow noise or four-dimensional simplex noise to perturb a basic fire shape built from a profile texture (the only predefined texture; it controls shape, colour, and intensity), with jittering of each ray's initial position to avoid banding artefacts. (http://developer.download.nvidia.com/SDK/10.5/direct3d/Source/PerlinFire/doc/PerlinFire.pdf)
  The direct parallel to this skill: nklbdev's sequential foreground-to-background accumulation and world-space voxel noise are the same two decisions, a stepped march plus a noise field, with the pixel-fire twist that the noise grid is anchored to world space so its texels match the walls. The jitter point is the upgrade to steal: a fixed step count with no jitter bands, and the step-count sweep below is what finds the count where it stops banding on the target hardware.
- **Gearbox Software, incendiary burn FX (Gnomon Workshop, Ashley Lyons).** Lyons's production workshop builds the burn as parameterized master materials in Unreal, then moves to Houdini's Pyro workflow (source creation, solver refinement, rendering) and exports the simulation as flipbook textures for a Niagara particle system, with Substance Designer textures for the ember system: the simulation is baked, the runtime plays the bake. (https://sm.thegnomonworkshop.com/workshops/creating-incendiary-burn-fx-for-game-characters)
  The discipline this adds: bake-versus-live is a budget decision with a fallback. If the raymarched volume ever exceeds its frame budget, the documented fallback is a Houdini-style flipbook of the same fire, not a quiet downgrade to a billboard; the manifest below records which one is shipping and why.
- **Naughty Dog, Uncharted 4 real-time VFX (SIGGRAPH 2015).** Naughty Dog's talk presents its efforts to advance real-time VFX, including explosions, smoke, and fire, on PlayStation 4 and Xbox One hardware, against the hardware limitations that had always held the discipline back, while keeping a strict cinematographic and artistic style. (https://history.siggraph.org/exhibitor-talk/chasing-film-in-5ms-a-look-at-the-real-time-vfx-of-uncharted-4-a-thiefs-end/)
  The lesson for this skill: real-time fire in shipped games is bought with a frame budget, and the budget is the check. A fire volume with no recorded frame time is an unbudgeted effect, however good it looks in a clip.
- **Corroboration, Houdini-to-UE4 flipbook practice (Winni Li, 80 Level, 2018).** Li's breakdown renders a Houdini fire, combines the frames into a flipbook with Houdini's mosaic node (usually 6 by 6 or 8 by 8), and plays it on a translucent UE4 particle material using the red channel as emissive colour. (https://80.lv/articles/006sdf-vfx-production-in-houdini-ue4)
  This is a graduate breakdown, not a studio claim, and it is cited only to corroborate the Gearbox bake-and-play-back shape: simulate once, mosaic the frames, play the sheet.

### Agent-executable upgrades

1. **Fire-volume manifest JSON.** Keep `fire-volume-manifest.json`: volume shape (cylinder or sphere), step count, noise grid size and world-space anchor, back-face and depth-test settings, depth-carve on or off, GPU, and measured frame time. A volume with no manifest entry has no budget to regress against.
2. **Step-count and banding sweep.** Render the same frame at several step counts, with jitter on and off, and record the lowest step count at which banding disappears at the target resolution. The NVIDIA jitter point becomes a measured sweep instead of a remembered tip, and the chosen count goes in the manifest with its frame time.
3. **Occlusion acceptance renders.** Capture three named renders for every volume change: camera inside the fire, a barrel inside the fire, and a wall between the camera and the fire. Record pass or fail for each (renders from inside, centre carved around the barrel, wall occludes). This is the Phase 4 check as a regression suite.
4. **Texel-density ratio record.** Measure the wall texel size and the fire pseudo-texel size in the same view and record the ratio in the manifest. The Phase 4 rule (noise density matches wall texels) becomes a number; a ratio that drifts after a noise change is a visible resolution mismatch, not a matter of taste.
5. **State-machine regression log.** Script the Phase 3 sequence (wrench hit, shot, wait) and log every state transition with its timestamp, including the gas-runs-out branch that prevents the burst. Each state must be reachable in the log; a cylinder that jumps from hit to explosion fails the log, not just the eye.
6. **Bake fallback decision record.** If the volume's frame time exceeds the project's VFX budget on the target hardware, record the decision (keep live, reduce steps, or fall back to a baked flipbook) in the manifest with the measured times. The Gearbox flipbook route is the named fallback; silently dropping the volume is not an option.

## The human method, distilled

1. **Render the volume from the inside out:** back faces, depth testing
   off, or the camera can never stand in the fire.
2. **Let the depth buffer carve:** barrels hollow the flame centre, walls
   occlude; the shader never has to know about the room.
3. **Match the world's texel density:** world-space voxel noise makes the
   flame read as pixel fire in a pixel world.
4. **State machines, not bursts:** hiss, torch, boom, each visible, each
   escapable.
5. **Sweep the scene before recording:** a sourceless test flame is a
   leftover, and the audience will see it.

## Criticism to carry

Commenter sabudum: "Doesn't look too good, though. I'd take classic
texture fire over that any day, or 3d explosions like quake 2." The
technique trades the classic look for a volume the player can stand
inside. Judge it against the goal (walk-into-it fire), not against a
billboard's polish: if the goal is a pretty flame on a wall, classic
texture fire wins; if the goal is standing inside the blast, this is the
method.

## Failure modes

- **Fire clips when the camera enters it.** Front faces rendered, or depth
  testing left on. Fix: back faces only, depth testing disabled (Phase 4,
  step 2).
- **Fire ignores the room.** No depth-buffer carve-out: the flame renders
  through barrels and walls. Fix: Phase 4, step 3.
- **Fire reads at the wrong resolution.** Noise not anchored to the
  world-space voxel grid, so the pseudo-texels do not match the wall
  texels. Fix: Phase 4, step 5.
- **No shader code published.** The post states the method, not the code.
  Do not claim a shader implementation from this skill alone; the phases
  above are the author's stated method, and the code must be written from
  them.
