# Video tooling scout: have vs need, 2026-12-04

Depth mode: `pre-approved`, max 2 media downloads per run (Ehsan 2026-09-27). No live browser used anywhere in this run. Reddit via Arctic Shift API; YouTube via yt-dlp metadata only except for the one pre-approved download described below. No Whisper model download was attempted (sandbox rule). No posts, comments, or votes anywhere in this run.

This run covers the last 2 days, which overlaps 2026-12-03. Three of the highest-ranked Reddit posts in this window were already deeply analyzed on 2026-12-03 (the Houdini 682-object sculpture, 1yb49oh, audit 4; the OpenFOAM capsule re-entry, 1yaz5vc, audit 5; the planet quadtree floating-point post, 1yb4zwo, audit 8) and are not re-audited here. Two further high-ranked posts (the Mage Escape playtest post, 1yc0mih, and the Miny Sweeper trailer, 1ybu7xt) carry no extractable workflow in their post text or comments and were scanned, not audited, so the 8 audits below are the highest-ranked posts with tooling signal that had not already been audited. The skipped posts are listed under Explicit non-goals. Per the goal workspace rules, this report is kept as internal bookkeeping in the goal hidden_files directory, not as a document in the goal files directory; the published copy is in the skill_library repo under `docs/scout-reports/`.

## Gap alerts

No P1 gap was filled today. Read every alert below as evidence toward a gap, or as an adjacent pattern, not as a close. Every gap in `references/p1-gaps.md` stands.

1. **P1, adjacent evidence only, AI-vendor generation/acceptance spec (Aegis).** Audit 4 is the closest thing to an acceptance test this run has ever seen, and it is still not a spec: one clip, one edited frame, four named rounds (character swap, outfit swap, add an object, background swap), a winner named per round, and failure modes named per round (Ripple drops the hat after the hair flip; Viggle ignores the new background entirely; Viggle subtly retouches the face on the outfit round). The Qwen frame-edit step is repeatable (25 steps, fixed seed) and the video step has stated caps (1 MP, 8 to 9 seconds). What is missing is everything a spec needs: no written "what good means" per asset type, no thresholds, and the verdict ("Ripple for edits, Viggle for character swaps") sits oddly against the character-swap round itself being a tie. Use it as the comparison-protocol shape for the prepared acceptance-spec artifact, not as the spec. The gap stands.
2. **P1, adjacent evidence only, per-asset performance budgets (Aegis).** Audit 2 states a shadow cost model and a three-tier LOD architecture, but no asset budget: no tri counts, no texel density, no draw calls, no frame time, and the one performance overlay visible in the video's final frame is unreadable at frame resolution, so no number is claimed from it. The only hardware named is an RTX 5080 in a comment reply, with the author adding "I have some optimization to do". Those are system-level claims for one renderer, not per-asset budgets. The gap stands.
3. **P1, adjacent evidence only, mesh-refinement stage with deviation metrics (Aegis).** Audit 8 names a Remesh node placed before final fine-noise detailing, layer-driven splitting, and weathering that wears a softer layer back to a ledge. No flatten, no sharpen, no deviation metric, and no UV-preservation statement appears anywhere in the post or the 25 retrieved comments. The two commenter questions that would have settled the nearest points (are details mesh or normal; is there geometry edge detection for wear) went to an author reply that was removed, so they are unanswered in the retrieved evidence. The gap stands.
4. **P1, negative evidence, rigging / skinning / animation-retarget (Aegis).** Audit 5 is a rigging workaround, stated as one: the author chose "a cloth simulation with hooks instead of dealing with tentacle rigs". No rig, no retarget, no auto-rig tool is named in any audit this run. Audit 3's VFX are "multiple meshes and animations" customized through one tool script, with no rigging stage named. The workaround is evidence that creators route around the missing stage; it does not fill it. The gap stands.
5. **P2, no new evidence, MCP-driven DCC loop (Aegis).** No MCP, agent-driven DCC, or agentic iteration loop appears in any of the 8 audits. Audit 2 discloses heavy AI assistance in writing code ("I'm the architect, I know what I need and I know the tech behind it. But I wouldn't be able to write the code this performant in this life time"), which is AI-assisted authoring, not an MCP-driven DCC loop, and is not claimed as one. The gap stands, unchanged.

No match this run for: automated engine import validation gate, mesh compression plus virtual-texture output standard, written art bible, shader-driven skyline fill, Godot import validation gate plus re-measured export budgets, or asset import validation gate (2d3d). Audit 3's single tool script in the inspector is a customization contract for one VFX pack, not an import validation gate (no naming, dimensions, pivots, manifest, or provenance check is stated). Audit 1's ebru tradition is a look source, not a written art bible. Audit 2's forest LOD tiers are vegetation rendering, not a skyline fill.

## Depth-escalation usage

