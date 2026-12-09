---
name: vibe-coded-comfyui-nodes-and-frontend
description: "Vibe-code ComfyUI simplifications with an LLM: build the exact workflow in ComfyUI first, export its API form, then have ChatGPT/Claude/Grok wrap it as a standalone frontend app (Moss Studio UI, prompt recall) or as simplified custom nodes (Face Detailer and Ultimate SD Upscale reduced to the settings actually changed, model loader inside), installed in ComfyUI/custom_nodes with a full restart. PARTIAL: full captions for both videos; generated code not inspected or run. Trigger when ComfyUI's node graph is too complex for the person who has to use it."
---

# Vibe-Coded ComfyUI Nodes and Frontends

## Purpose

This skill wraps a proven ComfyUI workflow in the simple interface its user actually wants, using an LLM to write the wrapper. Every phase has three parts: **Do** (the action), **Check** (how the human verifies it), and **Why** (the principle). The core method is: build the exact workflow in ComfyUI first, export its API form, and have an LLM wrap it in the simple interface you actually want, either a standalone app or a simplified node.

## Source

Videos: "ChatGPT Built Me a Better ComfyUI" by Olivio Sarikas — https://www.youtube.com/watch?v=Rm4btmX9MtM (5:08, 20,583 views); "Stop Using Bloated ComfyUI Nodes – Make Your Own" by Olivio Sarikas — https://www.youtube.com/watch?v=XAVciuSRUa0 (6:31, 6,966 views). Evidence: full captions and descriptions for both, read firsthand. Both videos were caption-blocked on 2026-12-01; full captions were retrievable this run, so this is the first deep analysis of either. The generated code and node packs were not inspected or run. Scout audit 2026-12-08, audit 8.

## Tools used

ComfyUI (API workflow export); ChatGPT, Claude, or Grok (LLM, vibe-coding); Moss Studio UI (the author's built frontend, in `ComfyUI/custom_nodes`); Face Detailer and Ultimate SD Upscale node packs (as simplification targets, including the ComfyUI Ultimate SD Upscale folder and its JS folder); SAM / segmentation face-detection variants in Face Detailer. Model named: MOSS (image model) in the frontend video; "Turbo Laura" [sic] with CFG 1 in the captions. No ComfyUI version stated; do not claim one.

## Phase 1: Build the exact workflow in ComfyUI first, then export its API form

**Do**
1. In ComfyUI, build the workflow that "matches exactly the results and uses exactly the steps you want", with all models downloaded. A ready-made workflow from the internet works the same way.
2. Go to File → Export the API version of the workflow.
3. Upload that API workflow file to the LLM of choice (ChatGPT, Grok, or Claude) and ask for the simple UI based on it. The LLM shows a design preview first (sample images, not real generations).

**Check**
- The exported workflow must produce the wanted result before any wrapping: the wrapper cannot fix a workflow that does not already work. The preview is a design mock, not a generation: judge the layout, not the sample images.

**Why**
The API export is the contract between the node graph and the app. Everything downstream (frontend, simplified node) is a presentation of that one workflow, which is why the workflow is built and proven before anything is wrapped.

## Phase 2a: Wrap it as a standalone frontend app

**Do**
1. Have the LLM generate the Moss Studio UI: ratio pop-down, megapixels slider, face-fixing toggle, Generate button, timeline, and a running timer telling the user what it is doing.
2. Unpack the generated zip into the ComfyUI folder's `custom_nodes` folder (the author's build is the Moss Studio folder there), restart ComfyUI, and open the domain the LLM gives.
3. Use prompt recall: drop in an older generated image and the app reads out its prompt, seed, steps, CFG, and ratio, then sends all of them, or individual ones, to the generation settings. The author notes the negative prompt "doesn't really play any role in the Turbo Laura because CFG is one which ignores the negative prompt."

**Check**
- A dropped image must repopulate prompt, seed, steps, CFG, and ratio: if any field stays blank, the recall is incomplete. Generation must run through the ComfyUI API against the exported workflow, locally and free: a cloud call breaks the premise.

**Why**
The frontend exists so a beginner never sees a node graph. Prompt recall is the feature that makes iteration cheap: the last good image is the next generation's settings.

## Phase 2b: Wrap it as simplified custom nodes

**Do**
1. For a brand-new node (example: an output-size node): have the LLM build a node with a size slider, text input, or presets for often-used sizes, plus PNG/JPEG save, quality, file name, output folder, and transparent-background (white or black) options.
2. For an existing complex node: zip the whole node-pack folder (e.g. the ComfyUI Ultimate SD Upscale folder, JS folder included) and upload it to the chat so the LLM works on the real files; it returns a simplified version "not overriding anything in the folder of the original node." Face Detailer simplifies from three boxes (plus the B-box model and the SAM-vs-segmentation choice) to one box with the model loader inside; Ultimate SD Upscale simplifies the same way, model loader included.
3. Copy the LLM-prepared files into `ComfyUI/custom_nodes`, in a folder for your own node pack (merging with the existing folder via the GS folder step the captions describe, so existing content is not lost), then fully stop ComfyUI (close the CMD window) and restart it so the new nodes load.

