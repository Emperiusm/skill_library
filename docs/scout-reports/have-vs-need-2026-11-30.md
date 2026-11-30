# Video tooling scout: have vs need, 2026-11-30

Depth mode: `pre-approved`, max 2 media downloads per run (Ehsan 2026-09-27). No live browser used anywhere in this run. Reddit via Arctic Shift API; YouTube via yt-dlp metadata only, plus caption-only checks. No media download was attempted (see Depth-escalation usage).

## Gap alerts

No P1 gap was filled today. Read the four partial/adjacent alerts below as evidence toward gaps, not as closes. Every gap in `references/p1-gaps.md` stands.

- **P1, adjacent evidence only, per-asset performance budgets (Aegis):** Audit 1 states one unoptimized frame cost, "around 0.75-1ms per frame", for ray-marched planets, with no hardware named and no tri count, texel density, or draw-call figure. Audit 2 states VRAM tiers (24 GB full size, 16 GB at 0.5 MP, 12 GB at small sizes) plus 64 GB RAM and disk figures (43 GB for Text to Video alone, 104.7 GB for every workflow) for a video studio, not per-asset budgets. Audit 3 states a 16 GB VRAM target and one measured case (laptop RTX 4090 16 GB ran everything up to HD 5 seconds). Those are hardware requirement tables and single-case measurements, not a foundry-wide budget standard. The gap stands. The numbers are usable as calibration context for the prepared fix artifact (`aegis-pipeline/perf-budgets.md`, FIX PREPARED 2026-10-21, unlanded).
- **P1, adjacent evidence only, AI-vendor generation/acceptance spec (Aegis):** Audit 5 is a dataset of 3,822 Three.js dioramas that is "human-verified" with 869 DPO pairs. Human verification plus preference pairs is an acceptance mechanism for training data, not a written vendor spec stating what "good" means per asset type. The gap stands. The pattern (verify every item by a human, keep preference pairs) is worth copying into the acceptance-spec design as the verification step.
- **P2, adjacent evidence only, MCP-driven DCC loop (Aegis):** Audit 2 ships a "coding-agent-assisted install (docs/agent-setup.md)" and Audit 6 is a custom ComfyUI frontend vibe-coded with ChatGPT or Claude. In both cases the agent writes setup code or app code that a human then runs; no agent drives Blender, Unreal, or ComfyUI visually and iterates on the result. The gap stands. The two audits show the adjacent pattern (agent as code author, human as operator) that the MCP loop would extend into the DCC.
- **P1, adjacent evidence only, Godot import validation gate + re-measured export budgets (Solarempire):** Audit 1 is a Godot technique with a stated frame cost (0.75-1 ms, unoptimized, hardware unstated). It is one technique's cost on unknown hardware, not a re-measured export budget against a real Godot importer, and it contains no import gate. The gap stands. The figure is a data point, not a budget.

## Depth-escalation usage

Downloads attempted: 0. Downloads succeeded: 0. Downloads skipped on an approval gate: 0. The 2-download allowance was not used. No command hit an approval gate in this run. The allowance was not needed for the five Reddit audits: all five are native Reddit videos, where the tooling signal is in the post text and comments. No media download was attempted for the two YouTube audits either: caption extraction for both hit a YouTube HTTP 429 on the subtitle endpoint, which is a hard stop for YouTube in this run (no retry, no alternate endpoint, no media download attempted against the same provider). The Paint-a-plate deep-dive video linked from Audit 3 was separately bot-walled at metadata extraction ("Sign in to confirm you're not a bot", oEmbed metadata only, no captions, no duration); no sign-in or cookie bypass was attempted. The YouTube 429 also prevented comment-thread mining for the two YouTube audits.

## Videos scanned

- Reddit: 40 video posts retained in the saved scan (23 subreddits; r/RealTimeVFX and r/3Dmodeling returned HTTP 429 in the scan, so posts from those two subs may be undercounted in this window). Window: last 2 days, posts dated 2026-11-28 to 2026-11-29 ET. r/comfyui did NOT 429 this run (it did on 2026-11-29), which is why Audits 2 and 3 surface today: both were posted inside yesterday's window but missed by yesterday's scan. Three posts re-scanned from yesterday (water shader, mesh-combiner GIF, Touge) carried no new technical evidence and were not re-audited. Full scan JSON: `hidden_files/scout-2026-11-30/reddit.json`.
- YouTube: 11 configured channels, 14-day window, 15 videos found after a CA-refresh recovery (see Evidence). 11 of the 15 were already in yesterday's scan. The 4 new videos are Audits 6 and 7 plus two Blender Fund advocacy videos (no workflow, see Non-goals). Full scan JSON: `hidden_files/scout-2026-11-30/youtube2.json` (first scan `youtube.json` failed on all channels with SSL errors before the CA refresh, exactly as on 2026-11-29).
- Deeply analyzed: 7 (audits 1-7 below). Audit order follows the Reddit relevance ranking for Audits 1-5, then the two new YouTube candidates. The cap of 8 is preserved; the eighth slot is unused because no further candidate carried extractable workflow evidence (see Non-goals).

## 1. "Ray marched planets!" (dmikulic)

Source: https://v.redd.it/de8hx4h3ji4i1 | r/GraphicsProgramming post 1y89v2k (score 54, 3 comments, all retrieved, none technical) | Posted 2026-11-29 03:36 ET | Creator: dmikulic

Tools used: Godot (fragment shaders; stock Godot noise textures, 8-bit per the author). No Godot version stated. No compute shaders used; the author is unsure whether compute shaders would give more control.

This audit reconstructs the exact workflow shown in the post, step by step, so another agent can follow the same process. Every phase has three parts: **Do** (the action), **Check** (how the human verifies it), and **Why** (the principle). The video's core method is: render whole planets, from afar and up close, by ray marching signed distance functions in fragment shaders on box bounds, with a separately marched scattering atmosphere, and measure the cost before optimizing anything.

### Phase 1: March the surface with sphere-assisted ray marching

**Do**
1. Render planetary surfaces using sphere-assisted ray marching. Per the author: "It marches as closely as it can, and once it's within a tolerance, it computes the normal."
2. Put the surface fragment shader on a box mesh used as its bound.
3. Build the SDF from stock Godot noise textures for now. The author flags this as needing work: "Should bake something better than stock godot noise textures (which are 8 bit, among other issues)."

**Check**
- The planet reads well from afar even with stock noise textures; the author says "I think it looks really nice already from afar, even with just stock godot noise textures." No close-up quality check is reported; the SDF is explicitly unfinished.

**Why**
Sphere-assisted marching gets the ray close before the normal is computed, so the surface is evaluated where it matters instead of stepping blindly. The 8-bit stock noise is the known weak link: the SDF's quality caps the surface's quality, and baking a better SDF is the stated next step, not more marching steps.

### Phase 2: March the atmosphere separately, accumulating scattering

