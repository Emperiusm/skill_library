---
name: minimax-h3-i2v-template-start-end-images
description: "Make a product commercial with MiniMax H3 image-to-video in local ComfyUI using the template workflow video_minimax_h3_i2v: pin the product with a start image and an end image, direct 3 shots with one ChatGPT-written prompt, and check named details against the real product, because the preserve-exact-design instruction alone does not hold small details. PARTIAL: full prompt and workflow name stated by the author; no steps, resolution, VRAM, seed, or sampler stated. Trigger when a product shot must stay identical to the real product across an AI video. Variant, distinct from the character-swap H3 skills: identity pinning by end image, not by LoRA or reference module."
---

# MiniMax H3 Image-to-Video Template Workflow: Start and End Images Pin the Product

## Purpose

This skill reconstructs the exact workflow the author discloses, step by step, so another agent can follow the same process. Every phase has three parts: **Do** (the action), **Check** (how the human verifies it), and **Why** (the principle). The workflow's core method is: pin the product with a start image and an end image, and let a ChatGPT-written 3-shot prompt direct the camera, light, and sound around it.

## Source

- Post: "Just want to appreciate how good some models are now." by Gold_Reserve_6213, https://www.reddit.com/r/comfyui/comments/1y9idtz/just_want_to_appreciate_how_good_some_models_are/ (score 139, 23 comments, 23 retrieved). Video: https://v.redd.it/hi6m5bgg3t4i1. Scout audit 2026-12-01, audit 5.
- Cross-links: this is a variant of the MiniMax H3 family, distinct from `minimax-h3-character-swap-comfyui`, `minimax-h3-character-swap-nomask-lowvram`, and the RefMod identity skills. Those pin identity with a LoRA or a reference module; this workflow pins a product with an end image. Do not merge their settings: no LoRA, RefMod, step count, or sampler is stated here.

## Tools used

ComfyUI (local run, per the author), template workflow `video_minimax_h3_i2v`, MiniMax H3 image-to-video. Start image and end image supplied by the author. Prompt written with ChatGPT, per the author. No ComfyUI version, steps, resolution, VRAM, seed, or sampler is stated; do not claim any.

## AAA studio practice

No named AAA studio case for MiniMax H3 itself was found, and none is claimed. The practices below come from the production first-frame/last-frame interfaces of the video models studios use for previz and product work, applied here to the MiniMax H3 workflow without importing their settings.

- **Boundary frames are the keyframes.** Google Cloud documentation for Veo lists first-and-last-frame generation as a supported mode, with Veo 2.0 and Veo 3.1 models supporting it, and clips of 4, 6, or 8 seconds in 16:9 or 9:16 at up to 4K. The discipline is the same as traditional keyframing: the two stills fix the opening and closing composition, and the prompt describes only the motion between them. Source: https://docs.cloud.google.com/vertex-ai/generative-ai/docs/video/generate-videos-from-first-and-last-frames
- **Multi-keyframe chains, not one long prompt.** ComfyUI documentation for Kling 4.0 image-to-video states it animates a sequence of keyframes: an optional first frame, up to eight middle frames, and an optional last frame, ten images in total, with per-shot prompts, where the clip takes the aspect ratio of the first keyframe and the duration is the sum of the shot durations. Applied here: split a multi-shot commercial into one keyframe pair per shot, and chain shots by reusing the previous shot's end image as the next shot's start image, so each shot lands where the next one begins. Source: https://docs.comfy.org/tutorials/partner-nodes/kling/kling-4-0
- **The preserve instruction is not a fidelity check.** The button failure in Phase 1 is the evidence: an instruction plus two images did not preserve a small named detail. Production practice is to verify named details against the real product frame by frame, after generation, rather than trusting the conditioning. The agent-executable form of that check is below.

**Agent automation (this skill only, no settings imported)**

1. Write a `keyframe-manifest.json` before generating: start image path and SHA-256, end image path and SHA-256, aspect ratio, one entry per shot with its camera move and lighting, and the list of named product details to preserve (buttons, ports, logos, text, proportions). Refuse to generate until the manifest lists every named detail visible in the start image.
2. Frame-pair contract check: verify the start and end images share aspect ratio and lighting direction, and that every named detail in the manifest appears in both images or is explicitly marked as entering or leaving frame in a named shot. Record any mismatch in the manifest before generation; do not silently generate across a mismatched pair.
3. After generation, extract the first frame, one frame per shot boundary, and the last frame with `ffmpeg`, and score each named detail present or absent in a `fidelity-check.json`. A take fails if any named detail is absent or altered. The two-bar button failure in this skill is the regression case: a take that drops it is rejected, and the fix is a new take with that detail named in the prompt, not a claim that the preserve instruction held.
4. Chain check: when shots are chained, verify by SHA-256 that the end image of shot N and the start image of shot N+1 are the same file, and log the chain in the manifest. A chain break is a failed run, not a cosmetic difference.

## Phase 1: Pin the product with a start image and an end image

