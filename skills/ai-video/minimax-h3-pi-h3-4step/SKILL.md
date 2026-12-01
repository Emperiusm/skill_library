---
name: minimax-h3-pi-h3-4step
description: "Run MiniMax H3 video generation with the PI-H3 LoRA adapter at 4 steps (potentially 2) in ComfyUI on 6 GB VRAM: the final step directly predicts pixels, skipping the traditional video VAE decoder. Same-author comparison vs the HyperFlow 6-step workflow on the same prompt at ~0.7 MP / 5s: 9 minutes vs 8 minutes, so not faster on the author's hardware, but better at motion, text, faces, speech, and sharpness. Trigger when a low-VRAM H3 workflow is needed and quality matters more than wall-clock speed. PARTIAL: post and comments only; workflow file supporter-gated, no node settings."
---

# MiniMax H3 PI-H3 LoRA: 4-Step Pixel-Predicting Video

## Purpose

This skill reconstructs the exact workflow the author discloses, step by step, so another agent can follow the same process. Every phase has three parts: **Do** (the action), **Check** (how the human verifies it), and **Why** (the principle). The video's core method is: replace the video VAE decoder with a final step that directly predicts pixels, using the PI-H3 LoRA adapter at 4 steps (potentially 2), and compare it honestly against the author's own HyperFlow workflow on the same prompt.

This is a distinct variant from the other H3 skills in this library, including `minimax-h3-hyperflow-6gb` (14B HyperFlow, 6 steps, no LoRA, FaceFix + RelayVSR): different adapter, different step behaviour, different quality profile. Read that skill for the HyperFlow baseline this variant is compared against; do not copy its sampler, step count, or timings into this workflow.

## Source

- Post: "HyperFlow in ComfyUI 2X Faster MiniMax H3 Alternative + 6GB VRAM!" by cgpixel23 — https://www.reddit.com/r/comfyui/comments/1y7lygq/ (score 97, 18 comments reported, 15 retrieved). Video: https://v.redd.it/xwh02ir2tc4i1. Scout audit 2026-11-30, audit 4.
- Workflow links in the post: Google Drive file and https://civitai.com/articles/40033/hyperflow-in-comfyui-2x-faster-minimax-h3-alternative-6gb-vram (not opened in this run). Tutorial video https://youtu.be/Q9y4km0DKyw (not retrieved; YouTube 429 hard stop in this run). The complete low-VRAM workflow, including "the configuration and settings used for this comparison", is available to paid supporters only, per the author; it was not inspected.

## Tools used

MiniMax H3 with the PI-H3 LoRA adapter; the author's previous HyperFlow 6-step workflow as the comparison baseline; ComfyUI (low-VRAM workflow, version not stated in this post). No sampler, scheduler, LoRA strength, or node names are stated in the retrieved text. Do not claim settings that are not stated.

## Phase 1: Run the comparison on identical inputs

