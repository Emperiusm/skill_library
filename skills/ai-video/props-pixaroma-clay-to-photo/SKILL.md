---
name: props-pixaroma-clay-to-photo
description: "Turn code-generated clay 3D props into realistic images in ComfyUI with the Props Pixaroma node: about 900 props with presets and an editor that fixes shape and camera before an edit model (Qwen Image 2.1, Flux 2 Klein 4B/9B, or Z-Image Turbo with a depth ControlNet) paints realism over the exact same shape and angle, across seven free workflows including multi-prop scenes, materials-by-zones, and adding a prop to an existing photo. PARTIAL: full ASR captions (272 segments) plus description read firsthand; no frame review; the seven workflows and the node code were not inspected; timings and licence statements are the author's. Trigger when a product or prop image needs an exact shape and camera angle that a text prompt alone will not hold."
---

# Props Pixaroma: Clay Props to Realistic Images in ComfyUI

## Purpose

This skill turns a code-generated clay 3D prop into a realistic image in ComfyUI, keeping the exact shape and camera angle of the clay render. Every phase has three parts: **Do** (the action), **Check** (how the human verifies it), and **Why** (the principle). The core method is: pick a clay prop, fix its shape and camera in an editor, and let an edit model paint realism over the exact same shape and camera angle. The prompt owns only the look; the node owns the geometry.

## Source

Video: "900 Free 3D Models in ComfyUI | Turn Clay into Realistic Images (Ep46)" by pixaroma - https://www.youtube.com/watch?v=1WreCBeFDVU (10:55, 8,095 views). Evidence: full captions (272 segments, ASR track `en/asr`) and the description, read firsthand. No frame review. The seven workflows and the node code were not inspected. Linked from the r/comfyui post by pixaromadesign (post 1yg0xys, score 32; full post text unretrievable, Arctic Shift 422). Scout audit 2026-12-09, audit 5.

## Tools used

ComfyUI 0.45.2; Pixaroma nodes 1.4.266 or newer (the Props Pixaroma node is new; an older Pixaroma version shows the node in red); Qwen Image 2.1, Flux 2 Klein 4B and 9B, Z-Image Turbo. Hardware stated: RTX 4090 with 24 GB. Timings stated: about 1.6 seconds per photo with Flux 2 Klein 4B, about 6 seconds with Qwen Image 2.1. Licences per the description: Qwen Image 2.1 under the Qwen Research License (non-commercial use only); Flux 2 Klein 4B and Z-Image Turbo under Apache 2.0 (sellable); Flux 2 Klein 9B non-commercial per the description. Verify licences independently before commercial use; the statements here are the author's.

## Phase 1: Update, download the seven workflows, and stage the inputs

**Do**
1. Update to the latest Pixaroma nodes (1.4.266+) and an up-to-date ComfyUI (tested on 0.45.2). If another node shows in red, update ComfyUI too; update steps are on the help page linked in the description.
2. Download the free pack from the description: a folder with the seven workflows and a `media inputs` folder holding the photo for the last workflow. Copy that photo into the ComfyUI input folder so the last workflow opens with it in place.
3. Read the notes: "Download models" says which files are needed and where they go. Qwen Image 2.1 files from episode 36 can be skipped if already present. The props themselves need no download: they come with the Pixaroma nodes as code.
4. Use the info buttons for the other notes (how to use, run times). The blue nodes with a number are the steps to set; leave the rest as they are.

**Check**
- The Props Pixaroma node must not show in red: red means an old Pixaroma version. The last workflow must open with its photo in place: a missing input photo is a staging failure, not a model failure.

**Why**
Version drift is the classic ComfyUI failure, and the author gates the whole episode on it. The numbered blue nodes are the interface: everything else is fixed, so a user who touches unnumbered nodes is working against the design.

## Phase 2: Pick and pose the prop in the editor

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

## Phase 3: Wire the node's outputs to the edit model

**Do**
1. When the workflow runs, the node makes its images in the browser, but only the ones connected. Outputs: the image output (props in clay); the mask (white where the props are, black everywhere else, for cutting them out); depth and normal (for ControlNets); zones (each part of the prop in one flat colour); two text outputs, prop text (describes the props) and camera text (describes only the camera); width and height as numbers, so the empty latent always matches the clay size and nothing gets stretched.
2. In the workflows, the clay image and the words go to the edit model. Workflow 4 also uses the zones; workflow 5 uses the depth.
3. In Prompt Pixaroma, write only the look: materials and light. Keep the first two sentences as they are: they tell the model to keep the shape and the camera angle. Do not describe the prop itself: the prop text and camera text from the node are added after the user's text. Leave angle words such as "eye level" out of the prompt in the Flux workflows, so the camera text controls the view.

