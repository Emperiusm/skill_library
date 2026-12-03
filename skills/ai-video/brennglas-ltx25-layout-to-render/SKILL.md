---
name: brennglas-ltx25-layout-to-render
description: "Make an AI video shot with Claude through MCP: Claude builds a grey clay layout in Blender via the Blender MCP, then renders it in Brennglas via the Brennglas MCP server with the LTX-2.5 Layout-To-Render IC-LoRA, using ComfyUI core nodes only, a 24 fps grey-clay MP4, one look frame, and one sentence. 5 seconds at 720p takes about 100 seconds on an RTX 3090 (24 GB); 25 fps doubles frames in LTX. FULL on post-text evidence. Trigger when a previz shot must keep its camera move, placement, and timing from a 3D layout. Variant, distinct from the Blender MCP MiniMax previs skills: LTX-2.5 Layout-To-Render, grey clay, core nodes only."
---

# Brennglas LTX-2.5 Layout-To-Render: Grey Blender Layout to AI Shot via MCP

## Purpose

This skill reconstructs the workflow from the author's post and comments, step by step, so another agent can follow the same process. Every phase has three parts: **Do** (the action), **Check** (how the human verifies it), and **Why** (the principle). The core method is: let the agent build the shot in grey 3D, then let the model render only what the grey layout already contains.

## Source

Creator: Hallo_02, 3D artist, author of Brennglas. Reddit post: https://www.reddit.com/r/comfyui/comments/1ya6ld6/claude_made_this_shot_through_mcp_a_grey_blender/ (r/comfyui post 1ya6ld6, score 26, 5 comments, all retrieved). Video: https://v.redd.it/gcup6zfkuy4i1. 2026-12-02 scout run, audit 4. This is a variant of `blender-mcp-previs-minimax-h3` and `blender-mcp-camera-minimax`: those use MiniMax H3 reference-to-video from low-poly previs; this one uses LTX-2.5 Layout-To-Render from a grey clay layout, ComfyUI core nodes only, driven through the Brennglas MCP server. Do not merge their models or settings.

## Tools used

