---
name: minimax-h3-ripple-viggle-remake-edit-one-frame
description: "Edit one frame and propagate the edit through a whole video in ComfyUI: Qwen Image 2.1 edits a single anchor frame (25 steps, fixed seed, checked with the video switch off), then MiniMax H3 Ripple or Viggle Remake propagates it, compared head to head on one clip and one frame across four rounds (character swap tie, outfit Ripple, add-object Viggle, background Ripple). Trigger when a video edit must be judged before video compute is spent, or two H3 editors must be compared fairly."
---

# Edit One Frame, Change the Whole Video: Qwen Image 2.1 plus Ripple vs Viggle Remake in ComfyUI

## Purpose

This skill reconstructs the edit-one-frame workflow from AmberNova Studio's "Ripple vs Viggle: Which AI Video Editor Wins? (ComfyUI, Free Workflow)" (2026-12-03), linked from EzkaProductions' r/comfyui post, so another agent can run the same workflow and the same fair comparison: edit one frame well, check it before spending any video time, then let the video editor propagate that one edit, and compare two editors on the same frame so the comparison is fair. Every phase has three parts: **Do** (the action), **Check** (how the human verifies it), and **Why** (the principle). The core method is: one edited frame is the control surface for the whole clip; the video editors propagate it, they do not invent it.

This is a variant skill, distinct from `viggle-motion-transfer-comfyui` (single-editor motion transfer with reference-frame discipline) and from the MiniMax H3 chain-director skills (multi-shot direction): this workflow's subject is the head-to-head bake-off itself, with per-round winners and failure modes, inside one workflow with one switch.

## Source

Tutorial creator: AmberNova Studio. Reddit post creator: EzkaProductions (different name; no claim is made that they are the same person).

- Reddit post: https://www.reddit.com/r/comfyui/comments/1ybtw7x/edit_one_frame_change_the_whole_video_qwen_image/ (r/comfyui post 1ybtw7x, score 83 at scan, 13 comments, posted 2026-12-03 08:19 ET).
- Tutorial: "Ripple vs Viggle: Which AI Video Editor Wins? (ComfyUI, Free Workflow)", https://www.youtube.com/watch?v=OKJXMzKOWU0 (347 s, uploader AmberNova Studio).

Evidence: tutorial description plus all 150 auto-caption segments, read firsthand, plus all 13 retrieved Reddit comments. The Arctic copy of the Reddit post text came through with its "How it works" and "Why I like it" sections empty, so no claim depends on them. The Gumroad workflow page was not opened (no live browser in the scout loop); no claim depends on it. One ASR artifact is flagged where it matters: the captions render Viggle as "Ziggle" and Qwen as "Quan"/"Quinn"; the description names Viggle and Qwen Image 2.1, and this skill uses those names.

## Tools used

Tools used: **ComfyUI**; **Qwen Image 2.1** (local image editor); **MiniMax H3** with two editors, **H3 Ripple** (ComfyUI-WepeNerd) and **Viggle Remake** (ComfyUI-Viggle-Remake); node packs **KJNodes** and **rgthree**. Models: MiniMax H3, H3 Ripple, Viggle Remake, Qwen Image 2.1 (Hugging Face links in the video description). Free workflow plus installation guide on Gumroad. MiniMax H3 models are subject to the MiniMax H3 Community License; check its terms before commercial use.

## Phase 1: Pick the frame in the timeline node

**Do**
1. Load the video in the first node: "Load your video here and it appears right inside the node so you can scrub through it without leaving ComfyUI" (captions).
2. Use the timeline under the node: "The blue bar is your shot, the part of the video that will be edited. Drag the yellow marker to the frame you want to change. That single frame is what we'll edit".
3. Set size and duration before editing. Size: "1 megapixel is the maximum and it's what I use. If you have low VRAM, start at a quarter megapixel. Test first, then scale up." Duration: "I don't recommend going past eight or nine seconds or you'll run out of memory. Viggle also needs at least 90 frames, so around 5 seconds is the sweet spot for both models."
4. Optionally place a second anchor with Add Frame: "with Add Frame, you can place a second anchor. It's useful for longer shots, but only Ripple uses it."

**Check**
- The frame must be the one the whole edit will follow: everything after this phase uses this single frame, so picking a frame where the subject is clear and well-lit is the check the workflow's design implies. No frame-picking rule is stated in words.
- The size and duration caps are the budget check: 1 MP and 8 to 9 seconds maximum, 0.25 MP and 5 seconds on low VRAM. The description adds the out-of-memory rule: "stay at or below 1 MP and 8-9 s. On low VRAM, start at 0.25 MP and 5 s."

**Why**
One edited frame is the control surface for the whole clip: the video editors do not invent the edit, they propagate it. Capping size and length keeps the propagation inside memory, and the second anchor exists because a single frame's influence fades over a long shot (a failure mode commenters name, not one the tutorial measures).

## Phase 2: Edit the frame with Qwen Image 2.1, and check it before any video runs

