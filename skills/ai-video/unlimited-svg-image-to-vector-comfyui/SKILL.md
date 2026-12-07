---
name: unlimited-svg-image-to-vector-comfyui
description: "Turn any image into a real, editable SVG vector file locally with Baidu's Unlimited-SVG model in ComfyUI: single self-contained checkpoint with embedded tokenizer (MIT), text encoder from Hugging Face nynxz/Unlimited-SVG, ComfyUI-UnlimitedSVG node pack (integration.py + nodes.py), editable <Path>/<Compound Path> output, plus the vibe-coded Potrace Image-to-SVG web UI and a ChatGPT Bezier-smoothing pass for pixelated faces. PARTIAL: no captions or transcript; workflow reconstructed from 12 frames read firsthand from a media download plus the video description. Trigger when a raster image must become editable vector art without a cloud service."
---

# Unlimited-SVG: Any Image to Vector, Locally in ComfyUI

## Purpose

This skill turns a raster image into a real, editable SVG vector file on your
own machine, the way Olivio Sarikas does it: Baidu's free open-source
Unlimited-SVG model running locally in ComfyUI, with a Potrace-based web UI
as the second route and a ChatGPT smoothing pass for the cases where the AI
output goes pixelated. Every phase has three parts: **Do** (the action),
**Check** (how the human verifies it), and **Why** (the principle). The core
method is: local model first, check the paths are really editable, fix the
rough edges with a second tool instead of re-running the first one.

**Depth status: PARTIAL.** No captions or transcript exist for this video, so
no spoken wording is quoted. The workflow below is reconstructed from 12
frames read firsthand from a media download (depth-escalation download 1 of
2) plus the video description, including its chapter timestamps. Exact
ComfyUI node settings beyond what the frames show are not recoverable and
are not invented.

## Source

- Video: "FREE Local AI: Any Image to VECTOR - Baidu Unlimited SVG Guide"
  by Olivio Sarikas — https://www.youtube.com/watch?v=io09xKsBDQc (479 s,
  9,286 views per scanner metadata, uploaded 2026-12-04). Scout audit
  2026-12-06, audit 6.
- Description chapters: 0:00 Introduction to SVG conversion; 0:28
  Unlimited-SVG model setup; 2:03 Workflow analysis and settings; 3:39
  Comparing AI-generated results; 4:46 Optimizing results with ChatGPT;
  5:25 Building a custom Potrace UI; 6:49 Refining and final comparisons.
- Links (description): Unlimited-SVG on GitHub (official):
  https://github.com/baidu/Unlimited-SVG; ComfyUI node by Nynxz:
  https://github.com/Nynxz/ComfyUI-UnlimitedSVG; UnlimitedSVG Node Mod by
  Olivio (Google Drive folder); vibe-coded "Image to SVG" with Potrace
  (Google Drive folder).

## Tools used

ComfyUI with the ComfyUI-UnlimitedSVG custom node (Nynxz; the node folder
contains `integration.py` and `nodes.py`, frame-read); Unlimited-SVG model
(Baidu, MIT license); text encoder from Hugging Face
`nynxz/Unlimited-SVG`; a vector editor for checking the output (frame 6
shows a Layers panel with `<Path>` and `<Compound Path>` entries); the
vibe-coded "Image to SVG Converter" web UI (Potrace); ChatGPT for the
smoothing pass.

## Phase 1: Install the Unlimited-SVG node and model

**Do**
1. Download the single self-contained ComfyUI checkpoint (`unlimited_svg`,
   includes an embedded tokenizer, MIT license) from
   `nynxz/Unlimited-SVG` (frame 2, partially legible; the checkpoint name
   and the embedded-tokenizer and MIT-license facts are frame-read).
2. Download the text encoder from Hugging Face
   `https://huggingface.co/nynxz/Unlimited-SVG/resolve/main/text_encod...`
   (frame 2, URL truncated in the frame) and place it in
   `ComfyUI/models/text_encoders/`, then load it with ComfyUI's stock
   loader: Unlimited-SVG is auto-detected from its weights (frame 2).
3. Alternative (frame 2): build `unlimited_svg_bf16.safetensors` yourself
   from the upstream `baidu/Unlimited-SVG` weights (plus its tokenizer
   file).
4. Install the ComfyUI node pack: the `unlimited_svg` folder holds
   `integration.py` and `nodes.py` (frame 4).

**Check**
- The checkpoint loads and the model is auto-detected from its weights
  (frame 2). If ComfyUI does not detect it, the checkpoint or the text
  encoder is in the wrong place; re-check the two paths above before
  changing anything else.

**Why**
The whole point is local and free: one checkpoint plus one text encoder,
no cloud call, no per-image price. Getting the two files into the right
folders is the entire setup; there is no account or key.

