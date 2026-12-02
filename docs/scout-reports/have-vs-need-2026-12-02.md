# Video tooling scout: have vs need, 2026-12-02

Depth mode: `pre-approved`, max 2 media downloads per run (Ehsan 2026-09-27). No live browser used anywhere in this run. Reddit via Arctic Shift API; YouTube via yt-dlp metadata plus innertube captions for one video (see Depth-escalation usage). No media download hit an approval gate. No Whisper model download was attempted (sandbox rule). No posts, comments, or votes anywhere in this run.

This run covers the last 2 days, which overlaps 2026-12-01. Four of the top Reddit posts (ThreeNative, Paint a plate, Mage Escape, MiniMax H3 i2v) were already deeply analyzed on 2026-12-01 and are not re-audited here; the 8 audits below are the highest-ranked posts not already audited, plus the top YouTube video. Re-auditing the same posts would duplicate skills. The overlapping posts are listed under Explicit non-goals with their 2026-12-01 audit numbers.

## Gap alerts

No P1 gap was filled today. Read every alert below as evidence toward a gap, or as an adjacent pattern, not as a close. Every gap in `references/p1-gaps.md` stands.

1. **P2, strongest adjacent evidence this run, MCP-driven DCC loop (Aegis).** Audit 4 (Brennglas) is the closest shape yet: Claude builds a grey layout in Blender through the Blender MCP, then makes the shot in Brennglas through the Brennglas MCP server, and the author states Brennglas can plan, render, and cut a short spot from a text request. Audit 2 adds a second MCP shape: a ChatGPT plugin/MCP that creates sewing patterns and generates textures from user body measurements. Neither is the gap itself: no agent drives a DCC to iterate on an asset with visual feedback and rework it. In audit 4 the agent builds a layout and renders it once; the human gave the style and checked the results, and no iteration loop on the layout is stated. The gap stands.
2. **P1, adjacent evidence only, rigging / skinning / animation-retarget (Aegis).** Audit 2 states skinned meshes are now implemented in the alterproduct tool: a character with a skinned mesh and predefined animations, garment physics simulated in real time, then baked into shape keys and exported as GLB, plus custom character uploads. No retarget step is stated, and nothing in the Aegis foundry changed. Audit 7 is mechanical rigging in Blender (a conveyor, self-made, BlendKit/kitbash assets), with no skinning or retargeting stated. The gap stands. The alterproduct pattern (fit to the existing rig, bake the sim to shape keys) is usable as context for the prepared fix artifact, not a fill.
3. **P1, adjacent evidence only, production-conversion stage for generated meshes (2d3d).** Audit 2 states low-poly exports and normal-map baking are now implemented in the same tool, on top of the 2026-11-13 route (generate mid/high poly, bake normals, retopo down). No retopo tool, UV step, rig step, LOD step, or compression step is named in this run, and no 2d3d stage exists. The gap stands.
4. **P1, adjacent evidence only, per-asset performance budgets (Aegis).** Audit 8 states a concrete quality/cost tradeoff with numbers: a 0.5 GB density grid, deformation designed at a sampled resolution of 50 and reapplied at a resolution parameter of 100, 200, or 300, with sharpness improving at each step. Those are volume-grid resolutions for one Blender tutorial, not tri counts, texel density, or draw-call budgets for game assets, and no budget is stated anywhere else in the run. The gap stands.
5. **P1, adjacent evidence only, mesh-refinement stage with deviation metrics (Aegis).** Audit 8 deforms a volume by designing the deformation at low resolution (grid to points, position function, rasterized points back) and applying it to the full-resolution grid, with a brightness-normalization division by a second grid. That is a low-res-design/high-res-apply pattern analogous to the gap's refine stage, but there is no deviation metric, no flatten/sharpen step on a mesh, and no UV-preservation statement (the bottom-flattening is a volume position function, not a mesh operation). The gap stands.
6. **P1, adjacent evidence only, AI-vendor generation/acceptance spec (Aegis).** Audit 3 shows the acceptance shape without being a written spec: every 4K keyframe is saved as a version, the author regenerates until the frame is right and only then sends it to video, and the named failure is text and logo drift despite a species reference sheet. An instruction plus a version gate plus a named failure is the shape an acceptance spec needs. No written "what good means" spec per asset type exists in any audit. The gap stands.

No match this run for: automated engine import validation gate, mesh compression plus virtual-texture output standard, written art bible, shader-driven skyline fill, or Godot import validation gate plus re-measured export budgets. The clouds volume flattening (audit 8) is not a skyline fill. The Isobloom author stating he never found a great Blender/Godot workflow (audit 6) is the absence of a workflow, not an art bible.

## Depth-escalation usage

- Downloads attempted: 0 (the run allowance of 2 was unused). Downloads succeeded: 0. Downloads blocked/skipped: 0. No download was retried. No approval card or `pending_user_confirmation` was hit.
- No media download was needed. The one YouTube audit (audit 8) had full captions via the innertube extractor (395 segments, 808 seconds), so captions and metadata reached FULL depth without a download. The 7 Reddit audits are native Reddit clips whose tooling signal is in the post text and comments; no YouTube/Vimeo download applies to them, and the clips themselves were not frame-reviewed.
- YouTube scan recovery: the first `scan_youtube.py` run failed all 11 channels with SSL CERTIFICATE_VERIFY_FAILED from the sandbox egress proxy (rotated Hatch egress CA). The current CA from `/usr/local/share/ca-certificates/hatch-egress-ca.crt` (SHA256 fingerprint F5:BE:DD:D3:86:82:7F:F2:23:51:88:62:DE:CE:DE:5C:86:9B:4B:5B:36:F0:D7:61:4C:C4:0D:0E:8E:87:96:D5) was verified absent from the video-summarizer venv's certifi bundle, appended to that bundle and to the local-video-summarizer venv's bundle, the saved CA copy refreshed, and the scan re-run once per the skill: 14 videos found, 0 warnings. YouTube was not reported as down.

## Videos scanned

- Reddit: 45 video posts, 23 subreddits, last 2 days, minimum score 20 (Arctic Shift API). Two warnings: r/GraphicsProgramming and r/3Dmodeling returned HTTP 429, so posts from those two subs may be undercounted in this window. Ranked by tooling relevance x engagement.
- YouTube: 11 configured channels, 14-day window, minimum duration 240 s (after CA recovery). 14 videos found, 0 warnings. Highest scores: Realistic Clouds 12, peppermint candy 11, 3D pie chart 10, candy canes 10, Batch Renamer 9, ChatGPT ComfyUI frontend 8, cloth pinning 8, MiniMax H3 Image guide 7.
- Deeply analyzed: 8 (audits 1-8 below). Audit order follows the Reddit relevance ranking for audits 1-7, with the top YouTube video as audit 8. Scanned but not deeply analyzed: 37 Reddit posts plus 13 YouTube videos; see Explicit non-goals.
- Comment and post-text evidence: full post text retrieved via Arctic Shift for all 8 audited Reddit posts (the 7 in audits 1-7 plus the overlapping posts checked for dedup). Comments retrieved with `fetch_comments.py` for audits 1-7, except the mechanical-rigging post, whose comments errored (Arctic Shift 422; 2 comments, none retrieved, no comment claim is made for it). The fetch script truncates each comment body to 800 characters; no claim depends on unretrieved comment text. YouTube comments for audit 8 (27 comments) were retrieved with yt-dlp metadata only, no media download.

## 1. "I made this cool pixel river in Godot (Terrain3D)" (evoshostudios)

Source: https://v.redd.it/1npjye37ez4i1 | r/godot post 1ya93g7 (score 134, 5 comments, 5 retrieved) | Posted 2026-12-01 12:17 ET | Creator: evoshostudios | Duration: not stated in the scan output

