# Video tooling scout: have vs need, 2026-12-03

Depth mode: `pre-approved`, max 2 media downloads per run (Ehsan 2026-09-27). No live browser used anywhere in this run. Reddit via Arctic Shift API; YouTube via yt-dlp metadata only (after the CA recovery described below). No media download hit an approval gate. No Whisper model download was attempted (sandbox rule). No posts, comments, or votes anywhere in this run.

This run covers the last 2 days, which overlaps 2026-12-02. Two of the highest-ranked Reddit posts in this window (the alterproduct soft-body sewing post, 1ya4hrz, and the Claude/Brennglas MCP post, 1ya6ld6) were already deeply analyzed on 2026-12-02 and are not re-audited here; the 8 audits below are the highest-ranked posts not already audited. Re-auditing them would duplicate skills. The overlapping posts are listed under Explicit non-goals with their 2026-12-02 audit numbers. Per the goal workspace rules, this report is kept as internal bookkeeping in the goal hidden_files directory, not as a document in the goal files directory; the published copy is in the skill_library repo under `docs/scout-reports/`.

## Gap alerts

No P1 gap was filled today. Read every alert below as evidence toward a gap, or as an adjacent pattern, not as a close. Every gap in `references/p1-gaps.md` stands.

1. **P1, strongest evidence this run, rigging / skinning / animation-retarget (Aegis).** Audit 1 is a complete Tripo rigging route stated end to end: ChatGPT turn sheet, Tripo Smart Mesh, Smart UV, Texture, Rig for Unreal Mannequin, import into UE5, default UE5 mannequin animations, 16k tris mostly quads, with retopology explicitly left undone ("I could go back and do retopology to get the mesh complexity down"). This is genuine new evidence for the Tripo Smart Mesh P2.0 watchlist row (annotated "seen again 2026-12-03"; the earlier annotations on that row that were Tripo image-to-3D only were already distinguished as not new rigging evidence). It is not a fill: the rig is Tripo's auto-rig for the Unreal Mannequin, the animations are stock defaults the author calls "not fantastic", no Aegis foundry stage exists, and the prepared fix artifact (Tripo P2.0 route recommended) is still unlanded. The gap stands.
2. **P1, adjacent evidence only, production-conversion stage for generated meshes (2d3d).** Audit 1 states the conversion steps inside Tripo (Smart UV, Texture, Rig) and the missing step (retopology) in the same post, plus a tri count (about 16k) and a quad-major mesh. No retopo tool, LOD step, or compression step is named, and no 2d3d stage exists. Audit 4 is the same shape at larger scale: 682 single-photo ML rebuilds cleaned and normalized in Houdini, decimation named only in a linked Vimeo clip title (not opened, no detail claimed), textures moved to vertex attributes for VRAM. Neither names a production-conversion pipeline. The gap stands.
3. **P1, adjacent evidence only, per-asset performance budgets (Aegis).** Audit 3 states a complete measured cost model for a crowd sim, not for assets: sim tick 5.5 to 6.6 ms for all 200k enemies at a fixed 60 ticks/s, FPS by zoom (about 135 to 150 zoomed in, 70 to 90 with all 200k visible in the detailed shape, about 160 zoomed out with the simpler LOD shape), on named hardware (Ryzen 7 9800X3D plus RX 7900 XT, which the author calls "a best case, not an average PC"), with a real-game unit cap of 25k (40k tested). Those are sim and render budgets for one system, not tri counts, texel density, or draw-call budgets per asset, and no budget is stated anywhere else in the run. The gap stands.
4. **P1, adjacent evidence only, mesh-refinement stage with deviation metrics (Aegis).** Audit 4 states meshes were "cleaned and normalized" and scattered, and a linked clip title names decimation, but no flatten, sharpen, deviation metric, or UV-preservation statement appears anywhere in the post or the 2 retrieved comments. Audit 8 is precision repair, not mesh refinement: double-precision calculation moved into the vertex shader. Neither is the gap's refine stage. The gap stands.
5. **P1, adjacent evidence only, AI-vendor generation/acceptance spec (Aegis).** Audit 1 states the comparison the author actually ran: the character was made "a few times, trying different methods", and "doing it all inside Tripo seems to give the best result", judged against the stock animations he can see are wrong ("you can tell that walk a mile away"). That is an informal bake-off with a visible failure, not a written "what good means" spec per asset type. Audit 2 discloses AI use in one line ("Orbit created the scene under my direction, with the papers and references I found"), with no acceptance criteria stated. The gap stands.
6. **P2, no new evidence, MCP-driven DCC loop (Aegis).** No MCP, agent-driven DCC, or agentic iteration loop appears in any of the 8 audits. Audit 2's "Orbit" disclosure is not an MCP workflow and is not claimed as one. The gap stands, unchanged.

No match this run for: automated engine import validation gate, mesh compression plus virtual-texture output standard, written art bible, shader-driven skyline fill, Godot import validation gate plus re-measured export budgets, or asset import validation gate (2d3d). The Blender-to-Unreal chain-rig export problem in audit 6 is an unsolved rigging question, not an import validation gate. Audit 2's procedural stones and trees are not a skyline fill.

## Depth-escalation usage

- Downloads attempted: 0 (the run allowance of 2 was unused). Downloads succeeded: 0. Downloads blocked/skipped: 0. No download was retried. No approval card or `pending_user_confirmation` was hit.
- No media download was needed. All 8 audits are native Reddit clips whose tooling signal is in the full post text and comments; the clips themselves were not frame-reviewed, and no workflow detail in this report depends on a clip. Full post text was retrieved via the Arctic Shift API for all 8 posts (not the 300-character scan snippets), and comments were retrieved with `fetch_comments.py` for all 8 (the fetch script truncates each comment body to 800 characters; one comment in audit 6 is truncated mid-sentence and is flagged where used).
- YouTube scan recovery: the first `scan_youtube.py` run failed all 11 channels with SSL CERTIFICATE_VERIFY_FAILED from the sandbox egress proxy (rotated Hatch egress CA; current fingerprint 54:53:91:04:B2:AA:10:BF:0E:87:A1:57:0C:E7:5C:C4:69:50:B3:F8:44:F7:B9:36:0C:7D:CC:48:17:96:D4:EF, superseding the 2026-12-02 fingerprint). The current CA from `/usr/local/share/ca-certificates/hatch-egress-ca.crt` was verified absent from both venv certifi bundles, appended to both bundles (video-summarizer venv and local-video-summarizer venv), the saved CA copy refreshed, and the scan re-run once per the skill: 15 videos found, 0 warnings. YouTube was not reported as down.

## Videos scanned

- Reddit: 39 video posts, 23 subreddits, last 2 days, minimum score 20 (Arctic Shift API). Three warnings: r/vibecoding, r/technicalart, and r/3Dmodeling returned HTTP 429, so posts from those three subs may be undercounted in this window. Ranked by tooling relevance x engagement.
- YouTube: 11 configured channels, 14-day window, minimum duration 240 s (after CA recovery). 15 videos found, 0 warnings. Highest scores: Realistic Clouds 12, peppermint candy 11, 3D pie chart 10, candy canes 10, Batch Renamer 9, ChatGPT ComfyUI frontend 8, cloth pinning 8, MiniMax H3 Image guide 7.
- Deeply analyzed: 8 (audits 1-8 below). Audit order follows the Reddit relevance ranking, skipping the 2 posts already audited on 2026-12-02. Scanned but not deeply analyzed: 31 Reddit posts plus 15 YouTube videos; see Explicit non-goals. The top YouTube video (Realistic Clouds) was already deeply analyzed on 2026-12-02 as audit 8; the remaining YouTube videos were scanned only (title, channel, description snippet, score) and no workflow is claimed from a snippet alone.
- Comment and post-text evidence: full post text retrieved via Arctic Shift for all 8 audited posts. Comments retrieved with `fetch_comments.py` for all 8: 4, 4, 16, 2, 1, 6, 8, and 12 comments respectively, all retrieved from Arctic Shift. No comment claim depends on unretrieved comment text, except where audit 6 flags the 800-character truncation.

## 1. "How cute is this little fella? A Sporeling for my game, not just a concept anymore, ready to spread some shit." (selfish_meme)

Source: https://v.redd.it/g8qzxehxg95i1 | r/aigamedev post 1ybj86i (score 21, 4 comments, 4 retrieved) | Posted 2026-12-02 22:16 ET | Creator: selfish_meme | Duration: not stated in the scan output

Tools used: Tripo (Smart Mesh, Smart UV, Texture, Rig for Unreal Mannequin), ChatGPT (original concept and turn sheet), Unreal Engine 5 (import, default UE5 mannequin animations). No Tripo version, no UE5 version, no retopology tool, and no texture resolution are stated. The game is Bowels Dungeon (itch.io link in the post, not opened in this run).

