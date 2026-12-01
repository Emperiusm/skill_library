# Video tooling scout: have vs need, 2026-12-01

Depth mode: `pre-approved`, max 2 media downloads per run (Ehsan 2026-09-27). No live browser used anywhere in this run. Reddit via Arctic Shift API; YouTube via yt-dlp metadata only, plus caption-only checks and the two pre-approved media downloads below. No media download hit an approval gate. No Whisper model download was attempted (sandbox rule). No posts, comments, or votes anywhere in this run.

## Gap alerts

No P1 gap was filled today. Read every alert below as evidence toward a gap, or as an adjacent pattern, not as a close. Every gap in `references/p1-gaps.md` stands.

1. **P2, strongest adjacent evidence this run, MCP-driven DCC loop (Aegis).** ThreeNative (audit 1) ships built-in MCPs that an agent actually uses: an asset MCP that searches and downloads assets, a reverse-engineer MCP that fetches game-mechanics ideas as reference, and a Chrome DevTools MCP that gives the agent screenshots, console errors, and traces of the real frame. The agent then closes its own loop with CLI playtests that press real keys, check game state, HUD, screenshots, and frame time, and fail closed. That is the agent-closes-its-own-loop shape the P2 gap asks for. It is not the gap itself: no agent drives Blender or Unreal visually and iterates on the result. The MCPs drive an owned C++ engine and asset fetching, not a DCC. The gap stands.
2. **P1, adjacent evidence only, AI-vendor generation/acceptance spec (Aegis).** Two audits show the acceptance shape without being a written spec. ThreeNative's asset MCP simplifies heavy meshes "behind a before/after render check" and its playtests fail closed, so "done" means the game was played and checked. The MiniMax H3 Steam Deck post (audit 5) states a preserve-the-exact-design instruction and then a commenter documents a concrete fidelity failure: the model did not put two bars on the described top-right button, so the video is not consistent with the real product. An instruction plus a named, observed failure is the shape an acceptance spec needs. Neither audit is a written "what good means" spec per asset type. The gap stands.
3. **P1, adjacent evidence only, per-asset performance budgets (Aegis).** ThreeNative builds in LOD, world streaming, asset streaming, and mesh merging/instancing, and the author frames the problem as a 500 MB game and falling frame rates once a scene gets heavy. Those are built-in mechanisms, not stated budgets: no tri count, texel density, or draw-call figure is stated anywhere in the post. The gap stands. The mechanisms are usable as context for the prepared fix artifact (`aegis-pipeline/perf-budgets.md`, FIX PREPARED 2026-10-21, unlanded).
4. **P1, adjacent evidence only, mesh-refinement stage with deviation metrics (Aegis).** ThreeNative's asset MCP downscales oversized textures and simplifies heavy meshes behind a before/after render check. That is simplify plus a visual check, with no deviation metric, no flatten/sharpen step, and no UV-preservation statement. The gap stands.
5. **P1, adjacent evidence only, production-conversion stage for generated meshes (2d3d).** Mage Escape (audit 4) describes a character pipeline involving "3D to 2D magic at runtime" in Godot, after the author opened up to interspersed 3D elements in VFX. No retopo, UV, rig, LOD, or compression step is stated, and the linked dev-log video was not retrieved. The gap stands. The audit is thin evidence that a Blender 3D to Godot 2D route exists in one shipped-looking game, not a conversion stage.
6. **P1, near-hit that is not a fill, rigging / skinning / animation-retarget (Aegis).** No audited video creates, retargets, or skins a rig. ThreeNative wires Rapier `CharacterBody3D` and `RigidBody3D` physics bodies, which is physics, not rigging. Mage Escape's character pipeline names no rig step. The gap stands, with no new evidence for it.

No match this run for: automated engine import validation gate, mesh compression plus virtual-texture output standard, written art bible, shader-driven skyline fill, or Godot import validation gate plus re-measured export budgets. The infinite grid shader (audit 8) is an editor grid, not a skyline fill. Volumetric clouds (not deeply analyzed, see Non-goals) carried no import-gate or budget evidence in the text retrieved.

## Depth-escalation usage