Tools used: Godot, Terrain3D, Terrain3D Water path add-on (`terrain3d_scatter`, aL1-robot, https://github.com/aL1-robot/terrain3d_scatter), PSX-style water surface pixelation shader (https://godotshaders.com/shader/psx-style-water-surface-pixelation-waves-scrolling-textures/, shader page linked in the post, not opened in this run). No Godot version, add-on version, or shader parameter is stated.

This audit reconstructs the workflow from the author's full post text (544 characters) and all 5 retrieved comments, including replies from the add-on author (Single_Swing1859, who says "thanks for trying the addon"). The video clip itself was not frame-reviewed; no workflow detail in this audit depends on the clip. The video's core method is: generate the river path and water with the add-on, then make it read as pixel art with the shader, and fix the terrain where the water escapes.

### Phase 1: Generate the path and water with the add-on

**Do**
1. Use aL1-robot's add-on for Terrain3D path and water generation. The author: "I combined aL1-robot's add-on to terrain3d path and water generation with the pixel art water shader and I think it came out really nice."
2. Know what the add-on was built for: the add-on author states the river path "was a last minute idea, i really just needed a fast scattering tool for foliage" and that "The simulation is much improved in the latest release with water interaction and obstacles."

**Check**
- The river follows its path and the water sits in the terrain. Branching rivers are meant to be used with simulation: the add-on author states "Regarding branching rivers, its meant to be used with simulation. Still looking into how to improve blending non simulated water mesh."

**Why**
The add-on generates the path and the water together, so the river does not have to be hand-placed against the heightmap. The simulation is the intended mode for branching water, not a later polish step.

### Phase 2: Apply the pixel-art water shader

**Do**
1. Apply the PSX-style water surface pixelation shader (pixelation, waves, scrolling textures, per the shader page slug) over the generated water.
2. Accept the one stated defect as open: "Still need to work on the repeating foam texture though."

**Check**
- The chunky pixel foam reads as retro while sitting in 3D space (commenter asror_tme: "The chunky pixel foam gives it a great retro vibe while still sitting nicely in 3D space"). The foam repetition is the visible failure: it repeats, and no fix is stated.

**Why**
The shader is what makes generated water read as pixel art instead of smooth 3D water. The foam is part of that read, so a repeating foam texture breaks the illusion even when the path and the shader are right.

### Phase 3: Contain the water and shape the terrain by hand

**Do**
1. To contain water at the top of a waterfall, add a TerrainArea node (available on the latest release, per the add-on author) set to Paint mode, and manually shape the terrain.
2. Use the newer manual carving tools the add-on author mentions: "More tools were added to allow you to carve the terrain manually."

**Check**
- Water stays where it should at the waterfall top. The check is visual: the shaped terrain holds the water instead of letting it escape over the edge.

**Why**
Generated water follows the generated path; containment at a waterfall is a terrain-shape problem, and Paint mode puts the shape back under human control instead of regenerating the path.

### Phase 4: Know the three failure modes before trusting the path

**Do**
1. Expect steep-slope behavior: the author reports the add-on "seems to do some auto manipulation of the terrain3d heightmap to make sure that a path3d is supported. If the difference is too high, it seems to just cut off, like behind the 3rd slope in the video."
2. Expect pinching on tight curves: "it seems to handle it okay with a bit of pinching at the near edge."
3. Expect overlap confusion: "overlaps get very confused on which faces to render on top of which. Maybe I could explore that more to see if I can fix overlaps."

**Check**
- Check steep slopes for cut-off paths, tight curves for pinching at the near edge, and overlaps for wrong face ordering. All three are author-observed, in reply to asror_tme asking how the shader handles bends and steeper slopes.

**Why**
Each failure mode is a different cause: heightmap auto-manipulation hitting its limit, curve geometry pinching, and face ordering at overlaps. Naming which one is happening decides whether the fix is terrain shape, curve radius, or overlap layout.

### The human method, distilled

1. **Combine a generator with a look.** The add-on makes the river; the shader makes it pixel art. Neither alone is the result.
2. **Use simulation for branching water.** Non-simulated water blending is a known weak spot, not a settings error.
3. **Shape the terrain by hand where water must be contained.** Paint mode is the fix at waterfall tops.
4. **Check slopes, curves, and overlaps separately.** Cut-off, pinching, and face-order confusion are three different defects with three different fixes.

**Depth status:** PARTIAL. Full post text plus all 5 comments, including the add-on author's replies. No shader parameters, no add-on version, no Godot version, and the native clip was not frame-reviewed. What would reach FULL: the shader page's parameter list and the add-on's release notes for the simulation and carving tools. New skill candidate: see skill_library artifacts below (variant, distinct from the Terrain3D heightmap skill: water-path generation plus a pixel shader, not heightmap editing).

## 2. "Full soft body simulation with sewing, free GLB exports and now ChatGPT integration" (Longjellyrun)

Source: https://v.redd.it/qwrftiehiy4i1 | r/threejs post 1ya4hrz (score 141, 18 comments, 18 retrieved) | Posted 2026-12-01 09:19 ET | Creator: Longjellyrun, author of alterproduct | Duration: not stated in the scan output

Tools used: alterproduct.com (Three.js plus Babylon.js web app), ChatGPT plugin / MCP (creates sewing patterns, generates textures), WordPress plugin "Alter Product for WooCommerce" (https://wordpress.org/plugins/alter-product-for-woocommerce/), Printify / Printful (print-on-demand integration, via the WordPress plugin). No sim parameters, particle counts, or export poly counts are stated. A YouTube tutorial playlist is linked in a comment (https://www.youtube.com/watch?v=y4tpfyyF0ZI and list PLkRJ3dmQRdWyEqHTg6rhcL-uQOb4qDuiZ); it was not retrieved in this run.

This audit is an update to the 2026-11-13 audit of the same tool (skill `characters/soft-body-sewing-garment-glb`). The previous post planned skinned export, Mixamo auto-fitting, and low-poly handling; this post states all four requested features are implemented. This audit reconstructs only what changed and what the comments add, step by step, so another agent can follow the same process. The video clip itself was not frame-reviewed. The video's core method is: design from real sewing patterns, simulate the garment on a moving character, bake the motion, and export a wearable file, with an agent now able to make the patterns.

### Phase 1: Design from sewing patterns, now with an agent making them

**Do**
1. Design garments from sewing pattern pieces in the browser tool, with textures per pattern piece (2026-11-13 skill, unchanged).
2. Use the new ChatGPT plugin / MCP: the author states it "can create sewing patterns and generate textures."
3. Give the agent body measurements instead of a body scan: the author is "exploring the idea of letting users provide their body measurements directly in ChatGPT (thats why I prepared MCP and apply for plugin) and ask it to create sewing patterns for garments tailored to their dimensions." The author names "Astra" as "already doing a pretty good job at this" and says "I've implemented some algorithms to simplify the process." What Astra is (a model, a tool, a plugin) is not explained in the post or comments; do not assume it.

**Check**
- The pattern is tailored to the stated measurements and the texture belongs to its pattern piece. No measurement format, tolerance, or fit check is stated.

**Why**
The author states the grounding rule for the whole tool: "I've been working with real-world dimensions (and sewing patterns) from the very beginning, which makes the technology particularly suitable for e-commerce applications." Real dimensions are the source of truth; the MCP is a way to turn measurements into patterns, not a replacement for them.

### Phase 2: Simulate multi-layer clothing on a skinned character

**Do**
1. Upload a custom character (new, stated as implemented: "custom character uploads").
2. Simulate with multi-layer clothing simulation (new, stated as implemented).
3. Run the garment physics in real time while the character moves: the author states "The character has a skinned mesh with a selection of predefined animations, but the garment physics are simulated in real time while the character moves."

**Check**
- The garment follows the moving character and the layers interact. No layer count, layer order, solver setting, or performance figure is stated.

**Why**
A garment that only drapes on a still mannequin is a fitting-room image. Simulating on a moving, skinned character is what proves the garment works while worn, which is the point of the skinned export in Phase 3.

### Phase 3: Bake the motion and export low-poly, skinned, with baked normals

**Do**
1. Bake the cloth animation into shape keys and export as GLB: "The resulting cloth animation can then be baked into shape keys and exported as a GLB file."
2. Use the implemented low-poly exports, skinned meshes, and normal-map baking. The author: "I've implemented all of them!" in reply to the feature requests (custom character uploads, low-poly exports, skinned meshes, normal map baking).
3. Use the free exports: "The simulation module and GLB/FBX exports are free." The app "combines both libraries - Three.js and Babylon.js."

**Check**
- The exported GLB carries the baked drape (shape keys) and textures. Whether the skinned export carries weights, and what the low-poly target counts are, is not stated in this run.

**Why**
Baking turns a live simulation into a shippable file. Shape keys preserve the motion without requiring the sim at runtime, and low-poly plus baked normals is the route to a game-usable mesh (the 2026-11-13 route: generate mid/high poly, bake normals, retopo down; no retopo tool is named in this run either).

### Phase 4: Embed the tool in a shop (separate track, e-commerce)

**Do**
1. Embed with the WordPress plugin: shop owners can "easily embed 3D customizers (where customers can apply their own designs, e.g. for print-on-demand), product configurators, and 3D viewers all with AR support."
2. Integrate print-on-demand through Printify or Printful, or handle production in-house.

**Check**
- The embedded customizer, configurator, or viewer works on the shop's site with AR support. No shop, theme, or browser test is stated.

**Why**
This track is not a game pipeline: it is the same garment technology sold as a shop feature. The real-dimensions grounding from Phase 1 is what the author says makes it suitable for e-commerce, where a wrong fit is a return.

### The human method, distilled

1. **Design from real sewing patterns and real dimensions.** Patterns and measurements are the source of truth; the sim and the agent both serve them.
2. **Let the agent make patterns, not decisions about fit.** Measurements go in; a pattern comes out; the human still checks the garment on a moving character.
3. **Bake the motion into the file.** Real-time sim while moving, shape keys on export, so the wearable survives without the sim.
4. **Ship the requested features when asked, in the open.** The four features in this post are direct answers to the previous post's feature requests, stated as implemented.

**Depth status:** PARTIAL (full post text plus all 18 comments; no solver parameters, particle counts, layer limits, weight-transfer detail, or export poly counts, and the video itself was not frame-reviewed). Expansion of the existing skill, not a new skill: see skill_library artifacts below.

## 3. "From a 4-line script to a finished shot: my 4-workflow ComfyUI pipeline (storyboard, guides, 4K, video)" (Ok-Note-2273)

Source: https://v.redd.it/z86kxzzrxw4i1 | r/comfyui post 1y9yk3v (score 37, 16 comments, 16 retrieved) | Posted 2026-12-01 04:02 ET | Creator: Ok-Note-2273 | Duration: not stated in the scan output

Tools used: ComfyUI, a custom node pack (author-built, not for sale, not open source), Seedance (video draft), GPT Image / Nano Banana (images), Claude (storyboard and prompts). No node names, steps, resolution beyond 4K, seed, sampler, or VRAM figure is stated. The demo is "The Whale of San Marco", Venice 1960.

This audit reconstructs the workflow from the author's full post text (904 characters) and all 16 retrieved comments. The video clip itself was not frame-reviewed. The video's core method is: lock the story and the look before generating, keep every version, and only send a frame to video once it is right.

### Phase 1: STORY, paste a script, get a storyboard

**Do**
1. Paste a script and get "a full pencil storyboard (shot types, camera, timing, prompts)."
2. Edit any panel on its own: "Any panel can be edited, rewritten or redrawn on its own."
3. Use Claude for the storyboard and prompts.

**Check**
- Each panel states its shot type, camera, timing, and prompt before any image is generated. A panel that is wrong gets rewritten or redrawn alone, not by regenerating the whole board.

**Why**
The storyboard is the shot list and the prompt list in one place. Fixing a panel is cheap; fixing a generated shot is expensive, so the cheap fix comes first.

### Phase 2: GUIDES, make the reference sheets every shot reuses

**Do**
1. Make character, location, props, and species sheets. In the demo: "Marco, Piazza San Marco, the hat and a blue whale."
2. Pass the sheets as references to every shot for consistency.
3. Use GPT Image / Nano Banana for the images in this step (per the post's tool list).

**Check**
- The species sheet holds across shots: the author states "the whale keeps its shape, color and markings across shots. At medium and wide sizes it holds up very well." Fine details are the weak spot: "text and logos can still drift."

**Why**
Consistency comes from a shared reference, not from repeating the prompt. One sheet, reused, is what keeps the whale the same whale; the prompt alone drifts.

### Phase 3: SHOOTING, pick a shot, generate 4K, then video

**Do**
1. Pick a shot from the storyboard.
2. Generate a 4K frame, then the video (Seedance draft, per the post).
3. Save every 4K as a version and every video as a take, "so you can jump back to any of them."

**Check**
- Regenerate the 4K version until the frame is right, and only then send it to video: "every 4K keyframe is saved as a version, so I regenerate until the frame is right and only then send it to video. The video inherits that frame, so it stays consistent."
- The version/take history is the check: any earlier version or take can be jumped back to.

**Why**
Video inherits its starting frame. Spending the regeneration budget on the still, where the failure is visible and cheap to retry, is what keeps the moving shot consistent. A bad frame sent to video becomes a bad take.

### Phase 4: IMAGES, retouch before video, traceably

**Do**
1. Retouch a frame before sending it to video, "with every step traceable."

**Check**
- Each retouch step is traceable back to its frame and version. No retouch tool or step list is stated.

**Why**
Retouching is part of the pipeline, not an afterthought, and traceability is what lets a retouched frame be reproduced or reverted. A retouch that cannot be traced cannot be repeated on the next shot.

### The human method, distilled

1. **Lock story and look before generating.** Storyboard, then guides, then shooting. Never generate a shot from a bare prompt.
2. **Reuse one reference sheet per subject.** The sheet is the consistency mechanism; the prompt is not.
3. **Regenerate the still, not the video.** The 4K version gate is where iteration happens; video inherits the frame.
4. **Keep every version and every take.** Jump-back is the safety net that makes regeneration cheap.
5. **Hide the failure modes you cannot fix.** For text and logos, the author keeps them "out of focus or framed so they matter less" instead of fighting the drift. The commenter Aaron_rowe81 reports the same trick working for bus lettering: keep the route display turned away or shoot from further back "where the letters are tiny anyway."

**Depth status:** PARTIAL. The four phases, the tool list, the version/take rule, and the named consistency failure are all stated exactly by the author. No node names, no workflow file, no steps, resolution beyond 4K, VRAM, or seed is stated, the node pack is not shared, and the author states "this one is a showcase rather than a shared workflow" and "It's not for sale at the moment. I'm using it for my own freelance work." What would reach FULL: the node pack or workflow files with node names and settings. Report only, no skill: padding this into a skill would invent the workflow the author did not share.

## 4. "Claude made this shot through MCP. A grey Blender layout to LTX-2.5 Layout-To-Render, core nodes only (workflow included)" (Hallo_02)

Source: https://v.redd.it/gcup6zfkuy4i1 | r/comfyui post 1ya6ld6 (score 26, 5 comments, 5 retrieved) | Posted 2026-12-01 10:42 ET | Creator: Hallo_02, 3D artist, author of Brennglas | Duration: not stated in the scan output

Tools used: Claude (through MCP), Blender MCP, Brennglas (local frontend for ComfyUI, AGPL, Windows, https://github.com/m-w-marker/brennglas), Brennglas MCP server, ComfyUI (core nodes only, no custom nodes), LTX-2.5 Layout-To-Render IC-LoRA from Lightricks. Workflow: API-format JSON at https://github.com/m-w-marker/brennglas/blob/main/app/workflows/ltx25layout-l2v.api.json (linked in the post, not opened in this run). Other Brennglas models named in the post: Qwen-Image-2.1, FLUX 3 Klein, Krea 2, Z-Image, MiniMax H3 Image (excluded from the installer, see Phase 4).

This audit reconstructs the workflow from the author's full post text (2,690 characters) and all 5 retrieved comments. The video clip itself was not frame-reviewed; no workflow detail depends on the clip. The video's core method is: let the agent build the shot in grey 3D, then let the model render only what the grey layout already contains.

### Phase 1: Let Claude build the grey layout in Blender through the MCP

**Do**
1. Have Claude build the grey layout in Blender with the Blender MCP. The author: "Claude built the grey layout in Blender with the Blender MCP. Then it made the shot in Brennglas, my local frontend for ComfyUI, through the Brennglas MCP server. I gave the style and checked the results."
2. Keep the layout plain grey clay. People are mannequins with a ball head.
3. Model everything that will come into frame during the shot, in the clay, before rendering. The author: "The model invents everything that is not in the layout. So everything that comes into frame during the shot must already be modeled in the clay. Otherwise the model has nothing to go on and grey shows through."

**Check**
- The layout, viewed as a viewport animation, already contains the camera move, the placement, and the timing: "Camera move, placement and timing come straight from the layout."
- Nothing unmodeled enters the frame. Grey showing through is the visible failure that the layout was incomplete.

**Why**
The layout is the direction. The model renders what the layout contains and invents the rest, so an incomplete layout is not a minor gap, it is the cause of the grey-through failure. Previz exists so lighting and shading can be skipped: "For previz I want to skip lighting and shading, so the shot comes from the Layout-To-Render IC-LoRA from Lightricks for LTX-2.5."

### Phase 2: Prepare the three inputs

**Do**
1. Export the viewport animation as MP4 at 24 fps in plain grey clay.
2. Render one frame of the same camera. "It sets the look. (You can also turn the first layout frame into a photo with an edit model.)"
3. Write one sentence that describes the shot.

**Check**
- The frame rate is exactly 24 fps: "Render the layout at 24 fps (this is the recipe from Lightricks). With 25 fps I got doubled frames in LTX." The 25 fps doubled-frame failure is the author's own observed defect, and the check is the frame rate before rendering.
- The look frame and the sentence match the same camera as the layout animation.

**Why**
Three inputs, three jobs: the animation carries move, placement, and timing; the frame carries the look; the sentence carries the description. Mixing the jobs (for example, asking the sentence to carry the camera move) is what the layout exists to prevent.

### Phase 3: Render in Brennglas with core nodes only

**Do**
1. Run the workflow in Brennglas through its MCP server, using only ComfyUI core nodes and no custom nodes.
2. Use the published API-format workflow JSON (link above).
3. Expect 5 seconds at 720p to take about 100 seconds on the author's RTX 3090 (24 GB).

**Check**
- The shot matches the layout's camera move, placement, and timing, and the look frame's style. The benchmark (100 seconds for 5 seconds at 720p on a 24 GB RTX 3090) is the cost check for planning more shots.

**Why**
Core nodes only is a portability choice: the workflow runs without a custom-node install, and the published JSON is the whole recipe. The MCP server is what lets Claude drive it instead of a human clicking through ComfyUI.

### Phase 4: Know what Brennglas is, and what it deliberately excludes

**Do**
1. Use Brennglas as a local frontend: "Brennglas runs locally (AGPL, Windows) and has more than this workflow." Its stated parts: the MCP server ("Claude can plan, render and cut a short spot from a text request"), image models Qwen-Image-2.1, FLUX 3 Klein, Krea 2, and Z-Image, video with LTX-2.5 from a layout or from an image, a cut editor with transitions, music, and an end card, image editing with layers, masks, and blend modes ("a bit like Photoshop"), and an installer ("You start install.bat and it sets up ComfyUI, the nodes and the models for you").
2. Do not expect MiniMax H3 Image in the installer: "in the EU, the UK, the US and South Korea you need a separate license from MiniMax, so it is not in the installer." The author's idea is to "ship the workflow and show the model in the list, but you download the weights yourself." Request form: https://platform.minimax.io/h3-license (linked, not opened).
3. Note audio is next, not shipped: "Next on my list are audio models, so you can make the music for your clips yourself."

**Check**
- A Brennglas install in an excluded country does not contain H3 Image weights. The licence check is geographic, not technical, and the workflow-plus-self-download route is the author's stated workaround, not a bypass.

**Why**
Excluding a model for licence reasons, and saying so in the same post as the workflow, is what keeps the installer legal to ship. Shipping the workflow while the user downloads the weights keeps the recipe public without distributing the licensed weights.

### The human method, distilled

1. **Model everything that will be seen, in clay, first.** The model invents the unmodeled, and grey shows through. There is no post-fix for an unmodeled entrance.
2. **24 fps, not 25.** The frame-rate rule comes from Lightricks and from the author's own doubled-frame failure. Check it before rendering, not after.
3. **Three inputs, three jobs.** Animation for move/placement/timing, one frame for look, one sentence for description.
4. **Core nodes only, workflow published.** Portability is the point: the JSON is the recipe, and it runs without custom nodes.
5. **Give the style, check the results.** The human's stated job in this loop is style input and result checking, not clicking through the render.

**Depth status:** FULL on the post-text evidence. The exact tools, the three inputs, the 24 fps rule with its failure mode, the 100-second benchmark on named hardware, the core-nodes constraint, and the licence exclusion are all stated by the author. No transcript exists for the native Reddit clip and none is claimed; the workflow JSON file itself was not opened. What would add detail: opening the JSON to list its core nodes by name. Commenter note, unverified: SwingNinja states "You don't need Claude subscription... Visual Studio Code copilot or Antigravity connected to Blender mcp should work." The author did not confirm this in the retrieved comments; do not treat it as a verified alternative. New skill candidate: see skill_library artifacts below (variant, distinct from the Blender MCP MiniMax previs skills: LTX-2.5 Layout-To-Render, grey clay, core nodes only, Brennglas MCP).

## 5. "Temu half life and euphoria" (Pcniado)

Source: https://v.redd.it/66y9uzzkt05i1 | r/godot post 1yagop6 (score 106, 5 comments, 5 retrieved) | Posted 2026-12-01 17:06 ET | Creator: Pcniado | Duration: not stated in the scan output

Tools used: Godot, GoldSrc Character Controller add-on by ratmarrow (https://github.com/ratmarrow/GoldSrc-Character-Controller). A ported Godot 3 add-on for importing MDL files is mentioned in a comment (see Phase 2); SourceIO is mentioned only as a possibility the author thinks could work, not as used.

This audit reconstructs what little workflow exists from the author's full post text (180 characters) and all 5 retrieved comments. The video clip itself was not frame-reviewed. The video's core method is, in the author's own framing: use the add-on for movement, eyeball the Half-Life look, and accept that gun materials are hard.

### Phase 1: Move with the GoldSrc add-on

**Do**
1. Base movement on the GoldSrc Character Controller add-on: "movement based on the awesome addon by ratmarrow."
2. No controller parameter, setting, or tuning step is stated.

**Check**
- The movement reads as Half-Life-like in play. No measurement or comparison is stated.

**Why**
The add-on is the movement. The author's contribution in this post is the game built on it, not a new controller, so no controller workflow is claimed.

### Phase 2: Eyeball the NPCs and weapons, port the MDL importer

**Do**
1. Eyeball the NPCs and weapons rather than importing them exactly: the author states "the npcs and weapons are eyeballed so if u compared they prolly wouldn't be that accurate."
2. Port an old Godot 3 add-on for importing MDL files: "i had to port a old godot 3 addon for importing mdl files (though i think sourceIO could work too)."

**Check**
- The eyeballed models read as Half-Life-like on screen. Accuracy against the originals is explicitly not claimed, and SourceIO was not verified as used.

**Why**
Eyeballing is a look decision, not a pipeline: close enough on screen beats exact in the file for a showcase clip. The MDL port is stated as work the author had to do, with no steps given.

### Phase 3: Accept gun materials as the hard part

**Do**
1. Note the stated difficulty and move on: "on a sidenote the gun materials are a pain in the ass to get right."

**Check**
- No material setting, shader, or fix is stated. The commenter the-bog- asks for resources on "replicating euphoria-like animations and integrating them with the player"; no answer is in the retrieved comments.

**Why**
The post is a showcase with one named pain point, not a materials tutorial. Claiming a gun-material workflow from this post would invent it.

### The human method, distilled

1. **Use the add-on for movement; build the game on top of it.**
2. **Eyeball the look; do not claim accuracy you did not check.**
3. **Name the hard part plainly.** Gun materials are the stated pain point, with no fix offered.

**Depth status:** DEPTH-LIMITED. A 180-character post plus 5 comments, no controller parameters, no rig or animation steps, no material settings, and the clip was not frame-reviewed. Report only, no skill: there is no extractable workflow beyond "use this add-on."

## 6. "I made an N64-style 3D platformer about healing a world covered in ooze." (Braindancer5)

Source: https://v.redd.it/0y4daiygvy4i1 | r/godot post 1ya6dqt (score 97, 6 comments, 6 retrieved) | Posted 2026-12-01 10:38 ET | Creator: Braindancer5 | Duration: not stated in the scan output

Tools used: Godot, Blender (level building), FL Studio (sounds), itch.io (free release). No Godot version, Blender version, export setting, or shader is stated. The game is Isobloom, free on itch.io at https://sinecure.itch.io/isobloom.

This audit reconstructs the production facts from the author's full post text (742 characters) and all 6 retrieved comments. The video clip itself was not frame-reviewed. The video's core method is: build a short game fast in Blender and Godot, accept an imperfect level workflow, and fake the N64 feel in the audio.

### Phase 1: Build levels in Blender, ship in Godot, on a 14-day budget

**Do**
1. Make the game in 14 working days, part-time, spread over around 4 weeks.
2. Build platformer levels in Blender and bring them into Godot.
3. Ship 3 levels with abilities unlocked at the end of each level, about 30 to 40 minutes to play: collect orbs to charge a purifying aura, clear black ooze, find blue orbs to permanently increase purifying powers.

**Check**
- The game is playable free on itch.io. No level-export check, collision check, or performance figure is stated.

**Why**
The budget is the method: 14 working days forces scope discipline (3 levels, one mechanic family, one release). The author is explicit that the workflow was not solved, only survived.

### Phase 2: Accept the Blender/Godot workflow gap

**Do**
1. Note the stated fact: "Learning to build platformer levels in blender was a challenge and I never really found a great workflow between blender / godot, but it got the job done."

**Check**
- "It got the job done" is the only stated check. No export format, scale, or naming rule is given.

**Why**
A workflow that ships is better than a workflow that is still being searched for, but the absence of a workflow is itself the finding: this post documents a gap, it does not fill it.

### Phase 3: Fake the N64 feel in the audio

**Do**
1. Make all sounds in FL Studio, crunch them down, and make them mono "to get a more N64 feel."
2. Leave the music out of the little video (the game has music; the video does not).

**Check**
- A commenter hears distortion ("Something feels off about the sounds, there is some distortion or is it from the recording?"). The author replies the crunching and mono conversion may be what is heard. The distortion question is unresolved: it may be the intended N64 crunch, or a recording artifact, and no A/B check is stated. No source code is available: "No source code, just free to play."

**Why**
Audio is the cheapest place to sell a retro feel: crunch and mono are deliberate degradations, and the author owns them as the method. The same degradations are why a listener cannot tell intent from artifact without a clean reference.

### The human method, distilled

1. **Ship on a hard day budget.** 14 working days, 3 levels, one mechanic family.
2. **Use the workflow you have, even if it is not great.** Getting it done beats finding the perfect Blender/Godot route.
3. **Sell the era in the audio.** Crunch and mono carry the N64 feel when the visuals cannot.

**Depth status:** DEPTH-LIMITED. Full post text plus all 6 comments, but no level-export settings, no Godot or Blender versions, no shader or material detail, and the clip was not frame-reviewed. Report only, no skill: the post states a workflow was never found, and padding that into a skill would invent it.

## 7. "First foray into mechanical rigging" (vamoose22)

Source: https://v.redd.it/uxgn6kotg15i1 | r/blender post 1yajqah (score 75, 2 comments, 0 retrieved, see below) | Posted 2026-12-01 18:47 ET | Creator: vamoose22 | Duration: not stated in the scan output

Tools used: Blender, BlendKit / kitbash assets and materials, 507movements.com reference (https://507movements.com/mm_140.html), Pixabay sounds. Inspired by DemNikoArt and his course, explicitly not followed as a tutorial for this piece. No rig type (bones, constraints, drivers), no parameter, and no Blender version is stated.

This audit reconstructs the workflow from the author's full post text (254 characters) only. Comment retrieval errored (Arctic Shift 422 via `fetch_comments.py`; the post reports 2 comments, none retrieved, and no comment claim is made). The video clip itself was not frame-reviewed. The video's core method is: kitbash the dressing, build the conveyor yourself, rig the mechanism by studying a movement reference.

### Phase 1: Kitbash the dressing, build the conveyor

**Do**
1. Use "Some blendkit/kitbash assets and materials" for dressing.
2. Make the conveyor yourself: "made the conveyor myself and did all the rigging."

**Check**
- The conveyor reads as a working mechanism. No measurement or test is stated.

**Why**
Kitbashing separates dressing from mechanism: bought/kitbashed assets carry the look, while the self-made conveyor is the part that must actually move correctly.

### Phase 2: Rig from a movement reference, not a tutorial

**Do**
1. Study DemNikoArt and his course for inspiration, without following a tutorial for this piece: "Inspired by DemNikoArt and his course (but did not follow a tutorial for this one)."
2. Study the movement reference at 507movements.com/mm_140.html.

**Check**
- The rigged motion matches the reference movement. No rig step, bone count, or constraint is stated, so no check beyond the visual result can be claimed.

**Why**
A mechanical rig is a movement problem first: the reference defines what the mechanism must do, and the rig is built to that motion. Inspiration without a tutorial means the rigging decisions are the author's own and are not documented here.

### The human method, distilled

1. **Kitbash the look; build the moving part yourself.**
2. **Rig to a movement reference.** The reference movement is the spec.
3. **Say when you did not follow a tutorial.** The author credits the inspiration and denies the tutorial, which is what keeps this from being misread as a course walkthrough.

**Depth status:** DEPTH-LIMITED. A 254-character post, no comments retrieved, no rig parameters, and the clip was not frame-reviewed. Report only, no skill. Gap note: this is mechanical rigging only. It is not skinning, retargeting, or character rigging, and it does not touch the P1 rigging gap beyond the shared word "rigging."

## 8. "Realistic Clouds - Blender Geometry Nodes Tutorial" (Default Cube)

Source: https://www.youtube.com/watch?v=XXuIxMq4NqE | YouTube scan, DefaultCube, score 12, 10,727 views, 808 s (13:28) | Uploaded 2026-12-01 | Creator: Default Cube (CGMatter) | Captions: 395 segments via innertube extractor, read in full; 27 YouTube comments retrieved with yt-dlp metadata only

Tools used: Blender, Geometry Nodes (simulation zone, fire/smoke solver, SDF remesh, Voronoi, rest node, grid-to-points, rasterized points, volume cube, get named grid / sample grid), NodeMode (the author's free Blender node library, see Phase 1 note), Cycles, HDRI world lighting, Principled Volume material. Exact .blend setup is members-only at https://www.cgmatter.com/ (per the description and captions); it was not retrieved. No Blender version is stated. The author calls the tooling "Blender node mode" / "nodemode" in the captions; commenters call it NodeMode, the author's free node library.

This audit reconstructs the workflow from the full captions and all 27 retrieved comments. No media download was needed and no frames were extracted; no transcript line is invented, and caption wording is quoted where it carries a parameter or a principle. The video's core method is: make a lumpy blob, run a density-only smoke sim on it, mold it with a collider, freeze one good frame, deform the volume at low resolution and reapply it at full resolution, then add material detail with noise.

### Phase 1: Make a cloudlike base shape in NodeMode

**Do**
1. Start with a cylinder, "quite short", and transform it into a longer shape.
2. Apply a remesh: "I like SDF remsh cuz what it does is create a uh uniform type of geometry. Bring up the resolution." No resolution number is stated.
3. Inflate outward along the normal with a Voronoi-based inflation: "we want to go outwards along the normal. In other words, we want to use a inflation based on a Vorono." Bring the scale down until it reads bulbous, invert the 0-to-1 range to 1-to-0 ("a quick inversion where 0 to 1 turns to one to zero"), and lower it a bit.
4. Apply another SDF remesh, then blur the position (smoothing). Turn the whole chain into a node group called "base cloud."
5. Work in NodeMode: "Everything I'm going to be doing here is using Blender node mode. If you see something you don't have, that's what's going on." At the end: "under node mode the software is available to everybody for free if you want to follow along. But if you want this exact setup that you can tinker around with and create clouds yourself, check out cgmatter.com."

**Check**
- The shape reads bulbous and cloudlike before any simulation. The inversion check is visual: after inverting, the bulbous read appears. The second remesh plus blur is the smoothing check.

**Why**
The sim needs a plausible starting volume, not a perfect cloud. Uniform SDF-remeshed geometry gives the solver an even starting point, and the Voronoi inflation gives the lumps the sim will break up. Detail is added after the sim (Phase 3), not before it.

NodeMode note (comments, corrections): commenter verebellus states "all of this can be done in normal blender, even with the stock nodes. But his free node library makes it a lot more streamlined. NodeMode is entirely optional i think." Commenter enderprism calls the video promotion for a "vibe-coded fork" and says "i miss when these were actual blender tutorials instead of promotion." Commenter filip.wikstrom asks for documentation on how the APIC solver works; the author replies "ya i gotta bruteforce all the docs eventually - once many of the nodes settle down - they keep fundamentally changing atm." Treat NodeMode as the author's free, still-changing node library with docs pending, optional per one commenter, not as stock Blender. The APIC solver is named only in that comment; the captions name the fire/smoke solver for the sim in Phase 2, and no APIC role in this cloud is stated.

### Phase 2: Run a density-only smoke simulation, molded by a collider

**Do**
1. Build a simulation zone with the fire/smoke solver, with delta time set to DT ("what our time interval is between frames"). Do not connect the base geometry directly: it is the emitter. The volume goes to the output and back into the simulation; the geometry is used as the emitter.
2. Set the simulation to calculate density only: "no need for temperature or fuel there. There's no fire involved in any sense." The author states this makes the sim run "a tiny bit faster."
3. Emit density 5, keyframed to 0 over 12 frames: "I'm going to start off by emitting a certain density. Call it five. Key frame this. And then over I don't know 12 frames this goes to zero." Interpretation, author: "we're adding adding and then there will be no more left. So there's a limited amount."
4. Kill the initial velocity so it does not shoot up, except for buoyancy force. Turn vorticity up to 3 ("verticity is how much it kind of curls on itself"). Turn substeps up and use a lower cell size: "this is where you increase the quality." No substep count or cell size is stated.
5. Add a collider object (a cube, renamed "collider"), brought in under colliders and set to relative, and move it through the cloud to mold it: "it would be much easier to just create an object, some kind of cube over here, hitting the cloud. We're going to in a sense mold it to where it needs to go."
6. Save the collider motion: keyframe the first frame and enable auto keyframing ("That's very important"), then swipe and rotate the collider to make interesting shapes. The author notes playback freezes because the setup is not fully optimized, and calls the result "almost good enough."

**Check**
- Playback shows a basic smoke simulation, made to be as close to real time as possible, then stationary-ish and broken up by the density-only setting. The collider check is visual: the cloud interacts with the collider "in a nice way." The motion is saved in keyframes, so the sim can be baked.

**Why**
Density-only is a deliberate simplification: a cloud needs density, not fire, so temperature and fuel are wasted computation. A limited emission (5 to 0 over 12 frames) gives a finite cloud instead of a continuous plume. The collider replaces custom forces: pushing a volume with an object is easier to direct than inventing a force field, and the keyframed collider motion is what makes the molding repeatable.

Unresolved critique (comment): TheMCFisk asks, "if your going to beat the smoke up with a collider then whats the point of making a lumpy blob that has zero influence on the final shape of the cloud." No author reply is in the retrieved comments. The critique is recorded, not resolved: the captions do not state how much of the final shape comes from the base blob versus the collider.

### Phase 3: Bake, freeze one frame with the rest node, and add detail after the fact

**Do**
1. Bake the simulation: "with our simulation, I can bake this. It's going to go pretty dang quickly." A higher-resolution simulation could have been used to begin with; the author instead adds detail after the fact, "which is a cool little trick."
2. Hide the collider, then pick a frame to keep, around frame 84. Use the rest node to extract and freeze a frame: "use the new rest node, which you could think of as saying, I'm going to extract a frame and freeze it. If I set this to 10, it will look at frame 10." The author sets it to "frame 80ish."
3. Check the density grid in the spreadsheet editor: the volume grid "has a size of half a gigabyte. It's simulating really, really densely."

**Check**
- The frozen frame is a good cloud shape. Frame 50 and frame 100 give different clouds: "I could go back to like frame 50. This will give a different cloud. I can go to frame 100. This will give an even more different cloud. We kind of get many of them for free." The rest node is the check that the chosen frame stays frozen while the sim is scrubbed.

**Why**
Baking separates the sim from the shape choice. Freezing one frame turns a moving simulation into a still asset, and the rest node makes the frame choice reversible: many clouds for free from one bake, instead of one cloud per sim run.

### Phase 4: Deform the volume at low resolution, then reapply it at full resolution

**Do**
1. Build a volume cube from the bounding box of the volume, with minimum and maximum set to match, so the resolution can be controlled: "we could do 100 by 100 by 100."
2. Transfer the density data in: use get named grid for the density grid, then sample the grid (volume to field to volume) at a lower resolution. The author adds an integer set to 50 for the sampling resolution.
3. Convert the grid to points: "grid to points... it creates this very dense like every voxil is a point basically. But it also stores this density value." Deform the points, then send the data back with a rasterized points node, which "takes points and it kind of samples them into a volume," connecting the density field to turn it back into a grid.
4. Correct the brightness change from the round trip: rasterization changes brightness because density is accumulated or averaged, and the fix, which the author "read on a forum, I didn't figure this out myself," is to get a second grid adding one, then divide one grid by the other, so the result is "just a resolution change, but they're the same brightness overall." The author is explicit about the limit of his understanding: "I'm going to be honest, I don't really get it." Record the division step as an author-reported forum tip, not as a verified mechanism.
5. Flatten the bottom with a position function, not a transform: scaling on Z with transform geometry "ends up looking super weird." Use generated coordinates, a custom field that "normalizes the X, Y, and Z" and "increases linearly as you go up the Z-axis, starting at zero and going up to one." Multiply the position by a custom XYZ (X and Y equal to 1, Z from the function), mixed with the default value of 1, so the bottom (generated coordinate 0) is multiplied by roughly 0 and the top is unchanged.
6. Add noise breakup: a noise texture with normalize off, so it can be positive or negative in any direction, at a scale and strength that are not stated, kept low so it is not too strong and "makes it look fluffier."
7. Turn the sampling integer into a resolution parameter defaulting to 100, then raise it: 200 looks "instantly looking sharper," 300 "even better." Store the result as a named grid called density back onto a volumetric. The author: "remember we did all this stuff on the down sampled version. So, if I get rid of that, which is going to be expensive, we should in theory get the exact same thing but at a higher resolution."

**Check**
- The low-resolution deformation reads correctly (flat bottom, noise breakup) before the resolution is raised. The brightness check is the division step: same brightness after the round trip. The resolution check is visual sharpness at 100, 200, and 300.

**Why**
A high-resolution volume is hard to deform directly, so the deformation is designed cheap and applied expensive. Volumes cannot be transformed directly, so the points workflow is the medium that carries a position function into the volume. Flattening by a Z function, rather than a uniform Z scale, is what keeps the top unchanged while the bottom flattens, which matches how real clouds are flat on the bottom (the author's stated observation: "clouds are fairly flat on the bottom, and we didn't really capture this in our simulation").

### Phase 5: Render the cloud with a Principled Volume material in Cycles

**Do**
1. Render in Cycles with HDRI world lighting, "cuz the cloud needs to catch the sun."
2. Turn the volume into a material: set the material to inherit the material "cloud," then use a Principled Volume node, which reads the density grid and "multiplies by whatever value" to thicken it.
3. Make the cloud perfectly white. Play with anisotropy: the author states "I don't quite understand what it does, but I think a negative value makes it look slightly more cloudlike." Record the negative-anisotropy claim as author speculation, not a verified setting.
4. Add material detail with a noise texture: normalize on, coordinates set to 3D position so it is uniform, connected into density. Replace a greater-than threshold with a Map Range from 0.4 to 0.6 around the noise center of 0.5 for higher contrast. Bring the scale "very low," the detail "very high," roughness up, detail up, and overall density up. No numeric values for scale, detail, roughness, or density are stated beyond the Map Range 0.4 to 0.6.

**Check**
- Before/after comparison: "Can you tell that there's more detail in here? Especially if I bring up the roughness all the way up. This makes it look super super soft." The check is the softness and detail in the render, not a number.

**Why**
Material noise is the second detail pass after the sim: the sim gives the shape, the noise gives the soft, broken-up surface that a smooth volume lacks. Map Range around the noise center is the contrast control that keeps the detail from washing out or clipping.

### The human method, distilled

1. **Start lumpy, sim briefly, mold with an object.** The blob, the density-only sim, and the collider each do one job; none is asked to do all three.
2. **Limit the emission, then freeze one frame.** 5 to 0 over 12 frames, then the rest node. One bake, many clouds.
3. **Design the deformation cheap, apply it expensive.** Low-resolution points workflow first, full resolution after, with a brightness correction for the round trip.
4. **Flatten with a function, not a scale.** Generated Z coordinates move the bottom and leave the top alone; a uniform Z scale looks wrong.
5. **Add detail in the material, not the sim.** Noise plus Map Range contrast is the softness pass, after the shape is locked.
6. **Say what you do not understand.** The brightness-division fix and the anisotropy value are both stated as borrowed or speculative. That honesty is what keeps them from being copied as verified settings.

**Depth status:** FULL on caption and comment evidence. Full captions (395 segments), 27 comments, exact parameters where the author states them (density 5 to 0 over 12 frames, vorticity 3, rest frame around 80, 0.5 GB grid, 100/200/300 resolution, Map Range 0.4 to 0.6). No media download, no frames. What would add detail: the members-only .blend file, the NodeMode docs (pending per the author), and the unstated node values (remesh resolution, noise scale/strength, substep/cell-size numbers). New skill candidate: see skill_library artifacts below (new tool workflow, distinct from the NodeMode introduction skill: a complete volume-cloud build, not a tool overview).

## Per-repo have-vs-need

### Aegis (primary)

| Tool/stage | Found in (video) | Status | Repo evidence | Recommendation |
|---|---|---|---|---|
| MCP-driven DCC loop (agents drive Blender/UE, iterate visually) | Audit 4 (Blender MCP + Brennglas MCP), audit 2 (ChatGPT MCP patterns/textures) | PARTIAL | Inventory: no MCP-driven DCC loop; P2 gap stands. Audits show agents driving Blender layout and a ComfyUI frontend once, with human style input and checking, no stated visual iteration on an asset | Backlog: borrow the three-input shape (layout, look frame, sentence) and the fail-closed framing from audit 4 for the P2 design note; do not claim the gap is filled |
| Rigging / skinning / animation-retarget stage | Audit 2 (skinned meshes, shape-key bake), audit 7 (mechanical rigging) | NEED | Inventory: "No rigging / skinning / animation-retarget stage in the foundry"; P1 gap stands | Backlog: record the alterproduct pattern (fit to existing rig, bake sim to shape keys) as context for the prepared fix artifact; no adoption of the external tool is proposed |
| Per-asset performance budgets | Audit 8 (0.5 GB grid, 100/200/300 resolution tradeoff) | NEED | Inventory: no per-asset performance budgets; P1 gap stands | Watchlist: the resolution/quality tradeoff pattern is context for the prepared budgets artifact, not a budget |
| Automated engine import validation gate | None | NEED | Inventory: no automated UE import validation; P1 gap stands | Skip this run: no evidence |
| Mesh compression + virtual-texture output | None | NEED | Inventory: no such standard in the HAVE list; P1 gap stands | Skip this run: no evidence |
| Mesh-refinement stage with deviation metrics | Audit 8 (low-res deform, reapply high-res, brightness division) | NEED | Inventory: no mesh-refinement stage; P1 gap stands | Watchlist: the low-res-design/high-res-apply pattern is analogous only; no deviation metric was found |
| AI-vendor generation/acceptance spec | Audit 3 (version/take gate, named drift failure) | NEED | Inventory: no AI-vendor acceptance spec; P1 gap stands | Backlog: use the version-gate plus named-failure shape as a worked example in the prepared spec artifact |
| Terrain3D / Godot terrain water | Audit 1 | NEED | Inventory is UE/Aegis-focused; no Godot Terrain3D stage is listed | Skip: Aegis is not a Godot terrain project; watchlist only |
| ComfyUI AI-video pipelines (general) | Audits 3, 4 | PARTIAL | Inventory: foundry has image-to-3D generation and QA, no AI-video shot pipeline | Watchlist: shot pipelines are adjacent to intake/review, not a foundry stage |

### 2d3d

| Tool/stage | Found in (video) | Status | Repo evidence | Recommendation |
|---|---|---|---|---|
| Asset import validation gate | None | NEED | Inventory: asset import validation gate is roadmap rec 9, verified absent; P1 gap stands | Skip this run: no evidence |
| Production-conversion stage (retopo, UV, rig, LOD, compression) | Audit 2 (low-poly exports, normal baking, shape-key bake) | PARTIAL | Inventory: production-conversion stage is roadmap rec 20, verified absent; P1 gap stands | Backlog: record the generate-high/bake/export-low pattern as context; no retopo/UV/LOD/compression step was named |
| Written art bible | None | NEED | Inventory: written art bible is roadmap rec 2, verified absent; P1 gap stands | Skip this run: no evidence |
| Pixel-art water / shader-driven water | Audit 1 (PSX pixelation shader on Terrain3D water) | PARTIAL | Inventory: projection painting and procedural textures exist; no pixel-water shader stage is listed | Watchlist: the combine-a-generator-with-a-look pattern is transferable to 2d3d's pixelize pipeline as an idea, not an adoption |
| Blender-to-Godot level workflow | Audit 6 (author never found a great workflow) | NEED | Inventory: 2d3d has its own projection pipeline, not a Blender level workflow | Watchlist: the absence is the finding; do not adopt a workflow that the author says does not exist |
| GoldSrc-style character movement | Audit 5 | NEED | Inventory: no GoldSrc controller stage | Skip: showcase only, no parameters |
| Volume-cloud / Geometry Nodes sim | Audit 8 | NEED | Inventory: no volume-cloud stage | Watchlist: NodeMode is Blender-only; 2d3d is Godot, so the technique is reference only |

### Desktop City

| Tool/stage | Found in (video) | Status | Repo evidence | Recommendation |
|---|---|---|---|---|
| Shader-driven skyline fill | None | NEED | Inventory: no skyline-fill equivalent; P1 gap stands | Skip this run: no evidence; clouds flattening is not skyline fill |
| Procedural world/terrain simulation | Audit 8 (volume clouds), audit 1 (Terrain3D water) | PARTIAL | Inventory: procedural authoring tools and city generators exist; no volume-cloud or river-path stage | Watchlist: river-path and cloud techniques are reference for atmosphere, not city generation |
| AI-vendor acceptance spec | Audit 3 (version/take gate) | NEED | Inventory: no written "what good means" per asset class; PRD requires execution plus visual review and human approval | Backlog: same worked example as Aegis, applied to generated buildings only if a spec is written |
| Retopology / rigging / 3D collision for buildings | None, by design | NEED (by design absent) | Inventory: PRD 17.1, not needed for fixed-view sprites | Skip: correctly absent by design; audit 2 low-poly export does not change the sprite-first design |
| City generator product review | YouTube Urbanify (scanned only, not deeply analyzed) | NEED | Inventory: procedural city tools exist in-repo | Skip this run: description only, no workflow claimed |

### Solarempire

| Tool/stage | Found in (video) | Status | Repo evidence | Recommendation |
|---|---|---|---|---|
| Godot import validation gate + re-measured export budgets | None | NEED | Inventory: no Godot project yet, no import gate, oracle budgets only; P1 gap stands | Skip this run: no evidence |
| Rigging stage | Audit 2 (skinned meshes), audit 7 (mechanical rigging) | HAVE (rigging exists) | Inventory: rigging stage present (`stages/rig.py`, `assetpipe/blender/rig.py`), unlike Aegis | Watchlist: Solarempire already rigs; the alterproduct skinned-export pattern is not needed to fill a gap here |
| Production conversion (retopo, UV, rig, LOD, compression) | Audit 2 | PARTIAL | Inventory: pipeline stages audit/prepare/segment/retopo/match_camera/texture/finish/compare exist with LOD0-LOD3 outputs | Watchlist: the external low-poly/bake pattern is weaker than the in-repo stage; no adoption |
| AI-vendor acceptance spec | Audit 3 | NEED | Inventory: no acceptance spec beyond concept-PNG-as-authority | Backlog: same version-gate worked example; concept PNG remains the authority |
| Blender volume / Geometry Nodes sim | Audit 8 | NEED | Inventory: Blender stages exist, no volume-cloud stage | Watchlist: reference only |

## Watchlist trending

The snippet below is pasted verbatim from the narrow re-run of `bin/trend_watchlist.py` (unique-token tool names only, after a broad first run false-matched on "soft-body", "shader", and "ComfyUI" tokens and was reverted in full from the pre-run backup; see Evidence). Four corrections to the auto-match, applied by hand in `references/tooling-watchlist.md` and recorded there with bracketed notes:

- The PSX-style water shader match is name similarity only. Today's pixel-river shader is a different godotshaders page (pixelation/waves/scrolling textures, combined with the Terrain3D water-path addon); the Nov 27 two-texture shader was not used.
- The alterproduct match is genuine, and the row now carries a bracketed note recording what changed in this run (multi-layer, skinned meshes, low-poly exports, normal baking, ChatGPT MCP now implemented).
- Both NodeMode matches are genuine, and both rows carry bracketed notes (Clouds tutorial, captions FULL, docs pending).
- The Terrain3D v1.1.0 row did not auto-match (the water-path addon is a distinct addon), and was annotated by hand with a bracketed adjacent note.

## Watchlist trending
- PSX-style water shader (Godot 4, two overlapping water textures + light-pattern texture) (first seen 2026-11-27, status WATCH; seen again 2026-12-02)
- alterproduct.com soft-body sewing tool (three.js garment design + simulation + free GLB export) (first seen 2026-11-13, status WATCH; seen again 2026-12-02)
- Blender NodeMode (Default Cube, blendernodemode.com) (first seen 2026-11-07, status WATCH; seen again 2026-11-09, 2026-11-12, 2026-12-02) **TRENDING**
- Blender NodeMode (Houdini-style node graph inside Blender, blendernodemode.com) (first seen 2026-11-09, status WATCH; seen again 2026-11-12, 2026-11-25, 2026-12-02) **TRENDING**

Genuinely new watchlist additions this run (append-only, 6 rows): Terrain3D water-path add-on (terrain3d_scatter); Brennglas plus Brennglas MCP server and LTX-2.5 Layout-To-Render workflow; ComfyUI 4-workflow storyboard/guides/4K/video node pack (unpublished); GoldSrc Character Controller Godot addon; Alter Product ChatGPT MCP plus WooCommerce plugin; Isobloom Blender-to-Godot N64 platformer workflow (thin evidence).

Additional reappearances noted by hand, not via the script: LTX-2.5 (audit 4 uses the Layout-To-Render IC-LoRA; the 2026-10-09 LTX low-VRAM row and the ComfyUI-VFX-Suite row are different uses, pattern-level only); Blender MCP (audit 4; the existing Blender MCP previs skills are a different model and workflow, variant-level only); Seedance (audit 3 names Seedance for the video draft; no prior Seedance workflow row was matched, and none is claimed as a reappearance).

## Gap recommendations

1. **Borrow Brennglas's three-input previz shape for the P2 MCP gap design note (Aegis).** What it replaces or unblocks: an agent loop that renders from a bare prompt with no direction lock. Concrete next step: write the shape (grey layout for move/placement/timing, one look frame, one sentence; 24 fps checked before rendering; core-nodes workflow published as JSON) into the P2 gap's design note, without adopting Brennglas or LTX. Do not claim the gap is filled: no DCC asset iteration is shown.
2. **Record the alterproduct skinned-export pattern against the P1 rigging gap (Aegis).** What it replaces or unblocks: guessing at a skinned-export route for generated garments. Concrete next step: add the pattern (custom character upload, real-time sim on a skinned mesh with predefined animations, bake to shape keys, export GLB) to the prepared rigging-stage design as an external reference, with the caveat that no retarget step and no weight-transfer detail was stated. Do not adopt the web tool into the foundry.
3. **Use the 4-workflow version/take gate as the acceptance-spec worked example (Aegis, 2d3d, Solarempire).** What it replaces or unblocks: a spec written only as "preserve the design" with no failure case or gate. Concrete next step: record the gate (regenerate the 4K version until right, only then send to video; every version and take kept) plus the named failure (text/logo drift despite a reference sheet) in the acceptance-spec design. One workflow does not make a spec, and the node pack itself is unpublished.
4. **Keep the clouds low-res-design/high-res-apply pattern as reference for the mesh-refinement gap (Aegis).** What it replaces or unblocks: designing a refinement deformation directly at full resolution. Concrete next step: note the pattern (design at sampled resolution 50, reapply at 100/200/300, correct the round-trip brightness) in the refinement-stage design, with the caveat that it is a volume technique with no deviation metric and an author-admitted unverified brightness fix. Do not present it as a mesh stage.
5. **Do not chase the GoldSrc controller, the mechanical rig, or the Isobloom workflow until parameters exist (no gap).** What it replaces or unblocks: nothing in any repo. Concrete next step: none this run. The controller has no settings, the rig has no rig steps, and the Isobloom author states no good Blender/Godot workflow was found. All three stay on the watchlist or in this report as showcase-level evidence, not adoptions.

## Explicit non-goals

Tools and posts found but correctly skipped, with one-line reasons:

- ThreeNative, Paint a plate, Mage Escape, MiniMax H3 i2v template workflow (Reddit, Nov 30 posts): already deeply analyzed 2026-12-01, audits 1, 2, 4, 5; not re-audited in the overlapping 2-day window, to avoid duplicating skills.
- miniMassif browser world builder (r/proceduralgeneration, miniMassif, relevance 30.4): procedural simulation (drainage, rivers, erosion re-run on sculpt, real elevation data) with no engine, tool, or parameter named; displaced from the top 8 by the YouTube clouds audit, which had full captions.
- Procedural Waves plus Goblin Migration, 10k characters (r/godot, Ordinary-Cicada5991, score 405): crowd-scale claim with a beach/water shader mention and no technique, parameter, or code stated in the snippet; not deeply analyzed.
- Bridgelands Godot roguelite, Hexmark model, GrayTracker ComfyUI node, realistic Three.js environment, soft-body pixel-art car, Stx Flo-Dynamics, procedural paintable areas, 1,200 rigged NPCs in Three.js, seamless 360 ComfyUI environments, and the remaining 30 Reddit posts: scanned only (title, snippet, score); no workflow is claimed from a snippet alone.
- YouTube: peppermint candy, 3D pie chart, candy canes, Batch Renamer, ChatGPT ComfyUI frontend, cloth pinning, MiniMax H3 Image guide, MOSS Image, glitch render, Blender Fund advocacy, impossible operation, MOSS turbo LoRA, Urbanify city generator: scanned only (title, channel, description snippet, score). No download allowance was needed or used, and no workflow is claimed from a description snippet alone. The pie-chart video is in the same Ryan King series as the 2026-11-26 data-visualization audit and was already watchlisted 2026-11-30.
- Audits 3, 5, 6, 7: audited and reported, but no skill was created, because the workflow is unpublished (audit 3), or no parameters exist (audits 5, 6, 7). Padding any of them into a skill would invent the workflow.
- Audit 2: audited as an update, but no new skill, because the fuller 2026-11-13 skill already exists; it was expanded in place instead.

## skill_library artifacts

Staged in `~/workspace/video-tooling-scout-public/` (publishing route per the skill, step 8; push and verification are recorded in the Evidence section below):

New skills (3), each with frontmatter name/description, Purpose, Source with URL, Tools used, phases with Do/Check/Why, human method distilled, Depth status:

- `engine-runtime/godot-terrain3d-pixel-river` (audit 1, PARTIAL; variant, distinct from the Terrain3D heightmap skill: water-path generation plus a pixel shader, with the add-on author's failure modes and TerrainArea containment tip)
- `ai-video/brennglas-ltx25-layout-to-render` (audit 4, FULL on post-text evidence; variant, distinct from the Blender MCP MiniMax previs skills: LTX-2.5 Layout-To-Render, grey clay, core nodes only, Brennglas MCP, 24 fps rule and 100-second benchmark)
- `simulation-vfx/nodemode-realistic-volume-clouds` (audit 8, FULL on caption and comment evidence; new tool workflow, distinct from the NodeMode introduction skill: a complete volume-cloud build from base blob through sim, collider molding, rest-node freeze, low-res deformation, and Principled Volume material)

Expanded skill (1):

- `characters/soft-body-sewing-garment-glb` (audit 2): expanded in place with the 2026-12-02 update (multi-layer simulation, custom character uploads, skinned meshes, low-poly exports, normal-map baking, ChatGPT MCP for patterns/textures, WordPress/WooCommerce embedding track). Frontmatter description and Depth status updated to record the update; no invented sim parameters, particle counts, or weight-transfer detail added. Existing skill kept in its current category.

Report-only, no skill: audits 3, 5, 6, 7 (see Explicit non-goals).

Full report published to `docs/scout-reports/have-vs-need-2026-12-02.md` in the same staging tree, with the `docs/scout-reports/README.md` index updated. New watchlist rows synced into the repo mirror's `video-tooling-scout/references/tooling-watchlist.md`. New skill rows added to the grouped table in `skills/README.md` under their categories, and the root README skill/category counts updated (325 to 328; ai-video 53 to 54, engine-runtime 73 to 74, simulation-vfx 28 to 29; chronological prose not added, per the 2026-10-20 rule).

## Evidence and working files

- Reddit scan (45 video posts; GraphicsProgramming and 3Dmodeling 429 warnings): summary reconstructed from tool output in `hidden_files/scout-2026-12-02/scan-summary.md` (the full JSON was not redirected to a file this run; counts, titles, and scores in the summary are taken from the scan output).
- YouTube first scan (SSL failure, all 11 channels) and re-scan after the CA refresh (14 videos, 0 warnings): see `hidden_files/scout-2026-12-02/scan-summary.md` for the re-scan list.
- Full post texts for the 8 audited Reddit posts (Arctic Shift): `hidden_files/fullposts-2026-12-02.json`.
- Comment fetches for audits 1-7 (Arctic Shift, 800-character truncation per comment; mechanical-rigging post errored, see audit 7): `hidden_files/comments-2026-12-02.json`.
- YouTube captions and comments for audit 8: `hidden_files/scout-2026-12-02/yt-XXuIxMq4NqE.json` (innertube metadata and 395 caption segments), `hidden_files/scout-2026-12-02/yt-XXuIxMq4NqE-captions.txt`, `hidden_files/scout-2026-12-02/yt-XXuIxMq4NqE-comments.txt` (27 comments, yt-dlp metadata only).
- Watchlist before this run's annotations: `hidden_files/scout-2026-12-02/watchlist-before.md`. Trend snippet as generated (narrow run): `hidden_files/scout-2026-12-02/trend-snippet.txt`. The broad first run's false annotations were reverted from the backup before the narrow run; see the Watchlist trending correction above.
- YouTube recovery: the first scan failed on all 11 channels with SSL CERTIFICATE_VERIFY_FAILED (self-signed certificate, sandbox egress proxy MITM). The current Hatch egress CA (SHA256 fingerprint F5:BE:DD:D3:86:82:7F:F2:23:51:88:62:DE:CE:DE:5C:86:9B:4B:5B:36:F0:D7:61:4C:C4:0D:0E:8E:87:96:D5) was verified absent from the video-summarizer venv's certifi bundle, appended from `/usr/local/share/ca-certificates/hatch-egress-ca.crt` to that bundle and to the local-video-summarizer venv's bundle, the saved CA copy at `~/workspace/custom-skills/local-video-summarizer/.venv/hatch-egress-ca.pem` refreshed, and the re-scan then returned 14 videos with zero warnings.
- No media download hit an approval gate, because no media download was attempted. No Whisper model download was attempted. No live browser, no posts, comments, or votes anywhere in this run.
- skill_library push: the push script's dry run listed 9 files and no `.github/workflows/` paths, so no workflow-file hold-back applied. The real push created commit f2e52ac56af7592080f2fa39365530dfbe88eba7 and reported branch main at f2e52ac56af7; its final verify step then raised "ref mismatch". A second dry run immediately after showed branch HEAD f2e52ac56af7, 448 branch blobs, 0 files to upload, and 0 stale deletions, which verifies the push landed. The verify assert failure is recorded here as a script verification quirk, not as a failed push; do not re-push this run's files.
- The `daily-skill-library-push` cron is enabled, last run Tue 2026-12-01 09:19:42 ET (succeeded), next run Wed 2026-12-02 09:18:00 ET, so the loop stays automatic.
