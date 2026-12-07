# Video tooling scout: have-vs-need — 2026-12-07

Run: daily-video-tooling-scout, Mon 2026-12-07 08:18 ET. Depth mode:
`pre-approved`, max 2 media downloads (enabled by Ehsan 2026-09-27).
Window: last 2 days of Reddit posts (Dec 5–7, 2026); YouTube 14-day
channel window. No live browser used anywhere in this loop.

## Gap alerts

**1. GameAssetStudio export validation (288 automated checks + schema-validated
engine packs) → aegis P1 "Automated engine import validation gate" AND 2d3d P1
"Asset import validation gate".** The top post this run is a 100% local 2D
asset studio whose Godot 4 `.tres` SpriteFrames export passes 288 automated
checks, whose packs are schema-validated, and whose Godot live-sync addon
verifies files by SHA-256 with lossless `.png.import` sidecars. That is the
check-before-it-lands pattern both P1 gaps describe: aegis ("asset lands
in-engine unchecked") and 2d3d (naming, dimensions, pivots, frame-manifest
consistency, provenance). Status: the fix artifacts for both gaps are already
FIX PREPARED (2026-10-21, not yet landed in the repos). This run adds worked
evidence for the pattern, not a new fix to write. No new action beyond
landing the prepared fixes. Audit 1.

Explicit non-fills from the same post: its "modular layered rigs" are 2D
layered rigs, not the aegis P1 3D rigging/retarget stage; its 126-tool MCP
server drives the asset studio, not Blender/Unreal, so it is adjacent to the
P2 MCP-driven DCC loop, not a fill; its 288 checks enforce acceptance
criteria but no written AI-vendor acceptance spec was published, so the
aegis P1 acceptance-spec gap is not filled either.

No other extracted tool matches a P1/P2 gap by keyword or by meaning this
run: GSL 2.0 is not the desktop-city shader skyline-fill gap; the Dawn
procedural planet is not the solarempire Godot import-validation gate;
Filmworkbench is not the MCP-driven DCC loop (it drives ComfyUI/H3, not a
DCC); the Devonian sine-water render is not mesh compression or a
production-conversion stage; Z-Image/Wan/SeedVR2 is not mesh refinement.

## Videos scanned

- **Reddit:** 18 video posts across 23 subreddits (unity, unrealengine,
  godot, threejs, GraphicsProgramming, blender, houdini, substance3d,
  photogrammetry, gameassets, topology, aigamedev, comfyui, vibecoding,
  technicalart, proceduralgeneration, vfx, RealTimeVFX, shaders,
  VoxelGameDev, Simulated, 3Dmodeling, gamedev), min score 20, via Arctic
  Shift. 2-day window. Two posts needed range-bracketed re-fetches after
  the first Arctic query missed them (1yep6r6: the 100-post cap cut off
  just before it; 1yed9jd: a transient HTTP 422 on the first query).
