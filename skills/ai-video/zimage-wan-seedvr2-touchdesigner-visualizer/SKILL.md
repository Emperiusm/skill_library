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

## Production practice

No named AAA game studio publishes an audio-reactive music-visualizer rig of this kind, and none is claimed here. The practice below comes from live-visuals and TouchDesigner production, where the discipline is the same as in a game engine's audio system: the analysis must be separated into bands with known latency, and the visuals must be driven by the analysis, not decorated with it.

- **Derivative, TouchDesigner audio analysis: FFT bands are the control signal.** TouchDesigner's Audio Spectrum CHOP converts audio to a frequency spectrum, with FFT size controlling the trade between frequency resolution and recency (larger sizes are more accurate but represent older sound), smoothing to stop values jumping frame to frame, and output length controls to reduce cook time; the documented guidance is that a 2048-sample FFT at 44.1 kHz looks at about 50 ms, or 3 frames. (https://docs.derivative.ca/Audio_Spectrum_CHOP)
  The direct parallel to this skill: kicks pushing the footage forward (Phase 4) must come from a named band with a named FFT size and smoothing, not from "the music". The kick-mapping gate below records band, threshold, and smoothing, so a kick that fires late or double-fires can be diagnosed instead of re-tweaked blindly.
- **Derivative / EssentiaTD: onset and BPM as first-class signals.** The Essentia CHOP Suite brings professional audio analysis into TouchDesigner as native C++ CHOPs: spectrum and mel bands, MFCCs, pitch and key, onset and BPM tracking, and EBU R128 loudness, in real-time per-frame and batch full-file modes, with the v2.0 change giving each analyzer its own FFT because a shared spectrum forced one FFT size onto conflicting needs (a 4096 window blunted onset detection, cutting its F1 from 0.47 to 0.13 on a measured reference). (https://derivative.ca/community-post/asset/essentiatd/75075)
  The lesson for this skill: one analysis window does not serve every trigger. A kick trigger needs a short window for sharp onsets; a brightness or timbre trigger can afford a long one. The multi-band record below keeps the two apart; a rig with one FFT size driving every effect repeats the mistake EssentiaTD v2.0 removed.
- **Live-visuals production: latency and frame rate are the show.** Live-visuals practice treats FPS and latency as the two focus points for music-responsive visuals, with the music dominant over the images when played live, and TouchDesigner/Notch graphs mapping live audio amplitude and FFT bands, MIDI/OSC, and sensor input onto geometry, particles, and shaders in lockstep with sound, rendered live every night on arena stages. (https://www.heavym.net/music-visuals-for-live-performance/ ; https://tothecut.com/atlas/realtime-touchdesigner/)
  The discipline this adds: a visualizer is performed, and performance has a budget. The set log below records frame rate and trigger latency per set, so "it felt late" becomes a measured number with a cause (analysis window, upscale load, or playback rate).

### Agent-executable upgrades

1. **Visualizer manifest JSON.** Keep `visualizer-manifest.json`: one entry per clip with source still (Z-Image Turbo, isolated/centred/black), Wan 2.2 mode (loop with same image at both ends, or morph between two flowers), step mode (4-step speed LoRA draft only, or full steps for finals), SeedVR2 7B upscale record and output resolution (4K), and the TouchDesigner effect chain applied (time slicing, thermal/x-ray scan, ASCII glitch, optical-flow labels, grain, red halation). A clip with no manifest entry has not been prepared for the set.
2. **Uniformity gate.** Before the set, verify every clip is 4K, every loop is seamless (same image at both ends, verified by comparing first and last frames), and no final uses the 4-step speed LoRA. A set with mixed resolutions or a flattened-motion final fails the gate; the fix is a re-render, not a live adjustment.
3. **Kick-mapping record.** Record the kick trigger: FFT band and bin range, FFT size, smoothing value, threshold, and the footage-advance behaviour it drives, plus a test recording showing kicks advancing footage in time with the track. If footage advances without a kick, the rig is not listening (Phase 4 check), and the record is what proves it.
4. **Subject-suitability log.** Record the subject class per clip (soft organic: flowers, jellyfish; rigid/mechanical) and the motion-quality verdict, per the author's rule that soft subjects animate far better in Wan than rigid ones. A rigid-subject clip that reads poorly is a subject choice to revisit, not a settings failure to chase.
5. **Set performance log.** Record per set: frame rate, trigger latency from kick to visible advance, and any dropped or stalled clips, with the hardware (single RTX 4090, all local) noted. The log is the performance budget; a set with no log has no evidence it ran cleanly.

## The human method, distilled

1. **Stills that survive cropping.** Isolated, centred, black.
2. **Loops by construction.** Same image at both ends; morphs between two flowers.
3. **Drafts fast, finals full.** Speed LoRA flattens motion; full steps are the final.
4. **Soft subjects animate better.** "Soft organic subjects (flowers, jellyfish) animate far better in Wan than rigid or mechanical ones." Pick the subject the model is good at.

**Depth status:** PARTIAL (full post text; comments unretrievable despite two fallback attempts; full video not retrieved; no frame review).
