# Video tooling scout: have vs need, 2026-11-29

Depth mode: `pre-approved`, max 2 media downloads per run (Ehsan 2026-09-27). No live browser used anywhere in this run. Reddit via Arctic Shift API; YouTube via yt-dlp metadata only, plus one captions-only summarize check.

## Gap alerts

No P1 gap was filled today. Read the three partial/adjacent alerts below as evidence toward gaps, not as closes. The strongest evidence of the run is Audit 1, which is a complete worked example of most of the 2d3d production-conversion stage.

- **P1, partial evidence, 2d3d production-conversion stage (retopo, UV, rig, LOD, compression):** Audit 1 (Indian Truck) is a packaged, rigged, textured vehicle asset with four LOD levels, explicit polygon counts (45,000 to 75,000), 2K PBR texture slots, and Blender plus Unreal deliverables. It does not state a retopology step, a UV layout, or any compression step, so the gap stands, but it is the closest worked example of the stage yet seen: a checklist the already-prepared fix artifact (`2d3d/production-conversion-stage.md`, FIX PREPARED 2026-10-21, unlanded) should be checked against, especially its LOD and packaging layout.
- **P1, partial evidence, per-asset performance budgets (Aegis):** Audit 1 states a polygon range, a LOD count, a texture resolution, and a target class (mobile phones and low-end PC) for one asset. That is a per-asset budget stated as numbers, not a foundry-wide budget standard, and no texel density or draw-call figure is given. The gap stands. The numbers are usable as calibration anchors for the prepared fix artifact (`aegis-pipeline/perf-budgets.md`, FIX PREPARED 2026-10-21, unlanded).
- **P1, adjacent evidence only, rigging / skinning / animation-retarget (Aegis):** Audit 1 rigs and weight-paints a vehicle (spring-leaf deformation, constraints driving shaft, axle, spring, and steering wheel) and ships a Chaos Vehicle rig in Unreal. That is rigging, but for a vehicle, not a character, and there is no skinning or retarget step. The gap stands.
- **P1/P2, adjacent evidence only, import validation gates (2d3d and Aegis) and MCP-driven DCC loop (P2):** Audit 8 (Blender Batch Renamer) is a manual naming-cleanup tool, not an automated validation gate: it cleans names an artist already made, it does not reject a bad import. It is adjacent to the naming part of both import gates and is recorded as the manual step inside a gate design, not as the gate. No MCP-driven DCC loop appears today; Audit 7 is hand-built Python plus Geometry Nodes, with no agent driving Blender.

## Depth-escalation usage

Downloads attempted: 0. Downloads succeeded: 0. Downloads skipped on an approval gate: 0. The 2-download allowance was not used. All 7 Reddit audits are native Reddit videos, where the tooling signal is in the post text and comments, so no media download was needed; the one YouTube audit (Audit 8) reached FULL depth from ASR captions alone, with no download. No command hit an approval gate in this run. The one video held back from deep analysis (Procedurally Generated Touge, see Non-goals) was held on evidence thinness, not on a gate: a single sentence plus two non-technical comments, where a frame review of the clip would show the road but could not supply the missing spline, pooling, or mesh-generation parameters.

## Videos scanned

- Reddit: 37 video posts retained in the saved scan (23 subreddits; r/comfyui returned HTTP 429 in the scan, so comfyui posts may be undercounted in this window). Window: last 2 days, posts dated 2026-11-27 to 2026-11-29 ET. Two posts re-scanned from yesterday (Kiruna backpack, Douglas fir) carried no new evidence and were not re-audited. Full scan JSON: `hidden_files/scout-2026-11-29/reddit.json`.
- YouTube: 11 configured channels, 14-day window, 11 videos found after a CA-refresh recovery (see Evidence). 10 of the 11 were already in yesterday's scan. The 1 new video is Audit 8 (Batch Renamer). Two channels (Ducky3D, KaizenTutorials) were bot-walled during full extraction ("Sign in to confirm you're not a bot"), so their videos are missing from this scan; no sign-in or cookie bypass was attempted. Full scan JSON: `hidden_files/scout-2026-11-29/youtube2.json` (first scan `youtube.json` failed on all channels with SSL errors before the CA refresh).
- Deeply analyzed: 8 (audits 1-8 below). Audit order follows the Reddit relevance ranking, with the single new YouTube candidate (full captions, naming-gap relevance) taking the eighth slot in place of the thinnest Reddit candidate (Touge, held back; see Non-goals). The cap of 8 is preserved.

## 1. "INDIAN TRUCK 3D MODELS" (West_Entertainer_212)

Source: https://v.redd.it/vcg112w3oh4i1 | r/blender post 1y86y6m (score 322, 13 comments, all retrieved) | Posted 2026-11-29 00:41 ET | Creator: West_Entertainer_212