**Check**
- The simplified node must expose only the settings actually changed, with the model loader inside it: if the original three boxes are still required, the simplification failed. After restart, the new nodes must appear: a restart skipped is the classic failure, and the author stresses closing ComfyUI down completely before restarting.

**Why**
Complex nodes are complex because they serve every user. A personal simplified node serves one user, and the LLM's job is to delete everything else without breaking the underlying pack. The zip-upload step matters: the LLM must see the real files, not a description of them.

## AAA studio practice

Ubisoft La Forge's CHORD pipeline is the AAA anchor for wrapping a ComfyUI graph so artists touch only what matters. CHORD is a three-stage ComfyUI workflow: texture image generation, CHORD image-to-material estimation into Base Color, Normal, Height, Roughness and Metalness, and material upscaling, with CHORD operating optimally at 1024 and upscaling 2x or 4x to 2K and 4K assets for real-time production. Ubisoft chose ComfyUI because the prototype is multi-stage and ComfyUI provides an integrated framework for texture synthesis, material estimation and upscaling, with fine-grain control through ControlNets, image guidance and inpainting. The workflow outputs PBR texture sets that integrate directly into DCC tools and game engines for prototyping and placeholder assets. Source: https://blog.comfy.org/p/ubisoft-open-sources-the-chord-model

The AAA difference is staging plus a frozen contract, not a friendlier canvas. The graph is split into independently runnable stages, each stage's output is a checkable asset set, and the artist-facing surface exposes only the stage inputs. That is the same shape as this skill's Phase 1 contract: prove the workflow, freeze its API export, then wrap it. Do not claim Ubisoft ships simplified Face Detailer or Ultimate SD Upscale nodes; no such claim was found. The CHORD custom nodes are Ubisoft's own nodes for its own stages, which is the pattern to copy, not a precedent for the specific simplifications here.

A second, non-AAA source documents the execution layer this skill's frontend relies on. ComfyUI's API format is a flat JSON object keyed by node id, submitted with POST /prompt, with progress over WebSocket and completed outputs under /history. A production pipeline holds a workflow template, fills parameters per job, submits, follows progress, and files outputs with enough metadata to reproduce them. Source: https://andrewaltimit.github.io/Documentation/docs/ai-ml/production-pipelines.html

**Agent automation**

Keep a `vibe-comfyui-run-manifest.json` beside the exported workflow, written by the agent on every wrap, with these fields, all recorded, none invented: `workflow_api_sha256` (hash of the exact exported API JSON), `workflow_proven` (true only if the exported workflow produced the wanted result before wrapping), `exposed_settings` (the only settings the wrapper exposes), `hidden_settings` (settings present in the API workflow but not exposed, with their frozen values), `model_files` (names and paths of models the workflow loads), `restart_verified` (true only after a full stop and restart shows the new nodes), and `cloud_calls` (must be an empty list for the local premise; any entry fails the run).

Agent-executable gates, run in order:

1. Freeze gate: hash the API export before any LLM prompt. If the workflow changes after wrapping starts, re-hash and re-prove it; never wrap a hash that was not proven.
2. Subset gate: check every exposed setting exists in the API workflow and every hidden setting has a frozen value in the manifest. A wrapper setting with no backing node input is a fabrication, not a simplification.
3. Prompt-recall gate: drop a previously generated image into the frontend, read back prompt, seed, steps, CFG and ratio, and compare each field against the image's recorded settings. Any blank or mismatched field fails recall.
4. Restart gate: after copying files into `ComfyUI/custom_nodes`, stop ComfyUI completely and restart it, then list the loaded nodes. A refresh without a restart does not count.
5. Local-only gate: record every network request the frontend makes during one generation. A cloud call fails the local premise stated in Phase 2a.

## The human method, distilled

1. **Workflow first, wrapper second.** Prove it in ComfyUI, export the API form, then wrap.
2. **Delete, don't redesign.** The simplified node keeps only the settings actually changed.
3. **Feed the LLM the real files.** Zip the node-pack folder; descriptions drift.
4. **Restart fully.** New nodes load on a clean restart, not a refresh.

**Depth status:** PARTIAL (full captions + descriptions for both videos; no frame review; the generated code and node packs were not inspected; no independent verification that the generated frontends/nodes work as described).