**Check**
- The generated image must keep the clay's shape and camera angle: the Image Compare drag-across check in the video is the author's own verification for the armchair. A result that changes the shape has ignored the first two prompt sentences or the prop text.
- The empty latent must match the clay size via the width/height outputs: a stretched result is a wiring failure, not a model failure.

**Why**
The node, not the prompt, owns the geometry. The prompt owns only the look, and the first two sentences are the contract that stops the edit model from redesigning the prop.

## Phase 4: Run the seven workflows, knowing each model's trade

**Do**
1. Workflow 1 (Qwen Image 2.1): clay armchair to a realistic image. Result keeps the clay shape. Non-commercial licence: for paid work, use the Klein 4B or Z-Image workflows.
2. Workflow 2A (Flux 2 Klein 4B): the fast one. Wine bottle and glass of red wine, camera from above; under 2 seconds on the author's RTX 4090. Because it is fast, try many looks and camera angles.
3. Workflow 2B (Flux 2 Klein 9B): same as 2A, needs more memory, non-commercial per the description. In the author's tests it made cleaner images, with no extra foil cap on the table.
4. Workflow 3 (multi-prop scene, Qwen Image 2.1): laptop, mug, journal, small plant in a pot, each a separate prop, movable and turnable in the editor. The prop text also says where each one stands (far left, further back), so the model knows what goes where. Name each prop with its material and colour in the prompt, then the place and the light. Qwen Image likes to print made-up words on mugs and labels: ask for a mug with no logo and no writing.
5. Workflow 4 (materials by zones, Qwen Image 2.1): the zones image paints every part in one flat colour, and the node tells you which colour is which part. For the perfume bottle, the stopper is red and the glass is blue, each other part its own colour. Write one prompt line per colour, saying what that part should become. The author's correction: in one test a red cap stayed red when asked only for brushed steel, but came out silver when the prompt said "silver brushed steel." Name the real colour too.
6. Workflow 5 (Z-Image Turbo plus depth ControlNet): Z-Image Turbo generates the whole image from the words, and a ControlNet makes it follow the depth image, so the tiki head keeps its shape and place while everything else comes from the prompt. Depth keeps only near and far, so the model is freer: good for a new material or a whole new place. Keep the camera near eye level: with the camera high above, the author got a front view instead.
7. Workflows 6/7 (add a prop to an existing photo): load the photo, load image Pixaroma, pick a sunflower in a pot in the Props node, and turn the camera to about the same angle as the photo. The clay gives the shape but not the place: write in the prompt where the prop goes in the room, next to the things already there. Qwen adds the sunflower with the light of the photo and the rest of the room stays as it was. Load Image shrinks a big photo first: a very big photo at full size took a tester almost half an hour and the whole photo came out changed, not just the new prop.

**Check**
- Workflow 4: a part that keeps its clay colour has a prompt that named the material but not the colour. Workflow 5: a front view from a high camera is the known failure; lower the camera. Workflows 6/7: Qwen generates the whole prop even when the clay shows only part of it, so zoom out until the prop fits the frame and crop later.
- The foil-cap artefact: with Klein 4B, a small foil cap kept showing up on the table next to the bottle. Try a few seeds, or the 9B model.

**Why**
Each model buys a different trade: Qwen edits precisely but is non-commercial and slow; Klein 4B is fast and sellable but invents small props; 9B is cleaner but non-commercial; Z-Image with depth is freest but loosest on the camera. The workflow choice is the licence and artefact choice, not just a speed choice.

## AAA studio practice

Ubisoft La Forge is the AAA anchor for treating a ComfyUI graph as a production pipeline rather than a one-off generation. Its Generative Base Material prototype runs in ComfyUI in three stages: texture image generation from text or reference inputs, CHORD image-to-material estimation converting one texture into Base Color, Normal, Height, Roughness, and Metalness maps, and material upscaling from CHORD's 1024 optimum by 2x or 4x to 2K and 4K assets for real-time production. Ubisoft chose ComfyUI because the prototype is multi-stage, and the stages can run independently or be embedded in an existing production system. The Props Pixaroma node is the same shape in miniature: a code-generated clay render plus mask, depth, normal, zones, and text outputs feeding an edit model, with each stage separable. The discipline to borrow is stage independence: a clay, depth, or zones output that cannot be inspected and reused on its own is not a pipeline stage, it is a hidden intermediate. CHORD itself is released under a Research-Only license, so no production use is claimed for it here; the transfer is the staging discipline, not the model. Source: https://blog.comfy.org/p/ubisoft-open-sources-the-chord-model