- **YouTube:** 11 verified channels scanned; 14 videos inside the 14-day
  window. First attempt failed on all 11 channels with SSL
  CERTIFICATE_VERIFY_FAILED (the sandbox egress CA had rotated: the saved
  copy's fingerprint no longer matched the live CA). The current Hatch
  egress CA was refreshed from
  `/usr/local/share/ca-certificates/hatch-egress-ca.crt` into both
  yt-dlp venv certifi bundles and the saved copy, and the re-scan returned
  14 videos with zero warnings.
- **Deeply analyzed:** 8 (the cap). Depth-escalation usage: 1 download
  attempted, 1 succeeded (the already-skilled clouds tutorial, frame
  verification only; see Re-scans), 0 skipped, 0 approval gates hit. The
  second allowance was unused: the other 7 audits are native Reddit clips,
  where no media download applies.

## Deeply analyzed videos

| # | Title | Creator / channel | URL | Duration | Depth |
|---|-------|-------------------|-----|----------|-------|
| 1 | Open-sourced my 100% local 2D Game Asset Studio (MIT) — blank prompt to 4-dir HD walk cycles & validated Godot 4 / Unity packs on a single 16 GB GPU | AdministrativeFlow68 / JaySpiffy (r/aigamedev) | https://v.redd.it/d7df07en716i1 | native clip | PARTIAL |
| 2 | Bubble Portals: procedural splats, per-splat physics, and live portals between 3DGS scenes in Three.js | PropertyPleasant4993 (r/threejs) | https://v.redd.it/lulw55ohg16i1 | native clip | PARTIAL |
| 3 | I made 20 three-minute films with MiniMax H3 in ComfyUI. Here’s the chat-driven workflow I used. | Eastern-Ad9515 (r/comfyui) | https://v.redd.it/l92o1xw8ps5i1 | native clip | PARTIAL |
| 4 | H3MD Character Sheet Designer: one reference photo to a full character sheet with Qwen Image 2.1 (free, open source, ComfyUI node) | ReferenceFluffy6159 (r/comfyui) | https://v.redd.it/qwsie5prqz5i1 | native clip | PARTIAL |
| 5 | Procedural planet, 900k trees per frame, nothing stored | project_nervland (r/proceduralgeneration) | https://v.redd.it/pysm5iyyv36i1 | native clip | DEPTH-LIMITED |
| 6 | A Devonian pool diorama, drawn in Three.js | evorjh (r/threejs) | https://v.redd.it/rv8w0tzl5u5i1 | native clip | PARTIAL |
| 7 | Audio-reactive visualizer for my track: Z-Image → Wan 2.2 → SeedVR2, played live in TouchDesigner | fredremotion / Remotion (r/comfyui) | https://v.redd.it/whxdxjx5js5i1 | native clip | PARTIAL |
| 8 | Three months of making a typing shooter with AI | Bright-Management-27 (r/aigamedev) | https://v.redd.it/pd116vxud16i1 | native clip | PARTIAL |

## 1. "Open-sourced my 100% local 2D Game Asset Studio (MIT)" (AdministrativeFlow68)

Source: https://www.reddit.com/r/aigamedev/comments/1yep6r6/ | r/aigamedev post 1yep6r6 (score 71, 7 comments) | native Reddit clip (not frame-reviewed) | GitHub: https://github.com/JaySpiffy/GameAssetStudio (MIT)

Tools used: Docker + ComfyUI (100% local, zero cloud APIs); Qwen-Image-Edit; Wan 2.2; MiniMax H3; WSOLA; BiRefNet; Godot 4; Unity 2D; LDtk; Tiled; Aseprite; a 126-tool local MCP server. Hardware: 16 GB RTX 5070 Ti for the demo run; NVFP4 on RTX 50-series, GGUF Q4/Q6 + FP8 Wan 2.2 fallback on RTX 30/40-series 12–24 GB cards.

This audit reconstructs the exact workflow shown in the video, step by step, so another agent can follow the same process. Every phase has three parts: **Do** (the action), **Check** (how the human verifies it), and **Why** (the principle). The video's core method is: generate the turnaround and the motion from one prompt, then prove the export with automated checks before it touches an engine.

### Phase 1: Start from a blank prompt, on one 16 GB GPU

**Do**
1. Type a blank prompt for a new character (demo: a medieval knight, 38.6 s).
2. Run everything locally in Docker + ComfyUI. No cloud APIs, no monthly subscriptions.

**Check**
- Total GPU time for the demo end-to-end run: 5 m 12 s on the 16 GB RTX 5070 Ti. If a step needs the cloud, the premise is broken.

**Why**
The studio's claim is locality: one GPU, no paywall. The timed run is the proof, not the feature list.

### Phase 2: Build the 4/8-direction turnaround

**Do**
1. Hand the generated character straight into the 4/8-Dir Studio (4 m 33 s): Qwen-Image-Edit generates the S/E/N/W views, Auto-Mirror derives W from E, and 8 real Wan 2.2 neural idle/walk clips supply the motion.
2. Preview all 4 directions live.

**Check**
- The author's stated failure modes are the checks: consistent 4/8-direction turnarounds, non-wobble walking animations with locked scale, clean alpha cutouts without losing sparks/weapons. A turnaround that wobbles or drops a weapon in the cutout fails.

**Why**
"Generating a single cool sprite is the easy part." Consistency across directions and locked scale are what make a sprite walkable instead of merely pretty.

### Phase 3: Refine in the Refine Workbench

**Do**
1. Use the Refine Workbench: OKLab pixel quantization, 1 px outlines, a pixel editor, and 2D normal/roughness/emissive maps.
2. Clean cutouts with the spark-safe BiRefNet cutout cleanup (author's offer to explain it under the hood; no parameters published in the post).

**Check**
- Sparks and weapons must survive the cutout. A clean edge that eats a spark is a fail, per the author's own criterion.

**Why**
Cutout cleanup is where generated sprites usually lose their small bright details. Naming the failure mode (sparks) is what makes the check specific.

### Phase 4: Export schema-validated engine packs

**Do**
1. Export a schema-validated Godot 4 `.tres` SpriteFrames pack (288 automated checks).
2. Export Unity 2D packs the same way, plus LDtk, Tiled, and Aseprite outputs.
3. Use the Godot 4 live-sync addon: `res://` SHA-256 sync plus lossless `.png.import` sidecars.

**Check**
- 288 checks pass on the export. The SHA-256 sync is the check that what the engine sees is what the studio exported.

**Why**
Validation at export is the import gate moved upstream: the engine never receives an unchecked pack. This is the pattern behind gap alert 1.

### Phase 5: Choose the video backend, with synced audio

**Do**
1. Pluggable Local Video Backends (v1.2.0): Wan 2.2, native MiniMax H3 plus WSOLA-retimed 32 kHz synced stereo audio straight onto the animation timeline, or any custom ComfyUI Export (API) video workflow JSON dropped in.
2. Generate the other asset classes the same way: 47-tile autotiles, isometric diamonds, UI kits / layout builder, hero sprites, pose kits, modular layered rigs.

**Check**
- Audio must land synced on the animation timeline at 32 kHz (WSOLA retiming). A backend swap must not require rebuilding the studio: a workflow JSON is the whole integration.

**Why**
Backends are swappable; the studio is the constant. Audio synced to the timeline is what makes a walk cycle a finished animation instead of a silent loop.

### The human method, distilled
1. **One prompt in, one validated pack out.** The studio owns the middle.
2. **Consistency is the product:** locked scale, no wobble, sparks survive.
3. **Checks at export, not at import:** 288 checks and a SHA-256 sync before the engine sees anything.
4. **Local is a constraint, not a preference:** one 16 GB GPU, hardware fallback by card generation, no cloud.

Criticism to carry (commenter pupford): the second and third links in the post (the demo links) return "Not Found". The repo link itself is stated in the post text. Author's getting-started tip (comment): "stick to Simple Mode at the top right, generate a character in Hero Sprites (it auto-removes the background for you), and click 4/8-Dir right on the result card."

**Depth status:** PARTIAL (full post text + 7 comments; no frame review of the native clip; the repo, the two-phase Wan 2.2 VRAM hand-off, and the BiRefNet cleanup internals were not inspected).

Skill: `automation/game-asset-studio-local-2d-packs` (new).

## 2. "Bubble Portals: procedural splats, per-splat physics, and live portals between 3DGS scenes in Three.js" (PropertyPleasant4993)

Source: https://www.reddit.com/r/threejs/comments/1yeq74u/ | r/threejs post 1yeq74u (score 103, 15 comments) | native Reddit clip (not frame-reviewed) | Demo: https://gaussian-splat-lite-preview.vercel.app/examples/#bubble-portals | GitHub: https://github.com/WilliamLiu-1997/Gaussian-Splat-Lite

Tools used: Gaussian Splat Lite (GSL) 2.0 (open source, three.js, WebGPU + WebGL2); shader modifiers. No three.js version stated.

This audit reconstructs the exact workflow shown in the video, step by step. Every phase has three parts: **Do**, **Check**, and **Why**. The video's core method is: make the bubble out of splats, give every splat physics, and render the destination scene through the bubble as a live portal.

### Phase 1: Build the bubble from procedural splats

**Do**
1. Render the bubble's rim, halo, and sparks as procedural Gaussian splats, about 15K total (author, comments).
2. Update every splat's position, scale, rotation, colour, and opacity every frame with GSL 2.0 shader modifiers.

**Check**
- Rim, halo, and sparks must all be splats, not meshes or sprites: the shader-modifier update is what moves them.

**Why**
If the bubble is splats, the same per-splat machinery that renders the scene also animates the portal. One representation, two jobs.

### Phase 2: Inflate in three pulses with a spring model

**Do**
1. Inflate the bubble in three pulses.
2. Drive the deformation with a spring model: it stretches as it darts, flattens on impact, wobbles as it settles.
3. Let GSL shader modifiers make the rim and halo splats follow the deforming film; thin-film interference gives the halo its shifting colours.

**Check**
- Dart, impact, settle: stretch, flatten, wobble must each read. A bubble that only scales is not this workflow.

**Why**
Three pulses plus a spring is what makes inflation read as a physical film instead of a growing sphere.

### Phase 3: Give each spark per-splat physics

**Do**
1. Each spark is a procedural splat that lags slightly behind the bubble's motion, so quick darts leave short trails.
2. On popping: three holes open in the film and grow until they merge; each spark breaks away as the tear reaches it, then slows under drag and falls under gravity.

**Check**
- The pop must show three holes growing and merging (commenter Any-Session-737: this is the detail that "sells the bubble as a physical object, not just a portal mask"). Sparks must trail, tear off, drag, and fall in that order.

**Why**
The tear sequence is the physics proof: a mask would just disappear, a film tears.

### Phase 4: Render the destination live through the portal

**Do**
1. Render the destination scan to a texture first, so the two scenes are sorted separately, with a sphere clip that drops destination splats in front of the exit; draw the rim and particles in both views so they line up at the portal edge (author, comments).
2. Use the same eye-position mapping for the preview and the crossing, so perspective lines up while strafing sideways through the opening.
3. Keep the extra pass cheap: crop the destination preview to the bubble's screen-space bounds, cap it at 400K splats, skip the preview pass once the bubble's bounds are off-screen.

**Check**
- Walk through sideways and strafing: the perspective must stay lined up. A hard sphere clip leaves a visible travelling edge where a splat centre sits just behind the exit (commenter plus2link); the author's clip is hard, by centre, at the far side of the exit, and the fade-band fix plus2link proposes ("fading opacity over a thin band around the clip surface") is acknowledged by the author as "worth trying", not implemented in the evidence reviewed.

**Why**
Sorting the scenes separately is what keeps two splat clouds from fighting over depth. Cropping to screen bounds is what keeps the second render affordable.

### The human method, distilled
1. **One representation:** splats for the scene, splats for the portal.
2. **Physics in the tear:** three holes, merging, drag, gravity.
3. **Sort separately, clip hard, crop the pass.** And note the open edge case: the fade band.

Open issues from the thread: a mobile-platform bug was found and fixed during the thread; an M4 iPad failure was reported (other examples work) and was unresolved in the retrieved comments.

**Depth status:** PARTIAL (full post text + 15 comments; no frame review of the native clip; GSL 2.0 is still in development per the author).

Skill: `engine-runtime/gaussian-splat-lite-bubble-portals` (new).

## 3. "I made 20 three-minute films with MiniMax H3 in ComfyUI" — Filmworkbench (Eastern-Ad9515)

Source: https://www.reddit.com/r/comfyui/comments/1ydqhw7/ | r/comfyui post 1ydqhw7 (score 32, 3 comments) | native Reddit clip (not frame-reviewed) | Repo: https://github.com/martinsommer3-oss/Filmworkbench

Tools used: Claude Code or Codex (agent); MiniMax H3 locally in ComfyUI; pi-H3 1.5 (fast mode). Hardware: RTX 5090. No ComfyUI version stated.

This audit reconstructs the exact workflow shown in the video, step by step. Every phase has three parts: **Do**, **Check**, and **Why**. The video's core method is: describe the film in plain English, let the agent plan and generate, and decide after the first cut.

### Phase 1: Brief in plain English, plan in the agent

**Do**
1. Open the Filmworkbench folder in Claude Code or Codex and give a brief, e.g. "Make a three-minute horror film about a woman who trades places with her portrait."
2. The agent plans the shots, writes the prompts, runs MiniMax H3 locally in ComfyUI to generate picture and sound, then cuts the clips together.

**Check**
- The repo's scene recipes, reference images, and ComfyUI graphs must be inspectable: the workflow is the deliverable, not just the films.

**Why**
The human's job is the decision, not the prompting: the agent does the mechanical generation so the human can judge the cut.

### Phase 2: Plan each clip's end around the next clip's start

**Do**
1. For a conversation: open wide showing both people, move in for their lines, then come back out before the clip ends, so when H3 continues from there it can see who is standing where.
2. Use the repo's scene recipes for recurring setups.

**Check**
- Continuity is judged at the join: people and props must stay in the right places across the cut. The author names the failure mode: action is harder, "especially when the camera cuts to the other side of a room and the people and props all need to stay in the right places."

**Why**
H3 continues from what it can see. A clip that ends on a close-up gives the next clip no geography; a clip that ends wide hands it the room.

### Phase 3: Pick a mode, and stop after the first cut

**Do**
1. Fast mode: pi-H3 1.5 at 768p; a finished three-minute film takes around 1–2 hours.
2. Quality mode: render a first pass, upscale and refine the shots to 1080p, keep the audio from the first pass; a film takes around 4–5 hours including planning and review.
3. Ask the agent to stop after the first cut so the human can decide what needs another take.

**Check**
- Dialogue-heavy drama is the author's most reliable genre. Action and reverse angles are the known weak spots; judge those first.

**Why**
The first-cut stop is the review gate: generation is cheap, judgement is the scarce resource, and the gate is placed where judgement changes the most.

### The human method, distilled
1. **Brief, don't prompt.** The agent plans shots and writes prompts.
2. **End wide.** The next clip inherits its geography from the last frame.
3. **Stop after the first cut.** Decide, then re-take.
4. **Drama first, action last.** Reliability follows the genre.

Corrections to carry (commenter purelawan, unanswered in part): run a speech-to-text pass on every clip and mute or trim hallucinated lines on shots that should be silent ("H3 will happily invent extra lines"); on a 5090, keep a fixed still per shot rather than chaining from the previous clip: it costs smooth transitions but faces stop drifting over 20+ shots. Whether pi-H3 1.5 holds faces better than the base model was asked and not answered in the retrieved comments.

**Depth status:** PARTIAL (full post text + 3 comments; no frame review; the repo and example films were not inspected).

Skill: `ai-video/filmworkbench-chat-driven-h3-films` (new).

## 4. "H3MD Character Sheet Designer" (ReferenceFluffy6159)

Source: https://www.reddit.com/r/comfyui/comments/1yeih84/ | r/comfyui post 1yeih84 (score 52, 0 comments) | native Reddit clip (not frame-reviewed) | GitHub (AGPL-3.0): https://github.com/1113800942/ComfyUI-H3MD-Character-Sheet-Designer | Civitai: https://civitai.com/models/3076073

Tools used: ComfyUI node (one node, point-and-click panel); Qwen Image 2.1 with the official prompt enhancer; VOSR2 or SeedVR2 for 4K upscale; H3 RefMod export for MiniMax H3. No ComfyUI version or VRAM figure stated.

This audit reconstructs the exact workflow shown in the video, step by step. Every phase has three parts: **Do**, **Check**, and **Why**. The video's core method is: one photo in, one full character sheet out, with expressions tuned after generation without another GPU run.

### Phase 1: Load one face photo, assign roles

**Do**
1. Load a face photo into the single ComfyUI node.
2. Give each loaded picture a role: face, outfit, background, or prop; "take a whole outfit or just one piece."
3. Pick a layout; a plain sentence is enough as a prompt (Qwen Image 2.1 + official prompt enhancer).

**Check**
- The sheet must be built from the roles assigned: a prop picture must not become the face. Role assignment is the control; the sentence prompt is deliberately minimal.

**Why**
Roles separate identity from wardrobe from setting, so one photo can drive a sheet without the model blending them together.

### Phase 2: Build the sheet

**Do**
1. Build the sheet from the chosen layout: turnarounds, hero view + 4 cells, head grids, full-body views, expressions, and close-ups.
2. Use the pose library for full-body cells.

**Check**
- Every cell type in the layout must be present: turnaround, hero + 4, head grid, full-body, expressions, close-ups. A missing cell type is an incomplete sheet, not a style choice.

**Why**
A character sheet is a specification: each view answers a different downstream question (identity, proportion, expression, detail).

### Phase 3: Tune expressions without a GPU rerun

**Do**
1. Apply the 16 micro-expression sliders to the result; they apply "with no GPU rerun."
2. Work at the 2 / 8 / 25-step speed tiers; reroll one cell, or rerun one cell with a new prompt.

**Check**
- A slider change must not cost a generation: if it triggers a rerun, the tool is not doing what it claims. A bad cell is fixed cell-by-cell (reroll/rerun), never by regenerating the whole sheet.

**Why**
Expressions are the most-iterated part of a sheet. Making them free to tune is what makes the sheet finishable.

### Phase 4: Upscale and export as a RefMod

**Do**
1. Work at 720 to 1440, then 4K upscale with VOSR2 or SeedVR2.
2. Export as an H3 RefMod for MiniMax H3. The tool belongs to the H3MD family; H3MD Director makes 2–3 minute MiniMax H3 videos from these sheets.

**Check**
- The export must be a RefMod the H3 workflow accepts: the sheet's job ends when H3 can use it as identity reference.

**Why**
A sheet that cannot leave the node is a picture, not an asset. RefMod export is the handoff to video.

### The human method, distilled
1. **Roles before prompts.** Assign face/outfit/background/prop, then write one sentence.
2. **Tune expressions for free.** Sliders, no rerun.
3. **Fix one cell, never the sheet.**
4. **Export the identity.** RefMod is the deliverable.

**Depth status:** PARTIAL (full post text, 0 comments; the two tutorial videos, repo, and Civitai page were not inspected; no independent verification of any claim). Same author/family as the H3MD Expression Studio skill (2026-11-26); this is a distinct tool (sheets, not expressions).

Skill: `ai-video/h3md-character-sheet-designer` (new).

## 5. "Procedural planet, 900k trees per frame, nothing stored" (project_nervland)

Source: https://www.reddit.com/r/proceduralgeneration/comments/1yeyypf/ | r/proceduralgeneration post 1yeyypf (score 37, 5 comments) | native Reddit clip (not frame-reviewed) | Tutorial (not summarized): https://youtu.be/72vK_TkI1Ho

Tools used: own engine in C++ on WebGPU; Google Dawn library for the native build; emscripten for the WASM build. No engine name or version stated.

This audit reconstructs the exact workflow shown in the video, step by step. Every phase has three parts: **Do**, **Check**, and **Why**. The video's core method is: rebuild the forest from a hash every frame instead of storing it.

### Phase 1: Rebuild trees from density tiles and a hash, every frame

**Do**
1. Derive every tree from density tiles plus a hash, rebuilt every frame. Nothing is stored.
2. Draw about 900K trees at most at a time, out of a whole planet that is forested: roughly 3.5 trillion trees in total (author's figures).

**Check**
- The same view must rebuild the same trees every frame: determinism is the check, since there is no stored data to compare against. A tree that moves between frames is a hash or tile bug.

**Why**
Storage is the bottleneck at planetary scale. A hash is cheaper than 3.5 trillion stored trees, and rebuilding trades memory for compute on every frame.

### Phase 2: Draw the forest as impostors

**Do**
1. Draw trees as impostors. Author's distinction (comments): "There are no billboards here: I'm using impostors (but yeah: I guess we could argue this is still some kind of billboard in the end)."

**Check**
- Impostors must hold up as the camera moves: the author's own caveat is the check to run, not a claim to accept.

**Why**
900K full tree meshes per frame is not the budget; impostors are the representation that makes the count affordable.

### Phase 3: Ship one engine to native and to the web

**Do**
1. Build natively on Google Dawn (author: Dawn is the C++-suitable library; WGPU is the Rust one with C bindings).
2. Compile the same engine to WASM with emscripten.

**Check**
- Native and WASM builds must show the same forest: the hash rebuild is shared, the platform layer is not.

**Why**
One deterministic forest, two targets. The platform choice (Dawn vs WASM) must not change what grows where.

### The human method, distilled
1. **Hash, don't store.** Density tiles plus a hash are the forest.
2. **Impostors are the budget.** 900K drawn is an impostor count, not a mesh count.
3. **Trees are ugly for now.** The author's own next step is a better tree designer; the system is proven, the art is not.

**Depth status:** DEPTH-LIMITED. Full post text (407 characters) + 5 comments; the linked tutorial video was not summarized, no code was inspected, and no tree-designer, density-tile, or hash details beyond the author's summary are recoverable. A media download of the tutorial would add the implementation detail this audit lacks.

Skill: `procgen-worlds/hash-rebuilt-procedural-forest-planet` (new, labelled DEPTH-LIMITED in the skill).

## 6. "A Devonian pool diorama, drawn in Three.js" (evorjh)

Source: https://www.reddit.com/r/threejs/comments/1ydxgf6/ | r/threejs post 1ydxgf6 (score 419, 37 comments; 25 retrieved) | native Reddit clip (not frame-reviewed)

Tools used: three.js; Tripo (animal models); Claude Code (code written with it). No three.js version stated.

This audit reconstructs the exact workflow shown in the video, step by step. Every phase has three parts: **Do**, **Check**, and **Why**. The video's core method is: render offline, frame by frame, with water made from a sum of sine waves and light sampled on a fixed pattern.

### Phase 1: Model the animals, write the code with an agent

**Do**
1. Take the animal models from Tripo.
2. Write the code with Claude Code. The author offers to share how any part works.

**Check**
- The models are Tripo outputs, not hand-modelled: judge them as generated assets (see the Tripo watchlist note: image-to-3D only, no rigging claimed).

**Why**
Generated models plus agent-written code is the production route here; the craft is in the water and light math, not the modelling.

### Phase 2: Build the water as a sum of 26 sine waves

**Do**
1. Use "a plain sum of 26 sine waves, heights only" (author, comments): eight wave trains between 15 and 90 cm, each split into two near-twins a few degrees apart "so the crests come in groups instead of ruled lines", plus ten short wind ripples (4 to 12 cm) that come and go in gusts.
2. Follow the real dispersion relation for speeds.
3. Snap every frequency to a whole number of cycles in 48 s, "so the water loops exactly."
4. Work the caustics out from the same sum's slopes, so water and caustics agree.

**Check**
- The water must loop exactly at 48 s: a frequency that is not a whole number of cycles in 48 s breaks the loop. Crests must arrive in groups, not ruled lines: the near-twin split is the check.

**Why**
Heights-only sine sums are the simplest water that still loops. One sum driving both surface and caustics keeps them consistent by construction; FFT or Gerstner would be the heavier alternatives (commenter OutOfTokensStudios asked about both; the author chose the plain sum).

### Phase 3: Render offline with a fixed 128-sample pattern

**Do**
1. Render offline, frame by frame, "with real refraction through the glass-sided water."
2. Use the author's fixed 128-sample pattern (shared in comments, quoted in part): "for each of the n samples, tilt the sun direction inside its disc by sun[0], sun[1] (times the disc's radius), point one shadow-casting sky/ground light along sky, move time by shutter x the shutter length (1/60 s), and shift the camera by jitter x half a pixel; render, add into a float target with additive blending."
3. Keep the cards' own flat normals plus a normal map from the spray; adopt normalScale 0.4 from the comments (SpecificDan: "Id start around 0.4 since it keeps the detail without making the cards look waxy in direct sun"; author: "Thanks, 0.4 it is, and a slider's a good shout").

**Check**
- Offline rendering is what buys the sample count: "Going offline frame by frame lets you crank up physical transmission samples on that glass water wall without tanking interactive framerates" (commenter ringsushy). Whether the refraction is MeshPhysicalMaterial transmission or a custom screen-space refraction pass was asked and not answered in the retrieved comments.
- The grazing-angle check: put a sun-angle slider next to normalScale (SpecificDan) to catch dodgy grazing angles while tweaking.

**Why**
A fixed sample pattern makes the render reproducible: same 128 samples, same image. The sun slider is the control that makes the pattern tunable instead of frozen.

### The human method, distilled
1. **One sum, two outputs.** Water surface and caustics from the same 26 waves.
2. **Loop by construction.** Frequencies snapped to whole cycles in 48 s.
3. **Offline buys samples.** 128 fixed samples, additive blend, float target.
4. **Take the commenter's number.** normalScale 0.4, adopted on the record.

Open questions: performance (asked, unanswered in retrieved comments); sphere-transferred normals (SpecificDan's suggestion; author did not do it here, noted as a fix for orbiting-camera harshness); code is not public (commenter realitysballs criticizes this; no reply from the author in the retrieved comments).

**Depth status:** PARTIAL (short post text + 25 comments with exact parameters; no frame review; code not inspected, not public).

Skill: `engine-runtime/threejs-devonian-pool-sine-water` (new).

## 7. "Audio-reactive visualizer for my track: Z-Image → Wan 2.2 → SeedVR2, played live in TouchDesigner" (fredremotion)

Source: https://www.reddit.com/r/comfyui/comments/1ydppgw/ | r/comfyui post 1ydppgw (score 162, 19 comments, comments unretrievable: Arctic Shift HTTP 422, PullPush returned zero) | native Reddit clip (not frame-reviewed) | "Full video in the comments" (not retrieved)

Tools used: ComfyUI; Z-Image Turbo; Wan 2.2 I2V 14B (first/last-frame mode); SeedVR2 7B; TouchDesigner. Hardware: a single RTX 4090, all local.

This audit reconstructs the exact workflow shown in the video, step by step. Every phase has three parts: **Do**, **Check**, and **Why**. The video's core method is: generate stills that survive any crop, animate them into seamless loops, upscale them all, then play them live against the music.

### Phase 1: Generate crop-proof stills with Z-Image Turbo

**Do**
1. Generate each still with Z-Image Turbo: "each flower isolated and centred on pure black, so it survives any crop and works for projection."

**Check**
- The still must survive a crop: isolated subject, centred, pure black background. A still that needs its edges fails the projection use.

**Why**
Projection crops unpredictably. Centring on black makes the crop a framing choice, not a data loss.

### Phase 2: Animate with Wan 2.2 first/last-frame, full steps for finals

**Do**
1. Animate with Wan 2.2 I2V 14B in first/last-frame mode: the same image at both ends for seamless loops; two different flowers for the morphs between them.
2. Use the 4-step speed LoRA for drafts only. For finals, use full steps: "Wan's 4-step speed LoRA is great for drafts but flattens the motion. For finals, full steps make a real difference."

**Check**
- Loops must be seamless: same image at both ends is the mechanism. Motion must not read flattened: if it does, the speed LoRA was used for a final.

**Why**
First/last-frame mode makes the loop a property of the generation, not of the edit. The speed LoRA trades motion quality for speed, and that trade is only acceptable in a draft.

### Phase 3: Upscale every clip to 4K with SeedVR2

**Do**
1. Upscale every clip to 4K with SeedVR2 7B "before it goes into the set."

**Check**
- Every clip is upscaled before the set, none after: the set receives uniform 4K material.

**Why**
Upscaling is a preparation step, not a rescue step. Doing it per clip before the set keeps the live rig's inputs consistent.

### Phase 4: Play live in TouchDesigner, driven by the music

**Do**
1. Play all clips live through a TouchDesigner rig that listens to the music: "kicks push the footage forward, plus time slicing, thermal and x-ray scan passes, ASCII glitches, optical-flow tracking labels, film grain and red halation."

**Check**
- The kick must push the footage: audio reactivity is the check, not a visual effect layered on top. If the footage advances without the kick, the rig is not listening.

**Why**
The visualizer is performed, not played back: the music drives the footage, so the set and the track stay in the same time.

### The human method, distilled
1. **Stills that survive cropping.** Isolated, centred, black.
2. **Loops by construction.** Same image at both ends; morphs between two flowers.
3. **Drafts fast, finals full.** Speed LoRA flattens motion; full steps are the final.
4. **Soft subjects animate better.** "Soft organic subjects (flowers, jellyfish) animate far better in Wan than rigid or mechanical ones." Pick the subject the model is good at.

**Depth status:** PARTIAL (full post text; comments unretrievable this run despite two fallback attempts; the full video in the comments was not retrieved; no frame review). The post is self-contained enough for the four phases above; comment corrections, if any, are missing.

Skill: `ai-video/zimage-wan-seedvr2-touchdesigner-visualizer` (new).

## 8. "Three months of making a typing shooter with AI" (Bright-Management-27)

Source: https://www.reddit.com/r/aigamedev/comments/1yeq68f/ | r/aigamedev post 1yeq68f (score 41, 15 comments, comments unretrievable: Arctic Shift HTTP 422, PullPush returned zero) | native Reddit clip | Playable: https://studio-rhei.itch.io/words-at-war

Tools used: Unity; Claude (CLAUDE.md / AGENTS.md notes); Astra and Fable (level environments); Notion (design docs); Unity editor tools built for character, NPC, and world data. Game: Words at War, an on-rails typing shooter (type to fire), episodes of three acts each.

This audit reconstructs the exact workflow shown in the video, step by step. Every phase has three parts: **Do**, **Check**, and **Why**. The video's core method is: let the AI build fast, then fix the duplication and the empty rooms by playing the game yourself.

### Phase 1: Share the logic, put the variation in JSON

**Do**
1. Start with notes in CLAUDE.md and AGENTS.md: reuse code, use game programming patterns where they make sense.
2. When duplication appears (each act had its own copy of the code; characters jumped differently in Act 2, even the muzzle flash looked different; a fix made in Act 1 never reached Act 2), spend the refactor time: three days. "The acts now share the same game logic, and I put the things that vary from act to act in JSON."
3. Build Unity editor tools for editing character, NPC, and world data.

**Check**
- The same character must jump the same way in every act; the same muzzle flash must look the same. A fix in one act must reach all acts: that is the duplication check, and it is checked by playing, not by reading code.

**Why**
AI "will happily write the same code twice." Shared logic plus JSON variation is the structure that makes a fix land everywhere at once. The editor tools are what keep the JSON editable by a human.

### Phase 2: Direct by playing, in small moves

**Do**
1. Sketch where the player goes and where enemies come from, "then leave most of the placement and movement to the AI."
2. Play, notice, and ask for one small change at a time. Example: two German soldiers standing at the far end of an alley, shooting on sight; the change: "one of them drops to one knee when he sees me."

**Check**
- The scene must read better when played, not just when described. The author finds these details only by playing: "I keep finding little things like that when I play."

**Why**
Placement is judged in motion. The human's contribution is the noticed detail, not the bulk placement.

### Phase 3: Fill the empty side of the street

**Do**
1. Try Astra and Fable for level environments. Expect the failure mode: "One side of a street might look pretty good on the first pass, then I'd turn around and the other side would feel empty."
2. Give the AI concept art; accept that "getting a picture that fits the route I want the player to take is tricky", and that playing the level changes the route anyway.
3. Go back and say what should go in the empty side, explicitly.

**Check**
- Turn around in every environment: both sides of the street must hold up. A good first-pass side does not excuse an empty reverse side.

**Why**
Generated environments are front-loaded: the first view is good because it was prompted. The reverse view is the check the prompt never covered.

### Phase 4: Put the recurring defect in the notes file

**Do**
1. For z-fighting (flickering floors/walls where surfaces overlap): first point them out one at a time, then "added a note to both files to check for overlapping surfaces after building a map."
2. Keep the same habit generally: "whenever I catch myself thinking, 'Didn't I ask it to fix this last time?', I put a note in CLAUDE.md or AGENTS.md."

**Check**
- Z-fighting still occurs, "but a lot less often." The note is a reduction, not a cure, and the author says so.

**Why**
A note in the agent's instruction files is the cheapest regression test: the next build is checked for the last defect without the human re-remembering it.

### The human method, distilled
1. **AI duplicates; structure prevents it.** Shared logic, JSON variation, editor tools.
2. **Play to direct.** Small noticed changes beat big briefs.
3. **Turn around.** Check the reverse side of every generated environment.
4. **Write the defect down.** A note in CLAUDE.md/AGENTS.md is the regression check.

Cadence (author's figures): first episode took about four weeks to make, takes 10–12 minutes to play; three episodes made, fourth in progress, expected about two weeks. Design docs live in Notion; "I still don't have that fancy pipeline."

**Depth status:** PARTIAL (full post text; comments unretrievable this run despite two fallback attempts; no frame review). No skill: the post is process lessons, not an extractable tool workflow; padding it into `skills/` would violate the depth-calibration gate. The lessons are recorded here and in the per-repo tables.

## Scanned but not deep-analyzed (cap reached at 8)

- **"Indoor cycling world in three.js" (Rideloom, r/threejs 1ydw5rw, score 61, 24 comments):** re-scan of the 2026-12-06 audit 2. Same post, score up from 26 to 61. Skill already exists (`engine-runtime/threejs-terrain-tiles-ftms-trainer`). No new evidence claimed this run; comments were not re-fetched.
- **"I built a motion design tool for Houdini" (KeyBox, r/Houdini 1ydqpfn, score 42, 10 comments):** re-scan of the 2026-12-06 audit 5. Skill already exists (`simulation-vfx/keybox-houdini-easing-tool`). No new evidence claimed.
- **"Realistic Clouds - Blender Geometry Nodes Tutorial" (Default Cube, XXuIxMq4NqE, 808 s, 17,394 views):** re-scan of the 2026-12-02 audit 8. Skill already exists (`simulation-vfx/nodemode-realistic-volume-clouds`). This run's media download (1 of 2 allowed) plus 12 frame reads verified on-screen values the captions only approximated: the Rest node reads Frame 85.000, and the Volume Cube sampling integer reads 50. The existing skill was expanded with that frame verification; no new skill.
- **"Animated 3D Bar Chart Data Visualization with Geometry Nodes" (Ryan King Art, LlOWIdSuL9I):** re-scan of the 2026-12-06 audit 7. Skill already exists. No new evidence.
- **"FREE Local AI: Any Image to VECTOR - Baidu Unlimited SVG Guide" (Olivio Sarikas, io09xKsBDQc):** re-scan of the 2026-12-06 audit 6. Skill already exists. No new evidence.
- **"Native 4k (8.3 MP) Minimax H3 Random test clips" (r/comfyui 1ydw07z, score 157, 28 comments):** benchmark post, not a workflow. 20 steps, no speed LoRAs, Euler/Beta, RIFE interpolation to 60 fps + DLSS pass; some clips took 4 h 30 m on an RTX Pro 6000. Comments debate latent upscale + refiner vs native 4K, RelayVSR/SeedVR2/FlashVSR/ReCaVSR upscalers, and tiled sampling. Not analyzed (cap); the upscale debate is noted, not adopted.
- **"From Blocking in Blender to Video, new feature in NVAI" (r/comfyui 1yed9jd, score 41):** post text retrieved (5 months in development; GitHub Mantux775/NVAI-open; docs BLOCKING.md and FOLDING_CITY.md linked, not read). Comments unretrievable (Arctic 422, PullPush zero). Thin evidence: promo post plus unread docs. Not analyzed; would need the docs read to audit.
- **"Sculpting a Superhero Bust in Blender (Full Tutorial)" (Ryan King Art, 3F_8vD-QlyI, 2:13:35):** in the YouTube window, not analyzed (cap + length). Noted for a future run.
- **"How to Make Candy Canes in Blender", "3D Pie Chart Data Visualization Animation with Geometry Nodes" (same Ryan King Art series as the bar chart), "How to Use Blender's Batch Renamer", "Urbanify: City Generator for Blender (Product Review)", "ChatGPT Built Me a Better ComfyUI", "Stop Using Bloated ComfyUI Nodes – Make Your Own", "4 STEPS ONLY! The FASTEST Uncensored Local Image Model", "An Example Of An Impossible Operation in Blender", "Blender Needs Our Help...", "I'm Trying to be Better Now" (Kaizen):** YouTube window, not analyzed (cap). The pie-chart video is a same-series variant of the audited bar-chart workflow; Urbanify is a product review, not a workflow.
- **"[OC] Study in sandpile relaxation II" (r/Simulated 1ydstya), "I've been experimenting with coding domain warping" (r/proceduralgeneration 1ydowpq, links a YouTube coding video), "[OC] Crowds get out slower when everyone rushes the door" (r/Simulated 1yecqer, social-force sim), "Fluids simulation in my 2D engine" (r/GraphicsProgramming 1ydrluc, Rust + wgpu, Jos Stam stable fluids in WGSL), "Working On Threejs Vehicle Physics Converter" (r/threejs 1ydpgbn, no selftext), "Spent all day on this" (r/proceduralgeneration 1ydmj3l, no selftext):** showcase/sim posts with no extractable tooling workflow in the scan evidence. NO-TOOLING.

## Per-repo have-vs-need tables

### Aegis (primary)

| Tool / stage | Found in | Status | Repo evidence | Recommendation |
|---|---|---|---|---|
| 2D asset studio with schema-validated engine exports + 288 automated checks | Audit 1 | PARTIAL | `intake/` concept-to-input generation exists; automated QA gates exist (`runtime/qa`); no export-validation gate that schema-checks a pack before it lands in-engine (P1 gap) | Adopt now (as evidence): the pattern is the worked example for landing the prepared import-validation fix; do not adopt the studio itself (2D sprite scope) |
| 126-tool local MCP server driving an asset studio | Audit 1 | PARTIAL | No MCP-driven loop in the foundry (P2 gap: MCP-driven DCC loop) | Watchlist: adjacent evidence only; the server drives a studio, not Blender/Unreal |
| Modular layered 2D rigs | Audit 1 | NEED | No rigging / skinning / animation-retarget stage in the foundry (P1 gap) | Skip as a fill: 2D layered rigs do not answer the 3D rig/retarget gap |
| GSL 2.0 shader modifiers, per-splat physics, live 3DGS portals | Audit 2 | NEED | No Gaussian-splat stage; review flywheel is render QA, not splat-based | Watchlist: splat-portal + per-splat physics pattern for a future 3DGS review preview |
| Chat-driven H3 film agent (Claude Code/Codex + ComfyUI, first-cut human gate) | Audit 3 | PARTIAL | No agent film pipeline; `intake/` exists; P2 agentic-loop prior art is `agentic-blender-asset-pipeline` skill | Watchlist: first-cut gate pattern for konte-style film work; do not adopt as a foundry stage |
| H3MD character sheets (Qwen Image 2.1) + RefMod export | Audit 4 | NEED | No character-sheet stage; no RefMod stage; `intake/` is concept-to-input only | Watchlist: sheet-as-specification pattern for character identity work |
| Hash-rebuilt procedural forest (density tiles + hash, impostors) | Audit 5 | NEED | No procedural-forest stage; LOD generation exists (`runtime/lods`) but is mesh LOD | Skip: planetary forest is not a foundry stage; the nothing-stored pattern is a reference |
| Sine-wave water + fixed-sample offline render (three.js) | Audit 6 | NEED | No water/render stage in the foundry | Skip: browser render technique, not a foundry stage |
| Z-Image → Wan → SeedVR2 local video chain + TouchDesigner live rig | Audit 7 | NEED | No AI-video stage; no live-rig stage | Watchlist: local-chain pattern (draft LoRA vs full steps) for trailer work |
| Shared-logic + JSON variation + CLAUDE.md defect notes (AI gamedev process) | Audit 8 | PARTIAL | No written AI-vendor acceptance spec (P1 gap); lore compiler/auditor exist but are not vendor specs | Watchlist: the defect-note habit as process evidence for the acceptance-spec gap; it is not itself a spec |

### 2d3d

| Tool / stage | Found in | Status | Repo evidence | Recommendation |
|---|---|---|---|---|
| GameAssetStudio export validation (288 checks, SHA-256 sync, .png.import sidecars) | Audit 1 | PARTIAL | `pipeline/install_asset.py` with manifest/provenance exists; asset import validation gate is a P1 gap (roadmap rec 9) | Adopt now (as evidence): the pattern is the worked example for the prepared `qa/asset_validate.py` fix; the studio itself is a 2D-sprite tool, evaluate separately as a sprite source |
| Qwen-Image-Edit turnarounds + Wan 2.2 walk clips, locked scale | Audit 1 | PARTIAL | `pipeline/pixelize` + asset installer exist; AI pixel-art generation is not a stage; art bible gap (P1) still open | Backlog: turnaround/walk-clip generation as a pixel-art source candidate, gated by the written art bible |
| GSL 2.0 splat portals | Audit 2 | NEED | Projection painting onto fitted geometry exists; no splat stage | Skip: different representation (plates, not splats) |
| Filmworkbench agent films | Audit 3 | NEED | No film pipeline | Skip |
| H3MD character sheets | Audit 4 | NEED | No character-sheet stage; pixelize pipeline is raster-first | Watchlist: sheets as a pre-pixelize identity specification candidate |
| Hash-rebuilt forest / impostors | Audit 5 | NEED | No forest stage; levels are authored/projection-painted | Skip |
| Sine-wave water, offline fixed-sample render | Audit 6 | PARTIAL | Shader infra exists (`shaders/projection.gdshaderinc`); no water shader stage | Watchlist: the 26-sine + loop-snapping pattern as a water reference for the 2D-to-3D look |
| Z-Image → Wan → SeedVR2 chain | Audit 7 | NEED | `pipeline/image_client.py` exists with a spend gate; no video chain | Skip: video chain is not a 2d3d stage |
| Shared-logic + JSON + defect notes | Audit 8 | PARTIAL | 286 gdUnit4 cases + 198 QA gates exist; no written AI-vendor spec (art bible gap) | Backlog: the defect-note habit as process evidence; not a spec |

### Desktop City

| Tool / stage | Found in | Status | Repo evidence | Recommendation |
|---|---|---|---|---|
| GameAssetStudio 2D packs + validation | Audit 1 | PARTIAL | Headless Blender sprite render is the path; sprite contract exists (`data/asset_standards.json`); no export-validation gate | Watchlist: SHA-256 + sidecar sync pattern for sprite packs |
| GSL 2.0 splat portals | Audit 2 | NEED | No splat stage; procedural authoring exists (`tools/procedural_art.py`, `tools/city_*`) | Skip |
| Filmworkbench | Audit 3 | NEED | No film pipeline | Skip |
| H3MD character sheets | Audit 4 | NEED | No character stage; residents are procedural | Skip |
| Hash-rebuilt forest (nothing stored, impostors) | Audit 5 | PARTIAL | Procedural authoring + LOD tests exist; no hash-rebuild or impostor-forest stage; shader skyline fill is a P1 gap (unmodelled buildings as shader output) | Watchlist: the nothing-stored + impostor pattern is adjacent to the skyline-fill problem (unmodelled detail as cheap representation), not a fill |
| Sine-wave water + fixed-sample render | Audit 6 | NEED | No water stage named in the inventory; water transit tests exist | Watchlist: offline-render quality pattern only |
| Z-Image → Wan → SeedVR2 chain | Audit 7 | NEED | No video stage | Skip |
| Shared-logic + JSON + defect notes | Audit 8 | PARTIAL | AI inputs optional (`tools/openai_key.py`, `tools/tripo_key.py`); no written acceptance spec per asset class (NEED) | Watchlist: same acceptance-spec process evidence as Aegis |

### Solarempire

| Tool / stage | Found in | Status | Repo evidence | Recommendation |
|---|---|---|---|---|
| GameAssetStudio export validation | Audit 1 | PARTIAL | Per-asset audit + optimization reports exist; no Godot import validation gate (P1 gap, nothing to validate into yet) | Backlog: the schema-check + SHA-256 pattern is evidence for the import-gate design when the Godot project exists |
| GSL 2.0 splat portals | Audit 2 | NEED | No splat stage; pipeline is mesh-focused | Skip |
| Filmworkbench | Audit 3 | NEED | No film pipeline | Skip |
| H3MD character sheets | Audit 4 | NEED | Concept PNG is visual authority; no sheet stage | Skip |
| Hash-rebuilt forest | Audit 5 | PARTIAL | LOD0-LOD3 GLBs + HLOD proxy exist per asset; no hash-rebuild stage | Skip: spacecraft pipeline, not terrain |
| Sine-wave water | Audit 6 | NEED | No water stage | Skip |
| Z-Image → Wan → SeedVR2 chain | Audit 7 | NEED | No video stage | Skip |
| Shared-logic + JSON + defect notes | Audit 8 | NEED | No AI-vendor acceptance spec beyond concept-PNG-as-authority | Watchlist: process evidence only |

## Watchlist trending (corrected)

`bin/trend_watchlist.py` was run with 20 extracted tool names. Its
token-overlap matcher (2 shared tokens = a match) annotated 65 rows as
"seen again 2026-12-07", including every MiniMax H3 row in the file on
the bare tokens "MiniMax H3", every Astra/Fable row on "Astra"/"Fable",
and every TouchDesigner row on "TouchDesigner". That is the known
auto-match failure mode. The watchlist was restored from the pre-run
backup and only genuine reappearances were annotated by hand, with the
distinction recorded on each row:

- **Genuine:** Qwen Image Edit 2.1 row (GameAssetStudio Qwen-Image-Edit
  turnarounds); Qwen-Image-2.1 row (H3MD Character Sheet Designer);
  AI video generation / MiniMax H3 row (genuine H3 use in audits 1, 3,
  4, distinct workflows); SeedVR2 row (Z-Image visualizer upscales every
  clip to 4K with SeedVR2 7B, a different workflow from the row's
  ComfyUI Finish-step use); Z-Image Turbo row (stills for Wan loops, a
  distinct use from the row's realism pass); WebGPU Gaussian-splat portal
  row (Bubble Portals is a related new implementation, distinct from the
  single-HTML system); H3MD 0.5 multi-person swap row (same H3MD family,
  distinct tool: sheets, not swap).
- **Not genuine (annotated as such, to block future auto-match claims):**
  Tripo Smart Mesh P2.0 row (Devonian Tripo use is image-to-3D animal
  models only, no rigging); GPT Astra row (Words at War uses Astra for
  level environments, not the mesh-split/UV-fix workflow); MCP servers
  driving Blender/Unreal row (GameAssetStudio's MCP server drives the
  studio, not a DCC).
- **New rows appended (6):** GameAssetStudio; Gaussian Splat Lite (GSL)
  2.0; Filmworkbench; H3MD Character Sheet Designer; hash-rebuilt
  procedural forest planet; sum-of-sines offline water + fixed 128-sample
  render pattern. Full text in
  `references/tooling-watchlist.md`.

## Gap recommendations

1. **Land the prepared import-validation fixes, citing GameAssetStudio.**
   The 288-check export + SHA-256 sync is the worked example both the
   aegis P1 and 2d3d P1 gaps need. Next step: land
   `aegis-pipeline/ue-import-validation-gate.md` and
   `2d3d/qa/asset_validate.py` (both FIX PREPARED, awaiting repo pushes),
   not a new design.
2. **Backlog GSL 2.0 as the 3DGS review-preview candidate.** If Aegis
   ever previews splats before mesh commit, GSL's shader-modifier +
   per-splat physics + separate-sort portal rendering is the pattern to
   copy. Next step: run the Bubble Portals demo and record the
   WebGL2/WebGPU behaviour on the review machine.
3. **Backlog Filmworkbench's first-cut gate for AI-film work.** The
   stop-after-first-cut gate plus end-wide clip planning is the portable
   part, independent of pi-H3. Next step: compare against the existing
   konte skill before adopting any of its scene recipes.
4. **Watchlist: H3MD Character Sheet Designer.** A sheet that exports as
   a RefMod is the cheapest identity specification for H3 character work.
   Next step: verify one sheet end-to-end (photo in, RefMod out, H3
   follows it) before treating it as a pipeline input.
5. **Watchlist: Devonian sine-water for three.js water reference.** The
   26-sine sum + 48 s loop snap + 128-sample fixed pattern is a complete,
   reproducible offline-water recipe. Next step: none unless a three.js
   water view enters scope.

## Explicit non-goals

- KeyBox, Rideloom, clouds, bar chart, Unlimited SVG: re-scans, skills
  already exist, no new evidence claimed.
- Native 4K H3 benchmark post: numbers without a workflow; the upscale
  debate (latent + refiner vs native 4K) is recorded, not resolved here.
- NVAI Blender-blocking post: promo text + unread docs; no audit without
  the docs.
- Words at War (audit 8): process lessons recorded, deliberately not
  padded into a skill.
- Tripo, Astra, Fable, TouchDesigner, MCP: named in posts but not the
  specific workflows the watchlist rows describe; annotated as
  non-reappearances above rather than claimed as trending.

## skill_library artifacts

- New skills (7): `automation/game-asset-studio-local-2d-packs`,
  `engine-runtime/gaussian-splat-lite-bubble-portals`,
  `ai-video/filmworkbench-chat-driven-h3-films`,
  `ai-video/h3md-character-sheet-designer`,
  `procgen-worlds/hash-rebuilt-procedural-forest-planet`,
  `engine-runtime/threejs-devonian-pool-sine-water`,
  `ai-video/zimage-wan-seedvr2-touchdesigner-visualizer`.
- Expanded skill (1): `simulation-vfx/nodemode-realistic-volume-clouds`
  (frame verification: Rest node Frame 85.000, Volume Cube sampling
  integer 50).
- Full report published under `docs/scout-reports/` in the mirror;
  watchlist rows synced into the mirror's
  `video-tooling-scout/references/tooling-watchlist.md`; README grouped
  table updated. Push via `bin/push_skill_library.py`, verified on
  GitHub; see the push log in the run directory.
- Run directory:
  `~/workspace/goals/video-tooling-scout-vs-game-pipelines/hidden_files/scout-2026-12-07/`
  (scans, full posts, comments, trend snippet, watchlist backup).
