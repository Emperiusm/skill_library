# Video tooling scout: have-vs-need — 2026-12-08

Run: daily-video-tooling-scout, Tue 2026-12-08 08:18 ET. Depth mode:
`pre-approved`, max 2 media downloads (enabled by Ehsan 2026-09-27).
Window: last 2 days of Reddit posts (Dec 6–8, 2026); YouTube 14-day
channel window. No live browser used anywhere in this loop.

## Gap alerts

**1. Gaussian-splat proxy-mesh rigging (Blender GeoNodes, points → volume →
mesh) → aegis P1 "Rigging / skinning / animation-retarget stage" — ADJACENT
EVIDENCE ONLY, NOT A FILL.** The top post this run rigs a Gaussian splat
spider in Blender by building a low-resolution proxy mesh from the splat
(points to volume, volume back to mesh, in Geometry Nodes), rigging the
proxy, and parenting the splat to it. That is a rigging pattern for a
representation the foundry does not produce (splats, not meshes), it is
manual (the author had "a spider rig laying around"), it is a WIP, and the
known defect is that the legs update relative to the body position and lag
behind it ("the body moves before the legs do"). It does not supply skinning,
retargeting, or automation, so the P1 gap stands. Audit 1.

**No P1/P2 gap is filled this run.** Explicit non-fills: Wallrus's CLI+MCP
scene interface is agent tooling for a wallpaper engine, not the P2
MCP-driven DCC loop (it drives no DCC); the compositor parallax shader is
not mesh refinement, mesh compression, or a production-conversion stage;
Urbanify generates buildings, not a skyline-fill shader; the H3 dance
comparison is not an import-validation gate or an acceptance spec; the
vibe-coded ComfyUI nodes are not intake wrapping and not an AI-vendor
acceptance spec; Rapier stacking is not a rigging or perf-budget stage.

## Videos scanned

- **Reddit:** 31 video posts across 23 subreddits (unity, unrealengine,
  godot, threejs, GraphicsProgramming, blender, houdini, substance3d,
  photogrammetry, gameassets, topology, aigamedev, comfyui, vibecoding,
  technicalart, proceduralgeneration, vfx, RealTimeVFX, shaders,
  VoxelGameDev, Simulated, 3Dmodeling, gamedev), min score 20, via Arctic
  Shift. 2-day window. Coverage gap: 4 subreddits returned HTTP 429 on the
  scan (unrealengine, topology, vfx, Simulated); their posts are missing
  from this run. No retry was made (429 is a hard stop). The comfyui
  subreddit returned HTTP 422 on the full-post re-fetch; its two audited
  posts are covered by the scan snippets plus comments, and the NVAI post's
  comments were unretrievable (see below).
- **YouTube:** 11 verified channels scanned; 12 videos inside the 14-day
  window. First attempt failed on all 11 channels with SSL
  CERTIFICATE_VERIFY_FAILED (the sandbox egress CA had rotated again: the
  saved copy's fingerprint 65:F3:3D:CF… no longer matched the live CA
  D9:FE:2B:0E…). The current Hatch egress CA was refreshed from
  `/usr/local/share/ca-certificates/hatch-egress-ca.crt` into both yt-dlp
  venv certifi bundles and the saved copy, and the re-scan returned 12
  videos with zero warnings. The same refresh also unblocked YouTube
  captions: the two Olivio Sarikas videos caption-blocked on 2026-12-01
  returned full captions this run.
- **Deeply analyzed:** 8 (the cap). Depth-escalation usage: 0 downloads
  attempted, 0 succeeded, 0 skipped, 0 approval gates hit. No download was
  justified: every YouTube audit had captions, and every Reddit audit is a
  native clip where the tooling signal is in the post text and comments.
  Both allowances were unused.

## Deeply analyzed videos

| # | Title | Creator / channel | URL | Duration | Depth |
|---|-------|-------------------|-----|----------|-------|
| 1 | Procedurally rigging a gaussian splat spider (WIP) | Br4mGunst (r/blender) | https://v.redd.it/3g0drofnn76i1 | native clip | PARTIAL |
| 2 | My desktop wallpaper is a live Three.js scene: raymarched mist, ~375k instanced firs, a day cycle and cursor parallax (open-source engine) | BarracudaNext9842 / joexk1 (r/threejs) | https://v.redd.it/hyn7q17ly46i1 | native clip | PARTIAL |
| 3 | Inspired by Crimson Desert graphics I made my own screen-space parallax shader that gives materials displacement just using the compositor | MindCrafterReddit (r/blender) | https://v.redd.it/e03sx6nj2a6i1 | native clip | PARTIAL |
| 4 | Couldn't resist dancing — MiniMax-H3 Full BF16 Ref2VA + Kijai Sol-Attn BF16 + NVIDIA RTX VSR 2x ULTRA on an RTX 5070 12 GB (3-Way Comparison) | InterestingAd5595 (r/comfyui) | https://v.redd.it/pjr6kdkm236i1 | native clip | PARTIAL |
| 5 | I built a weird physics stacking game in Three.js + Rapier with zero external 3D models (all procedural geometry + canvas textures) | fuzzwaa (r/threejs) | https://v.redd.it/dtq6pmecw06i1 | native clip | PARTIAL |
| 6 | Create a Vines Generator with Geometry Nodes (Blender Tutorial) | Ryan King Art | https://www.youtube.com/watch?v=Ge-t_phusBw | 48:20 | PARTIAL |
| 7 | Urbanify: City Generator for Blender (Product Review) | Ryan King Art | https://www.youtube.com/watch?v=Q9qBiY36wBw | 11:28 | PARTIAL |
| 8 | ChatGPT Built Me a Better ComfyUI + Stop Using Bloated ComfyUI Nodes – Make Your Own | Olivio Sarikas | https://www.youtube.com/watch?v=Rm4btmX9MtM and https://www.youtube.com/watch?v=XAVciuSRUa0 | 5:08 + 6:31 | PARTIAL |

## 1. "Procedurally rigging a gaussian splat spider (WIP)" (Br4mGunst)

Source: https://www.reddit.com/r/blender/comments/1yfg3pr/ | r/blender post 1yfg3pr (score 422, 42 comments; 25 retrieved) | native Reddit clip (not frame-reviewed)

Tools used: Blender; Geometry Nodes (points → volume → mesh); a pre-existing spider rig. No Blender version stated. The workflow "from Houdini" per the author.

This audit reconstructs the exact workflow shown in the video, step by step, so another agent can follow the same process. Every phase has three parts: **Do** (the action), **Check** (how the human verifies it), and **Why** (the principle). The video's core method is: a splat is still just points, so rig a low-resolution proxy mesh built from it and parent the splat to the proxy.

### Phase 1: Build a low-resolution proxy mesh from the splat

**Do**
1. Take the Gaussian splat (points only).
2. In Geometry Nodes, convert points to a volume, then the volume back to a mesh: "I made like a lowres proxy mesh from it (points to volume and from a volume back to mesh in geonodes)".
3. Do all rigging work on that low-resolution mesh.

**Check**
- The proxy must read as the spider's volume at low resolution: it is a stand-in for deformation, not a render mesh. The author repeats the recipe three times in the thread; no voxel size, density, or remesh parameter is stated, so do not invent one.