This audit reconstructs the workflow from the author's full post text (about 700 characters) and all 4 retrieved comments, none of which add technique (they are jokes about the character's premise). The video clip itself was not frame-reviewed; no workflow detail depends on the clip. The video's core method is: generate the character inside one tool from a turn sheet, rig it for the Unreal Mannequin inside the same tool, and ship it on stock animations while knowing the walk reads wrong.

### Phase 1: Make the concept and turn sheet in ChatGPT

**Do**
1. Make the original concept and the turn sheet in ChatGPT. The author: "Original concept and turn sheet was in ChatGPT".
2. Use the turn sheet as the Tripo input. The author lists it in the Tripo step: "I used Smart Mesh, a turn sheet, did Smart UV, Texture, Rig for Unreal Mannequin".

**Check**
- The turn sheet shows the character from enough angles for Smart Mesh to rebuild it. No view count or sheet layout is stated.

**Why**
The turn sheet is the control surface for a multi-view generator: what the generator cannot see in the sheet, it invents. The author credits the sheet, not a prompt, as the input that made this attempt work.

### Phase 2: Build, UV, texture, and rig entirely inside Tripo

**Do**
1. Build the character with Tripo Smart Mesh from the turn sheet.
2. Do Smart UV and Texture inside Tripo.
3. Rig for Unreal Mannequin inside Tripo: "Rig for Unreal Mannequin".
4. Stay inside Tripo for the whole build. The author: "I've made him a few times, trying different methods but doing it all inside Tripo seems to give the best result."

**Check**
- The result is "about 16k tris but mostly in quads". The tri count is the stated cost check; the quad-major note is the stated quality check, and it is also the reason retopology is deferred rather than skipped: "I could go back and do retopology to get the mesh complexity down."
- The rig fits the Unreal Mannequin, so stock animations apply in Phase 3.

**Why**
One tool for mesh, UV, texture, and rig removes the handoff where generated characters usually break (a mesh from one tool, a rig from another, UVs from a third). The author's bake-off across methods is the evidence: the all-inside-Tripo route won on result, not on principle.

### Phase 3: Import into UE5 and use default mannequin animations

**Do**
1. Import the rigged character into UE5.
2. Add the default UE5 mannequin animations. The author: "then imported him into UE5 and added the animations. The animations are default UE5 mannequin animations, which are not fantastic, you can tell that walk a mile away."

**Check**
- The walk reads as stock: the author himself names the failure ("you can tell that walk a mile away"). The check is the author's own eye, and it fails openly. No custom animation, retarget tuning, or animation fix is stated.

**Why**
Stock animations prove the rig works (the mannequin skeleton drives the character) while also proving the rig is generic: a character built for a game, moving with another character's walk, reads as borrowed. The author posts the result anyway because the method question ("how to make custom 3d characters") is what he is answering: "I thought I would post this because of all the questions around method to make custom 3d characters, well this one works."

### The human method, distilled

1. **Turn sheet first, generator second.** The sheet is the input that controls the build.
2. **Do the whole character inside one tool.** Mesh, UV, texture, and rig in Tripo beat splitting the work across methods, in the author's own repeated attempts.
3. **Ship on stock animations, and name the defect.** The rig is proven by the default walk; the walk is also the visible failure. Both are stated, neither is hidden.
4. **Defer retopology, do not pretend it is done.** 16k tris, mostly quads, retopology still owed.

**Depth status:** PARTIAL. Full post text plus all 4 comments. No Tripo version, no Smart Mesh settings, no texture resolution, no retopology step, and the clip was not frame-reviewed. What would reach FULL: the Tripo job settings, the turn sheet itself, and the retopology pass the author has not done. New skill candidate: see skill_library artifacts below (variant, distinct from the clockwork_blue Smart Mesh P2.0 demo: a full character route ending in UE5 with stock mannequin animations, not a demo render).

## 2. "Procedural Wildlands: how the grass, trees, stones and clouds are rendered" (UverseDev)

Source: https://v.redd.it/vi2g109vaz4i1 | r/GraphicsProgramming post 1ya9rp8 (score 43, 4 comments, 4 retrieved) | Posted 2026-12-01 12:42 ET | Creator: UverseDev | Duration: not stated in the scan output

Tools used: Rust, wgpu, WGSL, WebGPU in the browser, DirectX 12 and Metal natively, in the Uverse engine/scene. No Rust crate versions, no wgpu version, and no hardware figures are stated, except the profiling note in Phase 1 (macOS machine) and the iPhone performance complaint in the comments. The demo is playable in the browser at a share.uverse.dev link in the post (not opened in this run). AI disclosure, quoted verbatim: "Orbit created the scene under my direction, with the papers and references I found. However, I've written this post by hand manually!" What Orbit is (a model, a tool, an agent) is not explained in the post or comments; do not assume it.

This audit reconstructs the rendering workflow from the author's full post text (about 3,400 characters, the longest in this run, with a vertex-shader code line, references, and failure notes) and all 4 retrieved comments. The video clip itself was not frame-reviewed; no workflow detail depends on the clip. The video's core method is: generate every element in code, rebuild it from a stable hash instead of storing it, and cache the expensive sky so the frame budget survives.

### Phase 1: Grass, rebuilt per frame from a hash, drawn indirectly