**Do**
1. Send the frame to Qwen Image 2.1: "it goes straight to Quan Image 2.1, our local image editor" (captions; "Quan" is the auto-caption rendering of Qwen).
2. Write the edit instruction. For a character swap, the prompt replaces the character in image one with the character in image two, where image one is the chosen frame and image two is a reference picture. For a prompt-only edit (background change, add an object), "just bypass the reference image with control B".
3. Run Qwen at fixed settings: "Quinn runs at 25 steps with a fixed seed, so every result is repeatable" (captions; "Quinn" is the auto-caption rendering of Qwen).
4. Clean the decoded frame with the VAE-to-grid node: it "removes the subtle grid pattern the decoder can leave behind, giving us a clean frame".
5. Keep the video render switch OFF while checking: "keep the video render switch off. That way only Quinn runs and you can check the edited frame before spending any time on the video. If you don't like it, change the prompt or the seed and run it again."

**Check**
- The edited frame must change only what was asked: on the character-swap round, "The woman from our reference image now stands in the exact same pose with the same framing and the same lighting as the original frame. Quinn only changed the character and kept everything else intact."
- On the outfit round, the fit must survive the pose: "Quinn nailed it. The ruffled layers, the cutouts, even the little starfish details are all there, perfectly fitted to her pose."
- On the background round, the relight must follow the new background: "Quan didn't just swap the background, it relit her too. Golden backlight on her hair, warm tones on her skin."
- The check happens before any video compute: the switch-off discipline is the workflow's cost control, and it is stated as a rule, not a suggestion.

**Why**
The frame edit is cheap and the video render is expensive, so the workflow puts the human judgment where it costs least: approve one frame, then spend video time only on an approved edit. Fixed seed plus 25 steps makes the frame edit repeatable, so a rejected frame can be re-run with a changed prompt or seed and compared fairly.

## Phase 3: Propagate the edit with Ripple or Viggle, and compare both on the same frame

**Do**
1. Turn the video render switch on, choose the model, and run again: "now I turn the video render switch on, choose the model and hit run again."
2. Run both editors on the same edited frame for each of four rounds, on one clip: character swap, outfit swap, add an object (an elegant black hat), background swap (a Paris rooftop at golden hour).
3. Use the one-switch comparison the workflow provides: "One switch lets you render both models on the same edited frame and compare them side by side" (description).

**Check**
- Round 1, character swap: a tie. "Ripple keeps the new character locked in even when she turns around. There is no strange artifacts. Dress and jewelry stay stable. Viggle, built for swaps, feels fluid, but some smiles look slightly reinterpreted. For me, it's a tie among the two models."
- Round 2, outfit swap: Ripple wins. "Ripple did a good job. Ruffles, cutouts, and starfish stay perfect even when she turns and her face stays untouched. Viggle keeps the dress just as sharp, but subtly retouches her face."
- Round 3, add an object: Viggle wins. "Ripple starts strong. She even grabs the hat naturally, but after the hair flip, the hat simply vanishes. Viggle keeps it on the whole time even when she turns around."
- Round 4, background swap: Ripple wins easily. "Ripple takes her to Paris and keeps her there. The Eiffel Tower, the rooftop, even the golden backlight stay stable even when she turns. Viggle simply ignores the new background. She never leaves the bedroom."
- The verdict, as stated: "Ripple for edits, Viggle for character swaps." Note the tension in the author's own evidence: the character-swap round was scored a tie, yet the verdict assigns character swaps to Viggle. Both are reported as stated; the tie is the round result, the verdict is the author's summary rule.

**Why**
Same clip, same edited frame, four rounds: the comparison controls everything except the editor, so a win means the editor did it, not the frame. The round structure also names each editor's failure mode instead of averaging them away: Ripple loses objects after motion, Viggle drops backgrounds and retouches faces.

## Phase 4: Install from the free workflow, and mind the two stated errors

**Do**
1. Get the free workflow and installation guide from the Gumroad link in the video description. The description states the guide "explains step by step how to install the custom nodes (ComfyUI-WepeNerd, ComfyUI-Viggle-Remake, KJNodes, rgthree) and where to put every model".
2. If nodes show red labeled "comfyui-workflow-encrypt", ignore the label: "that label is wrong. Install the node packs listed on Gumroad and restart."
3. If the error "only first/last keyframe anchors are supported" appears, "disable the minimax-h3-extend node pack".
4. Check the license before commercial use: "MiniMax H3 models are subject to the MiniMax H3 Community License. Check its terms before commercial use."

**Check**
- The comment thread adds three unverified cost reports, labeled as commenter reports, not measurements: one commenter on a 5070 Ti with 16 GB reports "well over 13 minutes" for 5 seconds; another reports Ripple video-to-video "extremely slow" at 1080p input and output and asks for a full-HD route without lowering quality; a third asks how long a clip can run "before the edit starts to fade" and whether longer clips are split and re-anchored per segment. No author answer to any of the three appears in the 13 retrieved comments. No cost or drift claim in this skill depends on them.
- The install check is the restart: red nodes after installing the listed packs and restarting are a wrong label, not a missing pack.

**Why**
A free workflow that cannot be installed is not free: the error notes are part of the workflow, not footnotes to it. The keyframe-anchors error names its own fix (disable the conflicting pack), and the license note is the commercial-use gate.