**Why**
A splat has no surface to skin. The proxy gives the rig something to deform, and the splat inherits the deformation by parenting. The author credits the workflow to Houdini (where the same proxy idea originates); no Houdini step is shown in this post.

### Phase 2: Rig the proxy with an existing spider rig, parent the splat

**Do**
1. Use a spider rig the author already had ("I don't really make tutorials but I also had a spider rig laying around").
2. Parent the Gaussian splat to the rigged low-resolution mesh.
3. Animate walking and jumping on the proxy; the splat follows.

**Check**
- The spider must walk and jump in the clip. The author's own open defect is the check that fails: "the legs update relative to the body position. I couldn't figure it out on how to fix it." Commenter Dantarrion: "it doesn't look realistic. It is noticable that the body moves before the legs do, spiders don't move like that. I guess it's an IK thing, but I've seen people work around it." The author replies "I should look into it!"

**Why**
Parenting transfers motion, not correctness. A leg that follows the body instead of planting to the ground reads as floating, and that is exactly the defect the thread identifies. Procedural in the title means the proxy is generated, not that the rig is generated: no auto-rigging is claimed.

### The human method, distilled
1. **Points are not riggable; a proxy is.** Convert, rig the proxy, parent the splat.
2. **Borrow the rig.** The workflow assumes a rig exists; building one is not part of the evidence.
3. **Legs plant, bodies follow.** If the legs lag the body, the rig is wrong, however good the splat looks.

**Depth status:** PARTIAL (short post text + 25 comments; no frame review; no parameters for the points-to-volume conversion; the rig itself was not described). See gap alert 1: adjacent evidence for the P1 rigging gap, not a fill.

Skill: `characters/gaussian-splat-proxy-mesh-rigging` (new).

## 2. "My desktop wallpaper is a live Three.js scene" — Wallrus (BarracudaNext9842)

Source: https://www.reddit.com/r/threejs/comments/1yf2n8c/ | r/threejs post 1yf2n8c (score 30, 0 comments) | native Reddit clip (not frame-reviewed) | Scenes: https://wallrus.pages.dev | Engine: https://github.com/joexk1/wallrus

Tools used: Wallrus (small Rust engine); Three.js scenes (ES module exporting `setup(ctx)`); WKWebView on macOS, wlr-layer-shell / X11 on Linux. No versions stated.

This audit reconstructs the exact workflow shown in the video, step by step. Every phase has three parts: **Do**, **Check**, and **Why**. The video's core method is: the wallpaper is a window; a Rust engine runs a Three.js scene behind the desktop, and the scene itself is a cheap, capped, LOD-graded forest.

### Phase 1: Run any Three.js scene as the wallpaper

**Do**
1. Write a scene as an ES module exporting `setup(ctx)`.
2. Let Wallrus run it as the desktop wallpaper: a native desktop-level window + WKWebView on macOS, wlr-layer-shell / X11 on Linux.
3. Use the engine's parallax, orbit/WASD fly mode, and hot reload. "It's built for agents (CLI + MCP) as much as humans."

**Check**
- The scene must run behind the desktop, not in a browser window: the engine owns the window level. Hot reload must pick up scene edits without restarting the wallpaper.

**Why**
A wallpaper engine is a host, not a scene. The `setup(ctx)` contract is what makes any scene droppable into it, and the agent interface (CLI + MCP) is stated as a design goal, not demonstrated in the post.

### Phase 2: Build the misty forest scene on a capped budget

**Do**
1. Custom pipeline: cached shadow map, HDR target with MSAA, half-resolution raymarched mist using 3D Perlin-Worley noise and temporal reprojection, then a depth-aware upsample, plus analytic sky and height fog.
2. Draw about 375K trees across three LODs: needle-card meshes up close, sparse cards in the middle, baked 4-angle impostors with normal atlases in the distance.
3. Blend 7 lighting moods through the day cycle, plus a boids flock.

**Check**
- The stated budget is the check: "Runs at a 30 fps cap on an M2 MacBook." A scene that needs more than the cap is not a wallpaper, however pretty. The mist must be half-resolution with temporal reprojection and a depth-aware upsample: that is the author's stated cost control, not an optional polish.

**Why**
A wallpaper renders all day. The cap, the half-resolution mist, and the three-tier LOD (cards → sparse cards → impostors) are what make 375K trees affordable as a background process. This is the same LOD-graded impostor pattern as the 2026-12-07 hash-rebuilt forest audit, at a different scale and with a different budget (30 fps cap on M2, stated, not measured here).

### The human method, distilled
1. **The wallpaper is a window.** Host the scene, don't screenshot it.
2. **Cap everything:** 30 fps, half-resolution mist, three LOD tiers.
3. **Scenes are modules.** `setup(ctx)` in, parallax and hot reload out.