**Do**
1. Render the atmosphere by stepping through it at small steps, accumulating Rayleigh and Mie scattering "for the final albedo and alpha" (author's words).
2. Put the atmosphere fragment shader on its own box mesh bound, separate from the surface shader.

**Check**
- The atmosphere reads as a separate layer over the surface; no scattering coefficients, step counts, or visual targets are stated.

**Why**
Surface and atmosphere are different optical problems (opaque SDF surface vs. participating medium), so they get separate shaders and separate bounds. Keeping them apart lets each be tuned and costed on its own.

### Phase 3: Measure first, optimize later, and doubt the approach openly

**Do**
1. Run the demo unoptimized and record the cost: "around 0.75-1ms per frame" (author's words). No hardware is named.
2. Do not optimize yet. The author expects the cost to balloon as "bells and whistles" (clouds among them) are added, and expects "a lot of performance magic to be done" later.
3. Plan clouds as a later addition ("I want to add clouds later but haven't looked into how yet") and plan to evaluate the same SDF on the CPU for collision checks, which is "evidently not implemented yet".
4. Decide fragment vs. compute shaders later: the author has "heard compute shaders might give more control" and is unsure whether that control is needed.

**Check**
- The sanity check the author asked the subreddit for: whether ray marching SDFs is the right approach at all, given that "there aren't really any big commercial games that go for this approach" (author's words). No commenter answered the technical question in the retrieved comments (one asks if it is based on a SIGGRAPH paper, one compares it to KSP, one is AutoModerator). The author discloses: "Per rule 5, no AI was used."

**Why**
An unoptimized measurement is the honest baseline: 0.75-1 ms with nothing optimized tells the author how much headroom the bells and whistles actually have. Asking the approach question before committing to optimization is the decision the post is really making; the demo exists to make that question answerable.

### The human method, distilled

1. **Demo the risky approach first, at small scale.** A little demo that renders planets from afar and up close is enough to ask whether the approach is sound.
2. **Name the weak link yourself.** The SDF (stock 8-bit Godot noise) is flagged by the author before anyone else has to find it.
3. **Measure before optimizing.** One unoptimized frame-time figure, stated with its limits, beats an optimized number with no baseline.
4. **Keep the hard parts separate.** Surface shader, atmosphere shader, and (later) CPU collision evaluation of the same SDF are three problems, not one.
5. **Ask the approach question in public.** If no big commercial game uses the approach, say so and invite correction, rather than building further on an unexamined bet.

**Depth status:** PARTIAL. The marching method, the two-shader box-bound structure, the scattering model, the SDF weakness, and the unoptimized frame cost are all stated exactly by the author. No Godot version, shader code, SDF definition, scattering coefficients, step counts, tolerance value, or hardware is stated, and the comments add nothing technical. What would reach FULL: the shader sources, the SDF construction, and the frame cost on named hardware, plus the author's answer on fragment vs. compute shaders.

## 2. "I built a free, open-source video studio on top of ComfyUI — character swaps, cameos, remixes, and music videos, on your own GPU" (reticulated_net)

Source: https://v.redd.it/omqifng89g4i1 | r/comfyui post 1y81h3z (score 51, 14 comments retrieved, none adding workflow detail; two retrieved comments appear to belong to other threads and were excluded, see Evidence) | Posted 2026-11-28 19:54 ET | Creator: reticulated_net (the developer)

Tools used: Next.js frontend over the user's own ComfyUI instance; ComfyUI 0.45+ (tested 0.46); MiniMax H3 with SAM 3.1 tracking; MiniMax Music 3; Node 20.9+/pnpm. The project is Soran't, MIT licensed, repo https://github.com/pwillia7/sorant. No ComfyUI custom-node list is given beyond the H3/SAM/Music components named in the post.

This audit reconstructs the exact workflow shown in the post, step by step, so another agent can follow the same process. Every phase has three parts: **Do** (the action), **Check** (how the human verifies it), and **Why** (the principle). The video's core method is: keep every model and render on the user's own GPU behind one Next.js frontend, so Sora-style video creation costs GPU time instead of a subscription, credits, or sending footage to a hosted service.

### Phase 1: Install locally, with an agent-assisted setup

**Do**
1. Install on an NVIDIA GPU machine with 64 GB system RAM, ComfyUI 0.45+ (tested 0.46), and Node 20.9+/pnpm. The author: "Setup is more involved than a hosted service — there's a coding-agent-assisted install (docs/agent-setup.md) that does most of it."
2. Budget disk: 43 GB for Text to Video alone, 104.7 GB for every workflow.
3. Check the model weights' own licences before redistributing anything made with them; the code is MIT, the weights carry their own licences.

**Check**
- The install question the author most wants answered is what breaks on the reader's card: "If you try it, I'd especially like to hear what breaks on your card — that's the feedback that actually improves the setup."

**Why**
The honest-requirements section is the post's core argument: the price of "no subscription, no credits, no hosted service" is a real local install with real disk and VRAM costs, stated up front instead of discovered mid-render. An agent-assisted install is the mitigation for that cost, not a claim that setup is easy.

### Phase 2: Size the workflow to the VRAM tier

**Do**
1. Run everything at full size on 24 GB VRAM (tested on the author's RTX 3090).
2. At 16 GB, run every workflow at the default 0.5 MP frame size.
3. At 12 GB, work at small sizes. The author does not state which sizes.

**Check**
- The tier is the check: if a workflow fails, drop a tier before blaming the workflow. No per-workflow VRAM table is given.

**Why**
One workflow with three documented size tiers is more honest than one recommended card. The tier table turns "will it run on my GPU" into a lookup instead of a forum question.

### Phase 3: Swap a character with H3 + SAM 3.1 tracking, per shot

**Do**
1. Give a reference (pictures, song, voice, or clip) for Reference to Video.
2. Run the character swap on MiniMax H3 with SAM 3.1 tracking. The demo clip in the post is one character swap, original and swapped side by side.
3. Make per-shot choices at camera cuts, and regenerate individual segments rather than the whole clip.
4. Accept the speed: "about 13 minutes per 5-second segment at 1 MP on my RTX 3090, so it's not fast, but there's no per-second billing." The author contrasts this with ComfyUI's own H3 nodes, which "charge per second now; here the only cost is your GPU time."

**Check**
- The swap must hold across camera cuts, which is why choices are per shot and regeneration is per segment. The post's own demo clip barely shows the swapped character (the author corrects this in a comment and links a second clip, Paddington Bear swapped into the customs desk scene from The Terminal, "on screen the whole time"). The linked clips were not retrieved in this run, so no swap quality was read firsthand.

**Why**
Tracking plus per-shot choice is what makes a swap survive a cut: the tracker follows the character, and the human re-decides at each cut instead of letting one bad segment poison the clip. Segment regeneration is the same principle as the install honesty: pay in time, in small pieces, instead of paying per second or re-rendering everything.

### Phase 4: Remix long, keep voices consistent, match music to the beat

**Do**
1. Remix clips up to 8 minutes, chained in "~13s windows" (author's words).
2. Build multi-scene videos with consistent voices across scenes (mechanism not stated).
3. Generate music with MiniMax Music 3 and make beat-matched music videos.
4. Generate and edit images, and upscale to 1080p/4K (upscaler not named).

**Check**
- No check is stated for voice consistency, music matching, or upscale quality. A commenter asks what Remix mode is and how far a video can be remixed; no answer from the author is in the retrieved comments.

**Why**
Chaining short windows is how an 8-minute clip is built from a model that renders in seconds-long segments: the window is the unit, and consistency (voices, character, music beat) is the property that has to survive across windows. The post states the properties, not the mechanisms that guarantee them.

### The human method, distilled

1. **State the honest requirements first.** VRAM tiers, RAM, disk, versions, and licence caveats come before the feature list's payoff, because they are "the part that matters" (author's words).
2. **Price in GPU time, not in credits.** Every speed admission (13 minutes per 5-second segment) is paired with the cost it replaces (per-second billing).
3. **Regenerate the segment, not the clip.** Per-shot choices at cuts and individual segment regeneration keep one failure small.
4. **Correct the demo in public.** When the attached clip barely shows the swap, the author says so and links a better one, rather than letting the weak demo stand.
5. **Ask for breakage reports, not praise.** The feedback requested is what breaks on other cards, because that is what improves the setup.

**Depth status:** PARTIAL. The feature set, the VRAM/disk/RAM tiers, the swap stack (MiniMax H3 + SAM 3.1), the segment timing, and the install path are all stated exactly by the author. No node list, workflow file, tracking parameters, voice-consistency mechanism, music parameters, or upscale settings are stated, and the comments add no workflow detail. What would reach FULL: the repo's workflow definitions and the agent-setup doc, plus the linked demo clips watched firsthand. A media download would add the demo clip's visuals but could not supply the missing workflow definitions.

## 3. "Paint a plate 1.12 is out: runs on 16 GB of VRAM, exports a ComfyUI graph for every step, and comes with a 1-hour deep dive" (xCaYuSx)

Source: https://v.redd.it/ns6fuj4wkh4i1 | r/comfyui post 1y86les (score 267, 23 comments retrieved) | Posted 2026-11-29 00:22 ET | Creator: xCaYuSx (the developer). Linked: 1-hour deep dive https://youtu.be/6uVHvw6gsC8 (bot-walled, see Depth-escalation usage), repo https://github.com/AInVFX/ainvfx-paintaplate (Apache 2.0), article https://www.ainvfx.com/blog/ai-for-vfx-in-comfyui-paint-a-plate-1-12-and-its-one-hour-deep-dive/ (not opened in this run).

Tools used: ComfyUI 0.45.3+; Paint a plate node pack plus a page ComfyUI serves; SeedVR2 upscale; OCIO colour management; RunPod (mentioned as a deep-dive topic). No model names are stated beyond SeedVR2. The video credits name music ("Dangerous" by Liborio Conti) and robotic-arm footage (CC, Blender Foundation, mango.blender.org).

This audit reconstructs the exact workflow shown in the post, step by step, so another agent can follow the same process. Every phase has three parts: **Do** (the action), **Check** (how the human verifies it), and **Why** (the principle). The video's core method is: paint on the first frame of a plate and let ComfyUI do the rest, with every step exportable as a real ComfyUI graph so the app never locks the artist inside a black-box UI.

### Phase 1: Fit the run into 16 GB of VRAM

**Do**
1. Load one model family at a time and free memory as needed. The author: "The page loads one model family at a time and frees memory as needed to keep it manageable."
2. On a laptop NVIDIA RTX 4090 with 16 GB of VRAM (laptop version), run everything up to HD 5 seconds, "thanks to model offloading and tiling" (author's words, in a comment answering which card the 16 GB workflow was tested on).

**Check**
- A commenter (Tobia96) notes "the laptop 4090 detail helps a lot, 16 GB by itself can hide a big difference in actual card performance." The check is therefore the card plus the resolution plus the duration, not the VRAM number alone.

**Why**
A VRAM number without a card, a resolution, and a duration is not a requirement; it is a hope. Loading one model family at a time plus offloading and tiling is the mechanism that makes 16 GB a real target instead of a headline.

### Phase 2: Paint the first frame, chain three exported graphs

**Do**
1. Paint on the first frame of a plate in the served page.
2. Run the fluid shot as its own ComfyUI graph, then the edits as a second graph, then Finish (SDR to HDR and the SeedVR2 upscale) as a third. Per the author: "They chain, and each reads the output from the previous one."
3. Export any step as a ComfyUI graph and continue in ComfyUI for complex shots. The author, in a comment: "I still expect you'll need to finish in ComfyUI for complex shots." A commenter (Federal_Signature708) calls this out as the real value: "love that every step still exports as a real ComfyUI graph instead of locking you inside a black-box UI."

**Check**
- Each graph's output is the next graph's input, so a broken step is visible at the step boundary instead of inside a monolith. No graph contents, node names, or settings are stated in the retrieved text.

**Why**
Exportable graphs are the anti-lock-in design: the app is a way to start a shot or run a simple one-off, and ComfyUI remains the finishing environment. Chaining on previous outputs makes the pipeline inspectable and re-runnable step by step.

### Phase 3: Work the plate types the deep dive covers

**Do**
1. Follow the deep dive's coverage, in the author's order: the install, the models, a fluid shot from a blank plate, a paint on an EXR sequence, the matte, the export, OCIO, Runpod, layers, upscale, and relight. The deep dive itself was not retrieved, so no step in this list has parameters beyond the post text.
2. Import any plate as a source plate. Paint brush strokes cannot currently be imported from another program: "you cannot import the paint brush strokes. It's on my list of feature request to add in the next version" (author, in a comment). The workaround is to export the Paint a plate workflow as a ComfyUI graph and replace the image loader there.
3. Do not expect H3 support: the author has "no intention to add support for H3 at this stage due to their highly restrictive licensing requirements", and points to the Apache 2.0 code on GitHub for anyone who wants to fork and adapt it.

**Check**
- The import limitation is checked at the boundary: plates in, strokes not yet. The H3 decision is checked against licensing, not capability.

**Why**
A paint tool that cannot import existing paint strokes is honest about its boundary, and the graph-export workaround keeps the boundary from becoming a wall. Refusing H3 on licensing grounds, with the code open for forking, is a licence decision stated as a licence decision, not dressed up as a technical one.

### Phase 4: Respect the 4K limits

**Do**
1. Expect 4K to hit limits first in the plate workflow: processing EXR plates at 4K through the workflows needs a lot of VRAM, and without enough VRAM the run "will rely heavily on tiling/chunking to make it work which leads to seam issues" (author, in a comment). The author: "I tried my best to optimise it but it remains challenging at that resolution."
2. Expect the SeedVR2 upscale to be the second 4K limit: "the model was trained at HD, not 4K, so while I'm still using it as a 4K upscaler here, the quality output is not guaranteed at that resolution" (author, in a comment).
3. Work at HD on 16 GB; "if you want to work at 4k you definitely need more VRAM" (author, in a comment).

**Check**
- Seams from tiling/chunking and unguaranteed upscale quality are the two named 4K failure modes. No seam threshold or quality metric is stated.

**Why**
Two different limits hide behind "4K doesn't work": a memory limit (tiling seams) and a training-resolution limit (upscale quality). Naming them separately tells the artist which one they are hitting and what would fix it (more VRAM vs. a different upscaler).

### The human method, distilled

1. **Fit the headline number to a card, a resolution, and a duration.** "16 GB" only means something once the laptop 4090, HD, and 5 seconds are attached.
2. **Never lock the artist in.** Every step exports as a real graph, and the complex shot is expected to finish in ComfyUI.
3. **Name the two 4K limits separately.** Tiling seams and a model trained at HD are different failures with different fixes.
4. **State licence decisions as licence decisions.** H3 is refused on licensing, with the open code offered for forking.
5. **Ship the workaround with the limitation.** Strokes cannot be imported yet, but the graph export plus image-loader replacement is given in the same answer.

**Depth status:** PARTIAL. The VRAM mechanism, the three-graph chain, the plate/stroke import boundary, the H3 licensing decision, and both 4K limits are stated exactly by the author in the post and comments. No model names (beyond SeedVR2), graph contents, node settings, OCIO configuration, or RunPod setup are stated, and the 1-hour deep dive that contains them was bot-walled. What would reach FULL: the deep-dive transcript or the repo's graph definitions. A media download of the deep dive would add the tutorial's spoken steps but was not attempted: the extraction already established the bot wall on the same path (see Depth-escalation usage).

## 4. "HyperFlow in ComfyUI 2X Faster MiniMax H3 Alternative + 6GB VRAM!" (cgpixel23)

Source: https://v.redd.it/xwh02ir2tc4i1 | r/comfyui post 1y7lygq (score 97, 18 comments reported, 15 retrieved) | Posted 2026-11-28 (created 1795872056 UTC) | Creator: cgpixel23, the same author as the 2026-11-25 HyperFlow 6GB workflow (existing skill `minimax-h3-hyperflow-6gb`). Workflow links in the post: Google Drive file and Civitai article https://civitai.com/articles/40033/hyperflow-in-comfyui-2x-faster-minimax-h3-alternative-6gb-vram (not opened in this run); tutorial video https://youtu.be/Q9y4km0DKyw (not retrieved; YouTube 429 hard stop, see Depth-escalation usage). The complete low-VRAM workflow, including "the configuration and settings used for this comparison", is available to paid supporters only, per the author.

Tools used: MiniMax H3 with the PI-H3 LoRA adapter; the author's previous HyperFlow 6-step workflow as the comparison baseline; ComfyUI (low-VRAM workflow, version not stated in this post). No sampler, scheduler, or node names are stated in the retrieved text.

This audit reconstructs the exact workflow shown in the post, step by step, so another agent can follow the same process. Every phase has three parts: **Do** (the action), **Check** (how the human verifies it), and **Why** (the principle). The video's core method is: replace the video VAE decoder with a final step that directly predicts pixels, using the PI-H3 LoRA adapter at 4 steps (potentially 2), and compare it honestly against the author's own HyperFlow workflow on the same prompt.

### Phase 1: Run the comparison on identical inputs

**Do**
1. Build a custom low-VRAM ComfyUI workflow for PI-H3.
2. Compare PI-H3 against the previous HyperFlow 6-step workflow "using the same prompt, around 0.7 MP resolution and 5 seconds duration" (author's words).
3. Test prompts "specifically designed to stress style consistency, text, facial quality, fast movement and audio/speech" (author's words).

**Check**
- Same prompt, same resolution (~0.7 MP), same duration (5 seconds): the comparison is controlled on the three variables the author names. No prompt texts are given, and the workflow file with the settings is supporter-gated, so the comparison cannot be reproduced from the retrieved text.

**Why**
A same-prompt, same-resolution, same-duration comparison is the only kind that can support a quality claim. The stress-test prompt set is chosen to attack the known weak points (faces, text, fast motion, speech) instead of showcasing easy cases.

### Phase 2: Read the timing result against the title

**Do**
1. Record the generation times: "about 9 minutes with PI-H3 at 4 steps vs 8 minutes with HyperFlow at 6 steps" (author's words), so "the speed difference wasn't huge on my hardware."
2. Note the mechanism that was supposed to make PI-H3 faster: "the final step directly predicts pixels, skipping the traditional video VAE decoder."
3. Note the step-count claim: 4 steps, "can potentially go down to 2 steps" (author's words).

**Check**
- The title claims "2X Faster". The author's own numbers do not support it on his hardware: PI-H3 took longer (9 minutes vs. 8), at fewer steps (4 vs. 6). The honest reading is that the speed win is in steps, not in wall-clock time on this hardware, and the title overclaims. No hardware is named in this post.

**Why**
Step count is not wall-clock time. A decoder-skipping final step can save work per step while the adapter's per-step cost eats the saving; only the measured minutes decide, and here they decide against the title. This audit reports the author's numbers, not the title.

### Phase 3: Read the quality result, with its failure modes

**Do**
1. Take the author's quality finding: "in my tests, PI-H3 performed better with fast/dynamic motion, text rendering, faces, speech, and overall frame sharpness/detail" (author's words).
2. Take the commenter-reported failure modes, attributed, not as author claims: distant faces are "always tough on low vram workflows without a second pass" (Capital-Attempt-3012); a tester reports eyes drifting or displaced at low resolution and asks for face recompute integrated into the workflow, linking an eye-correction doc (No-Tap6022, who also shares the workflow repo https://github.com/Mantux775/ComfyUI-and-side-Projects/tree/main/HyperFlow%20in%20ComfyUI and reports a 2-step attempt "geting slower" and "a bit shaky"); "Skipping the traditional video VAE decoder on the final step is honestly the biggest win here" (Federal_Signature708).
3. Take the audio findings, attributed: audio "is still done via the original audio VAE" (Apprehensive_Sky892, answering a question about lip sync on speech prompts); a commenter suggests decoupling audio entirely, generating it first at the smallest resolution with max steps for perfect audio, then doing video second and merging (squired), and points to ComfyUI-H3-FaceFix-PixelAILabs for the face issue.

**Check**
- The quality win and the face failure coexist: PI-H3 is better at faces in the author's stress tests and still loses distant faces without a second pass in testers' hands. Both are reported; neither cancels the other.

**Why**
A fast video method's failure modes cluster where the pixels are smallest (distant faces, eyes) and where the decoder skip touches sound (audio VAE, lip sync). The fixes commenters propose are second passes: a face-recompute pass and an audio-first pass, each isolating one failure instead of re-running the whole generation.

### The human method, distilled

1. **Compare against your own previous workflow, on the same prompt.** The baseline is the author's HyperFlow 6-step workflow, not a stranger's number.
2. **Report the minutes, even when they contradict the title.** 9 vs. 8 minutes is stated plainly, with "the speed difference wasn't huge on my hardware."
3. **Stress the weak points on purpose.** Style consistency, text, faces, fast movement, and audio/speech are the test set, not the showcase set.
4. **Let testers find the second-pass failures.** Distant-face drift and audio handling surfaced in comments, with concrete fixes proposed (face recompute, audio-first two-pass).
5. **Gate the settings, not the finding.** The workflow file and comparison settings are supporter-gated; the method, the numbers, and the quality finding are public.

**Depth status:** PARTIAL. The adapter, the step counts, the decoder-skip mechanism, the controlled comparison setup, the timings, and the quality finding are all stated by the author; the failure modes and fixes are stated by named commenters. No node settings, sampler, scheduler, LoRA strength, or hardware is stated, the workflow file is supporter-gated and uninspected, and the tutorial video was not retrieved. What would reach FULL: the workflow file or the tutorial transcript, with the settings used for the comparison. A media download would add the tutorial's visuals but cannot supply the gated settings file.

## 5. "We open-sourced 3,822 cozy single-file Three.js 3D dioramas (zero assets, human-verified, 869 DPO pairs, MIT) — teaching models to build quiet, comforting worlds." (NoSnow3271)

Source: https://v.redd.it/7lzzoluqqg4i1 | r/threejs post 1y83dzz (score 66, 9 comments reported, 6 retrieved) | Posted 2026-11-28 21:33 ET | Creator: NoSnow3271. Dataset: https://huggingface.co/datasets/liumindmind/Fable-Kawaii-3D-ThreeJS (MIT; not opened in this run).

Tools used: Three.js, in single standalone HTML files. No Blender models, no external textures. No Three.js version, authoring tool, or generation model is named in the retrieved text.

This audit reconstructs what the post actually discloses, step by step. Every phase has three parts: **Do** (the action), **Check** (how the human verifies it), and **Why** (the principle). The post's core method is: publish a large, human-verified corpus of self-contained Three.js scenes so models can learn to build quiet, comforting worlds without any external assets.

### Phase 1: Ship every scene as one self-contained file

**Do**
1. Make every scene "a standalone, zero-external-asset Three.js HTML file — no Blender models, no external textures" (author's words). The video shows scenes from the collection; no scene file was read firsthand in this run.
2. Publish 3,822 scenes under MIT on HuggingFace, with 869 DPO pairs.

**Check**
- The zero-asset property is the check: a scene file that references an external model or texture fails the corpus rule. No verification procedure beyond "human-verified" is stated.

**Why**
Self-containment is what makes the corpus usable as training data: a model can learn scene construction from one file with no asset pipeline attached. The constraint (zero assets) is the dataset's design, not a limitation to work around.

### Phase 2: Verify by humans, pair preferences for training

**Do**
1. Human-verify the scenes (verifier count, criteria, and rejection rate not stated).
2. Include 869 DPO pairs for preference-based training (pair construction not stated).

**Check**
- A commenter (ftlaudman) asks exactly the missing questions: "how you come up with so many diorama scene ideas, how you craft prompts, and your process for polishing and review." No answer from the author is in the retrieved comments. The author says "Full details in the comments!" in the post text, but no detail comment is among the 6 retrieved of 9 reported comments; the detail comment may be unindexed, posted later, or among the 3 unretrieved.

**Why**
Human verification plus preference pairs is the acceptance mechanism for a generated corpus: verification decides what is good enough to ship, and DPO pairs teach the preference. Without the stated criteria, the mechanism is named but not reproducible.

### The human method, distilled

1. **Constrain the format until it is learnable.** One file, zero assets, one scene: the constraint is what makes 3,822 examples a coherent corpus instead of 3,822 unrelated files.
2. **Verify every item by a human.** The corpus's claim is verification, not volume alone.
3. **Ship the preference signal with the data.** DPO pairs are published alongside the scenes, so the taste (quiet, comforting) is part of the dataset, not a separate document.

**Depth status:** DEPTH-LIMITED. The counts (3,822 scenes, 869 DPO pairs), the licence (MIT), the format (single-file Three.js HTML, zero assets), and the human-verified claim are stated by the author. No authoring workflow, prompt craft, generation model, verification criteria, or review process is stated, and the promised detail comment was not retrieved. What would reach FULL: the author's process comment or the dataset card, with the idea generation, prompt craft, and review steps. A media download would add the video's scene visuals but could not supply the missing process. Report only; no skill is created from this dataset announcement.

## 6. "ChatGPT Built Me a Better ComfyUI" (Olivio Sarikas)

Source: https://www.youtube.com/watch?v=Rm4btmX9MtM | YouTube, Olivio Sarikas channel | Uploaded 2026-11-28 | Duration 308 seconds | 18,068 views (scanner metadata). Captions: unavailable, YouTube HTTP 429 on the subtitle endpoint (hard stop, see Depth-escalation usage). Comments: not mined (same 429 stop). Evidence is the scanner description snippet only.

Tools used: ComfyUI; ChatGPT or Claude (to build the frontend). No stack, framework, node list, or code is named in the retrieved text.

This audit reconstructs what the description discloses, step by step. Every phase has three parts: **Do** (the action), **Check** (how the human verifies it), and **Why** (the principle). The video's core method is: have ChatGPT or Claude vibe-code a clean custom frontend on top of ComfyUI, so the user gets a prompt box, a Generate button, and only the settings they need, instead of fighting messy node workflows.

### Phase 1: Describe the app, let the AI build it

**Do**
1. Ask ChatGPT or Claude to build "your OWN simple AI image app on top of ComfyUI" (description's words). "No coding skills needed. Just vibe code it!"
2. Keep the interface minimal: "a clean, easy interface with a prompt box, a Generate button and only the settings you really need" (description's words).

**Check**
- No check is stated: no prompt text, no generated code, no working demo description, and no settings list are in the retrieved text.

**Why**
The premise is that the node workflow is the friction, not the model: hiding the graph behind three controls (prompt, generate, needed settings) is the whole product idea. The description states the idea, not the implementation.

### Phase 2: (Unstated) Connect the frontend to ComfyUI

**Do**
- Not stated in the retrieved text. The description says the app is built "on top of ComfyUI" and that "We use AI to create a custom ComfyUI frontend that t..." (snippet truncated at that point). No API, queue, node, or workflow detail is given.

**Check**
- Nothing to check against: the connection mechanism is cut off by the snippet truncation and was not retrievable in this run.

**Why**
(Inference, labelled as such.) A frontend on top of ComfyUI must submit a workflow and read results back; the description's truncation is where that mechanism would have been named. No mechanism is claimed here.

### The human method, distilled

1. **Hide the graph, keep the controls.** Prompt box, Generate button, needed settings only: the interface is the product.
2. **Let the AI write the app.** The user describes the app; ChatGPT or Claude builds it. No coding skill is claimed to be needed.

**Depth status:** DEPTH-LIMITED. Only the video's premise and interface description are known, from the scanner description snippet. No transcript, captions, comments, code, stack, or settings were retrievable: captions hit the YouTube 429 hard stop and the description snippet truncates mid-sentence. What would reach FULL: the captions or the video itself, with the AI prompts used, the generated app's stack, and the ComfyUI connection shown. Report only; no skill is created from a description snippet.

## 7. "3D Pie Chart Data Visualization Animation with Geometry Nodes (Blender Tutorial)" (Ryan King Art)

Source: https://www.youtube.com/watch?v=FQ3UCKR6Ty8 | YouTube, Ryan King Art channel | Uploaded 2026-11-30 | Duration 2,283 seconds | 100 views (scanner metadata). Captions: unavailable, YouTube HTTP 429 on the subtitle endpoint (hard stop, see Depth-escalation usage). Comments: not mined (same 429 stop). Evidence is the scanner description snippet only.

Tools used: Blender, Geometry Nodes. No Blender version, node names, data source, or parameters are stated in the retrieved text. This is the same series and author as the 2026-11-24 "Create Data Visualizations with Geometry Nodes" census-density tutorial, which already has the skill `blender-geometry-nodes-data-visualization` (frame-reviewed 2026-11-26, DEPTH-LIMITED). This pie-chart video is a different chart workflow in that series, not the same workflow.

This audit records what the description discloses. The description is one sentence: "*In this Blender tutorial we will create this 3D Pie Chart Data Visualization Animation with Geometry Nodes.*" The remaining retrieved description text is a BlenderGrid render-farm affiliate link, a Blender Survey 2025 link, a link to the population-map tutorial (4wkS86ML72E), and a truncated font link. No workflow step, node, value, or data source is stated.

**Depth status:** DEPTH-LIMITED. The tutorial's subject (3D pie-chart data-visualization animation, Geometry Nodes) and its series relationship are known; nothing else is. What would reach FULL: the captions or a frame review, with the data input, the Geometry Nodes setup, and the animation drivers. A media download would add the tutorial's visuals but was not attempted against the YouTube 429 hard stop. Report only; no new skill is created, and the existing data-visualization skill is not expanded, because a one-sentence description cannot support a variant workflow without inventing the node setup.


## Have-vs-need: Aegis (primary)

| Tool/stage | Found in (video) | Status | Repo evidence | Recommendation |
|---|---|---|---|---|
| Ray-marched SDF planet rendering (Godot fragment shaders, box bounds) | Audit 1 | NEED | No planet renderer, no SDF ray marching in the inventory; foundry is TRELLIS image-to-3D + UE packaging | Watchlist. No adoption case in the foundry; record as a rendering reference for any future planet work, not a foundry stage |
| Sphere-assisted marching + normal-at-tolerance, baked SDF better than 8-bit stock noise | Audit 1 | NEED | No SDF baking stage; OptiX baking exists for textures, not SDFs | Watchlist. The "bake better than stock noise" lesson is the portable part: generated-field quality caps downstream quality |
| Rayleigh + Mie scattering atmosphere, separate shader/bound | Audit 1 | NEED | No atmosphere rendering in the inventory | Watchlist. Atmosphere-as-separate-shader is a separation pattern worth remembering, not a stage to build now |
| Unoptimized frame cost stated (0.75-1 ms) before optimization | Audit 1 | PARTIAL | HAVE: automated QA gates + multi-view render QA (`runtime/qa`, `review/`); NEED: no per-asset performance budgets | Backlog, P1 gap alert above. Adopt the habit (state one unoptimized number with its limits) in QA reporting; it does not fill the budget standard |
| Local ComfyUI video studio (Next.js frontend, own GPU, no per-second billing) | Audit 2 | NEED | No ComfyUI, no video-generation stage; intake/ is concept-to-input generation | Watchlist. Trailer/video work, when it starts, should price local-GPU vs. hosted the way Audit 2 does; no build now |
| Character swap: MiniMax H3 + SAM 3.1 tracking, per-shot choices, per-segment regeneration | Audit 2 | NEED | No rigging/retarget stage, no character-swap stage | Watchlist. The per-segment regeneration pattern (regenerate the bad segment, not the clip) is portable to any generated-asset iteration |
| VRAM-tiered workflow sizing (24/16/12 GB) + disk/RAM requirements stated | Audit 2 | PARTIAL | HAVE: AWS fleet ops for GPU runs (`fleet/`); NEED: no documented run-requirement tiers per workflow | Backlog. Use Audit 2's tier-table format when documenting foundry GPU runs; cheap documentation win, no code |
| Coding-agent-assisted install | Audit 2 | PARTIAL | HAVE: self-hosted CI runner, 16 workflows; NEED: no MCP-driven DCC loop (P2 gap) | Watchlist, P2 gap alert above. Agent-assisted install is adjacent, not the DCC loop; do not count it as the loop |
| Every step exports a real ComfyUI graph, chained on previous output | Audit 3 | PARTIAL | HAVE: promotion gates that re-derive receipts, evidence publishing per run (`docs/evidence/`); NEED: no chained intermediate-graph export in the foundry | Backlog. The provenance pattern (every step re-runnable from its own exported definition) matches Aegis's receipt model; check it against the foundry's stage definitions when the next stage is designed |
| 16 GB VRAM fit via one-model-family-at-a-time loading + offloading/tiling | Audit 3 | NEED | No VRAM-management stage in the inventory | Watchlist. Memory discipline pattern for GPU stages; revisit if a foundry stage hits VRAM limits |
| Finish: SDR-to-HDR + SeedVR2 upscale; 4K limits (tiling seams, HD-trained upscaler) | Audit 3 | NEED | No HDR/OCIO finish stage, no SeedVR2; ORM packing and OptiX baking are texture stages, not finish stages | Watchlist. The two-limits distinction (memory vs. training resolution) is the portable lesson for any upscale step |
| PI-H3 LoRA, 4 steps, pixel-predicting final step, VAE decoder skipped | Audit 4 | NEED | No MiniMax H3, no LoRA video stage | Watchlist, with the title correction carried: 9 min vs. 8 min on the author's hardware means PI-H3 is not the faster option there; evaluate on quality (motion, text, faces, sharpness), not speed |
| Face recompute / second-pass fixes for distant faces; audio-first two-pass workaround | Audit 4 | PARTIAL | HAVE: multi-view render QA + blind-review vote binding; NEED: no face-fix or second-pass stage | Watchlist. Second-pass refinement (FaceFix exists in the prior HyperFlow skill) is the pattern; Audit 4 adds the distant-face failure case to test against |
| Human-verified corpus + DPO pairs as acceptance mechanism | Audit 5 | PARTIAL | HAVE: blind-review vote binding (`review/`), QA gates; NEED: no AI-vendor acceptance spec (P1 gap) | Backlog, P1 gap alert above. Human verification + preference pairs is a verification step to copy into the acceptance-spec design, not the spec itself |
| Vibe-coded custom ComfyUI frontend (ChatGPT/Claude) | Audit 6 | NEED | No custom ComfyUI frontend, no vibe-coded app stage | Watchlist. Description-only evidence; the interface-minimalism idea (prompt, Generate, needed settings) is the portable part |
| Geometry Nodes data-visualization animation (pie chart) | Audit 7 | NEED | No data-visualization stage; sprite2D render pipeline is a different output | Skip. One-sentence evidence, no workflow; the sibling census-density skill already records the series |

## Have-vs-need: 2d3d

| Tool/stage | Found in (video) | Status | Repo evidence | Recommendation |
|---|---|---|---|---|
| Godot ray-marched SDF planets, fragment shaders on box bounds | Audit 1 | PARTIAL | HAVE: projection shaders (`shaders/projection.gdshaderinc`), Godot 4.7.2 Mobile renderer; NEED: no SDF ray marching, no planet rendering | Watchlist. Shader expertise transfers; the technique itself is a new stage only if a planet scene is ever needed |
| Baked SDF better than 8-bit stock Godot noise | Audit 1 | NEED | No SDF baking; procedural texture generators are seeded 2D, not SDF fields | Watchlist. Field-quality lesson applies to any baked field 2d3d adopts |
| CPU evaluation of the same SDF for collision (planned, not implemented) | Audit 1 | NEED | HAVE: Jolt physics; no SDF collision evaluation | Watchlist. The one-field-two-uses idea (render + collision from the same SDF) is worth remembering for authored terrain |
| Soran't local video studio + VRAM tiers | Audit 2 | NEED | HAVE: fail-closed spend gate (`pipeline/image_client.py`, $20 slice budget); no video studio | Watchlist. The tier-table format is the portable part for documenting pipeline GPU requirements |
| Per-segment regeneration at camera cuts | Audit 2 | PARTIAL | HAVE: asset installer with manifest/provenance, QA gates; no video segmentation | Watchlist. Regenerate-the-segment is the same discipline as 2d3d's gated, re-runnable pipeline stages |
| Graph-per-step export + chaining (Paint a plate) | Audit 3 | PARTIAL | HAVE: pipeline stages with manifests and acceptance (`pipeline/install_asset.py`); NEED: asset import validation gate (P1, roadmap rec 9) | Backlog, adjacent to the P1 gate. Exportable per-step definitions are what a validation gate checks; the pattern supports the gate design, it is not the gate |
| PI-H3 4-step video + face/audio second passes | Audit 4 | NEED | No video generation stage; generated art is via image client + procedural stand-ins | Watchlist. Trailer/asset-video use only; no pipeline change |
| Human-verified single-file scene corpus + DPO pairs | Audit 5 | PARTIAL | HAVE: reference-driven art pipeline (Depth Anything 3 + SAM 2 reconstruction); NEED: written art bible (P1, roadmap rec 2), no curated scene corpus | Watchlist, P1 gap alert above. A human-verified corpus with stated taste ("quiet, comforting") is adjacent to an art bible: it shows taste, it does not write the bible |
| Vibe-coded ComfyUI frontend / Geometry Nodes pie chart | Audits 6-7 | NEED | No ComfyUI frontend; procedural authoring is Python/GDScript, not Geometry Nodes data-viz | Skip. Thin evidence; no 2d3d adoption case |

## Have-vs-need: Desktop City

| Tool/stage | Found in (video) | Status | Repo evidence | Recommendation |
|---|---|---|---|---|
| Ray-marched SDF planets | Audit 1 | NEED | No planet rendering; fixed-view sprite pipeline, Blender sprite renders | Skip. No planet scope in a cozy idle city-builder; record only |
| Local video studio / character swap / music videos | Audit 2 | NEED | No video stage; procedural audio (`tools/make_audio.py`) only | Skip. No adoption case; the VRAM-tier documentation format is the only portable part |
| Paint-on-plate VFX + graph chaining + OCIO finish | Audit 3 | NEED | No VFX plate stage; sprite contract + standards, QA gates for views | Watchlist. Graph-chaining provenance is adjacent to the sprite contract's stable-ID discipline, not a replacement |
| PI-H3 video generation | Audit 4 | NEED | No video generation; AI inputs optional (`tools/openai_key.py`, `tools/tripo_key.py`) | Skip. No video scope |
| Cozy single-file Three.js diorama corpus (human-verified, DPO pairs) | Audit 5 | PARTIAL | HAVE: procedural authoring (`tools/procedural_art.py`, `building_families.py`, `city_*` family), art-judge + comparison tools; NEED: shader-driven skyline fill (P1) | Watchlist, P1 gap alert above. The corpus is a reference for cozy scene composition and a human-verified taste signal; it is not shader skyline fill and does not fill that gap. The single-file, zero-asset constraint is a useful composition exercise for diorama-scale scenes |
| Vibe-coded ComfyUI frontend / Geometry Nodes pie chart | Audits 6-7 | NEED | No ComfyUI; procedural authoring is Python, not Geometry Nodes data-viz | Skip. Thin evidence; no adoption case |

## Have-vs-need: Solarempire

| Tool/stage | Found in (video) | Status | Repo evidence | Recommendation |
|---|---|---|---|---|
| Godot ray-marched SDF planets, 0.75-1 ms unoptimized | Audit 1 | PARTIAL | HAVE: per-asset audit + optimization reports with measured figures (e.g. Aurelia Ring Station LOD0 299,998 tris, silhouette IoU 0.998); NEED: Godot import validation gate + re-measured export budgets (P1, ADR 0003) | Watchlist, P1 gap alert above. One unoptimized frame figure on unstated hardware is a data point for the re-measurement work, not a budget; the Godot import gate still waits on a Godot project existing |
| Atmosphere scattering as separate shader/bound | Audit 1 | NEED | No atmosphere stage; pipeline stages are audit/prepare/segment/retopo/match_camera/texture/finish/compare | Watchlist. Separation pattern only; space scenes may need atmospheres later |
| Character swap / video studio / music generation | Audit 2 | NEED | No video or character-swap stage; rigging stage exists for assets, not video swaps | Skip. Rigging here is asset rigging (`stages/rig.py`), not video character swapping; do not conflate |
| Graph-per-step export, 16 GB fit, SeedVR2 finish | Audit 3 | PARTIAL | HAVE: staged pipeline (`pipeline.sh`/`run.sh`) with audit + optimization reports per asset; NEED: no graph-export provenance per step | Watchlist. The staged pipeline already chains steps; Audit 3's exportable-graph pattern is a provenance upgrade to consider, not a new stage |
| PI-H3 video generation | Audit 4 | NEED | No video generation stage | Skip. No adoption case |
| Human-verified scene corpus + DPO pairs | Audit 5 | NEED | HAVE: concept PNG as visual authority; no scene corpus, no DPO process | Watchlist. Concept-as-authority is Solarempire's existing acceptance mechanism; the corpus pattern is a different mechanism, not a replacement |
| Vibe-coded ComfyUI frontend / Geometry Nodes pie chart | Audits 6-7 | NEED | No ComfyUI frontend; Blender stages, not Geometry Nodes data-viz | Skip. Thin evidence; no adoption case |
## Watchlist trending
- MiniMax H3 no-masking character-swap LoRA recipe (0.4 MP @ 8 steps, 6GB VRAM) (first seen 2026-10-09, status BACKLOGGED; seen again 2026-10-11, 2026-10-16, 2026-10-24, 2026-10-29, 2026-11-03, 2026-11-04, 2026-11-05, 2026-11-08, 2026-11-12, 2026-11-14, 2026-11-19, 2026-11-23, 2026-11-30) **TRENDING**
- MiniMax H3 HyperFlow 6GB workflow (14B, 6 steps, FaceFix + RelayVSR) (first seen 2026-11-25, status WATCH; seen again 2026-11-30)
- comfyui-minimax-h3-studio (BiggerFishy; SAM3 + color-inversion character-swap workflow, MIT) (first seen 2026-10-03, status BACKLOGGED; seen again 2026-10-09, 2026-10-16, 2026-10-21, 2026-10-29, 2026-10-31, 2026-11-03, 2026-11-11, 2026-11-12, 2026-11-23, 2026-11-30) **TRENDING**
- MiniMax H3 Reference-to-Video character swap + motion transfer (ComfyUI, local RTX 5070 Ti) (first seen 2026-10-24, status WATCH; seen again 2026-10-29, 2026-10-31, 2026-11-03, 2026-11-04, 2026-11-05, 2026-11-08, 2026-11-12, 2026-11-14, 2026-11-17, 2026-11-19, 2026-11-23, 2026-11-30) **TRENDING**
- ComfyUI Motion Previs Studio (3D blocking -> control passes -> ComfyUI) (first seen 2026-10-31, status WATCH; seen again 2026-11-03, 2026-11-12, 2026-11-30) **TRENDING**
- Opsis (self-hosted AI film studio, forms on ComfyUI graphs, Apache) (first seen 2026-10-31, status WATCH; seen again 2026-11-03, 2026-11-12, 2026-11-30) **TRENDING**
- EasyComfee V2 (open-source Higgsfield-UI-clone studio on ComfyUI, sintetizacom) (first seen 2026-11-03, status WATCH; seen again 2026-11-12, 2026-11-30) **TRENDING**
- IV Studio (open-source film studio on ComfyUI + MiniMax H3, idea to finished short) (first seen 2026-11-03, status WATCH; seen again 2026-11-04, 2026-11-05, 2026-11-08, 2026-11-09, 2026-11-11, 2026-11-12, 2026-11-14, 2026-11-19, 2026-11-30) **TRENDING**
- Open-source ComfyUI video app with self-installing portable backend (devdef; H3 VFX LoRAs, Qwen, Flux) (first seen 2026-11-03, status WATCH; seen again 2026-11-05, 2026-11-12, 2026-11-30) **TRENDING**
- ComfyUI-VFX-Suite (local VFX studio inside ComfyUI, pavlovfilmdirector, v0.1.0-preview) (first seen 2026-11-05, status WATCH; seen again 2026-11-12, 2026-11-30) **TRENDING**
- Fuobe (all-in-one ComfyUI creative studio, MIT, workingprototype/Fuobe) (first seen 2026-11-07, status WATCH; seen again 2026-11-12, 2026-11-30) **TRENDING**
- RelayVSR (large-small collaboration video super-resolution, ComfyUI) (first seen 2026-11-11, status WATCH; seen again 2026-11-12, 2026-11-17, 2026-11-18, 2026-11-25, 2026-11-30) **TRENDING**
- triXope ComfyUI nodes for MiniMax H3 filmmaking (H3 Screenwriter, Film Auteur, H3 Upscaler, Video Timeline Editor) (first seen 2026-11-13, status BACKLOGGED; seen again 2026-11-14, 2026-11-19, 2026-11-30) **TRENDING**
- H3MD Expression Studio (ComfyUI-H3MD-Expression, AGPL-3.0) (first seen 2026-11-26, status WATCH; seen again 2026-11-30)
- Godot multi-ray brush tire (7 rays per wheel, 20-degree total spread) (first seen 2026-11-24, status WATCH; seen again 2026-11-30)
- ComfyUI custom nodes wrapping intake/ stages (first seen 2026-09-27, status WATCH; seen again 2026-09-27, 2026-09-28, 2026-10-02, 2026-10-05, 2026-10-16, 2026-10-21, 2026-10-22, 2026-10-23, 2026-10-27, 2026-10-28, 2026-10-29, 2026-11-03, 2026-11-12, 2026-11-13, 2026-11-17, 2026-11-18, 2026-11-30) **TRENDING**
- RefMod (ComfyUI custom nodes, character identity without LoRA training) (first seen 2026-10-16, status BACKLOGGED; seen again 2026-10-21, 2026-10-29, 2026-11-03, 2026-11-05, 2026-11-08, 2026-11-12, 2026-11-30) **TRENDING**
- Raup shell morphospace (flare/verm/spire parametric 3D generation; snug-fit rule verm=1/flare; Blender geo nodes + TouchDesigner; Blender/TouchDesigner files on Patreon) (first seen 2026-10-04, status WATCH; seen again 2026-10-05, 2026-10-06, 2026-10-07, 2026-11-12, 2026-11-14, 2026-11-21, 2026-11-30) **TRENDING**
- Blender Geometry Nodes flower motion-design setup (first seen 2026-10-15, status WATCH; seen again 2026-10-22, 2026-10-26, 2026-11-12, 2026-11-14, 2026-11-16, 2026-11-21, 2026-11-30) **TRENDING**
- Geometry Nodes upright-billboard flat-line technique (Blender) (first seen 2026-10-22, status WATCH; seen again 2026-10-26, 2026-11-12, 2026-11-14, 2026-11-16, 2026-11-21, 2026-11-30) **TRENDING**
- Blender voxel-remesh merged-geometry repair (Pose brush separation + edit-mode delete/Grid Fill/Dyntopo) (first seen 2026-10-26, status WATCH; seen again 2026-11-12, 2026-11-14, 2026-11-21, 2026-11-30) **TRENDING**
- Blender hidden-geometry separation fix (F/G key slip, Separate by Selection) (first seen 2026-10-26, status WATCH; seen again 2026-11-12, 2026-11-14, 2026-11-21, 2026-11-30) **TRENDING**
- Blender Geometry Nodes data-visualization extrusion (census density map) (first seen 2026-11-26, status WATCH; seen again 2026-11-30)
- Blender 5.3 glitch render (Geometry Nodes + Cycles, 2000x4000, 24fps) (first seen 2026-11-27, status WATCH; seen again 2026-11-30)
- Animation-driven functional calculator (Blender Python plus Geometry Nodes, Chaotic-Zen) (first seen 2026-11-29, status WATCH; seen again 2026-11-30)

### Corrections to the trending snippet above (read before acting on it)

The snippet is pasted verbatim as the skill requires, but `trend_watchlist.py` matches by token overlap, and this run's queries produced false matches. The watchlist file itself was restored from backup and re-annotated with corrected, qualified notes (25 rows); the snippet's **TRENDING** flags on the rows below do not survive correction:

- **Not genuine reappearances (token overlap only):** Godot multi-ray brush tire (matched on "ray" for ray marching); triXope ComfyUI nodes, H3MD Expression Studio, RelayVSR, and RefMod (matched on MiniMax H3 / ComfyUI tokens; none named today); Raup shell morphospace, Geometry Nodes flower setup, upright-billboard technique, voxel-remesh repair, hidden-geometry fix, Blender 5.3 glitch render, and the animation-driven calculator (matched on Geometry Nodes / Blender tokens from the pie-chart query; none used today).
- **Pattern-level only (same family, different tool):** the ComfyUI studio-app rows (Motion Previs Studio, Opsis, EasyComfee, IV Studio, Fuobe, the self-installing ComfyUI video app, ComfyUI-VFX-Suite) reappear as a pattern because Soran't and Paint a plate are new studio apps on ComfyUI, not because those tools were used; the SAM3/H3 character-swap rows (comfyui-minimax-h3-studio, Reference-to-Video character swap, no-masking LoRA recipe) reappear as a pattern because Soran't swaps characters with SAM 3.1 + MiniMax H3 in its own implementation; the data-visualization extrusion row reappears only as the same author/series (pie chart vs. census-density extrusion). The ComfyUI custom-nodes intake row is an ecosystem signal only.
- **Genuine reappearance:** the MiniMax H3 HyperFlow 6GB workflow row, because today's Audit 4 is by the same author comparing PI-H3 against that exact workflow.
- **New tools with no prior row (10 rows appended to the watchlist):** Soran't, Paint a plate 1.12, PI-H3 LoRA adapter, Godot ray-marched SDF planets, Fable-Kawaii-3D-ThreeJS dataset, MiniMax Music 3, SAM 3.1 tracking for character swaps, SeedVR2 upscale in the Finish step, the vibe-coded ComfyUI frontend, and the Geometry Nodes pie-chart visualization. SeedVR2 and SAM 3.1 tracking had no prior watchlist row under those uses; the existing SAM rows cover scan cleanup, background removal, and facade segmentation, not tracking.

## Gap recommendations

1. **Copy the every-step-exports-its-graph pattern into Aegis's stage design (backlog).** Paint a plate chains three exported ComfyUI graphs, each reading the previous step's output, so any step is re-runnable and inspectable alone. Aegis already re-derives receipts at promotion gates; making each foundry stage export its own re-runnable definition would give the same property inside the pipeline. Next step: when the next foundry stage is designed, require an exported step definition as part of its evidence, and check the pattern against the prepared fix artifacts before building anything.
2. **Evaluate PI-H3 on quality, not on the title's speed claim (watchlist).** The author's numbers (9 min vs. 8 min) disprove "2X faster" on his hardware; the real finding is better motion, text, faces, speech, and sharpness at 4 steps with a decoder-skipping final step, plus known distant-face and audio failure modes with second-pass fixes. Next step: when trailer or asset-video work starts, test PI-H3 against the existing HyperFlow skill on the same prompt at 0.7 MP / 5 s, with a face-recompute pass for distant faces. Do not adopt on speed.
3. **Use the human-verified + DPO-pair pattern as the verification step in the Aegis acceptance-spec design (backlog, P1 gap).** The Three.js dataset's claim is verification (every item human-checked) plus preference pairs that encode taste. Next step: when the acceptance spec is written, require a human-verification pass and a small preference-pair set per asset class, mirroring the dataset's mechanism; the spec itself (what "good" means per type) is still unwritten.
4. **Adopt VRAM-tier tables for GPU run documentation (backlog, cheap).** Soran't documents 24/16/12 GB tiers with disk and RAM figures; Paint a plate documents one card, one resolution, one duration. Next step: add a tier table (card, resolution/duration, disk) to the next foundry or pipeline GPU run doc. No code, no new tool.
5. **Keep SDF planet rendering on the watchlist for Solarempire/Valkyrie planet work (watchlist).** The technique's portable lessons are: bake the SDF better than stock 8-bit noise, keep surface and atmosphere as separate shaders/bounds, evaluate the same SDF on the CPU for collision, and state one unoptimized frame cost before optimizing. Next step: none until a planet scene is scoped; the audit is the reference.

## Explicit non-goals

- Procedurally Generated Touge (Neat-Employ1455, r/proceduralgeneration, 1y7p9gt, relevance 30.7): held back from deep analysis for the third consecutive run. Evidence is still one sentence ("entirely procedurally generated using Unity splines, pooling system and realtime mesh generation") plus three non-technical comments (the author defining "touge" as a Japanese mountain pass). Correctly held: the spline-plus-pooling-plus-realtime-mesh pattern is recorded here, not as an audit, and no watchlist row was added for it on this thin evidence. A frame review of the clip would show the road but could not supply the missing spline, pooling, or mesh-generation parameters.
- "Testing out my custom 2D water shader..." (AltruisticFox6486, 1y7uann) and "What pre-release game optimization actually looks like" (JamesVoron, 1y7v3os): already audited 2026-11-29 (audits 3 and 6), re-scanned in the overlapping window. Scores rose (52 and 220) and comment counts rose (3 and 7), but the new comments are praise and general discussion (AI benchmarking, a 60 FPS demand), with no new technical evidence about either shader or combiner. Correctly not re-audited.
- YouTube advocacy videos: "Blender Needs Our Help..." (Josh - Blender Bros, I5-VmFYFmdU, Nov 23) and "I'm Trying to be Better Now." (Kaizen, ZfeyUU3_s3k, Nov 27, 171,051 views) are Blender Development Fund appeals. No workflow, no tooling. Correctly not deep-analyzed.
- The other 11 YouTube videos in the 14-day window: already in yesterday's scan; no new evidence. Correctly not re-audited. All 11 channels returned this run with zero warnings after the CA refresh, including Kaizen (bot-walled yesterday).
- Remaining 33 Reddit video posts below the top 8: showcase clips with zero or thin tooling signal (space MMO trailer, Godot ARPG boss fight, Moire fractal, 1KB JavaScript game, Children of Men Blender scene, procedural levels, mech tribute, GLSL studies, Tesla FSD simulator, hitbox bug, and similar). Correctly skipped under the 8-video cap. One near-miss is named so it is not lost: the Three.js tree generator (r/threejs, IDontMindMuch, seed-per-season/per-style tree generation, open source) is a procedural tool announcement without a disclosed generation method in the snippet; it was below the cap and not deep-analyzed.
- r/RealTimeVFX and r/3Dmodeling coverage: the scan returned HTTP 429 for both subs, so their video posts may be undercounted in this window. Recorded as a coverage gap, not as an absence of posts.
- Two retrieved comments were excluded from Audit 2's evidence: one in the Soran't thread about a "--vram-headroom" launch flag and a "27B local director" running nine times slower, and one in the Paint-a-plate thread about a 5070 Ti character-swap VRAM regression. Neither matches the post it was retrieved under (wrong tool, wrong workflow); both read as Arctic Shift index mismatches. No claim in this report depends on them. The fetch script truncates each comment body to 800 characters; no claim depends on unretrieved comment text.

## skill_library artifacts

Staged in `~/workspace/video-tooling-scout-public/` (publishing route per the skill, step 8; push and verification are recorded in the Evidence section below):

New skills (4), each with frontmatter name/description, Purpose, Source with URL, Tools used, phases with Do/Check/Why, human method distilled, Depth status:

- `procgen-worlds/godot-raymarched-planets-sdf` (Audit 1, PARTIAL)
- `ai-video/sorant-comfyui-video-studio` (Audit 2, PARTIAL)
- `ai-video/paint-a-plate-comfyui-vfx` (Audit 3, PARTIAL)
- `ai-video/minimax-h3-pi-h3-4step` (Audit 4, PARTIAL; variant of the existing `minimax-h3-hyperflow-6gb` skill: different adapter, different step behaviour, different quality profile; cross-linked to it, existing skill untouched)

Report-only, no skill: Audit 5 (DEPTH-LIMITED dataset announcement, no extractable workflow), Audit 6 (DEPTH-LIMITED, description snippet only), Audit 7 (DEPTH-LIMITED, one-sentence description, variant unreconstructable without inventing the node setup).

Full report published to `docs/scout-reports/have-vs-need-2026-11-30.md` in the same staging tree, with the `docs/scout-reports/README.md` index updated. New watchlist rows synced into the repo mirror's `video-tooling-scout/references/tooling-watchlist.md`. New skill rows added to the grouped table in `skills/README.md` under their categories, and the root README skill/category counts updated (chronological prose not added, per the 2026-10-20 rule).

## Evidence and working files

- Reddit scan (saved, includes the RealTimeVFX and 3Dmodeling 429 warning lines before the JSON): `hidden_files/scout-2026-11-30/reddit.json`
- YouTube first scan (SSL failure, all 11 channels): `hidden_files/scout-2026-11-30/youtube.json`
- YouTube re-scan after the CA refresh (15 videos, 0 warnings): `hidden_files/scout-2026-11-30/youtube2.json`
- Full post texts for the audited Reddit posts (Arctic Shift): `hidden_files/scout-2026-11-30/fulltext.json`
- Comment fetches for the top 8 Reddit posts (Arctic Shift, 800-character truncation per comment; two transient 422s retried successfully, one via direct module call): `hidden_files/scout-2026-11-30/comments.json`
- Paint-a-plate deep-dive metadata check (bot wall, oEmbed only): `hidden_files/scout-2026-11-30/work/6uVHvw6gsC8.log`
- YouTube caption checks for Audits 6 and 7 (oEmbed only, bot wall) and subtitle-download 429s: `hidden_files/scout-2026-11-30/work/FQ3UCKR6Ty8.log`, `hidden_files/scout-2026-11-30/work/Rm4btmX9MtM.log`, `hidden_files/scout-2026-11-30/work/FQ3UCKR6Ty8.subs.err`, `hidden_files/scout-2026-11-30/work/Rm4btmX9MtM.subs.err`
- Watchlist before this run's annotations: `hidden_files/scout-2026-11-30/tooling-watchlist-before-2026-11-30.md`
- Trend snippet as generated: `hidden_files/scout-2026-11-30/trend-snippet.txt`
- YouTube recovery: the first scan failed on all 11 channels with SSL CERTIFICATE_VERIFY_FAILED (self-signed certificate, sandbox egress proxy MITM). The current Hatch egress CA (fingerprint 63:ED:44:D2:...) was verified absent from the video-summarizer venv's certifi bundle, appended from `/usr/local/share/ca-certificates/hatch-egress-ca.crt` to that bundle (`~/workspace/skills/video-summarizer/.venv/`, the venv whose yt-dlp the YouTube scanner uses), and the re-scan then returned 15 videos with zero warnings. No channel was bot-walled in the re-scan.
- No media downloads, no live browser, no posts, comments, or votes anywhere in this run.
