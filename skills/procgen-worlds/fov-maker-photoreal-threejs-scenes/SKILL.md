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

## AAA studio practice

Epic Games' The Matrix Awakens city is the AAA precedent for regenerating a whole world from rules instead of hand-fixing instances. The procedural city generator, built with Houdini in Unreal, created a 4 by 5 kilometre city with 260 kilometres of streets, 512 kilometres of sidewalks, more than 7,000 buildings, 18,000 traffic vehicles, and 35,000 pedestrians simulated by the Mass AI system, and the team regenerated the city 53 times to refine its procedural rules over and over. The transferable discipline is the regeneration count as a working method: when a layout or detail pass drifts, the fix goes into the rules and the world is regenerated, and the number of regenerations is the record of iteration, not a failure count. For this skill, the wireframe lock in Phase 4 is the small-scale version of that discipline: approved structure is preserved across regenerations, and a detail pass that moves a wall has broken a rule, not exercised creativity. The Matrix Awakens is a tech demo, not a shipped game, and its scale figures are Epic's; no scale figure is claimed for a Three.js scene built with this skill. Sources: https://gamesbeat.com/epic-games-shows-off-unreal-engine-5-realism-with-stunning-the-matrix-awakens-demo/ and https://youtube2text.diguardia.org/v/the-matrix-awakens-generating-a-world-tech-talk-state-of-unreal-2022-usJrcwN6T4I

Insomniac Games' Marvel's Spider-Man pipeline supplies the preserve-hand-authored-work rule behind the wireframe lock. Procedural systems authored at least the first pass of the open world: street and alley curves generated streets, curbs, sidewalks, alleys, plazas, and building spaces, and buildings were blocked in by designers with primitives and then procedurally modularized as a starting point for artist iteration and polish. To accommodate iterations on city layout, Insomniac added three improvements, the first being to preserve hand-authored work if it continued to meet specifications, alongside higher-fidelity placement and guidance for encounters needing more attention. That is Phase 3 and Phase 4 in production form: the greybox walkthrough is the hand-authored approval, the detail pass must preserve it while it still meets the spec, and the validation script is the mechanism that notices when it no longer does. The skill's validation script was not inspected, so no implementation detail is borrowed from Insomniac; only the preservation rule is. Source: https://history.siggraph.org/wp-content/uploads/2022/09/2019-Talks-Santiago_Procedural-System-Assisted-Authoring.pdf

Guerrilla Games' Nubis cloud system supplies the budget discipline for the atmosphere and post-processing order in Phase 5. Nubis, introduced in 2015, produced varied cloud types in various lighting conditions for dynamic volumetric skyboxes rendering in under two milliseconds on PlayStation 4 for Horizon Zero Dawn, and for Horizon Forbidden West it was extended to fly-through clouds and superstorm VFX without expensive simulations or lighting calculations, scaling between current and previous-generation PlayStation consoles. The transferable practice is a frame-time budget stated before the atmosphere pass, with the cheap model (coverage and type maps plus optimized ray-marching) chosen deliberately over a simulation the budget cannot afford. For this skill, that means the 60fps target in Phase 6 is set before the lighting and atmosphere passes, and a scene that needs a heavier atmosphere model to look right has a budget problem, not a detail problem. Nubis is a volumetric cloud system, not a Three.js scene generator; the budget habit is the transfer, not the technique. Source: https://www.guerrilla-games.com/read/nubis-evolved

The 80 Level environment-art breakdown of the Ruined Tower project supplies the order of operations. Its workflow ran Composition, Blockout, Proxy, Refinement, Polishing, with the blockout assembled from the quickest available assets and the author starting lighting as soon as possible to tweak it throughout, spending ample time on the blockout so shapes and sizes fit the environment. That matches this skill's Phase 3 greybox, Phase 4 detail lock, and Phase 5 lighting-first order, with one correction worth keeping: in the Ruined Tower account lighting starts early and is tweaked throughout, while this skill fixes lighting first and then materials. The shared rule is that lighting is judged before materials are final, because materials judged under wrong lighting get redone. The breakdown is an individual environment artist's project, not a studio pipeline; it is cited for the order, not as AAA practice. Source: https://80.lv/articles/how-to-model-and-texture-an-environment-of-a-ruined-tower-using-blender-and-zbrush

**Agent automation**

Keep a `fov-manifest.json` beside the project, written by the agent, with: `interrogation` (an answer recorded for every Phase 2 question: place, time, weather, light sources, frame-rate expectations, headset support, audio handling, iteration-round target, and 2D-first or 3D-first start), `wireframe_hash` (a hash of the approved wireframe's structural elements, positions, and dimensions, recorded at the Phase 3 green light), `detail_diff` (per detail round: every structural element compared against the wireframe hash, with moved elements listed), `critic_rounds` (per round: the six fixed camera angles rendered, whether the critic had code or prior-context access, the one or two flaws fixed, and any score recorded, with no score claimed when none was published), `cost_ledger` (tokens or money spent per round, kept separate from the author's stated roughly $80 over 23 rounds), and `perf_log` (measured frame rate per device tested, including the Apple Vision Pro choppiness as a recorded result, never smoothed over).

Agent-executable gates:

1. Interrogation gate: fail before any code if any Phase 2 question has no recorded answer. An unanswered question is a token bill waiting to happen, per Phase 2.
2. Wireframe-lock gate: hash the structural elements after the detail pass and compare against the recorded wireframe hash. Any moved wall or altered geometry fails unless the wireframe itself was formally redone and re-hashed with a new green light. The validation script in the skill was not inspected, so this gate is the agent's own hash comparison, labeled as such.
3. Lighting-order gate: record the order of passes in the project log and fail if a material is marked final before its lighting pass, or if atmosphere is added before materials. Lighting first, then materials, then emissive, atmosphere, and post-processing is the non-negotiable order in Phase 5.
4. Blind-critic gate: for each critic round, record the critic prompt and fail the round if the critic was given code access or prior context, or if more than two flaws were fixed in that round. A non-blind critic or a rewrite round is not the method in Phase 5.
5. Walkthrough gate: record a human walkthrough of the 3D greybox before detailing starts, with the walkthrough date and the elements judged off. A greybox approved from stills alone, without a walk, fails Phase 3.
6. Performance gate: measure frame rate on every target device in the interrogation answers, record the measured numbers, and fail the scene if it does not reach 60fps on its stated target, except where choppiness is recorded as an explicit accepted result with the device named, as the author did for Apple Vision Pro. No frame rate is claimed from the evidence where none was measured.

## The human method, distilled

1. **Play to the medium's strengths.** Dark, enclosed, high-contrast scenes; never a bright park.
2. **Interrogate before coding.** Place, time, weather, light, audio, rounds: answered in prose, or paid for in tokens.
3. **Walk the greybox.** A layout you have not walked is not approved.
4. **Lock the wireframe.** Detail adds; it never moves structure.
5. **Lighting first, critic blind, one flaw at a time.** Six fixed angles, no code access, 23 rounds for the port scene, about $80.
6. **60fps is the gate, choppy is a result.** Report the Vision Pro choppiness, do not smooth it over.

**Depth status:** PARTIAL (full post text plus 5 comments read firsthand; the fov-maker repo and the live demo were not inspected; the native clip was not frame-reviewed; no frame rates measured). The six-step workflow is fully stated in the post, so the skill is executable from the post alone; inspecting the repo is what would deepen it to FULL.
