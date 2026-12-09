---
name: fov-maker-photoreal-threejs-scenes
description: "Generate photorealistic first-person Three.js scenes with the open-source fov-maker agent skill: a six-step pipeline (subject choice, detail interrogation, 2D then walkable 3D wireframe, millimetre detail with a wireframe lock, lighting-first materials with a blind six-angle critic loop, 60fps performance pass), a fixed action-cam, and about $80 of tokens over 23 critic rounds for the container-port scene. PARTIAL: full post text plus 5 comments read firsthand; the repo and live demo were not inspected, no frame rates measured. Trigger when AI-generated Three.js keeps looking like cheap plastic and the scene needs to read as raw first-person footage."
---

# fov-maker: Photorealistic First-Person Three.js Scenes

## Purpose

This skill generates a photorealistic, walkable Three.js scene from a concept, using the open-source fov-maker agent skill. Every phase has three parts: **Do** (the action), **Check** (how the human verifies it), and **Why** (the principle). The core method is: force the AI through the same rigid production pipeline a film crew would follow, and never let it code before the space, the light, and the walkthrough are settled. The finished scene is pure code in the browser, viewed through a fixed first-person action camera.

## Source

Post: "My full workflow for generating hyper-realistic 3D scenes using a first-person FOV skill (Three.js)" by s045pd - https://www.reddit.com/r/threejs/comments/1yfzmrv/ (score 100, 7 comments; 5 retrieved). Evidence: the full post text (7,466 characters) and 5 comments, read firsthand. The native Reddit clip was not frame-reviewed. The fov-maker repo (https://github.com/s045pd/fov-maker) and the live demo (https://skillbay.dev/skills?topic=3d) were not inspected. Scout audit 2026-12-09, audit 1.

## Tools used

fov-maker agent skill (open source, Three.js); an AI agent (model not named in the evidence, do not claim one); a separate blind critic agent; ElevenLabs recommended for audio; Apple Vision Pro for headset testing; Xbox controller for movement testing. No Three.js version stated; do not claim one.

## Phase 1: Choose a subject that plays to WebGL's strengths

**Do**
1. Pick a concept that dictates every element to build. The author's examples: a Mars outpost, a stormy container port, a research station in a blizzard, a dark mountain road at night.
2. Prefer heavy atmosphere, tension, and clear physical reference points over a bright, sunny outdoor park. WebGL is "notoriously unforgiving" with bright even lighting, where "the moment a model looks slightly rough, the whole illusion falls apart."
3. Lock the camera to a fixed first-person action-cam perspective across every world: wide-angle lens distortion, natural head-bobbing and movement sway, exposure lag moving between light and dark, low-light sensor grain/noise, and lens imperfections (raindrops, dust, grime).

**Check**
- The scene must have high-contrast lighting (pitch-black shadows, lamps and neon reflecting off wet ground) and clear spatial boundaries (corridors, containers, blizzard framing the line of sight, no distant horizon giving the game away). A scene that needs miles of scenery rendered is the wrong subject.
- The camera must stay fixed in its first-person mode across worlds: the "raw first-person footage" immersion is the constant, not the location.

**Why**
Contrast and enclosure hide roughness. A bright park exposes every rough model; a dark port makes one streetlamp do the realism work. The fixed camera is what makes unrelated worlds read as footage from the same device.

## Phase 2: Interrogate the details before any code

**Do**
1. Settle the physical setup before writing a line of code: where is it (river, road, mountains, city), what time (pre-dawn, dusk), what weather (rain, snow, sandstorm), and where the light comes from (natural light, streetlamps, bioluminescence, fire, magic).
2. Run the practical checks: benchmark frame rates on real hardware (author: "usually unnecessary and a waste of time"), headset support (author tests on Apple Vision Pro, "though it can get a bit choppy"), audio handling (recorded externally, synthesised in code, or muted; author recommends ElevenLabs), how many visual iteration rounds to aim for, and whether to start with a 2D floor plan or jump straight to a 3D wireframe.
3. Never let the AI jump straight into coding after picking a concept: "otherwise it will wander off running pointless experiments halfway through."

**Check**
- Every detail question above must have an answer before code starts. The check is the token bill: the author states the container-port scene cost "Roughly $80" in the comments, in answer to a question about the 23 rounds.

**Why**
Decisions are cheap in prose and expensive in code. Interrogation front-loads the choices an AI would otherwise rediscover by trial, and trial is what burns tokens.