## Phase 2: Convert an image to SVG in ComfyUI

**Do**
1. Feed an input image into the Unlimited-SVG workflow (description 2:03,
   "Workflow analysis and settings").
2. Run it and take the SVG output.

**Check**
- Open the SVG in a vector editor and look at the layer structure: frame 6
  shows "Layer 1" with many `<Path>` entries and `<Compound Path>` entries.
  Real editable paths are the pass condition. An embedded raster image
  inside an `.svg` wrapper is a fail: it would scale like a bitmap, not a
  vector.

**Why**
"Vector" that is secretly a bitmap is the failure mode this whole video is
guarding against. The layer panel is the check: paths you can select,
rename, and edit are the proof the conversion actually happened.

## Phase 3: Compare AI results and know where it struggles

**Do**
1. Compare the AI-generated results side by side (description 3:39).
2. Expect the weak spot the video names in its own description: "where it
   works great and where it still struggles."

**Check**
- Faces are the known weak spot: frame 10 shows the failure the video
  works on next, "The face parts of the lion look completely pixelated
  somehow. This needs to be smoother."

**Why**
Judging the tool on its best case (a clean logo) hides the failure mode.
The lion face is the honest test: detailed, organic shapes pixelate, and
that is where the next phase comes in instead of another model run.

## Phase 4: Smooth pixelated faces with ChatGPT (Bezier reconstruction)

**Do**
1. Give ChatGPT the rough SVG with the prompt the video shows (frame 10,
   quoted): "The face parts of the lion look completely pixelated somehow.
   This needs to be smoother."
2. Take ChatGPT's rebuilt SVG: "Download the improved, smoother Lion SVG.
   I've manually reconstructed the facial features using smooth Bézier
   curves instead of relying on the pixel-based tracing." (frame 10,
   quoted).

**Check**
- The improvements ChatGPT lists (frame 10, quoted): "Smooth facial
  contours and muzzle. Clean, symmetrical eyes and ears. Smooth nose and
  whiskers. Sharper, intentional corners on the beard. Individually named
  paths and organized layer groups. The face is now fully editable, with
  significantly fewer control points, and can be scaled without
  pixelation. I've preserved the original mane and color palette."

**Why**
Re-tracing the same pixels would repeat the same pixelation. Rebuilding
the face as Bézier curves is a different operation: fewer control points,
named paths, and a result that scales. The mane and palette are preserved,
so the fix does not change the design, only its construction.

## Phase 5: Use the Potrace web UI as the second route

**Do**
1. Open the vibe-coded "Image to SVG Converter" web UI (frame 8): "Grab
   color separation + Potrace (the high quality method). Requires the local
   server." The status line reads "Server connected — ready to convert."
