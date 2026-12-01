---
name: sorant-comfyui-video-studio
description: "Build Sora-style video on your own GPU with Soran't, a Next.js frontend over a local ComfyUI instance (MIT): text/image/reference-to-video, MiniMax H3 character swaps with SAM 3.1 tracking and per-shot choices at cuts, remixes to 8 minutes chained in ~13s windows, consistent voices across scenes, MiniMax Music 3 beat-matched videos, upscales to 1080p/4K. Trigger when a video studio must run locally with no subscription or per-second billing. PARTIAL: author post text and comments only; no workflow files or node settings."
---

# Soran't: Local ComfyUI Video Studio

## Purpose

This skill reconstructs the exact workflow the developer discloses, step by step, so another agent can follow the same process. Every phase has three parts: **Do** (the action), **Check** (how the human verifies it), and **Why** (the principle). The project's core method is: keep every model and render on the user's own GPU behind one Next.js frontend, so Sora-style video creation costs GPU time instead of a subscription, credits, or sending footage to a hosted service.

## Source

- Post: "I built a free, open-source video studio on top of ComfyUI — character swaps, cameos, remixes, and music videos, on your own GPU" by reticulated_net (the developer) — https://www.reddit.com/r/comfyui/comments/1y81h3z/ (score 51, 14 comments retrieved, none adding workflow detail). Video: https://v.redd.it/omqifng89g4i1. Scout audit 2026-11-30, audit 2.
- Repo: https://github.com/pwillia7/sorant (MIT licensed; model weights carry their own licences). Linked demo clips (a character-swap clip and a Paddington Bear swap into The Terminal) were not retrieved in this run; no swap quality is claimed firsthand here.

## Tools used

Next.js frontend over the user's own ComfyUI instance; ComfyUI 0.45+ (tested 0.46); MiniMax H3 with SAM 3.1 tracking; MiniMax Music 3; Node 20.9+/pnpm. No ComfyUI custom-node list is given beyond the H3/SAM/Music components named in the post. Do not claim node names that are not stated.

## Phase 1: Install locally, with an agent-assisted setup

**Do**
1. Install on an NVIDIA GPU machine with 64 GB system RAM, ComfyUI 0.45+ (tested 0.46), and Node 20.9+/pnpm. The author: "Setup is more involved than a hosted service — there's a coding-agent-assisted install (docs/agent-setup.md) that does most of it."
2. Budget disk: 43 GB for Text to Video alone, 104.7 GB for every workflow.
3. Check the model weights' own licences before redistributing anything made with them; the code is MIT, the weights carry their own licences.

**Check**
- The install question the author most wants answered is what breaks on the reader's card: "If you try it, I'd especially like to hear what breaks on your card — that's the feedback that actually improves the setup."

**Why**
The honest-requirements section is the post's core argument: the price of "no subscription, no credits, no hosted service" is a real local install with real disk and VRAM costs, stated up front instead of discovered mid-render. An agent-assisted install is the mitigation for that cost, not a claim that setup is easy.

## Phase 2: Size the workflow to the VRAM tier

