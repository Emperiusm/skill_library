# Video tooling scout: have-vs-need, 2026-12-12

Run: daily video-tooling-scout, scheduled 08:18 EST, 2026-12-12. Depth-escalation
mode: `pre-approved`, max 2 media downloads per run (Ehsan 2026-09-27).
Window: last 2 days of posts. No live browser anywhere in this loop.
Report location note: this run's report lives in the goal workspace
(`hidden_files/scout-2026-12-12/`); the public copy is published to
skill_library `docs/scout-reports/`, per the skill's step 8.

## Gap alerts

**None this run.** No extracted tool matches a P1/P2 row in
`references/p1-gaps.md` by keyword or by meaning. In particular:

- Blender auto-keying is keyframe hygiene, not rigging, skinning, or
  animation retarget (Aegis P1). It does not fill that gap.
- The village photogrammetry post states a goal of game-ready assets but
  no retopo, UV, rig, LOD, or deviation-metric stage (2d3d P1
  production-conversion; Aegis P1 mesh refinement). It does not fill
  either gap.
- The clay video's coding-agent skill drives three.js scenes and iterates
  on rendered frames. That is adjacent to, but not, the P2 MCP-driven DCC
  loop (agents driving Blender/UE). No MCP is named, no DCC is driven.
  Recorded as adjacent, not as a gap alert.

## Videos scanned

- Reddit (`bin/scan_videos.py 2`): 14 video posts kept (score >= 20)
  from 13 of 23 configured subreddits. 10 subreddits returned HTTP 429
  from Arctic Shift in this run (godot, GraphicsProgramming, blender,
  houdini, aigamedev, comfyui, technicalart, vfx, VoxelGameDev,
  3Dmodeling), so coverage of those subs is a gap this run, not a
  finding of no posts. Subreddits that returned posts: unity,
  unrealengine, threejs, substance3d, photogrammetry, gameassets,
  topology, vibecoding, proceduralgeneration, RealTimeVFX, shaders,
  Simulated, gamedev (no video posts kept from several of these).
- YouTube (`bin/scan_youtube.py`, 2-day window, 11 channels): first scan
  failed on every channel with SSL CERTIFICATE_VERIFY_FAILED (the Hatch
  egress CA had rotated; the running yt-dlp bundle did not carry the new
  CA). Per the skill, the current CA from
  `/usr/local/share/ca-certificates/hatch-egress-ca.crt` was appended to
  the certifi bundle of the venv yt-dlp actually uses, and the scan was
  run once more. The re-scan recovered: 2 videos, 0 warnings. The
  YouTube source is NOT down this run.
- Total scanned: 16 videos (14 Reddit + 2 YouTube). Deeply analyzed: 7
  new audits below. Re-surfaced, not re-audited: the Earth-globe post
  (fully audited 2026-12-11, see below) and the crocodile-leather video
  (audited 2026-12-11). Checked and set aside as no-workflow commentary:
  the Game Awards AI-disclosure video (full captions read; see
  "Checked, no workflow" below).

## Deeply analyzed videos

### 1. "My Procedural Generated Texture creation software :D" (Siden-The-Paladin)

Source: https://www.reddit.com/r/proceduralgeneration/comments/1yhlh3k/ |
r/proceduralgeneration post 1yhlh3k (score 66, 51 comments; 12 retrieved;
full post text unrecoverable this run: Arctic Shift 422 on re-fetch,
PullPush 429) | native Reddit clip (not frame-reviewed).

Tools used: the author's own unnamed texture software. No name, version,
engine, export format, or node/parameter name is stated anywhere in the
retrieved evidence. The author describes it only as "a substance
designer/painter alternative with dials instead of nodes for simplicity."

This audit reconstructs what the post and comments actually state. The
video's core method, as stated by the author, is: turn dials instead of
wiring nodes, then capture the texture (and paint smart materials onto
3D meshes).

### Phase 1: Dial in a texture instead of wiring nodes

**Do**
1. Use the author's software, which replaces a node graph with dials.
   (Inference, labelled: the dials are presumably parameter presets; no
   dial name, range, or value is stated.)
2. Capture the result: the author says captures shown were at 1k and
   "You can capture them at 4k."

**Check**
- The author's own examples: a "Retro look" image, a "4k one with
  moss," and further captures linked in comments. No quality metric is
  stated.

**Why**
The author's stated pitch is simplicity: dials instead of nodes. No
further principle is stated in the retrieved evidence.

### Phase 2: Paint with smart materials on 3D meshes (claimed)

**Do**
1. Per the author: "create your own, and even paint with smart
   materials on 3d meshes lol." No mesh, format, or painting step is
   shown or described beyond that sentence.

**Check**
- One linked image is offered as evidence of mesh painting. It was not
  inspected frame by frame; no claim is made about it beyond the
  author's caption.

**Why**
Not stated. Inference, labelled: the author is positioning the tool as
both a texture generator and a painter, i.e. a Substance Designer +
Painter replacement in one program.

### Pricing and reception (comments, attributed)

- Author: "its got a free version and a paid version at only 15 bucks
  for 1500 textures - all modifiable, create your own."
- Author is "looking for people to try it out" via DM.
- Commenters (OutsideProperty382, SoberSeahorse): "the textures are low
  quality," "All the textures are a little meh." No rebuttal with
  parameters or comparisons is in the retrieved comments.

### The human method, distilled