**Do**
1. Rebuild each grass blade every frame on the CPU from a stable hash, so a blade "can come back in the same place without needing to store mesh for each of its blade" (author's wording, including the grammar).
2. On the GPU, run a compute pass that does selection and compacts the plants, then prepares indirect draws.
3. Combine the plant types into one compute dispatch. The author: "At my testing with profiling, it showed that separate compute dispatches cost more than the extra indirect draws, so I was combining the plant types into one dispatch (at least, in my macOS machine)."
4. Build each blade in the vertex shader as a curved Bezier shape, bent by wind strength and direction.
5. Thin the grass with distance (LOD) and widen the remaining blades so the field does not look bare. The vertex-shader line, quoted exactly: `let fuller = pow(1.0 / max(keep, 0.12), 0.6);`
6. Give each blade its own stable rank, "so it gives a gradual fade around the cutoff".
7. Drive wind from two layers of moving noise: "The wind itself is from two layers of moving noise, so its pretty much simple and basic. The tree leans, branches moves, and flutters the leaves. Even a gust moves through both the meadow and canopy."

**Check**
- Profiling on the author's macOS machine is the check for the dispatch decision: separate dispatches cost more than extra indirect draws, so one dispatch wins there. No frame time, blade count, or GPU model is stated, and the author scopes the claim to his machine ("at least, in my macOS machine").
- The field must not look bare at distance: widening survivors is the check against thinning holes. The rank fade must be gradual around the cutoff, not a hard line.
- A gust must move through meadow and canopy together, not one without the other.

**Why**
Hash-rebuilt blades trade CPU rebuild work for memory: no per-blade mesh is stored, and the same hash puts the same blade back in the same place every frame. One dispatch trades extra indirect draws for fewer dispatch overheads, a measured trade on the author's machine, not a universal rule. The widening rule is the coverage answer to LOD thinning: fewer blades must each cover more ground, or the field reads as balding.

### Phase 2: Trees by space colonization, imposters at distance

**Do**
1. Grow trees and bushes with space colonization: "branches grow towards attraction points inside the crown, and the points disappear once reached."
2. Cluster nearby groups on the crown surface so the silhouette forms "separate lobes, instead one smooth blob" (author's wording).
3. Use LOD: at further distance, "leaf cards and cheaper bark shading takes over".
4. At the lost LOD level, use a card "built form eight views (Imposters LOD) to maintain high details while very low vertices count" (author's wording, including "form").

**Check**
- The crown silhouette must read as lobes, not one smooth blob. Clustering is the check: separate lobes mean the colonization worked.
- The imposter card must hold detail at very low vertex count. Eight views is the stated construction; no imposter resolution or switch distance is stated.

**Why**
Space colonization gives the tree its branching structure from a rule (grow toward points, consume them) instead of from authored geometry, and clustering gives the crown its silhouette. Imposters are the distance answer: a card from eight views carries the detail the geometry no longer can, at a fraction of the vertex cost. The cited references are Runions, Lane and Prusinkiewicz (space colonization, 2007) and Shinozaki et al. (pipe model theory, 1964), both linked in the post.

### Phase 3: Stones from a displaced sphere grid, cut and triplanar-mapped

**Do**
1. Start stones as a sphere grid displaced with 3D value noise.
2. Cut random planes to get "flat surface" for the stone.
3. Lean normals toward the cutting planes "so the faces looks fractured instead just 'rounded'" (author's wording).
4. Use procedural triplanar mapping for the material, "with moss shells on upward and weather-facing surfaces".

**Check**
- Faces must read fractured, not rounded. The normal lean toward the cutting planes is the check.
- Moss must sit on upward and weather-facing surfaces only, per the triplanar material rule.

**Why**
A displaced sphere reads as a pebble; cut planes plus leaned normals read as a fractured rock. Triplanar mapping avoids UV seams on a procedurally cut shape, and the moss rule (upward and weather-facing) is what keeps the moss plausible instead of painted everywhere.

### Phase 4: Clouds raymarched into a cached sky image, reprojected per frame

**Do**
1. Raymarch clouds into a cached 4096x1280 sky image, split into 8x4 tiles.
2. With a steady view, update one tile "like only every third frame". A fast camera movement or cloud change "triggers several updates per frame".
3. Store the cloud distance along with the color in the cache, and let a fullscreen pass "use that idstance to re-project the clouds for the current view and movement since the tile was drawn" (author's wording, including "idstance").
4. Fade new tiles in "over a few frames very slowly and in chunk-ways" (author's wording).
5. Light the clouds with a combination of "Henyey-Greenstein-form" lobes and "a cheap multiple-scattering term, so then the cloud can still keep the base pale grey".
6. Shadow grass and trees from "a separate cloud-shadow texture".
7. March sun shafts "through the shadow maps, with cloud shadow included".

**Check**
- The cache must hide its own edges: the author states the failure openly, "sometimes you will be able to see some traces of imperfections / cuts at the cloud yet". A commenter (Tetrakis-dev) diagnoses the cuts: neighbouring tiles drawn at different moments, so clouds have moved between them and reprojection cannot hide it at the border, and suggests spreading updates one pixel in every 4x4 block per frame (the Horizon Zero Dawn talk approach the author linked) so staleness is even across the sky. The author does not confirm or reject this in the retrieved comments; it is a commenter diagnosis, not a verified fix.
- The clouds must keep their base pale grey under the scattering term, not go dark or blown out.
- The iPhone check fails: commenter Brave-History-6502 reports "This runs very poorly on my iphone", and the author replies asking which iPhone model, saying "Fair point, I need to optimize to make this more runable in iPhone!" No model, frame rate, or optimization is stated. The browser/WebGPU path is the unoptimized one in this evidence.

**Why**
Caching the sky is the budget answer to raymarched clouds: most frames reuse most tiles, and only movement or cloud change forces updates. Storing distance with color is what makes reprojection possible at all; without it, a cached tile could not follow the current view. The tile-boundary cuts are the known cost of the cache, and the commenter's even-staleness suggestion is aimed at exactly that cost.

### The human method, distilled

1. **Rebuild from a hash, do not store the mesh.** Stable hashes put every blade back in the same place without per-blade storage.
2. **Measure the dispatch trade on your own machine.** One combined dispatch won on the author's macOS machine; the profiling result, not the pattern, is the decision.
3. **Widen what survives thinning.** LOD must preserve coverage, not just reduce count.
4. **Grow structure from rules, imposters at distance.** Colonization for the crown, eight-view cards when geometry runs out.
5. **Cache the sky, and name the cuts.** Tile caching buys the frame budget and costs visible seams; the author states the seams rather than hiding them.
6. **Cite the papers.** Ghost of Tsushima grass (GDC 2021), space colonization (2007), pipe model (1964), and Horizon Zero Dawn clouds (SIGGRAPH 2015) are all named in the post as the sources of the techniques.

**Depth status:** PARTIAL. The full post text is unusually complete (code line, tile sizes, LOD rules, lighting model, references, failure notes) plus all 4 comments. No source code, no frame times, no blade/tree counts, no iPhone model or measurement, and the clip was not frame-reviewed. What would reach FULL: the Uverse scene source or a profiling capture with counts and frame times on named hardware. New skill candidate: see skill_library artifacts below (new, distinct from the Godot grass skills: Rust/wgpu/WGSL, compute plus indirect draws, space colonization, cached-sky clouds).

## 3. "Pushed my Godot crowd sim from 5k to 200k enemies" (H0LZ_Stamm)

Source: https://v.redd.it/0229i9gih65i1 | r/godot post 1yb4exe (score 83, 16 comments, 16 retrieved) | Posted 2026-12-02 12:15 ET | Creator: H0LZ_Stamm | Duration: not stated in the scan output

Tools used: Godot 4.7, C++ as a GDExtension, GDScript mirror of the sim, MultiMesh rendering. No GDExtension version, no Godot build detail, and no code are stated. The game is a solo-dev top-down mass-defense roguelite; the post is a test scene running the actual game sim.

This audit reconstructs the crowd-sim workflow from the author's full post text (with exact tick, grid, and benchmark numbers) and all 16 retrieved comments, including the author's replies on the flow-field bug, the 2D-only sim, and Steam Deck testing. The video clip itself was not frame-reviewed; no workflow detail depends on the clip. The video's core method is: move the sim to native code, keep it deterministic with a bit-for-bit mirror, and let the render LOD and zoom decide the frame rate.

### Phase 1: Run the sim every fixed tick, in C++, deterministically

**Do**
1. Run the sim at a fixed 60 ticks/s, with "no LOD on the sim side": every tick runs for all enemies, no matter where the camera is.
2. Each tick, run: neighbor search over a spatial grid (16 px cells, rebuilt every tick); separation against all neighbors, in parallel; movement over the game's flow field (32 px cells, line-of-sight paths).
3. Implement the sim in C++ as a GDExtension, deterministic, "with a GDScript mirror that has to match bit for bit (hash tests)".
4. Render from positions "written natively into a buffer, uploaded to a MultiMesh, shape LOD by zoom".

**Check**
- The GDScript mirror must match the C++ sim bit for bit, verified by hash tests. Determinism is the check, not just speed: a mirror that drifts is a second sim, not a test double.
- The sim tick must hold at a fixed 60 ticks/s while rendering is decoupled: "FPS can be higher than 60 and only about every second frame contains a tick".

**Why**
Fixed-tick, camera-independent simulation is what makes 200k enemies a sim problem instead of a visibility problem: the cost is the same whether the camera sees 3,000 or 200,000. The bit-for-bit mirror is what lets a native sim stay debuggable from GDScript. The author names the biggest single win plainly: "The biggest single win was moving the sim from GDScript to a GDExtension. Later I moved effect drawing to native too, which took a full scene with towers and effects from 38 to 13 ms per frame."

### Phase 2: Measure the cost honestly, on named hardware, with the real cap stated

**Do**
1. Measure on the named machine and say it is a best case: "Ryzen 7 9800X3D + RX 7900 XT, so i would consider a best case, not an average PC".
2. Record the tick cost: "200k: sim tick around 5.5-6.6 ms, always for all 200k, no matter where the camera is".
3. Record FPS by zoom: zoomed in (a few thousand visible), about 135 to 150 FPS; mid zoom (all 200k visible, still in the detailed shape), about 70 to 90 FPS, "the worst case"; zoomed out (simpler shape via LOD), about 160 FPS.
4. State the real-game cap separately from the test: "in the real game the unit cap is 25k right now (40k already tested for late game), it's only lifted for this scene to see where the limits are."
5. Test the real cap on weaker hardware: the author tests "regularly on a second mid range PC and a ROG Ally and tune the sim with those. Not with 200k of course ahah, but the actual game cap (25k right now and 50k later) is what I'm aiming for there". Controller support is already in; Steam Deck is on the list but the author has no Deck at home.

**Check**
- The worst case is mid zoom, not max zoom out: all 200k visible in the detailed shape costs more than 200k visible in the simple shape. The zoom ladder is the check that LOD, not count alone, sets the frame rate.
- The test-scene numbers must not be read as game numbers: 200k is a limit probe, 25k is the game.

**Why**
A benchmark without the hardware, the zoom, and the cap is a headline. The author gives all three, plus the best-case disclaimer, so the numbers can be used as a ceiling rather than a promise. Tuning on the mid-range PC and ROG Ally is the portability check the headline machine cannot provide.

### Phase 3: Name the flow-field bug and the cheap fix, do not ship the fix untested

**Do**
1. Note the visible defect: "the straight dark line through the middle is a flow field bug I haven't fixed yet ahah" (post), and "Separation is soft, so units overlap a bit, that's why the crowd gets through the gap almost at full speed."
2. Take the commenter diagnosis seriously: commenter R-500 suggests the line is a symptom of flow maps (all units know the optimal path and take the same horizontal line through the gap) and asks about adjacent-cell directions and density as path cost.
3. Use the author's stated cheapest fix, as a plan, not a result: "Bilinear interpolation of the flow direction between neighbouring cells instead of only using the own cell is probably the cheapest fix, maybe plus a small random offset per unit so the crowd doesn't look that 'perfect'." Density as path cost "would look really nice too, but recomputing the field with dynamic costs gets expensive with this many units, so I'd only do that every few ticks or in a smaller area if at all."
4. Keep the sim pure 2D: the author confirms "the sim is pure 2D, top down. Positions, grid and flow field are all 2D which helps a lot with keeping it this cheap".

**Check**
- The line through the gap must disappear or break up without the crowd losing the gap. Bilinear interpolation plus a small per-unit random offset is the proposed check; neither is stated as implemented.
- The fix must stay cheap: dynamic density costs are explicitly rationed (every few ticks, or a smaller area) because recomputing the field at 200k scale is expensive.

**Why**
A flow field is optimal by construction, so every unit taking the same optimal line is the field working, not failing. The fix is to blur the field (interpolation) and break the perfection (per-unit offset), not to replace the field. Density-as-cost is the better-looking fix that the author deliberately rations, because at this scale the field recompute is the budget.

### The human method, distilled

1. **Move the hot sim to native code, keep a bit-for-bit mirror.** The GDExtension jump was the biggest single win; the hash-tested mirror is what keeps it trustworthy.
2. **Simulate everything, every tick, regardless of camera.** No sim-side LOD: the tick cost is constant, and only the render LOD changes with zoom.
3. **Report the ceiling and the cap separately.** 200k is the limit probe on best-case hardware; 25k is the game, tuned on mid-range hardware.
4. **Name the bug and price the fix before doing it.** The flow-field line is stated, the cheap fix is named, the expensive fix is rationed, and none of it is claimed as done.

**Depth status:** PARTIAL. Full post text with exact numbers plus all 16 comments including author replies. No code, no GDExtension build detail, no frame capture, and the clip was not frame-reviewed. What would reach FULL: the sim source or a profiling capture showing the tick breakdown (grid rebuild, separation, flow-field movement) separately. New skill candidate: see skill_library artifacts below (new, distinct from the VAT crowd skill: deterministic GDExtension flow-field sim, not baked vertex animation textures; and distinct from the Unity flow-field watchlist row).

## 4. "Grew a sculpture out of 682 objects I photographed over a year of travel" (myshli)

Source: https://v.redd.it/73mf3miih65i1 | r/Houdini post 1yb49oh (score 53, 2 comments, 2 retrieved) | Posted 2026-12-02 12:09 ET | Creator: myshli | Duration: not stated in the scan output

Tools used: Houdini (growth setup, cleaning, normalization, scatter, decimation per a linked clip title), unnamed ML models (single photo to four views, then mesh), Redshift (render), Gaussian splat (online presentation). No ML model names, no Houdini version, no Redshift version, and no mesh counts per object are stated. The work is "Organic Growth: Borrowed Matter". The linked Vimeo clips and the online splat were not opened in this run (no live browser; link titles are quoted from the post text only).

This audit reconstructs the workflow from the author's full post text (about 1,100 characters) and both retrieved comments, which add no technique ("insane", "nice"). The video clip itself was not frame-reviewed; no workflow detail depends on the clip. The video's core method is: rebuild one object from each single phone photo, then grow a sculpture whose height is time, in photo-date order, and solve the 700-texture VRAM problem with vertex attributes.

### Phase 1: Photograph one object per encounter, rebuild it from the single photo

**Do**
1. Over a year, while the author's family moved through 12 countries, take one phone photo of each object that caught the eye and walk on. Examples named: "a parking bollard in Seoul, a payphone in Tokyo, coral a storm threw onto a beach in Thailand".
2. Rebuild each object in 3D from that single photo "with ML models (four views first, then the mesh)". No model names, no view-generation settings, and no mesh-cleanup parameters are stated.

**Check**
- Each of the 682 objects must survive as a recognizable rebuild from one photo. No acceptance check, success rate, or rejected-object count is stated. Do not claim one.

**Why**
One photo per object is the constraint that makes the collection possible (a year of travel, no scanning rig), and the four-views-then-mesh order is the stated ML route: views first, mesh second. The constraint is also the quality risk, and the post states no quality gate for it.

### Phase 2: Normalize heights on a log scale, scatter in photo-date order

**Do**
1. In Houdini, clean and normalize all 682 meshes.
2. Map their real heights onto a log scale: "a 1 cm brooch next to Taipei 101 at 508 m". The log scale is what makes a 50,800x height range readable in one sculpture.
3. Scatter "about 30,000 instances onto a procedural coral structure, strictly in photo-date order. So height is time, and every country ends up as its own layer."

**Check**
- Height must read as time and country as layer: the ordering check is the date order of the instances up the structure. No instance-count-per-country or layer-boundary check is stated.

**Why**
Date order turns a pile of objects into a timeline: the sculpture's vertical axis is the year, and each country's layer is a contiguous band. The log scale is what keeps the smallest and largest objects in the same structure without the brooch disappearing or Taipei 101 swallowing the rest.

### Phase 3: Solve the VRAM problem with vertex attributes and proxies

**Do**
1. Face the stated constraint: "almost 700 unique textures didn't fit in VRAM".
2. Put albedo into vertex colours, and metallic and roughness "into a second vertex attribute".
3. Put "every object into a proxy" for the Redshift render. The author: "The part that took the longest" was this Redshift step.
4. Present the whole thing online "as a Gaussian splat you can turn and click" at borrowed-matter.myshli.com (linked, not opened).

**Check**
- The render must fit in VRAM with almost 700 unique textures represented as vertex data. No VRAM figure, vertex-count figure, or render time is stated. The check is the author's statement that this step took the longest, not a measured result.

**Why**
Vertex attributes move the texture problem from texture memory to vertex data: albedo, metallic, and roughness travel with the mesh instead of as 700 separate textures. Proxies keep the render scene manageable. The trade is stated implicitly by the method itself: per-vertex colour cannot carry the same detail as a unique texture, and the post does not claim otherwise.

### The human method, distilled

1. **One photo, one object, no rig.** The collection exists because the capture cost was one phone photo per encounter.
2. **Height is time.** Log-scale heights plus strict date order make the sculpture a readable timeline, not a pile.
3. **Move the data where it fits.** When 700 textures do not fit in VRAM, the textures become vertex attributes and the objects become proxies, and the longest step in the project is the one that solves the fit.

**Depth status:** PARTIAL. Full post text plus both comments. No ML model names, no Houdini node or parameter detail, no VRAM or vertex figures, the Vimeo process clips were not opened, and the clip was not frame-reviewed. What would reach FULL: the Houdini setup (scatter, log-scale mapping, proxy, and vertex-attribute wiring) and the named ML models with their settings. New skill candidate: see skill_library artifacts below (new, distinct from the MoGe-2 single-image GSplat skill: a 682-object collection, log-scale growth scatter, and a vertex-attribute VRAM workaround, not a single-image splat).

## 5. "[OC] Capsule re-entry at Mach 6 [OpenFOAM + Blender]" (Loose_Alps_8808)

Source: https://v.redd.it/gh72hw83555i1 | r/Simulated post 1yaz5vc (score 60, 1 comment, 1 retrieved) | Posted 2026-12-02 08:54 ET | Creator: Loose_Alps_8808 | Duration: not stated in the scan output

Tools used: OpenFOAM (compressible flow simulation, Mach 6), Blender (emission material, colour ramp), 16-bit images (temperature and density export). No OpenFOAM version, solver name, mesh size, or Blender version is stated. The capsule mesh is "a public-domain (CC0) museum 3D scan" (museum and scan not named).

This audit reconstructs the transfer pipeline from the author's full post text (about 450 characters) and the single retrieved comment, which disputes the glow's realism (see Phase 3). The video clip itself was not frame-reviewed; no workflow detail depends on the clip. The video's core method is: simulate first, then let the real temperature and density fields drive the glow, with only the colours chosen artistically.

### Phase 1: Run the compressible flow simulation first

**Do**
1. Run a compressible flow simulation in OpenFOAM at Mach 6, before any Blender work.
2. Run it as a 2D axisymmetric simulation. The author: "The simulation is 2D axisymmetric".

**Check**
- The simulation must produce temperature and density fields that can be exported as images. No solver, residual, or convergence check is stated.

**Why**
The glow is data, not paint: running the sim first is what makes the shape and brightness of the glow a property of the flow rather than of a texture. Axisymmetry is what makes a 3D-looking re-entry glow exportable as 2D images (Phase 2).

### Phase 2: Export temperature and density as 16-bit images, drive emission in Blender

**Do**
1. Export temperature and density as 16-bit images, with "x along the axis, r outward" (the axisymmetric coordinates).
2. In Blender, let temperature drive emission strength and a colour ramp.
3. Keep the division of labour the author states: "The colours are artistic, the shape and brightness are the real data."

**Check**
- The glow's shape and brightness must follow the exported fields, not a hand-painted texture. The colour ramp is the only artistic input, and it maps temperature to colour without changing the field's shape or brightness.

**Why**
16-bit export preserves the field's dynamic range through the transfer; an 8-bit export would quantize the temperature and density the glow is supposed to show. Separating artistic colour from real shape and brightness is what keeps the visualization honest while still letting it look like a re-entry glow.

### Phase 3: Record the realism dispute, do not resolve it

**Do**
1. Note the single commenter's objection, unattributed as fact: commenter HAL9001-96 states "you don't really get much glow at mach 6 though really if you look at reentry videos" and argues the air is mostly transparent with very little emissivity, so visible glow needs far higher speeds. The author does not reply in the retrieved comments.
2. Do not treat the dispute as resolved either way: the post gives no speed, altitude, or emissivity figure beyond "Mach 6", and no author rebuttal is retrieved.

**Check**
- The check that would settle it (real re-entry footage at comparable conditions, or the simulation's emissivity assumptions) is not in the evidence. The audit records the objection and the absence of a reply, nothing more.

**Why**
A simulation-driven glow is only as real as the simulation's physics, and the one technical comment in the thread questions exactly that. Recording the objection with its author, and the missing reply, keeps the audit from overstating a 450-character post into a validated result.

### The human method, distilled

1. **Simulate first, shade second.** The flow fields are the source; Blender is the display.
2. **Export in 16-bit, in axisymmetric coordinates.** x along the axis, r outward, full dynamic range.
3. **Artistic colours, real shape and brightness.** The ramp is the artist's; the field is the simulation's.
4. **Leave a realism objection open when it is unanswered.** One comment, no reply, no settlement claimed.

**Depth status:** PARTIAL. Full post text plus the single comment. No solver, mesh, or Blender node detail, and the clip was not frame-reviewed. What would reach FULL: the OpenFOAM case setup and the Blender material node graph showing the temperature-to-emission and colour-ramp wiring. New skill candidate: see skill_library artifacts below (new, no existing OpenFOAM skill in the library).

## 6. "At the end of my rope, or chain i guess" (1968cokebottle)

Source: https://v.redd.it/gt1xkeyzc85i1 | r/blender post 1ybee94 (score 82, 6 comments, 6 retrieved) | Posted 2026-12-02 18:36 ET | Creator: 1968cokebottle | Duration: not stated in the scan output

Tools used: Blender, SplineIK (tried), Follow Path modifier on empties with Copy Location and Track To bones (tried, failed), Unreal (export target), instancing segments along a curve (not tried, author-proposed). No Blender version, bone count, curve type, or export setting is stated.

This audit reconstructs an unsolved rigging question from the author's full post text and all 6 retrieved comments. It is a question post, not a workflow: no solution is verified, and the commenter suggestions below are suggestions, not results. The video clip itself was not frame-reviewed. The video's core method, as a question, is: fit bones to a curve with SplineIK, then find that fitting is not moving, and ask for the missing step.

### Phase 1: State the requirement, a chain of bones moving along a spline, exportable to Unreal

**Do**
1. Take "a series of connected chain links, following a curve".
2. Rig "this motion and movement using bones so it can be exported to unreal".
3. Reject hand animation as the answer: the author states "The desired motion for the rig is the chain of bones moving along the spline, animating that by hand would be torture and wouldn't look right" (in reply to a commenter, quoted from the retrieved comments).

**Check**
- The bones must travel along the spline and the result must export to Unreal. No export test is stated, because no working rig is stated.

**Why**
The requirement is procedural motion (bones following a curve) that survives export. Hand-keyed motion fails both halves: it is slow to make and it does not look like chain travel. The export requirement is what rules out Blender-only tricks that do not bake to bones.

### Phase 2: Record the two failed attempts exactly as stated

**Do**
1. SplineIK: "I have tried using SplineIK". The author states the paradox that motivates the post: "Spline IK lets you fit bones to the curve, so why does it not let you MOVE THEM ALONG THE SAME CURVE???"
2. Empties with Follow Path plus Copy Location and Track To: "I even tried adding empties, giving them a follow path modifier, offsetting them a fixed amount on the curve, adding bones and giving those a copy location and track to looking at the next empty in the array. but that didnt work because the offset value on the follow path modifier is relative. Any adjustment of the curve means all the math becomes wrong and must be redone."

**Check**
- The Follow Path failure has a named cause: relative offsets, so every curve adjustment invalidates the math. The SplineIK failure has no named cause beyond the author's question; do not invent one.

**Why**
The two attempts fail differently: SplineIK fits but (per the author) does not travel, and Follow Path travels but breaks on curve edits because its offsets are relative. Naming the different failure causes is what keeps the next attempt from repeating the wrong one.

### Phase 3: Record the untested idea and the commenter suggestions, all unverified

**Do**
1. Record the author's untested idea: "i have not tried instancing segments along the curve, moving them with a value and attaching bones to them procedurally which might work but boy is that a lot of extra steps for something which should be simple." Commenter Nexatic replies "I've done it the instancing way but it was annoying tbf, so if anyone has a better method that would be helpful." No instancing steps are given by either.
2. Record commenter ardenIsley's Action Constraint proposal, as a proposal: create a rig, animate it, bake the animation to keyframes in a new Action, add the baked Action to an Action Constraint controlled by a separate bone, animate that controller bone from point A to point B, export. The commenter adds the caveat that regular baking for complex motion, "especially along a Spline", did not work for them in Blender-to-Unreal workflows, and that they have not exported custom mech rigs for a while. No result for this chain is stated.
3. Record commenter llamacek's intermediary-mesh proposal only as far as the retrieved text goes: an intermediary mesh with a Follow Curve modifier (the commenter's wording, with a question mark after "follow curve") and a shape key to displace it along the curve, with each bone following that mesh via constraints, Copy Location and Track To toward the next point, plus an additional tail bone, and a warning that moving the follower mesh manually distorts the result because the origin must stay stationary, hence the shape key. The retrieved comment body is truncated at 800 characters by the fetch script, mid-sentence ("moves it forward on "), so the rest of the proposal, including the shape-key setup, is unknown and is not claimed here.

**Check**
- None of the three (instancing, Action Constraint bake, intermediary mesh) is stated as tried or working for this chain. The check for each is absent, and the audit must not present any of them as the answer.

**Why**
A question post's value is the exact failure record, not a borrowed solution. The three suggestions point at three different mechanisms (procedural instancing, baked-action control, intermediary-mesh following), and collapsing them into one "answer" would invent the verification none of them has.

### The human method, distilled

1. **Name the paradox.** SplineIK fits bones to a curve; moving them along it is the missing step, and the author asks why.
2. **Name the failure cause when you know it.** Relative Follow Path offsets break on curve edits; that cause is stated, the SplineIK cause is not.
3. **Do not hand-animate procedural motion.** Torture to make, wrong-looking when done, per the author.
4. **Keep suggestions labeled as suggestions.** Three mechanisms are proposed, none verified for this chain.

**Depth status:** DEPTH-LIMITED. A question post plus 6 comments, no working rig, no parameters, one comment truncated mid-sentence, and the clip was not frame-reviewed. Report only, no skill: there is no extractable workflow, and padding the suggestions into a skill would present unverified proposals as a working method. Gap note: this is mechanical chain rigging for Unreal export. It is not skinning, retargeting, or character rigging, and it does not touch the P1 rigging gap beyond the shared word "rigging" and the shared export problem.

## 7. "I've had this idea for about 30 years. This is the latest version: a browser world builder driven by procedural simulation" (miniMassif)

Source: https://v.redd.it/rz5ajqyev15i1 | r/proceduralgeneration post 1yalloe (score 62, 8 comments, 8 retrieved) | Posted 2026-12-01 20:39 ET | Creator: miniMassif | Duration: not stated in the scan output

Tools used: miniMassif (the author's browser world builder, no engine, language, or library named), real elevation data (source not named), a desktop beta in Chrome or Edge (minimassif.com/beta link in the post, not opened). No tool, parameter, or performance figure is stated.

This audit reconstructs the stated simulation idea from the author's full post text (about 600 characters) and all 8 retrieved comments, which add only the in-app film camera detail (Phase 2) and general praise. The video clip itself was not frame-reviewed. The video's core method is: simulate the land, do not paint it, and re-simulate whenever the user sculpts, so the world stays consistent with its own shape.

### Phase 1: Generate terrain, then derive water from the shape of the land

**Do**
1. Generate terrain, or load it "from real elevation data" (source unnamed).
2. Work out "drainage, rivers and erosion" from the shape of the land. The author: "The land is not painted by hand: it is simulated. Terrain is generated or loaded from real elevation data, then drainage, rivers and erosion are worked out from the shape of the land."

**Check**
- Rivers and erosion must follow the terrain shape, not a painted overlay. No simulation parameter, grid size, or check is stated.

**Why**
Deriving water from shape is what makes the world self-consistent: a river that follows the terrain cannot contradict the terrain, because the terrain is its input.

### Phase 2: Re-simulate on every sculpt, film with the in-app camera

**Do**
1. When the user sculpts, run the simulation again: "When you sculpt, the simulation runs again, so the world stays consistent with whatever you just did to it."
2. Film with the camera built into the app. The author, in the comments: "every shot in the videos was flown with the film camera that is built into the app, the same one you see in the editor." A YouTube playlist of four videos is linked in the same comment (not opened in this run).

**Check**
- After a sculpt, drainage, rivers, and erosion must reflect the new shape. No re-simulation time, resolution, or failure case is stated.

**Why**
Re-simulation on sculpt is the consistency guarantee: the world never holds a stale river for a changed hillside. Filming with the same camera as the editor is the honesty check: the footage is the app, not a separate render.

### The human method, distilled

1. **Simulate, do not paint.** Terrain shape is the input; drainage, rivers, and erosion are derived.
2. **Re-simulate on every edit.** Consistency is maintained by re-running, not by patching.
3. **Show it with the tool's own camera.** Editor camera and film camera are the same camera.

**Depth status:** DEPTH-LIMITED. A 600-character post plus 8 comments, no engine, language, simulation parameter, elevation source, or performance figure, and the clip was not frame-reviewed. Report only, no skill: the idea is stated, the implementation is not, and a skill would have to invent the simulation the author did not describe.

## 8. "Floating Point Errors in Planet Quadtree LOD Terrain Generation" (Clear-Practice4180)

Source: https://v.redd.it/orlu54vhl65i1 | r/proceduralgeneration post 1yb4zwo (score 57, 12 comments, 12 retrieved) | Posted 2026-12-02 12:36 ET | Creator: Clear-Practice4180 | Duration: not stated in the scan output

Tools used: OpenGL, double-precision calculation, quadtree LOD terrain, based on Sebastian Lague's tutorial (author: "I was sort of just copying off of Sebastian Lague's tutorial and translating it into OpenGL until I started modifying the code myself"). No OpenGL version, planet radius, quadtree depth, or shader code is stated in the post. A screenshot link (i.redd.it) is in the post, not opened in this run.

This audit reconstructs a precision question and its commenter-derived fix from the author's full post text and all 12 retrieved comments. The fix below is commenter-proposed and author-confirmed in outline, not a full workflow, and the exact shader code is not in the evidence. The video clip itself was not frame-reviewed. The video's core method, as a question, is: find where double precision is lost when a unit cube is normalized and scaled to planet size, and move the double calculation to where the loss happens.

### Phase 1: State the suspected loss, normalizing a unit cube to tiny fractions

**Do**
1. Build planet terrain as a quadtree LOD mesh from a cube, in double precision, rendering relative to the camera position. The author: "All of the calculations are done in double precision and the planet renders relative to the cameras position."
2. Diagnose the suspected loss: "while constructing the mesh for the faces it normalizes a unit cube which downscales all the positions of the vertices to very, very small fractions. In the video I get within a meter of the planet but in actuality the actual distance between the vertices before matrix scaling is to the millionths place in decimals."

**Check**
- The check is the author's own observation at close range: within a meter of the planet, the mesh breaks down. A screenshot is linked but not opened; no check beyond the author's description is claimed.

**Why**
Normalizing first and scaling later puts the precision where it is not needed (tiny unit-cube fractions) and loses it where it is (planet-scale vertex positions). The author's diagnosis names the order of operations, not the use of doubles, as the suspect.

### Phase 2: Apply the commenter fixes, as proposed and as the author reports them

**Do**
1. Record the highest-scored commenter fix (Fresh-Daikon-9408, score 10), as proposed: the precision is lost when vertices enter the buffer as floats, because a float on the unit sphere steps by about 6e-8, which at Earth radius is around 0.4 m, before the GPU does anything, so a floating origin does not help on its own. The proposed fix: compute each chunk in double, `p = normalize(cubePoint) * (radius + height)`, store `float(p - chunkCenter)`, give each chunk its own origin for sub-mm precision up close, use a model matrix with no scale and only a translation of `chunkCenter - cameraPos` done in double and cast at the end. Also check shaders for rebuilt world positions. This is the commenter's proposal, quoted in substance; the code line is the commenter's, not the author's.
2. Record the second proposed fix (parrin): do not add the scale at the normalize stage, because normalizing a very large vector loses precision in the squared terms even in doubles; keep the point on the unit sphere (length 1), then scale by the planet radius. The author replies "im already doing this", so this fix was already in place and is not the change that fixed the author's case.
3. Record the author's reported fix, in his own words: "I just did the calculations as doubles inside of the vertex shader and then converted them to floats to transfer to the fragment shader. Works better than i could have imagined now". In a second reply he states he "just sent the matrices to the fragment shader as double matrices and did the resize calculations in there then converted them to floats for the fragment shader." No shader code is in the evidence; do not reconstruct it.
4. Record the floating-origin suggestions as unadopted alternatives: rean2 proposes snapping the camera back to 0,0,0 and moving the world with it; iku_19 proposes fixing the camera viewport at 0,0,0, moving the universe around it, and scaling up units. The author does not state adopting either; the chunk-center fix in step 1 already contains a camera-relative translation, and the author's stated fix is the vertex-shader doubles in step 3.

**Check**
- The author's check is his own report that the vertex-shader doubles version "works better than i could have imagined now". No measurement, screenshot comparison, or code diff is in the evidence. The chunk-center proposal's sub-mm claim is the commenter's, not a measured result in this thread.

**Why**
Precision is lost at a specific transfer (doubles to float buffer, or normalize-then-scale), so the fix belongs at that transfer, not as a blanket "use more doubles". The author's own replies show he already used doubles everywhere ("Every single calculation is in doubles", "im already doing this"), which is why the fix was moving the double calculation into the vertex shader, not adding doubles.

### The human method, distilled

1. **Find the transfer where precision dies.** Doubles everywhere did not save the mesh; the loss was at normalization, scaling, and buffer upload.
2. **Do not scale, then normalize.** Keep the unit sphere a unit sphere, scale after, per the commenter the author says he already followed.
3. **Compute in doubles where the GPU needs them, convert where it does not.** Vertex-shader doubles, float transfer to the fragment shader, is the author's reported fix.
4. **Report the fix in the author's words, with no code invented.** The shader code is not in the thread, and this audit does not reconstruct it.

**Depth status:** DEPTH-LIMITED. A question post plus 12 comments, no shader code, no planet radius or quadtree depth, and the clip was not frame-reviewed. Report only, no skill: the fix is a commenter-derived, author-confirmed outline for an OpenGL quadtree system, and the existing planet skills in the library cover different engines and different techniques (Unity burst terrain, Godot SDF planets, clippmap geometry). Expanding one of them with this outline would mix an unverified-by-code fix into a verified workflow.

## Have vs need: Aegis (primary)

Repo evidence is the 2026-09-26 audit inventory in `references/aegis-pipeline-inventory.md`. A tool is HAVE only with that evidence; everything else is NEED until verified against the repo tree.

| Tool/stage | Found in (video) | Status | Repo evidence | Recommendation |
|---|---|---|---|---|
| Image-to-3D generation (TRELLIS-2) plus mesh weld, LOD, UV, baking | Audit 1 (Tripo Smart Mesh, Smart UV, Texture) | PARTIAL | HAVE: TRELLIS-2 generation, weld, LODs, xatlas UV, OptiX baking in trellis-pipe; no Tripo route | Watchlist: Tripo is a vendor alternative to TRELLIS-2, not a foundry replacement; the all-inside-one-tool lesson (mesh, UV, texture, rig in one pass) is the transferable part for the intake stage |
| Rigging / skinning / animation retarget | Audit 1 (Tripo Rig for Unreal Mannequin, default mannequin animations); Audit 6 (Blender chain rig question, unsolved) | NEED | NEED verified absent; P1 gap; fix artifact prepared, unlanded | Adopt now (prepared fix): audit 1 is new evidence for the Tripo P2.0 route in the fix artifact; audit 6 adds nothing to it (mechanical, unsolved) |
| Production conversion (retopo, UV, rig, LOD, compression) | Audit 1 (retopo explicitly undone, 16k tris) | NEED | No production-conversion stage in the foundry inventory; P1-adjacent for Aegis via the retopo/LOD steps it does have separately | Backlog: the 16k-tris, quad-major, retopo-owed case is the exact input a conversion stage would take; no new tool named |
| Per-asset performance budgets | Audit 3 (sim/render budgets, not asset budgets) | NEED | NEED verified absent; P1 gap; fix artifact prepared, unlanded | Backlog: audit 3's reporting shape (hardware, zoom, cap, worst case) is a model for how a budget should be reported, but it budgets a sim, not assets |
| Mesh refinement with deviation metrics | Audit 4 (clean/normalize, decimation in a clip title only) | NEED | NEED verified absent; P1 gap; fix artifact prepared, unlanded | Skip this run: no deviation metric, flatten, or sharpen evidence |
| AI-vendor acceptance spec | Audit 1 (informal bake-off across methods); Audit 2 (one-line AI disclosure) | NEED | NEED verified absent; P1 gap; fix artifact prepared, unlanded | Backlog: audit 1's visible failure (stock walk) is the kind of named failure a spec would gate on; no written spec exists |
| MCP-driven DCC loop | None | NEED | P2 gap, no fix artifact | Skip this run: no MCP evidence |
| Engine import validation gate | None (audit 6 is a rig export question, not a gate) | NEED | NEED verified absent; P1 gap; fix artifact prepared, unlanded | Skip this run |
| Mesh compression + virtual-texture output | None | NEED | NEED verified absent; P1 gap; fix artifact prepared, unlanded | Skip this run |
| Deterministic sim + hash-tested mirror | Audit 3 (C++ GDExtension, GDScript mirror, hash tests) | PARTIAL | HAVE: deterministic Rust zone sim with Q16.16 fixed point, but no Godot GDExtension crowd sim | Watchlist: the bit-for-bit mirror plus hash-test pattern transfers to any native sim with a script mirror; the Godot crowd sim itself is not an Aegis (Rust/UE) component |
| Procedural nature rendering (grass, trees, stones, clouds) | Audit 2 (Rust/wgpu/WGSL, compute, indirect draws) | NEED | No wgpu/Rust nature-rendering stage in the inventory; Aegis presentation is a Vite/React lore atlas plus UE5 in a separate repo | Watchlist: the hash-rebuild, one-dispatch, and cached-sky patterns are engine-level techniques, not foundry stages; relevant only if Aegis ever renders nature in-engine |
| Single-photo ML rebuild + scatter | Audit 4 (unnamed ML models, Houdini scatter) | PARTIAL | HAVE: TRELLIS-2 image-to-3D and intake stages; no single-photo collection workflow, no vertex-attribute VRAM workaround | Watchlist: the vertex-colour/attribute workaround for 700 textures is a render-budget technique, not an intake stage |
| Simulation-to-shader transfer (CFD fields to emission) | Audit 5 (OpenFOAM to Blender, 16-bit) | NEED | No CFD or field-transfer stage in the inventory | Skip: cinematics-only pattern, no Aegis use stated; the 16-bit field-transfer idea is noted in the skill, not adopted |
| Browser simulation world builder | Audit 7 (miniMassif, no implementation detail) | NEED | No world-builder stage in the inventory | Skip: idea only, no implementation to adopt |

## Have vs need: 2d3d

Repo evidence is the 2026-09-26 audit/roadmap inventory in `references/2d3d-pipeline-inventory.md` (Godot 4.7.2, Mobile renderer, Jolt).

| Tool/stage | Found in (video) | Status | Repo evidence | Recommendation |
|---|---|---|---|---|
| Production-conversion stage (retopo, one UV set, baked normals, rig, LOD, compression) | Audit 1 (Smart UV, Texture, Rig inside Tripo; retopo undone) | NEED | NEED verified absent; P1 gap, roadmap rec 20; fix artifact prepared, unlanded | Adopt now (prepared fix): audit 1 is the closest field evidence yet for the stage's input (generated mesh, 16k tris, quad-major) and its missing step (retopo) |
| Asset import validation gate (naming, dims, pivots, frame-manifest, provenance) | None | NEED | NEED verified absent; P1 gap, roadmap rec 9; fix artifact prepared, unlanded | Skip this run |
| Written art bible (pillars, palette, silhouette, toon law) | None | NEED | NEED verified absent; P1 gap, roadmap rec 2; fix artifact prepared, unlanded | Skip this run |
| Procedural texture generation | Audit 2 (triplanar stone material, moss rule) | PARTIAL | HAVE: procedural texture generator (`pipeline/proc/make_textures.py`, seeded) | Watchlist: the moss-on-upward-and-weather-facing rule is a material-authoring rule the seeded generator could adopt; no tool to adopt |
| Crowd sim (Godot, deterministic) | Audit 3 (GDExtension, 200k) | NEED | No crowd-sim stage in the inventory; 2d3d is a 2D-to-3D side-scroller, not a mass-defense game | Skip: scale and genre do not match; the fixed-tick determinism pattern is noted, not adopted |
| Pixel-art water / shader look | Audit 1 (character, not environment); no 2d3d water evidence this run | NEED | No evidence in this run | Skip this run |

## Have vs need: Desktop City

Repo evidence is the 2026-09-27 inventory in `references/desktop-city-pipeline-inventory.md` (Godot 4.7.2, standalone Blender sprite pipeline, deliberately independent of Aegis).

| Tool/stage | Found in (video) | Status | Repo evidence | Recommendation |
|---|---|---|---|---|
| Shader-driven skyline fill | None | NEED | NEED verified absent; P1 gap; fix artifact prepared, unlanded | Skip this run: audit 2's trees and stones are not skyline fill |
| Procedural city/world generation | Audit 7 (miniMassif simulation world builder, idea only); Audit 2 (procedural nature, different engine) | NEED | HAVE: procedural authoring (`tools/procedural_art.py`, building families, facade parts, street kit) for sprites, not a simulation world builder | Skip: miniMassif has no implementation detail; audit 2's Rust/wgpu stack does not transfer to the Godot sprite pipeline |
| Procedural nature (trees, stones) | Audit 2 (space colonization, displaced-sphere stones) | PARTIAL | HAVE: `tools/city_trees.py` and procedural art tools; own trees exist | Watchlist: the lobe-silhouette clustering rule and the fractured-stone normal rule are authoring rules, not tools; no adoption |
| AI-vendor acceptance spec per asset class | Audit 1 (informal bake-off) | NEED | No written spec; PRD requires execution plus visual review and human approval | Skip: no written spec evidence |
| Retopology / rigging / 3D collision | Audit 1, Audit 6 | NEED | By-design absence: not needed for fixed-view sprites; animated subjects rig only what exported clips use | Skip: correctly out of scope for static buildings |

## Have vs need: Solarempire

Repo evidence is the 2026-09-27 inventory in `references/solarempire-pipeline-inventory.md` (Godot 4.7.x direction, asset pipeline with retopo, rig, UV, bake, LOD stages).

| Tool/stage | Found in (video) | Status | Repo evidence | Recommendation |
|---|---|---|---|---|
| Rigging stage | Audit 1 (Tripo rig for Unreal Mannequin) | HAVE | HAVE: rigging stage present (`stages/rig.py`, `assetpipe/blender/rig.py`), unlike Aegis | Watchlist: Tripo auto-rig is a vendor alternative to the existing Blender rig stage, not a gap; the stock-animation failure in audit 1 is a warning about auto-rig quality, not a reason to replace the stage |
| Production conversion (retopo, UV, rig, LOD) | Audit 1 (Smart UV, Rig, retopo undone) | HAVE | HAVE: full pipeline (audit, prepare, segment, retopo, match_camera, texture, finish, compare) with per-class export profiles | Watchlist: audit 1's retopo-owed 16k mesh is the input the existing retopo stage is built to take; no change |
| Godot import validation gate + re-measured export budgets | None | NEED | NEED verified absent; P1 gap; fix artifact prepared, unlanded; budgets are oracle budgets pending a real Godot importer | Skip this run: audit 3 is a Godot sim, not an import gate or a budget measurement |
| AI-vendor acceptance spec | Audit 1 (informal bake-off) | NEED | No spec beyond the concept-PNG-as-authority convention | Backlog: the concept-sheet-as-authority convention in Solarempire is the same shape as audit 1's turn sheet; the turn-sheet discipline (sheet controls the build) is worth noting for the spec, no written spec exists |
| Crowd / flow-field sim | Audit 3 | NEED | No crowd stage in the inventory | Skip: space-game scope, no crowd use stated |
| Planet-scale precision (doubles, chunk origins) | Audit 8 (OpenGL quadtree, vertex-shader doubles) | NEED | No planet-terrain stage in the inventory; spacecraft QA exists, not terrain | Watchlist: the chunk-center plus camera-relative translation pattern is recorded in the report; no adoption, different engine and no code |

## Watchlist trending

## Watchlist trending
- Tripo Smart Mesh P2.0 (multi-view to 3D + Tripo rigging) (first seen 2026-09-28, status BACKLOGGED; seen again 2026-09-28, 2026-10-07, 2026-10-27, 2026-11-04, 2026-11-05, 2026-11-06, 2026-11-09, 2026-12-03) **TRENDING**

Note on the trending run: the first `trend_watchlist.py` invocation in this run passed generic terms ("Blender", "Houdini", "WebGPU") and the script's token-overlap matching annotated dozens of unrelated rows with "seen again 2026-12-03". That annotation was wrong, so the watchlist was restored from the pre-run snapshot and the script was re-run with only the exact tool name "Tripo Smart Mesh P2.0", which matched only that row (verified by diff). The snippet above is the corrected run, pasted verbatim. The other apparent matches from the first run are NOT genuine reappearances and are recorded here so they are not counted later: "MCP servers driving Blender/Unreal" (no MCP in any audit today), every Blender-named row (Blender is named in audits 5 and 6 as a host app, not as any of those specific tools), every Houdini-named row (Houdini is named in audit 4 only, for scatter and normalization, not for any of those specific tools), every WebGPU-named row (WebGPU is audit 2's runtime, not any of those specific WebGPU tools), the Unity flow-field row (audit 3 is Godot, not Unity, and a different implementation), and the Gaussian-splatting review-flywheel row (audit 4 uses a splat as a publish format, not as a review preview). The Tripo annotation IS genuine: audit 1 uses Smart Mesh plus Rig for Unreal Mannequin, the same rigging workflow the row describes, unlike the earlier Tripo image-to-3D-only mentions already distinguished on that row.

New watchlist additions (append-only, genuinely new tools, none previously listed):

- Uverse / Rust wgpu WGSL procedural wildlands (audit 2): compute plus indirect-draw grass rebuilt from stable hashes, space-colonization trees with eight-view imposter LOD, cached 4096x1280 8x4-tile raymarched sky.
- OpenFOAM compressible-flow to Blender emission transfer (audit 5): 2D axisymmetric Mach 6 sim, 16-bit temperature/density images, temperature-driven emission and colour ramp, artistic colours with real shape and brightness.
- miniMassif browser simulation world builder (audit 7): terrain from generation or real elevation data, drainage/rivers/erosion derived from land shape, re-simulation on sculpt, in-app film camera. Idea only, no implementation detail.
- Borrowed Matter single-photo collection plus Houdini growth scatter (audit 4): 682 objects rebuilt from single phone photos with unnamed ML models (four views, then mesh), log-scale height mapping, about 30,000 instances in photo-date order, albedo in vertex colours and metallic/roughness in a second vertex attribute to fit VRAM, Redshift proxies.
- Godot GDExtension deterministic flow-field crowd sim (audit 3): C++ sim with GDScript bit-for-bit mirror and hash tests, 16 px spatial grid, 32 px flow field, MultiMesh render with shape LOD by zoom, 200k enemies at 5.5 to 6.6 ms per tick on named best-case hardware, real-game cap 25k. Distinct from the Unity flow-field row and the three.js sim/render-split row.

## Gap recommendations

1. **Land the prepared Tripo P2.0 rigging fix for Aegis, using audit 1 as its field evidence.** What it replaces or unblocks: the absent rigging/skinning/retarget stage in trellis-pipe, which currently forces every generated character to arrive unrigged. Concrete next step: attach audit 1 (turn sheet, Smart Mesh, Smart UV, Texture, Rig for Unreal Mannequin, 16k tris, stock-animation failure, retopo owed) to the existing fix artifact `aegis-pipeline/rigging-stage-design.md` as the worked example, and keep the retopology step as an explicit owed step in the stage, not an assumed one.
2. **Land the prepared 2d3d production-conversion stage, using audit 1 as its input example.** What it replaces or unblocks: the missing retopo/UV/rig/LOD/compression stage at the M2 bake-off, which currently leaves generated meshes unconverted. Concrete next step: use audit 1's 16k-tri, quad-major, Smart-UV mesh as the stage's test input shape, with retopology as the stage's first operation and the existing Smart UV result as the check it must preserve.
3. **Adopt audit 3's benchmark-reporting shape for the prepared Aegis per-asset performance budgets.** What it replaces or unblocks: nothing directly, since audit 3 budgets a sim, not assets; but the prepared `aegis-pipeline/perf-budgets.md` currently carries proposed numbers awaiting calibration. Concrete next step: require every budget entry to carry the four fields audit 3 carries (named hardware plus best-case disclaimer, cost by view/zoom condition, worst case named, and real cap stated separately from the limit probe), and mark any entry missing one as uncalibrated.
4. **Keep the vertex-attribute VRAM workaround (audit 4) on the watchlist for Aegis review rendering, do not adopt it.** What it would unblock: rendering scenes with hundreds of unique textures that do not fit in VRAM. Concrete next step: none this run; the technique trades texture detail for vertex data with no measured figures, and the foundry's review stage has no stated VRAM problem. Revisit only if a review render hits the same 700-texture wall.
5. **Do not build anything from audits 6, 7, or 8 this run.** Audit 6 is an unsolved question with three unverified suggestions; audit 7 is an idea with no implementation; audit 8 is a commenter-derived fix outline with no shader code. The concrete next step for all three is the same: wait for a verified workflow post, and do not let the suggestions enter a skill or a repo stage until one exists.

## Explicit non-goals

- Tools found but correctly skipped, with one-line reasons: the alterproduct soft-body sewing post (1ya4hrz) and the Claude/Brennglas MCP post (1ya6ld6) were already deeply analyzed on 2026-12-02 as audits 2 and 4; re-auditing them would duplicate skills. The Realistic Clouds YouTube video (XXuIxMq4NqE) was already deeply analyzed on 2026-12-02 as audit 8. The remaining 31 Reddit posts and 15 YouTube videos were scanned only; no workflow is claimed from a title, snippet, or score alone. The three 429 subreddits (vibecoding, technicalart, 3Dmodeling) may be undercounted; no claim is made about posts that were not returned.
- The llamacek intermediary-mesh suggestion in audit 6 is truncated at 800 characters by the comment fetcher; no claim depends on its missing remainder.
- The Vimeo process clips and the online Gaussian splat in audit 4, the itch.io page in audit 1, the share.uverse.dev demo in audit 2, the minimassif.com beta in audit 7, and the i.redd.it screenshot in audit 8 were not opened (no live browser in this loop); no claim depends on them.
- "Orbit" in audit 2 is quoted as the author wrote it and is not identified further; no MCP or agentic workflow is claimed from that disclosure.
- No Whisper model download, no media download, and no frame review were performed; the depth-escalation allowance of 2 downloads was unused.

## skill_library artifacts

Staged in `~/workspace/video-tooling-scout-public/` (standing pre-approval, Ehsan 2026-10-17; push and verification are part of the same run, see the run log):

- New skill `procgen-worlds/rust-wgpu-procedural-wildlands` (audit 2): Rust/wgpu/WGSL grass, trees, stones, and cached-sky clouds, with the exact shader line, tile sizes, and failure notes.
- New skill `engine-runtime/godot-gdextension-flow-field-crowd-sim` (audit 3): deterministic GDExtension crowd sim with GDScript mirror, grid and flow-field sizes, and the full benchmark table.
- New skill `capture/single-photo-objects-houdini-growth-sculpture` (audit 4): 682 single-photo rebuilds, log-scale height mapping, date-order scatter, and the vertex-attribute VRAM workaround.
- New skill `characters/tripo-smart-mesh-mannequin-character` (audit 1): ChatGPT turn sheet, Tripo Smart Mesh/UV/Texture/Rig, UE5 import, stock-animation failure, retopo owed.
- New skill `simulation-vfx/openfoam-mach6-reentry-blender-emission` (audit 5): OpenFOAM compressible-flow sim, 16-bit field export, temperature-driven emission, and the open realism dispute.
- Audits 6, 7, and 8: report only, no skill. DEPTH-LIMITED audits with no extractable workflow stay in the daily report; padding them into skills would invent the workflows their authors did not share.
- Full report published to `docs/scout-reports/have-vs-need-2026-12-03.md`, skills README grouped table updated, root README skill/category counts updated, and the new watchlist rows synced into the repo mirror's `video-tooling-scout/references/tooling-watchlist.md`.
