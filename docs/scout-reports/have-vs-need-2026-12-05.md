# Video tooling scout: have vs need, 2026-12-05

Depth mode: `pre-approved`, max 2 media downloads per run (Ehsan 2026-09-27). No live browser used anywhere in this run. Reddit via Arctic Shift API; YouTube via yt-dlp metadata only for the channel scan, and via `yt_extract.py` (captions/metadata) for the two linked tutorials. No Whisper model download was attempted (sandbox rule). No posts, comments, or votes anywhere in this run.

This run covers the last 2 days, which overlaps 2026-12-04. Two of the highest-ranked Reddit posts in this window were already deeply analyzed on 2026-12-04 (the planet forest meshlet/voxel video, 1ybw98m, audit 2; the Ripple-vs-Viggle edit-propagation post, 1ybtw7x, audit 4) and are not re-audited here. The ragdoll post (1ycq7a6, ranked 6th) carries a real but two-sentence method and was passed over under the 8-audit cap in favour of the trees tutorial (ranked 18th), whose full captions and measured triangle figures give FULL depth; the ragdoll method is preserved in one paragraph under Explicit non-goals. Per the goal workspace rules, this report is kept as internal bookkeeping in the goal hidden_files directory, not as a document in the goal files directory; the published copy is in the skill_library repo under `docs/scout-reports/`.

## Gap alerts

No P1 gap was filled today. Read every alert below as evidence toward a gap, or as an adjacent pattern, not as a close. Every gap in `references/p1-gaps.md` stands.

1. **P1, adjacent evidence only, rigging / skinning / animation-retarget (Aegis).** Audit 4 names the retarget-adjacent act directly: Mixamo and Quaternius animations "fitted to his skeleton" on a Meshy image-to-3D body. But the fitting itself is a black box: no retarget tool, no bone mapping, no fitting step is stated in the post or in any of the 25 retrieved comments, and the engine is never named. It is evidence that creators assemble characters from a generated body plus library animations, and that the assembly step goes undescribed. It is not a rigging stage. The gap stands.
2. **P1, adjacent evidence only, per-asset performance budgets (Aegis).** Three audits carry measured numbers, and none of them is a per-asset budget. Audit 8 measures a whole scene: 19,034 trees, about 17 million tree triangles in view with full models versus about 190,000 finished, on an RTX 5080 in Godot 4. Audit 3 measures a whole build: 3.9 GB to 896 MB in four staged cuts, with texture sizes 512/256/1024/2048. Audit 6 measures a whole generation: 15 seconds of video in 13 minutes (captions) at 0.3 MP upscaled to 2208x1248 on a 6 GB laptop card. Those are system-level measurements for one scene, one build, and one card. No tri count, texel density, or draw-call budget per asset appears anywhere. The gap stands.
3. **P1, adjacent evidence only, automated engine import validation gate (Aegis).** Audit 3 is the nearest thing, and it runs in the opposite direction: a build script rewrites texture importer settings before the demo build and puts them back afterwards, which the author himself calls the part he does not love, because a build that dies halfway leaves the settings dirty by hand. The one retrieved commenter reply proposes the fix (dump originals to JSON first, restore in a `finally`, add a menu item to re-read the JSON after a crash). That is a restore discipline, not a validation gate: no naming, dimensions, pivot, manifest, or provenance check is stated. The gap stands.
4. **P1, negative evidence, mesh compression + virtual-texture output standard (Aegis).** Audit 7 routes around meshes entirely: CC0 scanned models are turned into Gaussian splats and rendered as splats, with no mesh compression, no virtual texturing, and no normal-map standard anywhere in the post or comments. Audit 8 keeps meshes but fakes them at distance with LOD tiers and flat impostors, again with no compression or virtual-texture stage. Both are evidence that creators avoid the missing stage by changing representation, not by filling it. The gap stands.
5. **P2, no new evidence, MCP-driven DCC loop (Aegis).** No MCP, agent-driven DCC, or agentic iteration loop appears in any of the 8 audits. Audit 4 discloses heavy AI assistance in writing code ("All the code was written by Claude Fable 5.2 in Claude Code. I directed and playtested"), with headless self-checks by the model and feel judged only by the human playing. That is an AI-assisted authoring loop, not an MCP-driven DCC loop, and is not claimed as one. The gap stands, unchanged.

No match this run for: mesh-refinement stage with deviation metrics, AI-vendor generation/acceptance spec, asset import validation gate (2d3d), production-conversion stage (2d3d), written art bible (2d3d), shader-driven skyline fill (Desktop City), or Godot import validation gate plus re-measured export budgets (Solarempire). Audit 1's prompt-assist levels are prompt tooling, not a written "what good means" per asset type. Audit 5's pose composer exports PNG references, not an import gate. Audit 8's forest is vegetation LOD, not a skyline fill.

## Depth-escalation usage

- Downloads attempted: 0. Downloads succeeded: 0. Downloads blocked/skipped: 0. No download was retried. No approval card or `pending_user_confirmation` was hit. Neither allowance slot was used: both linked YouTube tutorials have full caption tracks, and every other audit's tooling signal sits in full post text and comments.
- Audit 6's tutorial (YouTube `CHH1zxaAsa0`, 768 s, CG Pixel) has 291 caption segments, retrieved via `yt_extract.py`, plus a description carrying the same workflow and the Drive/Civitai links. The captions carry the context-window parameters, the 6-step vs 4-step timings, and the DLSS5 settings. One discrepancy is flagged, not smoothed over: the post headline claims 30 minutes for 15 seconds, while the tutorial's own timings are 45 minutes at 6 steps without LoRA and 13 minutes at 4 steps with the LoRA and an image input. The audit reports both and treats the 13-minute figure as the tutorial's measured claim.
- Audit 8's tutorial (YouTube `HCwiPzI1x5Q`, 652 s, Coding Quests) has 334 caption segments, retrieved via `yt_extract.py`, plus a description carrying the measured figures (19,034 trees, about 17M vs about 190,000 triangles, Godot 4, RTX 5080). The captions carry the LOD, billboard, culling, fog, and backdrop method. Two ASR artifacts are flagged: the transcript's "frustum calling"/"occlusion calling" are read as frustum/occlusion culling, and the Fortnite 144-view impostor figure is the author's citation of Epic's practice, not something he built.
- Native Reddit clips (audits 1, 2, 3, 4, 5, 7) were not downloaded or frame-reviewed; their tooling signal is in the full post text and comments, and no workflow detail in this report depends on a clip. Full post text was retrieved via the Arctic Shift API for all 14 candidate posts (not the 300-character scan snippets). Comments were retrieved with `fetch_comments.py`: audit 1, 7 of 7 reported; audit 2, 25 of 59 reported (top 25 by score, the script's cap; the author's slot-pool explanation is among them); audit 3, 1 of 2 reported; audit 4, 25 of 92 reported (top 25 by score; the author posted no reply in the retrieved set); audit 5, 2 of 3 reported; audit 6, 5 of 5; audit 7, 25 of 25; audit 8, 1 of 1. Two posts (audits 7 and 8 in the candidate list, the paper-craft and planet posts) first returned Arctic HTTP 422 on comments; a retry retrieved 25 comments each, and neither post was audited. No claim in this report depends on a missing comment.
- YouTube scan recovery: the first `scan_youtube.py` run failed all 11 channels with SSL CERTIFICATE_VERIFY_FAILED from the sandbox egress proxy (rotated Hatch egress CA; current fingerprint C2:CA:54:29:7F:CF:D5:73:D4:4F:23:AF:35:5C:20:9B:F6:A0:78:D0:FD:AF:BA:33:43:2C:B0:1D:61:D4:DC:B0, superseding the 2026-12-04 fingerprint 86:ED:F2:DE:...). The current CA from `/usr/local/share/ca-certificates/hatch-egress-ca.crt` was appended to both venv certifi bundles (video-summarizer and local-video-summarizer), the saved CA copy refreshed, and the scan re-run once per the skill: 15 videos found, 0 warnings. YouTube was not reported as down.

## Videos scanned

- Reddit: 42 video posts, 23 subreddits, last 2 days, minimum score 20 (Arctic Shift API). Two warnings: r/VoxelGameDev and r/Simulated returned HTTP 429, so posts from those subs may be undercounted in this window. Ranked by tooling relevance x engagement.
- YouTube: 11 configured channels, 14-day window, minimum duration 240 s (after CA recovery). 15 videos found, 0 warnings. Highest scores: Realistic Clouds 12 (already deeply analyzed on 2026-12-02), candy canes 10, 3D pie chart 10, Animated 3D Bar Chart 10, Batch Renamer 9, ChatGPT ComfyUI frontend 8, cloth pinning 8. New since 2026-12-04 in the list: Urbanify city generator review (Dec 2, score 5) and the Baidu unlimited-SVG guide (Dec 4, score 5); both were scanned only (title, channel, description snippet, score) and no workflow is claimed from a snippet alone.
- Deeply analyzed: 8 (audits 1-8 below). Audit order follows the Reddit relevance ranking, skipping the 2 posts already audited on 2026-12-04 and the ragdoll post passed over under the cap (see header). Scanned but not deeply analyzed: 34 Reddit posts plus 15 YouTube videos; see Explicit non-goals.
- Comment and post-text evidence: full post text retrieved via Arctic Shift for all 8 audited posts; comment counts are stated per audit above.

## 1. "H3 Continuity Studio v2.2: biggest update so far" (rambrogi)

Source: https://v.redd.it/dwijkzypak5i1 | r/comfyui post 1ycr3p2 (score 95, 7 comments, 7 retrieved) | Posted 2026-12-04 10:33 ET | Creator: rambrogi | Duration: not stated in the scan output