1. Dials over nodes, as a simplicity pitch (author's words: "with dials
   instead of nodes for simplicity").
2. No other decision habit is supported by the retrieved evidence.

**Depth status:** DEPTH-LIMITED (native clip not frame-reviewed; full
post text unrecoverable; no tool name, parameters, formats, or node
names in the retrieved evidence; a media download does not apply to a
native Reddit clip under this run's allowance, and would add only the
clip's visuals, not the missing parameters).

---

### 2. "FREE voxel plugin!!" (Lord_GkZ)

Source: https://www.reddit.com/r/unrealengine/comments/1yhm28h/ |
r/unrealengine post 1yhm28h (score 21, 10 comments; 8 retrieved on a
second fetch after the first returned an Arctic Shift 422; full post
text recovered) | YouTube demo linked in the post (not downloaded; the
demo was not inspected beyond the post text).

Tools used: "Ultimate Voxel Worlds," a free C++ plugin for Unreal Engine
5.8, listed on Fab:
https://www.fab.com/listings/78cd3a13-7a32-47e1-a4ef-7d05b0ea5a4d
(Fab page not inspected; no live browser in this loop). No plugin
version beyond "for UE 5.8" is stated.

This audit reconstructs the workflow as stated in the post. The video's
core method is: design the world visually with a graph and a 3D feature
editor, then explore and edit that same world in-game.

### Phase 1: Decide biomes with a graph

**Do**
1. "Use a graph to decide where oceans, mountains, and forests form
   [or any biome imaginable]."
2. "Set rules for details like where snow starts appearing on a slope
   or which rock can contain an ore vein."

**Check**
- The stated check is visual: the world is designed visually, then
  explored in-game. No graph node names, rule values, or preview
  mechanism are stated.

**Why**
The author's stated goal: "a way to design a world visually and then
explore and edit that same world in-game." Design-time and play-time
are the same world, not an export step.

### Phase 2: Paint features block by block in the 3D feature editor

**Do**
1. Open the 3D feature editor and "paint a tree or building block by
   block and give it variations."

**Check**
- Variations are the check: a painted feature must read as varied, not
  stamped identical. No variation parameter is stated.

**Why**
Hand-painted features plus graph rules: the graph places biomes, the
editor authors the things inside them. (Inference, labelled, from the
post's structure.)

### Phase 3: Blend biome transitions (author's comment reply)

**Do**
1. Per the author's reply to a commenter asking about coastline /
   riverbed-to-mountain transitions: "we have biome blending rules
   that allow you to do that specifically, blend the visual cubes and
   blend height how you want it."

**Check**
- The commenter's stated failure mode: "harsh stair-step walls along
  biome borders." The author's answer is blending rules for both
  visuals and height. No blend distance or falloff value is stated.

**Why**
Transitions are where voxel worlds betray their grid. Blending both
the cubes and the height is the author's answer to the stair-step
problem.

### Platform note (comments, attributed)

- Commenter: "It says windows only, so safe to assume it dont work for
  mobile games development?" Author: "I havent tested it thats why,
  but should work on other platforms too." Treat Windows-only as the
  listing's stated position and cross-platform as untested author
  expectation, not a verified claim.

### The human method, distilled

1. Design visually, play in the same world: no separate export step
   between authoring and exploring (author's stated goal).
2. Rules for placement, painting for features: graphs decide where
   biomes and details go; the editor authors the features themselves.
3. Blend both look and height at biome borders, or the grid shows.

**Depth status:** PARTIAL (full post text + 8 of 10 comments; no demo
breakdown, no graph node names, no numeric rules, Fab page not
inspected).

---

### 3. "I tried to make Unreal's Path Tracer look like real brick stop motion. A short wordless film" (jsantos98 / Muddlebrick Studios)

Source: https://www.reddit.com/r/unrealengine/comments/1yigecw/ |
r/unrealengine post 1yigecw (score 28, 6 comments; all 6 retrieved;
full post text recovered) | film: https://youtu.be/Z3ig321x15Y
("He Dug for Weeks... Straight Into the Cafeteria," Muddlebrick
Studios, 145 s, 117 views; wordless). No captions exist because the
film is wordless. Metadata only: description states brick shapes from
The LDraw Parts Library (ldraw.org, CC BY), sound effects from Sonniss
GDC Game Audio Bundles, voices from freesound.org (CC0).

Tools used: Unreal Engine 5.8 with the Path Tracer; brick shapes from
the LDraw Parts Library; ElevenLabs for "music and most sound effects"
(post text; the author adds "The pictures aren't AI"). No Path Tracer
sample counts, light settings, or render values are stated anywhere in
the retrieved evidence.

This audit reconstructs the look-dev recipe as stated by the author in
the post and comments. The film's core method is: real-size parts,
split frame rates, and small physical defects carry the illusion; the
renderer must not look clean.

### Phase 1: Build from real-size brick parts

**Do**
1. Build the models "from real-size brick parts" (LDraw parts).
2. Keep the parts' real proportions; the story is a prisoner, a spoon,
   and a tunnel, with no dialogue.

**Check**
- The author asks viewers: "What breaks the illusion for you? I'd like
  to hear where it still looks like CG." Viewer feedback is the QA
  loop in this post.

**Why**
Real-size parts make the macro camera and the defects read at the
right scale. (Inference, labelled: the author never states this
principle, but the post's emphasis on real size + macro depth of
field supports it.)

### Phase 2: Split the frame rates

**Do**
1. Move the figures "at 12 drawings a second while the camera moves
   at 24, so the camera stays smooth like a real motion-control rig."

**Check**
- Watch for the split: stepped figures against a smooth camera. The
  author names this as the motion-control-rig effect.

**Why**
The 12/24 split is the stop-motion signature: the figures step, the
camera glides. A single frame rate for both would read as ordinary CG
animation.

### Phase 3: Add the small physical defects

**Do**
1. Use "macro depth of field, slightly rounded edges and small seating
   errors in the bricks."
2. Add "some seating error and colour variation between batches" (author
   comment reply). The author confirms "the edge rounding is very
   small" and that "the curved parts can facet in macro close-ups."
3. Deliberately omit what is not yet solved: "no dust or fingerprints
   yet," and "The missing logos on the studs are on purpose" (not
   affiliated with any toy brand).

**Check**
- Commenters named the remaining tells: a chest that "looks really
  flat" around 1:19, parts that look "perfectly pristine," low-poly /
  hard normals in places, missing brand markings on pins. The author
  accepted most of these ("You're right on most of it").

**Why**
The defects are the realism: seating errors, batch colour variation,
and rounded edges are what a real brick shoot has and a clean render
lacks. The author's stated hardest part: "making it feel like a real
tabletop shoot."

### Phase 4: Paint as whole shapes, not drawn lines (author's other video)

**Do**
1. Per the author's comment: in the related "Wet Bench" video, "the
   paint appears as a whole shape at once, instead of a line being
   drawn." Real stop-motion paint marks "would need to be stickers or
   paint, and that would be a real pain in a real stop-motion clip."

**Check**
- Not demonstrated in this film's retrieved evidence; recorded here
  only as the author's stated related technique, attributed to the
  comment.

**Why**
A drawn line would betray the medium: paint in a brick world arrives
as a sticker or a painted shape, not as a stroke.

**Depth status:** DEPTH-LIMITED (wordless film, so no captions exist;
no render parameters, sample counts, or lighting values in the
retrieved evidence). Depth escalation: 1 media download attempted for
this video (allowance 1 of 2); it failed because yt-dlp reports only
image formats are available for this video (bot-blocked media), not
because of an approval gate. No retry. A successful download would add
frame review of the defects, not the missing render parameters.

---

### 4. "I've been 3D scanning an abandoned village in Turkey. Here are some of the results." (WildCupcake1625)

Source: https://www.reddit.com/r/photogrammetry/comments/1yi6q1u/ |
r/photogrammetry post 1yi6q1u (score 143, 18 comments; all 18
retrieved on a second fetch after the first returned an Arctic Shift
422; full post text recovered) | native Reddit clip (not
frame-reviewed).

Tools used: RealityScan for reconstruction ("It's already up for sale"
refers to the scans; profile links not inspected); DJI Mini 3 Pro drone
for larger structures; Canon 600D DSLR for high-resolution close-ups.
No RealityScan version, alignment settings, or decimation/retopo steps
are stated.

This audit reconstructs the field-capture workflow as stated by the
author in the post and comments. The core method is: shoot far more
photos than feels reasonable, from the air and from the ground, and let
the scan's detail carry the game-ready conversion later.

### Phase 1: Fly the drone manually for the large structures

**Do**
1. Fly the DJI Mini 3 Pro manually (no loaded flight path). The author
   sometimes turns off obstacle avoidance in the drone settings, and
   says "I don't recommend to do that because I've already dropped the
   drone a couple of times."
2. Budget about 1.5 hours of shooting per house, "just shooting time,
   no travel or tea breaks," for "around 600-1,000 drone photos."

**Check**
- Coverage is the check: enough overlap for the whole building, from
  the air. No overlap percentage is stated.

**Why**
A village of whole buildings cannot be captured from the ground alone;
the drone sees roofs and upper walls the DSLR cannot. (Inference,
labelled.)

### Phase 2: Shoot close-ups with the DSLR

**Do**
1. Shoot high-resolution close-ups with the Canon 600D: "about the same
   amount of time but requires more photos (900-1,500)."
2. Target "entire buildings to individual walls, doorways and small
   architectural details."

**Check**
- Detail is the check: the author's goal is "a detailed scan and sharp
  textures" (author's reply declining a Gaussian-splat conversion:
  "Non e questo l'obiettivo in questo caso. Lo scopo principale e
  ottenere una scansione dettagliata e texture nitide" — the goal is
  a detailed scan with sharp textures, not splats).

**Why**
Close-ups carry the texture sharpness the drone's distance shots
cannot. The author explicitly rejects the Gaussian suggestion on
these grounds.

### Phase 3: Orient and scale in RealityScan

**Do**
1. "I just take photos and then orient the model in RealityScan using
   the Define Ground tool."
2. "I also measure a stone or some other easily identifiable part of
   the object with a tape measure so I can set the correct scale of
   the scan later on."

**Check**
- A commenter (B732C) advises measuring "as long a distance as you can
  to be a baseline to minimise errors, instead of just a stone." The
  author does not answer that advice in the retrieved comments; it is
  recorded as commenter advice, not author practice. The author's
  stated position: "the precision from a stone is enough for me."

**Why**
Scale from a single known measurement is the author's whole
metrology: one tape-measured stone sets the scale of the entire
scan. No control points, GPS, or RTK are mentioned.

### Phase 4: Keep the raw geometry detailed for game-ready conversion

**Do**
1. Keep "high detailed raw geometry to make gameready assets" (author's
   words). No retopo, decimation, UV, or baking step is stated in the
   retrieved evidence; the conversion from raw scan to game-ready
   asset is a stated goal, not a described step.

**Check**
- A commenter warns "50 million is too big to open and work with on
  most computers" and suggests exporting sections plus lower-resolution
  simplified models. The "50 million" figure is the commenter's, not
  the author's; no poly count from the author is in the retrieved
  evidence. The author replies only that it "depends on your goals."

**Why**
Detail first, optimization later: the author wants the raw geometry
to hold the stone-level precision, and treats simplification as a
downstream export choice.

### The human method, distilled

1. Shoot more than feels reasonable: 600-1,000 drone + 900-1,500
   ground photos per house, 1.5 hours each.
2. Manual flight, author's own risk: obstacle avoidance sometimes off,
   drones already dropped twice, not recommended.
3. One tape-measured stone sets the scale; that precision is enough
   for the author's game-asset goal.
4. Sharp textures over splats: decline conversions that trade the
   scan's detail for a lighter format.

**Depth status:** PARTIAL (full post text + all 18 comments; no
reconstruction settings, no poly counts from the author, no
retopo/UV/bake steps stated).

---

### 5. "Procedural oil paintings used as NPC profile pics" (warpedspoon)

Source: https://www.reddit.com/r/proceduralgeneration/comments/1yhsl2v/ |
r/proceduralgeneration post 1yhsl2v (score 60, 9 comments; 5
retrieved; post selftext is empty; full post text unrecoverable this
run: Arctic Shift 422 on re-fetch, PullPush 429) | native Reddit clip
(not frame-reviewed).

Tools used: a MakeHuman model "under the hood." No engine, renderer,
painting algorithm, or MakeHuman version is stated. The oil-painting
look itself has no named tool or filter in the retrieved evidence.

This audit reconstructs what the comments state. The core method, as
stated by the author, is: vary a MakeHuman model for looks, poses, and
age, and render it as a procedural oil-painting portrait.

### Phase 1: Vary the MakeHuman model

**Do**
1. "It uses a MakeHuman model under the hood, so it's easy to add
   variation of looks and poses, particularly age." The author shows
   "the same character at different ages" as evidence.

**Check**
- Uniqueness is the stated check: "Right now I can technically make
  about 500 million unique portraits." That figure is the author's
  claim about combinatorial variation; no breakdown of the factors
  is given, and it is recorded as a claim, not a verified count.

**Why**
A parametric human model makes age and pose variation cheap; the
portraits differ because the underlying model differs, not because
each is painted separately. (Inference, labelled.)

### Phase 2: Add more styles and variation (planned, not built)

**Do**
1. "I plan to add more art styles and variation in faces, hair,
   clothes, etc to increase the uniqueness."
2. "I think the landscape background needs some refinement (it's just
   a screenshot from my game right now)."

**Check**
- A commenter suggests "a smidge of ambient occlusion." No author
  reply to that suggestion is in the retrieved comments.

**Why**
The background is currently a placeholder screenshot; the author
treats it as the weakest part of the portrait. The variation plan is
explicitly about uniqueness, not fidelity.

### The human method, distilled

1. Parametric variation first: one MakeHuman model, many looks, poses,
   and ages.
2. Background last: refine the landscape after the faces work.

**Depth status:** DEPTH-LIMITED (empty post text; 5 of 9 comments; no
rendering or painting parameters, no engine, no workflow steps beyond
the MakeHuman variation claim; a media download does not apply to a
native Reddit clip and would add only the clip's visuals).

---

### 6. "I taught coding agents to sculpt stop-motion clay in three.js (open source)" (fournarin)

Source: https://www.reddit.com/r/threejs/comments/1yiaqfw/ |
r/threejs post 1yiaqfw (score 41, 6 comments; all 6 retrieved; post
selftext is empty; full post text unrecoverable this run: Arctic Shift
422 on re-fetch, PullPush 429) | native Reddit clip (not
frame-reviewed). Live demos: https://fournarin.github.io/claymation/
(not inspected; no live browser in this loop). Code: MIT, at
https://github.com/fournarin (repo not inspected).

Tools used: three.js; SDF (signed distance field) shapes meshed with
surface nets; MeshPhysicalMaterial with an onBeforeCompile patch; a
packaged Agent Skill for Claude Code, Codex, or Cursor. No three.js
version, SDF resolution, noise amplitude, or shader code is stated.

This audit reconstructs the workflow from the author's own comments,
which carry the full technical breakdown. The video's core method is:
mesh once, deform in the shader, and let the surface crawl at 12 fps
like real stop-motion clay.

### Phase 1: Build each shape as an SDF, mesh it once with surface nets

**Do**
1. "Every shape starts as an SDF that is meshed with surface nets,
   then 'pressed': random lumps, thumb dents and baked ambient
   occlusion."
2. "Each piece is meshed once when the scene is built, and nothing is
   re-meshed while it animates."

**Check**
- The split the author defends: "The SDF only carries the coarse
  stuff: low-frequency lumps and a couple of broad thumb dents per
  piece, baked in at build time." If a shape changes, it is a new
  piece, meshed at build time, not a live re-mesh.

**Why**
Meshing is the silhouette's job; re-meshing during animation would
make creases pop. (Author's answer to commenter plus2link, who raised
exactly this worry: "the meshing carries the silhouette and the
shader does the clay character.")

### Phase 2: Put the fine clay detail in the fragment shader

**Do**
1. "Finger smudges, small thumb cups and the fingerprint ridges live
   in the fragment shader as a bump on the normal."
2. "The clay surface is a MeshPhysicalMaterial with an onBeforeCompile
   patch for noise, faint fingerprints and bump."
3. "The bump detail is sampled from the rest position, so the prints
   stay glued to the surface while it crawls."
4. "The eyes are the only shiny thing and everything else is matte
   with fingerprints in the shader" (author: "the hardest part was
   making it read as clay and not plastic").

**Check**
- Prints must stay glued while the surface crawls: rest-position
  sampling is the mechanism. No bump scale or noise value is stated.

**Why**
Detail in the shader survives animation; detail baked into the SDF
would re-mesh and pop. The author states the division explicitly:
coarse in the SDF, fine in the shader.

### Phase 3: Animate on twos with a shader boil, never re-meshing

**Do**
1. "Poses are just transforms plus a volume-keeping squash on the
   group, so there's nothing to pop."
2. "Motion runs on twos at 12 fps with a small boil, so the surface
   crawls between poses like real stop-motion."
3. "The boil is a vertex jitter after meshing. On each new frame the
   vertex shader pushes the surface along its normal by a tiny amount
   of value noise seeded by the frame number." No jitter amplitude is
   stated.

**Check**
- The boil must crawl, not pop: vertex jitter after meshing, seeded
  per frame, keeps the surface moving without changing the mesh.

**Why**
Stop-motion clay boils between frames. Doing the boil as a
post-meshing vertex jitter reproduces the crawl without the cost or
the popping of re-meshing.

### Phase 4: Finish with a macro-lens post pass

**Do**
1. "A post pass adds tilt-shift blur, vignette and grain for the
   macro-lens look."

**Check**
- The look must read as a tabletop macro shoot, matching the brick
  film's tabletop logic in audit 3. No post-pass values are stated.

**Why**
The post pass sells the scale: tilt-shift, vignette, and grain are
what make a rendered scene read as photographed miniature clay.

### Phase 5: Package it as an Agent Skill (the delivery mechanism)

**Do**
1. "It is packaged as an Agent Skill, so you can ask Claude Code,
   Codex or Cursor for 'a snail on a mossy log' and it writes the
   scene, renders it, checks the frames and fixes what looks off.
   The clips in the video are the worked examples in the repo."

**Check**
- The agent loop is render-check-fix on frames. No prompt text, check
  criteria, or fix rules are stated beyond "checks the frames and
  fixes what looks off."

**Why**
The skill is the product as much as the clay: the workflow is meant
to be driven by a coding agent, with the rendered frame as the
verification step. (Inference, labelled, from the author's
description of the loop.)

### The human method, distilled

1. Mesh once, never during animation: the SDF carries only coarse
   lumps and broad dents.
2. Shader carries the character: fingerprints, smudges, and thumb cups
   live in bump, sampled from rest position.
3. Boil after meshing: per-frame vertex jitter along the normal, so
   the surface crawls without popping.
4. Matte everywhere except the eyes: shininess is rationed to read as
   clay, not plastic.
5. Render, check the frame, fix: the agent loop verifies against
   frames, not against code.

**Depth status:** PARTIAL (author's full technical breakdown in
comments; no numeric parameters: no SDF resolution, noise amplitude,
bump scale, or shader code; post text empty; clip not frame-reviewed).

---

### 7. "How to Use Auto Keying for Quick Animation (Blender Tutorial)" (Ryan King Art)

Source: https://www.youtube.com/watch?v=ZftQdKeqw7g | YouTube, Ryan
King Art, 364 s, 116 views, uploaded 2026-12-12. Captions: FULL
(197 segments, English auto captions, read in full). No media
download was needed or attempted for this video; captions support
every step below. Blender version is not stated; none is claimed.

Tools used: Blender (auto-keying; Timeline; User Preferences >
Animation > Keyframes > "Only Insert Available"). The clip is excerpted
from the author's "animation for beginners" tutorial (full tutorial:
https://youtu.be/4lYxiRowGB4, not inspected).

This audit reconstructs the exact workflow from the captions. The
video's core method is: key the first pose by hand, then let
auto-keying record every later move, and turn it off the moment you
stop animating.

### Phase 1: Enable auto-keying and seed the first keyframe

**Do**
1. Click the auto-keying dot in the Timeline: "now Blender is going to
   automatically add a key frame every time you scale or rotate or
   move an object."
2. Seed it first: "we actually need to add a first key frame." Move
   the object, press I, and insert Location, Rotation, Scale.

**Check**
- Before seeding, moving/scaling adds nothing: "you can see it isn't
  actually adding any key frames." After seeding, play, pause, move,
  and watch the keyframe appear. If nothing appears, the object has
  no keyed channels yet (see Phase 3).

**Why**
Auto-keying records changes to channels that already have keyframes;
it does not invent the first one. The seed keyframe is what the
automation has to work on.

### Phase 2: Animate by play, pause, move

**Do**
1. Press Space to play, Space to pause, then move, rotate, or scale
   the object (G / R / S). "Every time you move it, it's going to
   add a key frame."
2. Repeat: play, pause, transform. "I didn't have to like pause it
   and hit K and add key frames. I can just very quickly do an
   animation."

**Check**
- Scrub back to the start and play: the object must move through the
  recorded poses. Select all keyframes with A and delete with X to
  reset.

**Why**
Speed is the point: the workflow trades explicit keying for
continuous recording. The author calls it "a really great feature
for quick animation."

### Phase 3: Understand "Only Insert Available" (the default trap)

**Do**
1. By default, auto-keying "is only going to add key frames to
   existing values which have key frames." Proof from the captions:
   key only Location (K > Location), then rotate/scale while
   scrubbing: on playback, "the auto key didn't actually add key
   frames for the rotation and scale, and that's because the location
   values were the only ones which had key frames."
2. To change it: Edit > User Preferences > Animation tab > scroll to
   Keyframes > turn off "Only Insert Available," optionally "Save
   Preferences so it saves the default preferences." With it off,
   "hit S to scale, R to rotate, or G to grab... it's automatically
   going to add key frames for every single value."
3. The author restores the default afterwards ("turn this back on
   because that's how it's turned on on default") and leaves the
   choice to the user: "it's really going to be up to you whether
   you want to keep it off or keep it turned on."

**Check**
- Key one channel only, transform the others, play back: the
  unkeyed channels must stay still under the default. That is the
  demonstration that the setting, not a bug, is responsible.

**Why**
"Only Insert Available" protects existing animation from accidental
channels. Turning it off trades that protection for
record-everything speed. The setting, not the operator's memory, is
what decides which behaviour you get.

### Phase 4: Turn it off when you stop animating (the failure mode)

**Do**
1. Finish animating, then turn auto-keying off before touching
   anything else. The author's warning: "you definitely want to be
   careful... sometimes if you're finished animating, you might
   forget this feature is turned on."
2. The failure: select a light to adjust lighting, move it, and "now
   you can see the light is going to be animated" if that light was
   already keyed. The author: "I still sometimes make this mistake
   where I leave the auto key on accidentally."

**Check**
- On-screen reminder: "there's this little text here which is going
  to remind you that auto key is turned on" while transforming.
  Treat that text as the warning, not as safety: the keyframe is
  still written.

**Why**
Auto-keying cannot tell animating from editing. The only guard is
the operator's habit of switching it off; the reminder text helps
only if it is noticed.

### Phase 5: The sloppy real-time method (and its limit)

**Do**
1. With auto-keying on, press K and insert Location, Rotation, Scale.
2. Press Space to play, press G, move the object, click to place it,
   Space to pause. "Because we were playing the timeline with the
   auto key on and then moved it... it kind of is this really quick
   animation where it looks like it's following our mouse... as we
   were playing the animation, it was adding key frames as we were
   moving it."

**Check**
- Play back from the start: the object must follow the mouse path.
  The author calls the result "this really quick animation."

**Why**
Recording while playing trades precision for immediacy: the motion
follows the hand in real time. The author states the limit plainly:
"this is a really sloppy method for animation... for doing proper
character animation and animating other objects, you probably don't
want to use it for most things."

### The human method, distilled

1. Seed first, then record: no first keyframe, no auto-keying.
2. Know the default: "Only Insert Available" records only keyed
   channels; change it deliberately, not by accident.
3. Off means off: turn auto-keying off when animating stops, or the
   next lighting tweak becomes animation.
4. Sloppy is a choice: real-time mouse-following is for quick motion,
   not for proper character animation.

**Depth status:** FULL (full captions read; every step, key, and
setting above is captioned; no Blender version stated; the full
beginner tutorial was not inspected).

---

## Re-surfaced, not re-audited

### Earth globe (liochem, post 1yhu434)

This post was fully audited in the 2026-12-11 run (PARTIAL: Vite +
Three.js, custom day/night and cloud-stacking shaders, a Node script
refreshing each source every minute, ~17,000 satellites + ISS
propagated in a web worker, a Mac rendering in OBS for the 24/7
stream; full audit at
`hidden_files/scout-2026-12-11/have-vs-need-2026-12-11.md`, audit 2).
It re-surfaced in today's 2-day window with a higher score (210, was
141) and more comments (13, was 9). Today's retrieval was thinner
(partial post snippet, 8 comments on the second fetch), and added no
new workflow evidence: the Celestrak reply and the plus2link
24/7-survival advice retrieved today duplicate what the 2026-12-11
audit already records. No new skill, no new watchlist row beyond the
seen-again annotation already applied. The have-vs-need tables below
do not re-count it; the 2026-12-11 tables stand for it.

### Crocodile leather (Ryan King Art, tQTYThqGNvQ)

Re-listed by the YouTube channel scan (uploaded 2026-12-11, 1,034 s).
Audited DEPTH-LIMITED in the 2026-12-11 run (timestamps only, no
captions, media download failed with only image formats available).
No new evidence today; watchlist row annotated as same-video
re-listing. Not re-audited.

## Checked, no workflow

### "The 2026 Game Awards rewarded at least 3 games that used AI..." (Biskey Games, UqprwiGODbs)

Full captions read (354 segments, 771 s). This is commentary/analysis
of AI disclosures, not a workflow demo, so it is not counted among
the deeply analyzed videos and no skill is made from it. The
disclosure facts, as stated by the creator (ASR captions; verify
against the Steam pages before relying on any single claim):

- Where Winds Meet (Best Mobile): Steam page states AI-driven NPC
  text and voice chat responding to player input in real time.
- Crimson Desert (Best Community Support): players spotted
  AI-generated paintings at launch in March (people with limbs in the
  wrong places, a horse with an extra leg, per the creator); developer
  Pearl Abyss response not quoted in the retrieved segments.
- Big Walk (House House; Games for Impact, Best Multiplayer): the
  studio disclosed AI use for a 10-line code fix for a shadow bug
  after Unity support did not help; "no AI art, no AI music." The
  creator reports the day before disclosure the game had 135 positive
  / 3 negative reviews that day, and 366 negative reviews the day
  after. The video description's "0.1% of code" phrasing is the
  creator's summary; the transcript's concrete figure is the 10-line
  fix. Neither figure is independently verified here.
- Nominees: Call of Duty: Modern Warfare IV (Steam: generative AI
  tools "to help develop some in-game assets"); EA Sports FC 27 (EA's
  standard "may have been used" line, also seen on Marvel's Iron Man
  and then removed and restored, per the creator); Arc Raiders
  (ASR: "Art Craters"; AI voices, some lines later re-recorded with
  real actors; CEO: "a real professional actor is better than AI").
- Fortnite: players flagging assets believed AI-made, unconfirmed;
  art director: AI use "being discussed internally"; Tim Sweeney:
  "Epic is all in on AI." The Witcher 3: AI-assisted Polish Geralt
  voice recording after the original actor's voice was unavailable
  (creator uncertain of the exact story; recorded as uncertain).
  Phantom Blade Zero (Best Action): studio stance "human artistry is
  the value itself," zero-AI positioning per the creator.

No tool, model, vendor, or pipeline is named for any of these uses.
Relevance to the repos: disclosure practice only. It does not fill
the Aegis AI-vendor acceptance-spec P1 gap (a spec for what "good"
means per asset type is a different artifact from a disclosure), and
no gap alert is claimed for it.

## Have-vs-need tables

Statuses use the inventories in
`references/*-pipeline-inventory.md` (Aegis audit 2026-09-26; 2d3d
audit/roadmap 2026-09-26; Desktop City tree/PRD 2026-09-27;
Solarempire tree/AGENTS.md 2026-09-27). HAVE requires repo evidence;
"probably has it" is NEED until verified. The Earth-globe row is
omitted here; see the 2026-12-11 tables.

### Aegis (primary)

| Tool/stage | Found in (video) | Status | Repo evidence | Recommendation |
|---|---|---|---|---|
| SDF + surface-nets stop-motion clay, shader detail, agent render-check-fix loop | Clay (audit 6) | NEED | No SDF/clay/stop-motion stage in the foundry inventory; presentation is a React SPA, no three.js stage | Watchlist. Borrow the mesh-once / shader-detail split only if a stop-motion look is ever wanted; no repo need today. |
| Voxel biome graph + 3D feature editor, in-game editing of the same world | Voxel plugin (audit 2) | NEED | No voxel/biome-graph stage in the inventory; foundry is TRELLIS mesh generation, not voxel worlds | Watchlist. The plugin is UE 5.8-only; the graph-rules + paintable-features pattern is the transferable part, not the plugin. |
| Field photogrammetry capture: drone + DSLR photo counts, tape-measure scale, RealityScan | Village scan (audit 4) | PARTIAL | Intake exists (`intake/` concept-to-input) but no field-capture stage or capture numbers | Backlog: adopt the photo-count/scale discipline as a reference-capture checklist for intake. Does not fill the mesh-refinement P1 (no deviation metrics stated). |
| Blender auto-keying + Only Insert Available discipline | Auto-keying (audit 7) | NEED | No animation/rigging stage at all in the foundry (rigging is a P1 gap) | Watchlist. Keying hygiene does not fill the rigging/retarget P1 gap; do not claim it does. |
| UE 5.8 Path Tracer brick look-dev: 12 fps figures / 24 fps camera, macro DOF, seating errors | Brick film (audit 3) | PARTIAL | UE packaging stage exists (`ue/`); no Path Tracer look-dev recipe or fps-split practice | Watchlist/backlog for UE look-dev. No render parameters were stated, so this is a recipe sketch, not a spec. |
| Dials-based procedural texture software (unnamed, $15 / 1500 textures) | Texture software (audit 1) | NEED | No texture-authoring tool in the inventory (ORM packing is downstream of authored textures) | Skip. Unnamed, no parameters or formats, commenters rate the output low quality. |
| MakeHuman NPC oil-painting portraits, ~500M variation claim | Oil paintings (audit 5) | NEED | No portrait/NPC-art stage in the inventory | Skip. 3D MakeHuman portraits do not match any Aegis asset class in evidence; variation claim unverified. |
| ElevenLabs music/SFX for a short film | Brick film (audit 3) | NEED | No audio stage in the inventory | Watchlist. Single stated use, no parameters; not an audio pipeline. |

### 2d3d

| Tool/stage | Found in (video) | Status | Repo evidence | Recommendation |
|---|---|---|---|---|
| SDF + surface-nets clay, shader detail, agent loop | Clay (audit 6) | NEED | Reference recon (Depth Anything 3 + SAM 2) and procedural textures exist; no SDF clay or stop-motion stage | Watchlist. Closest fit of any repo if a clay look is wanted in Godot, but the workflow is three.js-specific. |
| Voxel biome graph + feature editor | Voxel plugin (audit 2) | NEED | No voxel stage; procedural generators are texture/audio only | Skip for the plugin (UE-only); watchlist for the graph-rules pattern. |
| Field photogrammetry capture numbers + RealityScan | Village scan (audit 4) | PARTIAL | Reference reconstruction pipeline exists (`pipeline/reference/`); no field-capture discipline or photo counts | Backlog: capture checklist for reference shoots. Does not fill the production-conversion P1 (no retopo/UV/rig/LOD stated). |
| Blender auto-keying discipline | Auto-keying (audit 7) | NEED | No animation keying stage stated; procedural rigs are stand-ins | Watchlist. |
| UE Path Tracer brick look-dev | Brick film (audit 3) | NEED | Godot 4.7.2 Mobile renderer; UE recipe not transferable | Skip. The 12/24 fps split is the only transferable idea, and it is not a 2d3d need in evidence. |
| Dials texture software | Texture software (audit 1) | PARTIAL | Procedural texture generator exists (`pipeline/proc/make_textures.py`, seeded) | Skip. Seeded in-repo generator already covers the need; unnamed tool adds nothing verifiable. |
| MakeHuman NPC portraits | Oil paintings (audit 5) | PARTIAL | Generated hawk/boar art absent; procedural rigs are stand-ins; pixelize/installer pipeline exists | Watchlist only. MakeHuman 3D portraits do not fit the 2D pixel-art pipeline in evidence; do not adopt without a fit check. |
| ElevenLabs music/SFX | Brick film (audit 3) | PARTIAL | Procedural audio generator exists (`pipeline/proc/make_audio.py`, seeded) | Watchlist. Procedural audio covers the slot; ElevenLabs is an alternative source, not a gap fill. |

### Desktop City

| Tool/stage | Found in (video) | Status | Repo evidence | Recommendation |
|---|---|---|---|---|
| SDF + surface-nets clay, agent loop | Clay (audit 6) | NEED | Sprite pipeline only; no SDF/clay stage | Skip. Fixed-view sprite city has no use for a three.js clay stage in evidence. |
| Voxel biome graph + feature editor | Voxel plugin (audit 2) | PARTIAL | Procedural authoring exists (`tools/procedural_art.py`, `building_families.py`, etc.); no biome graph, no in-game voxel editing | Backlog (pattern only): graph rules + paintable features as an authoring pattern. Plugin itself is UE-only; skip. |
| Field photogrammetry capture numbers | Village scan (audit 4) | PARTIAL | Reference extraction tools exist; no photogrammetry capture stage | Watchlist. |
| Blender auto-keying discipline | Auto-keying (audit 7) | NEED | By design, static buildings need no rigging; animated subjects rig only exported clips | Watchlist. No keying guidance stated for those clips. |
| UE Path Tracer brick look-dev | Brick film (audit 3) | NEED | Blender sprite-render path only; UE recipe not transferable | Skip. |
| Dials texture software | Texture software (audit 1) | PARTIAL | Procedural authoring + sprite standards exist | Skip. Unnamed, thin evidence. |
| MakeHuman NPC portraits | Oil paintings (audit 5) | NEED | No portrait stage | Skip. |
| ElevenLabs music/SFX | Brick film (audit 3) | PARTIAL | Procedural audio exists (`tools/make_audio.py`) | Watchlist. |

### Solarempire

| Tool/stage | Found in (video) | Status | Repo evidence | Recommendation |
|---|---|---|---|---|
| SDF + surface-nets clay, agent loop | Clay (audit 6) | NEED | Asset pipeline is Meshy GLB -> retopo/rig/UV/bake/LOD; no SDF clay stage | Watchlist. |
| Voxel biome graph + feature editor | Voxel plugin (audit 2) | NEED | No voxel stage | Skip (UE-only plugin; no voxel need in evidence). |
| Field photogrammetry capture numbers | Village scan (audit 4) | PARTIAL | Concept PNG + Meshy GLB are the inputs; no photo-capture stage | Watchlist. A photo-captured concept source is a possible input, not a stated need. |
| Blender auto-keying discipline | Auto-keying (audit 7) | PARTIAL | Blender pipeline stages + rig stage exist (`stages/rig.py`); no auto-key guidance stated | Backlog: one-paragraph keying hygiene note for the Blender stages. Smallest concrete adoption this run. |
| UE Path Tracer brick look-dev | Brick film (audit 3) | NEED | Godot oracle budgets; UE recipe not transferable | Skip. |
| Dials texture software | Texture software (audit 1) | NEED | Texture stage exists in the Blender pipeline; no dials authoring tool | Skip. Unnamed, thin evidence. |
| MakeHuman NPC portraits | Oil paintings (audit 5) | NEED | Character pipeline exists via Meshy/concept PNG; no MakeHuman stage | Skip. |
| ElevenLabs music/SFX | Brick film (audit 3) | NEED | No audio stage in the inventory | Watchlist. |

## Watchlist trending

Snippet from `bin/trend_watchlist.py --date 2026-12-12`, pasted
verbatim:

## Watchlist trending
- Scans Factory Barcelona photogrammetry-to-UE5 pack (RealityScan + Lumen, FAB) (first seen 2026-10-17, status WATCH; seen again 2026-10-19, 2026-12-12) **TRENDING**
- Live-data Earth globe (Vite + Three.js, custom shaders, Celestrak, NASA Black Marble, USGS) (first seen 2026-12-11, status WATCH; seen again 2026-12-12)
- Blender bevel tips (Auto Merge 100 Percent, Loop Slide off, Miter Outer Arc) (first seen 2026-10-26, status WATCH; seen again 2026-11-12, 2026-12-12) **TRENDING**
- Blender shade-smooth smearing explained (vertex-normal angle 54.7 degrees, Shade Auto Smooth) (first seen 2026-10-26, status WATCH; seen again 2026-11-12, 2026-12-12) **TRENDING**
- Non-manifold weld fix for surface-nets meshing (first seen 2026-09-27, status WATCH; seen again 2026-12-12)
- Blender procedural hamburger-bun material + Scatter on Surface seeds (first seen 2026-10-26, status WATCH; seen again 2026-11-12, 2026-11-14, 2026-12-12) **TRENDING**
- Procedural marble sculpt material (Blender) (first seen 2026-11-02, status WATCH; seen again 2026-11-12, 2026-11-14, 2026-12-12) **TRENDING**
- Godot 4 noise sky shader (gdshader on Sky material, procedural stars/nebulae) (first seen 2026-11-06, status WATCH; seen again 2026-11-14, 2026-11-16, 2026-11-20, 2026-11-21, 2026-11-22, 2026-12-12) **TRENDING**
- Blender procedural crocodile leather material (customizable node group, Ryan King Art) (first seen 2026-12-11, status WATCH; seen again 2026-12-12)

Annotation of that snippet (the script matches on token overlap, so
several hits are false; each row in the watchlist file now carries a
bracketed note saying so):

- Genuine: RealityScan reappears in a different project (Kayakoy
  village scan vs. the Barcelona pack); same tool, different workflow.
- Genuine: Earth globe reappears (same post, same Celestrak + Black
  Marble sources, different run; already audited 2026-12-11).
- Genuine, same video: crocodile leather is the same YouTube video
  re-listed by the channel scan; no new evidence.
- Related domain only: surface-nets weld-fix row matched on
  surface-nets tokens; today's clay video uses surface-nets meshing
  but reports no weld fix.
- False (token overlap, annotated in the file): Blender bevel tips,
  shade-smooth, hamburger-bun material, marble sculpt material, and
  the Godot noise sky shader. None of those techniques appears in
  today's videos; the matches came from generic "Blender" /
  "procedural" tokens in the auto-keying and crocodile inputs.

New watchlist additions this run (append-only; no entries deleted):

- Ultimate Voxel Worlds (UE 5.8 C++ voxel plugin, free, Fab) — audit 2.
- Unnamed dials-based procedural texture software (Siden-The-Paladin;
  free + $15 / 1500 textures; 1k captures, 4k capable) — audit 1.
- Blender auto-keying quick-animation workflow + Only Insert
  Available (Ryan King Art) — audit 7.
- SDF surface-nets stop-motion clay in three.js + coding-agent skill
  (fournarin) — audit 6.
- Village-scale drone + DSLR photogrammetry capture numbers
  (RealityScan, DJI Mini 3 Pro, Canon 600D) — audit 4. (Appended as
  its own row; the RealityScan tool row already existed via the
  Barcelona pack, annotated above.)

## Gap recommendations (highest-leverage NEEDs)

1. Solarempire Blender keying hygiene (backlog, smallest adoption):
   add the auto-keying + Only Insert Available note to the Blender
   pipeline stages. What it unblocks: accidental animation of lights
   and cameras during look-dev passes. Next step: one paragraph in
   the pipeline docs naming the default and the off-when-done habit;
   no code change.
2. Field-capture checklist for reference intake (Aegis + 2d3d,
   backlog): the village scan's numbers (600-1,000 drone photos and
   900-1,500 ground photos per house, 1.5 hours each, one
   tape-measured stone for scale) as a shoot checklist. What it
   unblocks: consistent reference captures feeding the existing
   reconstruction pipelines. Next step: checklist in intake docs;
   verify the counts against one real shoot before treating them as
   a standard.
3. Voxel biome-graph pattern (Desktop City, backlog, pattern only):
   graph-decided biomes + paintable features with blended borders.
   What it replaces: hand-placed biome transitions in procedural
   authoring. Next step: prototype the blending rule (blend visual
   + height) in the existing procedural tools; do not adopt the
   UE-only plugin.
4. SDF clay mesh-once / shader-detail split (watchlist, all repos):
   the most transferable idea this run is the division of labour
   (coarse SDF, fine shader detail, boil after meshing), not the
   three.js code. Next step: none until a stop-motion or clay look
   is actually wanted; keep on the watchlist.
5. Brick Path Tracer look-dev recipe (Aegis UE, watchlist): the
   12 fps / 24 fps split + seating-error/edge-rounding defects as a
   look-dev recipe sketch. Next step: none until UE look-dev work
   starts; the recipe lacks render parameters and cannot be a spec
   as retrieved.

## Explicit non-goals

- Game Awards AI-disclosure commentary: disclosure facts recorded
  above, no workflow, no skill, no gap claim.
- Dials texture software: skipped (unnamed, no parameters, poor
  commenter reception).
- MakeHuman portraits: skipped for adoption (no fit to any repo's
  asset classes in evidence); watchlist only for 2d3d.
- UE-only tools for Godot repos: skipped where stated in the tables
  (voxel plugin, Path Tracer recipe).
- The 10 Arctic-Shift-429 subreddits: not "no posts," a coverage gap.
  Next run should re-check godot/blender/houdini/aigamedev/comfyui
  first if the 429s clear.

## Depth-escalation usage

- Allowance: 2 downloads. Attempted: 1 (brick film Z3ig321x15Y via
  `yt_download.py`, high quality, venv yt-dlp with the refreshed
  egress CA). Succeeded: 0. The download failed with "Only images
  are available for download" (no media formats; bot-blocked), not
  an approval gate. No retry, per the rules. Skipped due to approval
  gates: 0; no approval card or `pending_user_confirmation` was hit
  anywhere in this run. The other YouTube video (auto-keying) needed
  no download: full captions were available.
- No Whisper model download was attempted (sandbox rule; local-machine
  step only). No transcription was run; the brick film is wordless
  and the auto-keying video had captions.

## skill_library artifacts staged this run

- New skill: `skills/materials-shaders/sdf-surface-nets-stop-motion-clay/SKILL.md`
  (variant of the Claybound clay-look skill: different workflow,
  SDF + agent skill).
- New skill: `skills/procgen-worlds/ultimate-voxel-worlds-ue58/SKILL.md`.
- New skill: `skills/capture/village-scale-drone-dslr-photogrammetry/SKILL.md`
  (variant of the RealityCapture game-assets skill: village scale,
  drone + DSLR, RealityScan, tape-measure scale).
- New skill: `skills/characters/blender-auto-keying-quick-animation/SKILL.md`.
- New skill: `skills/engine-runtime/ue58-path-tracer-brick-stop-motion/SKILL.md`.
- Full report: `docs/scout-reports/have-vs-need-2026-12-12.md`, index
  updated in `docs/scout-reports/README.md`; watchlist rows synced
  into the repo mirror's
  `video-tooling-scout/references/tooling-watchlist.md`; new rows
  added to the grouped table in `skills/README.md`; skill/category
  counts updated in the root README only.
- Pushed via `~/workspace/skills/video-tooling-scout/bin/push_skill_library.py`
  under the standing pre-approval; ref verified on GitHub after the
  push (see run log in this folder).

## Evidence limits, stated plainly

- Full post text was unrecoverable for 5 of the 8 Reddit posts
  (Arctic Shift 422 on re-fetch; PullPush 429): texture software,
  Earth globe, TGA post, oil paintings, clay video. For the clay and
  Earth posts, author comments carried the workflow; for the texture
  and oil posts, the evidence stays thin and the audits say so.
- Comments were retrieved on a second fetch for 4 posts after the
  first fetch returned Arctic Shift 422 errors (Earth, voxel,
  photogrammetry, TGA). The first-fetch errors are recorded in the
  run artifacts, not hidden.
- The Fab listing for Ultimate Voxel Worlds was not inspected (no
  live browser). The clay demo site and code repo were not inspected.
  The Game Awards claims are the creator's, from ASR captions, and
  are not independently verified here.