**Depth status:** PARTIAL (full post text, 0 comments; the engine repo and scenes site were not inspected; no frame review; the 30 fps figure is the author's claim, not a measurement). No MCP tooling is demonstrated, so this is not evidence for the P2 MCP-driven DCC gap.

Skill: `engine-runtime/wallrus-live-wallpaper-threejs` (new).

## 3. "Screen-space parallax shader … just using the compositor" (MindCrafterReddit)

Source: https://www.reddit.com/r/blender/comments/1yfq4r1/ | r/blender post 1yfq4r1 (score 332, 29 comments; 25 retrieved) | native Reddit clip (not frame-reviewed)

Tools used: Blender (shader + compositor); displacement map; view-vector AOV passes. No Blender version stated. The author is inspired by Crimson Desert graphics.

This audit reconstructs the exact workflow shown in the video, step by step. Every phase has three parts: **Do**, **Check**, and **Why**. The video's core method is: keep the geometry flat (a single plane, 2 triangles, per commenter CookieArtzz), and fake the displacement in the compositor from a displacement map and view vectors passed as AOVs.

### Phase 1: Pass the displacement map and view vectors out of the shader as AOVs

**Do**
1. In the material shader, pass the displacement map and "some view-vectors from the shaders as AOV passes" (author, post text).
2. Render the flat geometry normally; the depth effect is "completely done in post-processing" (commenter CookieArtzz, uncontradicted).

**Check**
- The geometry stays flat: "I think this is just a single plane, 2 triangles" (CookieArtzz). If the mesh has real displacement, this is not the workflow. The AOVs must carry both the height map and the view vectors, or the compositor has nothing to raymarch against.

**Why**
Doing it in the compositor means one setup serves every material: "Beats wiring parallax node groups into every material" (commenter Tall_Government_1530). The shader's job is reduced to exporting data; the effect lives downstream.

### Phase 2: Raymarch in the compositor, nested, and offset the pixels

**Do**
1. In the compositor, "do some simple nested raymarching math … to offset the pixels" from the displacement map and view vectors (author).
2. Render "some optimized self shadows" in the same pass (author: "It also lets me render some optimized self shadows as well"). Commenter afsdel asked how the self shadows are done; no answer in the retrieved comments.

**Check**
- Camera movement must slide and stretch the flat surface so it reads as 3D bumps (author's own ELI5 in comments: "We give the computer a secret map showing which parts are 'high' and 'low.' When you move the camera, the computer just slides and stretches the flat sticker around based on that map."). Commenter Shot-War4037: "That looks pretty stable too. Even crimson desert has slipping at hard angles." Stability at hard angles is the quality bar the author is judged against, not a measured result.
- The known failure mode is occlusion: "How do you deal with the stuff behind the shifted pixels that was occluded in render but now should be visible?" (commenter Ok_Access7385). The author: "That is the main limitation right now, I am trying a few different things to fix that." Clipping is handled crudely in the demo: "It has clipping too, I just scale the image to crop out the clipped areas lol" (author).

**Why**
Parallax by pixel offset can only move what was rendered. Newly revealed pixels behind a shifted edge were never drawn, so occlusion is the structural limit of the whole approach, and the author's crop-out-the-clipping fix is a demo workaround, not a solution.

### Phase 3: Wait for the breakdown; no benchmarks yet

**Do**
1. Do not treat this audit as the full recipe: the author promises a breakdown ("Coming soon :)", "Yeah I am cleaning it up and fixing some issues, I'll publish it soon :)") and a tutorial was requested repeatedly (commenters Atari323, The0neWhoKnock5).
2. Note the performance claim as unmeasured: "performance is incredible so far, havent properly done any benchmarks yet though" (author, in reply to diiscotheque).

**Check**
- "Incredible" with no benchmark is not a number. The audit records the claim and the absence of measurement together.

**Why**
A compositor effect that is fast on one material and slow on a full scene is a different tool. Until the breakdown and a benchmark exist, this is a demonstrated technique with a named limitation, not an adoptable stage.

### The human method, distilled
1. **Flat geometry, post-processed depth.** One plane, AOVs out, raymarch in the compositor.
2. **One setup for every material.** No per-material parallax node groups.
3. **Occlusion is the limit.** Cropping the clipped areas is the demo fix; the real fix is pending.

**Depth status:** PARTIAL (full post text + 25 comments; no frame review; no node names, no raymarch step counts, no benchmarks; breakdown promised, not published). Distinct from the existing SPOM and per-pixel parallax watchlist rows: this is compositor + AOV + nested raymarching, not shell raymarching or a normal-map-only input.

Skill: `materials-shaders/screen-space-parallax-compositor-aov` (new).

## 4. "Couldn't resist dancing" — MiniMax H3 Ref2VA 3-way comparison (InterestingAd5595)

Source: https://www.reddit.com/r/comfyui/comments/1yewcre/ | r/comfyui post 1yewcre (score 35, 12 comments) | native Reddit clip (not frame-reviewed) | Full post text unretrievable: the comfyui full-post re-fetch returned HTTP 422. The scan snippet (300 characters) and 12 comments are the evidence.

Tools used: MiniMax H3 Full BF16 Ref2VA; 8-step 768p BF16 Turbo LoRA; Kijai Sol-Attn Pure BF16; NVIDIA RTX Video Super Resolution (VSR) 2x ULTRA. Hardware: RTX 5070 12 GB. Motion reference by @JunjunAi123 on X. No ComfyUI version stated; no workflow JSON was shared (commenters ask; the author: "there is no workflow. i'm building my own studio").

This audit reconstructs the comparison as stated, step by step. Every phase has three parts: **Do**, **Check**, and **Why**. The video's core method is: one dance reference, three render paths, judged side by side.

### Phase 1: Run the center path at the stated settings

**Do**
1. Center: MiniMax H3 Full BF16 Ref2VA at 768x1344, 10.12 s / 243 frames, + 8-step 768p BF16 Turbo LoRA + Kijai Sol-Attn Pure BF16 with `use_tma=False`, `tau=0.9`, dense first 2 and final step.
2. Denoise time: 24.44 minutes, "down from 3…" (scan snippet truncates here; the full figure was not retrievable, so do not complete it).

**Check**
- The Sol-Attn dense settings are the detail commenters pin down: "in the sol-attan node theres dense settings he did 0-2,-1... which means the first 2 and last step are dense" (commenter Lucky_Feedback9915). Whether Sol-Attn kept the same detail as dense was asked (commenter adriand152) and not answered in the retrieved comments.

**Why**
Sparse attention is the cost control; dense first/last steps are the quality guard. The comparison exists to show whether that trade holds on a dance, which is a hard motion case.

### Phase 2: Upscale with NVIDIA RTX VSR 2x ULTRA, and compare three ways

**Do**
1. Apply NVIDIA RTX VSR 2x ULTRA (title). Which of the three ways carries the VSR pass, and what the other two ways are, is NOT stated in the retrievable evidence: the scan snippet covers only the center path, and the post body was unretrievable. Do not invent the left/right configurations.
2. Judge the three outputs side by side on the same dance reference.

**Check**
- Commenters judge workflow-sharability, not just looks: "no workflow, no party" (commenter D3luX82, 8 upvotes); "Uploading workflows is a recommend custom here" (commenter FinAdda). The author's answer is that there is no workflow to upload: a private studio, not a ComfyUI graph.

**Why**
A comparison without a shared workflow is a benchmark, not a recipe. Its value is the stated center-path settings and the Sol-Attn dense-step finding, not a reusable graph.

### The human method, distilled
1. **One reference, three paths.** The dance is the constant; the pipeline varies.
2. **Sparse, except at the ends.** Dense first 2 and final steps guard the Sol-Attn trade.
3. **No workflow, no adoption.** A private studio's settings can inform, not transfer.

**Depth status:** PARTIAL (scan snippet + 12 comments; full post text unretrievable, HTTP 422; left/right path configurations unknown; no frame review; no workflow JSON). No skill: a benchmark comparison with no shared workflow is not an executable workflow; padding it into `skills/` would violate the depth-calibration gate. The settings are recorded here and in the tables.

## 5. "Weird physics stacking game in Three.js + Rapier" (fuzzwaa)

Source: https://www.reddit.com/r/threejs/comments/1yentxu/ | r/threejs post 1yentxu (score 28, 7 comments) | native Reddit clip (not frame-reviewed) | Shipped to iOS via Capacitor.

Tools used: Three.js; Rapier physics; procedural Three.js geometry; 2D canvas textures; Capacitor (iOS ship). No versions stated.

This audit reconstructs the exact workflow shown in the video, step by step. Every phase has three parts: **Do**, **Check**, and **Why**. The video's core method is: build every prop procedurally, collide with compound primitives so edges catch, let settled pieces sleep, and make it look un-plastic with matte materials and soft lighting.

### Phase 1: Build every prop procedurally, no external models

**Do**
1. Build every prop (vintage radio, biplane, pudding, kitchen scale, mug, and more) as procedural Three.js geometry with 2D canvas textures. "zero external 3D models" (title); kept in code "for tiny mobile bundle size and easy animation hooks" (author).
2. Rig the props with moving parts: the vintage radio's handle folds back and its 3-segment antenna telescopes "when heavier stuff lands on it" (author).

**Check**
- The bundle must stay tiny (mobile): procedural code is the size control. Animation hooks must exist in code: a prop whose parts cannot move is a static mesh, not a toy.

**Why**
Procedural props trade authoring time for bundle size and animation control. On mobile, that trade is the point; on desktop it would be a preference.

### Phase 2: Collide with compound primitives, carve the hollow parts

**Do**
1. Use hand-built compound primitives (boxes, cylinders, spheres) "rather than single convex hulls, with simple ones like books and cans kept crisp so edges catch cleanly" (author).
2. Carve a 12-wall hollow collider for the coffee mug "so small things actually plop inside instead of sitting on an invisible lid" (author).

**Check**
- The tower in the clip grows from 2.35 m to 3.40 m "with a cake balanced on top" (commenter Any-Session-737, who asks the collider question the author answers). Edges must catch: a can that slides off a book edge is a collider failure, not a physics failure.
- Small things must land inside the mug, not on its lid: the 12-wall hollow collider is the check.

**Why**
A single convex hull wraps the empty space a mug or a radio handle needs. Compound primitives cost more authoring and buy the edge-catching and hollow behaviour the game is about.

### Phase 3: Let settled pieces sleep, wake them on heavy drops

**Do**
1. Let settled pieces sleep normally in Rapier "so the base doesn't jitter, and wake right back up whenever a heavy drop or late shift disturbs the stack" (author). No sleep-threshold tuning is stated: commenter Any-Session-737 asks "Did you tune the sleep thresholds at all, or did Rapier defaults hold up once the tower gets tall and the contact count climbs?"; the author's retrieved replies do not answer the tuning question, so do not claim defaults or tuned values.

**Check**
- The base must stay calm until a heavy drop wakes it: "Compound primitives plus normal sleep explains why the base stays calm until a heavy drop wakes it" (commenter Any-Session-737). A jittering base is a sleep failure; a stack that never wakes is a wake failure.

**Why**
Sleep is the performance and stability budget for a tall stack: awake contacts scale with the tower, sleeping contacts do not. The game's feel depends on both halves working: calm when settled, collapsible when hit.

### Phase 4: De-plasticize with matte materials and soft light

**Do**
1. "Dropping heavy clearcoat for matte roughness (around 0.45 to 0.8), subtle satin metal, and soft box-room PMREM lighting" (author). "The biggest jump in making it feel less like plastic WebGL" was that change.

**Check**
- The look must read matte, not plastic: roughness 0.45–0.8 is the stated band. A prop outside that band (glossy clearcoat) is the old look.

**Why**
The physics sells the stack; the materials sell the objects. Clearcoat reads as plastic under the same lighting that makes matte roughness read as ceramic, paper, and metal.

### The human method, distilled
1. **Procedural in code, tiny on mobile.** No external models, animation hooks built in.
2. **Compound colliders, hollow where it matters.** Edges catch, mugs hold things.
3. **Sleep the base, wake it with weight.** Calm until disturbed.
4. **Matte over clearcoat.** Roughness 0.45–0.8 plus PMREM is the look.

**Depth status:** PARTIAL (empty post body; 7 comments carrying all parameters; no frame review; sleep-threshold tuning unanswered). Genuine Rapier reappearance (see Watchlist trending): distinct workflow from the 2026-11-10 three.js WebGPU game row.

Skill: `simulation-vfx/threejs-rapier-procedural-stacking-game` (new).

## 6. "Create a Vines Generator with Geometry Nodes" (Ryan King Art)

Source: https://www.youtube.com/watch?v=Ge-t_phusBw | Ryan King Art | 48:20, 176 views | Captions (1,634 segments) + description read firsthand; 12 storyboard frames reviewed. Product files sold separately (Gumroad/Patreon/Superhive); the tutorial rebuilds the generator.

Tools used: Blender Geometry Nodes; a Bézier curve object as the vine path; leaf texture from AmbientCG (LeafSet029) and bark texture from Poly Haven (bark_bluegum); HDRI from Poly Haven (whipple_creek_gazebo). No Blender version stated in the captions retrieved.

This audit reconstructs the exact workflow shown in the video, step by step. Every phase has three parts: **Do**, **Check**, and **Why**. The video's core method is: drive the vine from an editable Bézier curve, scatter low-poly alpha-cut leaves along it, and expose the look as modifier controls (offset, noise, leaf spacing, scale, seeds).

### Phase 1: Prepare low-poly leaf cards from a texture

**Do**
1. Download the leaf set (LeafSet029 from AmbientCG, per the description).
2. Add the leaf objects and scale one down: the captions record "scale this object down, and I'll type a 0.4, just 0.4 … and I'll hit Ctrl A and just apply the scale."
3. Cut around the leaf with the knife tool (K), "a little bit outside of the leaf … keep it low poly, and then also it's going to use the transparency on the edge to make the edge look a bit sharper and crisper."
4. Bend the flat leaf so it is not perfectly flat (side view check in the captions), then separate islands so "each leaf [is] a separate object" (subdivisions set to 1, "pretty low resolution", per the captions).

**Check**
- The leaf must read from the side, not just head-on: a perfectly flat card is the failure the bend fixes. The alpha edge must stay crisp: cutting outside the leaf is what preserves it.

**Why**
Leaves are cards with transparency, not modelled geometry. Low-poly plus alpha is the budget; the bend is what stops the card from reading as paper.

### Phase 2: Drive the vine from an editable Bézier curve

**Do**
1. Add a Bézier curve (Shift+A → Curve), scale it down ("maybe so it's half the size"), and edit its handles: "select the curve handles and you can move them around and scale them and rotate them to place the vines."
2. Extend a vine by selecting an end handle and pressing E to extrude.
3. To add the generator to an existing project: open the product file, File → Append, locate the downloaded folder, and append the generator object (captions).

**Check**
- Handles must move, scale, and rotate the vine in Edit Mode: if the vine only moves as a whole object, the curve drive is not wired. Extruding an end must lengthen the vine along the curve.

**Why**
A curve-driven generator is editable after the fact. The artist places vines by moving handles, not by re-running a generator, and the same object works in any scene by append.

### Phase 3: Expose the look as modifier controls

**Do**
1. Offset: the captions show turning "this offset to something like a 0.02" and turning on absolute offset.
2. Noise: noise strength randomizes vine direction ("if you want to make them more random, you can turn up that noise"), with noise scale, a randomize/seed control ("change that for a seed"), "details one and two for the noise", and a noise distortion value.
3. Leaves: a minimum distance between leaves, a leaf seed ("change the seed of the leaves if you don't like where they are"), and smallest/largest leaf scale values.

**Check**
- Each control must change only its own thing: offset moves the vine off the surface, noise changes direction, leaf seed changes placement, leaf scales change size range. A control that changes two things is miswired.

**Why**
A generator product is its controls. The node graph is the implementation; the offset/noise/leaf controls are what the buyer actually touches, and the tutorial's value is naming them with values (0.02 offset, 0.4 leaf scale).

### Limitation, stated plainly

The Geometry Nodes graph itself is not recoverable from the evidence reviewed: node names are not spoken in the captions (one node-name search across all 1,634 caption segments returned only the Bézier-curve setup), and the 12 storyboard frames are 320 px wide, so node labels are illegible (one frame shows a "Vines Thickness" group box, unreadable beyond the title). No node names are claimed in this audit. A media download with full-resolution frames would add the node graph; none was attempted, because captions were obtainable and the download allowance is reserved for caption-less audits.

### The human method, distilled
1. **Cards, not geometry, for leaves.** Alpha edge, slight bend, low poly.
2. **Curves place vines.** Handles and extrusion, not regeneration.
3. **Controls are the product.** Offset 0.02, noise seed, leaf spacing and scale range.

**Depth status:** PARTIAL (full captions + description + 12 storyboard frames reviewed; node graph illegible at storyboard resolution; product file not inspected).

Skill: `procgen-worlds/vines-generator-geometry-nodes` (new).

## 7. "Urbanify: City Generator for Blender (Product Review)" (Ryan King Art)

Source: https://www.youtube.com/watch?v=Q9qBiY36wBw | Ryan King Art | 11:28, 7,050 views | Captions (402 segments) + description read firsthand. Product: Urbanify, a Geometry Nodes city generator sold on Superhive (affiliate link in the description; the creator sent the reviewer the product). Single Blender file, textures packed in.

Tools used: Blender Geometry Nodes (Urbanify); built-in sky texture for world lighting. No Blender version stated in the captions retrieved. No price is stated in the captions retrieved; do not quote one.

This audit reconstructs the product workflow as reviewed, step by step. Every phase has three parts: **Do**, **Check**, and **Why**. The video's core method is: faces on a ground plane decide building or park; edit the faces and the city rebuilds; tune the mix with modifier controls.

### Phase 1: Start from one file, packed textures, hidden generator assets

**Do**
1. Open the single Blender file: the city generator object plus "all of these hidden assets … all the different individual objects that the Geometry Nodes use to create the city generator."
2. Keep textures packed, or unpack via File → External Data → Unpack Resources (top button creates a `textures` folder beside the file).
3. Use the generator from the modifier panel: "you really don't need any knowledge of Geometry Nodes to use the product" — the Geometry Nodes setup exposes its settings as modifier controls.

**Check**
- The file must generate a city from the generator object alone: hidden assets are the parts library, not separate objects to place. The built-in sky texture must be enabled for the reviewed lighting.

**Why**
A product generator is judged on its controls, not its graph. Packed textures plus one file is the delivery contract; the modifier panel is the interface.

### Phase 2: Edit the city by editing faces

**Do**
1. Wherever there is a face, the generator makes a building or a park area. Select a face and scale it to make that building bigger or smaller.
2. Cut a street with the knife tool (K): click across the ground plane and a street generates there, splitting the buildings.
3. Drag a vertex in vertex-select mode: "the buildings are going to adapt."

**Check**
- Every face must resolve to building or park, never to empty ground: the face layout IS the city plan. A dragged vertex must rebuild the buildings on the changed faces, not leave the old ones floating.

**Why**
Face-driven layout makes city planning a modelling operation, not a parameter. Streets are cuts, not objects, which is why the knife tool is the street tool.

### Phase 3: Tune the mix with modifier controls

**Do**
1. Buildings-to-park ratio: turn it up and more faces become parks (each park differs; one reviewed park has "a cool circular pattern for the roads … or the walkways" plus trees); turn it down for a thicker city of big buildings.
2. Layout seed: change it to re-randomize which faces are buildings or parks.
3. Offset scale: makes buildings slightly bigger or smaller.
4. Building type mix: commercial vs residential on a slider; the reviewer sets "maybe … 0.5 so that we get some residential and some commercial buildings" (residential reads as city apartment complexes with exterior AC units; commercial reads as downtown skyscrapers/offices).
5. Minimum and maximum floors per type; randomized window types; randomized advertisement boards (soda, pizza, and others); AC-unit amount; rooftop extras generated randomly (fans, AC units, water towers). Street poles, light poles, road markings, window blinds, and park walkways/trees are part of the generated detail.

**Check**
- The reviewer notes viewport lag on a large city ("a little bit lagging in the viewport especially when you get a large city because the city is just so detailed") and a draft mode to speed the viewport; use draft/material-preview while editing and turn it off for the rendered view. Detail must survive the zoom: windows, blinds, AC units, and rooftop extras are the close-up check.

**Why**
The mix controls are the art direction: ratio and seed decide the plan, type mix and floors decide the skyline, and the small extras decide whether the city holds up close. Draft mode is the performance control that makes editing a detailed city practical.

### The human method, distilled
1. **Faces are the plan.** Building or park, decided per face.
2. **Streets are cuts.** Knife tool, not street objects.
3. **Mix, seed, floors.** 0.5 commercial/residential is the reviewer's balanced starting point.
4. **Draft while editing.** Detail is the product; lag is its cost.

**Depth status:** PARTIAL (full captions + description; no frame review; the product file and its node graph were not inspected; no price stated in the evidence). No skill: consistent with the 2026-12-06/07 treatment, a product review documents controls, not a buildable workflow; the controls are recorded here and in the tables, not padded into `skills/`.

## 8. "ChatGPT Built Me a Better ComfyUI" + "Stop Using Bloated ComfyUI Nodes" (Olivio Sarikas)

Source: https://www.youtube.com/watch?v=Rm4btmX9MtM (5:08, 20,583 views) and https://www.youtube.com/watch?v=XAVciuSRUa0 (6:31, 6,966 views) | Olivio Sarikas | Captions + descriptions read firsthand for both. Both videos were caption-blocked on 2026-12-01 (oEmbed-only metadata); full captions were retrievable this run after the egress-CA refresh, so this is the first deep analysis of either. The frontend video (Rm4btmX9MtM) already has a watchlist row from 2026-11-30, built on description-snippet evidence only; the captions below deepen it.

Tools used: ComfyUI (API workflow export); ChatGPT, Claude, or Grok (LLM, vibe-coding); Moss Studio UI (the author's built frontend, in `ComfyUI/custom_nodes`); Face Detailer and Ultimate SD Upscale node packs (as simplification targets, including the ComfyUI Ultimate SD Upscale folder and its JS folder); SAM / segmentation face-detection variants in Face Detailer. Model named: MOSS (image model) in the frontend video; "Turbo Laura" [sic] with CFG 1 in the captions. No ComfyUI version stated.

This audit reconstructs the shared pattern across both videos, step by step. Every phase has three parts: **Do**, **Check**, and **Why**. The videos' core method is: build the exact workflow in ComfyUI first, export its API form, and have an LLM wrap it in the simple interface you actually want, either a standalone app or a simplified node.

### Phase 1: Build the exact workflow in ComfyUI first, then export its API form

**Do**
1. In ComfyUI, build the workflow that "matches exactly the results and uses exactly the steps you want", with all models downloaded. A ready-made workflow from the internet works the same way.
2. Go to File → Export the API version of the workflow.
3. Upload that API workflow file to the LLM of choice (ChatGPT, Grok, or Claude) and ask for the simple UI based on it. The LLM shows a design preview first (sample images, not real generations).

**Check**
- The exported workflow must produce the wanted result before any wrapping: the wrapper cannot fix a workflow that does not already work. The preview is a design mock, not a generation: judge the layout, not the sample images.

**Why**
The API export is the contract between the node graph and the app. Everything downstream (frontend, simplified node) is a presentation of that one workflow, which is why the workflow is built and proven before anything is wrapped.

### Phase 2a: Wrap it as a standalone frontend app (frontend video)

**Do**
1. Have the LLM generate the Moss Studio UI: ratio pop-down, megapixels slider, face-fixing toggle, Generate button, timeline, and a running timer telling the user what it is doing.
2. Unpack the generated zip into the ComfyUI folder's `custom_nodes` folder (the author's build is the Moss Studio folder there), restart ComfyUI, and open the domain the LLM gives.
3. Use prompt recall: drop in an older generated image and the app reads out its prompt, seed, steps, CFG, and ratio, then sends all of them, or individual ones, to the generation settings. The author notes the negative prompt "doesn't really play any role in the Turbo Laura because CFG is one which ignores the negative prompt."

**Check**
- A dropped image must repopulate prompt, seed, steps, CFG, and ratio: if any field stays blank, the recall is incomplete. Generation must run through the ComfyUI API against the exported workflow, locally and free: a cloud call breaks the premise.

**Why**
The frontend exists so a beginner never sees a node graph. Prompt recall is the feature that makes iteration cheap: the last good image is the next generation's settings.

### Phase 2b: Wrap it as simplified custom nodes (nodes video)

**Do**
1. For a brand-new node (example: an output-size node): have the LLM build a node with a size slider, text input, or presets for often-used sizes, plus PNG/JPEG save, quality, file name, output folder, and transparent-background (white or black) options.
2. For an existing complex node: zip the whole node-pack folder (e.g. the ComfyUI Ultimate SD Upscale folder, JS folder included) and upload it to the chat so the LLM works on the real files; it returns a simplified version "not overriding anything in the folder of the original node." Face Detailer simplifies from three boxes (plus the B-box model and the SAM-vs-segmentation choice) to one box with the model loader inside; Ultimate SD Upscale simplifies the same way, model loader included.
3. Copy the LLM-prepared files into `ComfyUI/custom_nodes`, in a folder for your own node pack (merging with the existing folder via the GS folder step the captions describe, so existing content is not lost), then fully stop ComfyUI (close the CMD window) and restart it so the new nodes load.

**Check**
- The simplified node must expose only the settings actually changed, with the model loader inside it: if the original three boxes are still required, the simplification failed. After restart, the new nodes must appear: a restart skipped is the classic failure, and the author stresses closing ComfyUI down completely before restarting.

**Why**
Complex nodes are complex because they serve every user. A personal simplified node serves one user, and the LLM's job is to delete everything else without breaking the underlying pack. The zip-upload step matters: the LLM must see the real files, not a description of them.

### The human method, distilled
1. **Workflow first, wrapper second.** Prove it in ComfyUI, export the API form, then wrap.
2. **Delete, don't redesign.** The simplified node keeps only the settings actually changed.
3. **Feed the LLM the real files.** Zip the node-pack folder; descriptions drift.
4. **Restart fully.** New nodes load on a clean restart, not a refresh.

**Depth status:** PARTIAL (full captions + descriptions for both videos; no frame review; the generated code and node packs were not inspected; no independent verification that the generated frontends/nodes work as described). The frontend half deepens the 2026-11-30 watchlist row (same video, captions now available); the nodes half is new evidence for the same pattern.

Skill: `automation/vibe-coded-comfyui-nodes-and-frontend` (new).

## Scanned but not deep-analyzed (cap reached at 8)

- **Re-scans, skills already exist, no new evidence claimed:**
  - "Bubble Portals" (r/threejs 1yeq74u, score 237, 18 comments): re-scan of the 2026-12-07 audit 2. Skill `engine-runtime/gaussian-splat-lite-bubble-portals` exists. Score up from 103 to 237; comments not re-fetched.
  - "Procedural planet, 900k trees per frame" (r/proceduralgeneration 1yeyypf, score 193, 25 comments): re-scan of the 2026-12-07 audit 5. Skill exists. Score up from 37; comments not re-fetched.
  - "H3MD Character Sheet Designer" (r/comfyui 1yeih84, score 89, 1 comment): re-scan of the 2026-12-07 audit 4. Skill exists. Score up from 52.
  - "Realistic Clouds - Blender Geometry Nodes Tutorial" (Default Cube, XXuIxMq4NqE): re-scan of the 2026-12-02 audit 8, frame-verified 2026-12-07. Skill exists.
  - "Animated 3D Bar Chart Data Visualization with Geometry Nodes" (Ryan King Art, LlOWIdSuL9I) and "3D Pie Chart Data Visualization" (FQ3UCKR6Ty8): re-scans of the 2026-12-06 audit 7 family. Skill exists.
  - "FREE Local AI: Any Image to VECTOR - Baidu Unlimited SVG Guide" (Olivio Sarikas, io09xKsBDQc): re-scan of the 2026-12-06 audit 6. Skill exists.
  - "Sculpting a Superhero Bust in Blender (Full Tutorial)" (Ryan King Art, 3F_8vD-QlyI, 2:13:35): in the YouTube window, not analyzed (cap + length). Noted for a future run.
- **"From Blocking in Blender to Video, new feature in NVAI" (r/comfyui 1yed9jd, score 52, 15 comments):** third run in a row as scanned-not-analyzed. Comments unretrievable this run (Arctic Shift HTTP 422, fallback errored; PullPush HTTP 429, hard stop, not retried). Post text is promo only (5 months in development; GitHub Mantux775/NVAI-open; docs BLOCKING.md and FOLDING_CITY.md linked, not read). Still thin: an audit needs the linked docs read. Flagged again rather than padded.
- **"Simulating a million years of geology in a procedurally generated cave" (r/proceduralgeneration 1yf3t30, score 63, 10 comments):** showcase + mechanic description, no engine or tools named. Dormancy mechanic: manipulate lava/water, place crystals boosting pressure/radiation/oxygen in a zone, fast-forward 1M years, watch a live in-game cinematic as forces transform ores (slate + heat → andalusite, + pressure → kyanite), depth-layered rock strata, flowstones/selenite/quartz/amethyst. Comments unretrievable (Arctic 422). DEPTH-LIMITED, no skill: no extractable tooling workflow in the evidence.
- **"Been working on and off on this mobile game for 2 years" (r/godot 1yfgem0, score 74, 11 comments):** Godot mobile game (Geometry Dash-like, 3D, Android release in a few weeks). One real technique: GridMap level design replaced by curved roads built with CSG meshes after a YouTube tutorial, plus placement tools built for road elements. Thin for a full audit; recorded here, not a skill.
- **"Big progress making myself look foolish in parks with my AR RPG" (r/vibecoding 1yfmxrv, score 41, 9 comments):** one month, build 88, AR litRPG with place-persistent enemies/NPCs, hand tracking, model generation/rigging, Firebase alpha signup. No tools named beyond Firebase; process post, no extractable workflow. NO-TOOLING.
- **"Basemesh pack" (r/3Dmodeling 1yezle1, score 84, 2 comments):** product link only (Cubebrush). No workflow. NO-TOOLING.
- **"4 STEPS ONLY! The FASTEST Uncensored Local Image Model" (Olivio Sarikas, 4gmEzsXOO6Q), "An Example Of An Impossible Operation in Blender" (Josh - Blender Bros, 18wVufZsyGg), "I'm Trying to be Better Now" (Kaizen, ZfeyUU3_s3k):** YouTube window, not analyzed (cap). The image-model video is a model showcase; the Blender Bros video is a single-operation demo; Kaizen is a channel update, not tooling.
- **Zero-tooling-signal showcase posts (scan relevance ≤ 2.0):** "working out at the bug gym" (r/blender, score 1,736, no tooling hits), Amsterdam-as-a-cat three.js game, enemy-AI state-machine showcase, comping help request, 4X multiplayer announcement, Claude-colonizes-the-solar-system post, blacksmith-game teaser, browser 3D-modeling tool demo, GPU-optimization course link, paint-filter post, Tiny Shaders demo announcement, dunes-kit post, PCB structures post, Godot move_and_slide help post. High engagement, no extractable workflow: correctly downweighted by the scanner.

## Per-repo have-vs-need tables

### Aegis (primary)

| Tool / stage | Found in | Status | Repo evidence | Recommendation |
|---|---|---|---|---|
| Proxy-mesh rigging for Gaussian splats (GeoNodes points→volume→mesh, parent splat) | Audit 1 | PARTIAL | No rigging / skinning / animation-retarget stage in the foundry (P1 gap); no splat stage at all | Watchlist: adjacent evidence for the P1 rig gap only; manual, WIP, legs lag; do not adopt as a rig stage |
| Rust wallpaper host for Three.js scenes (Wallrus, `setup(ctx)`, CLI+MCP) | Audit 2 | NEED | No wallpaper/host stage; no MCP-driven DCC loop (P2 gap) — Wallrus drives no DCC, so not a fill | Skip: host pattern only; CLI+MCP scene interface is adjacent evidence for agent tooling, not DCC |
| Half-res raymarched mist + 3-tier tree LOD (cards → sparse cards → 4-angle impostors), 30 fps cap | Audit 2 | PARTIAL | LOD generation exists (`runtime/lods`) but is mesh LOD; no impostor/raymarched-mist stage | Watchlist: LOD-graded impostor pattern as a review-preview reference |
| Compositor parallax (AOV displacement + view vectors, nested raymarch, flat plane) | Audit 3 | NEED | No material/compositor stage in the foundry; no parallax stage | Watchlist: one-setup-for-every-material pattern; occlusion limit unresolved, breakdown pending |
| MiniMax H3 Ref2VA + Sol-Attn sparse attention + RTX VSR upscale, 3-way comparison | Audit 4 | NEED | No AI-video stage; no acceptance spec (P1 gap) | Skip as a stage: benchmark settings only, no shared workflow; record Sol-Attn dense-ends setting as H3 evidence |
| Rapier compound-primitive colliders + sleep + hollow colliders | Audit 5 | NEED | Deterministic Rust zone sim exists, but no Rapier/physics-collider authoring stage in the foundry | Watchlist: compound-primitive + sleep pattern for future physics authoring |
| Vines Generator (curve-driven GeoNodes, leaf cards, modifier controls) | Audit 6 | PARTIAL | Procedural authoring is not a foundry stage; sprite2D render pipeline exists | Watchlist: curve-driven scatter + control-exposure pattern for foliage props |
| Urbanify face-driven city generator (GeoNodes, buildings/parks, layout seed) | Audit 7 | NEED | No city-generation stage; procedural content is lore/data, not geometry | Skip: Blender product, not a foundry stage; face-driven plan pattern noted only |
| Vibe-coded ComfyUI wrappers (API export → LLM frontend / simplified nodes) | Audit 8 | PARTIAL | `intake/` concept-to-input exists; no ComfyUI wrapper stage; P2 agentic-loop prior art is the `agentic-blender-asset-pipeline` skill | Watchlist: workflow-first-then-wrap pattern for future intake UI work; verify generated code before any adoption |

### 2d3d

| Tool / stage | Found in | Status | Repo evidence | Recommendation |
|---|---|---|---|---|
| Splat proxy-mesh rigging | Audit 1 | NEED | No splat stage; projection painting onto fitted geometry exists; no rig stage (production-conversion gap, roadmap rec 20, covers rigging) | Watchlist: proxy-mesh idea if splats ever enter the pipeline |
| Wallrus host + LOD-graded forest | Audit 2 | PARTIAL | Shader infra exists (`shaders/projection.gdshaderinc`); no wallpaper host; levels are authored/projection-painted | Skip: host is not a 2d3d stage; impostor LOD pattern is a reference for the 2D-to-3D look |
| Compositor parallax | Audit 3 | PARTIAL | Shader infra exists; no compositor-parallax stage | Watchlist: flat-plane + AOV pattern as a cheap depth reference for painted plates |
| H3 Ref2VA comparison | Audit 4 | NEED | `pipeline/image_client.py` exists with a spend gate; no video stage | Skip |
| Rapier stacking | Audit 5 | NEED | Godot/Jolt physics is the engine; no Rapier stage | Skip: Jolt is the physics path; compound-primitive + sleep pattern is transferable in principle only |
| Vines Generator | Audit 6 | PARTIAL | Procedural texture/audio generators exist (`pipeline/proc/`); pixelize + asset installer exist; no GeoNodes foliage stage | Backlog: curve-driven vine/leaf scatter as a vegetation source candidate, gated by the written art bible (P1) |
| Urbanify city generator | Audit 7 | NEED | No city stage; procedural authoring is in Desktop City, not 2d3d | Skip |
| Vibe-coded ComfyUI wrappers | Audit 8 | NEED | AI image client exists; no ComfyUI stage | Skip: not a 2d3d stage |

### Desktop City

| Tool / stage | Found in | Status | Repo evidence | Recommendation |
|---|---|---|---|---|
| Splat proxy-mesh rigging | Audit 1 | NEED | No splat stage; headless Blender sprite render is the path | Skip |
| Wallrus host + forest LOD | Audit 2 | PARTIAL | Procedural authoring exists (`tools/procedural_art.py`, `tools/city_*`); no wallpaper host; shader skyline fill is a P1 gap | Watchlist: three-tier LOD + impostor pattern adjacent to the skyline-fill problem (cheap unmodelled detail), not a fill |
| Compositor parallax | Audit 3 | NEED | No compositor stage; sprite contract exists | Skip |
| H3 Ref2VA comparison | Audit 4 | NEED | No video stage | Skip |
| Rapier stacking | Audit 5 | NEED | No physics-stacking stage; residents/vehicles are procedural | Skip |
| Vines Generator | Audit 6 | NEED | Procedural trees exist (`tools/city_*` trees); no vine/GeoNodes stage | Watchlist: leaf-card + curve pattern for street-level greenery reference |
| Urbanify face-driven city generator | Audit 7 | PARTIAL | Standalone asset pipeline exists (Blender sprite render, procedural authoring, sprite contract); no GeoNodes city generator; buildings are authored/generated per PRD | Watchlist: face-driven plan + buildings-to-park ratio + layout seed as a city-layout pattern; evaluate as a reference for procedural authoring, not as a Blender dependency |
| Vibe-coded ComfyUI wrappers | Audit 8 | NEED | AI inputs optional (`tools/openai_key.py`, `tools/tripo_key.py`); no ComfyUI stage | Skip |

### Solarempire

| Tool / stage | Found in | Status | Repo evidence | Recommendation |
|---|---|---|---|---|
| Splat proxy-mesh rigging | Audit 1 | PARTIAL | Rigging stage present (`stages/rig.py`); no splat stage | Skip: mesh rigging exists; splat proxy is a different representation |
| Wallrus host + forest LOD | Audit 2 | NEED | No host/forest stage; pipeline is mesh-focused (spacecraft) | Skip |
| Compositor parallax | Audit 3 | NEED | No material/compositor stage named | Skip |
| H3 Ref2VA comparison | Audit 4 | NEED | No video stage | Skip |
| Rapier stacking | Audit 5 | NEED | No Rapier stage | Skip |
| Vines Generator | Audit 6 | NEED | No foliage stage; spacecraft pipeline | Skip |
| Urbanify city generator | Audit 7 | NEED | No city stage | Skip |
| Vibe-coded ComfyUI wrappers | Audit 8 | NEED | No ComfyUI stage; no AI-vendor acceptance spec beyond concept-PNG-as-authority | Watchlist: workflow-first-then-wrap as process evidence only |

## Watchlist trending (corrected)

`bin/trend_watchlist.py` was run with 8 extracted tool names. Its
token-overlap matcher annotated 31 rows as "seen again 2026-12-08",
including Tripo Smart Mesh P2.0, GSL 2.0, RefMod, and every Geometry
Nodes row in the file on bare shared tokens. That is the known
auto-match failure mode. The watchlist was restored from the pre-run
backup and only genuine reappearances were annotated by hand, with the
distinction recorded on each row:

- **Genuine:** AI video generation / MiniMax H3 row (genuine H3 Ref2VA
  use in audit 4, distinct workflow, no workflow JSON shared); Rapier
  physics row (genuine Rapier use in audit 5, compound primitives +
  sleep, distinct from the 2026-11-10 WebGPU game row); Vibe-coded
  custom ComfyUI frontend row (same Olivio Sarikas video Rm4btmX9MtM,
  now with full captions, deepening the 2026-11-30 description-only
  row).
- **Not genuine (annotated as such, to block future auto-match
  claims):** ComfyUI custom nodes wrapping intake/ stages row (today's
  ComfyUI use is vibe-coded simplified nodes and a frontend, not intake
  wrapping; ecosystem signal only); Gaussian Splatting preview in review
  flywheel row (today's splat use is rigging a splat spider, not a
  preview-before-mesh-commit); SPOM / per-pixel parallax rows (today's
  parallax is compositor AOV + nested raymarching, a different
  technique).
- **New rows appended (7):** Gaussian-splat proxy-mesh rigging (Blender
  GeoNodes); Wallrus live-wallpaper Three.js engine; screen-space
  parallax via compositor AOV + nested raymarching; Vines Generator
  (Blender GeoNodes, curve-driven); Urbanify city generator (Blender
  GeoNodes product); vibe-coded ComfyUI simplified custom nodes
  (Olivio Sarikas, companion to the existing frontend row); NVIDIA RTX
  Video Super Resolution 2x ULTRA in an H3 upscale comparison. Full text
  in `references/tooling-watchlist.md`.

## Gap recommendations

1. **Keep the P1 rig gap open; file the proxy-mesh pattern as evidence,
   not a solution.** The splat-spider proxy (points → volume → mesh,
   rig the proxy, parent the splat) is the first rigging pattern seen
   for a non-mesh representation, and its leg-lag defect names the exact
   check a real rig stage must pass (legs plant, body follows). Next
   step: none until a splat or mesh rig stage is actually designed; do
   not cite this WIP as filling the gap.
2. **Backlog Urbanify's face-driven plan as a Desktop City reference.**
   Faces decide building/park, streets are knife cuts, ratio + seed +
   floors are the art direction. Next step: compare the pattern against
   Desktop City's existing procedural authoring (`tools/city_*`) before
   any product evaluation; do not add a Blender dependency on a review.
3. **Watchlist: Wallrus LOD grading for cheap background scenes.** The
   375K-tree, three-tier LOD + half-res mist + 30 fps cap recipe is a
   complete budget for a scene that renders all day. Next step: none
   unless a background/ambient scene enters scope for any repo.
4. **Watchlist: vibe-coded ComfyUI wrapping, verify before trusting.**
   The workflow-first-then-wrap pattern is sound, but the generated
   frontends/nodes were not inspected or run. Next step: run one
   generated simplified node end-to-end (build, restart, generate) and
   record whether it works before treating the pattern as a pipeline
   input.
5. **Watchlist: compositor parallax, wait for the breakdown.** The
   occlusion limit is structural and the author is still fixing it.
   Next step: re-check for the promised breakdown in a future run; do
   not adopt on the demo alone.

## Explicit non-goals

- Bubble Portals, procedural planet, H3MD sheet, clouds, bar/pie charts,
  Unlimited SVG, superhero bust: re-scans, skills already exist, no new
  evidence claimed.
- NVAI Blender-blocking post: third run as thin evidence; docs unread,
  comments unretrievable; no audit without the docs.
- Geology cave / Dormancy: mechanic described, no tools named, comments
  unretrievable; DEPTH-LIMITED, no skill.
- H3 dance comparison: benchmark settings, no shared workflow; recorded,
  deliberately not padded into a skill.
- Urbanify: product review, controls recorded, deliberately not padded
  into a skill (consistent with prior runs).
- Godot CSG curved roads, AR RPG, basemesh pack, zero-tooling showcases:
  recorded in the scanned-not-analyzed section with their one-line
  technique or no-tooling reason.
- Tripo, GSL 2.0, RefMod, Geometry Nodes in general: named in the
  auto-match output but not used in today's audits in the specific
  workflows those rows describe; annotated as non-reappearances above.

## skill_library artifacts

- New skills (6): `characters/gaussian-splat-proxy-mesh-rigging`,
  `engine-runtime/wallrus-live-wallpaper-threejs`,
  `materials-shaders/screen-space-parallax-compositor-aov`,
  `simulation-vfx/threejs-rapier-procedural-stacking-game`,
  `procgen-worlds/vines-generator-geometry-nodes`,
  `automation/vibe-coded-comfyui-nodes-and-frontend`.
- No expanded skills this run. Dedup verified: no skill existed for
  the vibe-coded ComfyUI frontend video (Rm4btmX9MtM), so the new
  automation skill covers both Olivio Sarikas videos.
- Full report published under `docs/scout-reports/` in the mirror;
  watchlist rows synced into the mirror's
  `video-tooling-scout/references/tooling-watchlist.md`; README grouped
  table updated. Push via `bin/push_skill_library.py`, verified on
  GitHub; see the push log in the run directory.
- Run directory:
  `~/workspace/goals/video-tooling-scout-vs-game-pipelines/hidden_files/scout-2026-12-08/`
  (scans, full posts, comments, trend snippet, watchlist backup,
  YouTube caption extracts, storyboard frames).