Tools used: Blender (modeling, rigging), Substance Painter (texturing), Unreal Engine (Chaos Vehicle physics, Fab listing at https://www.fab.com/sellers/Uday). No Blender or Unreal version is stated. The model is a paid Fab listing, not a free download; the post is a sales post with a full specification, and it is audited as a specification, not as a tutorial.

This audit reconstructs the exact workflow shown in the post, step by step, so another agent can follow the same process. Every phase has three parts: **Do** (the action), **Check** (how the human verifies it), and **Why** (the principle). The video's core method is: model and texture one truck to a stated polygon and texture budget, rig it once with constraints that drive every moving part, then ship the same rig in five package formats so the buyer never re-rigs it.

### Phase 1: Model in Blender to a stated polygon budget

**Do**
1. Model the Indian truck in Blender as a single mesh with instanced wheels (Blender files package, per the post).
2. Hold the polygon count to "around 45,000 to 75,000 polygons" (post text, verbatim), described as "greatly optimized to run on mobile phones and low end PC" (post text, verbatim).

**Check**
- The count range is the check the author states; no per-model count or wireframe measurement is given in the retrieved text. The author points to wireframe pictures on the Fab page, which was not opened in this run, so no wireframe was read firsthand.

**Why**
A stated count range plus a target hardware class is a budget, not a boast: the buyer can judge whether the model fits their scene before buying. The range, not a single number, is what the author commits to.

### Phase 2: Texture close to the real truck, with deliberate imperfection

**Do**
1. Texture in Substance Painter. The author: "I texture these trucks as close to the real counter parts that we see on the road" (comment, verbatim, spelling as written).
2. Add imperfection deliberately: "adding imperfection to any 3d model makes it looks more real" (comment, verbatim). A commenter asked why dirt, dust, and stain were added intentionally; the author's answer is the imperfection principle above.
3. Use five texture slots: Frame, Interior, Wheel, Cabin, Cargo (post text, verbatim).
4. Supply PBR maps in PNG at 2K resolution: base colour, roughness, metallic, packed (R+M), and normal map in both OpenGL and DirectX variants (post text, verbatim).

**Check**
- The textures read as the real trucks on the road, including the dirt and wear. No texture image was read firsthand in this run; the check is the author's stated intent plus the linked reference images, which were not opened.

**Why**
Imperfection is the realism decision: a clean truck reads as a model, a dirty one reads as a working vehicle. Supplying both normal-map conventions removes one import decision from the buyer.

### Phase 3: Rig and weight-paint, with constraints driving every moving part

**Do**
1. Rig the truck in Blender and weight-paint it "with accurate spring leaf deformation" (post text, verbatim).
2. Add constraints to the truck bones so posing the rig moves everything: "The truck bones have all the constraints which automatically moves all the shaft, axle, spring and steering wheel when you pose the rig in blender" (post text, verbatim).
3. In Blender, the pose controls are: wheel position, steering angle, doors, and truck body (post text, verbatim).

**Check**
- Posing the rig moves the shaft, axle, spring, and steering wheel together, with the leaf springs deforming. No bone count, constraint list, or weight-paint image is given.

**Why**
Constraints are what make one rig poseable instead of a bag of parts: the driver poses four controls and the drivetrain follows. Weight-painted spring deformation is the part that sells the rig as a truck rather than a box on wheels.

### Phase 4: Build four LOD levels, fully rigged

**Do**
1. Produce "four level of details models" (post text, verbatim).
2. Keep every LOD fully rigged in Blender. In the LOD Blender files, "all the meshes of the truck are separated and parented to the single rig" (post text, verbatim), unlike the main Blender files where the truck is a single mesh with instanced wheels.

**Check**
- Each LOD keeps the same single rig, so swapping LOD does not re-rig the truck. No per-LOD triangle counts are stated.

**Why**
Separating the meshes per LOD while parenting them to one rig is the packaging decision that makes LOD a rendering choice, not a rigging redo. The single-mesh form is for the hero model; the separated form is for the LOD set.

### Phase 5: Ship five packages, including a working Unreal Chaos Vehicle project

**Do**
1. Ship five folders (post text, verbatim):
   - `INDIAN_TRUCK_3D_PACK_UNREAL`: the working Unreal project file "with all the working blueprints code to run the rigged truck with chaos physics", migratable to the buyer's own Unreal project provided "the chaos vehicle plug-in is turned on" (post text, verbatim).
   - `BLENDER_FILES`: fully rigged truck models with all constraints, single mesh with instance wheels.
   - `TRUCK_ASSET_LIBRARY`: a Blender asset library to link to "for quick access to any rigged truck for your scene" (post text, verbatim).
   - `LOD_BLENDER_FILES`: the four LOD models, fully rigged, meshes separated and parented to the single rig.
   - `LOD_FBX_FILES`: FBX files importable into Unreal "with its correct scale" (post text, verbatim).
2. State the one migration requirement plainly: Chaos Vehicle plugin on.

**Check**
- The Unreal project runs the truck with Chaos physics on migration with the plugin on; the FBX files land at correct scale. Neither was tested in this run; the check is the author's stated deliverable list.

**Why**
Five formats is the anti-rework decision: the buyer picks the format their pipeline consumes and never rebuilds the rig, the LODs, or the physics setup. Naming the single plugin requirement is what keeps the migration from failing silently.

### The human method, distilled
1. State the budget in numbers (polygon range, LOD count, texture resolution, texture slots) before the sale, not after.
2. Texture the truck as it looks on the road, dirt included, because imperfection is what makes it read as real.
3. Rig once, with constraints, so one pose drives shaft, axle, spring, and steering wheel.
4. Ship every format the buyer might need, with the one plugin requirement stated in the open.

**Depth status:** PARTIAL. The polygon range, LOD count, texture slots and resolution, rig behaviour, and five-package layout are all stated by the author in the post text. No Blender or Unreal version, no per-LOD counts, no constraint list, no texture workflow detail, and no firsthand wireframe or texture read support a FULL rating. What would reach FULL: the Fab page wireframes and a rig breakdown naming the bones and constraints, or the author's answers on versions and per-LOD counts. The top comment ("no pictures of the topology is disappointing", score 22) records the same missing evidence from the community side.

## 2. "[OC] My first 3D animation: making my hand-painted 3D printed barbarian talk in Blender (No AI)" (AthanorLayers)

Source: https://v.redd.it/din8r8hmxf4i1 | r/blender post 1y803my (score 21, 0 comments) | Posted 2026-11-28 18:49 ET | Creator: AthanorLayers

Tools used: Blender (sculpt, compositor, Graph Editor, shape keys), a 3D printer (unnamed), hand painting (physical), photographs of the painted miniature, Kuwahara filter in the Blender compositor, the author's own recorded voice (.wav). No Blender version, printer model, paint, photo count, or filter parameter is stated. The character is Gunthor, "a classic D&D-inspired barbarian warrior" (post text, verbatim), the author's "first and favorite character" (post text, verbatim).

This audit reconstructs the exact workflow shown in the post, step by step, so another agent can follow the same process. Every phase has three parts: **Do** (the action), **Check** (how the human verifies it), and **Why** (the principle). The video's core method is: make the texture physical first (print it, paint it, photograph it), project the photographs back onto the mesh, and drive the mouth from the author's own voice recording.

### Phase 1: Sculpt the character from scratch

**Do**
1. Sculpt Gunthor from scratch in Blender. The post says "I sculpted him from scratch" (post text, verbatim). No sculpt tool, brush, or polycount is stated.

**Check**
- The sculpt is the author's own character, built for a "Behind the Scenes" playlist launch on the author's channel. No sculpt stage image is described in the retrieved text.

**Why**
The sculpt is the form the whole physical detour serves: every later step (print, paint, photograph, project) exists to texture this one sculpt, not to replace it.

### Phase 2: Print, hand-paint, and photograph the miniature

**Do**
1. 3D-print the model.
2. Hand-paint the printed miniature.
3. Photograph the painted miniature. The post: "I actually 3D-printed the model, hand-painted it, and projected photos of the real miniature back onto the mesh" (post text, verbatim). No printer, paint, camera, lighting, or photo count is stated.

**Check**
- The photographs carry the real painted surface, brush marks included, ready to project. No photo is described in the retrieved text beyond the post's account.

**Why**
Painting the physical miniature is what earns the "authentic hand-painted miniature look" the author wants: the texture is a record of real paint on a real object, not a digital imitation of paint. The cost is the detour itself (print, paint, photograph), paid once for a texture no shader has to fake.

### Phase 3: Project the photos and blend with a Kuwahara filter

**Do**
1. Project the photos of the painted miniature back onto the mesh as textures.
2. In the compositor, use a Kuwahara filter "to blend it all together with a painterly brush effect, keeping that authentic hand-painted miniature look" (post text, verbatim).

**Check**
- The projected texture reads as hand-painted miniature, blended rather than photographic. No filter parameter, node setup, or comparison image is stated.

**Why**
Projection transfers the real paint; the Kuwahara filter is what keeps the result painterly instead of photographic. Without the filter, the texture would read as photos pasted on a mesh; with it, the seams and photographic detail soften into brushwork. Inference, labeled: the "without the filter" reading is the auditor's inference from the author's stated purpose for the filter, not a comparison the author shows.

### Phase 4: Drive lip-sync from the author's own voice with shape keys

**Do**
1. Create shape keys for the A-E-I-O-U phonemes.
2. Record the author's own voice as a .wav file.
3. In the Graph Editor, drive the shape keys using the recording via the "Sound to Samples" function (post text, verbatim).

**Check**
- The barbarian's mouth moves with the author's recorded voice, phoneme by phoneme. No shape-key values, sample settings, or timing detail is stated.

**Why**
Five vowel shape keys plus the author's own voice is the minimum viable lip-sync: the mouth shapes are the phonemes that carry visible speech, and driving them from the actual audio keeps the timing honest instead of hand-keyed. Using the author's own voice removes any voice-actor or synthetic-voice step from a first animation.

### The human method, distilled
1. When the look has to be real paint, make the paint real: print it, paint it, photograph it.
2. Project the physical result back, then filter it painterly, so the texture is a record, not an imitation.
3. For a first animation, keep the lip-sync to five vowel shapes driven by your own recorded voice.

**Depth status:** PARTIAL. The full method (sculpt, print, paint, photograph, project, Kuwahara blend, five phoneme shape keys, Sound to Samples from a .wav) is stated by the author in the post text. Every parameter, count, and setting is unknown, and there are no comments. What would reach FULL: the photo setup (count, angles, lighting), the Kuwahara parameters and node setup, and the shape-key and Sound to Samples settings.

## 3. "Testing out my custom 2D water shader, URP lighting, and rain effects with a giant mech entrance in Unity." (AltruisticFox6486)

Source: https://v.redd.it/hfzls4lzle4i1 | r/unity post 1y7uann (score 31, 2 comments, both retrieved, neither technical) | Posted 2026-11-28 14:27 ET | Creator: AltruisticFox6486

Tools used: Unity, URP lighting, a custom 2D water shader (shader code not given), a small per-frame script. No Unity version, shader language detail, or lighting settings are stated. The game is Diseased, Steam demo page linked in the post (not opened in this run).

This audit reconstructs the exact workflow shown in the post, step by step, so another agent can follow the same process. Every phase has three parts: **Do** (the action), **Check** (how the human verifies it), and **Why** (the principle). The video's core method is: tell each leg's shader, every frame, where the water line is and how wet the leg is, and let the shader hide, wobble, and snap the result to the pixel grid.

### Phase 1: Feed the water line and wetness to each leg, every frame

**Do**
1. "Each frame a small script tells each leg's shader where the water line is and how wet the leg is" (post text, verbatim). No script code, variable names, or wetness range is stated.

**Check**
- Each leg knows its own water line and wetness independently: a leg deeper in the water reads wetter than a leg above it. No per-leg value is given.

**Why**
Per-leg, per-frame data is what makes the waterline follow the mech instead of sitting at a fixed height: the shader cannot know where the water is unless the script tells it, every frame, for every leg.

### Phase 2: Hide below the line, wobble the edge, snap to the pixel grid

**Do**
1. "The shader hides everything below that line" (post text, verbatim).
2. "Makes the line wobble a bit so it looks like little waves" (post text, verbatim).
3. "Snaps everything to the pixel grid, so the edge stays crisp pixel art" (post text, verbatim).

**Check**
- The hidden part reads as submerged, the edge reads as small waves, and the edge stays crisp instead of blurring across pixels. No wobble amplitude, frequency, or grid size is stated.

**Why**
Hiding, wobbling, and snapping are three separate jobs: hiding sells submersion, wobble sells water movement, and pixel snapping sells the art style. A shader that only hid below the line would read as a flat cut; the wobble and the snap are what make the cut read as water in pixel art.

### Phase 3: Light it with URP and add rain

**Do**
1. Light the scene with URP lighting (title, verbatim). No URP settings are stated.
2. Add rain effects (title, verbatim). No rain implementation is stated.

**Check**
- The giant mech entrance reads under URP lighting with rain in the clip. No lighting or rain detail is given in the retrieved text.

**Why**
The title claims URP lighting and rain as part of the test, but the post text only evidences the water shader. The lighting and rain are reported as present, not as explained; no claim is made here about how either is built.

### The human method, distilled
1. Drive the shader with per-frame, per-part data (water line and wetness per leg), not with a global water height.
2. Make the waterline do three things at once: hide, wobble, snap to the grid.

**Depth status:** PARTIAL. The per-frame script contract and the three shader behaviours are stated exactly by the author. Shader code, wetness values, wobble parameters, grid size, URP settings, and rain implementation are all unknown, and the two comments add nothing technical. What would reach FULL: the shader source and the per-frame script, with the wetness and wobble values.

## 4. "I got frustrated gluing separate Unity terrain, ocean, and cloud systems together, so I spent 6 months building a unified planet renderer" (Silent_Answer7889)

Source: https://v.redd.it/4sh3ewosy64i1 | r/proceduralgeneration post 1y6z7c6 (score 118, 17 comments, all retrieved via Arctic Shift, each truncated to 800 characters by the fetch script) | Posted 2026-11-27 12:39 ET | Creator: Silent_Answer7889

Tools used: Unity, URP and HDRP (per the Unity forum thread title the author links; the thread itself was not opened in this run). No Unity version is stated. The project is called TerraGen, "sitting in Asset Store review right now" (author comment, verbatim), and the author is "turning this into a multiplayer survival game with ships and land vehicles" (author comment, verbatim). The post itself has empty body text; all evidence is in the author's comments. The clip is "one continuous take from space down to the ground in one scene" (author comment, verbatim), with worlds scaling "from 20 km radius moons up to 2,000 km radius planets" (author comment, verbatim).

This audit reconstructs the exact workflow shown in the comments, step by step, so another agent can follow the same process. Every phase has three parts: **Do** (the action), **Check** (how the human verifies it), and **Why** (the principle). The video's core method is: write terrain, ocean, clouds, and atmosphere as one codebase so they share depth, clip planes, and lighting, then fix the two places the unified stack still broke (orbit-to-ground descent and the ocean at altitude) with named, measured fixes.

### Phase 1: Unify the stack in one codebase

**Do**
1. "Every time I tried mixing separate terrain, ocean, cloud, and atmosphere setups in Unity, they fought over depth buffers, clip planes, and lighting. So I ended up writing the whole stack in one codebase" (author comment, verbatim).
2. Build it so "the planets and orbital sim" run "in one codebase I control", which "lets me run orbital time warp past 100x without messing up ground physics" (author comment, verbatim). The stated reason for building rather than buying: wanting that single controlled codebase. A commenter suggested Planet Forge on the Asset Store as similar; the author answered with the control and time-warp reasons above, not with a feature comparison.

**Check**
- One continuous take from space to ground, in one scene, across the 20 km to 2,000 km radius range, with no visible seams between the systems. The clip is the check the author offers.

**Why**
Separate systems fight over shared state (depth, clip planes, lighting); a unified codebase makes those decisions in one place. The 100x time-warp requirement is the forcing function: orbital simulation and ground physics must stay consistent at warp speed, which separate systems do not guarantee.

### Phase 2: Solve the orbit-to-ground descent (double precision, floating origin, clip planes)

**Do**
1. Use double-precision coordinates and a floating origin, forwarding "the rebase offset to Cinemachine so cameras don't pop" (author comment, verbatim). The author states these fix jitter, explicitly not near-plane clipping: "double-precision coordinates and floating origin ... fix jitter, not near-plane clipping on close-up geometry" (author comment, verbatim).
2. Face the clip-plane ratio directly: "Pulling the URP main near plane in to 0.01 m against a 10,000 km far plane creates a 1e9 ratio that" (author comment, truncated at 800 characters by the fetch script; the rest of the sentence was not retrieved and is not guessed here).
3. "Getting down from orbit without obvious LOD pops or clip-plane glitches took forever to dial in" (author comment, verbatim). The author separately names the hardest part: "Getting down to the surface was the worst part. Shadows and depth kept breaking the closer I got and lining up the collider mesh with the GPU terrain took forever" (author comment, verbatim).

**Check**
- The descent reads smooth in the clip, with no obvious LOD pops or clip-plane glitches, and the collider mesh lines up with the GPU terrain. No frame rate or pop metric is given.

**Why**
Jitter, clipping, and collider alignment are three different descent failures, and the author separates them: double precision plus floating origin for jitter, the near/far ratio confronted for clipping, and collider-to-GPU-terrain alignment as its own long job. Conflating them would send the fix to the wrong place. Inference, labeled: the "three failures" framing is the auditor's summary of the author's three separately stated problems.

### Phase 3: Fix the black ocean at altitude (Fresnel 2%, diffuse term, decoupled ambient)

**Do**
1. Diagnose: "Looking steeply down at open water, Fresnel sits around 2%, so if the refracted water body doesn't have its own diffuse scattering (or gets multiplied by near-black space ambient at altitude), everything outside the sun glint goes dark" (author comment, verbatim).
2. Apply the fix: "keeping that diffuse water-body term weighted by (1 - fresnel) and cutting it loose from scene ambient on the way up" (author comment, verbatim).
3. Record the earlier mistake: "Early on I tied deep water to scene ambient and fog to match the sky at sea level, which looked fine on the ground and then turned the ocean into dark grey mud from orbit once space ambient dropped near zero" (author comment, verbatim).

**Check**
- Open ocean outside the sun glint reads as water, not dark grey mud, from orbit. The check is the clip's orbit view plus the author's before/after account; no measurement is given.

**Why**
At 2% Fresnel, reflection contributes almost nothing at steep angles, so the water body must carry its own diffuse term, and that term must not depend on scene ambient, which drops to near zero in space. Tying water to ground-level ambient is the mistake that only shows up at altitude, which is why it survived until the orbit view.

### Phase 4: Render the sky inside the atmosphere (64x64 per-face, truncated)

**Do**
1. "Static skyboxes and flat sky tints never held up over a curved planet either. Inside the atmosphere I render a 64x64 per-face" (author comment, truncated at 800 characters by the fetch script; the rest of the sentence was not retrieved and is not guessed here).

**Check**
- Unknown beyond the truncated statement. No further sky detail is claimed here.

**Why**
The stated reason for abandoning static skyboxes and flat tints is the curved planet: a flat tint cannot hold up over curvature. The 64x64 per-face render is recorded as the author's replacement, with its details lost to truncation.

### Phase 5: Answer the two-camera question (partially, truncated)

**Do**
1. A commenter (minimalcation, working in Three.js) asked how reflected skylight feeds the ocean, how aerial perspective applies, and "In your two-camera fallback, how do clouds and aerial perspective get the right terrain depth when a mountain or coastline crosses the split?" (comment, verbatim).
2. The author's retrieved answers cover the ocean Fresnel fix (Phase 3) and the descent (Phase 2). No retrieved answer addresses the two-camera fallback split question directly; the comment thread as retrieved does not resolve it, and no resolution is assumed here. The commenter also reported the author's explanation "sounds super helpful" for the Fresnel and angle material.

**Check**
- The two-camera split question stays open in the retrieved evidence. It is recorded as open, not answered.

**Why**
Answered and unanswered questions are recorded separately. The Fresnel answer closes the ocean question; it does not close the two-camera depth question.

### The human method, distilled
1. When separate systems fight over shared state, write the stack as one codebase you control, and name the forcing requirement (100x time warp without breaking ground physics).
2. Separate the descent failures: jitter (double precision plus floating origin), clipping (near/far ratio), collider alignment (its own job).
3. State the earlier mistake plainly (water tied to ground ambient) alongside the fix, so the fix reads as a correction, not as the first design.
4. Report the number that decides the fix (Fresnel around 2% at steep angles), not only the symptom (dark ocean).

**Depth status:** PARTIAL. The unification decision, the descent fixes, the Fresnel diagnosis and fix, the scale range, and the Asset Store and game plans are all stated by the author in comments. Two key passages are cut by the 800-character comment truncation (the 1e9 clip-plane sentence and the 64x64 per-face sky sentence), no code or shader is given, and no performance number is stated. What would reach FULL: the untruncated comments, the linked Unity forum thread, and the shader or code for the ocean and sky passes. TerraGen is a different project from the El-Jomo Unity URP procedural planet audited 2026-11-27 and 2026-11-28 (different author, different stack); it is not counted as a reappearance of that row.

## 5. "My procedural generator now generates rooms using parsing" (dev-rygy)

Source: https://v.redd.it/zdkc8txak84i1 | r/proceduralgeneration post 1y76o5v (score 67, 1 comment, retrieved, non-technical) | Posted 2026-11-27 18:02 ET | Creator: dev-rygy

Tools used: Unity (per the planned Asset Store release; no Unity version stated), Delaunay Triangulation, pathfinding, Drunkard's Walk, a recursive-descent-style parser (ParseGen). The generator is called The Labyrinth, worked on "for a bit over 2 years" (post text, verbatim). A blog post is linked (https://ryancarpenterpf.dev/blog/parse-gen-blog/); it was not opened in this run, so no claim in this audit depends on it.

This audit reconstructs the exact workflow shown in the post, step by step, so another agent can follow the same process. Every phase has three parts: **Do** (the action), **Check** (how the human verifies it), and **Why** (the principle). The video's core method is: pre-place blueprint cells that mark where rooms will go, then fit room shapes onto those patterns with a compiler-style parser, so any desired room shape can be generated at little efficiency cost.

### Phase 1: Pre-place Blueprints with three generation techniques

**Do**
1. Pre-place Blueprints: "1x1 cells that occupy space and mark where rooms will go" (post text, verbatim).
2. Define Blueprint patterns as a developer, "using multiple techniques such as Delaunay Triangulation, pathfinding, and Drunkard's Walk" (post text, verbatim). No technique is assigned to a specific pattern in the post, and no assignment is assumed here.

**Check**
- The blueprint cells mark room positions before any room shape exists. No blueprint image or pattern example is given in the retrieved text.

**Why**
Separating "where rooms go" (Blueprints) from "what shape rooms are" (ParseGen) is the two-pass design: placement decisions are made once, and shape fitting works against a fixed pattern instead of deciding placement and shape together.

### Phase 2: Fit room shapes with ParseGen, a recursive-descent-style parser

**Do**
1. Run the second pass, ParseGen, which "fits room shapes onto blueprint patterns using a parser modeled after recursive descent, an algorithm common in compilers" (post text, verbatim).
2. Claim the capability plainly: "Essentially the algorithm can generate any room shape desired with little cost to efficiency" (post text, verbatim). No efficiency measurement, grammar, or shape example is given.

**Check**
- Room shapes fit the blueprint patterns in the clip. No shape catalogue or timing number is stated.

**Why**
Borrowing recursive descent from compilers is the design bet: a parser that consumes a pattern and emits a shape can express any room shape the grammar allows, instead of hard-coding a fixed set of room templates. The "little cost to efficiency" claim is the author's, unmeasured in the retrieved text.

### Phase 3: Plan the release (Asset Store plus free GitHub version)

**Do**
1. "I plan to release this tool as an asset on Unity's Asset Store in Q1 of 2027, along with a free version on GitHub" (post text, verbatim).
2. "The Asset Store version will get ongoing updates and support" (post text, verbatim). The free version's scope is not stated.

**Check**
- Release status at the time of posting: planned, not released. Do not treat ParseGen as obtainable.

**Why**
The dual release (paid with support, free on GitHub) is the distribution plan, stated before release. It is recorded as a plan, not as availability.

### The human method, distilled
1. Split generation into two passes: mark where rooms go, then fit shapes onto the marks.
2. Borrow the parser from compilers instead of inventing a room-shape language from scratch.
3. State the capability claim (any shape, little efficiency cost) in the open, where it can be tested.

**Depth status:** PARTIAL. The two-pass design, the three placement techniques, the parser model, and the release plan are stated by the author. No grammar, code, shape examples, or efficiency measurement is given, the blog was not opened, and the single comment ("calling it parser is stupid but I can't quite tell why", KvasDimas) adds no technique. What would reach FULL: the blog's grammar and worked examples, or the code.

## 6. "What pre-release game optimization actually looks like" (JamesVoron)

Source: https://i.redd.it/iwm4bfljre4i1.gif | r/unity post 1y7v3os (score 51, 3 comments, all retrieved, none technical) | Posted 2026-11-28 15:01 ET | Creator: JamesVoron

Tools used: an unnamed mesh combiner, used during a game jam. No engine version, combiner name, or setting is stated. The post is a GIF, not a video; the "video" is a looping image of a broken-looking game.

This audit records a negative example, not a workflow. Every phase below is the caution the post demonstrates, not a method to follow.

### What happened, as stated

**Do**
1. During a game jam, the team "had optimization issues" and "used a mesh combiner" (post text, verbatim).
2. "Right before release, the game looked like this" (post text, verbatim): the GIF shows the broken result. No description of the breakage beyond the GIF itself is given, and the GIF frames were not reviewed frame by frame in this run.

**Check**
- The check that failed is the pre-release look: the optimization changed how the game looked, and the change was caught only "right before release" (post text, verbatim).

**Why**
A mesh combiner that is applied without a visual check changes the rendered result, not only the cost. The post's lesson is timing: optimization applied late, checked late, leaves no room to undo it. Inference, labeled: the "without a visual check" reading is the auditor's inference from the author's account (optimization, then a broken look discovered at release); the author does not state what checks were or were not run.

### The human method, distilled
1. Optimization is a visual change as well as a performance change; check the look, not only the frame rate.
2. A combiner applied right before release, with the breakage found at the same moment, is a process failure, not a tool failure. No combiner is named or blamed here.

**Depth status:** NO-TOOLING. No combiner is named, no setting or workflow is given, and the comments (one claims the GIF came from a GTA 6 post, one discusses AI benchmarking, one reports a 60 FPS demand to Claude) add no technique. What would reach FULL: the combiner's name and settings, the before/after frame data, and what the combiner broke. Report only; no skill is created from this audit.

## 7. "Animation driven functional calculator with Python and Geometry Nodes" (Chaotic-Zen)

Source: https://v.redd.it/m2nm0iu6ag4i1 | r/blender post 1y81m5z (score 41, 3 comments, all retrieved, none technical) | Posted 2026-11-28 20:01 ET | Creator: Chaotic-Zen

Tools used: Blender, Python, Geometry Nodes. No Blender version, script, node tree, or calculator design detail is stated. The calculator was built for a project requiring a character to interact with a calculator.

This audit reconstructs the workflow as far as the post supports it, step by step. Every phase has three parts: **Do** (the action), **Check** (how the human verifies it), and **Why** (the principle). The video's core method is: build the calculator as a reusable tool driven by keyframe animation, instead of building motion-graphics elements that must be rebuilt on every change request.

### Phase 1: Reject the motion-graphics plan

**Do**
1. Start from the project requirement: a character must interact with a calculator.
2. Note the initial plan: motion graphics, which "would have required us to create new mo-graph elements if there was ever a change request" (post text, verbatim).
3. "I opted to build a reusable tool instead" (post text, verbatim).

**Check**
- The decision criterion is change-request cost: a reusable tool absorbs a new calculation input; mo-graph elements must be rebuilt per change. No change request is reported as having happened.

**Why**
Reusability is chosen on maintenance grounds, not on visual grounds: the calculator's value is that its inputs can change without rebuilding its presentation. The author states the tradeoff before the build, which is why it is recorded as a decision, not as a retrospective justification.

### Phase 2: Build a functional calculator driven by keyframe animation

**Do**
1. Build the calculator inside Blender with Python and Geometry Nodes.
2. Drive it with keyframe animation, "which allowed for full flexibility in calculation inputs" (post text, verbatim).
3. Make it functional: it calculates, rather than merely displaying fixed numbers. No operation, input method, display mechanism, or node is named.

**Check**
- The calculator accepts different calculation inputs through animation and produces the corresponding result. No input, output, or demonstration detail is given in the retrieved text.

**Why**
Animation-driven input is what makes the tool reusable across shots: the calculation is data fed through keyframes, not geometry baked per shot. Geometry Nodes plus Python is the stated implementation pair; how the work splits between them is not stated and is not assumed here.

### The human method, distilled
1. When a change request would force a rebuild, build the reusable tool instead of the one-off graphic.
2. Drive the tool's inputs through animation, so a new input is a new keyframe, not a new asset.

**Depth status:** DEPTH-LIMITED. The decision, the tool pair (Python plus Geometry Nodes), and the animation-driven input design are stated by the author. No script, node tree, input mechanism, calculation, or demonstration detail is given, and the three comments (including "love 80085") add nothing. What would reach FULL: the Python code or node setup, the input-to-display mechanism, and a worked calculation. Report only; no skill is created from this thin evidence. A media download would add the clip's visuals but could not supply the missing code or node tree.

## 8. "How to Use Blender's Batch Renamer" (Ryan King Art)

Source: https://www.youtube.com/watch?v=gwOmE5nUrtk | YouTube, Ryan King Art channel | Uploaded 2026-11-29 | Duration 443 seconds | Captions: ASR English, 233 segments, retrieved in full via the summarizer (metadata only, no media download)

Tools used: Blender, Batch Renamer (built-in, opened with Ctrl+F2). No Blender version is stated in the captions. The video is a beginner quick tip; its value here is exactness, not novelty: every operation is demonstrated with a named example, and the operations chain.

This audit reconstructs the exact workflow shown in the video, step by step, so another agent can follow the same process. Every phase has three parts: **Do** (the action), **Check** (how the human verifies it), and **Why** (the principle). The video's core method is: open the Batch Renamer, pick the scope and the data type, apply one renaming operation at a time, and chain operations with the plus button when one pass is not enough.

### Phase 1: Open the Batch Renamer and pick the scope

**Do**
1. Press Ctrl+F2 to open Blender's Batch Renamer. "To activate Blender's batch renamer, you want to press Control F2" (captions, verbatim).
2. Pick the scope: "Selected" or "All". "If you change it to all, it's going to rename all of the objects in the scene. If you change it to selected, it's only going to affect the selected objects" (captions, verbatim).
3. In the demonstration, the author sets the scope to All.

**Check**
- The Outliner shows which objects the rename will touch. The author opens the Outliner "so you can see all the objects' names" (captions, verbatim) before renaming.

**Why**
Scope first, operation second: the scope decides the blast radius, and the Outliner is the check that the scope is what you think it is. Renaming All when Selected was meant is the failure this phase prevents.

### Phase 2: Pick the data type to rename

**Do**
1. As well as objects, "you can also rename other types of data. So, for example, you could rename collections of objects, and that'll rename the collections. You could rename the materials and many other things in the Blender file" (captions, verbatim).
2. In the demonstration, the author leaves the data type set to Objects.

**Check**
- The data-type setting matches the thing being renamed: objects, collections, materials, or another data type. No other data type is demonstrated.

**Why**
The renamer is a data renamer, not only an object renamer: the same four operations apply to collections and materials, so one tool covers the naming cleanup for the whole file.

### Phase 3: Find and replace, with the case-sensitivity trap

**Do**
1. Pick the Find and Replace type. In Find, type the text to find; in Replace, type the replacement. Demonstration: find "cube", replace with "square", click OK: "all the cube objects, they were renamed to square. So, square and then .001, 2, 3, and so on" (captions, verbatim).
2. Note the case-sensitive button: with it on, "it's only going to rename it if it has a capital letter" (captions, verbatim).
3. Demonstration of the trap: find "object", replace with "3D model", case sensitivity on, search text lowercase "o": "you can see it didn't actually rename all these objects" (captions, verbatim). Redo with case sensitivity off, or with a capital "O", and the rename lands: "renamed all the objects to 3D model" (captions, verbatim).

**Check**
- After OK, the Outliner shows the new names with Blender's automatic numeric suffixes (.001, .002, and so on) where names would otherwise collide: "there can't be any objects with the same exact name" (captions, verbatim).
- If nothing renamed, check the case-sensitivity button and the case of the search text before assuming the tool failed.

**Why**
Case sensitivity is the silent failure mode of find-and-replace: the operation runs, renames nothing, and reports no error. The author's two-pass demonstration (failed with lowercase, landed with capital or with the button off) is the diagnosis procedure for exactly that failure.

### Phase 4: Set name (new name, prefix, or suffix)

**Do**
1. Pick the Set Name type. It has three methods: "You can create a completely new name or you can just add something at the very beginning, which is the prefix, or you can just add something at the very end, which is the suffix" (captions, verbatim).
2. New name demonstration: type "my 3D model", click OK: every object becomes "my 3D model" plus automatic numeric suffixes, then undo with Ctrl+Z.
3. Prefix demonstration: add "my 3D model " (with a trailing space) as a prefix: "you can see it says my 3D model at the beginning of every single object. So my 3D model Suzanne, my 3D model square, and so on" (captions, verbatim). Undo.
4. Suffix demonstration: add " blender" (with a leading space) as a suffix: "at the very end, there is a space and then blender at the end of every single model" (captions, verbatim). Undo.

**Check**
- New name: every object shares the base name with a unique numeric suffix. Prefix: the prefix appears at the start of every name, with the space preserved. Suffix: the suffix appears at the end of every name, with the space preserved. The author undoes each demonstration with Ctrl+Z before the next, so each check is on a clean state.

**Why**
Prefix and suffix preserve the existing name while adding a marker; a new name discards it. The trailing and leading spaces in the demonstrations are load-bearing: without them, the marker runs into the old name. Undo between demonstrations is what keeps each operation's effect attributable.

### Phase 5: Strip characters (spaces, digits, punctuation, from start or end)

**Do**
1. Pick the Strip Characters type. It removes a chosen character class "from the starting or the ending" (captions, verbatim). Classes: "spaces, digits, which are numbers, or punctuation, which are different like random characters" (captions, verbatim).
2. Spaces from the start: add extra spaces to names, strip spaces from the start, click OK: "those extra spaces were removed" (captions, verbatim).
3. Spaces from the end, then digits from the end: add random numbers to the ends of names, strip digits from the end: "it got rid of the digits. However, you can see it still added the .001 002 and so on because all the objects have to have separate names" (captions, verbatim).
4. Punctuation from the end: add slashes, an at symbol, and a hashtag to names, strip punctuation from the end: "it cleaned it up and got rid of them" (captions, verbatim).

**Check**
- The named character class is gone from the named end, and only from that end. The automatic numeric suffixes remain, because Blender still requires unique names.

**Why**
Strip is the cleanup operation: it removes the junk characters that accumulate in imported or generated names, from exactly one end, without touching the meaningful part of the name. The suffixes surviving the strip is the reminder that uniqueness is enforced by Blender, not by the renamer.

### Phase 6: Change case, then chain operations with the plus button

**Do**
1. Pick the Change Case type: "you can make everything uppercase or lowercase" (captions, verbatim). Demonstration: uppercase, then lowercase, then title case ("the very starting word is always going to be a capital letter", captions, verbatim).
2. Chain operations: press Ctrl+F2 again, "click on the plus here and you can add multiple operations" (captions, verbatim).
3. Chained demonstration, three operations at once: (a) strip digits from the start, (b) strip punctuation from the end, (c) change case to lowercase. Click OK: "it made everything lowercase. It also got rid of those numbers at the starting and then also those weird characters at the end" (captions, verbatim).

**Check**
- Each operation's effect is visible in the final names: digits gone from the start, punctuation gone from the end, all lowercase. The chain runs in the order listed.

**Why**
Chaining is what turns four small operations into one naming rule: strip the junk from both ends, then normalize the case, in a single pass. A naming convention that needs three separate renames will drift; a chained rule can be reapplied identically.

### The human method, distilled
1. Scope first (Selected or All), data type second, operation third; check the scope in the Outliner before committing.
2. When a find-and-replace renames nothing, check case sensitivity and the case of the search text before anything else.
3. Undo between demonstrations, so each operation is judged on a clean state.
4. Chain the operations into one rule (strip, strip, case) instead of running three separate renames.

**Depth status:** FULL. The ASR captions cover the whole video (233 segments), every operation is demonstrated with a named example, and the case-sensitivity trap plus the chained-operation demonstration are both shown with their outcomes. The only unknown is the Blender version, which the captions do not state. No media download was needed: the captions are the transcript.

## Have-vs-need: Aegis (primary)

Repo evidence is from `references/aegis-pipeline-inventory.md` (audit 2026-09-26). A tool is HAVE only with that evidence.

| Tool / stage | Found in | Status | Repo evidence | Recommendation |
|---|---|---|---|---|
| Rigged vehicle asset with LODs and PBR textures (Blender, Substance Painter, Unreal Chaos Vehicle) | Audit 1 | PARTIAL | HAVE: UV via xatlas, OptiX baking, LODs, ORM packing. NEED: no rigging stage, no manual retopo stage, no PBR import/material validation gate | Watchlist. The automated foundry already covers UV/bake/LOD; Audit 1 is a worked packaging and rigging reference, not a replacement. Its polygon range and LOD count are calibration anchors for the prepared perf-budget artifact |
| Vehicle rigging and weight painting (spring-leaf deformation, constraints) | Audit 1 | NEED | No rigging / skinning / animation-retarget stage in the foundry | Watchlist, with the P1 rigging gap alert above. Vehicle rigging does not fill the character rigging gap, but the constraint-driven pose pattern (one pose drives shaft, axle, spring, steering wheel) transfers to any future rig stage |
| Per-asset performance budget stated as numbers (45k-75k polygons, 4 LODs, 2K textures, mobile/low-end target) | Audit 1 | PARTIAL | NEED: no per-asset performance budgets in the inventory | Backlog. Check these numbers against the prepared perf-budget artifact; they are one vendor's stated budget, not a measured foundry standard |
| Hand-painted texture via print, paint, photograph, project, Kuwahara blend | Audit 2 | NEED | No hand-painted texture stage; concept-to-input generation is HAVE in `intake/` | Watchlist. Physical detour is not a foundry stage; the projection-plus-filter pattern is a look-dev reference for stylized assets |
| Phoneme shape-key lip-sync driven by Sound to Samples | Audit 2 | NEED | No lip-sync or phoneme stage | Skip for Aegis. No character dialogue pipeline exists in the foundry; keep as a reference pattern only |
| Per-frame water-line shader data (Unity URP, pixel-snapped 2D water) | Audit 3 | NEED | No 2D water shader stage; UE client is in the separate Aetheria repo, not audited | Skip for Aegis. Unity URP technique, not transferable to the UE foundry as stated |
| Unified planet renderer (TerraGen: terrain, ocean, clouds, atmosphere in one Unity codebase) | Audit 4 | NEED | No planet-terrain stage; deterministic Rust zone sim is HAVE, at a different scale | Watchlist. The unification principle (shared depth/clip/lighting decisions in one codebase) and the Fresnel ocean fix transfer as design lessons; the Unity implementation does not |
| ParseGen recursive-descent room fitting (Blueprints plus parser) | Audit 5 | NEED | No procedural room-generation stage in the inventory; lore compiler and procgen-adjacent tooling are HAVE elsewhere | Watchlist. Two-pass pattern (place, then fit) is the transferable part; the tool itself is unreleased |
| Mesh combiner (unnamed) | Audit 6 | NEED | No mesh-combining stage named in the inventory | Skip. Negative example: an unnamed combiner applied late, with the breakage found at release. No adoption case; the lesson is to check the look, not only the frame rate |
| Animation-driven calculator (Python plus Geometry Nodes) | Audit 7 | NEED | No Blender calculator or animation-driven tool stage | Skip for Aegis. Blender-internal reusable-tool pattern; no foundry equivalent is needed |
| Blender Batch Renamer naming cleanup (find/replace, set name, strip, case, chaining) | Audit 8 | PARTIAL | NEED: no automated engine import validation gate | Backlog, adjacent to the P1 import-validation gap. The renamer is the manual naming step a gate would enforce; it is not the gate. Next step: encode its strip and case rules as naming checks in the gate design |

## Have-vs-need: 2d3d

Repo evidence is from `references/2d3d-pipeline-inventory.md` (audit 2026-09-26, Godot 4.7.2, Mobile renderer, Jolt).

| Tool / stage | Found in | Status | Repo evidence | Recommendation |
|---|---|---|---|---|
| Rigged asset with 4 LODs, PBR slots, packaged deliverables | Audit 1 | PARTIAL | HAVE: pixelize plus asset installer with manifest and provenance; QA gates. NEED: production-conversion stage (retopo, UV, rig, LOD, compression), roadmap rec 20 | Backlog, P1 gap alert above. Audit 1 supplies the worked example the prepared conversion-stage artifact lacks: rig, LOD, and packaging in one asset. Still missing from the example: retopo, UV layout, compression |
| Vehicle rigging with constraints and weight-painted deformation | Audit 1 | NEED | No rigging stage; generated art stand-ins are procedural rigs | Watchlist. 2d3d has no vehicle rigging need stated; the constraint pattern is reference only |
| Per-asset budget (polygon range, LOD count, 2K textures) | Audit 1 | PARTIAL | HAVE: QA gates and suite floor. NEED: no per-asset perf budgets stated | Watchlist. The stated range is a vendor budget, not a 2d3d measurement; use as a comparison point, not a standard |
| Photo-projection texturing with Kuwahara blend | Audit 2 | PARTIAL | HAVE: projection painting onto fitted geometry (`projection_set.gd`, ULR-style plate blending) | Watchlist. 2d3d already projects plates onto geometry; Audit 2 adds the physical print-and-paint source and the Kuwahara blend as a look-dev variant, not a new stage |
| Phoneme shape-key lip-sync (Sound to Samples) | Audit 2 | NEED | No lip-sync stage | Skip. No dialogue-driven character animation in the 2d3d scope as inventoried |
| 2D water shader with per-frame water line | Audit 3 | NEED | No water shader stage in the inventory | Skip. Unity URP technique; 2d3d is Godot Mobile renderer. The per-frame data contract (tell the shader the line and wetness) transfers as a design pattern only |
| Unified planet renderer (TerraGen) | Audit 4 | NEED | No planet-terrain stage | Skip. Planetary scale is outside 2d3d's scope; the descent-failure separation is a general lesson, not an adoption |
| ParseGen room fitting | Audit 5 | NEED | No procedural room-generation stage; level content is authored | Watchlist. Two-pass blueprint-plus-parser pattern is relevant if procedural rooms ever enter scope |
| Mesh combiner (unnamed) | Audit 6 | NEED | No mesh-combining stage | Skip. Negative example only |
| Animation-driven calculator (Python plus Geometry Nodes) | Audit 7 | NEED | No equivalent stage | Skip. Blender-internal tool pattern; 2d3d's pipeline is Python plus GDScript, but no calculator-style reusable animation tool is needed |
| Batch Renamer naming cleanup | Audit 8 | PARTIAL | NEED: asset import validation gate (`qa/asset_validate.py`), roadmap rec 9, P1 | Backlog, adjacent to the P1 gate. The renamer's operations (strip digits/punctuation, normalize case, prefix/suffix) are exactly the naming rules the gate should check. Next step: encode them as gate checks; the manual renamer stays the fix-up tool when a check fails |

## Have-vs-need: Desktop City

Repo evidence is from `references/desktop-city-pipeline-inventory.md` (Godot 4.7.2, PRD v1.5; deliberately independent of Aegis).

| Tool / stage | Found in | Status | Repo evidence | Recommendation |
|---|---|---|---|---|
| Rigged vehicle asset, LODs, PBR textures | Audit 1 | NEED (by design) | No retopology, rigging, or 3D collision processing imposed on static buildings (PRD 17.1); Blender sprite-render path is HAVE | Skip. Static-building sprites do not need vehicle rigs or LODs. The packaging layout (one rig, separated LOD meshes) is reference only |
| Hand-painted miniature texture projection | Audit 2 | NEED (by design) | Procedural authoring and sprite contract are HAVE; hand-painted physical miniature texture is not a stage | Skip. Desktop City's look comes from the Blender sprite path and procedural art, not from physical miniatures |
| 2D water shader (Unity URP) | Audit 3 | NEED | No water shader stage; sprite-based presentation | Skip. Unity technique; the pixel-snap principle is already native to the sprite contract |
| Unified planet renderer (TerraGen) | Audit 4 | NEED | No planet-terrain stage; city procgen is HAVE | Skip. Planetary scale, not city scale |
| ParseGen room fitting | Audit 5 | PARTIAL | HAVE: procedural authoring (`building_families.py`, `facade_parts.py`, `city_*` family) | Watchlist. The blueprint-plus-parser two-pass pattern is adjacent to Desktop City's procedural building families; no adoption case while buildings are authored and generated by the existing family tools |
| Mesh combiner (unnamed) | Audit 6 | NEED (by design) | Sprite output is the contract; mesh combining is not a stage | Skip. Negative example only |
| Animation-driven calculator | Audit 7 | NEED | No equivalent stage | Skip. No calculator-style prop interaction in scope |
| Batch Renamer naming cleanup | Audit 8 | PARTIAL | HAVE: sprite contract and standards (`asset_standards.py`, stable IDs). NEED: no naming-cleanup tool named | Watchlist. Naming discipline is already a contract here; the renamer is a Blender-side fix-up tool for asset authors, not a pipeline change |

## Have-vs-need: Solarempire

Repo evidence is from `references/solarempire-pipeline-inventory.md` (asset pipeline with audit, prepare, segment, retopo, rig, uv, bake, lods, export stages; Godot import gate still missing).

| Tool / stage | Found in | Status | Repo evidence | Recommendation |
|---|---|---|---|---|
| Rigged asset with LODs and PBR textures | Audit 1 | HAVE | Stages `retopo`, `rig`, `uv`, `bake`, `lods`, `export` exist; per-class export profiles exist | No action. Audit 1 confirms the pipeline already has these stages; the Blender plus Chaos Vehicle tool choices are alternates, not gaps. The five-package layout is a packaging reference for the export stage |
| Vehicle rigging with constraints | Audit 1 | HAVE / NEED | HAVE: rig stage (`stages/rig.py`). NEED: no spring-leaf vehicle deformation example | Watchlist for the constraint pattern only. The rig stage itself is not a gap here |
| Per-asset budget (polygon range, LOD count, 2K textures) | Audit 1 | PARTIAL | HAVE: per-asset audit plus optimization reports with measured figures. NEED: export budgets are oracle budgets pending re-measurement (ADR 0003) | Watchlist. Audit 1's stated budget is a vendor claim, not a measurement; it does not replace re-measuring against a real Godot importer |
| Hand-painted texture projection | Audit 2 | NEED | No hand-painted texture stage; concept PNG is visual authority | Skip. Solarempire's pipeline is Meshy-GLB plus concept-PNG driven; physical miniature texturing is outside it |
| 2D water shader (Unity URP) | Audit 3 | NEED | No water shader stage | Skip. Spacecraft/station pipeline, not a water game |
| Unified planet renderer (TerraGen) | Audit 4 | NEED | No planet-terrain stage | Skip. Spacecraft/station pipeline, not planetary terrain, though the ocean Fresnel fix is a rendering lesson worth keeping on file |
| ParseGen room fitting | Audit 5 | NEED | No procedural room-generation stage | Skip. Station interiors are not generated by a room parser in the inventoried pipeline |
| Mesh combiner (unnamed) | Audit 6 | NEED | No mesh-combining stage | Skip. Negative example only |
| Animation-driven calculator | Audit 7 | NEED | No equivalent stage | Skip. No such prop tool in scope |
| Batch Renamer naming cleanup | Audit 8 | PARTIAL | NEED: no Godot import validation gate (nothing to validate into yet, per inventory) | Watchlist. Naming cleanup in Blender is pre-import hygiene; it does not fill the Godot import gate gap, which waits on a Godot project existing |

## Watchlist trending

The automated trend script (`bin/trend_watchlist.py`) was run and then corrected by hand, following the 2026-11-28 precedent: its token-overlap matching fires on generic words (Blender, Substance Painter, Unity, Geometry Nodes, Delaunay) and produces false reappearances. The backup taken before the run is preserved at `hidden_files/scout-2026-11-29/tooling-watchlist-before-2026-11-29.md`. Only the genuine annotations below were kept in `references/tooling-watchlist.md`. Do not re-apply the raw script output.

Genuine reappearances and annotations, 2026-11-29: none. No extracted tool today is a genuine reappearance of an existing watchlist row. Related but distinct, explicitly not annotated as reappearances:

- Floating origin plus double precision (TerraGen, Audit 4) vs the 2026-11-12 Procedural PNW forest stack row: same technique family, different engine (Unity vs C++/DirectX 12 custom) and different project. Related, not a reappearance.
- Delaunay Triangulation (ParseGen, Audit 5) vs the 2026-11-22 BurstTriangulator Delaunay floors row: same algorithm family, different use (blueprint patterns vs floor meshes). Related, not a reappearance.
- Unity URP procedural planet (TerraGen, Audit 4) vs the 2026-11-27 El-Jomo planet row: different author, different stack, different project. Distinct row added.
- Substance Painter, Blender, Unreal Engine, and Geometry Nodes generic rows: Audit 1, 7, and 8 use the tools in different pipelines from the ones those rows track. Not genuine reappearances.
- Godot cheap ground fog and Nubis3 cloud-painting rows: no fog or cloud-painting technique in today's audits. Not reappearances.

New watchlist additions, 2026-11-29 (8 rows, append-only file): Indian Truck rigged vehicle asset pack (Blender plus Substance Painter plus Unreal Chaos Vehicle, 45k-75k polygons, 4 LODs, 2K PBR slots); TerraGen unified planet renderer (Unity, 20 km to 2,000 km planets, Fresnel ocean fix, Asset Store review); ParseGen recursive-descent room generation (Blueprints plus parser, Q1 2027 planned release); Blender Batch Renamer naming cleanup (Ctrl+F2, four operations, chaining); hand-painted miniature texture projection with Kuwahara blend (print, paint, photograph, project); Sound to Samples phoneme lip-sync (A-E-I-O-U shape keys from a .wav); animation-driven functional calculator (Python plus Geometry Nodes); unnamed mesh combiner pre-release breakage (negative example, no adoption).

## Gap recommendations

1. **Check Audit 1 against both prepared fix artifacts.** Diff the Indian Truck's rig, LOD, texture-slot, and packaging layout against `2d3d/production-conversion-stage.md` (rig, LOD, and packaging present; retopo, UV, compression still missing in the example) and its polygon range against `aegis-pipeline/perf-budgets.md` (one vendor budget as a calibration anchor, not a standard). Unblocks: generated-mesh-to-game-mesh conversion in 2d3d, and per-asset budgets in Aegis. Next step: record the missing pieces (retopo, UV layout, compression, texel density, draw calls) as still-open in both artifacts.
2. **Encode Batch Renamer rules as naming checks in the 2d3d import-validation gate design.** The renamer's operations (strip digits and punctuation from either end, normalize case, prefix/suffix) are exactly the naming hygiene the P1 gate (roadmap rec 9) should verify. Next step: write the checks (naming, plus the existing dimensions, pivots, frame-manifest, and provenance checks) into the gate design; keep the Batch Renamer itself as the manual fix-up tool when a check fails. Unblocks: the 2d3d import gate, adjacent to the Aegis UE import gate.
3. **Keep TerraGen on the watchlist as the planet-scale reference, and do not port it.** Its transferable content is design discipline (one codebase for shared depth/clip/lighting decisions; separate the descent failures; the Fresnel 2% ocean fix), not Unity code. Next step: none until a planet-scale need appears in a Godot project (Valkyrie's Pellune Island is authored terrain, not a 2,000 km planet). Unblocks: nothing today; prevents a premature Unity-to-Godot port.
4. **Keep ParseGen on the watchlist for procedural rooms.** The two-pass pattern (Blueprint placement, then parser fitting) is the transferable part, and the tool is unreleased (planned Q1 2027, free GitHub version promised). Next step: re-check at release for the grammar and worked examples; do not build on the post text alone. Unblocks: procedural room generation if it ever enters scope for any repo.
5. **Keep the hand-painted projection method as a look-dev reference for 2d3d.** 2d3d already has projection painting; Audit 2 adds a physical source (print, paint, photograph) and a Kuwahara blend step. Next step: none until a stylized asset needs a hand-painted miniature look. Unblocks: nothing today; the method is recorded so it is not rediscovered later.

## Explicit non-goals

- Procedurally Generated Touge (Neat-Employ1455, r/proceduralgeneration, 1y7p9gt, relevance 30.4): held back from deep analysis under the 8-video cap. Evidence: one sentence ("entirely procedurally generated using Unity splines, pooling system and realtime mesh generation") plus two non-technical comments. Correctly held: the Batch Renamer audit (full captions, naming-gap relevance) took the eighth slot. The spline-plus-pooling-plus-realtime-mesh pattern is recorded here, not as an audit, and no watchlist row was added for it on this thin evidence.
- Kiruna Day Pack backpack (skillerdose) and Douglas fir in Houdini (holtbryan13): already audited 2026-11-28, re-scanned in the overlapping window, no new evidence retrieved. Correctly not re-audited.
- YouTube pin-cloth tutorial (TD6iZAnUVyE, Ryan King Art, 323s): re-scanned today, already checked 2026-11-28 (description-only signal, beginner tip). No new evidence. Correctly not re-audited, no download spent.
- The other 9 YouTube videos in the 14-day window: already in yesterday's scan; no new evidence. Correctly not re-audited. Two channels (Ducky3D, KaizenTutorials) were bot-walled during extraction, so their videos are missing from today's scan entirely; no sign-in or cookie bypass was attempted, and no claim is made about their content.
- Remaining 27 Reddit video posts below the top 8: showcase clips with zero or thin tooling signal (horror-game stop-motion aesthetic, 1KB JavaScript game, ragdoll falls, vibe-coded beach, dialogue-system devlog, wall destruction in an RTS, neurally rendered object, and similar). Correctly skipped under the 8-video cap. Two near-misses are named here so they are not lost: the Voidless Monarch free 3D pixel-model tool (r/aigamedev, prompt-to-sprite-stacks) and the 3,822 open-sourced Three.js dioramas (r/threejs, HuggingFace dataset); both are product/dataset announcements, not workflows, and neither was deep-analyzed.
- r/comfyui coverage: the scan returned HTTP 429 for r/comfyui, so comfyui video posts may be undercounted in this window. Recorded as a coverage gap, not as an absence of comfyui posts.

## skill_library artifacts

Staged in `~/workspace/video-tooling-scout-public/` (publishing route per the skill, step 8; push and verification are recorded in the Evidence section below):

New skills (6), each with frontmatter name/description, Purpose, Source with URL, Tools used, phases with Do/Check/Why, human method distilled, Depth status:

- `characters/rigged-vehicle-asset-pack-blender-unreal` (Audit 1, PARTIAL)
- `materials-shaders/hand-painted-miniature-texture-projection` (Audit 2, PARTIAL)
- `engine-runtime/unity-urp-2d-water-line-shader` (Audit 3, PARTIAL)
- `procgen-worlds/unity-terragen-unified-planet-renderer` (Audit 4, PARTIAL)
- `procgen-worlds/parsegen-recursive-descent-room-generation` (Audit 5, PARTIAL)
- `automation/blender-batch-renamer-naming-cleanup` (Audit 8, FULL)

Report-only, no skill: Audit 6 (NO-TOOLING, unnamed combiner, no workflow) and Audit 7 (DEPTH-LIMITED, no code or node detail; thin evidence must not be padded into a skill).

Full report published to `docs/scout-reports/have-vs-need-2026-11-29.md` in the same staging tree, with the `docs/scout-reports/README.md` index updated. New watchlist rows synced into the repo mirror's `video-tooling-scout/references/tooling-watchlist.md`. New skill rows added to the grouped table in `skills/README.md` under their categories, and the root README skill/category counts updated (chronological prose not added, per the 2026-10-20 rule).

## Evidence and working files

- Reddit scan (saved, includes the comfyui 429 warning line before the JSON): `hidden_files/scout-2026-11-29/reddit.json`
- YouTube first scan (SSL failure, all 11 channels): `hidden_files/scout-2026-11-29/youtube.json`
- YouTube re-scan after the CA refresh (11 videos, 2 bot-wall warnings): `hidden_files/scout-2026-11-29/youtube2.json`
- Full post texts for the 7 audited Reddit posts (Arctic Shift): `hidden_files/scout-2026-11-29/fulltext.json`
- Comment fetches for the 7 audited Reddit posts (Arctic Shift, 800-character truncation per comment): `hidden_files/scout-2026-11-29/comments.json`
- Batch Renamer captions check (ASR captions, 233 segments, metadata only, no media download): `hidden_files/scout-2026-11-29/summarize-gwOmE5nUrtk.log` and the summarizer workdir `~/workspace/custom-skills/local-video-summarizer/work/gwOmE5nUrtk/result.json`
- Watchlist before this run's annotations: `hidden_files/scout-2026-11-29/tooling-watchlist-before-2026-11-29.md`
- YouTube recovery: the first scan failed on all 11 channels with SSL CERTIFICATE_VERIFY_FAILED (self-signed certificate, sandbox egress proxy MITM). The current Hatch egress CA was appended from `/usr/local/share/ca-certificates/hatch-egress-ca.crt` to the certifi bundle of the video-summarizer venv (`~/workspace/skills/video-summarizer/.venv/`, the venv whose yt-dlp the YouTube scanner uses), and the re-scan then returned 11 videos. Two channels still failed with a YouTube bot sign-in wall during full extraction; no bypass was attempted.
- Comment coverage limitation: the fetch script truncates each comment body to 800 characters. Two TerraGen comments (the 1e9 clip-plane sentence and the 64x64 per-face sky sentence) are cut mid-sentence; those gaps are stated in Audit 4, and no claim in this report depends on the unretrieved text.
- No media downloads, no live browser, no posts, comments, or votes anywhere in this run.