- Downloads attempted: 1 (the pre-approved allowance was 2). Downloads succeeded: 1. Downloads blocked/skipped: 0. No download was retried. No approval card or `pending_user_confirmation` was hit. The second allowance slot was unused: every other audit's tooling signal sits in full post text, comments, or captions, and no second video needed a download to reach its stated depth.
- The one download was the forest video (audit 2, YouTube `crkwVmo4DgE`, 243 s): it has no caption tracks, so captions could not supply text, and the post text alone could not say what the video shows. The 14.7 MB file downloaded cleanly with `yt_download.py --quality high`, and 12 frames were extracted with `yt_frames.py` and reviewed firsthand. The frames confirm a showcase flythrough only: close forest, aerial forest, a planet-limb view, and a mountain vista with a performance overlay too small to read. No code, editor UI, or parameter is visible in any sampled frame, and no frame number is claimed from the overlay. No transcription was attempted: the sandbox cannot complete a Whisper model download, and no spoken content is needed for the audit as stated.
- Audit 4 needed no download: the linked tutorial (YouTube `OKJXMzKOWU0`, 347 s) has auto-captions (150 segments, retrieved via `yt_extract.py`) plus a full description carrying the node packs, caps, error notes, and round verdicts. The audit quotes both, and flags the one ASR artifact it relies on (the transcript's "Ziggle"/"Quan"/"Quinn" are Viggle and Qwen Image 2.1 per the description).
- Native Reddit clips (audits 1, 3, 5, 6, 7, 8) were not downloaded or frame-reviewed; their tooling signal is in the full post text and comments, and no workflow detail in this report depends on a clip. Full post text was retrieved via the Arctic Shift API for all 10 candidate posts (not the 300-character scan snippets), and comments were retrieved with `fetch_comments.py` for all 8 audited posts: 7, 8, 1, 13, 17, 4, 21, and 25 comments respectively, all from Arctic Shift. Two retrieval notes: audit 8's post reports 36 comments and 25 were retrieved, and two commenter questions in audit 8 went to a removed author reply, so no claim depends on the missing comments; audit 4's Arctic selftext copy came through with its "How it works" and "Why I like it" sections empty, so no claim depends on them either, the tutorial description and captions carry that audit.
- YouTube scan recovery: the first `scan_youtube.py` run failed all 11 channels with SSL CERTIFICATE_VERIFY_FAILED from the sandbox egress proxy (rotated Hatch egress CA; current fingerprint 86:ED:F2:DE:A3:B7:D0:05:50:88:39:82:D9:70:8E:C3:20:CF:D1:B5:2C:4D:4F:12:E4:F5:6E:F0:C9:70:2C:AC, superseding the 2026-12-03 fingerprint 54:53:91:04:...). The current CA from `/usr/local/share/ca-certificates/hatch-egress-ca.crt` was appended to both venv certifi bundles (video-summarizer and local-video-summarizer), the saved CA copy refreshed, and the scan re-run once per the skill: 15 videos found, 0 warnings. YouTube was not reported as down.

## Videos scanned

- Reddit: 47 video posts, 23 subreddits, last 2 days, minimum score 20 (Arctic Shift API). One warning: r/photogrammetry returned HTTP 429, so posts from that sub may be undercounted in this window. Ranked by tooling relevance x engagement.
- YouTube: 11 configured channels, 14-day window, minimum duration 240 s (after CA recovery). 15 videos found, 0 warnings. Highest scores: Realistic Clouds 12 (already deeply analyzed on 2026-12-02 as audit 8), candy canes 10, 3D pie chart 10, Animated 3D Bar Chart 9 (new today, 2026-12-04), Batch Renamer 9, ChatGPT ComfyUI frontend 8, cloth pinning 8, MiniMax H3 Image guide 7.
- Deeply analyzed: 8 (audits 1-8 below). Audit order follows the Reddit relevance ranking, skipping the 3 posts already audited on 2026-12-03 and the 2 showcase posts with no extractable workflow. Scanned but not deeply analyzed: 39 Reddit posts plus 15 YouTube videos; see Explicit non-goals. The YouTube videos were scanned only (title, channel, description snippet, score) and no workflow is claimed from a snippet alone, except audit 2 and audit 4, where the linked YouTube videos are the audit sources and are cited as such.
- Comment and post-text evidence: full post text retrieved via Arctic Shift for all 8 audited posts. Comments retrieved with `fetch_comments.py` for all 8, counts above, all from Arctic Shift (three posts needed a retry after an intermittent Arctic 422; the retries succeeded and the final counts are the retrieved counts).

## 1. "finally shipped my first game: every run turns into a marbled painting (Godot 4.7.2)" (cubithon_mamaG)

Source: https://v.redd.it/h27yuudcle5i1 | r/godot post 1yc4fn4 (score 66, 7 comments, 7 retrieved) | Posted 2026-12-03 15:24 ET | Creator: cubithon_mamaG | Duration: not stated in the scan output

Tools used: Godot 4.7.2, GDScript, Mobile renderer. The marbling runs in one shader pass ping-ponging between two SubViewports. No shader code, texture resolution, or frame figure is stated. The game is free on iOS (App Store link in a comment, not opened in this run).

This audit reconstructs the workflow from the author's full post text and all 7 retrieved comments, most of them the author's own answers. The video clip itself was not frame-reviewed; no workflow detail depends on the clip. The video's core method is: treat the whole paint surface as one texture that every game action warps, then print the finished texture at the end of the run.

### Phase 1: Build the game on the ebru premise

**Do**
1. Base the game on ebru, the traditional Turkish art of floating paint on water, dragging it with combs and needles, then laying paper on top to print it. The author: "I'm from Turkey and always thought it would make a cool game."
2. Cast the player as "the last drop of paint left in an old master's tray". Ink blots attack; the color that kills a blot splashes into the water.
3. Run each run to about 10 minutes: "by the end of a 10 min run the water is a total mess of swirls and flowers, and then the master's ghost hands show up and print it on paper."

**Check**
- Every run must end with a painting, win or lose: "every run you basically make your own painting, win or lose."
- The painting must be worth keeping: each painting "gets hung up in the masters workshop", and each paper "has a note from the old master on the back. read them in order and you slowly get his story".

**Why**
The painting is the run's artifact, not a screenshot: the game state and the artwork are the same object, so a lost run still produces something the player keeps. The workshop gallery and the notes turn that artifact into progression and story without a separate reward system.

### Phase 2: Warp one paint texture in a single shader pass

**Do**
1. Keep the marbling "all on the GPU". The author: "every drop/comb/swirl warps the whole paint texture in one shader pass, ping-ponging between two SubViewports."
2. Make the drop, the blots, the cat, and the ghost hands as "code-generated meshes shaped in shaders". No mesh assets are named.
3. Let every combat action write into the same texture: a kill splashes its color into the water, so the swirls and flowers at the end of a run are the run's combat history.

**Check**
- The warp must read as paint on water, not as a screen effect: drops, combs, and swirls all act on the same whole texture, so a comb sweep visibly drags paint laid down earlier in the run.
- The shader pass must carry the whole surface every time: one pass, two SubViewports, ping-ponging. No per-object paint state is described.

**Why**
One texture, one pass, ping-ponged: the previous frame's paint is the next frame's input, so history accumulates for free and every action stays in the same visual language. Splitting the paint across objects or passes would break the one-surface illusion that ebru depends on.

### Phase 3: Express combat as nine paint weapons

**Do**
1. Give every color its own weapon. The author: "every color is its own weapon. theres 9 total: 3 base ones (red = needles, blue = a ring that slows blots, thats why some turn blue in the vid, yellow = big comb sweep), 3 mixes (red+yellow = orange tulip petals, red+blue = purple whirlpool, blue+yellow = green vine trail) and 3 rare ones (foam bubbles, chain sparks, spinning roses)."
2. Let a maxed-out weapon evolve: "max one out with the right tool and it evolves into a 'master work' version too".
3. Do not tie damage to complementary colors. A commenter suggested complementary colors doing bonus damage; the author answers that colors are weapons, not a damage-type system, and calls the suggestion "a cool idea" without adopting it.

**Check**
- Each weapon must read as its paint action in the texture: needles, a slowing ring, a comb sweep, petals, a whirlpool, a vine trail. The blue ring is the check the author names: blots caught in it turn blue in the video.
- The mix colors must be earned combinations, not palette swaps: red+yellow makes orange tulip petals, not orange needles.

**Why**
Color is both the weapon and the paint: mixing colors to get a new weapon is the same act as mixing paint to get a new color, so the combat system teaches the art premise instead of sitting beside it.

### The human method, distilled

1. **One surface, one pass.** The whole game writes into one paint texture, warped in one shader pass between two SubViewports.
2. **The run is the painting.** Combat history is paint history; the end-of-run print is the score screen.
3. **Color is the kit.** Nine weapons, three base colors, three mixes, three rare; mixing is how you get new tools.
4. **Keep the artifact.** Gallery plus notes on the back of each paper; the story is read in run order.

**Depth status:** PARTIAL. Full post text plus all 7 comments, with exact engine version, renderer, weapon list, and run length. No shader code, no texture resolution, no frame figures, and the clip was not frame-reviewed. What would reach FULL: the warp shader itself, the SubViewport setup, and the code-generated mesh construction. New skill candidate: see skill_library artifacts below.

## 2. "Massive forests on my planet." (parrin)

Source: https://www.reddit.com/r/proceduralgeneration/comments/1ybw98m/massive_forests_on_my_planet/ (score 31, 8 comments, 8 retrieved) | Posted 2026-12-03 10:03 ET | Creator: parrin | Video: "Vegetation", https://www.youtube.com/watch?v=crkwVmo4DgE (243 s, uploader panz0r, no caption tracks)

Tools used: custom engine, d3d12 rendering backend, written in Odin. Nanite-like meshlet streaming up close, LODed voxel representations of individual trees, then voxel representations of large tree chunks built in sections on the GPU and cached. Shadows: VSM for far shadows, CSM up close. No engine version, voxel resolution, tri count, or frame figure is stated. The project is not open source.

This audit reconstructs the architecture from the author's full post text, the video description (which matches the post text), all 8 retrieved comments, one downloaded video, and 12 frames reviewed firsthand. The video's core method is: render the expensive representation only where the camera is, voxelize everything else, and split the shadow problem in two so animated trees do not pay the far-shadow cost.

### Phase 1: Render forests in three distance tiers

**Do**
1. Up close, use "a nanite-like approach for rendering high poly meshesh up close" (author's spelling). The description version: "Streamed meshlets up close".
2. At middle distance, use "lodded voxel representations of individual trees".
3. At far distance, fall "back on voxel representation of large chunks of trees, which are built in sections on the GPU and cached".

**Check**
- Frames reviewed firsthand confirm the tiers exist as views, not as code: frame_000 shows dense close canopy, frame_002 shows an aerial forest plain to the horizon, frame_006 shows the whole planet limb from space. No frame shows a tier boundary, a pop, or a voxel structure, and no boundary distance is stated.
- The author's own check is speed: "Got it to run remarkebly fast." No frame rate, resolution, or scene size is stated anywhere in the post, description, or comments, and the performance overlay in the final frame (frame_011) is unreadable at frame resolution, so no number is claimed from it.

**Why**
Each tier pays only for what its distance needs: full meshlets where the eye can see detail, per-tree voxels where shape matters more than leaves, chunk voxels where the forest is texture. Building the chunk voxels in GPU sections and caching them moves the voxelization cost out of the frame.

### Phase 2: Split shadows into far VSM and close CSM

**Do**
1. Use VSM for far shadows and CSM up close. The author: "I'm using a combination of VSM for far-shadows and CSM up close to deal with animated trees." The description matches: "Combination of VSM for far shadows and CSM for close animated shadows."
2. Add "lots of nifty occulsion culling, shadow lodding and other stuff" (author's spelling). No culling method, shadow-map resolution, or cascade count is stated.

**Check**
- The stated hard problem was shadows at scale: "The biggest challange have been getting shadows performant as I wanted to have high resolution shadows that worked on massive scales."
- The check is the frame rate holding: "it's finally not tanking the frame rate too much." No before/after figure is stated. Frame_004 (dusk forest, low sun) shows long shadows through trees with no visible shadow acne or peter-panning at frame resolution, but that is a visual note, not a measurement.

**Why**
Far shadows and close shadows are different problems: far shadows need coverage over massive scales, close shadows need to follow animated trees. One shadow technique for both either smears the close trees or costs the whole map; splitting them lets each technique do only its half.

### Phase 3: Write it AI-assisted, as the architect

**Do**
1. Write the engine in Odin with a d3d12 backend, as a pet project. The author: "It's my little pet project, d3d12 rendering backend, written using Odin."
2. Direct the AI code generation as the architect. The author: "This project is heavily AI assisted of course, unlike everyone else I won't even attempt to hide it. I'm the architect, I know what I need and I know the tech behind it. But I wouldn't be able to write the code this performant in this life time."
3. Keep it closed for now. Asked whether it is open source, the author answers: "Currently not. It's a fine mess of mostly AI generated code even if it started out as something original. At some point I might clean it up and put it up for everyone if anyone would be interested".

**Check**
- The author's experience is the stated authority for the architecture: "I am a game developer and have been for over 25 years. But achieving something like this manually in this short time I would say is near impossible."
- The hardware check is a comment reply: asked "What's your GPU?", the author answers "This is running on a 5080. So yeah.. I have some optimization to do". The 5080 is the only hardware named anywhere in the evidence, and the author frames it as a caveat, not a benchmark.
- The pride check is stated openly and is not a technical claim: "I really don't know how to feel about it. It's very satisfying to see the end product, but I also can't really feel any pride over it."

**Why**
The author's stated division of labor is architecture by the human, implementation speed by the model: the human knows what the renderer must do and what the tech behind it is, the model writes the performant code faster than the human could. The closed-source state follows from that division: the code is a fine mess, and cleanup is the price of publishing it.

### The human method, distilled

1. **Three tiers, one forest.** Meshlets close, per-tree voxels mid, chunk voxels far, GPU-built and cached.
2. **Split the shadow problem.** VSM far, CSM close, because animated trees and massive scales are not the same problem.
3. **Architect, don't hide.** State the AI assistance, state the hardware caveat, keep the code closed until it is cleaned up.
4. **"Remarkably fast" is not a number.** No FPS, tri count, or voxel resolution is stated; treat the speed claim as the author's report, not a measurement.

**Depth status:** PARTIAL. Full post text, video description, all 8 comments, one downloaded video, and 12 frames reviewed firsthand. No code, no voxel resolution, no tier distances, no shadow-map sizes, and no readable performance figure. What would reach FULL: the tier thresholds, the voxel build parameters, the shadow-map configuration, and a measured frame table on stated hardware. New skill candidate: see skill_library artifacts below (design reference, not a build procedure, in the Chlorophyll skill's shape).

## 3. "Made some runic 3D pixel-art VFX" (binbun3)

Source: https://v.redd.it/1m7cu0dxuc5i1 | r/godot post 1ybvqxt (score 25, 1 comment, 1 retrieved) | Posted 2026-12-03 09:41 ET | Creator: binbun3 | Duration: not stated in the scan output

Tools used: Godot (engine version not stated; the post is in r/godot and the pack is a Godot VFX pack). A 3x3 grid rule, a noise texture layer, and one tool script in the inspector. No shader code, node names, or parameter values are stated. The shaders and scripts are free on itch.io (link in the post, not opened in this run). No AI was used.

This audit reconstructs the workflow from the author's full post text and the single retrieved comment, which is about a bundle image's font, not technique. The video clip itself was not frame-reviewed; no workflow detail depends on the clip. The video's core method is: build every rune from one grid rule, texture every rune with the same noise layer, and expose all customization through one inspector script.

### Phase 1: Draw floating runes from a 3x3 grid

**Do**
1. Base each floating rune or ring on a 3x3 grid "where each corner is connected by a line either diagonally or in an L shape, with a seperate dot in the side" (author's wording, including the spelling).
2. Vary the rune by varying which corners connect, and how: diagonal or L-shaped.
3. Layer "a noise texture on top to give it texture". No noise type, scale, or texture is named.

**Check**
- The rune must read as a rune, not as a scribble: the grid constrains every line to corner-to-corner connections, so variation stays inside a readable alphabet.
- The noise layer must texture without breaking the line: it sits on top of the grid shape, not in place of it.

**Why**
A grid rule is a generator: a small set of connection choices produces a large family of runes that still look like they belong to one writing system. Freehand runes would drift; grid runes stay consistent across the whole pack.

### Phase 2: Make the ground star runes from the same layering

**Do**
1. Build "the star runes on the ground" as fully customizable, "also with the noise texture layering thing" (author's wording).
2. Reuse the same noise layering for ground and floating effects, so the pack reads as one material family.

**Check**
- A ground rune must stay customizable after placement: the author states it is "fully customizable", but no customized property is named, so no specific check is claimed beyond that statement.
- Ground and floating runes must match: same noise layering on both is the stated unifier.

**Why**
One layering rule for every effect in the pack means a new rune costs a grid choice, not a new material. The pack's value is the family, not any single effect.

### Phase 3: Customize everything through one tool script

**Do**
1. Put all customization in one place: "because all the effects consist of multiple meshes and animations I've made it so you can customize the effects fully through one tool script in the inspector!"
2. Ship the shaders and scripts free, with no AI in the work: "No AI was used for these and all the shaders/scripts are free."

**Check**
- The check is the author's design constraint: multiple meshes plus multiple animations per effect would otherwise mean editing many places; one tool script means one place. No property list is stated, so no per-property check is claimed.
- The single retrieved comment does not test the script: it reports confusion because bundle 2's image looks like "bundle 8" in the font used, and calls the assets "the best value on itch". No technique follows from it.

**Why**
A VFX pack lives or dies on how fast a buyer can make it theirs: one inspector script turns a multi-mesh, multi-animation effect into one customization surface. The grid rule makes the effects, the tool script makes them usable.

### The human method, distilled

1. **One grid, many runes.** 3x3 corners, diagonal or L connections, one separate side dot.
2. **One noise layer, every effect.** The same layering textures floating runes and ground stars alike.
3. **One script, all customization.** Multiple meshes and animations behind a single inspector surface.

**Depth status:** PARTIAL. Full post text plus the single comment. No engine version, no shader or script text, no noise parameters, and the clip was not frame-reviewed. What would reach FULL: the tool script's properties, the noise texture and its settings, and the mesh/animation construction. New skill candidate: see skill_library artifacts below.

## 4. "Edit one frame, change the whole video: Qwen Image 2.1 + MiniMax H3 Ripple + Viggle Remake in one ComfyUI workflow" (EzkaProductions)

Source: https://v.redd.it/41wtg78whc5i1 | r/comfyui post 1ybtw7x (score 83 at scan, 13 comments, 13 retrieved) | Posted 2026-12-03 08:19 ET | Creator: EzkaProductions | Tutorial: "Ripple vs Viggle: Which AI Video Editor Wins? (ComfyUI, Free Workflow)", https://www.youtube.com/watch?v=OKJXMzKOWU0 (347 s, uploader AmberNova Studio, auto-captions, 150 segments)

Tools used: ComfyUI; Qwen Image 2.1 (local image editor); MiniMax H3 with two editors, H3 Ripple (ComfyUI-WepeNerd) and Viggle Remake (ComfyUI-Viggle-Remake); node packs KJNodes and rgthree. Models: MiniMax H3, H3 Ripple, Viggle Remake, Qwen Image 2.1 (Hugging Face links in the video description). Free workflow plus installation guide on Gumroad (link in the description, not opened in this run). The Reddit author and the tutorial uploader are different names; no claim is made that they are the same person. The Reddit post presents the workflow and links the tutorial; the tutorial is the workflow's source.

This audit reconstructs the workflow from the tutorial description and its full auto-caption transcript, plus all 13 retrieved Reddit comments. The Arctic copy of the Reddit post text came through with its "How it works" and "Why I like it" sections empty, so no claim depends on them. The video's core method is: edit one frame well, check it before spending any video time, then let the video editor propagate that one edit, and compare two editors on the same frame so the comparison is fair.

### Phase 1: Pick the frame in the timeline node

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

### Phase 2: Edit the frame with Qwen Image 2.1, and check it before any video runs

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

### Phase 3: Propagate the edit with Ripple or Viggle, and compare both on the same frame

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

### Phase 4: Install from the free workflow, and mind the two stated errors

**Do**
1. Get the free workflow and installation guide from the Gumroad link in the video description. The description states the guide "explains step by step how to install the custom nodes (ComfyUI-WepeNerd, ComfyUI-Viggle-Remake, KJNodes, rgthree) and where to put every model".
2. If nodes show red labeled "comfyui-workflow-encrypt", ignore the label: "that label is wrong. Install the node packs listed on Gumroad and restart."
3. If the error "only first/last keyframe anchors are supported" appears, "disable the minimax-h3-extend node pack".
4. Check the license before commercial use: "MiniMax H3 models are subject to the MiniMax H3 Community License. Check its terms before commercial use."

**Check**
- The comment thread adds three unverified cost reports, labeled as commenter reports, not measurements: one commenter on a 5070 Ti with 16 GB reports "well over 13 minutes" for 5 seconds; another reports Ripple video-to-video "extremely slow" at 1080p input and output and asks for a full-HD route without lowering quality; a third asks how long a clip can run "before the edit starts to fade" and whether longer clips are split and re-anchored per segment. No author answer to any of the three appears in the 13 retrieved comments. No cost or drift claim in this audit depends on them.
- The install check is the restart: red nodes after installing the listed packs and restarting are a wrong label, not a missing pack.

**Why**
A free workflow that cannot be installed is not free: the error notes are part of the workflow, not footnotes to it. The keyframe-anchors error names its own fix (disable the conflicting pack), and the license note is the commercial-use gate.

### The human method, distilled

1. **One frame, checked first.** Edit the anchor frame, approve it with the video switch off, then spend video time.
2. **Fixed seed, repeatable edit.** Qwen at 25 steps, fixed seed; change the prompt or the seed, re-run, compare.
3. **Same frame, both editors.** Four rounds, one clip, one edited frame; name the winner and the failure per round.
4. **Ripple for edits, Viggle for character swaps.** The author's verdict, with the character-swap tie noted beside it.
5. **Caps are the workflow.** 1 MP, 8 to 9 seconds, 90 frames minimum for Viggle; 0.25 MP and 5 seconds on low VRAM.

**Depth status:** FULL. Tutorial description plus all 150 auto-caption segments, plus all 13 Reddit comments. Exact node packs, steps, seed discipline, caps, error fixes, round results, and quoted verdicts. What is not stated: the Qwen sampler or guidance values beyond 25 steps, the Ripple/Viggle step counts, and any measured render time. New skill candidate: see skill_library artifacts below (variant, distinct from the existing Viggle motion-transfer and MiniMax H3 chain-director skills: a head-to-head bake-off workflow, not a single-editor pipeline).

## 5. "Little VFX shot I made" (IndiProphacy)

Source: https://v.redd.it/4kas0g772c5i1 | r/vfx post 1ybs6ap (score 185, 17 comments, 17 retrieved) | Posted 2026-12-03 06:51 ET | Creator: IndiProphacy | Duration: not stated in the scan output

Tools used: Blender. A cloth simulation with hooks for the animation; a basic mesh with a PNG for tracking-marker cleanup. No tracking software, cloth settings, or hook configuration is stated. This is the author's first time cleaning up tracking markers.

This audit reconstructs the workflow from the author's full post text (two sentences) and all 17 retrieved comments. The video clip itself was not frame-reviewed; no workflow detail depends on the clip. The video's core method is: avoid building a tentacle rig by letting a cloth sim do the movement, and hide the tracking markers with a mesh and a PNG instead of painting them out.

### Phase 1: Animate the blob with cloth and hooks, not a tentacle rig

**Do**
1. Make the blob creature in Blender. The author: "was Hella fun to make this blob creature in blender."
2. Animate it with "a cloth simulation with hooks instead of dealing with tentacle rigs". No cloth type, stiffness, damping, hook count, or hook placement is stated.

**Check**
- The check is the author's stated ease: "For the animation, it was pretty easy". No motion test, parameter, or comparison shot is stated.
- A commenter confirms the choice reads as sound: "oh interesting. Cloth simulation with hooks sounds like a good solution". That is a commenter's judgment, not a measurement.

**Why**
A blob that oozes and flops is a cloth problem wearing a creature costume: hooks give the animator handles to pull the sim where the performance needs it, without the rigging, weighting, and tentacle-control work a bone rig would demand. The author states the trade as avoidance, not as a claim that cloth is better than rigging in general.

### Phase 2: Clean the tracking markers with a mesh and a PNG

**Do**
1. Clean up the tracking markers, for the first time: "This is my first time cleaning up tracking markers :)".
2. Hide the markers with geometry and an image: "The hand is real, I just did a basic mesh with a PNG to hide the tracking dots :))". No tracking software, marker count, mesh construction, or PNG content is stated. Asked what was done for the palm model, the author gives this answer and nothing more.

**Check**
- The track must read as sharp: a commenter reports "Materials looks good and track is really sharp." That is the only tracking-quality evidence in the thread.
- The grounding check fails openly in the comments: several commenters ask for a soft drop shadow on the palm and darker, redder ambient occlusion under the creature to tie it into the hand, calling the contact "too flat". No author fix is stated in the retrieved comments.

**Why**
Hiding markers with a mesh and a PNG is a coverage fix, not a paint fix: the dots are covered where the creature sits, and the hand underneath stays real footage. The missing contact shadow is the cost the commenters name: coverage hides the markers, but only shadow and occlusion sell the weight.

### The human method, distilled

1. **Simulate the flop, don't rig it.** Cloth plus hooks for a blob; tentacle rigs avoided, not beaten.
2. **Cover the markers.** Basic mesh plus PNG over the tracking dots; the hand stays real.
3. **Name the grounding gap.** The thread's own verdict is that the creature needs a soft shadow and darker occlusion to sit on the hand.

**Depth status:** DEPTH-LIMITED. Full post text plus all 17 comments, but the post text is two sentences and no parameter, setting, or software name beyond Blender is stated. What would reach FULL: the cloth settings, hook layout, tracking software and cleanup steps, and the marker-hiding mesh and PNG construction. Report only, no skill: padding this into a skill would invent the workflow the author did not share.

## 6. "[OC] A packed cream hopper of metal marbles spilling onto a black U-shaped track" (kamanwilliam)

Source: https://v.redd.it/fqb1jc96b95i1 | r/Simulated post 1ybie68 (score 65, 4 comments, 4 retrieved) | Posted 2026-12-02 21:37 ET | Creator: kamanwilliam | Full version: https://www.youtube.com/watch?v=8rRtOsyPlfo (333 s, captions are music only)

Tools used: Blender, rigid body physics. No solver settings, marble count, bake settings, or renderer is stated. A commenter asks "what renderer did you use? the metal texture is spot on"; no answer appears in the 4 retrieved comments.

This audit reconstructs the workflow from the author's full post text (one descriptive paragraph plus a link) and all 4 retrieved comments. The video clips themselves were not frame-reviewed; no workflow detail depends on them. The video's core method is: pack one hopper, release the marbles, and let rigid body physics run the machine.

### Phase 1: Build the machine as a release path

**Do**
1. Build a cream hopper "packed with metal marbles" that "releases onto a black U-shaped track, then onto a cream disc and through a peg cage toward an orange-and-black wavy track and a pair of black spinner discs". The description is the author's, in full; no dimensions, counts, or materials beyond the colors are stated.
2. Run it as rigid body physics: "Rigid body physics." That is the whole simulation statement.

**Check**
- The check is iteration: "Been iterating this marble machine in Blender". No iteration count, failure, or fix is stated.
- The metal look is the thread's only quality report: the renderer question praises the metal texture and goes unanswered, so no renderer or material claim is made.

**Why**
A marble machine is a physics demo that reads as a machine: the hopper, track, disc, peg cage, and spinners are a release path, and rigid bodies supply the motion. The design work is the path; the sim work is letting the marbles take it.

### The human method, distilled

1. **One release, one path.** Hopper, U-track, disc, peg cage, wavy track, spinner discs.
2. **Let the sim run it.** Rigid body physics, iterated, with no settings shared.

**Depth status:** DEPTH-LIMITED. Full post text plus all 4 comments, but the technique statement is two words and the full-version video's captions are music only. What would reach FULL: the rigid body settings, marble count and collision shapes, bake settings, and the renderer and metal material. Report only, no skill.

## 7. "CD Shader EEVEE" (PrinceSupra2jz)

Source: https://v.redd.it/3kkp7me3og5i1 | r/blender post 1ycdrvm (score 877, 21 comments, 21 retrieved) | Posted 2026-12-03 22:25 ET | Creator: PrinceSupra2jz | Duration: not stated in the scan output

Tools used: Blender EEVEE. A CD shader, major update unreleased at post time. No shader nodes, parameters, textures, or lighting setup are stated. ACES-CG is named by the author in a comment reply about color handling. The shader is a paid product on Superhive (link in a comment, not opened in this run); existing customers receive the update free.

This audit reconstructs what can be known from the author's full post text (one sentence) and all 21 retrieved comments. The video clip itself was not frame-reviewed; no workflow detail depends on the clip. The video's core method, as far as the evidence goes, is: research a real disc until the shader reads as real in EEVEE, with no raytracing.

### Phase 1: Announce the EEVEE update

**Do**
1. Post the showcase with one sentence: "Releasing a major update to my CD shader soon, More accurate and works in EEVEE (No Raytracing)".
2. Keep the update unreleased while doing final tweaks: "keep in mind this update hasn't been released yet doing some final tweaks. But all existing customers will receive it for free." The product link is given in the same comment: Superhive, "Realistic CD Shader".

**Check**
- The check is the thread's reaction: commenters call it clean and real, one says "I thought the disc looked weird but then I remembered the GameCube used minidiscs", and another praises the transparency and the rainbow effect. Those are viewer reports, not measurements, and the disc in the video is a GameCube mini-disc by the commenters' identification, not the author's statement.
- The accuracy claim is the author's: "More accurate" than the previous version. No previous version, reference, or measurement is stated.

**Why**
EEVEE with no raytracing is the constraint that makes the shader interesting: a CD's rainbow is a view-dependent interference effect, and doing it without raytracing means faking the optics in the shader rather than tracing them. The evidence does not say how, so no mechanism is claimed.

### Phase 2: Finish from research and the thread's notes

**Do**
1. Research beyond web browsing. The author, thanked for noticing detail: "Thank you for noticing, weeks of research has been done and not just web browsing. Releasing more details soon."
2. Add the final touch the thread asked for. A commenter asks for "light scratches and fingerprint smudges"; the author replies in the thread, "That's the final touch I'm adding before final release, stay tuned."
3. Answer the color question with ACES-CG: the author replies "ACES-CG Does that!" in the thread. The question it answers is not preserved in the retrieved comment order, so no specific claim about what ACES-CG does in this shader is made beyond the author's own words.
4. Note the remaining nit without conceding it: a commenter says the inner parts of the disc "should have a bit of depth to the rings in the plastic" and suggests "that's more of a bumpmap or something, and absolutely separate from this shader overall". No author fix is stated.

**Check**
- The release check is the author's own: final tweaks, then release, with "more details soon". No release date is stated.
- The research check is time, not evidence: "weeks of research" is stated, the research itself is not shared.

**Why**
A product shader's announcement post is a promise, not a workflow: the research and the final touch are stated as done or in progress, the details are promised later. Treating the announcement as a workflow would invent the shader.

### The human method, distilled

1. **EEVEE, no raytracing.** The constraint is stated; the mechanism is not.
2. **Research, then details.** Weeks of research claimed, details promised soon, release after final tweaks.
3. **Thread as punch list.** Scratches and smudges are the final touch; inner-ring depth is noted and left separate.

**Depth status:** DEPTH-LIMITED. Full post text plus all 21 comments, but the post text is one sentence and no shader construction is shared. What would reach FULL: the shader node setup, the interference approach, the lighting and color-management setup, and the promised details. Report only, no skill.

## 8. "I made a tool for creating procedural rocks. What do you think?" (Renderville)

Source: https://v.redd.it/andq4ri2bb5i1 | r/proceduralgeneration post 1ybponv (score 257, 36 comments reported, 25 retrieved) | Posted 2026-12-03 04:20 ET | Creator: Renderville | Duration: not stated in the scan output

Tools used: Massyf, the author's procedural rock tool (free early-access version for Windows, download at massyf.com, link in a comment, not opened in this run). Nodes named: a Remesh node, with an Open Bottom toggle; layering nodes that share rock-layer definitions; fine-noise detailing after the Remesh node. No other node names and no parameter values are stated. The post itself has no body text; all technique is in the author's comments.

This audit reconstructs the workflow from all 25 retrieved comments, most of them the author's answers. The video clip itself was not frame-reviewed; no workflow detail depends on the clip. The video's core method is: define the rock's geology as layers first, then let the same layer definitions drive shape, splitting, and weathering, so a cliff reads its own history.

### Phase 1: Define the rock as layers, then shape it with nodes

**Do**
1. Shape the cliff with nodes, and define how the rock is layered. The author: "You can shape the cliff with nodes, but you can also define how the rock is layered. Several nodes use those same layers."
2. Give a cliff a softer layer between two harder ones as the working example: "For example, you can give a cliff a softer layer between two harder ones."
3. Let the layers drive the breaks: "The rock is more likely to split along that boundary, and the softer layer can weather back and leave a ledge." The author repeats the same example in a second comment: "the rock is more likely to split along the edge of a softer layer, and weathering can wear that layer back until the harder rock above it sticks out as a ledge."

**Check**
- The check is geological readability: "You can look at a cliff and read some of its history from the shape alone." The author states this as the point of the tool: "That geologist example gets at what I find interesting too."
- The SpeedTree comparison is the commenters' framing, endorsed by the author: "I like the 'SpeedTree for rocks' comparison." No rock-type coverage claim is made: "Covering every rock type and all the ways it can wear down would be a huge project, but that's exactly the kind of detail I like working on."

**Why**
Layers are the single source of truth: shape, split, and weathering all read the same definitions, so a ledge is not painted on, it is what a soft layer between hard layers does. A rock tool that only shapes silhouettes cannot produce that reading; a tool that starts from geology can.

### Phase 2: Remesh before detailing, and close the base when the slope demands it

**Do**
1. Place the Remesh node before the final detailing: "It is placed before the final detailing with fine noise to close the mesh" (from the author's answer on open bottoms, quoted in full in the Check below).
2. Turn off Open Bottom for a steep slope: "For a steep slope, you can turn off 'Open Bottom' in the Remesh node". That gives the rock "a flat base, so even if the downhill side sticks out, you won't see inside."
3. Sink the rock into the slope as far as needed: "The base doesn't automatically follow the terrain or another mesh, but you can sink the rock into the slope as far as you need."

**Check**
- The question that prompted this phase, from a commenter: "are these closed all round so you can sink them into the terrain, or can the base conform to a terrain or another mesh? We've had hollow asset pack rocks where you could look right inside on a steep slope."
- The author's full answer: "Yes, you can leave the bottom open or close it. For a steep slope, you can turn off 'Open Bottom' in the Remesh node (It is placed before the final detailing with fine noise to close the mesh). That gives the rock a flat base, so even if the downhill side sticks out, you won't see inside. The base doesn't automatically follow the terrain or another mesh, but you can sink the rock into the slope as far as you need."
- The limit is stated plainly: no terrain conforming. Sinking is the workaround, and it is the author's, not an inference.

**Why**
Order matters: remesh before fine-noise detailing, so the detailing works on a closed, even mesh instead of fighting the raw shape. And a flat base is a contract with the terrain: the rock will not show its hollow inside, but it will not hug the ground either, so placement is the user's job.

### Phase 3: Ship the early-access build, and leave the open questions open

**Do**
1. Release the free early-access version for Windows: "Yep! The free early access version is already out for Windows. You can download it here." Asked whether the author plans to release it, that is the answer; no price, license, or other platform is stated.
2. Leave two commenter questions unanswered in the retrieved evidence. A commenter asks: "1. are the details mesh or normal 2. do you have geometry edge detection for wear", then reports "i saw your response idk why mod removed your comment" and re-asks. The removed reply is not in the retrieved comments, so no answer to either question is claimed in this audit.
3. Note the other plug without following it: a commenter links their own smaller-scale rock tool (studiograylake.com/rocklab, not opened). No comparison is claimed.

**Check**
- The release check is the download link itself, stated by the author. Whether the build runs, and what it contains beyond the nodes named here, is not verified in this run.
- The unanswered questions are the depth limit of this audit, stated rather than filled: mesh-vs-normal detailing and edge detection for wear are unknown from the retrieved evidence.

**Why**
An early-access tool post is a working demo plus a conversation: the geology-layer idea and the Remesh order are shared, the two hardest implementation questions are asked and, in the retrieved evidence, unanswered. Claiming answers would invent the tool's internals.

### The human method, distilled

1. **Geology first.** Layers defined once, used by shape, split, and weathering nodes alike.
2. **Remesh, then detail.** Remesh node before fine-noise detailing; Open Bottom off for a flat base on steep slopes.
3. **Sink, don't conform.** The base does not follow terrain; sink the rock into the slope.
4. **Say what is unanswered.** Mesh-vs-normal and edge detection were asked; the author's reply was removed, and no answer is claimed.

**Depth status:** PARTIAL. All 25 retrieved comments, with named nodes, the layer example, the Remesh order, and the base behavior. No other node names, no parameter values, 11 of 36 comments unretrieved, and the clip was not frame-reviewed. What would reach FULL: the full node list with parameters, the mesh-vs-normal and edge-detection answers, and the early-access build itself. New skill candidate: see skill_library artifacts below.

## Have vs need: Aegis (primary)

| Tool/stage | Found in (video) | Status | Repo evidence | Recommendation |
|---|---|---|---|---|
| LOD generation (meshlet/voxel tiers, GPU-built chunk cache) | Audit 2, forest tiers | PARTIAL | Inventory: `runtime/lods` LOD generation exists for assets; no terrain/forest voxel tiering, no GPU section cache | Watchlist: design reference only; closed source, no numbers, RTX 5080 caveat. Do not adopt until code or measurements appear |
| Shadow split VSM far + CSM close, shadow LODing | Audit 2 | NEED | No shadow technique in the foundry inventory; UE packaging stage (`ue/`) states no shadow split | Watchlist: the split-shadow idea is the transferable part, not the implementation |
| Per-asset performance budgets | Audits 1, 2 (absent) | NEED | Inventory NEED: no tri/texel/draw-call budgets; prepared fix artifact unlanded | Backlog: use audit 4's round-reporting shape (see Gap recommendations) to require hardware plus conditions on every budget entry |
| Rigging / skinning / animation retarget | Audit 5 (avoided) | NEED | Inventory NEED: no rigging stage in trellis-pipe; prepared Tripo P2.0 fix unlanded | Adopt now (land prepared fix): audit 5 is field evidence creators route around the missing stage |
| AI-vendor generation/acceptance spec | Audit 4 (bake-off protocol) | NEED | Inventory NEED: no written "what good means" per asset type; prepared intake spec unlanded | Backlog: attach audit 4's 4-round comparison protocol to the prepared spec as its worked template; still needs written criteria |
| Mesh refinement with deviation metrics | Audit 8 (Remesh + layer split, no metrics) | NEED | Inventory NEED: no refinement stage between weld and QA; prepared Planer-class fix unlanded | Backlog: attach audit 8 as prior art to the prepared fix; deviation metrics and UV preservation still missing |
| Automated engine import validation gate | None | NEED | Inventory NEED: asset lands in UE unchecked | Skip this run: no new evidence |
| Mesh compression + virtual-texture output | None | NEED | Inventory NEED: no compression/VT standard; prepared fix unlanded | Skip this run: no new evidence |
| MCP-driven DCC loop | None | NEED (P2) | Inventory: no MCP DCC loop; prior art in `agentic-blender-asset-pipeline` skill | Skip this run: audit 2's AI-assisted coding is not an MCP loop |
| ComfyUI edit-propagation video workflow (Ripple/Viggle) | Audit 4 | NEED | No AI-video stage in the foundry; trailer work would be a new stage | Watchlist: trailer bucket only; the bake-off protocol is the transferable part, not the models |
| Cloth sim + hooks as rig substitute | Audit 5 | PARTIAL | No cloth or rig stage in the foundry inventory | Skip: single-sentence technique, no parameters; watch the skill_library report-only decision, do not build a stage from it |
| Procedural rock generation (geology layers) | Audit 8 | NEED | No rock/procedural-geometry stage in the foundry inventory | Watchlist: evaluate the free Massyf build before any adoption decision |

## Have vs need: 2d3d

| Tool/stage | Found in (video) | Status | Repo evidence | Recommendation |
|---|---|---|---|---|
| Godot shader warp of a whole texture (ping-pong SubViewports, one pass) | Audit 1 | PARTIAL | Inventory HAVE: projection painting onto fitted geometry (`projection_set.gd`, ULR-style plate blending); no ping-pong warp pass | Watchlist: borrow the one-pass warp pattern only if a paint/warp effect is needed; no adoption now |
| Code-generated meshes shaped in shaders | Audit 1 | PARTIAL | Inventory HAVE: procedural texture/audio generators, seeded; no code-generated shader-shaped meshes stated | Watchlist: pattern only, no code shared |
| Asset import validation gate | Audit 3 (not a gate) | NEED | Inventory NEED: roadmap rec 9, `qa/asset_validate.py` prepared fix unlanded | Skip this run: audit 3's tool script is a customization contract, not validation |
| Production-conversion stage (retopo, UV, rig, LOD, compression) | Audit 8 (Remesh only) | NEED | Inventory NEED: roadmap rec 20, prepared stage unlanded | Backlog: Massyf's Remesh-before-detail order is prior art for the stage's ordering; no retopo/UV/rig/LOD evidence |
| Written art bible | Audit 1 (ebru look source) | NEED | Inventory NEED: roadmap rec 2, prepared `ART_BIBLE.md` unlanded | Skip this run: a tradition is not a written bible |
| 3D pixel-art VFX (grid rule + noise layering, one tool script) | Audit 3 | NEED | Inventory: pixelize + asset installer exists for sprites; no 3D pixel-art VFX pack | Watchlist: the grid-rule generator is the transferable idea; pack is free on itch.io if 2d3d wants the assets, not the workflow |
| Godot shader technique library (general) | Audits 1, 3 | PARTIAL | Inventory HAVE: shaders for projection painting; QA gates and golden-path bot | Watchlist: both audits add shader patterns, neither adds a gate or a measurement |

## Have vs need: Desktop City

| Tool/stage | Found in (video) | Status | Repo evidence | Recommendation |
|---|---|---|---|---|
| Procedural authoring (nodes, families, facades) | Audit 8 (Massyf layers) | PARTIAL | Inventory HAVE: `tools/procedural_art.py`, `building_families.py`, `facade_parts.py`, `city_*` family | Watchlist: layer-driven weathering is the new idea; Desktop City's procedural authoring already covers shape families |
| Shader-driven skyline fill | None | NEED | Inventory NEED: no equivalent; every building authored or generated | Skip this run: no new evidence; audit 2's forest tiers are not a skyline fill |
| AI-vendor acceptance spec | Audit 4 (bake-off protocol) | NEED | Inventory NEED: no written "what good means" per asset class; human approval required by PRD 17.1 | Backlog: same as Aegis, the comparison protocol is the transferable shape |
| Rigid body physics iteration | Audit 6 | NEED | Inventory: physics tests exist (`tools/test_*.gd`); no rigid-body machine sim stated | Skip: two-word technique, no settings |
| EEVEE shader accuracy (no raytracing) | Audit 7 | NEED | Inventory: headless Blender sprite render path; no EEVEE shader stage | Skip: paid product announcement, no shader construction shared |

## Have vs need: Solarempire

| Tool/stage | Found in (video) | Status | Repo evidence | Recommendation |
|---|---|---|---|---|
| Rigging stage | Audit 5 (avoided) | HAVE | Inventory HAVE: `stages/rig.py`, `assetpipe/blender/rig.py` rigs, unlike Aegis | Skip: Solarempire already rigs; audit 5 adds nothing to its stage |
| Retopo / LOD / export pipeline | Audit 8 (Remesh only) | HAVE | Inventory HAVE: `audit -> prepare -> segment -> retopo -> match_camera -> texture -> finish -> compare`, LOD0-LOD3 + HLOD proxy | Skip: Massyf's Remesh order is consistent with, not an improvement on, the existing stage |
| Godot import validation gate + re-measured export budgets | None | NEED | Inventory NEED: no Godot project yet; oracle budgets per ADR 0003 | Skip this run: no new evidence; audit 1 is Godot 4.7.2 but states no import or export figures |
| Per-asset audit + optimization reports | Audit 2 (no reports) | PARTIAL | Inventory HAVE: per-asset audit + optimization reports with measured figures (e.g. Aurelia Ring Station) | Skip: audit 2 states no figures; Solarempire's reporting is already stronger |
| Forest/planet-scale rendering | Audit 2 | NEED | Inventory: spacecraft QA and asset pipeline only; no planetary forest renderer | Watchlist: pattern only; Solarempire is a space game, planetary forests are out of scope unless a planet surface is added |

## Watchlist trending

The trend script's token-overlap matching sprayed "seen again 2026-12-04" across about 50 rows (every Godot-shader row, every MiniMax H3 row, every Blender row). That output was discarded: the watchlist was restored from the pre-run backup, and only the genuine reappearances below were annotated by hand. No false annotation remains in the watchlist from this run.

- Viggle motion transfer (first seen 2026-10-02, status WATCH; seen again 2026-12-04): Viggle Remake is the second editor in the Ripple-vs-Viggle bake-off (audit 4); wins the add-object round, loses outfit and background. Same edit-propagation family as the 2026-11-17 NeuroVigal variant, new head-to-head workflow.
- Qwen Image Edit 2.1 in AI-video pipelines (first seen 2026-10-23, status WATCH; seen again 2026-12-04): GENUINE. Qwen Image 2.1 edits the single anchor frame in audit 4, 25 steps, fixed seed, VAE-to-grid cleanup, before Ripple/Viggle propagation.
- Qwen-Image-2.1 7B local image model (first seen 2026-11-17, status WATCH; seen again 2026-12-04): GENUINE model reappearance; audit 4 runs it as the frame editor at 25 steps with a fixed seed, not the Turbo 8-step text-to-image use this row tracks.
- MiniMax H3 Reference-to-Video character swap (first seen 2026-10-24, status WATCH; seen again 2026-12-04, pattern-level only): the bake-off in audit 4 runs a character-swap round through H3 editors from an edited anchor frame, a distinct mechanism from this row's Ref2V workflow; not a genuine reappearance of this workflow.

New watchlist rows added this run (6): Godot ebru marbling shader; planet forest meshlet/voxel LOD with VSM/CSM (Odin, d3d12); H3 Ripple edit-propagation editor; Godot runic pixel-art VFX; CD shader for EEVEE; Massyf procedural rock tool.

## Gap recommendations

1. **Adopt audit 4's bake-off protocol as the comparison shape for the prepared Aegis acceptance spec, not as the spec itself.** What it replaces or unblocks: the prepared `aegis-intake/` acceptance spec currently has a schema and validator with thresholds marked CALIBRATE and no worked comparison. Concrete next step: attach audit 4 as the template (same clip, same edited frame, named rounds, winner plus failure mode per round, repeatable seed, stated caps), then write the per-asset-type criteria the template still lacks. Do not call the gap closed when the template lands.
2. **Land the prepared Tripo P2.0 rigging fix for Aegis, using audit 5 as negative field evidence.** What it replaces or unblocks: the absent rigging/skinning/retarget stage, which currently forces creators to route around rigging with cloth sims and hooks. Concrete next step: attach audit 5's one-line workaround to the existing fix artifact `aegis-pipeline/rigging-stage-design.md` as the cost-of-absence example, and keep the stage's retarget step explicit.
3. **Attach audit 8's Remesh-before-detail order and layer-split example to the prepared Aegis mesh-refinement fix, and evaluate the free Massyf build before adopting anything.** What it replaces or unblocks: the missing refine stage between weld and QA in trellis-pipe. Concrete next step: run the free early-access Massyf build against a trellis-pipe mesh and check whether its Remesh node preserves UVs and reports deviation; if it does neither, it stays prior art only and the prepared Planer-class fix still needs its deviation report schema.
4. **Keep audit 2 as a watchlist design reference for any future planet-scale foliage work, and do not build from it.** What it would unblock: forest rendering at planet scale with tiered LOD and split shadows. Concrete next step: none this run; the code is closed, AI-generated, and unmeasured, and it runs on an RTX 5080 with optimization still owed. Revisit only if the author publishes code or measured figures, and cross-read the existing `voxel-hierarchy-aggregate-forest-rendering` skill first.
5. **Do not build anything from audits 5, 6, or 7 this run.** Audit 5 is a two-sentence technique with no settings, audit 6 is a two-word simulation statement with no settings, and audit 7 is a paid product announcement with its details promised soon. The concrete next step for all three is the same: wait for a verified workflow post, and do not let any of them enter a skill or a repo stage until one exists.

## Explicit non-goals

- Tools found but correctly skipped, with one-line reasons: the Houdini 682-object sculpture (1yb49oh), the OpenFOAM capsule re-entry (1yaz5vc), and the planet quadtree floating-point post (1yb4zwo) were already deeply analyzed on 2026-12-03 as audits 4, 5, and 8; re-auditing them would duplicate skills. The Mage Escape playtest post (1yc0mih) and the Miny Sweeper trailer (1ybu7xt) were scanned only: their post text and comments carry no workflow, tool settings, or technique, only playtest and wishlist calls, so auditing them would produce showcase summaries, not workflow audits. The Realistic Clouds YouTube video (XXuIxMq4NqE) was already deeply analyzed on 2026-12-02 as audit 8. The remaining 39 Reddit posts and 15 YouTube videos were scanned only; no workflow is claimed from a title, snippet, or score alone. The r/photogrammetry 429 may have undercounted that sub; no claim is made about posts that were not returned.
- The itch.io pages in audits 1 (App Store link), 3 (free VFX pack), and 8 (Massyf download), the Superhive product page in audit 7, the Gumroad workflow page in audit 4, and the full-version YouTube video in audit 6 were not opened (no live browser in this loop); no claim depends on them.
- The removed author reply in audit 8, the 11 unretrieved comments in audit 8, and the empty "How it works" / "Why I like it" sections in audit 4's Arctic copy are flagged where used; no claim depends on missing text.
- The performance overlay in audit 2's final frame is unreadable at frame resolution; no frame rate, tri count, or timing is claimed from it.
- No Whisper model download and no second media download were performed; the depth-escalation allowance of 2 downloads was used once, for audit 2.

## skill_library artifacts

Staged in `~/workspace/video-tooling-scout-public/` (standing pre-approval, Ehsan 2026-10-17; push and verification are part of the same run, see the run log):

- New skill `engine-runtime/godot-ebru-marbling-shader-pingpong` (audit 1): one paint texture, one shader pass, ping-pong SubViewports, code-generated shader-shaped meshes, nine paint weapons with the master-work evolution.
- New skill `procgen-worlds/planet-forest-meshlet-voxel-lod-odin` (audit 2): three-tier forest LOD, VSM far plus CSM close shadows, GPU-built cached chunk voxels, Odin/d3d12, AI-assisted authorship and hardware caveat stated up front; design reference, not a build procedure, cross-linked to the Chlorophyll voxel-hierarchy skill.
- New skill `simulation-vfx/godot-runic-pixel-art-vfx-tool-script` (audit 3): 3x3 grid rune rule, noise-texture layering, one inspector tool script for multi-mesh multi-animation effects.
- New skill `ai-video/minimax-h3-ripple-viggle-remake-edit-one-frame` (audit 4): Qwen Image 2.1 anchor-frame edit with switch-off checking, Ripple vs Viggle Remake head-to-head bake-off with per-round winners and failure modes, node packs, caps, and error fixes; variant, distinct from the Viggle motion-transfer and H3 chain-director skills.
- New skill `procgen-worlds/massyf-procedural-rocks-geology-layers` (audit 8): geology-layer definitions driving shape, split, and weathering; Remesh node before fine-noise detailing; Open Bottom flat-base rule and the no-terrain-conforming limit; unanswered mesh-vs-normal and edge-detection questions stated.
- Audits 5, 6, and 7: report only, no skill. DEPTH-LIMITED audits with no extractable workflow stay in the daily report; padding them into skills would invent the workflows their authors did not share.
- Full report published to `docs/scout-reports/have-vs-need-2026-12-04.md`, skills README grouped table updated, root README skill/category counts updated, and the new watchlist rows synced into the repo mirror's `video-tooling-scout/references/tooling-watchlist.md`.
