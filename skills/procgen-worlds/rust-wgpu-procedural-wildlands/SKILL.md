---
name: rust-wgpu-procedural-wildlands
description: "Render procedural wildlands in Rust with wgpu and WGSL: hash-rebuilt grass drawn by compute plus indirect draws, space-colonization trees with eight-view imposter LOD, fractured stones from a displaced sphere grid, and raymarched clouds cached into a tiled sky image. Trigger when a custom engine needs code-generated nature that holds up in the browser through WebGPU and natively through DirectX 12 and Metal."
---

# Procedural Wildlands in Rust/wgpu/WGSL: Hash Grass, Colonization Trees, Cached-Sky Clouds

## Purpose

This skill reconstructs the rendering workflow from UverseDev's "Procedural Wildlands" (r/GraphicsProgramming, 2026-12-01) so another agent can build the same thing: a nature scene in Rust, wgpu, and WGSL, running natively and in the browser through WebGPU (and natively through DirectX 12 and Metal), where vegetation, stones, and clouds are generated in code. Every phase has three parts: **Do** (the action), **Check** (how the human verifies it), and **Why** (the principle). The core method is: rebuild from a stable hash instead of storing meshes, measure the dispatch trade on your own machine, and cache the expensive sky while naming the seams the cache creates.

## Source

Creator: UverseDev. Scene: Wildlands, a nature scene in Uverse, playable in the browser at a share.uverse.dev link in the post (not opened in this run).

Source: https://www.reddit.com/r/GraphicsProgramming/comments/1ya9rp8/procedural_wildlands_how_the_grass_trees_stones/ (r/GraphicsProgramming post 1ya9rp8, score 43, 4 comments, posted 2026-12-01 12:42 ET).

