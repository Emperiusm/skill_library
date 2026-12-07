---
name: zimage-wan-seedvr2-touchdesigner-visualizer
description: "Build an audio-reactive music visualizer 100% locally: Z-Image Turbo stills isolated and centred on black, Wan 2.2 I2V 14B first/last-frame loops and morphs (4-step speed LoRA for drafts, full steps for finals), SeedVR2 7B upscale of every clip to 4K, played live in TouchDesigner with kicks pushing the footage forward. PARTIAL: full post text; comments unretrievable. Trigger when a live music set needs generated footage that reacts to the track."
---

# Z-Image to Wan to SeedVR2: Audio-Reactive Visualizer, Played Live in TouchDesigner

## Purpose

This skill builds a music visualizer that is performed live: generated footage, upscaled in advance, driven by the track itself. Every phase has three parts: **Do** (the action), **Check** (how the human verifies it), and **Why** (the principle). The core method is: generate stills that survive any crop, animate them into seamless loops, upscale them all, then play them live against the music.

## Source

Post: "Audio-reactive visualizer for my track: Z-Image → Wan 2.2 → SeedVR2, played live in TouchDesigner" by fredremotion (Remotion) — https://www.reddit.com/r/comfyui/comments/1ydppgw/ (score 162, 19 comments). Evidence: the full post text (992 characters), read firsthand. Comments were unretrievable this run (Arctic Shift HTTP 422; PullPush returned zero), so no comment corrections exist in this audit, and the "full video in the comments" was not retrieved. The native Reddit clip was not frame-reviewed. Scout audit 2026-12-07, audit 7.

## Tools used

ComfyUI; Z-Image Turbo; Wan 2.2 I2V 14B (first/last-frame mode); SeedVR2 7B; TouchDesigner. Hardware: a single RTX 4090, all local. No ComfyUI version or per-clip timings stated; do not claim them. Distinct from the TouchDesigner POPs softbody and Generative Lexicon Press skills: this is a live music-visualizer rig, not a physics sim or typography system.

## Phase 1: Generate crop-proof stills with Z-Image Turbo

**Do**
1. Generate each still with Z-Image Turbo: "each flower isolated and centred on pure black, so it survives any crop and works for projection."

**Check**
- The still must survive a crop: isolated subject, centred, pure black background. A still that needs its edges fails the projection use.

**Why**
Projection crops unpredictably. Centring on black makes the crop a framing choice, not a data loss.

## Phase 2: Animate with Wan 2.2 first/last-frame, full steps for finals

**Do**
1. Animate with Wan 2.2 I2V 14B in first/last-frame mode: the same image at both ends for seamless loops; two different flowers for the morphs between them.
2. Use the 4-step speed LoRA for drafts only. For finals, use full steps: "Wan's 4-step speed LoRA is great for drafts but flattens the motion. For finals, full steps make a real difference."

**Check**
- Loops must be seamless: same image at both ends is the mechanism. Motion must not read flattened: if it does, the speed LoRA was used for a final.

**Why**
First/last-frame mode makes the loop a property of the generation, not of the edit. The speed LoRA trades motion quality for speed, and that trade is only acceptable in a draft.

## Phase 3: Upscale every clip to 4K with SeedVR2

**Do**
1. Upscale every clip to 4K with SeedVR2 7B "before it goes into the set."

**Check**
- Every clip is upscaled before the set, none after: the set receives uniform 4K material.

**Why**
Upscaling is a preparation step, not a rescue step. Doing it per clip before the set keeps the live rig's inputs consistent.

## Phase 4: Play live in TouchDesigner, driven by the music

**Do**
1. Play all clips live through a TouchDesigner rig that listens to the music: "kicks push the footage forward, plus time slicing, thermal and x-ray scan passes, ASCII glitches, optical-flow tracking labels, film grain and red halation."

**Check**
- The kick must push the footage: audio reactivity is the check, not a visual effect layered on top. If the footage advances without the kick, the rig is not listening.

**Why**
The visualizer is performed, not played back: the music drives the footage, so the set and the track stay in the same time.

## The human method, distilled

1. **Stills that survive cropping.** Isolated, centred, black.
2. **Loops by construction.** Same image at both ends; morphs between two flowers.
3. **Drafts fast, finals full.** Speed LoRA flattens motion; full steps are the final.
4. **Soft subjects animate better.** "Soft organic subjects (flowers, jellyfish) animate far better in Wan than rigid or mechanical ones." Pick the subject the model is good at.

**Depth status:** PARTIAL (full post text; comments unretrievable despite two fallback attempts; full video not retrieved; no frame review).