## AAA studio practice

Neither source below is about Ripple, Viggle, or MiniMax H3. Both are production analogues for the disciplines this workflow already uses: a frozen reference checked before expensive work, and a per-shot recipe instead of one global setting.

- **No single recipe, and the reference is matched frame by frame (ILM FaceSwap, Indiana Jones and the Dial of Destiny).** ILM visual effects supervisor Robert Weaver: "Every shot was its own unique kind of idiosyncratic type of work. There is no recipe." Within a single shot the team blended different performances and techniques, solved the shot first with the present-day version as ground truth, then put in the younger version and worked it up. For machine learning reference, "We would find frames from past Indiana Jones movies and match the orientation of the current shot," giving "a good target reference to understand how Harrison looked back in the 80s, frame by frame, with various expressions." Source: https://beforesandafters.com/2024/01/14/heres-the-different-tech-and-artistry-industrial-light-magic-employed-to-de-age-harrison-ford-for-indiana-jones-and-the-dial-of-destiny/?amp
- **A cheap approved target before expensive work (ILM FaceSwap).** ILM delivered "quick low-res renders" of the circle takes with a bounding box, turned around "in two to three days," which "gave editorial an age-appropriate target for the edit so that they could make much more informed decisions." That is the same discipline as Phase 2 here: the switch-off Qwen check is the cheap target, and no video compute is spent until the frame is approved. The Qwen frame, its prompt, and its fixed seed are the target the video rounds are judged against, not a rough guide.
- **A studio model trained on its own library, used first for visualization and then for backgrounds and effects (Lionsgate and Runway).** Runway fine-tuned its models on Lionsgate productions so Lionsgate could generate new imagery based on its previous work. Lionsgate planned to use the custom model for pre-production tasks like visualization and storyboarding, and for post-production processes like editing and special effects, with outputs iterated "using Runway's controllable toolset." Source: https://www.deeplearning.ai/the-batch/lionsgate-teams-with-runway-to-develop-a-custom-fine-tuned-video-model
- **What this changes here (inference, labeled).** The four-round bake-off is a controlled experiment on one clip and one frame, not a general ranking. A winner on this clip does not transfer to another clip, another frame, or the other editor's settings. Record the recipe per round and per editor, and re-run the comparison when the clip, the frame, or the editor version changes. The character-swap tie in Phase 3 is the warning against generalizing: the author's verdict ("Ripple for edits, Viggle for character swaps") sits beside a tied round, so the round record outranks the slogan.

Write `edit-one-frame-manifest.json`, one record per clip, before turning the video switch on. Fields: clip identifier, anchor frame index, Qwen steps (25, from Phase 2), Qwen seed value as run, reference image path or the bypass flag for prompt-only edits, second-anchor use (yes or no, and which editor used it), and one record per editor per round with the round name, the verdict, and the failure mode observed. Agent-executable gates:

- **Approval gate.** No video render starts until the manifest holds an approved-frame record (frame index, prompt, seed). If the frame was rejected and re-run, the manifest holds the rejected attempt too, with the changed prompt or seed, so the approved frame is distinguishable from its rejects.
- **Same-frame gate.** Both editors' records for a round share the identical anchor frame index, Qwen seed, and prompt. Fail the comparison if any of the three differs; the round is then a different test, not a head-to-head.
- **Round-coverage gate.** All four rounds (character swap, outfit swap, add an object, background swap) are present, each with a verdict and a named failure mode. Fail on a missing round; do not average the rounds into one score.
- **Caps gate.** The manifest values are checked against the Phase 1 caps before the run: 1 megapixel and 8 to 9 seconds maximum, 0.25 megapixels and 5 seconds on low VRAM, and at least 90 frames for Viggle. Fail the run if the manifest exceeds a cap; the skill's caps are the budget, not a suggestion.
- **Failure-mode recheck.** On any new clip, re-check the three named failure modes from Phase 3 explicitly and record the result: Ripple losing an added object after motion, Viggle dropping a new background, and Viggle retouching a face on an outfit swap. A round with no failure-mode entry is incomplete, even if the edit looks good on a still.

## The human method, distilled

1. **One frame, checked first.** Edit the anchor frame, approve it with the video switch off, then spend video time.
2. **Fixed seed, repeatable edit.** Qwen at 25 steps, fixed seed; change the prompt or the seed, re-run, compare.
3. **Same frame, both editors.** Four rounds, one clip, one edited frame; name the winner and the failure per round.
4. **Ripple for edits, Viggle for character swaps.** The author's verdict, with the character-swap tie noted beside it.
5. **Caps are the workflow.** 1 MP, 8 to 9 seconds, 90 frames minimum for Viggle; 0.25 MP and 5 seconds on low VRAM.

**Depth status:** FULL. Tutorial description plus all 150 auto-caption segments, plus all 13 Reddit comments. Exact node packs, steps, seed discipline, caps, error fixes, round results, and quoted verdicts. What is not stated: the Qwen sampler or guidance values beyond 25 steps, the Ripple/Viggle step counts, and any measured render time.