Tools used: ComfyUI, MiniMax H3, H3 Continuity Studio v2.2.0 (open-source node pack + timeline UI, MIT, https://github.com/KadoBOT/ComfyUI-H3-Continuity-Studio), ComfyUI native `Generate Text` node (Qwen 3.5 / Gemma 4) or any OpenAI-compatible endpoint (LM Studio, Ollama, Strata), `still_image` subgraph wrapping any image model (Qwen Image 2.1, H3 Image, MOSS, Fibo, Krea, Flux named). No version numbers for ComfyUI or the image models are stated. The linked walkthrough (ricardoambrogi.com) was not opened in this run (no browser in this loop), so its latent-pinning technical notes are not claimed here.

This audit reconstructs the workflow from the author's full post text (2,633 characters) and all 7 retrieved comments. The video clip itself was not frame-reviewed; no workflow detail depends on the clip. The video's core method is: edit only the bad range of a rendered clip, on the latent grid, with everything before and after it locked, instead of re-rolling from frame 0.

### Phase 1: Edit one range in place, on the latent grid

**Do**
1. Mark an `[In, Out]` span on a rendered clip and regenerate only that section "on H3's 17-frame latent grid directly from `.safetensors` (no VAE decode/re-encode shift)".
2. Pin both ends to keep the original ending, or let the edit continue to the end of the clip.
3. Use the existing clip as reference (`@chunk`): the demo marks the range around a rabbit popping out of a case and swaps only that part for a countdown bomb. "The frames before it, her hand lifting the lid, and her face stay locked."
4. For a single bad frame, use `Fix frame` with an I2I still guide. Regenerate AI audio for a range, or use instant CPU mute/duck.

**Check**
- The locked frames must not drift: the hand-lifting-the-lid frames and the face before the marked range stay as rendered. A commenter (MrGazzArt) names exactly this failure in his own chaining workflow: "i chain shots off the last frame of the previous clip and the drift stacks up fast, faces especially". In-place editing is presented as the fix for that drift.
- The edit must not shift colour or detail through a VAE round trip: working directly from `.safetensors` on the latent grid is the stated reason no decode/re-encode shift occurs. No measurement of shift is given.

**Why**
Re-rolling from frame 0 re-pays the whole clip's cost and re-rolls the dice on every frame that was already right. Editing on the latent grid keeps the good frames byte-identical in effect and confines the model's freedom to the marked range, so a fix cannot break the shot around it.

### Phase 2: Cut non-destructively on a timeline

**Do**
1. Trim, slip, slide, and razor split (`S`) on the timeline; freeze frames; branch from a frame.
2. Comp takes DAW-style: toggle takes live with the eye icon.
3. Bake edits fast on CPU, and preview "fast packet-copy drafts before exporting a master".

**Check**
- Takes must toggle live without re-rendering: the eye icon switches the take in the timeline. No take count or preview resolution is stated.
- Draft previews must be fast: packet-copy drafts are the stated fast path, with a master export as the separate final step.

**Why**
Multi-shot H3 work is take management, not single-clip generation. A timeline that treats takes like audio takes lets the editor compare versions without paying a render per comparison, and a cheap draft preview keeps the expensive master export for the chosen cut.

### Phase 3: Let the model write prompts at three levels, without holding VRAM

**Do**
1. Use the inline wand on individual prompt fields at three levels: `Short`, `Detailed`, `Elaborate`.
2. Use full-block assist to fill or refine an entire tab (Camera, Lighting, Action) at once, with diff badges and 1-step Undo; use whole-clip beat expansion and revision.
3. Drive it with ComfyUI's native `Generate Text` node (Qwen 3.5 / Gemma 4) or any OpenAI-compatible local/cloud endpoint (LM Studio, Ollama, Strata), "with automatic VRAM unloading before GPU renders".

**Check**
- Assist output must be reviewable before it lands: diff badges show what changed, and 1-step Undo reverts it. No example prompt or diff is quoted in the post.
- The language model must not hold VRAM during the render: automatic unloading before GPU renders is the stated mechanism. No VRAM figure is given.

**Why**
Prompting is the slow, fiddly part of multi-shot consistency, and a language model that holds VRAM hostage during a render makes the render slower or impossible on a small card. Assisting at field, tab, and clip level matches the three scales at which a prompt goes wrong, and unloading before the render keeps the two jobs from fighting over the same memory.

### Phase 4: Plug any image model in for cast and location continuity

**Do**
1. Wrap whatever image workflow is already in use (Qwen Image 2.1, H3 Image, MOSS, Fibo, Krea, Flux) in a subgraph and wire it in as `still_image`.
2. Use it for T2I cast/location sheets, I2I scene frames, and video-to-still continuity.

**Check**
- The wrapped workflow must be reusable unchanged: the subgraph wraps "whatever image workflow you already use", so the check is that an existing workflow drops in without being rebuilt. No wrapped workflow is shown.
- Continuity must hold across the stills and the video: cast/location sheets are the stated use, but no consistency measurement is given.

**Why**
Character and location drift is the failure the whole pack exists to prevent, and drift starts in the stills. One wrapped image workflow feeding both the sheets and the scene frames keeps one source of truth for what a character and a place look like, instead of a fresh generation per shot.

### Phase 5: Overlap lanes, search the library, checkpoint lightly

**Do**
1. Overlap clips on separate video lanes "with exact switch-frame crossfades".
2. Search projects instantly in SQLite, save "lightweight JSON checkpoints", and preview fast packet-copy drafts before exporting a master (see Phase 2).

**Check**
- Crossfades must switch on the exact frame: "exact switch-frame crossfades" is the stated precision. No frame number example is given.
- Checkpoints must stay light: JSON checkpoints, not renders, are the save format. No checkpoint size is stated.

**Why**
Multi-lane overlap is how a cut is built, and a cut that cannot be searched or checkpointed cheaply is a cut that gets rebuilt from scratch. SQLite search plus JSON checkpoints make the project library the working memory of a multi-shot job.

### The human method, distilled

1. **Never re-roll a good frame.** Mark the bad range, regenerate only it on the latent grid, pin both ends.
2. **Lock what is already right.** The face, the hand, the frames before the range: locked, not re-generated.
3. **Edit like audio.** Takes toggle live, drafts are packet copies, the master is exported once.
4. **Prompt at the scale of the mistake.** Field, tab, or whole clip; diff badges and one Undo before anything lands.
5. **One image workflow, wrapped once.** Cast and location sheets come from the same subgraph as the scene frames.

**Depth status:** PARTIAL. Full post text plus all 7 comments, with exact version (v2.2.0), the 17-frame latent grid, the `[In, Out]` mechanism, the three prompt-assist levels, the named endpoints and image models, and the MIT/GitHub/docs links. The linked walkthrough's latent-pinning notes were not read (no browser), no node settings, no VRAM figure, and no measurement of drift or shift is stated. The commenter's head-turn question ("does the regenerated chunk keep the face consistent if she turns her head mid-edit?") is unanswered in the retrieved comments, as is whether the two-pass setup the author confirms ("Yes! ... my setup also uses two pass, and it works perfectly") needs any special setting. What would reach FULL: the walkthrough's latent-pinning notes, the node settings, and one before/after range edit with its locked frames. New skill candidate: see skill_library artifacts below.

## 2. "1.5 years into my snowy survival game in Godot 4: ~1,000 zombies on screen, a camp to come home to" (Howlbolt)

Source: https://v.redd.it/xk38rbct7m5i1 | r/godot post 1yd0oyc (score 496, 59 comments, 25 retrieved) | Posted 2026-12-04 17:00 ET | Creator: Howlbolt | Duration: not stated in the scan output

Tools used: Godot 4 (version not stated beyond "Godot 4"), one MultiMesh, one shared water shader. No plugins, no GDExtension, no frame rate, resolution, or GPU is stated. The game is Last Flight, a top-down survival game, 1.5 years in development, no Steam page yet (Steam account verification pending at post time).

This audit reconstructs the workflow from the author's full post text (1,040 characters) and the 25 retrieved comments, including the author's slot-pool explanation. The video clip itself was not frame-reviewed; no workflow detail depends on the clip. The video's core method is: draw the crowd cheaply, promote only the few bodies near the player to real animated zombies, and swap them back out of view so the promotion is never seen.

### Phase 1: Draw ~1,000 dead in one MultiMesh, posed on the GPU

**Do**
1. Draw "around 1,000 dead drawn with a single MultiMesh, posed on the GPU, following a flow field toward noise".
2. Let the flow field steer the crowd; the crowd's target is noise, not the player, until a body is promoted (see Phase 2).

**Check**
- The crowd must read as a crowd, not as one repeated pose: GPU posing plus flow-field steering is the stated mechanism. No pose count or variation figure is stated.
- The crowd must not pop when a body changes state: swaps happen "out of view so nothing pops in front of the player" (Phase 2).

**Why**
One MultiMesh with GPU posing pays one draw path for a thousand bodies. Giving the crowd a flow field instead of per-body AI keeps the steering cost flat: the field decides direction, the bodies follow it.

### Phase 2: Promote at ~22 m into a fixed pool of 32 real zombies

**Do**
1. "Within ~22 m they swap out for real animated zombies (capped at 32), out of view so nothing pops in front of the player."
2. Keep the real ones "in a fixed pool of slots. When one dies, the slot frees up, and the next crowd body that gets close enough is swapped for a real one in the exact same spot, pose and animation frame, so you never see anyone pop in." (author's comment reply)
3. Send bodies back the same way: "Ones that wander far away and haven't noticed you go back into the crowd the same way."

**Check**
- The swap must be invisible: same spot, same pose, same animation frame, and out of view. The author's reply to the promotion question is the check: the promoted body inherits the crowd body's exact state.
- The cap must hold: 32 real zombies maximum, in fixed slots. No slot-allocation failure mode is described.

**Why**
Only the bodies near the player can be seen well enough to deserve real animation, and only 32 of them are ever needed at once. A fixed pool makes the expensive part bounded: the crowd can be a thousand strong because the animated part is capped at 32, and inheriting exact state makes the boundary between the two representations unobservable.

### Phase 3: Share one water shader everywhere

**Do**
1. Use "one shared shader used everywhere (tunnels, a dam, ice holes, a creek): flow-direction ripples, foam, cheap lamp reflections without SSR, and a wet mask that slowly dries after a pump drains a flooded tunnel".

**Check**
- The water must read in every context from the same shader: tunnels, dam, ice holes, creek. No shader code or parameter is stated.
- The wet mask must dry over time after a pump drains a flooded tunnel: "slowly dries" is the stated behaviour, with no drying duration given.
- Lamp reflections must stay cheap: "without SSR" is the stated constraint. A commenter notes the snow "reads a bit like feathers on calm days" because it drifts horizontally; the author agrees and says he will adjust it to the game's weather flow. That is a look note on snow, not on the water shader, and no shader change is claimed from it.

**Why**
One shader for all water keeps the look consistent and the maintenance in one place. Cheap lamp reflections without screen-space reflections keep the frame budget for the crowd, and a drying wet mask turns a state change (tunnel drained) into visible world state without a separate system.

### Phase 4: Cut buildings open for the isometric camera

**Do**
1. "Buildings use a cutaway so you can see interiors from the isometric camera."

**Check**
- Interiors must be visible from the fixed isometric view: the cutaway is the mechanism. No cutaway construction detail is stated.

**Why**
A top-down isometric camera cannot see inside a closed roof. Cutting the building open is cheaper than a dynamic roof-hiding system and keeps the interior readable from the one camera the game has.

### The human method, distilled

1. **One draw path for the crowd, 32 slots for the real thing.** A thousand bodies are cheap; 32 animated ones are the budget.
2. **Swap out of view, inherit exact state.** Same spot, same pose, same animation frame, or the swap is visible.
3. **One shader for all water.** Ripples, foam, cheap reflections, a drying wet mask: one place to maintain.
4. **Cut the building open.** The camera is fixed, so the architecture adapts to it, not the other way round.

**Depth status:** PARTIAL. Full post text plus the author's slot-pool explanation in the retrieved comments, with exact counts (1,000, 32, ~22 m) and the named mechanisms. No frame rate, resolution, GPU, shader code, flow-field resolution, or pose data is stated, and the clip was not frame-reviewed. What would reach FULL: the MultiMesh/GPU-pose setup, the flow-field construction, and a measured frame time. New skill candidate: see skill_library artifacts below. Distinct from the 2026-12-03 GDExtension 200k flow-field sim skill (`godot-gdextension-flow-field-crowd-sim`): that sim is native C++ at a fixed 60 ticks/s with a GDScript mirror; this one is a single MultiMesh with GPU posing and a fixed-slot promotion pool, and no native code is named.

## 3. "Our demo build went from 3.9 GB to 896 MB. Almost all of it was Addressables groups and build-time texture sizes" (Fun_Tomorrow_5283)

Source: https://v.redd.it/6aq6zhc8ek5i1 | r/unity post 1ycrljw (score 25, 2 comments, 1 retrieved) | Posted 2026-12-04 10:53 ET | Creator: Fun_Tomorrow_5283 | Duration: not stated in the scan output

Tools used: Unity, Addressables groups, a build script that applies texture importer overrides before the demo build and restores them afterwards. No Unity version, no Addressables version, and no script code is stated. UI atlases were not touched.

This audit reconstructs the workflow from the author's full post text (1,228 characters) and the one retrieved comment. The video clip itself was not frame-reviewed; no workflow detail depends on the clip. The video's core method is: exclude what the demo cannot reach, shrink what it can, and let a build script do the shrinking so the full game still builds at full resolution.

### Phase 1: Exclude unreachable tier prefabs (3.9 GB to 2.68 GB)

**Do**
1. "The demo stops at upgrade tier 4, so every tier prefab above that moved to a separate Addressables group that the demo build leaves out."

**Check**
- The demo must still contain everything it can reach: tier 4 and below stay in. No verification step is stated beyond the build shipping.

**Why**
A demo that stops at tier 4 has no business shipping tier 5+ prefabs. An excluded Addressables group is a shipping decision, not a deletion: the full game keeps the assets, the demo build leaves the group out.

### Phase 2: Exclude whole unreachable upgrade lines (2.68 GB to 2.28 GB)

**Do**
1. "Whole upgrade lines that can't be reached inside the demo went into the same excluded group."

**Check**
- The line, not just the prefab, must be unreachable: whole lines go, not individual prefabs. No list of lines is given.

**Why**
Excluding by line, not by prefab, is what makes the cut complete: a reachable line with one missing prefab would break the demo, and a leftover unreachable prefab is dead weight.

### Phase 3: Shrink the cast and the maps (2.28 GB to 1.05 GB)

**Do**
1. "The demo ships a smaller cast, so the other character prefabs got their own excluded group."
2. "In the same pass normal maps went to 512 and metallic/smoothness maps to 256."

**Check**
- The shipped cast must be the demo's cast only: other character prefabs are excluded as a group. No cast list is given.
- Normal maps at 512 and metallic/smoothness at 256 are the stated sizes. No before sizes are stated.

**Why**
Character prefabs are the heaviest single items after the tier content, and normal/metallic maps are the heaviest maps per pixel of visible return at demo scale. Cutting both in one pass is what makes this the largest single cut (1.23 GB).

### Phase 4: Shrink base colour, keep a 2048 whitelist (1.05 GB to 896 MB)

**Do**
1. "Base colour maps on the tier models went to 1024."
2. "A short whitelist stays at 2048 (ground, walls, gate, the mill platform) because those fill the screen."

**Check**
- Whitelisted surfaces must be the ones that fill the screen: ground, walls, gate, mill platform. No other surface is whitelisted.
- Tier-model base colour at 1024 is the stated size. No before size is stated.

**Why**
Resolution is spent where the screen is: a surface that fills the screen earns 2048, a tier model seen at a distance does not. A whitelist, not a blanket cap, is what keeps the demo from looking uniformly soft.

### Phase 5: Apply and restore importer overrides by build script, and fix the fragility

**Do**
1. "The texture sizes are importer overrides that a build script applies right before the demo build and puts back afterwards, so the full game still builds at full resolution. UI atlases weren't touched."
2. The author names the flaw himself: "The part I don't love is rewriting importer settings and restoring them. It works, but if the build dies halfway you're left cleaning up by hand. Is anyone doing per-build texture budgets in a cleaner way?"
3. The one retrieved commenter (Federal-Row2373) proposes the fix: "i'd dump the original importer settings to a json file before touching anything, then run the restore inside a finally block so normal failures still clean up. if unity actually crashes mid-build, a quick menu item that reads that json back saves you from fixing it by hand."

**Check**
- The full game must still build at full resolution after the demo build: restore-after-build is the mechanism. The failure case is a build dying halfway, leaving settings dirty.
- The commenter's fix must cover both failure kinds: `finally` for normal failures, a menu item re-reading the JSON for a hard crash. Neither the script nor the JSON format is shown.

**Why**
Per-build budgets only work if the full-resolution source of truth survives the demo build. A script that rewrites and restores is one unguarded failure away from corrupting the project's importer settings, so the dump-first, restore-in-`finally`, recover-by-menu-item discipline is the part that makes the recipe safe to run unattended.

### The human method, distilled

1. **Exclude by reachability, not by size.** If the demo cannot reach it, it does not ship, whatever it weighs.
2. **Spend resolution where the screen is.** 2048 for what fills the screen, 1024/512/256 for the rest, by whitelist.
3. **The build script owns the shrink.** Overrides go on before the build and come off after, so the full game is never downgraded.
4. **Dump first, restore in `finally`.** A build that dies halfway must not leave the project dirty; the commenter's JSON + `finally` + menu-item recovery is the fix the author asked for.

**Depth status:** PARTIAL. Full post text with exact staged sizes (3.9 GB, 2.68 GB, 2.28 GB, 1.05 GB, 896 MB), exact texture sizes (512, 256, 1024, 2048), the whitelist, and the commenter's recovery pattern. No Unity/Addressables versions, no script code, no before-sizes for the maps, and only 1 of 2 reported comments was retrieved. What would reach FULL: the build script itself and the JSON dump format. New skill candidate: see skill_library artifacts below.

## 4. "My wizard game's first boss: Hyperion!" (najsonepls)

Source: https://v.redd.it/x76rri934o5i1 | r/aigamedev post 1yd8kyk (score 276, 92 comments, 25 retrieved) | Posted 2026-12-04 23:25 ET | Creator: najsonepls | Duration: not stated in the scan output

Tools used: Claude Fable 5.2 in Claude Code (all code), Meshy (image to 3D, body), Mixamo and Quaternius animations "fitted to his skeleton", Suno (music), Sonniss GDC bundles (sounds). The engine is never named in the post or in the retrieved comments (a commenter asks; no author answer is in the retrieved set), and no engine is claimed here. The game is a browser wizard game, free at patch.gg (link in the post, not opened in this run).

This audit reconstructs the workflow from the author's full post text (784 characters) and the 25 retrieved comments, which are mostly play feedback (camera shake, speed, damage numbers) rather than process. The video clip itself was not frame-reviewed; no workflow detail depends on the clip. The video's core method is: the model writes the code and checks itself headlessly, the human judges only feel by playing, and the boss's body and moves come from a generated mesh plus library animations fitted to it.

### Phase 1: Direct the model, playtest the feel

**Do**
1. "All the code was written by Claude Fable 5.2 in Claude Code. I directed and playtested: it changes one thing, gives me a build, I play it and say what feels wrong, repeat."
2. Let the model check itself headlessly: "It checks itself by running the game headless, but it can't watch him move or hear anything, so the feel of every move and sound was me playing."

**Check**
- Correctness is the model's job (headless runs); feel is the human's job (playing). The author draws that line explicitly: the model cannot watch or hear, so no headless check can stand in for a playtest.
- The loop is one change per build, judged by play. No build count, no test harness, and no headless-check detail is stated.

**Why**
A headless check can prove the game runs; it cannot prove a move feels right. Splitting the loop that way keeps the model on what it can verify and the human on the one thing only a player can judge, and one change per build keeps the blame for a feel regression on exactly one change.

### Phase 2: Generate the body, fit library animations to it

**Do**
1. "Not code: his body is from Meshy (image to 3D), his moves are Mixamo and Quaternius animations fitted to his skeleton".
2. Hyperion is "a giant of cracked rock with a sun for a head", fought "with nine different spells".

**Check**
- The body must accept both animation libraries on one skeleton: "fitted to his skeleton" is the only statement of the fitting. No retarget tool, bone mapping, or fitting step is stated, and no failure (foot sliding, joint mismatch) is mentioned.
- The boss must read as one character, not as a mesh plus borrowed moves: no check for that is stated beyond the video itself, which was not frame-reviewed.

**Why**
A generated body plus library animations is the fastest route to a boss that moves: Meshy supplies the unique silhouette, Mixamo and Quaternius supply the motion vocabulary, and fitting is the one joint that has to hold. The audit records the joint as undescribed rather than inventing a fitting process for it.

### Phase 3: Source music and sounds from libraries

**Do**
1. "The music is from Suno and the sounds are from the Sonniss GDC bundles."

**Check**
- No check is stated for music or sounds beyond the author's playtest of feel (Phase 1). No track names, bundle versions, or licences are stated.

**Why**
Library audio keeps the one-person loop moving: the human's playtest time goes to the boss's feel, not to composing or recording, and the Sonniss bundles are a known free source for game sounds.

### The human method, distilled

1. **One change, one build, one playtest.** The model changes one thing; the human says what feels wrong; repeat.
2. **Headless checks prove it runs; playing proves it feels right.** The model cannot watch or hear, so feel is never delegated.
3. **Generated body, library moves, one fitted skeleton.** Meshy for the silhouette, Mixamo and Quaternius for the motion, fitting undescribed.
4. **Library audio.** Suno for music, Sonniss GDC bundles for sounds; playtest time stays on feel.

**Depth status:** PARTIAL. Full post text with the exact tool list and the exact loop description, plus the author's own limitation statement. No engine, no fitting process, no retarget settings, no build/test detail, and only 25 of 92 comments were retrieved (the author posted no process reply in the retrieved set). What would reach FULL: the fitting step (tool, bone mapping, fixes), the engine, and one headless-check example. New skill candidate: see skill_library artifacts below, with the fitting gap labelled as unverified.

## 5. "A simple single-file 3D pose composer to quickly export composition references for ComfyUI" (MayaProphecy)

Source: https://v.redd.it/yprv5eyzdl5i1 | r/comfyui post 1ycwoc3 (score 65, 3 comments, 2 retrieved) | Posted 2026-12-04 14:14 ET | Creator: MayaProphecy | Duration: not stated in the scan output

Tools used: a standalone single-file web app (no build step, no installation, runs locally in the browser), GitHub: https://github.com/domg73/poser (link in the post, not opened in this run). No framework, language, or library is stated. ComfyUI is the downstream consumer, not part of the tool.

This audit reconstructs the workflow from the author's full post text (917 characters) and the 2 retrieved comments. The video clip itself was not frame-reviewed; no workflow detail depends on the clip. The video's core method is: pose a stylized figure and camera in the browser, export a clean PNG at the exact resolution the generation needs, and reuse the scene from JSON instead of re-posing it.

### Phase 1: Pose stylized figures directly in the viewport

**Do**
1. "Add and pose one or more stylized 3D figures (standing, supine, or prone) directly in the viewport."
2. The author built it for himself first: "I just wanted a fast and lightweight way to set up basic poses and camera angles before generating images or videos in ComfyUI."

**Check**
- The pose must be settable without installation or a build step: single file, local browser, no install. No posing controls (joint list, IK, presets) are named beyond the three figure states.
- Multiple figures must be poseable in one scene: "one or more" is the stated capacity. No figure count limit is stated.

**Why**
A reference that takes longer to set up than the generation it guides is not worth making. A single file that opens in a browser removes every setup cost, and posing before generating keeps the composition decision in the artist's hands instead of in the model's latent space.

### Phase 2: Set camera, background, and floor

**Do**
1. "Adjust camera orbit, presets (Front/Top), background (dark, light, or transparent), and floor grid."

**Check**
- The camera must match the intended generation angle: orbit plus Front/Top presets. No focal length or orbit range is stated.
- The background must suit the downstream use: dark, light, or transparent. A transparent background is the one that lets the reference composite cleanly; no compositing step is described.

**Why**
Pose without camera is only half a composition: the angle decides what the model sees. Background and grid are the readability controls: dark/light for contrast against the figure, transparent for compositing, grid for grounding the figure in space.

### Phase 3: Export at generation resolution, save the scene as JSON

**Do**
1. "Export a clean PNG reference with custom aspect ratio and resolution (0.5 to 24 MP)."
2. "Save and load scenes as JSON, plus automatic localStorage saving."

**Check**
- The export must match the generation's aspect ratio and resolution: custom ratio, 0.5 to 24 MP range. No default resolution is stated.
- A scene must survive the session: JSON save/load plus automatic localStorage. No JSON schema is shown.

**Why**
A reference at the wrong aspect ratio silently re-crops the composition the artist just set. Exporting at the generation's own ratio and resolution keeps the reference honest, and JSON scenes plus autosave keep a good pose from being a one-off.

### Phase 4 (commenter alternative): Use posemy.art for control-map outputs

**Do**
1. A commenter (sitefall) names the tool he uses "all the time": posemy.art, "a website, outputs Canny, Depth, and OpenPose in any resolution, and has lots of other models and junk you can use (I basically just use cubes to block out walls or whatever). It has pre-made poses you can load onto each model."
2. The same commenter notes the free tier's limit: "after you load too many poses onto a model it won" (comment truncated at 800 characters in retrieval; the rest of the sentence was not retrieved, and no limit is claimed from it). A paid version "has different models".

**Check**
- The alternative must output the control maps ComfyUI conditioning actually consumes: Canny, Depth, OpenPose. The author's tool exports a clean PNG only; no control-map output is stated for it.
- Pre-made poses and blocking cubes are the alternative's speed features: load a pose, block the scene with cubes. No pose count is stated.

**Why**
A PNG reference guides the model by example; Canny/Depth/OpenPose guides it by structure. The two outputs answer different needs, and the commenter's alternative is the one to reach for when the generation must follow a pose exactly rather than approximately.

### The human method, distilled

1. **Pose before generating.** Composition is decided in the viewport, not re-rolled in the model.
2. **Single file, no install.** If it needs a build step, it will not get used for a quick reference.
3. **Export at the generation's own ratio and resolution.** 0.5 to 24 MP, custom aspect, or the reference re-crops the idea.
4. **Save the scene.** JSON plus autosave; a good pose is reusable.
5. **PNG for example, control maps for structure.** Posemy.art's Canny/Depth/OpenPose outputs are the alternative when exact pose following matters.

**Depth status:** PARTIAL. Full post text with the exact feature list and export range, plus the commenter's alternative with its outputs. No framework, no posing controls beyond the three states, no JSON schema, no default resolution, and only 2 of 3 reported comments were retrieved. What would reach FULL: the repo's README (posing controls, file format) and one exported reference at a stated resolution. New skill candidate: see skill_library artifacts below.

## 6. "HyperFlash in ComfyUI! 15 Seconds of AI Video in Just 30 Minutes with 6GB VRAM" (cgpixel23)

Source: https://v.redd.it/edbue4mn4i5i1 | r/comfyui post 1yck0rd (score 20, 5 comments, 5 retrieved) | Posted 2026-12-04 04:29 ET | Creator: cgpixel23 | Video tutorial: "ComfyUI Generate 15 Seconds of AI Video in 30 Minutes! HyperFlash + RelayVSR + DLSS5", https://youtu.be/CHH1zxaAsa0 (768 s, CG Pixel, 291 caption segments)

Tools used: ComfyUI; HyperFlow H3 Flash INT8 model (ComfyUI-HyperFlow-Flash, Video-Rebirth); PI H3 4-Step Adapter (Lakonik/pi-H3, `pi_h3_4step_adapter`); ComfyUI-HyperFlow-INT8 nodes (BennyDaBall930); RelayVSR (bbaudio-2025); DLSS5 (RH-RunningHub ComfyUI-RH-DLSS5); attention optimization nodes (model attention backend, MiniMax sampling, sparse attention); GGUF encoder; INT8 video decoder; MiniMax H3 context window (native in the latest ComfyUI update, per the author). Hardware: laptop HP Victus, RTX 3060 with 6 GB VRAM, 16 GB RAM (author's comment reply). Workflow file free on Google Drive; Civitai article 40553. The workflow file itself was not opened in this run.

This audit reconstructs the workflow from the author's full post text (2,424 characters), all 5 retrieved comments, and the tutorial's 291 caption segments plus its description, read firsthand. ASR artifacts are flagged where they affect a name: the transcript's "BH3 Laura" is the H3 LoRA, "PH3" is PI-H3, "TLSS five" is DLSS5, and "minicmax" is MiniMax; the transcript's "sole attention" is left as stated in the captions and is not claimed as a node name. The video's core method is: fewer steps, a context window that binds segments together, low-VRAM encoders, and enhancement after generation, so a 15-second clip is reachable on a 6 GB card.

### Phase 1: Bind segments with the MiniMax H3 context window

**Do**
1. Use the MiniMax H3 context window node, which "can adapt your video generation using context windows and it allows you to bind frames in order to generate long format video" (captions). The author says it was "implemented natively with the latest ComfyUI update".
2. Set context length from the target duration: "we have the context links, which is our video duration parameters". For 15 seconds, the overlap "is going to blend the 39 frames of the previous segment in order to get more consistent results".
3. Set the fuse method to `pyramid`: "it starts from the top then goes down to the base... It will start by holding to the previous frames then once it goes to the base it will allow the model to get more freedom."
4. Enable free noise as the prompt requires: "this free noise allows you to remove the unnoisy effect that can happen when you have motion blur or fast movement... this parameter can be activated according to your prompt."
5. Leave `condition to windows` off: "we don't necessarily need to use it because the context window will do that without the need of this parameter."

**Check**
- Segments must blend, not jump: 39 frames of the previous segment blended into the next is the stated overlap for a 15-second target. No blend-quality measurement is given.
- The pyramid fuse must hold early frames and free later ones: top holds previous frames, base gives the model freedom. No fuse-method comparison is shown in the retrieved captions beyond the author's statement.
- Free noise is conditional on the prompt: motion blur or fast movement is the stated trigger. No example prompt with it on is quoted.

**Why**
Long video fails at the joins: each segment re-rolls its own continuity, and drift compounds. A context window that binds frames across segments, with an overlap that blends 39 frames and a fuse that holds the past before freeing the future, moves the consistency problem from post-hoc fixing to generation-time binding.

### Phase 2: Generate in 4 steps with HyperFlow Flash INT8 + PI H3 LoRA

**Do**
1. Load the HyperFlow Flash INT8 model ("I included both version" in the workflow: reference-to-video and first/last-frame models; "selecting the right model then enabling this group"). First/last-frame mode uses one image; reference-to-video mode uses three images ("two characters then an image as a background").
2. Combine it with the PI H3 4-step LoRA: "I found out that the steps are the key parameters for long video generation. So, using less steps will allow you to generate the same results more faster." The LoRA "can work good at six steps", and the author uses it at 4.
3. Add attention nodes: "model attention back end, the model sampling minimax and the sparse attention", which "decrease the generation time while keeping the same quality as possible". The author says he uses the attention method that gives "the best results in term of consistency" (the caption wording for the method name is unclear; no node name is claimed from it).
4. Use the GGUF encoder and the INT8 video decoder "because I have only 6 GB of VRAM... it allows me to run the workflow more easily... I am using the INT version of the model which has lesser weight."

**Check**
- Step count is the lever: 6 steps without LoRA took "around 45 minutes"; 4 steps with the LoRA and an image input took "only 13 minutes" (captions). The post headline claims 30 minutes for 15 seconds; the tutorial's own timings do not reproduce 30 minutes, and the audit reports both figures rather than reconciling them. A commenter asks whether the 30 minutes includes the upscale; no author answer is in the retrieved comments.
- Image input must improve the result: "including the image on that video generation will give you really better results", and the 4-step + image run was "even faster compared to text to video directly with six steps" (captions). No side-by-side metric is given beyond the author's judgement of the two shown results ("the choreography is well represented" at 6 steps, but "the quality doesn't look so much impressive").
- The workflow must run on 6 GB: HP Victus RTX 3060 6 GB + 16 GB RAM is the stated hardware, with GGUF/INT8 as the enablers. No VRAM measurement is shown.

**Why**
Steps are the cost: every step is paid per frame, so cutting 6 steps to 4 is the largest single saving, and INT8 + GGUF is what makes the model fit the card at all. The LoRA is what makes 4 steps look like 6: it carries the quality the step cut would otherwise lose, and the image input carries the identity the text prompt cannot pin down.

### Phase 3: Generate at 0.3 MP, then enhance with RelayVSR and DLSS5

**Do**
1. Generate at "a low resolution of 0.3" megapixels, widescreen aspect ratio, with 10-second and 15-second length options switched by connecting the length node ("make sure to adapt your prompt to the either 10 or 15 seconds video generation").
2. After decoding, run DLSS5: "we are only upscaling with the low denoise steps. As you can see, it is set to one and the details are also set to one which are the main parameter for upscaling." Set "the upscaling mode to quality" and choose a style (default to cinematic).
3. Run RelayVSR for video enhancement and upscaling (post text; the captions name RelayVSR as part of the workflow but give no RelayVSR parameter in the retrieved segments). Final output: 2208x1248 (post text).

**Check**
- The upscale must add detail, not just pixels: DLSS5 denoise 1 + details 1 with quality upscaling is the stated setting. No before/after comparison figure is given.
- The final size must be 2208x1248 from a 0.3 MP start: the post states both ends. No intermediate resolution is stated.

**Why**
Generating at 0.3 MP is what makes 15 seconds affordable on 6 GB; enhancement is what makes 0.3 MP watchable. Splitting the job that way keeps the expensive diffusion step small and the cheap enhancement step large, instead of paying diffusion prices for final-resolution pixels.

### Phase 4: Prompt by segment, with an LLM adapting the author's template

**Do**
1. Describe the fight scene in a prompt alongside an input image (bypassable for text-to-video only). The author "asked ChatGPT to adapt this prompt for me", with separate versions for 15 seconds and 10 seconds: "character description, the action, and the style of the video at the beginning... sounds and the description of each segment. So here we have from zero to three seconds and from three to six and finally from six to 10."
2. Adapt the template with any other LLM (ChatGPT or Claude named) for a different example, including the reference images: "make sure to adapt your prompt here using any other LLM like ChatGPT or Claude in order to include the imported reference images."

**Check**
- Each segment must carry its own description: 0-3 s, 3-6 s, 6-10 s segments are the stated structure (the 10-second template; the 15-second template is mentioned but its segment breakdown is not quoted in the captions).
- The prompt must name the reference images when the three-image mode is used: adapting the prompt to "include the imported reference images" is the stated requirement.

**Why**
A long video is several shots with one continuity problem, and one undifferentiated prompt cannot carry shot-by-shot action. Segmenting the prompt by time, with character, action, and style up front and sound per segment, gives the context window something concrete to bind each segment to.

### The human method, distilled

1. **Steps are the cost.** 6 steps without LoRA: 45 minutes. 4 steps with LoRA and an image: 13 minutes. Cut steps, keep quality with the LoRA.
2. **Bind the joins at generation time.** Context window, 39-frame overlap, pyramid fuse: consistency is built in, not fixed after.
3. **Generate small, enhance after.** 0.3 MP out of diffusion, DLSS5 (denoise 1, details 1, quality) plus RelayVSR to 2208x1248.
4. **Fit the card.** GGUF encoder, INT8 decoder, INT8 model: the workflow runs on 6 GB VRAM because every weight is the small version.
5. **Prompt by segment.** Character, action, style up front; a description per time segment; an LLM adapts the template to new reference images.

**Depth status:** FULL. Full post text, all 5 comments, the tutorial's 291 caption segments and description, with exact node packs, model links, the 39-frame overlap, the pyramid fuse, DLSS5 settings, the 0.3 MP to 2208x1248 path, the 45/13-minute timings, and the exact hardware. The workflow file itself (Drive/Civitai) was not opened, so no node-by-node wiring beyond the captions is claimed, and the 30-minute headline figure is flagged as unreproduced by the tutorial's own timings. New skill candidate (variant of `minimax-h3-hyperflow-6gb`): see skill_library artifacts below. Same author as the 2026-11-25 HyperFlow 6GB workflow and the 2026-11-30 PI-H3 adapter rows; this run is the 4-step successor to both.

## 7. "I made a 90s-style top-down crime game that runs in the browser with three.js!" (Rudy_AA)

Source: https://v.redd.it/v17yakl4gm5i1 | r/threejs post 1yd1r2m (score 255, 25 comments, 25 retrieved) | Posted 2026-12-04 17:47 ET | Creator: Rudy_AA | Duration: not stated in the scan output

Tools used: three.js ("basically just doing the webgl plumbing"), a custom renderer, CC0 3D scanned models from the internet turned into Gaussian splats, CRT and pixel-style shading. No three.js version, no splat tool or converter, and no GPU model is stated. The game is Rainy Corner, free in the browser on desktop at frostpunchgames.itch.io (link in the post, not opened in this run), no mobile.

This audit reconstructs the workflow from the author's full post text (636 characters) and all 25 retrieved comments, including the author's detailed renderer replies. The video clip itself was not frame-reviewed; no workflow detail depends on the clip. The video's core method is: scan the world once into splats, reuse five block designs across the whole city, and stream a 9-block ring around the player at a fixed low resolution, so a browser game can carry millions of splats per block at 9 ms a frame.

### Phase 1: Turn CC0 scans into Gaussian splats, shade them CRT/pixel

**Do**
1. "I used CC0 3D scanned models from the internet and then I turned them into gaussian splats and added a CRT and pixel style shading".
2. The author does not name the look further: "I'm not sure if it has a name it's kind of a mix of pixel art and 3D."

**Check**
- The look must read as 90s top-down crime: Gaussian splats plus CRT/pixel shading is the stated combination. No converter, splat count per model, or shader code is stated.
- The source models must be CC0: the author states CC0 scans from the internet, with no source site named.

**Why**
Scanned models give the city real-world detail no hand modelling pass could afford at this scale, and splats let that detail render as soft volume rather than hard mesh. CRT/pixel shading is what makes the splats read as a period style instead of as a tech demo: the shading, not the geometry, sells the 90s.

### Phase 2: Build the city from 5 block designs, reused everywhere

**Do**
1. "The city is built from only about 5 different block designs reused across the map, and once one is loaded, every copy of it is ready instantly."
2. A commenter (Any-Session-737) states the consequence, which the author does not dispute: "Five designs instanced everywhere means the 9-block ring is mostly already in memory, so the streaming cost is more about placement than loading."

**Check**
- Reuse must not read as repetition: the same commenter asks whether reused blocks "ever read as repeats when you drive a long straight, or does the pixel shading hide it?" No author answer to that question is in the retrieved comments. No repetition check is stated by the author.
- Loading must be instant after the first copy: "every copy of it is ready instantly" is the stated behaviour.

**Why**
Five designs is a memory decision disguised as a design decision: the city can be large because the variety is placement, not assets. Streaming cost collapses to placement cost when every copy of a block is already in memory, which is what makes the 9-block ring (Phase 3) affordable.

### Phase 3: Stream a 9-block ring in the background, fade instead of pop

**Do**
1. "It loads ahead of you in the background, so you don't really feel it... if you somehow get ahead of the loading, the buildings fade in instead of popping. mostly smooth."
2. "Each city block is like 5-7M splats, but only the 9 blocks around you are loaded and off-screen chunks get culled, plus it renders at 480p, so it runs at around 9ms a frame on my machine."

**Check**
- Loading must stay ahead of the player: background loading is the mechanism, with fade-in as the fallback when the player outruns it. "Mostly smooth" is the author's own qualification.
- The ring must be the only loaded geometry: 9 blocks around the player, off-screen chunks culled. No culling method is stated beyond the author's word.
- The frame budget must hold: about 9 ms a frame at 480p on the author's machine (GPU unstated). No frame-time distribution or low-end figure is given.

**Why**
A city of 5-7M splats per block cannot all be resident, and cannot all be drawn. A 9-block ring bounds both memory and draw cost to the player's neighbourhood, background streaming hides the load, and a fade-in fallback turns the one visible failure (outrunning the stream) into a soft transition instead of a pop.

### Phase 4: Render opaque splats with no sorting, dithered fades

**Do**
1. "No sorting at all actually, the splats are opaque so the depth buffer handles it and fades are just dithered. renderer's custom, three.js is basically just doing the webgl plumbing."

**Check**
- Order must be correct without sorting: opaque splats plus the depth buffer is the stated mechanism. No sorting artifact or edge case is described.
- Fades must not need blending: dithered fades are the stated mechanism. No dither pattern or threshold is stated.

**Why**
Sorting millions of splats per frame is the cost that kills a splat renderer. Making the splats opaque hands ordering to the depth buffer, which the GPU already does for free, and dithering the fades keeps the no-blending property through the one transition that would otherwise need it.

### The human method, distilled

1. **Scans in, splats out.** CC0 scanned models become the city; no hand modelling at city scale.
2. **Five designs, placed everywhere.** Variety is placement, not assets; loading is instant after the first copy.
3. **Nine blocks, streamed ahead.** Only the neighbourhood is resident; the player never waits for a load.
4. **Fade, never pop.** If the player outruns the stream, buildings fade in; popping would break the CRT look instantly (commenter's phrasing, undisputed).
5. **Opaque splats, no sorting.** The depth buffer orders; dither fades. Three.js does the plumbing, the custom renderer does the work.

**Depth status:** PARTIAL. Full post text plus all 25 comments, with exact splat counts (5-7M per block), the 9-block ring, 480p, about 9 ms a frame, and the opaque/dithered rendering rules. No splat converter, no shader code, no GPU model, no repetition check, and the clip was not frame-reviewed. What would reach FULL: the scan-to-splat conversion step and the custom renderer's splat pipeline. New skill candidate: see skill_library artifacts below. Distinct from the 2026-09-27 3DGS-preview watchlist row: that row is splats as a fast preview before a mesh commit; this one is splats as the shipped renderer.

## 8. "New Video on how to add Thousands of trees into an OpenWorld game" (Prize_Ordinary_6213 / CodingQuests)

Source: https://v.redd.it/8t1fgmazdm5i1 | r/godot post 1yd1hsc (score 74, 1 comment, 1 retrieved) | Posted 2026-12-04 17:35 ET | Creator: Prize_Ordinary_6213 ("Omar from CodingQuests") | Video tutorial: "How Open World Games Fake Forests", https://www.youtube.com/watch?v=HCwiPzI1x5Q (652 s, Coding Quests, 334 caption segments)

Tools used: Godot 4 (version not stated in the captions or description beyond "Godot 4"). No addons, no shaders by name, and no tree model source is stated. Measured on an RTX 5080 (description). The description links a "3D Survival Crafting" campaign and the game's Steam page; neither was opened in this run.

This audit reconstructs the workflow from the author's full post text (1,016 characters), the one retrieved comment, and the tutorial's 334 caption segments plus its description, read firsthand. The video's core method is: never draw more tree than the player's eye can resolve at that distance, skip what the camera cannot see, and end the world in fog and a painted backdrop so the forest feels endless.

### Phase 1: Give each tree three representations and swap by distance (LOD)

**Do**
1. Start with one detailed tree model ("a 3D model made of a bunch of little triangles"), then "make a second version of this tree... remove a bunch of the triangles". Up close it "looks significantly worse"; moved further away, "it becomes a lot harder to actually tell them apart".
2. Use three versions: "When we're close, we will use this. When we're a little further away, we use this one. And when we're really far away, we use this one. Now this is called level of detail or LOD."
3. Colour-code the tiers in the demo to see the swap: "The green ones are our full models. The yellow ones are the simpler models and the red ones have barely any detail."
4. "Make that transition less noticeable by fading between the two versions."

**Check**
- The swap must be hard to notice at play distance: the author's check is walking toward the trees and watching them change ("You've probably seen this happen in a game before... suddenly an object in front of you just changes its shape"). Fading is the stated softening; no fade distance or duration is stated.
- The justification is pixel budget: "When this tree is close to us, it might take up hundreds of pixels across the screen... as it moves further away, the same tree takes fewer and fewer pixels. Eventually, a lot of the detail we've given it becomes too small to actually distinguish."

**Why**
Detail below pixel resolution is wasted work: the screen cannot show it, but the GPU still pays for it. LOD tiers pay for detail only where the eye can resolve it, and the painter's rule the author cites (Bob Ross tapping blobs for background trees, detail only in the foreground) is the same rule in another medium.

### Phase 2: Replace far trees with pictures (billboards, then impostors)

**Do**
1. Take "a 2D image of our tree and... put that picture on a completely flat rectangle" as a cardboard cutout. From a distance the cutout and the model "can look pretty similar"; moving sideways breaks the illusion.
2. Make the picture turn toward the player as the player moves ("similar to Doom"), so "we're always looking at the front of the picture".
3. Note the cross-plane variant: "Skyrim's traditional distance tree system uses two pictures crossed over each other", so something is visible from different sides.
4. Note the advanced variant, cited not built: "Fortnite, when it's running with Nanite disabled, uses a more advanced version... instead of taking one picture of an object, you can take pictures of it from a bunch of different angles. Epic actually described using 144 different views for most of its distant foliage assets... as the camera moves, the impostor can blend the closest views together."
5. For his own forest, "start with a simpler version of this technique" (the single billboard), with the rule: "The picture doesn't need to look good from everywhere. It just needs to look good as long as the game is using it... if we know that the tree starts looking obviously fake when we get too close, we can just switch it back to a 3D model before we reach that point."

**Check**
- The challenge at the video's start is the check: three trees, one a picture, "See if you can spot it before the reveal". The reveal and the fly-out at the end show what was really built.
- The top view is the known failure: a front picture "isn't what the top of the tree looks like", which is why the multi-view impostor exists. No top-view check is shown for the simple billboard.

**Why**
A far tree is a green blob at a few pixels; a picture of a tree is a green blob at zero triangles. The billboard is honest about what the eye can resolve, and the swap-back distance is the contract that keeps it honest: the picture is only ever used where it cannot be caught.

### Phase 3: Skip what the camera cannot see (frustum + occlusion culling)

**Do**
1. Skip trees behind the camera: "why would my computer need to draw the trees behind me?... Everything outside that view is still part of the world, but the main camera doesn't actually need to draw it... This is called frustum culling" (transcript ASR says "calling"; read as culling). "Godot already does this automatically for objects outside of the camera's views."
2. Skip trees hidden behind terrain: "these trees are technically in front of me, but there's a giant mountain in the way. So if the game has a way of determining that they're completely hidden, it may be able to skip drawing those as well. Now that is called occlusion culling."

**Check**
- The author's check is positional: standing in a forest looking one way, "I'm only looking in one direction", so the work behind the camera is pure waste. No culling measurement is given separately from the Phase 5 total.
- Occlusion culling is presented conditionally ("if the game has a way of determining..."), with no Godot occlusion setup shown in the captions.

**Why**
Culling is the other half of LOD: LOD reduces the cost of what is drawn, culling removes what need not be drawn at all. Where the player stands and looks decides the frame's cost, so skipping the unseen is the cheapest performance win in the whole stack.

### Phase 4: End the forest in fog and a painted backdrop

**Do**
1. "Use atmospheric fog to create a similar effect" to real distance haze: "The further away they are, the harder it becomes to make out their details... The air between us and the mountain changes the way they look."
2. "Behind that fog, I'm going to put something that isn't even a part of the playable landscape. It's just a picture of some mountains."

**Check**
- The forest edge must disappear: "Our forest will eventually end, and from up here we can pretty clearly see where it ends" is the failure the fog and backdrop fix. No fog density or backdrop resolution is stated.
- The final composition must read as one world: "detailed trees around us, simpler trees beyond those, pictures further away, and a backdrop at the very end... all of those things come together to make the world feel much bigger."

**Why**
A visible edge breaks the open-world illusion more cheaply than any pop. Fog is the honest version of distance haze, and a painted backdrop is the cheapest possible horizon: neither is part of the playable world, and neither needs to be, because the player never reaches the horizon.

### Phase 5: Measure the whole stack, and take the commenter's impostor upgrade

**Do**
1. Measure the finished forest against the naive version: "The forest has 19,034 trees: with every one a full model, about 17 million tree triangles are in view from the hilltop, and the finished version draws about 190,000 for the same view (measured in Godot 4 on an RTX 5080)." (description) That is roughly a 89x reduction in drawn triangles for the same view.
2. The one retrieved comment (aguycalledluke, +5) proposes the upgrade: "Don't use 2d impostors, use octahedral impostors for trees, if your VRAM target allows. They are far better when viewed from angles." No author reply is in the retrieved set.

**Check**
- Same view, same hilltop, two counts: about 17M versus about 190,000. No frame rate is stated in the description or captions for either version; the 60 fps figure in the captions is the general target ("if we want this game to run at 60 frames per second, the computer has roughly milliseconds to finish each frame" - the transcript's millisecond figure is garbled and no number is claimed from it).
- The octahedral impostor tip is VRAM-conditional: "if your VRAM target allows". No VRAM figure for either impostor kind is stated.

**Why**
A technique stack without a measurement is a story. The hilltop count is the proof that the four fakes compose: LOD, billboards, culling, and fog together cut the drawn triangles by about 89x for the same view, which is the number that justifies every shortcut in Phases 1-4.

### The human method, distilled

1. **Draw only what the eye can resolve.** Full model near, simpler model mid, picture far; fade the swaps.
2. **A picture is honest at picture distance.** Billboard, cross-plane, or 144-view impostor; swap back before it can be caught.
3. **Skip the unseen.** Frustum culling is automatic in Godot; occlusion culling is the mountain case.
4. **End the world in fog and paint.** The horizon is a picture behind haze, not geometry.
5. **Measure the same view both ways.** 19,034 trees, about 17M triangles naive, about 190,000 finished, RTX 5080.

**Depth status:** FULL. Full post text, the one comment, the tutorial's 334 caption segments and description, with the exact tree count, the measured triangle figures, the hardware, and the named techniques. No Godot scene setup, LOD distances, fade parameters, fog density, or impostor implementation is shown, and the 144-view figure is a cited Epic practice, not a built one. New skill candidate: see skill_library artifacts below.

## Have vs need: Aegis (primary)

Source: `references/aegis-pipeline-inventory.md` (audit 2026-09-26). HAVE only with the evidence cited there.

| Tool / stage | Found in | Status | Repo evidence | Recommendation |
|---|---|---|---|---|
| Multi-shot AI video editing, in-place latent range edits | Audit 1 (H3 Continuity Studio) | NEED | No timeline/range-edit stage in the foundry or intake inventories; Aegis video work is trailer-side only | Backlog: try the MIT node pack on one existing H3 clip; see Gap recommendations |
| GPU-posed MultiMesh crowd + fixed-slot promotion | Audit 2 (Last Flight) | NEED | No crowd stage in the foundry or sim inventories; zone sim is deterministic Rust, no MultiMesh crowd pattern | Backlog for Aetheria gameplay modules (currently stubs): adopt the swap pattern when crowds exist |
| Per-build texture budgets / build-size recipe | Audit 3 (Unity trim) | PARTIAL | Aegis has LOD generation and ORM packing, but no per-asset perf budgets (P1 gap) and no per-build texture budget | Adopt now as the shape for the prepared perf-budget artifact: the 512/256/1024/2048 pattern plus JSON-dump restore discipline |
| Engine import validation gate | Audit 3 (build-script rewrite/restore) | NEED | Verified absent: "no automated UE import validation" | Watch: the commenter's JSON + `finally` discipline is a restore pattern, not a gate; the prepared gate artifact still stands unlanded |
| Rigging / retarget stage | Audit 4 (Mixamo + Quaternius fit) | NEED | Verified absent: "no rigging / skinning / animation-retarget stage in the foundry" | Watch: fitting is undescribed; do not claim the gap is addressed |
| Meshy image-to-3D body generation | Audit 4 | PARTIAL | Foundry has TRELLIS-2 image-to-3D (`runtime/worker`, `gen_server`); Meshy is a different vendor, and Solarempire (not Aegis) is the repo whose pipeline takes Meshy GLBs | Watchlist: Meshy as a vendor alternative to TRELLIS-2 for character bodies only |
| AI-vendor generation/acceptance spec | Audits 4, 6 | NEED | Verified absent: "no AI-vendor generation/acceptance spec" | Watch: audit 4's playtest-only acceptance and audit 6's 45/13-minute timings are measurements, not specs |
| Mesh compression + virtual-texture output | Audits 7, 8 | NEED | Verified absent as a foundry output standard (P1 gap) | Skip: both audits route around meshes (splats, impostors) rather than compressing them |
| MCP-driven DCC loop | None | NEED | P2 gap, no new evidence | No change |
| LOD generation | Audit 8 (Godot LOD/impostors) | HAVE | `runtime/lods` exists in the foundry | Watchlist: the Godot-side LOD/impostor/culling stack is a runtime pattern, not a foundry change; the measured 89x figure is the useful anchor |
| Gaussian splat rendering | Audit 7 | NEED | No splat stage in the foundry; review flywheel has multi-view render QA, not splats | Skip for the foundry; watch for review/preview use only |

## Have vs need: 2d3d

Source: `references/2d3d-pipeline-inventory.md` (audit 2026-09-26 + roadmap). Godot 4.7.2, Mobile renderer.

| Tool / stage | Found in | Status | Repo evidence | Recommendation |
|---|---|---|---|---|
| MultiMesh GPU crowd + fixed-slot swap | Audit 2 | NEED | No crowd stage; golden-path bot and QA gates exist, but no MultiMesh crowd pattern | Adopt now (prototype): the 1,000/32/~22 m pattern is directly portable to a Godot 4.7.2 scene; measure frame time, which audit 2 never states |
| LOD + billboard/impostor + culling + fog/backdrop forest stack | Audit 8 | PARTIAL | LOD is not in the 2d3d HAVE list; the repo has projection painting, plate blending, and QA gates, but no stated LOD/impostor stage | Adopt now: the measured 17M-to-190k figure is the anchor; octahedral impostors (commenter tip) only if VRAM allows |
| Asset import validation gate | Audit 3 (restore discipline) | NEED | Verified absent (roadmap rec 9, P1); the prepared `qa/asset_validate.py` fix is staged, not landed | No change: audit 3's JSON + `finally` pattern is a build-script discipline, not the gate |
| Production conversion (retopo/UV/rig/LOD/compression) | Audit 4 (Meshy + fit) | NEED | Verified absent (roadmap rec 20) | Watch: audit 4's undescribed fitting is the closest real-world example of the missing stage's first half, and it shows the step goes undocumented |
| Written art bible | None | NEED | Verified absent (roadmap rec 2, P1) | No change |
| Pose-composer PNG references for ComfyUI | Audit 5 | PARTIAL | 2d3d HAS a reference-driven art pipeline (`pipeline/reference/recon_pipeline.py`, projection painting, AI image client with spend gate) | Watchlist: the single-file poser is a cheaper front door for pose references than the full recon pipeline; try it for one reference set before wiring it in |
| Single shared water shader | Audit 2 | NEED | No water shader stage in the inventory | Watchlist: one-shader-everywhere is a maintenance pattern, not a 2d3d need unless water work starts |
| Cutaway buildings for isometric camera | Audit 2 | NEED | 2d3d is a 2D-to-3D side-scroller with a rotating camera, not an isometric game; cutaways do not transfer directly | Skip |

## Have vs need: Desktop City

Source: `references/desktop-city-pipeline-inventory.md` (repo tree 2026-09-27 + PRD v1.5). Godot 4.7.2, deliberately independent of Aegis.

| Tool / stage | Found in | Status | Repo evidence | Recommendation |
|---|---|---|---|---|
| LOD + impostor + culling + fog/backdrop | Audit 8 | PARTIAL | Repo HAS LOD tests (`tools/test_*.gd`: LOD) and sprite-cost measurement, but no stated billboard/impostor or fog-backdrop stage | Adopt now: the forest stack's fade-LOD and painted-backdrop ideas transfer to the skyline-scale problem; the skyline-fill P1 gap itself is still unfilled (this is vegetation, not buildings) |
| Shader-driven skyline fill | None | NEED | Verified absent (P1, run1 watchlist) | No change |
| MultiMesh crowd pattern | Audit 2 | NEED | No crowd stage; residents/vehicles are simulated in GDScript with layout/procgen tests | Watchlist: residents are the Desktop City crowd; the fixed-slot swap is worth a prototype only if resident counts grow |
| Per-build texture budgets | Audit 3 | PARTIAL | Repo HAS a sprite contract and decoded-memory bounds (`data/asset_standards.json`, `tools/asset_standards.py`, PRD 17.2) | Watchlist: the whitelist-by-screen-coverage rule (2048 for what fills the screen) is a usable refinement of the existing sprite contract |
| Gaussian-splat city renderer | Audit 7 | NEED | No splat stage; the Blender sprite path is the proportion-faithful route and TRELLIS was retired for buildings | Skip: splats contradict the repo's sprite-fidelity decision |
| AI-vendor acceptance spec per asset type | None | NEED | Verified absent (PRD 17.1 requires execution + visual review + human approval, but no written spec) | No change |

## Have vs need: Solarempire

Source: `references/solarempire-pipeline-inventory.md` (repo tree + `tools/asset-pipeline` README + `art/AGENTS.md`, 2026-09-27). Godot client does not exist yet; pipeline is engine-neutral.

| Tool / stage | Found in | Status | Repo evidence | Recommendation |
|---|---|---|---|---|
| Meshy GLB + concept PNG pipeline | Audit 4 | HAVE | Pipeline takes Meshy-generated GLB + concept PNG in (`audit` -> `prepare` -> `segment` -> `retopo` -> `match_camera` -> `texture` -> `finish` -> `compare`); rigging stage present (`stages/rig.py`) | Watch: audit 4's fitting is undescribed, so it adds no rigging detail to the existing rig stage |
| Godot import validation gate + re-measured export budgets | Audits 3, 8 | NEED | Verified absent (P1): no Godot project exists, budgets are oracle budgets, ADR 0003 requires re-measuring | Watch: audit 8's Godot 4 measurement (190k tris, RTX 5080) is a data point, not a re-measured export budget for this pipeline |
| AI-vendor acceptance spec for Meshy inputs | Audits 4, 6 | NEED | Verified absent beyond the concept-PNG-as-authority convention | Watch: audit 6's segment-prompt structure is a prompting pattern, not an acceptance spec |
| LOD generation | Audit 8 | HAVE | Pipeline outputs LOD0-LOD3 GLBs + HLOD proxy per asset | No change: audit 8's runtime LOD swapping is a client pattern for a client that does not exist yet |
| Per-asset audit + optimization reports | Audits 3, 8 | HAVE | Pipeline already emits audit + optimization reports with measured figures (e.g. Aurelia: 3,104,038 tris to 299,998-tri LOD0) | No change: audit 8's 17M-to-190k scene figure is coarser than the pipeline's existing per-asset reports |

## Watchlist trending

The trend script's token-overlap matching sprayed "seen again 2026-12-05" across every MiniMax H3, Godot, and Blender row (the same failure as 2026-12-04). That output was discarded: the watchlist was restored from the pre-run backup, and only the genuine reappearances below were annotated by hand. No false annotation remains in the watchlist from this run.

- RelayVSR (first seen 2026-11-11, status WATCH; seen again 2026-12-05): GENUINE. Same author (cgpixel23) reuses RelayVSR in audit 6, now paired with HyperFlow Flash INT8 + PI H3 4-step LoRA; 13 minutes at 4 steps with image input per captions, vs the 30-minute headline in the post.
- MiniMax H3 HyperFlow 6GB workflow (first seen 2026-11-25, status WATCH; seen again 2026-12-05): GENUINE evolution, same author. Audit 6 swaps the 6-step HyperFlow run for HyperFlow Flash INT8 + PI H3 4-step LoRA; 45 minutes at 6 steps vs 13 minutes at 4 steps with image input, per captions.
- PI-H3 LoRA adapter for MiniMax H3 (first seen 2026-11-30, status WATCH; seen again 2026-12-05): GENUINE. Audit 6 uses the PI H3 4-step adapter (Lakonik/pi-H3) with HyperFlow Flash INT8.
- Quaternius Universal Base Characters + Universal Animation Library (first seen 2026-11-28, status WATCH; seen again 2026-12-05): GENUINE. Audit 4 fits Quaternius animations to the Meshy body skeleton alongside Mixamo animations; the fitting process is not described.
- Meshy AI 6 (first seen 2026-11-15, status WATCH; seen again 2026-12-05): GENUINE model family. Audit 4's body is Meshy image-to-3D; the version is not stated, so this is not a confirmed Meshy AI 6 use.
- Godot GDExtension deterministic flow-field crowd sim (first seen 2026-12-03, status WATCH; seen again 2026-12-05, pattern-level only): Audit 2's Last Flight crowd uses a flow field plus a single MultiMesh with GPU posing and a 32-slot real-zombie pool, a distinct implementation from the 200k GDExtension sim.
- AI video generation, MiniMax H3 (first seen 2026-09-27, status WATCH; seen again 2026-12-05, ecosystem signal only): Audits 1 and 6 both build on MiniMax H3 (H3 Continuity Studio v2.2 and HyperFlash), distinct workflows from this row.
- NOT a reappearance: Qwen Image 2.1 is named only as a wrappable option in audit 1's `still_image` subgraph, not demonstrated; the Qwen rows were not annotated. Mixamo has no standalone watchlist row; the Mixamo fitting workflow is a new row below.

New watchlist rows added this run (8): H3 Continuity Studio v2.2; Godot MultiMesh GPU-posed crowd + fixed-slot swap (Last Flight); Unity Addressables demo-trim + per-build texture budget recipe; Mixamo animations fitted to a Meshy body skeleton; single-file 3D pose composer for ComfyUI (poser); HyperFlash ComfyUI long-video workflow; Gaussian-splat city renderer (Rainy Corner); Godot forest faking stack (LOD + billboard/impostors + culling + fog/backdrop, CodingQuests).

## Gap recommendations

1. **Adopt the HyperFlash 4-step recipe as the documented H3 long-form baseline (Aegis video work).** It replaces the 6-step HyperFlow variant skill with a measured successor: same author, same 6 GB card, 45 minutes down to 13 minutes with the PI H3 4-step LoRA and an image input, plus the context-window binding (39-frame overlap, pyramid fuse) that the 6-step workflow never described. What it replaces: the `minimax-h3-hyperflow-6gb` skill as the recommended path. Next step: run the free Drive workflow once on 6 GB-class hardware and verify the 13-minute timing and the 30-minute headline discrepancy before recommending it further.
2. **Prototype the Last Flight crowd swap and the CodingQuests forest stack together in 2d3d (2d3d).** Both are Godot 4 patterns with hard numbers (1,000 bodies / 32 slots / ~22 m; 19,034 trees / 17M to 190k tris) and both address the same underlying need: drawing more than the frame can afford by swapping representation by distance. What they replace: full-model-everywhere rendering. Next step: one prototype scene with the MultiMesh crowd and one with the LOD/impostor forest, each measured for frame time, which neither audit states.
3. **Use the Unity trim recipe as the shape for the prepared per-asset perf-budget artifact (Aegis).** The staged cuts (exclude by reachability, then 512/256/1024 with a 2048 screen-coverage whitelist) plus the JSON-dump + `finally` restore discipline are the first concrete per-build budget pattern this scout has seen with exact numbers. What it unblocks: turning the prepared `perf-budgets.md` artifact from proposed numbers into a build-time enforcement pattern. Next step: write the budget table from the 512/256/1024/2048 pattern and the whitelist rule, and land it alongside the prepared artifact when the repo tokens are reminted.
4. **Backlog H3 Continuity Studio in-place edits for multi-shot H3 work (Aegis video work).** The 17-frame latent-grid range edit with pinned ends is the first mechanism seen that fixes one bad range without re-rolling the clip or drifting the locked frames. What it replaces: chaining shots off the last frame, which a commenter confirms stacks drift "fast, faces especially". Next step: try the MIT node pack on one existing H3 clip and check the locked frames and the head-turn case the commenter asked about and got no answer to.
5. **Watch, do not adopt, the Rainy Corner splat renderer (all repos).** It is the strongest splat-as-shipped-renderer evidence this scout has seen (5-7M splats per block, 9-block ring, about 9 ms at 480p, no sorting), and it contradicts Desktop City's sprite-fidelity decision and Aegis's mesh-based foundry. Next step: none, unless a review/preview use appears; keep it on the watchlist as the reference implementation if splats ever enter a pipeline.

## Explicit non-goals

Tools and posts found but correctly skipped, with one-line reasons. The ragdoll post is listed first because it was the cap casualty, with its method preserved.

- Ragdolls without a skeleton (r/godot, eldidou_, 1ycq7a6, 12 comments): Blockbench models with no skeleton, "no rigid-body engine, no joints with motors, so it's just particles, springs and a lot of tweaking". Skipped under the 8-audit cap in favour of the FULL-depth trees tutorial; P1 negative evidence (a second rigging workaround in two runs, after Dec 4's cloth-hooks audit), no parameters stated, no skill.
- Organic roguelike maps (r/proceduralgeneration, gamejake14, 1ybw55c): ellipse-combined rooms, minimum spanning tree + extra loops, role assignment by distance/connections, semantic tile data, weighted-pool content per biome. Real workflow, ranked below the cap; no tool names or parameters, no skill.
- Paper-craft world map (r/godot, timkrief, 1ycv0ng, score 782): window light with fake godrays, dust, bounce light, curve system, cardboard/paper shaders, all hand-drawn. Highest score in the window, but the author answered no shader question in the 25 retrieved comments, so no extractable workflow; no skill.
- Procedural planet, C++ engine (r/proceduralgeneration, Guillaume917, 1ycqk59, 85 comments): empty post text, 60 fps on an RTX 5060 Ti and 1,000 km planets stated only in one author comment, the rest of the thread a flame war about AI use. No workflow; no skill.
- O'Neill cylinder racing (r/vibecoding, ActionLittle4176, 1ycuvq9): three.js, Opus 5.5, GPT Gen 2, Tripo3D, nine months. Tool names only, no method; no skill.
- Blood-booger creature (r/blender, IndiProphacy, 1yddc7q): "All made in blender, even the compositing". No method; no skill.
- Douglas Malakian character animation (r/blender, bustabustarastaman, 1yd5mce): a year of casual Blender, months of character-animation practice. No method; no skill.
- Minimax anime LoRA training (r/comfyui, Neither-General7061, 1ybw1q9): custom LoRA, "40% there", errors and bad frames remaining. No recipe; no skill.
- 10-year-old alien landscape generator (r/proceduralgeneration, Azarro, 1ycaiox): midpoint displacement tribute to No Man's Sky. Nostalgia post, no current workflow; no skill.
- 3D Garden free three.js models (r/threejs, 3DGardenapp, 1ybx0d2) and 4,000+ free three.js models (r/threejs, 1lnku1x9n8m5i1): model libraries, not workflows; no skill.
- Face tracking, Hatsune Miku, fox, hats, gunhed lasers, face-morphing maths, mug-through-iMac, Loona WIP, physics compartmentalization, turrets, FOV-Maker, animation test, WMP-skin hardware device, town driving clip, golf holes, and the remaining showcase posts: no extractable tooling workflow in post text or comments; scanned, not audited.
- YouTube channel videos scanned only: Realistic Clouds, candy canes, 3D pie chart, Animated 3D Bar Chart, Batch Renamer, ChatGPT ComfyUI frontend, cloth pinning, MiniMax H3 Image guide, Urbanify city generator review, Baidu unlimited-SVG guide, glitch render, impossible-operation, Blender Needs Our Help, Kaizen personal video, and the custom ComfyUI-nodes video. Title/description/score only; no workflow claimed from a snippet, except the two linked tutorials audited above (audits 6 and 8).

## skill_library artifacts

Depth-calibration gate applied: the exemplar `~/workspace/user/files/cinematic-cavern-workflow-guide.md` was re-read at run start (338 lines, Do/Check/Why per phase, exact tools/parameters/quoted principles). Each skill below was checked against the compression test (could another agent execute from the skill alone?) and carries its depth status and its unverified gaps labelled, not smoothed over. Dedup was checked against the full skills list before writing: no existing skill covers H3 Continuity Studio, the Unity Addressables trim, the single-file pose composer, the Rainy Corner splat renderer, or the CodingQuests forest stack; the Last Flight crowd, HyperFlash, and Hyperion skills are variants of existing skills, named as such.

Staged in `~/workspace/video-tooling-scout-public/` (8 skills):

- `skills/ai-video/h3-continuity-studio-v22-inplace-edits/SKILL.md` (NEW): in-place latent-grid range edits, non-destructive timeline, 3-level prompt assist, still_image subgraph, multi-lane overlaps. PARTIAL.
- `skills/engine-runtime/godot-multimesh-gpu-crowd-fixed-slot-swap/SKILL.md` (NEW, variant of `godot-gdextension-flow-field-crowd-sim`): 1,000-body MultiMesh crowd, GPU posing, ~22 m promotion into a 32-slot fixed pool, shared water shader, cutaway buildings. PARTIAL.
- `skills/engine-runtime/unity-addressables-demo-trim-texture-budget/SKILL.md` (NEW): four staged cuts 3.9 GB to 896 MB, Addressables exclusion groups, 512/256/1024/2048 texture sizes, 2048 whitelist, build-script restore with JSON dump + `finally` + menu-item recovery. PARTIAL.
- `skills/characters/meshy-mixamo-quaternius-boss-pipeline/SKILL.md` (NEW, variant of the Claude Fable headless-loop skills): Meshy body, Mixamo + Quaternius fitting (fitting step labelled unverified), Suno/Sonniss audio, one-change-one-build playtest loop. PARTIAL.
- `skills/ai-video/comfyui-pose-composer-single-file/SKILL.md` (NEW): single-file pose composer, camera presets, 0.5-24 MP PNG export, JSON scenes, posemy.art control-map alternative. PARTIAL.
- `skills/ai-video/minimax-h3-hyperflash-4step-relayvsr-dlss5/SKILL.md` (NEW, variant of `minimax-h3-hyperflow-6gb`): context window (39-frame overlap, pyramid fuse), HyperFlow Flash INT8 + PI H3 4-step LoRA, GGUF/INT8 low-VRAM path, DLSS5 + RelayVSR to 2208x1248, 45/13-minute timings with the 30-minute headline discrepancy flagged. FULL (captions + post + comments; workflow file not opened).
- `skills/engine-runtime/threejs-gaussian-splat-city-renderer/SKILL.md` (NEW): CC0 scans to splats, 5 reused block designs, 9-block streaming ring, fade-in fallback, opaque splats with depth buffer and dithered fades, 5-7M splats/block, 480p, ~9 ms. PARTIAL.
- `skills/engine-runtime/godot-forest-faking-lod-impostors-culling/SKILL.md` (NEW): LOD tiers, billboard/cross-plane/144-view impostors, frustum + occlusion culling, fog + painted backdrop, measured 19,034 trees and 17M-to-190k triangles, octahedral-impostor commenter tip. FULL (captions + post + comment; no scene setup shown).

Also staged: the full daily report at `docs/scout-reports/have-vs-need-2026-12-05.md`, the synced watchlist rows in the repo mirror's `video-tooling-scout/references/tooling-watchlist.md`, and the new skill rows in the grouped table in `skills/README.md` plus the updated skill/category counts in the root README. Publishing route: automatic via `~/workspace/skills/video-tooling-scout/bin/push_skill_library.py` under the standing pre-approval (Ehsan 2026-10-17); push, ref verification, and the `daily-skill-library-push` cron check are recorded in the run result, not in this report.