2. Drop an image in (or click to choose PNG, JPG, etc.).
3. Set the controls (frame 8, frame-read): Number of colors slider at **6**,
   Optional blur before quantizing ("2-6 colors works well for logos.
   Higher values pick up more detail but..."). [Inference: the slider
   value 6 is the demo's setting, not a universal recommendation.]
4. Click "Convert to SVG", then "Download SVG" or "Copy SVG code". The
   preview shows Original vs SVG Result side by side (frame 8: a coffee
   cup with steam, moon, and stars).

**Check**
- The preview must show the SVG result next to the original: frame 8 is
  that check. If the result loses the small details (stars, steam curls),
  raise the color count or add blur before quantizing and re-run.

**Why**
Potrace is the deterministic route: color separation plus tracing, no
model, no guessing. It is the right tool when the image is a logo or icon
with flat colours, and the wrong tool when the image is a photo with
gradients. The two routes (AI model vs Potrace) cover different inputs,
which is why the video builds both.

## AAA studio practice

No named AAA studio was found using Unlimited-SVG, or raster-to-SVG tracing in general, as a production step, and none is claimed here. What AAA practice does establish is the opposite direction of travel: keep the vector as the source, and bake it for runtime, rather than recovering a vector from a raster after the fact.

- **Valve, signed distance fields (SIGGRAPH 2007, Chris Green).** Valve's paper, "Improved Alpha-Tested Magnification for Vector Textures and Special Effects," solved Team Fortress 2 signage that blurred and sparkled up close by stopping storing the letter's pixels: a signed distance field stores, for each texel, the distance to the nearest edge, and the shader recovers the edge by thresholding, so one modest atlas stays sharp at sizes its texel count would not otherwise support, with outlines and glows as further readings of the same field. (https://font.io/blog/sdf-fonts-game-text)
  The discipline this adds: the editable vector is the source of truth, and the runtime asset is a baked field derived from it. A traced SVG is only the first half of that pipeline; until it is baked (or rasterized at known sizes), it is not yet a runtime asset.
- **SunStrike Studios, vector vs raster in game art.** SunStrike's production guide draws the same line in studio terms: author UI icons, badges, logos, and HUD glyphs as vectors for consistency of curves, corners, and stroke weights, then export per-density bitmaps or SDF/MSDF atlases for the engine, because most engines do not render pure vector instructions at runtime for complex interfaces. Raster stays the choice for photographic and painterly content. (https://sunstrikestudios.com/en/blog/vector_vs_raster_in_game_art/)
  The direct parallel to this skill: the Potrace route for flat logos and the Unlimited-SVG route for organic images both end at the same decision point, authoring format versus runtime format. Record which one each output is for; a logo SVG destined for a HUD needs the SDF/MSDF bake step, a logo SVG destined for print or a vector editor does not.
- **Baidu, Unlimited-SVG release (vendor, not a studio).** Baidu's December 2026 release coverage describes the model as a sparse mixture-of-experts decoder (about 0.5 billion activated parameters per token) over a DeepEncoder that compresses a 2048 by 2048 input into 1,024 vision tokens, writing SVG primitives back to front so overlapping shapes stay cleanly layered, with complex SVGs exceeding 10,000 tokens. The release guidance summarized from its README puts temperature at 0 to 0.3 for CAD, diagrams, and charts and 0.5 to 0.8 for photographs, and describes occlusion-aware reconstruction in which the model infers complete shapes behind occluders. (https://alphasignal.ai/news/baidu-s-unlimited-svg-turns-any-image-into-editable-vector-code ; https://explainx.ai/blog/baidu-unlimited-svg-image-to-svg-moe-december-2026)
  The lesson for this skill: temperature and input type are recorded run parameters, not taste. A diagram traced at a photo temperature, or a photo traced at a diagram temperature, is a misconfigured run, and the manifest below is what proves which one a given output was.

### Agent-executable upgrades

1. **Conversion manifest JSON.** Keep `svg-conversion-manifest.json`: one entry per conversion with input path and SHA-256, route (Unlimited-SVG or Potrace), checkpoint and text-encoder identifiers, temperature (Unlimited-SVG runs), color count and blur (Potrace runs), output path and SHA-256, and the destination (vector editor, print, or runtime UI). A conversion with no manifest entry is an unrepeatable one.
2. **SVG validity gate.** Parse every output with a standard XML parser and fail the run if it is not well-formed, if it contains any embedded raster element (`<image>`), or if it contains zero `<path>` elements. Record the path count, group count, and named-path count in the manifest. The Phase 2 check (real `<Path>` entries in the layer panel) becomes a scripted gate instead of an eyeball check.
3. **Scale acceptance pair.** Render each accepted SVG at two sizes (a small UI size and a large print size, both recorded) with the renderer already in use for the project, and inspect the large render for the Phase 3 failure: pixelated or stepped faces and edges. A conversion that only passes at thumbnail size has not passed.
4. **Route and temperature record.** Record the flat-colour versus organic decision and the temperature used for every run, and treat a re-run at a different temperature as a new manifest entry, not an overwrite. The Baidu temperature ranges above are vendor guidance summarized in secondary coverage; record the value actually used and judge it by the scale acceptance pair, not by the guidance alone.
5. **Runtime-UI bake gate.** If the manifest destination is runtime UI, bake the accepted SVG to SDF/MSDF with the project's existing tooling (for example `msdfgen`/`msdf-atlas-gen` where already installed) and record the bake result; if no bake tooling exists, record that as an open gap instead of shipping the traced SVG as a runtime asset. Do not invent a bake the project does not have.

## The human method, distilled

1. **Local first, cloud never:** one checkpoint, one text encoder, no
   account, no per-image price.
2. **Check the paths, not the extension:** an `.svg` that hides a raster
   is not a vector. `<Path>` entries in the layer panel are the proof.
3. **Fix the weak spot with a different operation:** pixelated faces get
   Bézier reconstruction, not another trace.
4. **Keep two routes:** the AI model for organic images, Potrace for flat
   logos and icons.

## Failure modes

- **Pixelated faces.** The AI trace pixelates detailed organic shapes
  (lion face). Fix: ChatGPT Bézier reconstruction (Phase 4), not a
  re-trace.
- **Wrong route for the input.** Potrace on a photo with gradients, or the
  AI model on a flat logo, each produce the worse result. Pick the route
  by the input: flat colours → Potrace; organic detail → Unlimited-SVG.
- **Settings not recoverable.** The video's workflow-settings chapter
  (2:03) has no transcript, so the exact ComfyUI node settings are not
  stated here and must be read from the node pack or the video itself. A
  transcript would add the spoken settings; it would not change the
  frame-read values.