**Do**
1. Run everything at full size on 24 GB VRAM (tested on the author's RTX 3090).
2. At 16 GB, run every workflow at the default 0.5 MP frame size.
3. At 12 GB, work at small sizes. The author does not state which sizes.

**Check**
- The tier is the check: if a workflow fails, drop a tier before blaming the workflow. No per-workflow VRAM table is given.

**Why**
One workflow with three documented size tiers is more honest than one recommended card. The tier table turns "will it run on my GPU" into a lookup instead of a forum question.

## Phase 3: Swap a character with H3 + SAM 3.1 tracking, per shot

**Do**
1. Give a reference (pictures, song, voice, or clip) for Reference to Video. The studio also does Text to Video and Image to Video.
2. Run the character swap on MiniMax H3 with SAM 3.1 tracking. The demo clip in the post is one character swap, original and swapped side by side.
3. Make per-shot choices at camera cuts, and regenerate individual segments rather than the whole clip.
4. Accept the speed: "about 13 minutes per 5-second segment at 1 MP on my RTX 3090, so it's not fast, but there's no per-second billing." The author contrasts this with ComfyUI's own H3 nodes, which "charge per second now; here the only cost is your GPU time."

**Check**
- The swap must hold across camera cuts, which is why choices are per shot and regeneration is per segment. The post's own demo clip barely shows the swapped character (the author corrects this in a comment and links a second clip, Paddington Bear swapped into the customs desk scene from The Terminal, "on screen the whole time"). The linked clips were not retrieved, so no swap quality was read firsthand.

**Why**
Tracking plus per-shot choice is what makes a swap survive a cut: the tracker follows the character, and the human re-decides at each cut instead of letting one bad segment poison the clip. Segment regeneration is the same principle as the install honesty: pay in time, in small pieces, instead of paying per second or re-rendering everything.

## Phase 4: Remix long, keep voices consistent, match music to the beat

**Do**
1. Remix clips up to 8 minutes, chained in "~13s windows" (author's words).
2. Build multi-scene videos with consistent voices across scenes (mechanism not stated).
3. Generate music with MiniMax Music 3 and make beat-matched music videos.
4. Generate and edit images, and upscale to 1080p/4K (upscaler not named).

**Check**
- No check is stated for voice consistency, music matching, or upscale quality. A commenter asks what Remix mode is and how far a video can be remixed; no answer from the author is in the retrieved comments.

**Why**
Chaining short windows is how an 8-minute clip is built from a model that renders in seconds-long segments: the window is the unit, and consistency (voices, character, music beat) is the property that has to survive across windows. The post states the properties, not the mechanisms that guarantee them.

## Failure modes

- **Wrong VRAM tier.** Running full size on a 16 GB or 12 GB card fails or crawls. Fix: drop to the documented tier (0.5 MP at 16 GB, small sizes at 12 GB) before changing anything else.
- **Install breakage on untested cards.** Setup is the known hard part. Fix: report exactly what breaks on the card, per the author's request; the agent-assisted install covers most of it, not all of it.
- **Weak demo clip.** The attached clip barely shows the swapped character. Fix (author's own): link a clip where the swapped character is on screen the whole time, and say plainly that the first clip was the wrong one.
- **Licence surprise.** Code is MIT; weights are not. Fix: check each weight's licence before redistributing anything made with it.

## AAA studio practice

No named AAA studio was found publishing this exact Soran't studio, and none is claimed here. The practices below are the production-grade versions of its four moves: tracking a swap through cuts, keeping a voice consistent across scenes with consent recorded, chaining short windows into a long clip, and running a multi-stage ComfyUI pipeline with the stages recorded separately.

- **A swap survives a cut only if it is re-decided per shot, with no single recipe.** ILM's FaceSwap on *Indiana Jones and the Dial of Destiny* worked shot by shot, combining machine learning over archival footage with a fully CG head from a Medusa scan and Facial Action Coding System shapes, with extra witness cameras and Flux tracking reconstructing the on-set performance; ILM's Robert Weaver states there was "not a single recipe that was cooked up that could be done for all shots". Soran't's per-shot choices at cuts and per-segment regeneration are the same discipline at local scale: the tracker follows the character, and the human re-decides at each cut, with the decision recorded per segment. Sources: https://beforesandafters.com/2024/01/14/heres-the-different-tech-and-artistry-industrial-light-magic-employed-to-de-age-harrison-ford-for-indiana-jones-and-the-dial-of-destiny/?amp and https://www.inverse.com/entertainment/indiana-jones-5-dial-of-destiny-vfx-ilm-faceswap
- **Tracking is a mask track per object, kept as its own deliverable.** Meta's SAM 3.1 Video returns one isolated mask track per detected subject, tracking up to 16 simultaneous objects frame by frame, handling fast motion, partial occlusion, and complex backgrounds, with a text prompt naming the object category. That is vendor documentation for a hosted utility, not a studio production record, and it is cited for the deliverable shape only: one mask track per subject, with a stable identity across the clip, saved beside the swap so a lost track is visible as a missing track, not as a bad swap. Source: https://help.scenario.com/articles/1128251817-sam-3-1-video-by-meta
- **A consistent voice across scenes starts with a recorded performance and a consent record.** CD Projekt Red recreated the late Polish actor Miłogost Reczek's voice for *Cyberpunk 2077: Phantom Liberty* by having another actor perform the new lines and passing them through Respeecher voice conversion, after receiving express permission from Reczek's family; Respeecher reports the source performer tried to mimic Reczek's performance and the conversion was built from high-quality studio recordings of the original actor. The production lesson for this studio is the record, not the tool: every voice reference gets a consent field and a source-performance field in the manifest before generation, and a voice with no consent record is not generated. No voice-consistency mechanism is stated in this skill's source, and none is claimed here. Source: https://www.respeecher.com/case-studies/how-respeecher-and-cd-projekt-red-preserved-the-voice-of-cyberpunk-2077s-viktor-vektor
- **A multi-stage ComfyUI pipeline is recorded stage by stage, with the native resolution of each stage stated.** Ubisoft La Forge's CHORD pipeline is three stages in ComfyUI (texture generation, CHORD image-to-material estimation, material upscaling), with CHORD operating optimally at 1024 and the third stage upscaling all channels 2x or 4x to 2K and 4K assets. The discipline to borrow is the stage ledger: each workflow stage records its own input size, output size, and model, so an upscale to 1080p or 4K is never mistaken for native-resolution generation. Soran't's upscaler is unnamed in its source, and no upscaler is named here. Source: https://blog.comfy.org/p/ubisoft-open-sources-the-chord-model

**Agent automation**

Write `sorant-run-manifest.json` beside every run, before declaring the run done, with exactly these fields: VRAM tier and frame size, workflow name, segment window in seconds and segment index, mask-track identity per segment, per-shot choice per camera cut, minutes per segment, voice reference consent record (present or absent, with the record's location), and the licence of each model weight used. Fail the run if any field is empty, and fail a voice run outright if the consent record is absent. Then run these gates in order: (1) tier gate, the frame size must match the documented VRAM tier (full size at 24 GB, 0.5 MP at 16 GB, small sizes at 12 GB) or the run is re-tiered before any workflow change; (2) cut gate, at every camera cut, record the per-shot choice and the mask-track identity, and regenerate the segment, never the whole clip, when a choice fails; (3) window-chain gate, record the join between consecutive windows and inspect the join frames at full size, labeling the join check as an inference from the chaining design, since no overlap or join rule is stated in the source; (4) voice gate, a multi-scene run must name the same voice reference and consent record for every scene, or the inconsistent scene is listed for review; (5) licence gate, no output is redistributed until each weight's licence field is filled. No ComfyUI node name, tracking parameter, voice mechanism, or upscale setting may be written into this manifest unless it was read from the workflow actually used.

## The human method, distilled

1. **State the honest requirements first.** VRAM tiers, RAM, disk, versions, and licence caveats come before the feature list's payoff, because they are "the part that matters" (author's words).
2. **Price in GPU time, not in credits.** Every speed admission (13 minutes per 5-second segment) is paired with the cost it replaces (per-second billing).
3. **Regenerate the segment, not the clip.** Per-shot choices at cuts and individual segment regeneration keep one failure small.
4. **Correct the demo in public.** When the attached clip barely shows the swap, the author says so and links a better one, rather than letting the weak demo stand.
5. **Ask for breakage reports, not praise.** The feedback requested is what breaks on other cards, because that is what improves the setup.

**Depth status:** PARTIAL. The feature set, the VRAM/disk/RAM tiers, the swap stack (MiniMax H3 + SAM 3.1), the segment timing, and the install path are all stated exactly by the author. No node list, workflow file, tracking parameters, voice-consistency mechanism, music parameters, or upscale settings are stated, and the comments add no workflow detail. What would reach FULL: the repo's workflow definitions and the agent-setup doc, plus the linked demo clips watched firsthand. Do not invent node names, settings, or quality claims: none is stated.