## Phase 3: Draft the wireframe, then walk through it

**Do**
1. Have the AI turn the concept into a 2D wireframe: a floor plan plus a few close-up sketches, to judge layout "without burning through tokens."
2. Have the AI build a walkable 3D wireframe (greybox). Walk through it yourself and see if anything feels off.
3. Only after both pass inspection does the project get the green light.

**Check**
- The 2D plan must read as a layout before any 3D work starts. The 3D greybox must be walkable by a human, not just viewable: feeling off while walking is the failure the phase exists to catch.

**Why**
Layout errors found in a greybox cost a sketch. The same errors found after detailing cost a rebuild. Walking is the test because the finished scene is walked, not orbited.

## Phase 4: Pile on millimetre-level detail, with a wireframe lock

**Do**
1. Pack in the small touches: bolted fasteners, cracked-open windows, rusted signage, sagging cables, litter, debris, puddles. "It is these tiny, overlooked touches that actually trick the brain into thinking a scene is real."
2. Enforce the validation check: every structural element approved in the wireframe must remain untouched. If the AI shifts a wall or alters geometry during the detail pass, "the validation script flags an error and rejects it, unless the wireframe itself needs to be redone."

**Check**
- Detail must be additive only. A shifted wall in the detail pass is a validation failure, not a creative choice, and the script, not a human glance, is the stated enforcer. The validation script itself was not inspected; its implementation is not in the evidence, so do not describe it.

**Why**
Detail passes drift. Without a lock, each round quietly rewrites the layout the human already approved, and the walkthrough in Phase 3 stops meaning anything.

## Phase 5: Lighting first, then materials, then atmosphere, in a fixed order

**Do**
1. Follow the non-negotiable order: lighting first, then materials, then emissive objects, then atmosphere and weather, and finally post-processing/lens effects.
2. Use physically accurate lighting: every light source calculated with realistic intensity and solid shadows.
3. No fake global glowing fog: light must interact with the air naturally. In rain, only the streaks caught inside a streetlamp's cone are visible, the rest stays dark, while wet ground catches reflections.
4. Run the visual-critic loop after each round: render the scene from six fixed camera angles and hand the renders to a separate agent with zero access to the code or prior context, whose only job is to pick the image apart. Each round fixes only the one or two most glaring physical flaws, then re-renders and scores again.
5. The container-port scene ran from Round 1 to Round 23.

**Check**
- The critic must be blind: code access or prior context disqualifies the round. The fix budget is one or two flaws per round; a round that rewrites the scene is not the method.
- The author reports the before-and-after jump as "night and day" but publishes no scores per round in the evidence, so no numeric quality claim is made here.

**Why**
Order prevents rework: materials judged under wrong lighting get redone. A blind critic is the only judge that cannot rationalise the code it just wrote, and fixing one flaw at a time keeps each round attributable.

## Phase 6: Performance-test the finished scene

**Do**
1. Walk every object in the environment and verify: zero clipping or collision issues, key sound effects properly synced, smooth playback at 60fps, responsive movement with an Xbox controller on Apple Vision Pro, and optional automated screen recording by the AI to inspect footage frame by frame.

**Check**
- 60fps is the stated target, but no measured frame rate for any scene is in the evidence: do not report one. The Apple Vision Pro test is reported by the author as choppy, which is itself a check result, not a pass.

**Why**
A scene that only runs on the author's machine is a demo, not a world. The performance pass is the last gate because it is the only one that can fail a scene that already looks right.

## The human method, distilled

1. **Play to the medium's strengths.** Dark, enclosed, high-contrast scenes; never a bright park.
2. **Interrogate before coding.** Place, time, weather, light, audio, rounds: answered in prose, or paid for in tokens.
3. **Walk the greybox.** A layout you have not walked is not approved.
4. **Lock the wireframe.** Detail adds; it never moves structure.
5. **Lighting first, critic blind, one flaw at a time.** Six fixed angles, no code access, 23 rounds for the port scene, about $80.
6. **60fps is the gate, choppy is a result.** Report the Vision Pro choppiness, do not smooth it over.

**Depth status:** PARTIAL (full post text plus 5 comments read firsthand; the fov-maker repo and the live demo were not inspected; the native clip was not frame-reviewed; no frame rates measured). The six-step workflow is fully stated in the post, so the skill is executable from the post alone; inspecting the repo is what would deepen it to FULL.