**Claude** (through MCP), **Blender MCP**, **Brennglas** (local frontend for ComfyUI, AGPL, Windows, https://github.com/m-w-marker/brennglas), **Brennglas MCP server**, **ComfyUI** (core nodes only, no custom nodes), **LTX-2.5 Layout-To-Render IC-LoRA** from Lightricks. Workflow: API-format JSON at https://github.com/m-w-marker/brennglas/blob/main/app/workflows/ltx25layout-l2v.api.json (linked in the post, not opened in this run). Other Brennglas models named in the post: Qwen-Image-2.1, FLUX 3 Klein, Krea 2, Z-Image, MiniMax H3 Image (excluded from the installer, see Phase 4).

## AAA studio practice

No named AAA game studio uses LTX-2.5 Layout-To-Render itself, and none is claimed. The practices below are the AAA greybox and previs discipline this workflow automates, plus the vendor's own Layout-To-Render contract, which corroborates the skill's 24 fps rule. No vendor setting is imported as a Brennglas author setting.

- **Greybox first, look second.** On Uncharted 4, Naughty Dog's designers delivered each environment layout to the team in primitive "gray box" or "block mesh" form, played through it describing gameplay requirements and story beats, and only then did the art director and concept artists supply concept images, color keys, and paint-overs for establishing shots. The grey layout fixes move, placement, and timing; the look frame fixes the look. That is the same split as this skill's three inputs, and the same reason an unmodeled entrance cannot be fixed in the render: in the greybox stage it was never approved as geometry. Source: https://gamesbeat.com/how-uncharted-4s-artists-created-their-amazing-landscapes/2/
- **Virtual blocking at 1:1, lensed with the director.** On The Mandalorian, The Third Floor built previs assets for hero creatures and characters, modeled sets and exteriors to spec for "a true 1:1 virtual blocking layout," and lensed the previs with the DP or director so it was "1 for 1 to the LED filming setup on the day of shoot." The layout is therefore a shooting contract, not a sketch: every object that will be in frame must already be in it at the right scale, which is exactly the author's grey-shows-through rule. Source: https://beforesandafters.com/2020/09/28/watch-this-previously-unseen-mandalorian-previs-reel-from-the-third-floor/?amp
- **The vendor contract corroborates 24 fps.** Lightricks' Layout-To-Render IC-LoRA documentation states it turns a grey clay viewport or blocky playblast from Blender, Unreal, or a similar tool into a finished shot, keeping the camera path and object placement; it says to prefer 24 fps, to use width and height divisible by 64 (1920x1088 is a known good size), and that the first frame supplies the art direction. The author's doubled-frames failure at 25 fps is therefore the expected failure of breaking the vendor's stated input contract, not a quirk of one render. Source: https://huggingface.co/Lightricks/LTX-2.5-22b-IC-LoRA-Layout-To-Render
- **Production-ready gates, labeled VFX practice, not a game-studio claim.** VFX artist Doug Hogan, in the LTX-2.5 pipeline walkthrough hosted by Tippett Studio, argues a shot only counts as production-ready when four things hold: the camera keeps the move the layout approved, a clean matte can be pulled, the highlights survive a grade, and the result lands in a format like EXR rather than 8-bit video. His Layout-To-Render tips are to prompt for the look, not the geometry, since the layout already carries it, and to use clip lengths of 8n+1 frames (97 or 121, never 120), sizes divisible by 64, CFG 1, and 8 steps on the distilled model. Applied here as checks only: the camera-move check in Phase 3 is the first of Hogan's four gates, and the 8n+1 frame count is a vendor-pipeline tip, not a Brennglas author rule. Sources: https://www.thereelstack.com/lab/ltx-2-5-vfx-pipeline-doug-hogan-layout-to-render-alpha-gen-hdr-exr-character-lora and https://tippett.org/v/d381b052-f13e-443c-8336-4ec3d10440da

**Agent automation (this skill only, no settings imported)**

1. Write a `layout-manifest.json` before rendering: layout MP4 path and SHA-256, frame rate read with `ffprobe` (must be exactly 24), width and height (each must divide by 64), frame count, look-frame path and SHA-256, the one-sentence description verbatim, and a modeled-object list naming every object that enters frame during the shot with modeled yes or no. Refuse to render until every entering object is marked modeled; an unmodeled entrance is a layout failure, not a render retry.
2. Audit the workflow JSON before running it: load the API-format JSON, list every node `class_type`, and write the list into the manifest. Confirm each class is a ComfyUI core node against the local ComfyUI install; if any class is unknown or custom, stop and record it, do not silently run a custom-node graph under a core-nodes-only claim.
3. Write a `brennglas-run-manifest.json` after each render: resolution, duration in seconds, elapsed seconds, GPU model and VRAM, and the workflow JSON SHA-256. Compare elapsed time to the author's benchmark (about 100 seconds for 5 seconds at 720p on an RTX 3090 with 24 GB) as a planning reference only; a slower or faster run is not a pass or fail, it is a cost record for the next shot.
4. Post-render acceptance: extract one frame at each object entrance with `ffmpeg`, assemble them into a contact sheet, and record a grey-through verdict (yes or no) per entrance in the manifest. Any grey-through verdict sends the shot back to Phase 1, to the layout, never to a re-render of the same layout.

## Phase 1: Let Claude build the grey layout in Blender through the MCP

**Do**
1. Have Claude build the grey layout in Blender with the Blender MCP. The author: "Claude built the grey layout in Blender with the Blender MCP. Then it made the shot in Brennglas, my local frontend for ComfyUI, through the Brennglas MCP server. I gave the style and checked the results."
2. Keep the layout plain grey clay. People are mannequins with a ball head.
3. Model everything that will come into frame during the shot, in the clay, before rendering. The author: "The model invents everything that is not in the layout. So everything that comes into frame during the shot must already be modeled in the clay. Otherwise the model has nothing to go on and grey shows through."

**Check**
- The layout, viewed as a viewport animation, already contains the camera move, the placement, and the timing: "Camera move, placement and timing come straight from the layout."
- Nothing unmodeled enters the frame. Grey showing through is the visible failure that the layout was incomplete.

**Why**
The layout is the direction. The model renders what the layout contains and invents the rest, so an incomplete layout is not a minor gap, it is the cause of the grey-through failure. Previz exists so lighting and shading can be skipped: "For previz I want to skip lighting and shading, so the shot comes from the Layout-To-Render IC-LoRA from Lightricks for LTX-2.5."

## Phase 2: Prepare the three inputs

**Do**
1. Export the viewport animation as MP4 at 24 fps in plain grey clay.
2. Render one frame of the same camera. "It sets the look. (You can also turn the first layout frame into a photo with an edit model.)"
3. Write one sentence that describes the shot.

**Check**
- The frame rate is exactly 24 fps: "Render the layout at 24 fps (this is the recipe from Lightricks). With 25 fps I got doubled frames in LTX." Check the frame rate before rendering, not after.
- The look frame and the sentence match the same camera as the layout animation.

**Why**
Three inputs, three jobs: the animation carries move, placement, and timing; the frame carries the look; the sentence carries the description. Mixing the jobs (for example, asking the sentence to carry the camera move) is what the layout exists to prevent.

## Phase 3: Render in Brennglas with core nodes only

**Do**
1. Run the workflow in Brennglas through its MCP server, using only ComfyUI core nodes and no custom nodes.
2. Use the published API-format workflow JSON (link in Tools used).
3. Expect 5 seconds at 720p to take about 100 seconds on the author's RTX 3090 (24 GB).

**Check**
- The shot matches the layout's camera move, placement, and timing, and the look frame's style. The benchmark (100 seconds for 5 seconds at 720p on a 24 GB RTX 3090) is the cost check for planning more shots.

**Why**
Core nodes only is a portability choice: the workflow runs without a custom-node install, and the published JSON is the whole recipe. The MCP server is what lets Claude drive it instead of a human clicking through ComfyUI.

## Phase 4: Know what Brennglas is, and what it deliberately excludes

**Do**
1. Use Brennglas as a local frontend: "Brennglas runs locally (AGPL, Windows) and has more than this workflow." Its stated parts: the MCP server ("Claude can plan, render and cut a short spot from a text request"), image models Qwen-Image-2.1, FLUX 3 Klein, Krea 2, and Z-Image, video with LTX-2.5 from a layout or from an image, a cut editor with transitions, music, and an end card, image editing with layers, masks, and blend modes ("a bit like Photoshop"), and an installer ("You start install.bat and it sets up ComfyUI, the nodes and the models for you").
2. Do not expect MiniMax H3 Image in the installer: "in the EU, the UK, the US and South Korea you need a separate license from MiniMax, so it is not in the installer." The author's idea is to "ship the workflow and show the model in the list, but you download the weights yourself." Request form: https://platform.minimax.io/h3-license (linked, not opened).
3. Note audio is next, not shipped: "Next on my list are audio models, so you can make the music for your clips yourself."

**Check**
- A Brennglas install in an excluded country does not contain H3 Image weights. The licence check is geographic, not technical, and the workflow-plus-self-download route is the author's stated workaround, not a bypass.

**Why**
Excluding a model for licence reasons, and saying so in the same post as the workflow, is what keeps the installer legal to ship. Shipping the workflow while the user downloads the weights keeps the recipe public without distributing the licensed weights.

## The human method, distilled

1. Model everything that will be seen, in clay, first. The model invents the unmodeled, and grey shows through. There is no post-fix for an unmodeled entrance.
2. 24 fps, not 25. The frame-rate rule comes from Lightricks and from the author's own doubled-frame failure. Check it before rendering, not after.
3. Three inputs, three jobs. Animation for move/placement/timing, one frame for look, one sentence for description.
4. Core nodes only, workflow published. Portability is the point: the JSON is the recipe, and it runs without custom nodes.
5. Give the style, check the results. The human's stated job in this loop is style input and result checking, not clicking through the render.

## Failure modes

- **Unmodeled entrances.** Anything that comes into frame and was not modeled in the clay is invented by the model, and grey shows through. Fix it in the layout, not in the render.
- **25 fps input.** The author got doubled frames in LTX at 25 fps. Use 24 fps.
- **Expecting H3 Image in the installer.** Excluded in the EU, UK, US, and South Korea for licence reasons. Use the workflow-plus-self-download route the author describes.
- **Expecting a Claude subscription to be required.** Commenter SwingNinja states VS Code Copilot or Antigravity connected to Blender MCP should work without one. The author did not confirm this in the retrieved comments; treat it as an unverified commenter claim, not a verified alternative.

**Depth status:** FULL on the post-text evidence. The exact tools, the three inputs, the 24 fps rule with its failure mode, the 100-second benchmark on named hardware, the core-nodes constraint, and the licence exclusion are all stated by the author. The workflow JSON file itself was not opened; opening it to list its core nodes by name would add detail.