Moment Factory supplies the geometry-lock analogue. Its ComfyUI projection-mapping workflow is built around architectural surface templates from the start, and ControlNet injects structural information from those templates directly into diffusion, enforcing scale, layout, and spatial logic early. Once a direction is approved, the workflow does not reset: the team inpaints specific regions, preserves composition, and upscales selected outputs to 18K in about 20 minutes, and swapping the surface template late in the process reran the whole pipeline without re-authoring assets. That is the Props Pixaroma contract stated in production terms: the clay render, zones, and depth are the template, the prompt owns only the look, and an approved shape and camera must survive the realism pass unchanged. Moment Factory is an experiential studio, not a game studio, and its numbers are its own; the transferable practice is template-first conditioning plus approval that pushes forward instead of rebuilding. Source: https://blog.comfy.org/p/case-study-how-moment-factory-reimagined

Series Entertainment supplies the scale discipline for the seven workflows. It rebuilt production around ComfyUI by treating workflows as long-term production assets rather than one-off steps, reaching 100,000+ assets across games and video and shipping multiple Netflix titles, with pipelines running from quick 512x512 single-emotion tests to high-resolution batch generation on the same workflows, and results up to 180x faster than manual processes taking six hours or more per asset. The Props Pixaroma equivalent is the fast-model ladder already in Phase 4: run the cheap, fast Klein 4B pass first to approve shape, camera, and look, then promote only approved setups to the slower Qwen or 9B passes, on the same workflow, instead of re-prompting each model from scratch. Series is a games and video studio case study, not a AAA game studio; its counts are vendor-published case-study figures, not measurements from this skill. Source: https://blog.comfy.org/p/case-study-how-series-entertainment

**Agent automation**

Keep a `props-manifest.json` beside the workflow files, written by the agent, with: `versions` (ComfyUI version and Pixaroma node version, with the 1.4.266 floor recorded), `prop` (prop name, preset name, and every slider value that differs from the preset, plus the drink-inside and stand settings where applicable), `camera` (camera choice and angle, recorded as set last, per Phase 2), `clay_size` (width and height from the node's numeric outputs), `outputs_wired` (which of clay, mask, depth, normal, zones, prop text, camera text, width, height are connected), `model` (edit model used, with its licence field copied from the episode's statement and a `licence_reverified` boolean that must be set by a fresh independent check before any commercial use), `prompt_contract` (whether the first two shape-and-camera sentences are present verbatim in the workflow, recorded as read, not quoted here), `seed`, and `measured_seconds` (locally measured run time, kept separate from the author's stated timings).

Agent-executable gates:

1. Version gate: read the manifest and fail the run if the Pixaroma node version is below 1.4.266 or the node shows in red. A red node is a version failure, not a prompt failure, per Phase 1.
2. Geometry-lock gate: check the workflow connections so the empty latent size comes from the node's width and height outputs, and check that the prompt contract sentences are present and the camera was set after the last prop change. A stretched result or a reframed camera fails this gate before any model is blamed.
3. Zones gate: for Workflow 4, list every zones colour in the manifest with its prompt line, and fail if any colour has a prompt line naming a material without naming the real colour. The red-cap failure in Phase 4 is the regression this gate exists to catch.
4. Low-res-first ladder gate: run the Klein 4B pass first, record the shape and camera acceptance against the clay in the manifest, and only then promote to Qwen Image 2.1 or Klein 9B. A final-model run with no accepted fast pass recorded is an unapproved promotion.
5. Licence gate: if the run is for paid work, fail before generation when the model is Qwen Image 2.1 or Klein 9B, per the episode's licence statements, unless `licence_reverified` is true and records a different licence from an independent check. The 4B and Z-Image workflows are the paid-work routes in the skill as written.
6. Photo-insert gate: for Workflows 6/7, record the input photo's size after the Load Image shrink step and whether the whole prop fits the frame. A prop cropped by the frame, or a full-size photo that changes the whole image, fails before the edit model runs.

## The human method, distilled

1. **Shape and camera belong to the node, look belongs to the prompt.** Keep the first two prompt sentences fixed.
2. **Set the camera last.** Picking another prop reframes it.
3. **Name the real colour.** "Brushed steel" keeps the red cap; "silver brushed steel" changes it.
4. **No logo, no writing, on mugs.** Qwen invents words otherwise.
5. **Zoom out until the whole prop fits.** The model generates the whole prop even from a partial clay view.
6. **Paid work means 4B or Z-Image.** Qwen Image 2.1 and Klein 9B are non-commercial in this episode's terms.

**Depth status:** PARTIAL (full ASR captions, 272 segments, plus description read firsthand; no frame review; the seven workflows and the node code were not inspected; timings and licence statements are the author's, not measurements). Genuine Pixaroma ecosystem reappearance (same author, Ep46, new node), distinct from the FLUX 3 Klein 19-workflow pack row and the seamless-pattern row.
