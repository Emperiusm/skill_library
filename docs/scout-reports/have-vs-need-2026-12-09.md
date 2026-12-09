# Video tooling scout: have-vs-need - 2026-12-09

Run: daily-video-tooling-scout, Wed 2026-12-09 08:18 ET. Depth mode:
`pre-approved`, max 2 media downloads (enabled by Ehsan 2026-09-27).
Window: last 2 days of Reddit posts (Dec 7-9, 2026); YouTube 14-day
channel window. No live browser used anywhere in this loop.

## Gap alerts

**1. Unreal "Retarget Pose From Mesh" realtime failure → aegis P1 "Rigging /
skinning / animation-retarget stage" - ADJACENT EVIDENCE ONLY, NOT A FILL.**
A retarget that works in the Unreal animation blueprint and breaks in real
time is exactly the failure mode the P1 gap describes: retargeting exists
as a node, not as a verified stage. The author retargeted a pose from an
invisible source mesh onto a sandbox mover in UE 5.8, created a physics
profile the target lacked, and still has the realtime break unresolved,
with collision profiles as the open question in the comments. No skinning,
no automation, no validation gate, and no fix is demonstrated. The P1 gap
stands. Audit 8.

**2. No other P1/P2 gap is filled this run.** Explicit non-fills: the
fov-maker critic loop is a quality gate for generated Three.js scenes,
not an AI-vendor acceptance spec and not an engine import-validation
gate; IllusionFX 1.2 ships 3D camera tracking in a compositing app, not
an MCP-driven DCC loop (it drives no DCC) and not a foundry import gate;
the Houdini Solaris one-liner cleans unused materials, it is not a mesh
refinement stage, a compression standard, or a production-conversion
stage; the Godot compositor edge effect is a render effect, not a perf
budget or an import gate; Props Pixaroma is a clay-to-photo image
workflow, not an acceptance spec; the Remotion timelapse engine has
8,000+ tests but no per-asset perf budgets and no art bible; the H3
showcase workflow has no shared workflow, so it cannot be an acceptance
spec.

## Videos scanned

- **Reddit:** 34 video posts across 23 subreddits (unity, unrealengine,
  godot, threejs, GraphicsProgramming, blender, houdini, substance3d,
  photogrammetry, gameassets, topology, aigamedev, comfyui, vibecoding,
  technicalart, proceduralgeneration, vfx, RealTimeVFX, shaders,
  VoxelGameDev, Simulated, 3Dmodeling, gamedev), min score 20, via Arctic
  Shift. 2-day window. Coverage gap: 4 subreddits returned HTTP 429 on the
  scan (GraphicsProgramming, topology, aigamedev, proceduralgeneration);
  their posts are missing from this run. No retry was made (429 is a hard
  stop). The comfyui subreddit returned HTTP 422 on the full-post
  re-fetch (same failure as 2026-12-08); its two audited posts are covered
  by the scan snippets plus comments, and the Godot pixel-art post's
  comments were unretrievable (Arctic Shift 422). Full post texts were
  re-fetched per subreddit for the other six audited Reddit posts; the
  PullPush fallback returned HTTP 429 and was not retried.
- **YouTube:** 11 verified channels scanned; 13 videos inside the 14-day
  window. First attempt failed on all 11 channels with SSL
  CERTIFICATE_VERIFY_FAILED (the sandbox egress CA had rotated again: the
  saved copy's fingerprint B6:0C:2A:74... no longer matched the live CA
  F9:8F:FC:30...). The current Hatch egress CA was refreshed from
  `/usr/local/share/ca-certificates/hatch-egress-ca.crt` into both yt-dlp
  venv certifi bundles and the saved copy, and the re-scan returned 13
  videos with zero warnings.
- **Deeply analyzed:** 8 (the cap). Depth-escalation usage: 0 downloads
  attempted, 0 succeeded, 0 skipped, 0 approval gates hit. No download was
  justified: every YouTube audit had captions, and every Reddit audit is a
  native clip where the tooling signal is in the post text and comments.
  Both allowances were unused.

## Deeply analyzed videos

| # | Title | Creator / channel | URL | Duration | Depth |
|---|-------|-------------------|-----|----------|-------|
| 1 | My full workflow for generating hyper-realistic 3D scenes using a first-person FOV skill (Three.js) | s045pd (r/threejs) | https://v.redd.it/lovy1in7qc6i1 | native clip | PARTIAL |
| 2 | I've just added 3D compositing to IllusionFX 1.2 | HollywoodIllusion (r/vfx) | https://v.redd.it/r669u07cue6i1 | native clip | PARTIAL |
| 3 | Compositor: 3D Pixel Art Tutorial (Godot edge detection, the compositor way) | Eduardo Schildt, via r/godot post by Altruistic-Tear4087 | https://www.youtube.com/watch?v=jCWyXKJdHCk | 5:20 | PARTIAL |
| 4 | One line in Solaris that deletes every unused material in your scene | Existing-Fix7274 (r/Houdini) | https://v.redd.it/8uqwulp65a6i1 | native clip | PARTIAL |
| 5 | 900 Free 3D Models in ComfyUI: Turn Clay into Realistic Images (Ep46, Props Pixaroma) | pixaroma (r/comfyui) | https://www.youtube.com/watch?v=1WreCBeFDVU | 10:55 | PARTIAL |
| 6 | My character and environment showcase workflow is coming along! (MiniMax H3) | o0ANARKY0o (r/comfyui) | https://v.redd.it/jk33o393n96i1 | native clip | PARTIAL |
| 7 | AMA: I built a advanced 3D Timelapse Storytelling project in ThreeJS | TheAgesBuilt (r/threejs) | https://v.redd.it/e7cd60qxwb6i1 | native clip | PARTIAL |
| 8 | Working as intended. (Unreal Retarget Pose From Mesh, realtime failure) | FrellingHazmot (r/3Dmodeling) | https://v.redd.it/fujmho02oe6i1 | native clip | PARTIAL |

## 1. "My full workflow for generating hyper-realistic 3D scenes using a first-person FOV skill" (s045pd)

Source: https://www.reddit.com/r/threejs/comments/1yfzmrv/ | r/threejs post 1yfzmrv (score 100, 7 comments; 5 retrieved) | native Reddit clip (not frame-reviewed) | Skill repo: https://github.com/s045pd/fov-maker | Live demo: https://skillbay.dev/skills?topic=3d

Tools used: fov-maker agent skill (open source); Three.js; an AI agent (model not named); a separate blind critic agent; ElevenLabs recommended for audio; Apple Vision Pro for headset testing; Xbox controller for movement testing. No Three.js version, no agent model, and no frame-rate numbers stated.

This audit reconstructs the exact workflow shown in the video, step by step, so another agent can follow the same process. Every phase has three parts: **Do** (the action), **Check** (how the human verifies it), and **Why** (the principle). The video's core method is: force the AI through the same rigid production pipeline a film crew would follow, and never let it code before the space, the light, and the walkthrough are settled.

### Phase 1: Choose a subject that plays to WebGL's strengths