- Downloads attempted: 2 (the run allowance). Downloads succeeded: 2. Downloads blocked/skipped: 0. No download was retried. No approval card or `pending_user_confirmation` was hit.
- Attempt 1: Paint a plate deep dive (6uVHvw6gsC8, audit 2). `yt_extract.py` returned oEmbed metadata only (bot wall: "Sign in to confirm you are not a bot", no captions, no duration). The download succeeded (98 MB, 3,778 s by ffprobe, 62:58, confirming the author's "one-hour deep dive"). 12 frames were extracted from the downloaded video and read directly. No transcript was obtained (no captions from the extractor; local Whisper transcription is a local-machine step and was not attempted). One frame shows a Hugging Face access-token dialog; the token value is not recorded anywhere in this report.
- Attempt 2: Ryan King Art data-visualization tutorial (4wkS86ML72E, audit 3). This is the same video audited FULL on 2026-11-26 (audit 8) from 18 frames. The re-download succeeded (43 MB, 1,479 s, 24:39). 12 frames were read directly. They corroborate the 2026-11-26 skill (same ColorRamp Pos 0.407, same legend, same endcard exclusion) and add one observed file name, "Height Map.png", whose role is not stated on screen. No new workflow evidence, so the existing skill is not changed. See audit 3.
- YouTube scan recovery: the first `scan_youtube.py` run failed all 11 channels with SSL CERTIFICATE_VERIFY_FAILED from the sandbox egress proxy (rotated Hatch egress CA). The current CA from `/usr/local/share/ca-certificates/hatch-egress-ca.crt` (SHA256 fingerprint 6C:DB:CC:38:EC:F9:CB:64:4C:E2:27:08:A2:46:A5:76:29:B5:57:27:32:7B:30:29:09:4C:7B:27:10:63:3C:41) was verified absent from the video-summarizer venv's certifi bundle, appended to that bundle and to the local-video-summarizer venv's bundle, the saved CA copy refreshed, and the scan re-run once per the skill: 15 videos found, 0 warnings. YouTube was not reported as down.
- Caption checks for the other YouTube candidates (Rm4btmX9MtM, XAVciuSRUa0, kXZCGml0th0, FQ3UCKR6Ty8) also returned oEmbed-only metadata with no captions and no duration. No further downloads were attempted: the allowance was exhausted.

## Videos scanned

- Reddit: 38 video posts, 23 subreddits, last 2 days, minimum score 20 (Arctic Shift API). One warning: r/proceduralgeneration returned HTTP 429, so posts from that sub may be undercounted in this window. Ranked by tooling relevance x engagement. Top relevance: ThreeNative 121.3, Paint a plate 42.3, Mage Escape 35.5, MiniMax H3 Steam Deck 32.8, Not Parallax 30.9, infinite grid 20.6, fractal kaleidoscope 20.5, volumetric clouds 20.0.
- YouTube: 11 configured channels, 14-day window, minimum duration 240 s (after CA recovery). 15 videos found, 0 warnings. Highest scores: Ryan King Art data visualization 12, peppermint candy 11, 3D pie chart 10, Batch Renamer 9, candy canes 9, Olivio Sarikas ChatGPT ComfyUI frontend 8, cloth pinning 8, MiniMax H3 Image guide 7, VIBE Code Custom ComfyUI Nodes 7. The data-visualization video is a re-scan of the 2026-11-26 audit; the pie-chart video is in the same Ryan King series and was already watchlisted 2026-11-30.
- Deeply analyzed: 8 (audits 1-8 below). Audit order follows the Reddit relevance ranking for audits 1, 2, 4-8, with the YouTube data-visualization re-scan as audit 3. Scanned but not deeply analyzed: 30 Reddit posts plus 14 YouTube videos; see Explicit non-goals.
- Comment and post-text evidence: full post text retrieved via Arctic Shift for 7 of the 8 audited Reddit posts (the vfx post required a retry after a transient 422). Comments retrieved with `fetch_comments.py` (25-comment cap per post in that script) for the top 8 Reddit posts, except the volumetric-clouds post, whose comments errored (Arctic Shift 422; PullPush 429) and which was not deeply analyzed. The fetch script truncates each comment body to 800 characters; no claim depends on unretrieved comment text.

## 1. "ThreeNative (free, MIT): Vibe-code 3D games on Three.js on steroids" (joaopaulo-canada)

Source: https://v.redd.it/1fuvdhdius4i1 | r/threejs post 1y9gz0g (score 66, 4 comments, 3 retrieved) | Posted 2026-11-30 14:15 ET | Creator: joaopaulo-canada, author of ThreeNative | Duration: not stated in the scan output

Tools used: ThreeNative (free, MIT; owned C++ engine; WebAssembly on WebGPU in the browser; native desktop on Windows, macOS, Linux; Android), Three.js API, TypeScript, Rapier physics, React HUD (or Native HUD), Vite hot reload, Chrome DevTools MCP, asset MCP, reverse-engineer MCP, `pnpm create threenative`. No engine version number is stated. No Blender, Godot, Unity, or Unreal version is relevant; the post argues against those engines on agent-workflow grounds, not on version grounds.

This audit reconstructs the workflow from the author's full post text (8,498 characters) and 3 retrieved comments. The video clip itself was not frame-reviewed; no workflow detail in this audit depends on the clip. The video's core method is: keep the Three.js API the agent already knows, and add the engine, the asset pipeline, and the playtest loop around it, so the agent never starts from a blank project and never declares a game done without playing it.

### Phase 1: Start from a kit, not a blank project

**Do**
1. Ask Claude or Codex to run `pnpm create threenative my-game`, or point the agent at the repo. The author: "It will know what to do."
2. Let the agent look for a relevant pre-built scaffold first: 27 genre kits (kart racer, platformer, FPS, stealth, survival horror, and more) start with mechanics, physics, HUD, and passing playtests in place. If no kit fits, it starts from a minimal boilerplate.

**Check**
- The kit's core mechanics were already built and validated through playtesting by "a more powerful agent" before this agent touches them. The check is that the scaffold arrives with passing playtests, not with a blank scene.
- Tokens saved by not reinventing the game loop are the author's stated measure: the agent spends them on polish, custom mechanics, and playtesting instead.

**Why**
The author states the waste directly: without kits, "every new session the agent rewrites the game loop, guesses the physics glue and breaks the HUD." A validated scaffold removes the 70 percent of a game that, in the author's words, "barely change" between games.

### Phase 2: Write normal Three.js against a real engine

**Do**
1. Write normal Three.js: `ctx.scene` is a real `THREE.Scene`, so most Three.js code and tutorials the agent knows still work.
2. Use `defineGame` to wire the game loop, input, Rapier physics (`CharacterBody3D`, `RigidBody3D`), and a React HUD out of the box. In native games, use a Native HUD without a webview, or still use the React HUD wrapped in a webview for that section only.
3. Rely on built-in LOD, world streaming, and asset streaming. The engine merges and instances meshes for the developer.
4. If a feature is missing, write vanilla Three.js.

**Check**
- The 3D never renders inside a WebView. The demo game Midway, Battle of the Pacific, is playable at https://midway.threenative.com/ with source at https://github.com/ThreeNativeHQ/threenative-sandbox/tree/main/midway-open-pacific. The author warns performance may vary by hardware, "like any other game".
- Vite hot reload is wired into every new project and keeps game state and the current scene, with no C++ compile, domain reload, or asset reimport between an edit and the result.

**Why**
Three.js, in the author's framing, "is a rendering library, not a game engine": the developer rebuilds LOD, streaming, and the loop for every game, the game stays in a browser tab, and frame rates fall once the scene gets heavy. Keeping the API and adding the engine keeps the agent's training data useful while removing the rebuild.

### Phase 3: Get assets through the MCP, with licences enforced

**Do**
1. Ask the agent to use the ThreeNative asset MCP for fetching assets like models or textures (author comment), and the reverse-engineer MCP to fetch game-mechanics ideas as reference. The author states the reverse-engineer MCP "doesn't copy, it's just a reference".
2. Let the asset MCP search and download from Poly Haven, Sketchfab, Fab (free and owned assets), and other sources. It downscales oversized textures, simplifies heavy meshes behind a before/after render check, and converts some Unreal and Unity packs the developer owns to GLB. The author states conversion works for 90 percent or more of cases, with some older Unreal versions having issues, and marks it work in progress.
3. Accept the MCP's licence refusals: it blocks non-commercial (NC), no-derivatives (ND), and editorial licences by default unless the agent passes an explicit override, and refuses any listing whose licence it cannot read. Fab's Standard License allows any engine or tool, not only Unreal; only legacy "UE-Only" content (old Marketplace packs, Megascans from the Unreal plan) is locked to Unreal, and the MCP refuses it.
4. Keep the paper trail the MCP writes: when it runs from the game folder, each file gets a `.license.json` next to it, and the credit goes into the game's `CREDITS.md`. There is no licence prompt; the agent makes the call within these rules. The author still advises reading the licences before shipping, because Sketchfab licences vary per model. The MCP is experimental.

**Check**
- Every fetched file has a `.license.json` beside it and a credit in `CREDITS.md`. A refused licence is a refusal, not a prompt: the asset does not arrive.
- Mesh simplification is checked by a before/after render check. No deviation metric or threshold for that check is stated.

**Why**
The author states the ecosystem problem plainly: "The gamedev asset ecosystem was not made for the web." Free assets on Fab use an Unreal-specific format until this MCP converts them. Licence enforcement inside the tool, plus a paper trail per file, is the author's answer to an agent that would otherwise fetch first and ask later.

### Phase 4: Let the agent play its own game before it says done

**Do**
1. Start from the playable kit: "The agent starts from a playable kit, gets assets through an MCP, and must play its own game before it can say 'done.'"
2. Run the playtests from the command line, with no editor window to click. The agent presses real keys on the real build, then checks game state, HUD, screenshots, and frame time.
3. Treat a failed playtest as a failed run: "The playtests fail closed, so 'done' means it played the thing."

**Check**
- The agent's evidence is the real build, not a description of it: real keys, real game state, screenshots, and frame time. The author contrasts this with editors that must be open and clicked.
- The developer gets the same view through the Chrome DevTools MCP: screenshots, console errors, and traces of the real frame.

**Why**
A CLI-based, text-first project is the whole bet: no editor to install, scenes and prefabs are not binary files an agent cannot read or diff, and the agent works in TypeScript and the Three.js API, which the author says are "all over its training data", unlike Unity YAML full of GUIDs or Unreal binary `.uasset` files. The playtest loop is what makes that bet verifiable instead of merely convenient.

### Phase 5: Know when to stay on Godot, Unity, or Unreal

**Do**
1. Stay on Godot, Unity, or Unreal if the game ships to consoles or iOS, needs AAA visuals today, the team works in a visual editor, or the game depends on raw GLSL shaders or a big asset-store plugin.
2. Note the hard limits the author states: raw GLSL (`ShaderMaterial`, `onBeforeCompile`) and three's postprocessing addons are not supported on the C++ engine. Use TSL node materials, or set `engine: "threejs"` to run stock Three.js on the web. No React Three Fiber yet.
3. Note the money comparison the author states: MIT with no royalties and no revenue cap; Unreal takes up to 5 percent of gross revenue past $1M per game; Unity Personal stops at $200K a year in revenue and funding; Godot is MIT too, so that point is a tie with Godot. ThreeNative is in beta: "bugs will happen."

**Check**
- The decision is checked against the ship target and the shader dependency, not against enthusiasm for the new engine. A game that needs consoles, iOS, AAA visuals today, a visual editor, raw GLSL, or a big asset-store plugin fails the ThreeNative check by the author's own criteria.

**Why**
The author is explicit that the established engines "are great engines, and for some games you should stay there." Stating the stay-criteria in the same post as the pitch is what makes the pitch checkable: it names the games this engine is not for.

### The human method, distilled

1. **Never start from blank.** A validated kit, with passing playtests, beats a fresh project every time; the agent's tokens go to polish, not to the game loop.
2. **Keep the API the agent knows; add the engine around it.** Training data is an asset. Do not throw it away for a proprietary editor format.
3. **Enforce licences in the tool, and leave a paper trail per file.** A refusal plus a `.license.json` and a `CREDITS.md` entry beats a prompt the agent can talk itself past.
4. **"Done" means it played the thing.** Real keys on the real build, fail closed. A description of a working game is not a working game.
5. **State the stay-criteria with the pitch.** Consoles, iOS, AAA visuals today, visual editors, raw GLSL, and big asset-store plugins are the author's own reasons to stay put.

**Depth status:** FULL on the post-text evidence. The full post text, the repo and demo links it contains, and the author's comments state the exact tools, commands, numbers (27 kits, 90 percent conversion, revenue caps), and limits. No transcript exists for the native Reddit clip and none is claimed. What would add detail: the repo's own docs and the playtest harness implementation, neither of which was opened in this run.

## 2. "FX artist here: I spent the last weeks making my open-source ComfyUI paint tool more usable on real plates" (xCaYuSx)

Source: https://v.redd.it/npcftnuv4r4i1 | r/vfx post 1y98d9f (score 113, 201 comments, 25 retrieved) | Posted 2026-11-30 08:40 ET | Creator: xCaYuSx, the developer | Linked deep dive: https://youtu.be/6uVHvw6gsC8, 3,778 s (62:58) by ffprobe, downloaded and frame-reviewed in this run, 12 frames read directly, no transcript

Tools used: Paint a plate 1.12 (AINVFX, Apache 2.0; ComfyUI node pack plus a page ComfyUI serves), ComfyUI, LTX 2.5 (carries the edit through the shot), SAM (matte tracking; version not stated), SeedVR2 (upscale, in the Finish step), OCIO colour management, EXR and ProRes 4444 XQ output, RunPod (mentioned as a deep-dive topic). App version 1.11.32 is visible in the title bar of the frame-reviewed deep dive. ComfyUI version is stated in the existing skill as 0.45.3+ from the 2026-11-30 post; the deep-dive README frame was not legible enough to confirm or change that number, so it is not restated here from frames.

This audit reconstructs the workflow from the author's full post text, the retrieved comments, and 12 frames read directly from the downloaded deep dive. It expands the existing skill `ai-video/paint-a-plate-comfyui-vfx` (created 2026-11-30 from the r/comfyui post by the same author), which stated that the deep dive was bot-walled and its contents were not claimed. The frame evidence below is new in this run. The video's core method is: paint on the first frame of a plate, let LTX 2.5 carry the edit through the shot, and keep every step exportable as a real ComfyUI graph.

### Phase 1: Fit the run onto a 16 GB GPU

**Do**
1. Run version 1.12 on a laptop NVIDIA RTX 4090 with 16 GB of VRAM, the card the author tested on. The author: "It runs on a 16 GB GPU. Slower than on a big card, but every tool works."
2. Load one model family at a time and free memory as needed (author's stated mechanism, from the 2026-11-30 audit; confirmed in the deep-dive log frame, which reads "Memory freed before the model family at a time" and "This GPU holds one model family at a time").

**Check**
- Every tool works on 16 GB, slower than on a big card. The check is the card plus the resolution plus the duration together, not the VRAM number alone (see the existing skill's Phase 1 for the commenter's warning on this point).

**Why**
A VRAM headline without a card, a resolution, and a duration is not a requirement. One model family at a time plus offloading and tiling is the mechanism that makes 16 GB a real target.

### Phase 2: Paint the first frame, carry the edit with LTX 2.5

**Do**
1. Paint on the first frame of a plate in the served page. The served page's left rail, frame-read, offers Paint, Clone, Object, Light, and Brush tools, with Eraser below, and a colour palette.
2. Describe the edit in the text prompt field, then paint on the frame. The prompt field in the frames reads, for one shot, "Describe what to paint, then paint it on the frame. A fire, a wooden desk, a red umbrella."
3. Generate. LTX 2.5 carries the edit through the shot. For fluid shots, paint a fluid (smoke, fire, water, and more, per the on-screen prompt in frame 2: "Paint your fluid (smoke, fire, water and more) on the plate."). Frame 2 shows a fluid shot with 2 keyframes; frame 3 shows the generated fluid shot as an explosion with smoke trails.
4. For plate shots, note the current limitation the author states: fluid shots support multiple keyframes, but plate shots support only a single start keyframe.

**Check**
- The fluid-shot log, frame-read in frame 3, states the run exactly: "Fluid shot: 1 keyframe, 1 plate, 2 steps. About 17 s." and "Fluid shot: done in 16.9 s (12 nodes, 18 from ComfyUI's cache, 8 previews). Render: 49 frames." The plate in that frame is 960 x 512, 25 fps, 49 frames, 8-bit movie, sRGB Encoded Rec.709.
- The log also records an interrupted prompt: "prompt: stopped after 0.8 s before ComfyUI finished its post (5 nodes)." Undo history is visible: "Undo: 58 steps left to undo. Ctrl+Shift+Z redoes."

**Why**
Painting the first frame is the directing act; the model carries it. The log's node and cache counts are what make a 17-second fluid shot debuggable: the run is 12 nodes, not a black box, and the cache count shows how much was reused.

### Phase 3: Choose a matte strategy, and check it with X-ray

**Do**
1. Give each paint a matte strategy. The author states three: the object, the object with its smoke and light, or the whole shot.
2. Check the matte on the frame with the X-ray view the author states the tool provides.
3. If the matte breaks, try one of the 3 matte strategies, or patch it in comp. The author: "The matte follows what SAM can track, if it breaks, try one of 3 matte strategy or patch it in comp."

**Check**
- Frame 6 shows the History panel with "Matte strategy: Auto: Object and effects" for a robotic-arm EXR plate, and the Render panel listing "Edited first frame", "Shot, Track the paint, full size", "Layer, full size", and "Composite, full size". The X-ray check itself is stated by the author, not frame-verified in the 12 frames read.
- The comp rebuilds exactly: "plate x (1 - matte) + layer x matte rebuilds the comp" (author). Untouched pixels stay identical.

**Why**
A matte is a contract about what the paint is allowed to change. Three strategies plus an X-ray check, plus a comp-side patch as the fallback, keep a broken track from silently painting the wrong thing.

### Phase 4: Deliver plate, layer, matte, and composite in the plate's own format

**Do**
1. Deliver all four outputs to comp: the plate, the layer, the matte, and the composite, in the plate's own format. EXR in, EXR out, and ProRes 4444 XQ for movies.
2. Work the plate formats the frames show: a fluid shot at 960 x 512, 25 fps, 49 frames; an EXR sequence plate at 960 x 506, 24 fps, 121 frames, Linear Rec.709; a square plate at 1080 x 1080, 121 frames, sRGB Encoded Rec.709. A studio shot in frame 10 is 1024 x 1024, 24 fps, 121 frames, sRGB Encoded Rec.709, with a Light tool active.
3. Use SDR to HDR to get half-float EXR in ACES2065-1, and SeedVR2 to upscale up to 4K (author). Note the existing skill's 4K limits: tiling/chunking seam risk on EXR plates, and SeedVR2 trained at HD, so 4K upscale quality is not guaranteed.

**Check**
- The viewer works like RV, per the author: OCIO, wipe, and colour inspector. Frame 1 shows a green-screen studio plate; frame 9 shows a painted town-square plate; frame 11 shows a desert-road car plate. The comp check is the rebuild formula in Phase 3: untouched pixels identical, matte rebuilds the comp.
- The export folder, frame-read in frame 7, contains: `composite_full_size`, `input`, `layer_full_size`, `matte`, `shot_full_size`, `source`, a `*_comfy_graph.json` file, and a `*_models.md` file. That folder layout is the export-as-graph evidence: the graph and the model list ship with the outputs.

**Why**
Delivering all four outputs in the plate's format keeps the AI step inside a normal comp workflow instead of beside it. The graph file and model list in the export folder are what make the run reproducible outside the served page.

### Phase 5: Respect the stated limits and the licence caveat

**Do**
1. Do not expect utility passes beyond the matte: "There are no utility passes beyond the matte at the moment" (author).
2. For a hero shot needing realistic FX collisions and pixel-detail precision, stick to traditional VFX (author). For stock shots and quick one-offs, try this tool.
3. Note the licence caveat for studios: the code is Apache 2.0, but each model keeps its own licence. LTX 2.5 asks for a paid agreement above 10M USD of yearly revenue (author).
4. Note the author's maintenance stance from the comments: no planned future for the app yet; if people use it and request features or report bugs, he will do his best to maintain it; if it gets forgotten, he will move on. The project won in 2 categories including "open weights only" at the latest ComfyUI contest, and the author felt obliged to improve it after winning when it was very rough.
5. Note the commenter's Diffusion Fidelity Rendering (DFR) suggestion from the author himself, for readers who want to try it: the ComfyUI workflow template `video_ltx2_5_dfr_i2v.json` in the Comfy-Org workflow templates repo. Per LTX, quoted by the author, DFR "allocates rendering compute by scene complexity, delivering industry-leading pixel quality that holds up frame by frame, even on a cinema screen." That template was not tested in this run.

**Check**
- The limits are checked at the boundary: utility passes absent, hero shots out of scope, licence revenue threshold stated. No claim in this audit exceeds them.

**Why**
Stating the hero-shot boundary and the licence threshold in the announcement post is what keeps a usable tool from being misread as a replacement for traditional VFX or as licence-free at any revenue.

### The human method, distilled

1. **Paint the first frame; let the model carry it.** The directing act is paint plus a text description, not a node graph built by hand.
2. **Fit the headline number to a card, a resolution, and a duration.** 16 GB means the laptop 4090, HD, and the shot lengths the frames show.
3. **Never lock the artist in.** Every step exports as a real ComfyUI graph, with the graph file and model list in the export folder.
4. **Check the matte before trusting the shot.** Three strategies, an X-ray view, and a comp patch as the fallback.
5. **Deliver in the plate's format, all four outputs.** Plate, layer, matte, composite, EXR in and out, with untouched pixels identical.

**Depth status:** PARTIAL, expanded from the 2026-11-30 PARTIAL audit. The deep dive was downloaded and 12 frames were read directly, adding the app version, the fluid-shot timing and node counts, the plate formats, the matte-strategy panel, and the export folder layout. No transcript exists (no captions), so no spoken wording is quoted, and no model names beyond LTX 2.5 and SeedVR2, no node settings, and no OCIO configuration value are stated. What would reach FULL: the deep-dive transcript or the repo's graph definitions.

## 3. "Create Data Visualizations with Geometry Nodes" (Ryan King Art) [RE-SCAN]

Source: https://www.youtube.com/watch?v=4wkS86ML72E | YouTube scan, RyanKingArt, score 12, 14,429 views, 1,479 s (24:39) | Uploaded 2026-11-24 | Creator: Ryan King Art | Description snippet (scanner): California population map 3D animation; Krita used to edit the texture; project files sold (Gumroad, Patreon, Superhive)

Tools used: Blender (Geometry Nodes, Shading workspace, Principled BSDF), Krita (texture cleanup). Source map: "California population density 2020.png". No Blender version is stated in the evidence reviewed.

This is a re-scan corroboration, not a new audit. The same video was audited on 2026-11-26 (audit 8) from 18 frames and converted into the skill `procgen-worlds/blender-geometry-nodes-data-visualization`, which is fuller than this run's 12 frames. This run's download (the second of the 2-download allowance) and 12 frame reads corroborate that skill and add nothing that changes it. Do not duplicate the skill. The corroborating frame evidence, read directly in this run:

- Frame 1 (Krita/file page): the legend buckets read "< 1", "1 - 10", "10 - 25", "25 - 50", "50 - 100", "100 - 250", "250 - 500", "500 - 1000", "1000 - 2500", "2500 - 5000", "5000 - 10000", "> 10000" people per square mile, with source line "2020 United States Census, Population by census tract". The existing skill lists the buckets without the "< 1" and "> 10000" endpoints; the endpoints are confirmed here.
- Frame 3 (Krita): the canvas shows isolated density blobs on a checkerboard transparency background, with a selection around one region; the file tab reads "California_population_density_2020.png". Consistent with the existing skill's Phase 2.
- Frame 6 (Blender file picker): two image files are visible, "Height Map.png" and "California_population_density_2020.png". The role of "Height Map.png" is not stated on screen; [inference: it may be a height input for the extrusion, but that is not confirmed, so it is recorded here only as an observed file name and is not added to the skill].
- Frame 5 (Shading workspace): an Image Texture node ("California_p...") feeds a Principled BSDF, with Roughness 0.500 and Alpha 1.000 frame-read in this frame. The existing skill records Roughness 1.000 from a different frame of the flat-plane stage and Roughness 0.500 in its bar-shading phase; this frame's 0.500 is consistent with a shading-stage view and does not change the skill.
- Frame 8 (Geometry Nodes): a ColorRamp node (RGB, Linear; Pos 0.407) feeds a Multiply node. The Multiply value legible in this frame is 0.072, in a Transform context ("G x 2"). The existing skill records a different Multiply value, 1.550, feeding Offset Scale from a different frame. [Inference: these are different nodes or different stages; the 0.072 value is not added to the skill, because adding it would contradict the skill's manifest gate, which requires the 1.550 value absent a recorded reason. The 0.407 ColorRamp position is corroborated in both runs.]
- Frame 11 is the same endcard segment the existing skill already excludes: "Light Colors / Geometry Nodes", a Christmas-lights string with Light Spacing 0.2 m and Wire Thickness 0.025 m frame-read. It is a separate modifier, not the data-visualization build. No endcard value is used in this audit.

**Depth status:** DEPTH-LIMITED re-scan. No captions, no transcript, 12 frames read directly. The authoritative audit remains 2026-11-26, audit 8, and the skill `procgen-worlds/blender-geometry-nodes-data-visualization`. No skill change, no README change for this audit.

## 4. "After 3 Years of solo dev in Godot, Mage Escape finally has a gameplay trailer!" (cameronfrittz)

Source: https://v.redd.it/a50r376xvr4i1 | r/godot post 1y9btrm (score 274, 25 comments, 25 retrieved) | Posted 2026-11-30 11:03 ET | Creator: cameronfrittz, solo developer | Duration: not stated in the scan output

Tools used: Godot (isometric multiplayer extraction game; version not stated), Blender (shadow baking; the author says shadows are baked into sprites/animations and that in Blender he cheats the sun angle a few degrees per asset), a self-written backend for accounts and stashes, a shader for the minimap in an earlier version (replaced, see Phase 3). No render settings, node names, or parameters are stated.

This audit reconstructs what the author actually discloses in the post text and comments. It is thin: the workflow detail lives in a linked dev-log video that was not retrieved in this run. The video's core method, in the author's words, is: do not make imaginary rules for yourself; intersperse 3D where it helps, and build a character pipeline that mixes 3D and 2D at runtime.

### Phase 1: Build the game solo, including the backend

**Do**
1. Build an isometric multiplayer extraction game taking cues from Diablo II, Tarkov, Apex, and Arc Raiders, over 3 years, solo.
2. Write your own backend for accounts and stashes. The author calls the backend "its own adventure". No backend stack, language, or hosting detail is stated.

**Check**
- The trailer is the check the author offers: whether the combat reads well and whether the extraction mechanics are well communicated. No performance figure is stated.

**Why**
The author offers no principle for the backend choice beyond having done it solo. No principle is invented here.

### Phase 2: Drop the no-3D rule and build the 3D-to-2D character pipeline

**Do**
1. Do not forbid yourself from using 3D in any part of the game. The author: "I forbid myself from using 3D in any part of the game and suffered both on the performance side and time side, for little to no benefit."
2. Intersperse 3D elements into the VFX, and build a character pipeline that involves "some 3D to 2D Magic at Runtime". No render target, resolution, frame count, or Blender export setting is stated.
3. Follow the author's dev log for the pipeline detail: "Here is a dev log of my 3d to 2d pipeline" with the video "MG2K Dev Log: Blender 3D to 2D Art Pipeline for Godot" (https://www.youtube.com/watch?v=UaDWSiajT7o). The video was not retrieved in this run (caption check returned oEmbed metadata only, bot-walled; no download was attempted, the allowance was used on audits 2 and 3). No step from that video is claimed here.

**Check**
- The author's check is development speed: "things started moving much quicker on the development side" once the rule was dropped. No before/after time or frame-rate figure is stated.

**Why**
The author's principle, quoted: "Get creative and don't make any imaginary rules for yourself other than to have fun!" The pipeline exists to remove a self-imposed constraint that was costing performance and time, not to serve a stated art-direction rule.

### Phase 3: Fix the two performance and shadow costs the comments surface

**Do**
1. Bake shadows into the sprites and animations, and accept the rebake cost. The author, answering shadow-inconsistency feedback: "They are all baked into the sprites / animations so I have to rebake." He also states the per-asset cheat: "one angle will work for one asset with the sun where another looks horrible (in blender) so I kinda have to cheat every now and then and move the angle a few degrees." No angle values are stated.
2. Replace the live-rendered minimap with a static image. The author: "in an earlier version I was rendering the mini map live (horrible for performance) and was using some shader to draw it as a circle on screen, I switched to a static square image and kinda just forgot to take it all the way." The shader name and the performance figures are not stated. [Inference: the minimap being both square and circular in the trailer, flagged by a commenter, is the leftover of that switch; the author does not dispute it.]
3. Take a UI uniformity pass. The author agrees the fonts need another pass and that the input prompts take up too much screen estate, and says he made a hard pivot from a 9 Patch setup a few weeks earlier and is still refining the new look. The input prompts are for new players and can be turned off in settings. No UI tool or font name is stated.

**Check**
- Shadow consistency across angles and the chest with no shadows, flagged by commenters, are the visible checks. The fix is a rebake per asset, with the sun angle cheated a few degrees where needed.
- The minimap check is the commenter's question: "why is the minimap both square and circular?" The author treats it as a leftover, not a design.

**Why**
Baked shadows trade runtime cost for rebake cost, and a static minimap trades liveness for performance. Both are the same decision: pay once, in authoring, rather than every frame.

### The human method, distilled

1. **Drop the imaginary rule.** The no-3D rule cost performance and time for no benefit; the pipeline exists because the rule was dropped.
2. **Pay in authoring, not per frame.** Baked shadows and a static minimap are rebake-and-forget costs, accepted explicitly.
3. **Let the trailer be the readability check.** Combat readability and extraction communication are the questions the author asks, not feature counts.

**Depth status:** DEPTH-LIMITED. The post and comments state the pipeline's existence, the rule-drop, and the two costs, but no render settings, node names, or parameters. What would reach FULL: the linked dev-log video's transcript or frames. Report only; no skill. Padding this thin evidence into a skill would invent the pipeline.

## 5. "Just want to appreciate how good some models are now." (Gold_Reserve_6213)

Source: https://v.redd.it/hi6m5bgg3t4i1 | r/comfyui post 1y9idtz (score 139, 23 comments, 23 retrieved) | Posted 2026-11-30 15:08 ET | Creator: Gold_Reserve_6213 | Duration: not stated in the scan output

Tools used: ComfyUI, local, template workflow `video_minimax_h3_i2v`, MiniMax H3 image-to-video. Start image and end image supplied by the author. Prompt written with ChatGPT, per the author ("i gave ChatGPT some idea on what i wanted and it spitted out that for me"). No steps, resolution, VRAM, seed, sampler, or ComfyUI version is stated.

This audit reconstructs the workflow from the author's full post text and comments. The video's core method is: pin the product with a start image and an end image, and let a ChatGPT-written 3-shot prompt direct the camera, light, and sound around it.

### Phase 1: Pin the product with a start image and an end image

**Do**
1. Supply a start image (Picture 1, the Steam Deck) and an end image. The author states the model is `video_minimax_h3_i2v` and answers "Local" when asked local or cloud, and confirms "its the template workflow in Comfyui called video_minimax_h3_i2v".
2. Instruct the model to preserve the exact design, proportions, button placement, controls, screen, materials, and original appearance of the device, and to begin Shot 1 with the exact composition and positioning from Picture 1.
3. Forbid additions in the prompt: "No transparent materials, exposed circuitry, internal components, additional objects, floating elements, text overlays, or environmental changes." and "Maintain the exact Steam Deck design throughout."

**Check**
- A commenter asks whether the end image helps keep the Steam Deck's shape from drifting. The author does not answer that question in the retrieved comments. Another commenter (GeologistHuge231) agrees "having both the start and end image probably keeps the workflow super straightforward". That is a commenter's reading, not a measured result, and is labeled as such.
- The fidelity check that does exist is a failure: commenter recitegod states "the model did not put two bars on this described button" (the two-stripe button in the top-right corner), so "this video is not consistant with the real product." The author does not answer how to write the prompt to conform to that button in the retrieved comments.

**Why**
Start-plus-end pinning is the author's only stated identity mechanism: two fixed images bound the shot, and the preserve-exact-design instruction is repeated in the prompt's opening and closing. The button failure shows the limit of that mechanism: an instruction plus two images did not preserve a small named detail.

### Phase 2: Direct 3 shots with one prompt

**Do**
1. Shot 1, The Reveal: the Steam Deck rests on a dark reflective surface in an infinite black studio with a subtly polished obsidian floor. A subtle blue light gradually illuminates one side, followed by warm orange rim lighting from the opposite direction. The camera slowly pushes toward the console.
2. Shot 2, Precision and Detail: an extreme macro tracking shot across the analog sticks, directional pad, ABXY buttons, trackpads, shoulder buttons, and finely textured grip surfaces. A narrow amber spotlight travels across the device; cool blue reflections create depth. "Extremely shallow depth of field and carefully controlled focus transitions give the shot a premium technology-commercial aesthetic."
3. Shot 3, The Hero Presentation: a dramatic low-angle beauty shot. The Steam Deck slowly rises a few centimeters above the reflective surface and begins a smooth, controlled rotation, then returns to a perfectly composed hero position against the absolute black background. Blue and orange highlights travel along its curved edges.
4. Keep the environment consistent throughout: "The background remains completely consistent throughout every shot." The overall direction is stated as "Luxury gaming hardware advertising, precision macro cinematography, photorealistic materials, physically accurate lighting and reflections, sophisticated camera movements, dramatic studio illumination, and premium commercial production quality."

**Check**
- The author offers no per-shot check. The only quality evidence in the thread is the commenters' praise ("such a great example of a simple i2v workflow") and the single fidelity failure in Phase 1. No frame count, duration, or resolution is stated.

**Why**
One prompt carries environment, lighting, camera, and sound for all three shots, so the model has one consistent world to hold. The prompt's own structure (environment first, shots second, sound third, overall direction last, preserve-design instruction at both ends) is the directing discipline: the constraint is stated before and after the spectacle.

### Phase 3: Direct the sound the model cannot record

**Do**
1. Specify sound design in the prompt: "Deep cinematic electronic bass pulses establish the atmosphere. Authentic tactile button presses, subtle joystick movements, and mechanical control clicks emphasize the hardware. Smooth electronic whooshes accompany transitions, while a rising futuristic synthesizer builds toward the final reveal. End with a deep, restrained bass impact followed by a gradual fade into silence."
2. Accept the author's stated authorship: the prompt came from ChatGPT from the author's idea, and "im sure it can be improved with better prompts" (author).

**Check**
- No audio check is stated. Whether the generated video carries the specified sound is not confirmed in the retrieved comments.

**Why**
Sound is directed in text because the image-to-video workflow has no recorded audio to carry. The prompt treats sound as part of the shot direction, not as a post step.

### The human method, distilled

1. **Pin both ends.** A start image and an end image bound the shot; the preserve-exact-design instruction is stated at the opening and the close.
2. **Write one world, then three shots.** Environment and lighting first, shot breakdown second, so the model holds one consistent background.
3. **Admit the prompt is the weak link.** The author credits ChatGPT for the prompt and says better prompts would improve it; the button failure is the evidence that the prompt, not the workflow, is what to fix next.

**Depth status:** PARTIAL. The workflow name, the local run, the start/end-image mechanism, and the full prompt are stated exactly by the author. No steps, resolution, VRAM, seed, or sampler is stated, and the fidelity failure is documented but unresolved. What would reach FULL: the workflow file or a run log with steps and resolution. New skill candidate: see skill_library artifacts below (variant, distinct from the character-swap H3 skills: identity pinning by end image, not by LoRA or reference module).

## 6. "Not Parralax but better" (Shot-War4037)

Source: https://v.redd.it/cwxii1t1iv4i1 | r/blender post 1y9tf7j (score 46, 7 comments, 7 retrieved) | Posted 2026-11-30 23:09 ET | Creator: Shot-War4037 | Duration: not stated in the scan output

Tools used: Blender and Unreal, named by the author as the two programs that cannot yet see the geometry. No shader has been written yet: "I haven't had a chance to write shader code for it yet." No shader language, node name, or parameter value beyond the description below is stated. The title spelling "Parralax" is the author's.

This audit reconstructs the concept exactly as the author describes it in the post and comments. There is no working shader to audit. The concept's core method is: give every pixel its own z coordinate in a vector field, so the surface continues with no slicing and no gaps, instead of sampling a height map in layers.

### Phase 1: Replace layered parallax sampling with a per-pixel z coordinate

**Do**
1. Start from a normal map only. The author: "The input is only a normal map and you select what direction you want it to point and how deep below the surface you want it, also you can scale it like levels."
2. Give the x and y their own z coordinate: "So you subtract your depth map from that coordinate and each pixel has 3 axis." The z coordinate continues, so pushing it too far would show between pixels, but with this method "the pixel continues on so theres zero gap, per pixel z stretch."
3. Fill an object in the selected direction, and layer and cut out from any direction like a boolean. The author: "It fills the object in the direction I select, happens to be with a face here but I can layer and cut out from any direction like a boolean." He adds that it is not restricted to a face.
4. Step in with multiple layers of depth map and blend between the layers, "like decay effects". The author compares the result to working "like substance designer in 3 axis": top-down on grass blades, bottom-up on the reverse to make them fully 3D, plus a layer of earth material to blend into.

**Check**
- The author's own check is the parallax failure he is trying to remove: standard parallax "has to do its formula a good 16 times to look ok" and slips, because layers move with trig steps to counteract the viewer's movement and look stationary, and more layers are needed so it does not look like lasagna. His method, by his account, does not slice at all: "This doesn't use any parralax slicing and technically doesn't even slice once."
- The author states the current viewing limitation honestly: the only way he can view it currently is through volumetric raysteps, which he calls unnecessary, "because the value is there but buried under a null value."

**Why**
The author's principle is that a per-pixel z stretch removes the sampling problem instead of adding samples to it: "Standard parralax has to do its formula a good 16 times to look ok" because each layer is a slice that must be moved to stay put. One continuous coordinate per pixel has no slices to slip and no gaps between them.

### Phase 2: State what is missing before anyone tries to use it

**Do**
1. Do not look for shader code: none exists yet. The author stumbled on the idea "trying to make a highly accurate parralax with one slice", and the post is a description of the accident, not a release.
2. Note the viewing problem: "my biggest issue is Blender and unreal for that matter cant see my geometry through the vector field." The author proposes the fix as math: "if you could do some math to ignore a specific value this could run on one GPU cycle no slow down." [Inference: the "one GPU cycle" claim is the author's hope, not a measurement; no benchmark exists.]
3. Note the implementation split the author states: in Unreal, "maybe something I can setup an ignore value", while "sadly blender would need hardcoding."
4. Note the author's other current work, stated in the post: "Im making point plotting with images in vector fields", and a "solid hologram that doesn't use camera vectors", described as "a world vector" to which dimensions can technically be added "from 6 axis standard and more if I get creative". No hologram parameters are stated.

**Check**
- The check that would matter, a shader running in Blender or Unreal showing the filled object from a moving camera with no slicing, does not exist yet. The author's check so far is the volumetric-raystep view, which he himself calls unnecessary.

**Why**
A concept post that states its own missing piece (no shader code, no viewer) is more useful than a demo that hides it. The missing piece is named precisely: an ignore-value for the null-buried coordinate, in the shader, per engine.

### The human method, distilled

1. **Notice the accident.** The method was found while trying to make a highly accurate parallax with one slice; the author followed the accident instead of the plan.
2. **Remove the sampling instead of adding samples.** Sixteen parallax samples is the symptom; a continuous per-pixel z is the proposed cure.
3. **State the missing shader before the demo.** No code, no viewer, one named fix. The concept is not presented as a working tool.

**Depth status:** DEPTH-LIMITED. The concept, the input (normal map plus direction and depth), and the missing pieces are stated exactly by the author, but no shader code, no node setup, and no benchmark exists. What would reach FULL: shader code plus a moving-camera capture in Blender or Unreal. Report only; no skill. The watchlist row records it as a concept, not a working shader.

## 7. "fractal Kaleidoscope using Raylib | C | GLSL" (NazgulResebo)

Source: https://v.redd.it/zij0u9n4gu4i1 | r/GraphicsProgramming post 1y9p20d (score 27, 1 comment, AutoModerator rules notice only) | Posted 2026-11-30 19:41 ET | Creator: NazgulResebo | Duration: not stated in the scan output

Tools used: Raylib, C, GLSL (`#version 330`). The full shader is stated in the post. AI disclosure, author: "I used AI to understand the fractal then I coded my own version."

This audit reconstructs the exact shader from the code stated in the post. Every value below is copied from that code; no value is invented. The shader's core method is: split the screen into polar slices, run a sine-product fractal pattern inside each slice, colour it with a cosine palette, and animate both with time.

### Phase 1: Split the screen into slices with polar coordinates

**Do**
1. Compute normalized coordinates: `vec2 uv = gl_FragCoord.xy / 800; uv = uv - 0.5;` [Inference: the 800 divisor is a fixed resolution assumption in the stated code; the author does not discuss other resolutions.]
2. Compute angle and radius: `float angle = atan(uv.y, uv.x) * time * 0.3; float radius = length(uv);`
3. Set 3 slices: `float slices = 3; float size = pi * 2 / 3;` with `pi = 3.1416`.
4. Fold the angle into one slice and mirror it: `float internal_angle = mod(angle, size); internal_angle = abs(internal_angle - size / 2.0);`
5. Build the internal point: `vec2 internal_point = radius * vec2(cos(internal_angle) * radius, sin(internal_angle) * radius);`

**Check**
- The check is visual: 3 mirrored slices, like a pizza, each carrying the same pattern mirrored at the slice boundary. No screenshot measurement is stated.

**Why**
Polar folding turns one pattern into a kaleidoscope: the mirror at each slice boundary is what makes the symmetry, not extra geometry or extra draw calls.

### Phase 2: Run the fractal pattern inside each slice

**Do**
1. Use the well-known fractal-shader pattern the author names: `sin(x) * sin(y)`, inside each slice.
2. In code: `float pattern = sin(internal_point.x * time * 10 * 0.5) * sin(internal_point.y * time * 10 * 0.5);` That is `sin(x * time * 5) * sin(y * time * 5)` in reduced form; the reduced form is arithmetic on the stated code, not a separate value the author states.
3. Animate with time as a parameter in different parts of the shader, per the author's step list: time scales the angle by 0.3, scales the pattern by 5, and shifts the palette (Phase 3).

**Check**
- The pattern must animate and stay inside each slice. The author states the steps; no frame-rate or resolution check is stated.

**Why**
The sine product is the whole pattern: two sines multiplied give the interference-like fractal look without any texture or noise input. Time is the only input that changes.

### Phase 3: Colour with a cosine palette, shifted by time

**Do**
1. Use the palette function stated in the code:
```
vec3 palette(float t) {
  vec3 a = vec3(0.5, 0.5, 0.5);
  vec3 b = vec3(0.5, 0.5, 0.5);
  vec3 c = vec3(1, 1, 1);
  vec3 d = vec3(0.0, 0.33, 0.67);
  return a + b * cos(6.283185 * (c * t + d));
}
```
2. Colour the pixel: `vec3 c = palette(pattern + time * 0.5); color = vec4(c, 1);` with `out vec4 color;` and `uniform float time;`.

**Check**
- The palette must shift as time passes, so the colours animate with the pattern rather than staying fixed to it. No colour-space or output-format check is stated.

**Why**
A cosine palette gives smooth, periodic colour from a single scalar (the pattern value plus time). One function colours the whole screen; no texture lookup is needed.

### The human method, distilled

1. **Understand first, then code your own version.** The author's AI disclosure is the method: AI to understand the fractal, his own code after.
2. **State the steps before the code.** Slice, pattern, palette, time. The code follows the list, in the same order.
3. **One scalar drives everything.** Pattern value plus time feeds the palette; no extra inputs are needed.

**Depth status:** FULL. The complete shader, the tool stack, the step list, and the AI disclosure are all stated in the post. No transcript is needed: the code is the workflow. The only inference is the fixed-resolution note on the 800 divisor, labeled above. New skill candidate: see skill_library artifacts below (shader-recipe skill, exact code, no game-pipeline claim).

## 8. "Infinite grid shader I developed (free on GodotShaders)" (Apprehensive-Ad-9397)

Source: https://v.redd.it/ewc2azhkat4i1 | r/godot post 1y9jd95 (score 29, 1 comment, 1 retrieved) | Posted 2026-11-30 15:46 ET | Creator: Apprehensive-Ad-9397 | Duration: not stated in the scan output | Shader page: https://godotshaders.com/shader/infinite-grid-v1-0/ (linked in the post, not opened in this run)

Tools used: Godot (version not stated), a grid sprite, a transparency shader. No shader code, node name, or parameter is stated in the post text. The shader is free on GodotShaders, per the author.

This audit reconstructs only what the post states: two sentences of mechanism plus the link. The shader's core method, in the author's words, is: a grid sprite that follows the mouse and sticks to a fixed grid, plus a transparency shader that follows the cursor.

### Phase 1: Keep the grid fixed while the sprite follows the mouse

**Do**
1. Use a grid sprite that follows the mouse when it gets too far, "always sticking to a fixed grid". The author states the mechanism in one sentence; the distance threshold at which the sprite follows, the grid spacing, and the sprite size are not stated.
2. Add "a very simple transparency shader that follows the cursor". The shader code, the transparency rule, and any uniform name are not stated in the post.

**Check**
- The check is visual and is stated by the author only as the mechanism itself: the grid stays fixed while the sprite follows. No capture, measurement, or edge case is stated.
- The one retrieved comment asks how to make a spatial version of it. The author does not answer in the retrieved comments.

**Why**
A grid that sticks to fixed coordinates while its sprite follows the mouse is the editor-tool pattern: the grid is a reference, not a decoration. No further principle is stated, and none is invented here.

### The human method, distilled

1. **Two parts, one sentence each.** Grid sprite follows the mouse and sticks to the grid; transparency shader follows the cursor. That is the whole disclosure.
2. **Ship it free with a link.** The shader page is the deliverable; the post is the pointer to it.

**Depth status:** DEPTH-LIMITED. The mechanism is stated, but the shader code was not retrieved in this run (the GodotShaders page was not opened), so no code, parameter, or node is claimed. What would reach FULL: the shader code from the linked page plus a capture of the grid behaviour. Report only; the watchlist row records it as a free editor shader with code unretrieved. Do not pad this two-sentence post into a skill.

## Have-vs-need tables

Status key: HAVE means the repo inventory cites evidence for the tool or stage; PARTIAL means the repo has a weaker or manual version; NEED means the repo lacks it on the cited inventory evidence. Inventory sources are the 2026-09-26/27 audits cited in `references/*-pipeline-inventory.md`; no repo tree was re-inspected in this run, so no HAVE is claimed on new evidence.

### Aegis (primary)

| Tool/stage | Found in (video) | Status | Repo evidence | Recommendation |
|---|---|---|---|---|
| Agent-driven engine loop via MCPs plus fail-closed CLI playtests | 1 ThreeNative | NEED | No MCP-driven DCC loop in the inventory; P2 gap row stands | Watchlist, backlog. The pattern (agent fetches assets via MCP, plays its own build, fails closed) is the closest adjacent evidence for the P2 gap this run. Do not adopt the engine; borrow the loop shape for the foundry review stage |
| Built-in LOD, world streaming, asset streaming, mesh merge/instance | 1 ThreeNative | NEED | Inventory lists LOD generation in the foundry (`runtime/lods`) but no engine-side streaming or merge/instance stage | Watchlist. Adjacent context for the perf-budget gap only; no stated budgets to adopt |
| Mesh simplification behind a before/after render check, licence refusals, per-file licence paper trail | 1 ThreeNative | NEED | No mesh-refinement stage with deviation metrics in the inventory; no licence paper-trail stage stated | Backlog. The render check plus paper trail is a useful acceptance-mechanism pattern for intake; the deviation-metric gap remains open |
| Paint on first frame, LTX 2.5 carries edit, every step exports as a ComfyUI graph | 2 Paint a plate | NEED | No VFX plate stage in the foundry inventory | Watchlist. Post-production bucket only; no Aegis pipeline stage is replaced |
| Geometry Nodes data-viz extrusion from a cleaned density map | 3 Data viz (re-scan) | NEED | No Geometry Nodes stage in the foundry inventory | Skip for Aegis. Data-visualization recipe, not an asset-pipeline stage |
| MiniMax H3 i2v template workflow, start/end image pinning | 5 Steam Deck | NEED | No AI-video trailer stage in the inventory | Watchlist. Trailer bucket only; the fidelity failure is acceptance-spec evidence, not a tool to adopt now |
| Per-pixel vector-field parallax alternative, no slicing | 6 Not Parallax | NEED | No shader stage of this kind in the inventory | Skip. Concept only, no shader code exists |
| Fractal kaleidoscope GLSL shader, exact code | 7 Fractal | NEED | No such shader in the inventory | Skip. Shader-recipe evidence only; no pipeline use |
| Infinite grid shader, editor grid | 8 Infinite grid | NEED | No equivalent stated | Skip. Editor tooling; code unretrieved |

### 2d3d

| Tool/stage | Found in (video) | Status | Repo evidence | Recommendation |
|---|---|---|---|---|
| Blender 3D to Godot 2D character pipeline at runtime | 4 Mage Escape | PARTIAL | Inventory HAVE: projection painting onto fitted geometry, sprite render pipeline, 286 gdUnit4 cases. The 2d3d pipeline already does reference-driven 2D from 3D; what is missing is the dev-log detail | Watchlist. The linked dev log (not retrieved) may hold render settings worth comparing against 2d3d's projection path; retrieve it in a future run before claiming anything |
| Asset import validation gate (naming, dims, pivots, frame manifest, provenance) | 1, 4 | NEED | Inventory NEED, roadmap rec 9; no manifest or validation evidence in either audit | No change. ThreeNative's licence paper trail is a different kind of manifest and does not fill this gap |
| Production-conversion stage (retopo, UV, rig, LOD, compression) | 4 | NEED | Inventory NEED, roadmap rec 20; Mage Escape names no conversion step | No change. Gap stands |
| Godot shader recipes (fractal kaleidoscope, infinite grid) | 7, 8 | NEED | No equivalent shader recipes in the inventory | Watchlist. Fractal code is exact and reusable as a shader reference; grid code unretrieved |
| ThreeNative engine and MCP loop | 1 | NEED | 2d3d is Godot 4.7.2, Mobile renderer; no Three.js engine stage | Skip. Different engine; the MCP/playtest loop shape is the only transferable idea |

### Desktop City

| Tool/stage | Found in (video) | Status | Repo evidence | Recommendation |
|---|---|---|---|---|
| Shader-driven skyline fill | None | NEED | Inventory NEED; no equivalent, every building authored or generated | No change. Infinite grid (audit 8) is not a skyline fill |
| Geometry Nodes data-viz extrusion | 3 Data viz | NEED | Inventory HAVE: procedural authoring and Blender sprite render, but no Geometry Nodes data-viz stage | Skip. Data visualization, not a city-building stage |
| AI-vendor acceptance spec per asset type | 5 Steam Deck | NEED | Inventory NEED; human approval required, no written spec per asset class | Watchlist. The preserve-exact-design instruction plus observed button failure is a usable example of what a per-asset acceptance check looks like, but it is not a spec |
| Fractal / grid shaders | 7, 8 | NEED | No equivalent in the inventory | Skip. Not city systems |

### Solarempire

| Tool/stage | Found in (video) | Status | Repo evidence | Recommendation |
|---|---|---|---|---|
| Godot import validation gate plus re-measured export budgets | None | NEED | Inventory NEED; no Godot project exists yet, budgets are oracle budgets, ADR 0003 requires re-measuring | No change. No audited video validates into Godot or states an export budget |
| Rigging stage | 1, 4 | HAVE (Solarempire only) | Inventory HAVE: rigging stage present (`stages/rig.py`, `assetpipe/blender/rig.py`), unlike Aegis | No action. Neither audit adds a rig technique; do not let the Aegis rig gap be read as a Solarempire gap |
| Blender 3D to 2D pipeline detail | 4 Mage Escape | PARTIAL | Inventory HAVE: Blender stages including retopo, rig, uv, bake, lods, export | Watchlist. Same dev-log caveat as 2d3d; retrieve before claiming |
| MiniMax H3 i2v trailer workflow | 5 Steam Deck | NEED | No trailer stage in the inventory | Watchlist. Trailer bucket only |

## Watchlist trending

## Watchlist trending
- Paint a plate 1.12 (AINVFX, Apache 2.0, ComfyUI node pack + served page) (first seen 2026-11-30, status WATCH; seen again 2026-12-01)
- SeedVR2 upscale in ComfyUI Finish step (inside Paint a plate) (first seen 2026-11-30, status WATCH; seen again 2026-12-01)
- LTX 2.5 low-VRAM video tier (first seen 2026-10-09, status WATCH; seen again 2026-11-26, 2026-12-01) **TRENDING**
- SAM 3.1 tracking for character swaps (inside Soran't) (first seen 2026-11-30, status WATCH; seen again 2026-12-01)

The snippet above is pasted verbatim from the narrow re-run of `bin/trend_watchlist.py` (specific tool names only). Two corrections to the auto-match, applied by hand in `references/tooling-watchlist.md` and recorded there with bracketed notes:

- The SAM 3.1 character-swap match is NOT genuine. Paint a plate's matte "follows what SAM can track", version unstated, for matte tracking. That is a different use from Soran't's SAM 3.1 character-swap tracking. The row now carries a bracketed note saying so.
- The narrow run did not emit four other genuine or adjacent reappearances, which were annotated by hand with bracketed notes: AI video generation (genuine MiniMax H3 use, the i2v template workflow); MCP servers driving Blender/Unreal (adjacent only, ThreeNative's MCPs drive an owned engine, not a DCC); Rapier physics (genuine Rapier use in ThreeNative); and the Blender Geometry Nodes data-visualization row (same video re-scanned, corroboration only).
- An earlier broad run of the same script with generic terms ("ComfyUI", "Godot", "Three.js", "MCP", "Blender shader") annotated dozens of unrelated rows with false "seen again 2026-12-01" marks. That run's changes were reverted in full from the pre-run backup before the narrow re-run. No false annotation from the broad run remains in the watchlist. The narrow run's snippet is the only auto-generated trending output for this run.

Genuinely new watchlist additions this run (append-only, 6 rows): ThreeNative engine; per-pixel vector-field parallax alternative (concept only); infinite grid shader (code unretrieved); fractal kaleidoscope GLSL shader (exact code); Mage Escape 3D-to-2D character pipeline (thin evidence); MiniMax H3 i2v template workflow with start/end images (distinct from character-swap rows).

## Gap recommendations

1. **Borrow ThreeNative's fail-closed playtest loop for the foundry review stage (P2 MCP gap, Aegis).** What it replaces or unblocks: the current review stage renders and votes, but no agent plays the built thing and fails the run on it. Concrete next step: write the loop shape (agent presses real keys on the real build, checks game state, HUD, screenshots, and frame time, fails closed) into the P2 gap's design note, without adopting ThreeNative or its engine. Do not claim the gap is filled: no DCC is driven.
2. **Use the Paint a plate export folder as the template for chained-graph deliverables (acceptance-spec gap, Aegis).** What it replaces or unblocks: an export that is only a video or image, with no re-runnable graph. Concrete next step: require every chained AI step to ship its graph file plus a model list beside its outputs, as frame 7 of the deep dive shows (`*_comfy_graph.json`, `*_models.md`). The existing skill's run-manifest gate already points this way; the folder layout is the concrete form.
3. **Retrieve the Mage Escape dev log before any 2d3d or Solarempire claim (production-conversion gap, 2d3d).** What it replaces or unblocks: guessing at Blender render settings for the 3D-to-2D path both repos already have in weaker or different forms. Concrete next step: a future run downloads or caption-checks UaDWSiajT7o and compares its stated settings against 2d3d's projection pipeline and Solarempire's Blender stages. No claim is made from the link alone in this run.
4. **Keep the MiniMax H3 button failure as the acceptance-spec worked example (acceptance-spec gap, Aegis).** What it replaces or unblocks: a spec written only as "preserve the design", with no failure case. Concrete next step: record the failure (two-bar top-right button not conformed despite an explicit preserve instruction and start/end images) in the acceptance-spec design as the kind of named-detail check a spec must contain. One failure does not make a spec.
5. **Do not chase the parallax concept or the grid shader until code exists (no gap).** What it replaces or unblocks: nothing in any repo. Concrete next step: none this run. The parallax author has no shader code, and the grid shader's code was not retrieved. Both stay on the watchlist as concepts, not as adoptions.

## Explicit non-goals

Tools and posts found but correctly skipped, with one-line reasons:

- Volumetric clouds in Godot (r/godot, stankuslee, score 1898, 145 comments): post text is one line ("Been playing around with volumetric clouds in Godot..."), comments were unretrievable (Arctic Shift 422, PullPush 429), so no shader, parameter, or technique can be stated without inventing it. Not deeply analyzed.
- Intel XeGTAO ambient occlusion port to Godot 4.7 (r/godot, SunwardWinds, score 165): promising Godot rendering technique, but below the top-8 cutoff and no comment evidence was retrieved. Not deeply analyzed.
- 1,200 rigged NPCs with individual pathfinding and physics in a Three.js engine (r/threejs, Gloomy-Detective-922): crowd-scale claim with no technique, parameter, or code stated in the snippet. Not deeply analyzed.
- Seamless 360 environments from 4 images in ComfyUI (r/comfyui, o0ANARKY0o, score 22): workflow link to Google Drive, not opened; no workflow detail in the snippet. Not deeply analyzed.
- Gemini Neon VFX with pure code, 600 effects re-done (r/aigamedev, Thicthor96): showcase claim with a cost mention and no code, parameters, or pipeline stated in the snippet. Not deeply analyzed.
- YouTube: peppermint candy, 3D pie chart, Batch Renamer, candy canes, ChatGPT ComfyUI frontend, cloth pinning, MiniMax H3 Image guide, VIBE Code Custom ComfyUI Nodes, MOSS Image, glitch render, Blender Fund advocacy videos: scanned only (title, channel, description snippet, caption check where attempted). No download allowance remained after audits 2 and 3, and no workflow is claimed from a description snippet alone. The pie-chart video is the same Ryan King series as audit 3 and was already watchlisted 2026-11-30.
- Per-pixel parallax shader (audit 6) and infinite grid shader (audit 8): audited and reported, but no skill was created, because no shader code exists or was retrieved. Padding either into a skill would invent the workflow.
- Data-visualization video (audit 3): audited as a re-scan corroboration, but no new skill, because the fuller 2026-11-26 skill already exists.

## skill_library artifacts

Staged in `~/workspace/video-tooling-scout-public/` (publishing route per the skill, step 8; push and verification are recorded in the Evidence section below):

New skills (3), each with frontmatter name/description, Purpose, Source with URL, Tools used, phases with Do/Check/Why, human method distilled, Depth status:

- `engine-runtime/threenative-vibe-code-threejs-engine` (audit 1, FULL on post-text evidence; new tool, no existing skill)
- `ai-video/minimax-h3-i2v-template-start-end-images` (audit 5, PARTIAL; variant, distinct from the character-swap H3 skills: identity pinning by end image, not by LoRA or reference module; cross-linked to the character-swap rows, existing skills untouched)
- `materials-shaders/fractal-kaleidoscope-raylib-glsl` (audit 7, FULL; exact shader code, no game-pipeline claim)

Expanded skill (1):

- `ai-video/paint-a-plate-comfyui-vfx` (audit 2): expanded in place with the 2026-12-01 frame evidence (app version 1.11.32, fluid-shot timing and node counts, plate formats, matte-strategy panel, export folder layout, download and frame-review status). Frontmatter description and Depth status updated to record the frame review; no invented model names, node settings, or OCIO values added. Existing skill kept in its current category.

Report-only, no skill: audit 3 (re-scan corroboration of an existing fuller skill), audit 4 (DEPTH-LIMITED, dev-log video not retrieved), audit 6 (DEPTH-LIMITED, no shader code exists), audit 8 (DEPTH-LIMITED, shader code not retrieved).

Full report published to `docs/scout-reports/have-vs-need-2026-12-01.md` in the same staging tree, with the `docs/scout-reports/README.md` index updated. New watchlist rows synced into the repo mirror's `video-tooling-scout/references/tooling-watchlist.md`. New skill rows added to the grouped table in `skills/README.md` under their categories, and the root README skill/category counts updated (chronological prose not added, per the 2026-10-20 rule).

## Evidence and working files

- Reddit scan (38 video posts, proceduralgeneration 429 warning line before the JSON): `hidden_files/scout-2026-12-01/reddit.json` (also saved as `hidden_files/scan-2026-12-01.json`).
- YouTube first scan (SSL failure, all 11 channels): `hidden_files/scan-youtube-2026-12-01.json`.
- YouTube re-scan after the CA refresh (15 videos, 0 warnings): `hidden_files/scout-2026-12-01/youtube2.json` (also saved as `hidden_files/scan-youtube-2026-12-01-retry.json`).
- Full post texts for 7 audited Reddit posts (Arctic Shift, vfx post retried after a 422): `hidden_files/scout-2026-12-01/fulltext.json` (also saved as `hidden_files/fullposts-2026-12-01.json`); the Paint a plate post text is in `hidden_files/scout-2026-12-01/paintaplate-post.json`.
- Comment fetches for the top 8 Reddit posts (Arctic Shift, 800-character truncation per comment; volumetric-clouds post errored, see above): `hidden_files/comments-2026-12-01.json`.
- YouTube caption checks (oEmbed only, bot wall, no captions, no duration) for the Paint a plate deep dive, the Mage Escape dev log, and 5 YouTube channel videos: `hidden_files/yt-6uVHvw6gsC8.json`, `hidden_files/yt-UaDWSiajT7o.json`, `hidden_files/yt-4wkS86ML72E.json`, `hidden_files/yt-Rm4btmX9MtM.json`, `hidden_files/yt-XAVciuSRUa0.json`, `hidden_files/yt-kXZCGml0th0.json`, `hidden_files/yt-FQ3UCKR6Ty8.json`.
- Media downloads and frames: Paint a plate deep dive, `~/workspace/custom-skills/local-video-tooling-scout/work/6uVHvw6gsC8/media.mp4` (98 MB, 3,778 s) plus 12 frames read directly; data-visualization tutorial, `~/workspace/custom-skills/local-video-tooling-scout/work/4wkS86ML72E2/media.mp4` (43 MB, 1,479 s) plus 12 frames read directly. The pre-existing `work/4wkS86ML72E/` folder from the 2026-11-26 run was left untouched; this run used the `4wkS86ML72E2` folder to avoid overwriting it.
- Watchlist before this run's annotations: `hidden_files/scout-2026-12-01/watchlist-before.md`.
- Trend snippet as generated (narrow run): `hidden_files/scout-2026-12-01/trend-snippet.txt`. The broad first run's false annotations were reverted from the backup before the narrow run; see the Watchlist trending correction above.
- YouTube recovery: the first scan failed on all 11 channels with SSL CERTIFICATE_VERIFY_FAILED (self-signed certificate, sandbox egress proxy MITM). The current Hatch egress CA (SHA256 fingerprint 6C:DB:CC:38:EC:F9:CB:64:4C:E2:27:08:A2:46:A5:76:29:B5:57:27:32:7B:30:29:09:4C:7B:27:10:63:3C:41) was verified absent from the video-summarizer venv's certifi bundle, appended from `/usr/local/share/ca-certificates/hatch-egress-ca.crt` to that bundle and to the local-video-summarizer venv's bundle, the saved CA copy at `~/workspace/custom-skills/local-video-summarizer/.venv/hatch-egress-ca.pem` refreshed, and the re-scan then returned 15 videos with zero warnings.
- No media download hit an approval gate. No Whisper model download was attempted. No live browser, no posts, comments, or votes anywhere in this run.
