---
name: h3-continuity-studio-v22-inplace-edits
description: "Edit a rendered MiniMax H3 clip in place with H3 Continuity Studio v2.2 in ComfyUI: regenerate only a marked [In, Out] range on the 17-frame latent grid from .safetensors with both ends pinned, cut non-destructively on a DAW-style timeline, prompt-assist at three levels, and wrap any image model as a still_image subgraph for cast/location continuity. Trigger when a multi-shot H3 clip has one bad range and re-rolling from frame 0 would drift the good frames. PARTIAL: post text and comments only; the author's walkthrough was not read, no node settings or VRAM figures stated."
---

# H3 Continuity Studio v2.2: In-Place Latent Edits for Multi-Shot MiniMax H3

## Purpose

This skill runs multi-shot MiniMax H3 editing the way H3 Continuity Studio v2.2 does it: fix only the bad range, on the latent grid, with everything around it locked, instead of re-rolling a clip from frame 0 and watching the good frames drift. Every phase has three parts: **Do** (the action), **Check** (how the human verifies it), and **Why** (the principle). The video's core method is: edit only the bad range, on the latent grid, with everything before and after it locked.

**Depth status: PARTIAL.** Built from the author's full post text (2,633 characters) and all 7 retrieved comments. The linked walkthrough (ricardoambrogi.com, latent-pinning technical notes) was not read, no node settings, VRAM figures, or drift/shift measurements are stated, and the commenter's head-turn face-consistency question is unanswered in the retrieved comments. Verify settings against the repo and docs before running in production.

## Source

- Post: "H3 Continuity Studio v2.2: biggest update so far" by rambrogi — https://www.reddit.com/r/comfyui/comments/1ycr3p2/h3_continuity_studio_v22_biggest_update_so_far/ (r/comfyui post 1ycr3p2, score 95, 7 comments, posted 2026-12-04 10:33 ET).
- GitHub (MIT, example workflows): https://github.com/KadoBOT/ComfyUI-H3-Continuity-Studio — Docs: https://kadobot.github.io/ComfyUI-H3-Continuity-Studio/
- Walkthrough (not read in this run): https://ricardoambrogi.com/notes/h3-continuity-studio-v2-2
- Scout audit 2026-12-05.

## Tools used

ComfyUI; MiniMax H3; H3 Continuity Studio v2.2.0 (open-source node pack + timeline UI, MIT); ComfyUI native `Generate Text` node (Qwen 3.5 / Gemma 4) or any OpenAI-compatible endpoint (LM Studio, Ollama, Strata); `still_image` subgraph wrapping any image model (Qwen Image 2.1, H3 Image, MOSS, Fibo, Krea, Flux named). No ComfyUI or image-model versions are stated.

## Phase 1: Edit one range in place, on the latent grid

**Do**
1. Mark an `[In, Out]` span on a rendered clip and regenerate only that section "on H3's 17-frame latent grid directly from `.safetensors` (no VAE decode/re-encode shift)".
2. Pin both ends to keep the original ending, or let the edit continue to the end of the clip.
3. Use the existing clip as reference (`@chunk`). The demo marks the range around a rabbit popping out of a case and swaps only that part for a countdown bomb: "The frames before it, her hand lifting the lid, and her face stay locked."
4. For a single bad frame, use `Fix frame` with an I2I still guide. Regenerate AI audio for a range, or use instant CPU mute/duck.

**Check**
- The locked frames must not drift. A commenter names the failure this fixes in his own chaining workflow: "i chain shots off the last frame of the previous clip and the drift stacks up fast, faces especially". Verify the hand and face frames before the marked range are unchanged after the edit.
- No VAE round-trip shift: working directly from `.safetensors` on the latent grid is the stated reason no decode/re-encode shift occurs. No measurement is given; verify visually on a test edit.
- Open question, unanswered in the retrieved comments: a commenter asks whether the regenerated chunk keeps the face consistent if she turns her head mid-edit. Do not assume it does; test a head-turn range before relying on it.

**Why**
Re-rolling from frame 0 re-pays the whole clip's cost and re-rolls the dice on every frame that was already right. Editing on the latent grid confines the model's freedom to the marked range, so a fix cannot break the shot around it.