**Do**
1. Build a custom low-VRAM ComfyUI workflow for PI-H3.
2. Compare PI-H3 against the previous HyperFlow 6-step workflow "using the same prompt, around 0.7 MP resolution and 5 seconds duration" (author's words).
3. Test prompts "specifically designed to stress style consistency, text, facial quality, fast movement and audio/speech" (author's words).

**Check**
- Same prompt, same resolution (~0.7 MP), same duration (5 seconds): the comparison is controlled on the three variables the author names. No prompt texts are given, and the workflow file with the settings is supporter-gated, so the comparison cannot be reproduced from the retrieved text.

**Why**
A same-prompt, same-resolution, same-duration comparison is the only kind that can support a quality claim. The stress-test prompt set is chosen to attack the known weak points (faces, text, fast motion, speech) instead of showcasing easy cases.

## Phase 2: Read the timing result against the title

**Do**
1. Record the generation times: "about 9 minutes with PI-H3 at 4 steps vs 8 minutes with HyperFlow at 6 steps" (author's words), so "the speed difference wasn't huge on my hardware."
2. Note the mechanism that was supposed to make PI-H3 faster: "the final step directly predicts pixels, skipping the traditional video VAE decoder."
3. Note the step-count claim: 4 steps, "can potentially go down to 2 steps" (author's words).

**Check**
- The title claims "2X Faster". The author's own numbers do not support it on his hardware: PI-H3 took longer (9 minutes vs. 8), at fewer steps (4 vs. 6). The honest reading is that the speed win is in steps, not in wall-clock time on this hardware, and the title overclaims. No hardware is named in this post. Do not repeat the title's speed claim as a fact.

**Why**
Step count is not wall-clock time. A decoder-skipping final step can save work per step while the adapter's per-step cost eats the saving; only the measured minutes decide, and here they decide against the title. This skill reports the author's numbers, not the title.

## Phase 3: Read the quality result, with its failure modes

**Do**
1. Take the author's quality finding: "in my tests, PI-H3 performed better with fast/dynamic motion, text rendering, faces, speech, and overall frame sharpness/detail" (author's words).
2. Take the commenter-reported failure modes, attributed, not as author claims: distant faces are "always tough on low vram workflows without a second pass" (Capital-Attempt-3012); a tester reports eyes drifting or displaced at low resolution and asks for face recompute integrated into the workflow, linking an eye-correction doc (No-Tap6022, who also shares the workflow repo https://github.com/Mantux775/ComfyUI-and-side-Projects/tree/main/HyperFlow%20in%20ComfyUI and reports a 2-step attempt "geting slower" and "a bit shaky"); "Skipping the traditional video VAE decoder on the final step is honestly the biggest win here" (Federal_Signature708).
3. Take the audio findings, attributed: audio "is still done via the original audio VAE" (Apprehensive_Sky892, answering a question about lip sync on speech prompts); a commenter suggests decoupling audio entirely, generating it first at the smallest resolution with max steps for perfect audio, then doing video second and merging (squired), and points to ComfyUI-H3-FaceFix-PixelAILabs for the face issue.

**Check**
- The quality win and the face failure coexist: PI-H3 is better at faces in the author's stress tests and still loses distant faces without a second pass in testers' hands. Both are reported; neither cancels the other.

**Why**
A fast video method's failure modes cluster where the pixels are smallest (distant faces, eyes) and where the decoder skip touches sound (audio VAE, lip sync). The fixes commenters propose are second passes: a face-recompute pass and an audio-first pass, each isolating one failure instead of re-running the whole generation.

## Failure modes

- **Title overclaim.** "2X Faster" is not supported by the author's own 9-vs-8-minute numbers. Fix: quote the minutes, not the title.
- **Distant faces drift.** Eyes drift or displace at low resolution without a second pass. Fix (commenter-proposed): integrate face recompute / FaceFix as a second pass; do not expect the 4-step generation to hold distant faces alone.
- **2-step attempt gets slower and shakier.** A tester reports the 2-step attempt "geting slower, and a bit shaky". Fix: treat 2 steps as experimental, not as the working configuration; 4 steps is the tested configuration.
- **Audio/lip-sync drift.** Audio goes through the original audio VAE; lip sync on speech prompts is the reported weak point. Fix (commenter-proposed): generate audio first at smallest resolution with max steps, then video, then merge.

## AAA studio practice

No named AAA studio was found publishing this exact PI-H3 adapter workflow, and none is claimed here. The practices below are the production-grade versions of its three moves: few-step generation, per-shot face finishing, and measuring wall-clock time instead of trusting a step-count headline.

- **Few-step generation is distillation, and distilled models carry their own settings.** Distillation trains a fast few-step student from a slow teacher, and a LoRA adapter is the small patch clipped onto the base model; distilled models typically bake guidance in, so guidance is turned off or set to 1.0. Four steps is described as the common production sweet spot, with one step the sharpest trade. That guidance and step guidance is general distilled-model practice, not PI-H3's own settings: this skill states no sampler, scheduler, guidance, or LoRA strength for PI-H3, and none may be copied in from another H3 variant. Source: https://www.forasoft.com/learn/ai-for-video-engineering/articles-ai/diffusion-acceleration-lcm-hypersd-animatediff-lightning
- **A decoder-skipping final step is one lever among several, and each lever is recorded separately.** TurboDiffusion combines rCM step distillation with sparse attention and 8-bit quantization, reducing sampling from about 100 steps to 3 or 4 on Wan2.1/Wan2.2 models, with a reported 100 to 200 times end-to-end speedup on a single RTX 5090. Those figures are the paper authors' claims, not a production deployment record, and they do not transfer to PI-H3's 9 minutes. The production lesson is the recording discipline: step count, adapter, quantization, and minutes are separate fields, because a step saving can be eaten by per-step cost, exactly as the author's 9 vs 8 minutes show. Source: https://vladbogo.substack.com/p/turbodiffusion-accelerating-video
- **Face work is per shot, with no single recipe, and the automated pass is only most of the work.** ILM's FaceSwap on *Indiana Jones and the Dial of Destiny* worked shot by shot, combining machine learning over archival footage with a fully CG head built from a Medusa scan and Facial Action Coding System shapes; ILM's Robert Weaver states there was "not a single recipe that was cooked up that could be done for all shots", and the work used extra witness cameras and Flux tracking to reconstruct the on-set performance. The parallel for this workflow is the second pass commenters propose: distant faces get a face-recompute pass judged shot by shot, never a blanket setting applied to the whole clip. Sources: https://beforesandafters.com/2024/01/14/heres-the-different-tech-and-artistry-industrial-light-magic-employed-to-de-age-harrison-ford-for-indiana-jones-and-the-dial-of-destiny/?amp and https://www.inverse.com/entertainment/indiana-jones-5-dial-of-destiny-vfx-ilm-faceswap
- **Studios put a custom model behind an iterative, controllable toolset, not behind a speed headline.** Lionsgate and Runway built a model customized on Lionsgate's proprietary catalog, intended to generate cinematic video that filmmakers iterate with controllable tools, for pre-production and post-production augmentation rather than replacement. The discipline to borrow is the iteration record: what was tried, on what reference, with what result, kept beside the output so a later run can be compared honestly. Source: https://runway.com/news/runway-partners-with-lionsgate

**Agent automation**

Write `pi-h3-run-manifest.json` beside every run, before declaring the run done, with exactly these fields: prompt text or prompt hash, resolution in megapixels, duration in seconds, step count, adapter name, baseline workflow name, wall-clock minutes, hardware name, distant-face second-pass verdict (pass, fail, or not run), and audio/lip-sync verdict. Fail the run if any field is empty, because an unrecorded comparison cannot be reproduced. Then run these gates in order: (1) controlled-comparison gate, the PI-H3 run and the HyperFlow baseline run must share prompt, resolution, and duration in their manifests, or the comparison is invalid and no quality claim is recorded; (2) wall-clock gate, record measured minutes and never derive speed from step count, and quote the minutes, not the title, in any summary; (3) 2-step gate, a 2-step run stays experimental until its own manifest shows it is not slower and not shakier than the 4-step manifest on the same prompt; (4) distant-face gate, inspect distant faces and eyes at full size on the first, middle, and last frames, and route any drift to the face-recompute second pass instead of re-running the whole generation; (5) audio gate, record whether audio went through the original audio VAE and whether lip sync held, and log the audio-first two-pass variant as a separate manifest, not as a correction to the video manifest. No sampler, scheduler, guidance, or LoRA strength value may be written into this manifest unless it was read from the workflow file actually used.

## The human method, distilled

1. **Compare against your own previous workflow, on the same prompt.** The baseline is the author's HyperFlow 6-step workflow, not a stranger's number.
2. **Report the minutes, even when they contradict the title.** 9 vs. 8 minutes is stated plainly, with "the speed difference wasn't huge on my hardware."
3. **Stress the weak points on purpose.** Style consistency, text, faces, fast movement, and audio/speech are the test set, not the showcase set.
4. **Let testers find the second-pass failures.** Distant-face drift and audio handling surfaced in comments, with concrete fixes proposed (face recompute, audio-first two-pass).
5. **Gate the settings, not the finding.** The workflow file and comparison settings are supporter-gated; the method, the numbers, and the quality finding are public.

**Depth status:** PARTIAL. The adapter, the step counts, the decoder-skip mechanism, the controlled comparison setup, the timings, and the quality finding are all stated by the author; the failure modes and fixes are stated by named commenters. No node settings, sampler, scheduler, LoRA strength, or hardware is stated, the workflow file is supporter-gated and uninspected, and the tutorial video was not retrieved. What would reach FULL: the workflow file or the tutorial transcript, with the settings used for the comparison. Do not pad this skill with settings from the HyperFlow skill or any other H3 variant: the settings are different and gated.