**Do**
1. Use the template workflow in ComfyUI called `video_minimax_h3_i2v`. The author confirms: "its the template workflow in Comfyui called video_minimax_h3_i2v". Run it locally.
2. Supply a start image (Picture 1, the Steam Deck) and an end image.
3. Instruct the model to preserve the exact design, proportions, button placement, controls, screen, materials, and original appearance of the device, and to begin Shot 1 with the exact composition and positioning from Picture 1.
4. Forbid additions in the prompt: "No transparent materials, exposed circuitry, internal components, additional objects, floating elements, text overlays, or environmental changes." and "Maintain the exact Steam Deck design throughout."

**Check**
- A commenter asks whether the end image helps keep the Steam Deck's shape from drifting. The author does not answer that question in the retrieved comments. Another commenter (GeologistHuge231) agrees "having both the start and end image probably keeps the workflow super straightforward". That is a commenter's reading, not a measured result, and is labeled as such.
- The fidelity check that does exist is a failure: commenter recitegod states "the model did not put two bars on this described button" (the two-stripe button in the top-right corner), so "this video is not consistant with the real product." The author does not answer how to write the prompt to conform to that button in the retrieved comments.

**Why**
Start-plus-end pinning is the author's only stated identity mechanism: two fixed images bound the shot, and the preserve-exact-design instruction is repeated in the prompt's opening and closing. The button failure shows the limit of that mechanism: an instruction plus two images did not preserve a small named detail.

## Phase 2: Direct 3 shots with one prompt

**Do**
1. Shot 1, The Reveal: the Steam Deck rests on a dark reflective surface in an infinite black studio with a subtly polished obsidian floor. A subtle blue light gradually illuminates one side, followed by warm orange rim lighting from the opposite direction. The camera slowly pushes toward the console.
2. Shot 2, Precision and Detail: an extreme macro tracking shot across the analog sticks, directional pad, ABXY buttons, trackpads, shoulder buttons, and finely textured grip surfaces. A narrow amber spotlight travels across the device; cool blue reflections create depth. "Extremely shallow depth of field and carefully controlled focus transitions give the shot a premium technology-commercial aesthetic."
3. Shot 3, The Hero Presentation: a dramatic low-angle beauty shot. The Steam Deck slowly rises a few centimeters above the reflective surface and begins a smooth, controlled rotation, then returns to a perfectly composed hero position against the absolute black background. Blue and orange highlights travel along its curved edges.
4. Keep the environment consistent throughout: "The background remains completely consistent throughout every shot." The overall direction is stated as "Luxury gaming hardware advertising, precision macro cinematography, photorealistic materials, physically accurate lighting and reflections, sophisticated camera movements, dramatic studio illumination, and premium commercial production quality."

**Check**
- The author offers no per-shot check. The only quality evidence in the thread is the commenters' praise ("such a great example of a simple i2v workflow") and the single fidelity failure in Phase 1. No frame count, duration, or resolution is stated.

**Why**
One prompt carries environment, lighting, camera, and sound for all three shots, so the model has one consistent world to hold. The prompt's own structure (environment first, shots second, sound third, overall direction last, preserve-design instruction at both ends) is the directing discipline: the constraint is stated before and after the spectacle.

## Phase 3: Direct the sound the model cannot record

**Do**
1. Specify sound design in the prompt: "Deep cinematic electronic bass pulses establish the atmosphere. Authentic tactile button presses, subtle joystick movements, and mechanical control clicks emphasize the hardware. Smooth electronic whooshes accompany transitions, while a rising futuristic synthesizer builds toward the final reveal. End with a deep, restrained bass impact followed by a gradual fade into silence."
2. Accept the author's stated authorship: the prompt came from ChatGPT from the author's idea, and "im sure it can be improved with better prompts" (author).

**Check**
- No audio check is stated. Whether the generated video carries the specified sound is not confirmed in the retrieved comments.

**Why**
Sound is directed in text because the image-to-video workflow has no recorded audio to carry. The prompt treats sound as part of the shot direction, not as a post step.

## Failure modes

- **Named detail dropped despite the preserve instruction.** The two-bar top-right button was not conformed. Fix: check named details against the real product frame by frame; do not trust the preserve instruction alone. No prompt fix for this failure is stated by the author.
- **End-image benefit assumed, not measured.** Whether the end image prevents drift is asked but unanswered. Fix: test with and without the end image before claiming it pins the shape.
- **Prompt authorship hidden.** The prompt was ChatGPT-written from the author's idea. Fix: record that, and that the author says better prompts would improve it, so the prompt is the part to iterate, not the workflow name.

## The human method, distilled

1. **Pin both ends.** A start image and an end image bound the shot; the preserve-exact-design instruction is stated at the opening and the close.
2. **Write one world, then three shots.** Environment and lighting first, shot breakdown second, so the model holds one consistent background.
3. **Admit the prompt is the weak link.** The author credits ChatGPT for the prompt and says better prompts would improve it; the button failure is the evidence that the prompt, not the workflow, is what to fix next.

**Depth status:** PARTIAL. The workflow name, the local run, the start/end-image mechanism, and the full prompt are stated exactly by the author. No steps, resolution, VRAM, seed, or sampler is stated, and the fidelity failure is documented but unresolved. What would reach FULL: the workflow file or a run log with steps and resolution. Do not invent settings, and do not import LoRA or RefMod settings from the character-swap skills: none is stated here.