**Do**
1. Pick a concept that dictates every element to build (the author's examples: a Mars outpost, a stormy container port, a research station in a blizzard, a dark mountain road at night).
2. Prefer heavy atmosphere, tension, and clear physical reference points over a bright, sunny outdoor park. The author: WebGL is "notoriously unforgiving" with bright even lighting, where "the moment a model looks slightly rough, the whole illusion falls apart."
3. Lock the camera to a fixed first-person action-cam perspective across every world: wide-angle lens distortion, natural head-bobbing and movement sway, exposure lag moving between light and dark, low-light sensor grain/noise, and lens imperfections (raindrops, dust, grime).

**Check**
- The scene must have high-contrast lighting (pitch-black shadows, lamps and neon reflecting off wet ground) and clear spatial boundaries (corridors, containers, blizzard framing the line of sight, no distant horizon giving the game away). A scene that needs miles of scenery rendered is the wrong subject.
- The camera must stay fixed in its first-person mode across worlds: the "raw first-person footage" immersion is the constant, not the location.

**Why**
Contrast and enclosure hide roughness. A bright park exposes every rough model; a dark port makes one streetlamp do the realism work. The fixed camera is what makes unrelated worlds read as footage from the same device.

### Phase 2: Interrogate the details before any code

**Do**
1. Settle the physical setup before writing a line of code: where is it (river, road, mountains, city), what time (pre-dawn, dusk), what weather (rain, snow, sandstorm), and where the light comes from (natural light, streetlamps, bioluminescence, fire, magic).
2. Run the practical checks: benchmark frame rates on real hardware (author: "usually unnecessary and a waste of time"), headset support (author tests on Apple Vision Pro, "though it can get a bit choppy"), audio handling (recorded externally, synthesised in code, or muted; author recommends ElevenLabs), how many visual iteration rounds to aim for, and whether to start with a 2D floor plan or jump straight to a 3D wireframe.
3. Never let the AI jump straight into coding after picking a concept: "otherwise it will wander off running pointless experiments halfway through."

**Check**
- Every detail question above must have an answer before code starts. The check is the token bill: this stage exists to save tokens and money, and the author states the cost plainly in the comments ("Roughly $80" for the container-port scene, in answer to a question about the 23 rounds).

**Why**
Decisions are cheap in prose and expensive in code. Interrogation front-loads the choices an AI would otherwise rediscover by trial, and trial is what burns tokens.

### Phase 3: Draft the wireframe, then walk through it

**Do**
1. Have the AI turn the concept into a 2D wireframe: a floor plan plus a few close-up sketches, to judge layout "without burning through tokens."
2. Have the AI build a walkable 3D wireframe (greybox). Walk through it yourself and see if anything feels off.
3. Only after both pass inspection does the project get the green light.

**Check**
- The 2D plan must read as a layout before any 3D work starts. The 3D greybox must be walkable by a human, not just viewable: feeling off while walking is the failure the phase exists to catch.

**Why**
Layout errors found in a greybox cost a sketch. The same errors found after detailing cost a rebuild. Walking is the test because the finished scene is walked, not orbited.

### Phase 4: Pile on millimetre-level detail, with a wireframe lock

**Do**
1. Pack in the small touches: bolted fasteners, cracked-open windows, rusted signage, sagging cables, litter, debris, puddles. "It is these tiny, overlooked touches that actually trick the brain into thinking a scene is real."
2. Enforce the validation check: every structural element approved in the wireframe must remain untouched. If the AI shifts a wall or alters geometry during the detail pass, "the validation script flags an error and rejects it, unless the wireframe itself needs to be redone."

**Check**
- Detail must be additive only. A shifted wall in the detail pass is a validation failure, not a creative choice, and the script, not a human glance, is the stated enforcer. The validation script itself was not inspected in this run; its implementation is not in the evidence.

**Why**
Detail passes drift. Without a lock, each round quietly rewrites the layout the human already approved, and the walkthrough in Phase 3 stops meaning anything.

### Phase 5: Lighting first, then materials, then atmosphere, in a fixed order

**Do**
1. Follow the non-negotiable order: lighting first, then materials, then emissive objects, then atmosphere and weather, and finally post-processing/lens effects.
2. Use physically accurate lighting: every light source calculated with realistic intensity and solid shadows.
3. No fake global glowing fog: light must interact with the air naturally. The author's example: in rain, only the streaks caught inside a streetlamp's cone are visible, the rest stays dark, while wet ground catches reflections.
4. Run the visual-critic loop after each round: render the scene from six fixed camera angles and hand the renders to a separate agent with zero access to the code or prior context, whose only job is to pick the image apart. Each round fixes only the one or two most glaring physical flaws, then re-renders and scores again. Commenter opmt names the same bit: "The blind critic judging six fixed camera angles is the bit I want to try."
5. The container-port scene ran from Round 1 to Round 23.

**Check**
- The critic must be blind: code access or prior context disqualifies the round. The fix budget is one or two flaws per round; a round that rewrites the scene is not the method.
- The author reports the before-and-after jump as "night and day" but publishes no scores per round in the evidence, so no numeric quality claim is made here.

**Why**
Order prevents rework: materials judged under wrong lighting get redone. A blind critic is the only judge that cannot rationalise the code it just wrote, and fixing one flaw at a time keeps each round attributable.

### Phase 6: Performance-test the finished scene

**Do**
1. Walk every object in the environment and verify: zero clipping or collision issues, key sound effects properly synced, smooth playback at 60fps, responsive movement with an Xbox controller on Apple Vision Pro, and optional automated screen recording by the AI to inspect footage frame by frame.

**Check**
- 60fps is the stated target, but no measured frame rate for any scene is in the evidence: do not report one. The Apple Vision Pro test is reported by the author as choppy, which is itself a check result, not a pass.

**Why**
A scene that only runs on the author's machine is a demo, not a world. The performance pass is the last gate because it is the only one that can fail a scene that already looks right.

### The human method, distilled
1. **Play to the medium's strengths.** Dark, enclosed, high-contrast scenes; never a bright park.
2. **Interrogate before coding.** Place, time, weather, light, audio, rounds: answered in prose, or paid for in tokens.
3. **Walk the greybox.** A layout you have not walked is not approved.
4. **Lock the wireframe.** Detail adds; it never moves structure.
5. **Lighting first, critic blind, one flaw at a time.** Six fixed angles, no code access, 23 rounds for the port scene, about $80.
6. **60fps is the gate, choppy is a result.** Report the Vision Pro choppiness, do not smooth it over.

**Depth status:** PARTIAL (full post text, 7,466 characters, plus 5 comments read firsthand; the fov-maker repo and the live demo were not inspected; the native clip was not frame-reviewed; no frame rates measured). The six-step workflow is fully stated in the post, so this audit is executable from the post alone; the repo inspection is what would deepen it to FULL.

Skill: `procgen-worlds/fov-maker-photoreal-threejs-scenes` (new).

## 2. "I've just added 3D compositing to IllusionFX 1.2" (HollywoodIllusion)

Source: https://www.reddit.com/r/vfx/comments/1ygac7d/ | r/vfx post 1ygac7d (score 74, 13 comments; 13 retrieved) | native Reddit clip (not frame-reviewed) | Walkthrough video (6 min): https://youtu.be/bBRdNzCqIeA (not retrieved) | Website: https://www.hollywoodillusion.com/illusionfx (not inspected)

Tools used: IllusionFX 1.2 (solo-developer compositing app, almost 3 years in development); node graph plus layer timeline; GPU-accelerated 32-bit float pipeline; OpenColorIO; multi-channel EXR; local AI roto and tracking; Plugin SDK. Price stated by the author: free version plus Pro 129 euros, one-time purchase; all updates within a major version included. Platform and system requirements were not stated in the post text; do not claim them from the earlier watchlist row.

This audit reconstructs the workflow as stated in the post, step by step. Every phase has three parts: **Do**, **Check**, and **Why**. The video's core method is: track the shot and solve the camera inside the same app, then place elements in 3D space without leaving it.

### Phase 1: Track the shot and solve the camera in-app

**Do**
1. Add a 3D camera tracker (new in 1.2, with 3D layers and a 3D viewport).
2. Track the shot, solve the camera, and place elements directly in 3D space "without leaving the app."

**Check**
- The solved camera must let placed elements sit in the shot's 3D space. The post states the capability; no solve accuracy, track time, or footage type is given, and the walkthrough video was not retrieved, so no verification is claimed here.

**Why**
Leaving the app for tracking is the workflow break IllusionFX 1.2 exists to remove. The author's premise for the whole app is that current tools are "expensive, buggy, or free but with a rough workflow."

### Phase 2: Build the comp as nodes, trim it as layers

**Do**
1. Build the comp with nodes, then trim and animate each node like an After Effects layer. The author's comparison: unlike Nuke it is "affordable for freelancers," and unlike Fusion "the timeline workflow is much easier to use (familiar to AE users)."
2. Work in the GPU-accelerated 32-bit float pipeline with OpenColorIO and multi-channel EXR.
3. Use local AI roto and tracking: "your footage never leaves your machine."

**Check**
- A node must be trimmable and animatable as a timeline layer, not only as a graph node. Local AI is the privacy check: footage leaving the machine breaks the stated premise, whether or not the result looks right.

**Why**
Nodes describe what happens; layers describe when. The app's bet is that one object doing both removes the graph-versus-timeline translation that slows freelancers down.

### Open questions from the comments (unanswered in the retrieved thread)

- OFX plugin support, gizmos, and Corridor Key 2.0 compatibility: asked by commenters pluckert and ViralTrendsToday, not answered. The earlier watchlist row recorded OFX support as prototyped, not shipped; that status is not updated by this run, because the author did not confirm it here.
- Mac compatibility: asked by Mindless-Habit3877, not answered in the retrieved comments.
- Why switch from Nuke or Fusion: asked by horeyeson and HeyYou_GetOffMyCloud; the author's post-text answer is price plus the timeline workflow, and commenters push back that Fusion is already cheap and stable.
- A DaVinci Resolve / Fusion OFX port was raised in the earlier thread's comments; no new answer in this thread.

### The human method, distilled
1. **One app for track, solve, and place.** The 3D viewport is the point of 1.2.
2. **Nodes for what, layers for when.** Trim the node like a layer.
3. **Local AI or it does not count.** Footage stays on the machine.
4. **Solo, priced once, updated within the major version.** Pro 129 euros one-time, per the author; the free version exists. Maintenance is one developer, in active development for almost 3 years.

**Depth status:** PARTIAL (full post text plus 13 comments; the 6-minute walkthrough video was not retrieved and the website was not inspected; no solve parameters, no footage, no platform confirmation). This is a genuine evolution of the 2026-10-25 watchlist row, where camera tracking and 3D compositing were roadmap items; they are now stated as shipped in 1.2.

No skill: a product announcement with a capability list and no step-by-step parameters is not an executable workflow; the controls are recorded here and in the tables, consistent with the Urbanify product-review treatment on 2026-12-08. The watchlist row is annotated as a genuine evolution.

## 3. "Compositor: 3D Pixel Art Tutorial" (Eduardo Schildt)

Source: https://www.youtube.com/watch?v=jCWyXKJdHCk | Eduardo Schildt | 5:20, 14,261 views | Captions (141 segments, ASR track `en/asr`) + description read firsthand; no frame review. Linked from the r/godot post by Altruistic-Tear4087 (post 1yggugn, score 35; comments unretrievable, Arctic Shift 422). Demo project: https://pixelagegames.itch.io/godot-compositor-3d-pixel-art (not inspected).

Tools used: Godot 4.4 (the captions' ASR renders the engine name as "Goro"/"Godo"; the engine is Godot, per the post, the channel, and the demo project); Godot Compositor with a GLSL compute shader; a script extending the compositor effect class; the Godot documentation's example compositor code as the starting point. A pixelation effect from the author's previous tutorial is assumed already set up; that tutorial was not reviewed.

This audit reconstructs the exact workflow shown in the video, step by step. Every phase has three parts: **Do**, **Check**, and **Why**. The video's core method is: move the edge-detection effect off the screen quad and into the compositor, so it hooks into a chosen stage of the rendering pipeline and stacks with other effects.

### Phase 1: Set up the compositor effect script

**Do**
1. Start from the example code in the Godot documentation; the video focuses on the changes needed for edge detection, not on covering the whole compositor system.
2. Create a script that extends the compositor effect class, gives it a class name, and is a tool script so it runs in the editor.
3. Create a custom parameter to pass data into the shader. In the init function, initialise it as an array to hold the information needed later.
4. Load the shader in the same script. If the script and shader are copied to a different project, the shader path in that line may need changing.

**Check**
- The script must run in the editor (tool script) and carry a class name matching the effect type added later in Phase 3. A script that only runs at play time, or a mismatched class name, is the wiring failure.

**Why**
The script is the contract between the scene and the compute shader: it gathers every input the shader needs before the rendering thread ever runs.

### Phase 2: Gather render buffers and build the uniform set in the render callback

**Do**
1. In the render callback (called by the rendering thread every frame), grab the render buffers: the color layer (screen texture), the depth layer, and the normal-roughness layer.
2. Create a texture sampler state, required when working with the depth and normal textures.
3. Add the data to pass into the shader to the parameter storage buffer: specifically the scene size and the camera's inverse projection matrix.
4. Create one uniform per input, each with a different binding value: the parameter uniform as a storage buffer, the screen texture as an image type, and the depth and normal textures as sampler texture types. For the depth and normal uniforms, include the sampler state in their ids.
5. Create a uniform set, add all uniforms to it, and bind it to the compute list.

**Check**
- All three buffers must be present: color, depth, and normal-roughness. A missing normal-roughness buffer is the silent failure the author warns about in Phase 3. The binding values must differ per uniform, or the shader reads the wrong input.

**Why**
Edge detection needs more than the finished picture: depth and normals are what distinguish a real edge from a painted one, and the inverse projection matrix is what lets the shader reason about the scene behind the pixels.

### Phase 3: Convert the shader to GLSL and wire it into the WorldEnvironment

**Do**
1. Convert the previous screen-quad shader into a GLSL file. GLSL files cannot be edited directly in Godot; create the file manually in the project's file system and edit it in any code editor.
2. In the shader, define the layout for the uniforms set up in Phase 2: parameters for the data passed from the script, plus uniforms for the screen texture, depth, and normal. The screen texture uses the image data type; depth and normal use sampler 2D. Access the image texture with the image load function.
3. Keep most of the previous shader the same, with two changes: pass the normal texture through the normal-roughness compatibility function (it is stored in an optimised format in the buffer and must be converted), and add a small offset to the UV coordinates when sampling textures to avoid artefacts.
4. In the scene's WorldEnvironment node, in the compositor properties, create a new array and add an element of the type matching the post-processing effect, with the name matching the class name defined in the script.
5. Expand the compositor element and enable the "needs normal roughness" option.

**Check**
- The effect must work "just like when using a screen quad," with the added choice of exactly which rendering-pipeline stage it runs in, and with additional effects easier to add. The author flags the hidden setting directly: missing "needs normal roughness" leaves the normal-roughness buffer empty, and he jokes that it would be embarrassing to spend hours on that one toggle.
- The demo project in the description is the reference implementation; it was not inspected, so no code beyond the captions is claimed here.

**Why**
The screen quad worked but could not stack: one effect, one quad. The compositor is the pipeline-native replacement, and the normal-roughness toggle is the price of admission for any effect that reads normals.

### The human method, distilled
1. **Start from the docs example, change only the effect.** The compositor is complex; the tutorial narrows to the delta.
2. **Buffers first, shader second.** Color, depth, normal-roughness, scene size, inverse projection: all gathered before the shader runs.
3. **GLSL lives outside the editor.** Create it in the file system; the shader path in the script must follow it.
4. **The hidden toggle is the bug.** Enable "needs normal roughness" or the effect silently has no normals.

**Depth status:** PARTIAL (full ASR captions, 141 segments, plus description read firsthand; no frame review; the demo project and the previous pixelation tutorial were not inspected; no shader source is quoted beyond the caption narration, and ASR mis-renders the engine name, so no caption wording is treated as code). This is a genuine evolution of the 2026-11-22 Godot outline-shader watchlist row: same edge-detection effect, rebuilt the compositor way.

Skill: `engine-runtime/godot-compositor-edge-detection-pixel-art` (new).

## 4. "One line in Solaris that deletes every unused material in your scene" (Existing-Fix7274)

Source: https://www.reddit.com/r/Houdini/comments/1yfqcrc/ | r/Houdini post 1yfqcrc (score 47, 2 comments; 1 retrieved) | native Reddit clip (not frame-reviewed)

Tools used: Houdini Solaris; primitive patterns with set-difference math; USDZ export (described as "extra-procedural"). No Houdini version stated. The clip itself was not frame-reviewed; the entire workflow is the post text plus one comment ("Thank you for sharing! Super helpful." from Gigglegambler).

This audit reconstructs the exact workflow stated in the post, step by step. Every phase has three parts: **Do**, **Check**, and **Why**. The video's core method is: compute the materials nothing uses, and deactivate exactly those.

### Phase 1: Compute the unused materials with one pattern expression

**Do**
1. Take all materials: the primitive pattern `/materials/*`.
2. Subtract the materials used on geometry: `%matfromgeo(/*)`. The author's formula, quoted exactly: "/materials/\* - %matfromgeo(/\*\*) = take all the materials, subtract the ones used on geometry, and deactivate whatever's left". (The post's own rendering of the pattern uses escaped asterisks; reproduce the pattern from the post, not from this audit's formatting.)
3. Deactivate whatever is left. The author adds, as an aside, that "you can do actual math right in Solaris primitive patterns."

**Check**
- The remainder must be exactly the unused materials: a material used on any geometry must survive, and a material used on nothing must be deactivated. No counts, no before/after scene, and no verification step are stated in the evidence; do not claim the expression was verified in this run.

**Why**
Moving a project as a single file without losing materials and geometry is the stated problem. Keeping only the materials actually used is what makes the single-file move safe, and set difference is the whole computation: no manual audit of the material list.

### Phase 2: Build the USDZ file from the cleaned scene

**Do**
1. Build an "extra-procedural USDZ file" from the scene after the unused materials are deactivated. No export settings, no USDZ size, and no verification of the exported file are stated.

**Check**
- The USDZ must carry the used materials and geometry and nothing else. That check is the author's stated purpose, not a measured result in this run.

**Why**
The cleanup exists for the move. A USDZ that drags dead materials along is the same problem in a new container.

### The human method, distilled
1. **Subtract, do not list.** All materials minus used materials is the answer; reading the list by eye is the failure mode.
2. **Clean before you pack.** The USDZ is built after deactivation, not before.

**Depth status:** PARTIAL (full post text, 436 characters, plus 1 comment; no frame review; no Houdini version; no scene file, counts, or export settings). The expression itself is fully stated, but there is no phased workflow beyond one computation and one export, so no skill is staged: a one-expression tip padded into a skill would fail the depth-calibration gate. Recorded here and as a watchlist row.

## 5. "900 Free 3D Models in ComfyUI: Turn Clay into Realistic Images (Ep46)" (pixaroma)

Source: https://www.youtube.com/watch?v=1WreCBeFDVU | pixaroma | 10:55, 8,095 views | Captions (272 segments, ASR track `en/asr`) + description read firsthand; no frame review. Linked from the r/comfyui post by pixaromadesign (post 1yg0xys, score 32, 3 comments; full post text unretrievable, Arctic Shift 422; comments not fetched).

Tools used: ComfyUI 0.45.2; Pixaroma nodes 1.4.266 or newer (the Props Pixaroma node is new; an older Pixaroma version shows the node in red); Qwen Image 2.1, Flux 2 Klein 4B and 9B, Z-Image Turbo. Hardware stated: RTX 4090 with 24 GB. Timings stated: about 1.6 seconds per photo with Flux 2 Klein 4B, about 6 seconds with Qwen Image 2.1. Licences per the description: Qwen Image 2.1 under the Qwen Research License (non-commercial use only); Flux 2 Klein 4B and Z-Image Turbo under Apache 2.0 (sellable); Flux 2 Klein 9B non-commercial per the description (the captions say its licence "is non-commercial" in the author's tests discussion; treat the description as the licence source and the 9B model as non-commercial for paid work, per the author's own guidance to use 4B or Z-Image for paid work).

This audit reconstructs the exact workflow shown in the video, step by step. Every phase has three parts: **Do**, **Check**, and **Why**. The video's core method is: pick a code-generated clay prop, fix its shape and camera in an editor, and let an edit model paint realism over the exact same shape and camera angle.

### Phase 1: Update, download the seven workflows, and stage the inputs

**Do**
1. Update to the latest Pixaroma nodes (1.4.266+) and an up-to-date ComfyUI (tested on 0.45.2). If another node shows in red, update ComfyUI too; update steps are on the help page linked in the description.
2. Download the free pack from the description: a folder with the seven workflows and a `media inputs` folder holding the photo for the last workflow. Copy that photo into the ComfyUI input folder so the last workflow opens with it in place.
3. Read the notes: "Download models" says which files are needed and where they go. Qwen Image 2.1 files from episode 36 can be skipped if already present. The props themselves need no download: they come with the Pixaroma nodes as code.
4. Use the info buttons for the other notes (how to use, run times). The blue nodes with a number are the steps to set; leave the rest as they are.

**Check**
- The Props Pixaroma node must not show in red: red means an old Pixaroma version. The last workflow must open with its photo in place: a missing input photo is a staging failure, not a model failure.

**Why**
Version drift is the classic ComfyUI failure, and the author gates the whole episode on it. The numbered blue nodes are the interface: everything else is fixed, so a user who touches unnumbered nodes is working against the design.

### Phase 2: Pick and pose the prop in the editor

**Do**
1. Search by word (for example "bottle") or pick a category; the prop row opens an image of every prop in the category. The library holds about 900 3D props, from furniture and bottles to plants and animals, each with presets (ready-made versions, for example a Bordeaux or a Burgundy wine bottle).
2. Drag in the view to turn the camera around the prop; the wheel zooms.
3. Click Open Editor for more control. Sliders on the right change the picked prop (for the armchair: arms and legs). Picking a preset moves the sliders to its values, and the sliders that changed light up, showing what the preset did. Random tries a new shape; Reset returns to the preset.
4. Under the sliders, Turn rotates the prop and two tilt sliders tip it over: at 90 it lies on its side, and it always stays on the floor, never floats.
5. Props with liquid inside (a glass of red wine) carry the drink as part of the prop; the drink-inside slider sets how full the glass is. Props on a stand or base can have the stand removed with one click.
6. Build multi-prop scenes: click Add Object and the new prop goes on the floor next to the others, never inside them. Drag a prop to move it on the floor; hold Control while dragging to turn it instead.
7. Under the main view, use the camera buttons (front, top) and the preview buttons (zones, depth) to inspect each image before running. Set the image size and the clay colour. Click Save to send everything back to the node. Set the camera last: "when you pick another prop, the node frames the camera again."

**Check**
- The prop must stay on the floor at every tilt: floating is the failure the editor is built to prevent. A preset must visibly move only its own sliders: lit-up sliders are the audit trail for what changed.
- Organic props are the known weak spot: because the props are made from code, "organic things like animals and faces are harder to make, so they do not look as good." Do not promise a good animal or face from this library.

**Why**
Code-generated props trade sculpted quality for zero download and tiny size. The editor exists because a clay render is only useful if its shape and camera are exactly right before the AI model ever sees it: the model keeps the shape and angle it is given.

### Phase 3: Wire the node's outputs to the edit model

**Do**
1. When the workflow runs, the node makes its images in the browser, but only the ones connected. Outputs: the image output (props in clay); the mask (white where the props are, black everywhere else, for cutting them out); depth and normal (for ControlNets); zones (each part of the prop in one flat colour); two text outputs, prop text (describes the props) and camera text (describes only the camera); width and height as numbers, so the empty latent always matches the clay size and nothing gets stretched.
2. In the workflows, the clay image and the words go to the edit model. Workflow 4 also uses the zones; workflow 5 uses the depth.
3. In Prompt Pixaroma, write only the look: materials and light. Keep the first two sentences as they are: they tell the model to keep the shape and the camera angle. Do not describe the prop itself: the prop text and camera text from the node are added after the user's text. Leave angle words such as "eye level" out of the prompt in the Flux workflows, so the camera text controls the view.

**Check**
- The generated image must keep the clay's shape and camera angle: the Image Compare drag-across check in the video is the author's own verification for the armchair. A result that changes the shape has ignored the first two prompt sentences or the prop text.
- The empty latent must match the clay size via the width/height outputs: a stretched result is a wiring failure, not a model failure.

**Why**
The node, not the prompt, owns the geometry. The prompt owns only the look, and the first two sentences are the contract that stops the edit model from redesigning the prop.

### Phase 4: Run the seven workflows, knowing each model's trade

**Do**
1. Workflow 1 (Qwen Image 2.1): clay armchair to a realistic image. Result keeps the clay shape. Non-commercial licence: for paid work, use the Klein 4B or Z-Image workflows.
2. Workflow 2A (Flux 2 Klein 4B): the fast one. Wine bottle and glass of red wine, camera from above; under 2 seconds on the author's RTX 4090. Because it is fast, try many looks and camera angles.
3. Workflow 2B (Flux 2 Klein 9B): same as 2A, needs more memory, non-commercial per the description. In the author's tests it made cleaner images, with no extra foil cap on the table.
4. Workflow 3 (multi-prop scene, Qwen Image 2.1): laptop, mug, journal, small plant in a pot, each a separate prop, movable and turnable in the editor. The prop text also says where each one stands (far left, further back), so the model knows what goes where. Name each prop with its material and colour in the prompt, then the place and the light. Qwen Image likes to print made-up words on mugs and labels: ask for a mug with no logo and no writing.
5. Workflow 4 (materials by zones, Qwen Image 2.1): the zones image paints every part in one flat colour, and the node tells you which colour is which part. For the perfume bottle, the stopper is red and the glass is blue, each other part its own colour. Write one prompt line per colour, saying what that part should become. The author's correction: in one test a red cap stayed red when asked only for brushed steel, but came out silver when the prompt said "silver brushed steel." Name the real colour too.
6. Workflow 5 (Z-Image Turbo + depth ControlNet): Z-Image Turbo generates the whole image from the words, and a ControlNet makes it follow the depth image, so the tiki head keeps its shape and place while everything else comes from the prompt. Depth keeps only near and far, so the model is freer: good for a new material or a whole new place. Keep the camera near eye level: with the camera high above, the author got a front view instead.
7. Workflow 6/7 (add a prop to an existing photo): load the photo, load image Pixaroma, pick a sunflower in a pot in the Props node, and turn the camera to about the same angle as the photo. The clay gives the shape but not the place: write in the prompt where the prop goes in the room, next to the things already there. Qwen adds the sunflower with the light of the photo and the rest of the room stays as it was. Load Image shrinks a big photo first: a very big photo at full size took a tester almost half an hour and the whole photo came out changed, not just the new prop.

**Check**
- Workflow 4: a part that keeps its clay colour has a prompt that named the material but not the colour. Workflow 5: a front view from a high camera is the known failure; lower the camera. Workflow 6/7: Qwen generates the whole prop even when the clay shows only part of it, so zoom out until the prop fits the frame and crop later.
- The foil-cap artefact: with Klein 4B, a small foil cap kept showing up on the table next to the bottle. Try a few seeds, or the 9B model.

**Why**
Each model buys a different trade: Qwen edits precisely but is non-commercial and slow; Klein 4B is fast and sellable but invents small props; 9B is cleaner but non-commercial; Z-Image with depth is freest but loosest on the camera. The workflow choice is the licence and artefact choice, not just a speed choice.

### The human method, distilled
1. **Shape and camera belong to the node, look belongs to the prompt.** Keep the first two prompt sentences fixed.
2. **Set the camera last.** Picking another prop reframes it.
3. **Name the real colour.** "Brushed steel" keeps the red cap; "silver brushed steel" changes it.
4. **No logo, no writing, on mugs.** Qwen invents words otherwise.
5. **Zoom out until the whole prop fits.** The model generates the whole prop even from a partial clay view.
6. **Paid work means 4B or Z-Image.** Qwen Image 2.1 and Klein 9B are non-commercial in this episode's terms.

**Depth status:** PARTIAL (full ASR captions, 272 segments, plus description read firsthand; no frame review; the seven workflows and the node code were not inspected; timings and licence statements are the author's, not measurements). Genuine Pixaroma ecosystem reappearance (same author, Ep46, new node), distinct from the FLUX 3 Klein 19-workflow pack row and the seamless-pattern row.

Skill: `ai-video/props-pixaroma-clay-to-photo` (new).

## 6. "My character and environment showcase workflow is coming along!" (o0ANARKY0o)

Source: https://www.reddit.com/r/comfyui/comments/1yfohxd/ | r/comfyui post 1yfohxd (score 21, 19 comments; 19 retrieved) | native Reddit clip (not frame-reviewed) | Full post text unretrievable: the comfyui full-post re-fetch returned HTTP 422. The scan snippet and 19 comments are the evidence. A Google Drive link to a video file was shared in the comments by the author; it was not retrieved.

Tools used: MiniMax H3 in ComfyUI (staged workflow); a character image plus scene images as inputs. No ComfyUI version, no node names, no steps, resolution, or hardware stated in the retrieved evidence. The author states the render is "2115 frames, 26 F2Ls tri" in the scan snippet; "F2Ls tri" is reproduced as written and is not interpreted here, because the full post text that would explain it was unretrievable.

This audit reconstructs the workflow as stated, step by step. Every phase has three parts: **Do**, **Check**, and **Why**. The video's core method is: one character image in, a character reel out, with the stitching done inside the workflow rather than in an editor.

### Phase 1: Build the 360-degree environment and pose the character in it

**Do**
1. Give the workflow a character image and some scene images. It builds a 360-degree environment, poses the character from several angles, and blends the character into the scene.
2. Use the front-facing view as the walk cycle: the author reports "it is actually super cool to use the front facing view as the walk cycle," and adds that a 1/8th turn view would also work, especially with sand dunes curved at an angle.
3. Add perspective beyond walking left and right: commenters ask for it (Content_Equivalent_5: "it would be cool to see some perspective for the exploration? not just walking left and right?"), and the author posts additional clip links in reply, which were not retrieved.

**Check**
- The character must stay consistent across frames and angles: commenter OceaneLerAI praises exactly that ("Love how consistent the character looks across all those frames"). Ground interaction is the known weak spot: commenter ArquilliereRindy notes "footprints and ground interaction are still super tough for current video models to keep consistent," and Narrow-Belt-5030 notes the footprints vanish quickly while the character walks.

**Why**
A showcase reel is judged on identity first and motion second. Consistency across angles is the product; footprints are the detail that betrays the model, because the ground is where the generated character meets a generated world.

### Phase 2: Trim and stitch the video passes inside the workflow

**Do**
1. Turn the noodles off: "I turn off the noodles FYI, stitching is all done in the workflow, each video pass set is trimmed and stitched separately and some parts are removed and others are inserted for a full combination of the sets" (author, in reply to Synchronauto, who asked where the stitching happens and for a stitching-only workflow).
2. Expect the stitching to be hard to isolate: Synchronauto: "I can't figure out where in the workflow the stitching happens, in order to isolate it and reuse the stitching part." Aaron_rowe81 asks for "a tiny example with two video passes" to make the trim-and-stitch section followable on its own. No stitching-only workflow was shared in the retrieved comments.

**Check**
- The combined reel must read as one continuous showcase, not as separate passes. The check that fails in the evidence is reusability: a second user cannot find the stitching section to reuse it, which is itself a workflow-design finding, not just a documentation gap.

**Why**
Stitching inside the workflow keeps the reel reproducible from the same graph, but a section nobody else can find cannot be adopted. The author's workflow is a personal studio graph, like the H3 comparison on 2026-12-08: settings and structure can inform, but nothing is shared to transfer.

### The human method, distilled
1. **One image in, a reel out.** Character plus scene images, 360-degree environment, several posed angles.
2. **Front view walks.** The walk cycle comes from the front-facing view, not from a side view.
3. **Stitch in the graph, trim per pass.** Each pass set trimmed and stitched separately, parts removed and inserted for the combination.
4. **Footprints betray it.** Ground interaction and vanishing footprints are the consistency limit to watch.

**Depth status:** PARTIAL (scan snippet plus 19 comments; full post text unretrievable, HTTP 422; no workflow JSON, no node names, no steps or resolution; the linked Drive video and the author's extra clip links were not retrieved; no frame review). No skill: a showcase workflow with no shared graph and an unfindable stitching section is not an executable workflow; padding it into `skills/` would violate the depth-calibration gate. The settings and structure are recorded here, in the tables, and as a watchlist row.

## 7. "AMA: I built a advanced 3D Timelapse Storytelling project in ThreeJS" (TheAgesBuilt)

Source: https://www.reddit.com/r/threejs/comments/1yfw4kv/ | r/threejs post 1yfw4kv (score 61, 27 comments; 25 retrieved, each truncated at 800 characters by the comment fetcher, so some long answers end mid-sentence and are quoted only up to the truncation) | native Reddit clip (not frame-reviewed) | Full-length 23-minute 4K HDR film: https://youtu.be/s0oqwHK2uEo (not retrieved)

Tools used: TypeScript monorepo; React Three Fiber / Three.js for the world; Remotion to render the film frame by frame (4K, about 0.4 seconds a frame on one RTX 5080 card); Zod and vitest (8,000+ tests); Claude and Opus 5.5 mentioned by the author as the AI assistance used ("with claude and an eye for how they should be," "since opus 5.5 came out"); seeded mulberry32 RNG. Build time stated: "weeks and millions of tokens." No Three.js, R3F, or Remotion versions stated.

This audit reconstructs the exact workflow described in the AMA, step by step, so another agent can follow the same process. Every phase has three parts: **Do**, **Check**, and **Why**. The video's core method is: narration first, camera second, and everything a pure function of the frame number, so a film rendered in parallel chunks in any order comes out identical.

### Phase 1: Write the narration, resolve every sentence to a carrier

**Do**
1. Build the engine around a place and a span of years that becomes a narrated 3D timelapse film (the author's influences: Age of Empires 3 and 4, Anno; the model is the YouTube 3D timelapse videos, "mainly made in blender (probably with mcp)," rebuilt in Three.js from scratch).
2. Produce the script through a research step, voice it, and let the word timings from the voice become the timeline that the years, events, cards, and camera beats hang off.
3. Resolve every sentence of the narration to a "carrier": something in the scene that can show it. A carrier can be a staged event (a fire, troops marching in, a ship arriving), a landmark of the year it names, a map feature, a card, or the people/vehicles the sentence talks about. If a sentence names nothing, it falls back to the spot the story is about at that moment.
4. Lay out camera shots so the carrier is in frame for most of its sentence. Fail the build if a sentence has nothing of its own on screen: in an early Montreal pass, that check caught 38 of 135 sentences (the comment is truncated at 800 characters at that point; the exact denominator detail beyond "38 of 135 sent" is not quoted further).

**Check**
- The narration exists before any camera does: "Narration first, camera second. The script and voice exist before any camera does, and the camera's whole job is 'show what's being said, while it's being said'."
- The build-fail check is the gate: a sentence with a pretty town and nothing to do with what is being heard is invisible shot by shot and obvious when watched through, in commenter manuellost's words ("fail the build if a sentence has nothing of its own on screen is the bit I'm stealing").

**Why**
A timelapse film is a narration with pictures, not pictures with narration. Resolving sentences to carriers before planning shots is what stops the camera from wandering over a growing town while the words talk about something else.

### Phase 2: Plan camera beats on word timings, with hard movement rules

**Do**
1. While the voice talks about something, the camera sits on it or drifts around it slowly, so the viewer gets a few seconds to look. It travels between sentences and in stretches where the narration is not pointing at anything.
2. Never whip, punch-zoom, or cut mid-sentence: one early pass cut four times inside a single sentence about Expo 67, and the rule was added.
3. When a 12-second sentence names three places, give it a beat per name, keyed to the word itself, not the sentence. Each beat sets off a few seconds before its word, so the flight has landed by the time the name is heard. Flights are capped at 4.5 seconds, and nothing moves less than 60 metres, so the camera does not twitch between two things next door. If two names are close enough, they share one wider view that holds both.
4. Camera travel inside a sentence is allowed only as a continuous move (for example a crane down from a facade into the stands); the writing step is never told to split a sentence, the script stage only caps how long a whole chapter can run. What cannot change under a sentence is what is on screen: no cut, no vanishing card mid-sentence.

**Check**
- A beat must land before its word: a flight still moving when the name is spoken is late. A move under 60 metres, or a flight over 4.5 seconds, breaks the stated rules even if it looks smooth.

**Why**
The camera serves the sentence, not the scenery. Beats keyed to words, with a floor on move distance and a cap on flight time, are what keep a 23-minute timelapse from becoming one slow orbit over the same town getting bigger, which the author names as the core worry.

### Phase 3: Size people so they read, with numbers from stills

**Do**
1. Set the minimum person height at 36 pixels tall at 1080p (about 24 pixels at 720p). The author started at 28, which "held up fine on a monitor," then looked at stills: a marching column at 23 pixels and an early camp at 21 to 26 pixels were "still just specks in the grass." The original failure was a camp of twelve people filmed from 300 metres, with the men about 10 pixels tall: "You could not tell there was anyone there at all."
2. Give fights their own numbers: the nearer line about 40 pixels, the far line about 18, "otherwise it reads as two" (comment truncated at 800 characters at that point; the comparison is not completed in the retrieved text, so it is not finished here).

**Check**
- Judge person size from stills, not from the monitor while editing: 28 pixels looks fine live and fails in a still. The test is whether a viewer can tell it is a person and see the colour of the coat, not just that something is there.

**Why**
A timelapse lives or dies on whether the people in it read as people. The numbers came from looking at failures, not from guessing, and the author says so: "36 is higher than I'd have said, good to have a number that came from looking at stills and not from a guess" is manuellost's summary, and the author confirms the stills method.

### Phase 4: Render deterministically with Remotion, as a pure function of frame number

**Do**
1. Use Remotion with Three.js via the Remotion/Three `ThreeCanvas`: R3F does not run its own loop. Set `frameloop="never"` plus `advance()` per Remotion frame, so the canvas advances once per Remotion frame, with "no live loop and screenshot" (author's words; the comment is truncated after "screenshot," and the remainder is not quoted).
2. Make everything a pure function of the frame number: camera keyframes, walkers, ships, carts, battles, seasons, weather, and fires all compute state from `useCurrentFrame()/fps`, with no `useFrame` deltas in the scene and no `Math.random` in the renderer. Anything random comes from a seeded mulberry32 keyed on the scene seed plus the object's id, so a crowd or a battle plays out the same in every pass.
3. Render in chunks in parallel, and resume when a chunk dies: two chunks must meet at the seam without a jump.
4. Fix the rule, not the shot: "When a shot is wrong I try to fix the rule that made it rather than nudge th" (comment truncated at 800 characters; the sentence is not completed in the retrieved text).

**Check**
- Re-rendering must be identical: anything reading `performance.now()`, `Math.random()`, or a per-frame delta drifts between passes, because Remotion can render frames out of order and in parallel tabs (commenter plus2link's framing, answered by the author's frameloop and pure-function description). A seeded crowd that teleports between chunks is the failure the object-id seeding exists to prevent: "the seeded-by-object-id part is a nice call, it's the kind of thing you only learn after a crowd teleports between two chunks" (manuellost).
- The test suite is part of the check: Zod and vitest, 8,000+ tests, per the post text. No test names or coverage figures are stated.

**Why**
Determinism is what makes parallel rendering possible at all. A live loop with deltas and unseeded randomness produces a different film on every pass, and chunk seams jump. Pure functions of frame number turn rendering into a repeatable computation, which is also what makes the rule-fixing habit work: the same rule, the same frames, every time.

### The human method, distilled
1. **Narration first, camera second.** The script and voice exist before any camera; the camera shows what is being said, while it is being said.
2. **Every sentence gets a carrier, or the build fails.** 38 of 135 sentences caught in one early pass.
3. **No cut mid-sentence; beats land before their words.** Flights capped at 4.5 seconds, nothing moves less than 60 metres.
4. **Size people from stills, not from the monitor.** 36 pixels at 1080p; fights 40 and 18.
5. **Pure function of the frame number.** No deltas, no unseeded random, seeded mulberry32 per object id; frameloop never, advance per frame.
6. **Fix the rule, not the shot.** A wrong shot is a wrong rule.

**Depth status:** PARTIAL (full post text plus 25 comments read firsthand, with the 800-character comment truncation noted above; the 23-minute film was not retrieved; no frame review; no versions stated; the repo was not inspected). The workflow rules, numbers, and determinism mechanism are all stated in the author's own answers, so this audit is executable as a set of rules; the code itself is what would deepen it to FULL.

Skill: `engine-runtime/remotion-r3f-deterministic-timelapse-engine` (new).

## 8. "Working as intended." (FrellingHazmot)

Source: https://www.reddit.com/r/3Dmodeling/comments/1yg96dq/ | r/3Dmodeling post 1yg96dq (score 23, 12 comments; 13 retrieved) | native Reddit clip (not frame-reviewed)

Tools used: Unreal Engine 5.8; the "Retarget Pose From Mesh" node in an animation blueprint; a sandbox mover as the retarget target; a physics profile created by the author. No engine build, no source or target skeleton names, and no retarget settings stated.

This audit reconstructs the failure as reported, step by step. Every phase has three parts: **Do**, **Check**, and **Why**. The video's core method is: overlay a retargeted pose from an invisible mesh in real time, and it works everywhere except real time.

### Phase 1: Retarget the pose from an invisible mesh in the blueprint

**Do**
1. Choose the character to take animations from; the mesh that it mimics from is invisible in-game.
2. Make sure the bone names in the skeleton are the same or assigned (author's explanation in the comments).
3. Drive it with an animation blueprint using the "Retarget Pose From Mesh" node: "Basically you choose which character you want to take animations from and it overlays the animations in real time. You just make sure the bone names in the skeleton are the same or assigned. The mesh that it mimics from is invisible in-game. It gets driven through with an animation blueprint with the 'retargetd pose from mesh' node."
4. Retarget to the sandbox mover in 5.8. The target "didn't have a physics profile so I created one," with two screenshots posted by the author (not inspected in this run).

**Check**
- In the blueprint it looks fine: "It looks fine in the blueprint but not when I run it in realtime." The blueprint preview is therefore not a valid check for this workflow; it passes while the shipped result fails.

**Why**
A preview that cannot fail is not a test. The blueprint shows the retarget working in the authoring environment, and the realtime run is where the pose, the physics profile, and the collision setup actually meet.

### Phase 2: Diagnose the realtime break (unresolved)

**Do**
1. Note the symptom exactly as the author states it: "Retargeted pose from mesh an animation blueprint in Unreal is working until I go to real time. Not sure how to fix it."
2. Consider the commenters' leads, none confirmed: Alonaria suggests the collision profiles on the meshes may not be set properly rather than a rig issue ("Without seeing the project, though, can't be sure"); asanyc asks whether two characters on top of each other is intended, and suggests posting the animation blueprint with state machines and blend spaces; ShoxZzBladeZz asks whether the outfit is separate (the author: it is separate, "because I plan to have toggles").
3. The author asks where to check the profiles: "Oh good suggestion. I'll check that out. Where do I check the profiles?" No answer to that question is in the retrieved comments.

**Check**
- No fix is demonstrated in the evidence. The check that would close this audit, a realtime run with the retarget holding, does not exist in the thread. Do not present any of the commenters' leads as the fix.

**Why**
This is a failure report, and its value is the failure's shape: blueprint-good, realtime-bad, with physics and collision profiles as the prime suspects and no resolution. Treating an unconfirmed lead as a recipe would launder a guess into a workflow.

### The human method, distilled
1. **Blueprint-fine is not realtime-fine.** The preview passing is the trap.
2. **Bone names same or assigned, source mesh invisible.** That is the setup as the author describes it.
3. **Check the profiles before rebuilding the rig.** Collision and physics profiles are the open lead; the rig itself is not shown to be wrong.

**Depth status:** PARTIAL (full post text plus 13 comments; no frame review; screenshots not inspected; no fix demonstrated). See gap alert 1: adjacent evidence for the P1 rigging/retarget gap, not a fill. No skill: a failure report with no working recipe is not an executable workflow; it is recorded here and as a watchlist row, in the `no-tooling` spirit, without padding it into `skills/`.

## Scanned but not deep-analyzed (cap reached at 8)

- **Re-scans, skills already exist, no new evidence claimed:**
  - "Realistic Clouds - Blender Geometry Nodes Tutorial" (Default Cube, XXuIxMq4NqE, 13:28, 18,116 views): re-scan of the 2026-12-02 audit 8, frame-verified 2026-12-07. Skill exists.
  - "Create a Vines Generator with Geometry Nodes" (Ryan King Art, Ge-t_phusBw, 48:20, 5,187 views): re-scan of the 2026-12-08 audit 6. Skill exists.
  - "Animated 3D Bar Chart Data Visualization with Geometry Nodes" (Ryan King Art, LlOWIdSuL9I, 28:33, 5,194 views): re-scan of the 2026-12-06 audit 7 family. Skill exists.
  - "ChatGPT Built Me a Better ComfyUI" (Olivio Sarikas, Rm4btmX9MtM, 5:08, 20,723 views) and "Stop Using Bloated ComfyUI Nodes" (Olivio Sarikas, XAVciuSRUa0, 6:31, 7,104 views): re-scans of the 2026-12-08 audit 8. Skill exists.
  - "FREE Local AI: Any Image to VECTOR - Baidu Unlimited SVG Guide" (Olivio Sarikas, io09xKsBDQc): re-scan of the 2026-12-06 audit 6. Skill exists.
  - "Urbanify: City Generator for Blender" (Ryan King Art, Q9qBiY36wBw, 11:28, 7,287 views): re-scan of the 2026-12-08 audit 7. No skill, per the product-review treatment.
  - "An Example Of An Impossible Operation in Blender" (Josh - Blender Bros, 18wVufZsyGg, 5:48, 18,942 views): in the YouTube window, not analyzed (cap). Single-operation demo; noted for a future run.
  - "I'm Trying to be Better Now." (Kaizen, ZfeyUU3_s3k, 5:12, 191,380 views): channel update and Blender fundraiser, not tooling.
- **New YouTube videos in the window, not analyzed (cap):**
  - "Animation for Complete Beginners (Blender Tutorial)" (Ryan King Art, 4lYxiRowGB4, 86:41, 263 views, uploaded 2026-12-09): beginner basics with free project files. Noted for a future run; generic by description.
  - "Modeling Art Deco Assets in Blender" (Max Hay, FRITp9X2tZY, 49:52, 2,109 views, uploaded 2026-12-09): modeling workflow for an upcoming pack/course, email-list signup in the description. Noted for a future run; the highest-value unanalyzed video in the window.
  - "How to Make Candy Canes in Blender (Tutorial)" (Ryan King Art, y6G0RyiURHg, 8:14, 6,652 views): seasonal asset tutorial with a paid asset pack. Noted for a future run.
  - "Sculpting a Superhero Bust in Blender (Full Tutorial)" (Ryan King Art, 3F_8vD-QlyI, 2:13:32, 7,464 views): in the YouTube window for a fourth run, not analyzed (cap + length). Noted for a future run.
- **"ComfyUI MiniMax H3: Copy Any Image Style to AI Videos + 2K Upscaling (With RTX3060 6GB)" (r/comfyui 1yfx9t2, score 42, 5 comments):** MiniMax H3 Style Transfer LoRA plus dedicated system prompting, style reference image, 2K upscaling on an RTX 3060 6GB. Thin: 5 comments, one of which disputes the style copy ("the styles aren't being copied much if at all in the examples"), no workflow detail in the snippet, full post unretrievable (422). Recorded here, not a skill. A captions-first YouTube retrieval was not attempted because no video link was in the retrieved evidence.
- **"Wide Open Sky game trailer" (r/godot 1ygmvyz, score 37, 4 comments):** two years of Blender + Godot work, portions of code "modified in Claude," trailer pacing feedback requested. Process post, no extractable workflow. NO-TOOLING.
- **"Striped marbles spilling down lime-green tracks in a plastic forest" (r/Simulated 1yfl3qv, score 35, 0 comments):** Blender rigid-body marble machine, full version on YouTube (zvBsWsSWNCs, not retrieved). One technique named (rigid body physics), no parameters. Thin; recorded here, not a skill.
- **"I Made a lens flare and lens FX plugin for Nuke and After Effects" (r/vfx 1yf4fj5, score 55, 29 comments; 18 retrieved):** vibe-coded plugin, Gumroad product link in the linked YouTube description (sXkdMWXILCw, not retrieved), OFX/DaVinci port requested and under consideration, FlareSim comparison in comments ("at least flaresim is free and open source, and not $40"). Product announcement, no workflow. NO-TOOLING as a workflow; the OFX question mirrors the IllusionFX thread and is noted there.
- **"The dismemberment and damage system in Aftermind" (r/godot 1yg239k, score 264, 32 comments; 25 retrieved):** Godot roguelite FPS, gore system and hit reactions scripted by the author (6 years of Godot), models by teammates, kept simple for the style. No technique detail in the retrieved comments beyond that attribution; most of the thread debates the AI disclosure on the post text. Showcase, not a workflow. NO-TOOLING.
- **"A living desktop: the landscape changes in real time depending on where your icons are" (r/godot 1yglizl, score 34, 3 comments):** Terrana, a Windows living desktop (wgpu/naga, windows-rs, wry/WebView2, Open-Meteo weather). Credits comment lists the stack; no workflow detail. Recorded here; distinct from Wallrus (2026-12-08 audit 2), same wallpaper-engine shape, Windows instead of macOS/Linux. Not a skill on credits alone.
- **"Real-time mop physics optimized for a multiplayer game" (r/Simulated 1yfzhfm, score 37, 7 comments):** mop-strand physics for up to 10 players; the thread's substance is the cleaned-area size being toggleable in settings and feeling too large for the mop head. One tunable, no physics method stated. Thin; recorded here, not a skill.
- **Zero-tooling-signal showcase posts (scan relevance at most 2.0):** "Black hole" render (r/blender, score 498), Godot hedge Path Editor announcement, dream recreation, pixelart flame billboard, Undertale-like distinctness question, Houdini "Re-gifting" render, African-fantasy combat rebuild, Michael Bay/ILM clip, robo-dog white-outlines render, "strange thing" post, Vidu S3 real-time video editing model link post. High engagement, no extractable workflow: correctly downweighted by the scanner.

## Per-repo have-vs-need tables

### Aegis (primary)

| Tool / stage | Found in | Status | Repo evidence | Recommendation |
|---|---|---|---|---|
| fov-maker agent skill (6-step photoreal Three.js pipeline, blind critic loop) | Audit 1 | PARTIAL | No agent-driven scene-generation stage; concept-to-input exists in `intake/`; no AI-vendor acceptance spec (P1 gap) | Watchlist: the critic-loop and wireframe-lock rules are process evidence for intake QA; the skill itself is a Three.js scene generator, not a foundry stage |
| IllusionFX 1.2 3D compositing (camera tracker, 3D layers, viewport) | Audit 2 | NEED | No compositing stage; no MCP-driven DCC loop (P2 gap), IllusionFX drives no DCC | Skip: compositing app, not a foundry stage; price and solo-maintainer facts recorded |
| Godot Compositor edge detection (GLSL compute shader) | Audit 3 | NEED | No Godot stage in the foundry; UE is the engine path | Skip: Godot-only render technique |
| Houdini Solaris unused-material cleanup (primitive-pattern set difference) | Audit 4 | NEED | No Solaris/USD stage; no material validation gate (NEED in inventory) | Watchlist: one-line cleanup as a hygiene pattern; not a validation gate |
| Props Pixaroma clay-to-photo (ComfyUI, Qwen/Flux/Z-Image) | Audit 5 | PARTIAL | `intake/` concept-to-input exists; no ComfyUI stage; no AI-vendor acceptance spec (P1 gap) | Watchlist: clay-as-shape-contract pattern for intake references; verify licences before any commercial use (Qwen non-commercial) |
| MiniMax H3 showcase workflow (360-degree environment, trim-and-stitch) | Audit 6 | NEED | No AI-video stage; no acceptance spec (P1 gap) | Skip as a stage: no shared workflow; record the stitching-in-graph pattern as H3 evidence |
| Remotion + R3F deterministic timelapse engine | Audit 7 | PARTIAL | No film-render stage; deterministic Rust zone sim exists, but no frame-determinism pattern for rendering | Watchlist: pure-function-of-frame-number plus seeded-RNG determinism as a review-render reference |
| Unreal Retarget Pose From Mesh (blueprint-good, realtime-bad) | Audit 8 | PARTIAL | No rigging / skinning / animation-retarget stage (P1 gap); UE packaging stage exists in `ue/` | Watchlist only: failure evidence for the P1 gap; do not adopt the node as a stage without a realtime fix |

### 2d3d

| Tool / stage | Found in | Status | Repo evidence | Recommendation |
|---|---|---|---|---|
| fov-maker | Audit 1 | PARTIAL | AI image client with spend gate exists (`pipeline/image_client.py`); projection painting onto fitted geometry exists; no agent scene-generation stage | Watchlist: atmosphere-first subject choice and critic-loop rules as look-development references, gated by the written art bible (P1) |
| IllusionFX 1.2 | Audit 2 | NEED | No compositing stage | Skip |
| Godot Compositor edge detection | Audit 3 | PARTIAL | Godot 4.7.2 is the engine; shader infra exists (`shaders/projection.gdshaderinc`); no compositor stage | Backlog: compositor-based edge detection as the stacking-friendly successor to screen-quad post-processing, for the 2D-to-3D look |
| Solaris cleanup | Audit 4 | NEED | No Solaris/USD stage | Skip |
| Props Pixaroma | Audit 5 | NEED | AI image client exists; no ComfyUI stage | Skip: not a 2d3d stage; clay-shape-contract pattern is a reference only |
| H3 showcase workflow | Audit 6 | NEED | No video stage | Skip |
| Remotion timelapse engine | Audit 7 | NEED | No film-render stage; Godot is the engine, Remotion is not | Skip: determinism rules are transferable in principle only |
| Unreal retarget failure | Audit 8 | NEED | No Unreal stage; Godot/Jolt is the engine | Skip |

### Desktop City

| Tool / stage | Found in | Status | Repo evidence | Recommendation |
|---|---|---|---|---|
| fov-maker | Audit 1 | PARTIAL | Procedural authoring exists (`tools/procedural_art.py`, `tools/city_*`); no agent scene-generation stage | Watchlist: wireframe-lock and lighting-first rules as procedural-city references |
| IllusionFX 1.2 | Audit 2 | NEED | No compositing stage | Skip |
| Godot Compositor edge detection | Audit 3 | NEED | No compositor stage; sprite contract exists | Skip |
| Solaris cleanup | Audit 4 | NEED | No Solaris stage | Skip |
| Props Pixaroma | Audit 5 | NEED | No ComfyUI stage | Skip |
| H3 showcase workflow | Audit 6 | NEED | No video stage | Skip |
| Remotion timelapse engine | Audit 7 | PARTIAL | Procedural authoring exists; no narration-driven film stage | Watchlist: carrier-per-sentence and build-fail-on-unillustrated-sentence rules as a trailer/communication reference only |
| Unreal retarget failure | Audit 8 | NEED | No Unreal stage | Skip |

### Solarempire

| Tool / stage | Found in | Status | Repo evidence | Recommendation |
|---|---|---|---|---|
| fov-maker | Audit 1 | NEED | No agent scene-generation stage; Godot import validation gate is a P1 gap | Skip |
| IllusionFX 1.2 | Audit 2 | NEED | No compositing stage | Skip |
| Godot Compositor edge detection | Audit 3 | PARTIAL | Godot is the engine; no compositor stage recorded | Watchlist: compositor edge detection as a render-effect reference; not an import gate or export budget |
| Solaris cleanup | Audit 4 | NEED | No Solaris stage | Skip |
| Props Pixaroma | Audit 5 | NEED | No ComfyUI stage | Skip |
| H3 showcase workflow | Audit 6 | NEED | No video stage | Skip |
| Remotion timelapse engine | Audit 7 | NEED | No film-render stage | Skip |
| Unreal retarget failure | Audit 8 | NEED | No Unreal stage | Skip |

## Watchlist trending (corrected)

`bin/trend_watchlist.py` was run with 11 extracted tool names. Its
token-overlap matcher annotated 51 rows as "seen again 2026-12-09",
including every MiniMax H3 recipe row, every Qwen Image row, the
karles22 render-delegate row, and the MOSS-Image Turbo row, on bare
shared tokens. That is the known auto-match failure mode. The watchlist
was restored from the pre-run backup and only genuine reappearances
were annotated by hand, with the distinction recorded on each row:

- **Genuine:** IllusionFX row (v1.2 ships the 3D camera tracking and 3D
  compositing that were roadmap items in the 2026-10-25 row; vendor
  price now author-stated); Godot post-process outline-shader row (same
  edge-detection effect rebuilt the compositor way in Godot 4.4);
  Qwen-Image-2.1 7B row (Qwen Image 2.1 as the clay-to-photo edit model
  in Props workflows 1, 3, and 4, distinct from the Turbo 8-step use);
  AI video generation / MiniMax H3 row (genuine H3 use in audit 6, a
  distinct workflow with no shared graph).
- **Not genuine (no annotation left, to avoid laundering token overlap
  into history):** karles22, Houdini Solaris lighting/assembly, all
  specific MiniMax H3 recipe rows (SyncTile, Chain Director, Singularity
  V2, Add Guide, 4-step anime, triXope, HyperFlow, PI-H3, Ripple,
  Filmworkbench, and the rest), all Z-Image Turbo recipe rows, the
  FLUX 3 Klein pack row, the H3MD Character Sheet Designer row, and the
  MOSS-Image Turbo row. None of those specific tools or recipes was used
  today; only the base models (Qwen Image 2.1, MiniMax H3) and the
  IllusionFX/Godot techniques above reappear.
- **New rows appended (8):** fov-maker agent skill; Houdini Solaris
  unused-material cleanup; Props Pixaroma node; Flux 2 Klein 4B/9B as
  Pixaroma edit models; Z-Image Turbo plus depth ControlNet in Props
  workflow 5; MiniMax H3 character/environment showcase workflow;
  Remotion plus React Three Fiber deterministic timelapse engine; Unreal
  Retarget Pose From Mesh realtime failure. Full text in
  `references/tooling-watchlist.md`.

## Gap recommendations

1. **Do not adopt any P1-gap fill from this run.** The closest evidence,
   the Unreal retarget failure, demonstrates the gap rather than filling
   it. The fov-maker critic loop is the most transferable QA pattern in
   the run, but it judges generated scenes, not foundry assets, and it
   would need a foundry-specific acceptance spec (the P1 gap itself)
   before it could gate anything.
2. **Backlog (2d3d only): Godot Compositor edge detection.** Audit 3 is
   the stacking-friendly successor to screen-quad post-processing, with
   exact buffer and toggle requirements, and 2d3d already runs Godot.
   Next step: build the demo project from the linked itch.io page in a
   test scene and confirm the "needs normal roughness" toggle behaviour
   before using it in the 2D-to-3D look.
3. **Watchlist: fov-maker rules for intake QA.** The wireframe lock, the
   lighting-first order, and the blind six-angle critic loop are process
   rules that could shape a future intake acceptance spec. Next step:
   read the fov-maker repo (not inspected this run) before proposing
   any rule for adoption.
4. **Watchlist: Remotion determinism rules for review renders.** Pure
   function of frame number, seeded RNG per object id, and frameloop
   never plus advance are cheap rules with a demonstrated 23-minute
   4K film behind them. Next step: none in-repo; keep as a reference
   for any future frame-accurate review rendering.
5. **Watchlist: Props Pixaroma clay-as-contract pattern.** Fixing shape
   and camera in a code-generated clay render before an edit model
   paints it is a useful intake-reference pattern. Next step: none;
   licence terms (Qwen non-commercial) block commercial use of three of
   the seven workflows as described.

## Explicit non-goals

Tools found but correctly skipped, with one-line reasons: IllusionFX as
a foundry stage (compositing app, drives no DCC); Solaris cleanup as a
validation gate (one hygiene expression, no gate); H3 showcase workflow
as an acceptance spec (no shared workflow); H3 style-transfer post as a
workflow (thin, style copy disputed); lens-flare plugin as a workflow
(product announcement, no method); Terrana living desktop as a skill
(credits list only, no workflow); mop physics as a workflow (one
tunable, no method); dismemberment system as a workflow (attribution
only, thread is an AI-disclosure debate); Max Hay Art Deco and Ryan
King animation-beginner videos as audits this run (cap reached; noted
for a future run).

## skill_library artifacts staged

- New skills (4): `procgen-worlds/fov-maker-photoreal-threejs-scenes`,
  `engine-runtime/godot-compositor-edge-detection-pixel-art`,
  `ai-video/props-pixaroma-clay-to-photo`,
  `engine-runtime/remotion-r3f-deterministic-timelapse-engine`.
- No skill: IllusionFX 1.2 (product announcement, no parameters);
  Solaris one-liner (single expression, no phased workflow); H3
  showcase workflow (no shared graph); Unreal retarget failure (no
  working recipe).
- Full report under `docs/scout-reports/have-vs-need-2026-12-09.md` in
  the staging tree; watchlist rows synced into the repo mirror's
  `video-tooling-scout/references/tooling-watchlist.md`; new skill rows
  added to the grouped table in `skills/README.md`; root README skill
  count and category counts updated.