## Phase 2: Cut non-destructively on a timeline

**Do**
1. Trim, slip, slide, and razor split (`S`); freeze frames; branch from a frame.
2. Comp takes DAW-style: toggle takes live with the eye icon.
3. Bake edits fast on CPU; preview "fast packet-copy drafts before exporting a master".

**Check**
- Takes toggle live without re-rendering: the eye icon switches the take. No take count or preview resolution is stated.
- Draft previews are the fast path; the master export is the separate final step.

**Why**
Multi-shot H3 work is take management, not single-clip generation. Comparing takes without paying a render per comparison is what makes a multi-shot job tractable, and a cheap draft preview keeps the expensive master export for the chosen cut.

## Phase 3: Prompt-assist at three levels, without holding VRAM

**Do**
1. Use the inline wand on individual prompt fields at three levels: `Short`, `Detailed`, `Elaborate`.
2. Use full-block assist to fill or refine an entire tab (Camera, Lighting, Action) at once, with diff badges and 1-step Undo; use whole-clip beat expansion and revision.
3. Drive it with ComfyUI's native `Generate Text` node (Qwen 3.5 / Gemma 4) or any OpenAI-compatible local/cloud endpoint (LM Studio, Ollama, Strata), "with automatic VRAM unloading before GPU renders".

**Check**
- Assist output is reviewable before it lands: diff badges show what changed, 1-step Undo reverts it.
- The language model does not hold VRAM during the render: automatic unloading before GPU renders is the stated mechanism. No VRAM figure is given.

**Why**
Prompting is the slow, fiddly part of multi-shot consistency, and a language model holding VRAM during a render makes the render slower or impossible on a small card. Assisting at field, tab, and clip level matches the three scales at which a prompt goes wrong.

## Phase 4: Plug any image model in for cast and location continuity

**Do**
1. Wrap whatever image workflow is already in use (Qwen Image 2.1, H3 Image, MOSS, Fibo, Krea, Flux) in a subgraph and wire it in as `still_image`.
2. Use it for T2I cast/location sheets, I2I scene frames, and video-to-still continuity.

**Check**
- The wrapped workflow drops in unchanged: the subgraph wraps "whatever image workflow you already use". No wrapped workflow is shown in the post; verify against the repo's example workflows.
- No consistency measurement is given for cast/location sheets. Verify by inspection on the first wrapped workflow.

**Why**
Drift starts in the stills. One wrapped image workflow feeding both the sheets and the scene frames keeps one source of truth for what a character and a place look like, instead of a fresh generation per shot.

## Phase 5: Overlap lanes, search the library, checkpoint lightly

**Do**
1. Overlap clips on separate video lanes "with exact switch-frame crossfades".
2. Search projects instantly in SQLite; save "lightweight JSON checkpoints".

**Check**
- Crossfades switch on the exact frame. No frame-number example is given.
- Checkpoints stay light: JSON, not renders. No checkpoint size is stated.

**Why**
A cut that cannot be searched or checkpointed cheaply gets rebuilt from scratch. SQLite search plus JSON checkpoints make the project library the working memory of a multi-shot job.

## The human method, distilled

1. **Never re-roll a good frame.** Mark the bad range, regenerate only it on the latent grid, pin both ends.
2. **Lock what is already right.** Face, hand, frames before the range: locked, not re-generated.
3. **Edit like audio.** Takes toggle live, drafts are packet copies, the master is exported once.
4. **Prompt at the scale of the mistake.** Field, tab, or whole clip; diff badges and one Undo before anything lands.
5. **One image workflow, wrapped once.** Cast and location sheets come from the same subgraph as the scene frames.

## Failure modes

- **Drift when chaining from the last frame.** The commenter's workflow stacks drift "fast, faces especially". In-place range edits are the fix; chaining is the pattern to stop using.
- **Head-turn mid-edit.** Asked, unanswered. Test before relying on face consistency through a head turn.
- **Two-pass setups.** The author confirms his setup "also uses two pass, and it works perfectly". No special setting is stated; verify on your own two-pass setup rather than assuming compatibility is automatic.