Evidence: full post text read firsthand (about 3,400 characters, including a vertex-shader code line, references, and failure notes) plus all 4 retrieved comments. The native Reddit clip was not frame-reviewed, and no workflow detail here depends on it. No source code, frame times, blade or tree counts, or hardware figures are stated, except the profiling note in Phase 1 (the author's macOS machine) and the iPhone complaint in Phase 4. AI disclosure, quoted verbatim from the post: "Orbit created the scene under my direction, with the papers and references I found. However, I've written this post by hand manually!" What Orbit is (a model, a tool, an agent) is not explained in the post or comments; do not assume it, and do not claim an MCP or agentic workflow from that disclosure.

## Tools used

Tools used: **Rust**, **wgpu**, **WGSL**, **WebGPU** (browser), **DirectX 12** and **Metal** (native), in the Uverse engine/scene. No crate or wgpu versions are stated.

## Phase 1: Grass, rebuilt per frame from a hash, drawn indirectly

**Do**
1. Rebuild each grass blade every frame on the CPU from a stable hash, so a blade "can come back in the same place without needing to store mesh for each of its blade" (author's wording).
2. On the GPU, run a compute pass that does selection and compacts the plants, then prepares indirect draws.
3. Combine the plant types into one compute dispatch. The author: "At my testing with profiling, it showed that separate compute dispatches cost more than the extra indirect draws, so I was combining the plant types into one dispatch (at least, in my macOS machine)."
4. Build each blade in the vertex shader as a curved Bezier shape, bent by wind strength and direction.
5. Thin the grass with distance (LOD) and widen the remaining blades so the field does not look bare. The vertex-shader line, quoted exactly: `let fuller = pow(1.0 / max(keep, 0.12), 0.6);`
6. Give each blade its own stable rank, "so it gives a gradual fade around the cutoff".
7. Drive wind from two layers of moving noise. The author: "The wind itself is from two layers of moving noise, so its pretty much simple and basic. The tree leans, branches moves, and flutters the leaves. Even a gust moves through both the meadow and canopy."

**Check**
- Profiling on the author's macOS machine is the check for the dispatch decision: separate dispatches cost more than extra indirect draws, so one dispatch wins there. No frame time or blade count is stated, and the author scopes the claim to his machine.
- The field must not look bare at distance: widening survivors is the check against thinning holes. The rank fade must be gradual around the cutoff, not a hard line.
- A gust must move through meadow and canopy together, not one without the other.

**Why**
Hash-rebuilt blades trade CPU rebuild work for memory: no per-blade mesh is stored, and the same hash puts the same blade back in the same place every frame. One dispatch trades extra indirect draws for fewer dispatch overheads, a measured trade on the author's machine, not a universal rule. The widening rule is the coverage answer to LOD thinning: fewer blades must each cover more ground, or the field reads as balding.

## Phase 2: Trees by space colonization, imposters at distance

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

## Phase 3: Stones from a displaced sphere grid, cut and triplanar-mapped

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

## Phase 4: Clouds raymarched into a cached sky image, reprojected per frame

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
Caching the sky is the budget answer to raymarched clouds: most frames reuse most tiles, and only movement or cloud change forces updates. Storing distance with color is what makes reprojection possible at all; without it, a cached tile could not follow the current view. The tile-boundary cuts are the known cost of the cache, and the commenter's even-staleness suggestion is aimed at exactly that cost. The cited background is The Real-Time Volumetric Cloudscapes of Horizon Zero Dawn (SIGGRAPH 2015), linked in the post, and the Ghost of Tsushima procedural grass talk (GDC 2021) for the grass phase.

## AAA studio practice

- **Procedural placement is rules reacting to the land, with wind as a shared field.** Far Cry 5 (Ubisoft Montreal, PlayStation Blog): Houdini and Houdini Engine ecosystem, biome recipes reacting to physical features, grasses reflecting terrain humidity, grass assets oriented on a wind vector map. Source: https://blog.playstation.com/2018/03/22/the-procedural-world-generation-of-far-cry-5/ . Applied here: the two-layer moving-noise wind in Phase 1 must be one shared field sampled by grass, trees, and leaves (the author's own claim), and the automation gate checks that a gust reaches meadow and canopy together instead of trusting the noise setup.
- **Volumetric skies are budgeted as a shader with a millisecond target, modeled and lit logically, and directable.** Guerrilla's Horizon Zero Dawn clouds (SIGGRAPH 2015, Advances in Real-Time Rendering): a volumetric cloud shader handling modeling, animation, and lighting logically, targeting 2 ms GPU performance, filling the sky with evolving results matching reference images across cirrus and major low-level cloud types, lit correctly by time of day. Source: https://advances.realtimerendering.com/s2015/index.html . Applied here as contrast, labeled: Guerrilla raymarches the volume live under a 2 ms budget; this skill caches raymarched tiles instead. The cache is therefore a budget decision that must carry its own budget record (tile size, update cadence, seam check), not a free equivalent of the live shader.
- **Tree form comes from competition for space, with parameters that read as tree characteristics.** Runions, Lane, and Prusinkiewicz, "Modeling Trees with a Space Colonization Algorithm" (Eurographics Workshop on Natural Phenomena, 2007): branches compete for space guided by attraction points, parameters correspond to visually relevant tree characteristics, and form adapts to neighboring plants and obstacles. Source: https://algorithmicbotany.org/papers/colonization.egwnp2007.pdf . This is the paper the skill already cites; the lesson is parameter discipline: record attraction-point count, influence radius, kill distance, and segment length per tree, because those are the controls that decide the silhouette, not the renderer.

### Agent automation

Write `wildlands-manifest.json`: per-system records for grass (hash seed, dispatch mode, profiling machine), trees (colonization parameters, imposter view count of eight, switch distance if measured), stones (noise and cut parameters), and clouds (cache tile grid 8x4, image size 4096x1280 as stated, update cadence, seam verdict, iPhone model and frame rate if ever measured). Gates:
- Dispatch gate: re-profile the one-dispatch vs separate-dispatch trade on each target machine and record the winner per machine; the macOS result never travels to another machine as a rule.
- Wind gate: a gust event must be visible in meadow and canopy in the same capture; grass-only or canopy-only wind fails.
- Tile-seam gate: before/after acceptance pair at tile boundaries after any cache change; the author's stated cuts stay `open` until a pair shows them gone, and the commenter's 4x4 even-staleness suggestion stays labeled as a commenter diagnosis until the author confirms it or a capture proves it.
- Mobile gate: no mobile-performance claim without a named iPhone model and a measured frame rate; the single commenter's report stays a report, not a measurement.

## Failure modes

- **Tile-boundary cuts in the clouds.** Author-stated, with a commenter diagnosis (uneven tile staleness) that is not confirmed by the author. Do not present the 4x4 spread as the author's fix.
- **Poor iPhone performance.** Reported by one commenter, acknowledged by the author, no model or measurement stated. Do not quote a frame rate for the browser path.
- **One dispatch is a measured trade, not a rule.** It won on the author's macOS machine. Re-profile before copying it to other hardware.
- **No counts or timings.** No blade, tree, or stone counts, and no frame times, are stated anywhere in the evidence. Do not invent a cost for this system.

## The human method, distilled

1. **Rebuild from a hash, do not store the mesh.** Stable hashes put every blade back in the same place without per-blade storage.
2. **Measure the dispatch trade on your own machine.** One combined dispatch won on the author's macOS machine; the profiling result, not the pattern, is the decision.
3. **Widen what survives thinning.** LOD must preserve coverage, not just reduce count.
4. **Grow structure from rules, imposters at distance.** Colonization for the crown, eight-view cards when geometry runs out.
5. **Cache the sky, and name the cuts.** Tile caching buys the frame budget and costs visible seams; the author states the seams rather than hiding them.
6. **Cite the papers.** Ghost of Tsushima grass (GDC 2021), space colonization (2007), pipe model (1964), and Horizon Zero Dawn clouds (SIGGRAPH 2015) are all named in the post as the sources of the techniques.

**Depth status:** PARTIAL. Full post text plus all 4 comments. No source code, no frame times, no counts, no iPhone model or measurement, and the clip was not frame-reviewed. What would reach FULL: the Uverse scene source or a profiling capture with counts and frame times on named hardware.
