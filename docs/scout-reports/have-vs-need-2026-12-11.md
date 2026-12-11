# Video tooling scout: have-vs-need - 2026-12-11

Run: daily-video-tooling-scout, Fri 2026-12-11 08:18 ET. Depth mode:
`pre-approved`, max 2 media downloads (enabled by Ehsan 2026-09-27).
Window: last 2 days of Reddit posts (Dec 9-11, 2026); YouTube 14-day
channel window. No live browser used anywhere in this loop. Report file
(internal bookkeeping location for this goal): this file under
`hidden_files/scout-2026-12-11/`; the same report is published to
`docs/scout-reports/` in the skill_library staging tree.

## Gap alerts

**No P1/P2 gap is filled this run.** Three adjacent-only items, stated
plainly so they are not mistaken for fills:

1. **Pillowfort iteration discipline is NOT the P1 AI-vendor acceptance
   spec.** Audit 1 gives a usable iteration habit (skeleton first
   prompt, small specific follow-ups, 3 worlds per message, check
   every round against the previous one), but no written "what good
   means" per asset type, no scored thresholds, and no acceptance
   record is shown. The habit is useful input to a spec; the spec gap
   stands.
2. **Fable 5.2 + Blender MCP is NOT the P2 MCP-driven DCC loop
   filled.** Audit 7 names Fable 5.2, Custom Skills, and Blender MCP
   for hard-surface modeling, which is direct pattern evidence for
   the P2 gap, but the retrieved evidence is title + snippet + 2
   praise comments only. The linked guide was not retrieved, no
   workflow steps are shown, and no visual iteration loop is
   demonstrated. Adjacent evidence only; the P2 gap stands.
3. **The DXR frame rates and the Road Brawl phone ladder are NOT
   per-asset performance budgets.** Audit 3 names 100+ FPS / ~80 FPS
   on an RTX 4080 and audit 4 names KTX2, dynamic resolution, and an
   effect step-down ladder, but neither names tri counts, texel
   density, or draw-call budgets per asset. Both gaps stand.

## Videos scanned

- **Reddit:** 29 video posts returned across 23 subreddits (unity,
  unrealengine, godot, threejs, GraphicsProgramming, blender, houdini,
  substance3d, photogrammetry, gameassets, topology, aigamedev,
  comfyui, vibecoding, technicalart, proceduralgeneration, vfx,
  RealTimeVFX, shaders, VoxelGameDev, Simulated, 3Dmodeling, gamedev),
  min score 20, via Arctic Shift. 2-day window. Coverage gap: 10
  subreddits returned HTTP 429 on the scan (substance3d, gameassets,
  topology, comfyui, technicalart, proceduralgeneration, vfx,
  RealTimeVFX, VoxelGameDev, gamedev); their posts are missing from
  this run. No retry was made (429 is a hard stop). Full post text
  was re-fetched for 18 of 29 posts; the godot and aigamedev
  re-fetch queries returned HTTP 422 (same failure as 2026-12-08/09/10),
  so audit 7 rests on the scan snippet plus its 2 comments. The
  comment fetch returned HTTP 422 for 5 posts (1yhsfsk, 1yhmefo,
  1yh9k0a, 1ygqaan, 1yhgpd1); no fallback retry was made, and the
  affected audits say so.
- **YouTube:** 11 verified channels scanned; 13 videos inside the
  14-day window. First attempt failed on all 11 channels with SSL
  CERTIFICATE_VERIFY_FAILED (the sandbox egress CA had rotated
  again). The current Hatch egress CA was refreshed from
  `/usr/local/share/ca-certificates/hatch-egress-ca.crt` into both
  yt-dlp venv certifi bundles and the re-scan returned 13 videos
  with zero warnings. 12 of the 13 were already scanned in prior
  runs (Dec 8-10). The one new video is the Procedural Crocodile
  Leather tutorial (uploaded Dec 11, audit 8). No other YouTube
  channel video was deep-analyzed this run; YouTube videos were
  scanned only, title/description/score, no workflow claimed from
  a snippet.
- **Deeply analyzed:** 8 (the cap), all new this run; none is a
  re-audit of a prior run's audit. Depth-escalation usage: 2
  download attempts, 0 succeeded, 0 approval gates hit. Both
  attempts were audit 8 (Crocodile Leather, captions unavailable):
  high-quality then low-quality, both failed with "only images
  are available for download / requested format is not available"
  (yt-dlp, Android client profile), consistent with a video
  uploaded the same day whose media formats were not yet
  available. No third attempt was made. No Whisper transcription
  was attempted (sandbox model download is forbidden; see the
  skill). The second allowance was not spent on a second video:
  no other audited YouTube video lacked captions, and every
  Reddit audit is a native clip where the tooling signal is in
  the post text and comments.

## Deeply analyzed videos

| # | Title | Creator / channel | URL | Duration | Depth |
|---|-------|-------------------|-----|----------|-------|
| 1 | 119 rounds with Google Pillowfort building Three.js/WebGPU worlds | lionpal (r/threejs) | https://v.redd.it/a1w8gx3m4k6i1 | native clip | PARTIAL |
| 2 | I built a 24/7 live stream of the real Earth with Three.js: real clouds, earthquakes, 17,000 satellites | liochem / Ludo (r/threejs) | https://v.redd.it/c48wt5ndvs6i1 | native clip | PARTIAL |
| 3 | Built a custom Lumen-free 1:1 DXR Path Tracer in UE 5.8. 100+ FPS at native 1440p (RTX 4080 with DLSS 4.5 RR) | DrKeo (r/GraphicsProgramming) | https://v.redd.it/oimqgwdwhs6i1 | native clip | PARTIAL |
| 4 | Built an 8 player car combat game with three.js + Rapier, runs in the browser on desktop and phones | EricKeller2 (r/threejs, Road Brawl) | https://v.redd.it/952i52cqpn6i1 | native clip | PARTIAL |
| 5 | Open Ocean Simulation | whdeboer (r/GraphicsProgramming) | https://v.redd.it/8s7ybh6rkr6i1 | native clip | PARTIAL |
| 6 | Procedurally animated pixel art spider | Fit-Heat4806 (r/Simulated) | https://v.redd.it/12w8k527fj6i1 | native clip | PARTIAL (thin) |
| 7 | Just Fable 5.2 + Custom Skills + Blender MCP | psdwizzard (r/aigamedev) | https://v.redd.it/rlho3q3ycv6i1 | native clip | DEPTH-LIMITED |
| 8 | Procedural Crocodile Leather Material (Blender Tutorial) | Ryan King Art (YouTube) | https://www.youtube.com/watch?v=tQTYThqGNvQ | 17:14, 121 views at summarize time | DEPTH-LIMITED |

## 1. "119 rounds with Google Pillowfort building Three.js/WebGPU worlds" (lionpal)

Source: https://www.reddit.com/r/threejs/comments/1ygtjfi/ |
r/threejs post 1ygtjfi (score 32, 7 comments; all 7 retrieved) |
native Reddit clip (not frame-reviewed). The video shows the
current unfinished state of each game, with its first build in a
small window in the corner.

Tools used: Google Pillowfort (free until 12/14 per the author,
"not affiliated"); Claude Code (the author has "used Claude Code
since the day it came out" and talks to it by voice, "one never
ending back and forth per chat"); Three.js/WebGPU worlds as the
output. Meshy/Tripo models were explicitly NOT brought in: "I
didn't bring in Meshy/Tripo/etc models, so what you're seeing is
what the tool itself managed to produce." Fable is named only in
a comment, as a comparison: the author thinks "Fable does better
than Pillowfort with the first iteration of a world."

This audit reconstructs the workflow as stated in the post and
comments. Every phase has three parts: **Do**, **Check**, and
**Why**. The video's core method is: the first prompt only sets
the skeleton; quality comes from small, specific, checked
iterations.

### Phase 1: Set the skeleton with the first prompt, and stop there

**Do**
1. Write a first prompt that sets up the places, their order, and
   the controls. The author tried ~400-word first prompts and
   ~2,000-word first prompts "with every place and every character
   described" for the newer games.
2. Accept the first build as a skeleton. Every first build was "a
   pretty camera tour," not a game.

**Check**
- Compare first builds: the 2,000-word starts "looked about as
  flat as the ones I'd started with 400 words." If a longer first
  prompt does not visibly beat a short one, stop lengthening it.

**Why**
"The first prompt really just sets up the skeleton, meaning the
places, their order and the controls." Detail spent up front
does not buy quality; iteration does. Quoted principle:
"knowing how to iterate is WAY more important than writing a
really detailed first prompt."

### Phase 2: Iterate with small, specific follow-ups that say HOW

**Do**
1. Ask for one small, specific change at a time. "Make the trees
   better" did nothing. "Kyoto cherry trees with twisting dark
   trunks and clouds of small blossoms, no sphere canopies"
   worked on the first try.
2. Tell it HOW to build something, not just what to change:
   "Telling it HOW to build something works even better."
3. Spell out interactivity as an exact moment. "Dodges with slow
   motion and speed lines only showed up once I described the
   exact moment I wanted."

**Check**
- The follow-up either lands on the first try or it does not;
  vague follow-ups are the failure signal, not the tool. If a
  follow-up does nothing, rewrite it smaller and more specific
  instead of repeating it louder.

**Why**
Specificity is the control surface. A vague request leaves the
agent to guess; a named construction (twisting dark trunks,
clouds of small blossoms, no sphere canopies) leaves it one
thing to build.

### Phase 3: Cap each message at 3 worlds

**Do**
1. Upgrade at most 3 worlds per message. The author asked for all
   12 worlds of one game in a single message and it "failed twice
   with 'I couldn't finish that update.'"
2. Budget time accordingly: "A first build takes 1-5 hours and
   every follow-up takes up to an hour or more, so this really is
   a time investment and you can't rush it." 119 rounds across 6
   games ran "over the last couple of days."

**Check**
- "3 worlds at a time worked every time." If a batch fails with
  an unfinished-update message, split it to 3 and retry; do not
  treat the failure as a prompt-quality problem.

**Why**
There is a per-message work ceiling. Asking past it loses the
whole batch; asking under it completes reliably. Speed here is
batch discipline, not prompt cleverness.

### Phase 4: Check every round against the round before it

**Do**
1. After each round, check the whole build against the previous
   round, not just the thing that was changed. "Fixes also break
   other things. I fixed the whale's breach camera and the whale
   started flying way too high. Whole places went black after
   changes that had nothing to do with them."
2. Keep the first-build view alongside the current build (the
   video itself does this: first build in the small corner
   window) so regression is visible.

**Check**
- Every round is a regression check first and a quality judgment
  second. A fix that breaks an unrelated place is a failed
  round even if the target change landed.

**Why**
"So you have to check every round against the one before it."
With an agent that rewrites freely, the previous round is the
only spec that holds still.

### Phase 5: Expect places to work and people to stay plastic

**Do**
1. Build places first; they improve fast. "Storms, neon streets
   and temples on the Ganges all got good fast."
2. Do not keep burning rounds on people expecting the same curve:
   "the people stayed plastic toys round after round."

**Check**
- Judge places and people on separate curves. A round that
  improves a temple and leaves the people plastic is progress
  on the place curve, not a failed round.

**Why**
The tool's strengths are uneven, and the author's evidence
says so plainly: "It's great at places and bad at people."
Planning around that split beats hoping iteration erases it.

### Commenter technique: ban the lazy primitives by name

Commenter Amazing-Motor-2093 (score 2), describing the same
pattern with coding agents in Three.js: "Banning the lazy
primitives by name and telling it to throw the old mesh away
instead of patching it matches what I've seen with coding agents
in Three.js too. Once a scene starts out as boxes and sphere
canopies, follow-up prompts almost always just tack extra junk
onto those same primitives instead of rebuilding the
silhouette." The same comment reports a background-tab WebGPU
quirk on three@0.187 WebGPURenderer (background tabs stop
presenting so captures look black, while the renderer's
internal `_animation` loop can keep firing rAF after
`cancelAnimationFrame`; the comment suggests hooking
`visibilitychange`, but the comment body is truncated at 800
characters in the fetch, so the suggested call is NOT quoted
here and the fix is not claimed). Both points are commenter
evidence, not the author's.

### The human method, distilled

1. "knowing how to iterate is WAY more important than writing a
   really detailed first prompt" (author, quoted).
2. First prompt = skeleton (places, order, controls). Nothing
   more is bought by length.
3. Small, specific, HOW-level follow-ups; 3 worlds per message;
   1-5 hours for a first build, up to 1+ hour per follow-up.
4. Check every round against the previous round; fixes break
   unrelated things.
5. Places improve fast; people stay plastic. Plan for the split.

**Depth status:** PARTIAL (full post text + all 7 comments read
firsthand; no Pillowfort internals, no code, and the native clip
was not frame-reviewed; no parameters beyond the counts and
times quoted above exist in the retrieved evidence).

## 2. "I built a 24/7 live stream of the real Earth with Three.js" (liochem)

Source: https://www.reddit.com/r/threejs/comments/1yhu434/ |
r/threejs post 1yhu434 (score 141, 9 comments; 8 retrieved) |
native Reddit clip (not frame-reviewed). Live stream:
https://www.youtube.com/@TheWorldRightNowLive/live (not
inspected; no live browser in this loop).

Tools used: Vite + Three.js; custom shaders "for the day/night
blend and the cloud stacking"; "a small Node script that
refreshes each data source every minute"; a Mac rendering the
page in OBS and streaming it. Data sources: NASA's Black Marble
city lights; "real clouds from NASA's satellite photos of the
previous day, stacked on the GPU"; earthquakes from USGS "as
they happen"; satellite data from Celestrak (author's comment
reply: "The data comes from Celestrak and is updated every now
and then to stay as real time as possible"); real Sun and Moon
positions. No Three.js version, no shader code, and no OBS
settings are stated.

This audit reconstructs the workflow as stated in the post.
Every phase has three parts: **Do**, **Check**, and **Why**.
The video's core method is: every layer is live data on its own
refresh cadence, composited by custom shaders, and rendered
continuously by a machine whose only job is to stay on air.

### Phase 1: Refresh each data source on its own cadence

**Do**
1. Run a small Node script that refreshes each data source every
   minute: clouds (prior-day NASA satellite photos), earthquakes
   (USGS, as they happen), satellites (Celestrak, "updated every
   now and then"), storms and their forecast tracks, Sun/Moon
   positions.
2. Keep the day/night line real: "day and night exactly where
   they are, with NASA's Black Marble city lights."

**Check**
- The picture must match the real planet at the real time. The
  author invites correction: "if something looks wrong, tell
  me: viewers have already found two bugs for me!"

**Why**
A live globe is judged by correspondence, not by looks. Each
source has its own freshness; a single refresh loop that treats
them alike would show stale clouds next to live earthquakes.

### Phase 2: Composite on the GPU with two custom shaders

**Do**
1. Stack the cloud photos on the GPU (cloud stacking shader).
2. Blend day into night with the day/night shader, Black Marble
   lights showing on the night side.

**Check**
- The terminator must sit where the real day/night line is, and
  clouds must read as a stack, not a flat decal. No shader code
  or uniform values are in the retrieved evidence, so no
  parameter is claimed here.

**Why**
The two shaders are the whole look: everything else is data
plumbing. The author offers to answer questions "about the
shaders, the data or running a WebGL page 24/7" but no answers
are in the retrieved comments.

### Phase 3: Propagate ~17,000 satellites in a web worker

**Do**
1. Propagate "~17,000 satellites and the ISS" in a web worker,
   off the render thread.
2. Draw strong earthquakes as seismic waves travelling "around
   the globe at the real speed," plus the aurora oval and
   tropical-storm forecast tracks.

**Check**
- A commenter asked whether the satellite positions are accurate
  ("are all those kind of accurate?"); the author answered that
  they are accurate and come from Celestrak, but "can't tell
  you why they're all here and what they're looking at." No
  accuracy figure is claimed.

**Why**
Propagation is compute, not rendering. Keeping it in a worker
is what lets the page stay a 24/7 background stream instead of
a page that stutters every time the catalogue updates.

### Phase 4: Let viewers drive one layer, and let them find bugs

**Do**
1. Accept chat commands: viewers type "!here Lyon" and "a light
   appears on their city."
2. Run the globe faster than real life for watchability: "The
   globe turns once every 6 minutes (faster than real life) so
   you can see the whole planet, but the day/night line and
   everything else are real."

**Check**
- Viewer bug reports are the QA loop: two bugs found by viewers
  so far. The 6-minute rotation is a presentation choice; the
  data underneath must stay real-time.

**Why**
A stream left on screen is a background, not a demo. The
rotation speed serves the viewer; the data cadence serves the
truth. Confusing the two would make a pretty globe that lies.

### Commenter advice: the 24/7 survival rules (not the author's practice)

Commenter plus2link (score 1), unanswered in the retrieved
comments: "Two things decide whether a page like this survives
a week on air: textures that get replaced on every data refresh
but never disposed, which you can watch by logging
renderer.info.memory once an hour, and any clock built by
accumulating frame deltas, which slowly walks off the real
day/night line, so recompute from a fixed epoch instead. When
the context does die at 3am, a reload that rebuilds the view
from the current time is cheaper than trying to restore GPU
state." The commenter asks which layer leaks first ("the cloud
stack or the earthquake and satellite buffers?"); no answer is
in the retrieved evidence. This is commenter advice, labelled
as such, not a claim about the author's implementation.

### The human method, distilled

1. Live data first, presentation second: refresh each source on
   its own cadence, keep the day/night line real, rotate the
   globe fast only for viewing.
2. Two shaders carry the look (day/night blend, cloud stacking);
   everything else is plumbing.
3. Heavy compute (17,000 satellites) goes in a web worker.
4. Viewers are the QA loop: chat-driven lights, bug reports
   welcomed, two already found.

**Depth status:** PARTIAL (full post text + 8 of 9 comments;
no shader code, no versions, no performance figures, and the
stream itself was not inspected).

## 3. "Built a custom Lumen-free 1:1 DXR Path Tracer in UE 5.8" (DrKeo)

Source: https://www.reddit.com/r/GraphicsProgramming/comments/1yhsfsk/ |
r/GraphicsProgramming post 1yhsfsk (score 98, 11 comments;
comments unretrievable, Arctic Shift 422) | native Reddit clip
(not frame-reviewed).

Tools used: Unreal Engine 5.8; UE 5.8 MegaLights for direct
lighting; a custom "1:1 per-pixel DXR path tracer" replacing
Lumen; DLSS 4.5 Ray Reconstruction for denoising "with fallback
for non-NVIDIA GPUs." No code, no shader names, and no project
settings are in the retrieved evidence. Disclosure in the post:
"I use AI coding assistance during development, and as a
non-native speaker, I also use it for this post's spell checking
and understanding how phrasing is perceived by native speakers."

This audit reconstructs the architecture as stated in the
post's high-level breakdown. Every phase has three parts:
**Do**, **Check**, and **Why**. The video's core method is:
replace Lumen entirely with per-pixel hardware ray tracing at
every stage, and denoise with DLSS Ray Reconstruction.

### Phase 1: Direct lighting with MegaLights, no screen-space fallbacks

**Do**
1. Light direct illumination with UE 5.8 MegaLights: "1:1
   hardware RT direct light & soft shadows with no screen-space
   fallbacks."

**Check**
- The benchmark claim: "100+ FPS at native 1440p (no
   upscaling) with DLSS 4.5 Ray Reconstruction in open gameplay
   scenes (~80 FPS in the worst-case stress-test box shown
   here) on an RTX 4080 paired with a 13700K." These are the
   author's figures, not independently measured; the stress
   box is the scene shown in the clip.

**Why**
Direct light at 1:1 with no screen-space fallback removes a
whole class of artefacts (the author names none specifically;
no artefact comparison is claimed). The cost is paid in
hardware RT, and the FPS claim is the evidence offered that
it is affordable on an RTX 4080.

### Phase 2: Indirect GI and reflections from the custom path tracer

**Do**
1. Replace Lumen entirely: "Custom 1:1 per-pixel DXR path
   tracer replacing Lumen entirely (no Surface Cache cards or
   SSR)."
2. Trace "3-bounce pure Monte Carlo diffuse GI and 3-bounce
   specular reflections."

**Check**
- Indirect light must come from the tracer, not from cached
  cards or screen-space reflections. No comparison images or
  error metrics are in the retrieved evidence.

**Why**
Lumen's Surface Cache and SSR are approximations with their
own failure modes; a per-pixel tracer trades them for direct
sampling cost. The 3-bounce count is the quality/cost knob
the author states.

### Phase 3: Glass, caustics, and volumetrics inside the rays

**Do**
1. Render glass with "1:1 per-pixel RT Fresnel + 3-bounce
   refraction with RGB dispersion, paired with real-time GPU
   photon-splatting caustics."
2. Put volumetrics in the rays: "Live 3D smoke, fire,
   explosions, volumetric lights, fog, haze, and clouds. All
   also visible inside reflections and GI."
3. Support the material features named: "Emissive
   meshes/textures and thin-sheet subsurface scattering for
   foliage and cloth."

**Check**
- Volumetrics must be visible inside reflections and GI, not
  only in the primary view. That visibility is the stated test
  for the volumetric integration; no test scene breakdown is
  given.

**Why**
If a smoke plume vanishes in a reflection, the tracer is a
primary-ray effect, not a scene-wide one. Putting volumetrics
in the rays is what makes the destruction game's fire and
smoke read consistently.

### Phase 4: Live destruction updating the BVH in real time

**Do**
1. Build the tracer for "Dynamic destruction: Live-collapsing
   buildings and deforming cars, updating in the BVH in real
   time," for the author's "upcoming destruction game."

**Check**
- Collapsing geometry must update the acceleration structure
  live; stale BVH data would show as light leaking through
  rubble or shadows of buildings still standing. No BVH
  update timings are stated.

**Why**
A static-scene path tracer is a demo; a destruction game needs
the tracer to survive geometry that changes every frame. The
BVH update is the phase that decides whether the technique
ships in the game or stays a lighting test scene.

### Planned, not built

The post lists as coming soon: "a 3D reactive gas system,
volumetric clouds, and FLIP-based water." None of these is
claimed as working in this audit.

### The human method, distilled

1. Replace, don't augment: Lumen out, per-pixel DXR in at every
   stage, no screen-space fallbacks.
2. State the bounce counts (3 diffuse, 3 specular, 3
   refraction) as the quality contract.
3. Volumetrics and destruction must work inside the rays and
   the live BVH, or the tracer is not game-ready.
4. Denoise with DLSS 4.5 Ray Reconstruction; keep a fallback
   for non-NVIDIA GPUs.

**Depth status:** PARTIAL (full post text only; comments
unretrievable; architecture and benchmarks are the author's
claims in a high-level breakdown, with no code, no settings,
and no independent measurement).

## 4. "Built an 8 player car combat game with three.js + Rapier" (EricKeller2)

Source: https://www.reddit.com/r/threejs/comments/1yh9k0a/ |
r/threejs post 1yh9k0a (score 20, 4 comments; comments
unretrievable, Arctic Shift 422) | native Reddit clip (not
frame-reviewed). Game: Road Brawl, roadbrawl.com; "also on the
Epic Games Store now as a Windows app (same code wrapped in
Electron)."

Tools used: three.js r187 (WebGLRenderer); Rapier physics
("the compat WASM build, single threaded"); TypeScript + Vite;
Node room servers; Electron; KTX2 textures; granular synthesis
in an AudioWorklet "built from recorded engine cycles." No
Rapier version, no server code, and no synthesis parameters are
stated.

This audit reconstructs the architecture as stated in the
post. Every phase has three parts: **Do**, **Check**, and
**Why**. The video's core method is: one plain-TypeScript
simulation with zero DOM runs identically in the browser, in a
worker, and on the server, and everything else (physics,
damage, phones, sound) is built to survive that constraint.

### Phase 1: Write the simulation with zero DOM in it

**Do**
1. Write "the simulation is plain TS with zero DOM in it, so
   the exact same code runs in the browser, in a web worker,
   and on the Node room servers."

**Check**
- The same code must run in all three places without a DOM
  shim. If a DOM call creeps into the sim, the three-way
  identity breaks and the architecture's central claim fails.

**Why**
One sim, three hosts, no divergence: the browser, the worker,
and the server cannot drift apart if they are literally the
same code. The zero-DOM rule is the enforcement mechanism.

### Phase 2: Authoritative server, predicted self, interpolated others

**Do**
1. Run the server authoritative: "Server is authoritative,
   your own car is predicted and everyone else is
   interpolated."
2. Fill empty seats with bots: "8 cars per match, guns and
   rams, bots fill any empty seats so you never wait for a
   lobby." "Free, no signup."

**Check**
- Your own car must feel immediate (prediction) while other
  cars must read smoothly (interpolation) under server
  authority. No tick rate, latency figures, or reconciliation
  details are stated; none is claimed.

**Why**
Authority decides truth; prediction decides feel. Bots decide
whether a match starts at all. The lobby problem is solved by
not having a lobby wait.

### Phase 3: Dent and crumple cars where they are actually hit

**Do**
1. Deform damage at the hit point: "Cars dent and crumple
   where they actually get hit instead of swapping to a
   'wrecked' model."
2. Pay for it on phones: "Getting that cheap enough for
   phones took a while." No cost figures are stated.

**Check**
- Damage must read as located (dent where hit) and must run
  on phones. A wrecked-model swap would pass the second test
  and fail the first; a per-vertex deform that tanks phones
  would pass the first and fail the second.

**Why**
Located damage is the visible payoff of having a real physics
sim; a model swap would throw that payoff away. The phone
constraint is what makes it engineering rather than a demo.

### Phase 4: Build the tornado map as layered shells + a raymarched core

**Do**
1. Build the funnel from "layered shells plus a raymarched
   core on high settings."
2. Colour the dust from the ground it rips through: "the dust
   takes the color of whatever ground it's ripping through,
   and the stuff it tears off buildings comes down downwind a
   while later."
3. Let the tornado pick cars up: "It can also pick your car up
   and throw it."

**Check**
- Debris must land downwind and delayed, not straight down.
  The tornado must be a physics actor (it throws cars), not a
  backdrop.

**Why**
A tornado that only looks violent but never touches the sim
is scenery. Tying dust colour to ground, debris to wind, and
cars to the funnel ties the effect to the same sim the rest
of the game runs on.

### Phase 5: Survive phones with a step-down ladder and KTX2

**Do**
1. On the low tier: "loads KTX2 textures and drops the CPU
   copy after upload, dynamic resolution, and a step down
   ladder that turns effects off when frame times go bad."
2. Hunt platform-specific freezes: "At one point Firefox froze
   every single match and it turned out to be CSS rotated
   canvases on the minimap. That one took a while to find."

**Check**
- Frame times decide the ladder, not device names. The
  Firefox freeze is the cautionary case: the cause was a CSS
  detail on the minimap, nowhere near the renderer.

**Why**
Phones are not one tier; they are a ladder. KTX2 plus
dropping the CPU copy attacks memory, dynamic resolution
attacks fill, and the step-down ladder attacks the long tail
of bad frame times. Each rung is a different resource.

### Phase 6: Synthesize engine sound, and ship a telemetry key

**Do**
1. Synthesize, don't loop: "Engine sounds aren't loops,
   they're granular synthesis in an AudioWorklet built from
   recorded engine cycles."
2. Ship self-reporting: "if it runs like garbage on your
   machine, hit F8 in game. It sends me a report with frame
   times and your GPU, which has honestly been the most
   useful thing I've built."

**Check**
- The F8 report must carry frame times and GPU identity; that
  pair is what turns "runs like garbage" into a diagnosable
  report. No report format or sample is given.

**Why**
Loops repeat; granular synthesis from recorded cycles varies
with the engine state. And telemetry beats guessing: the
author names the F8 report, not any rendering feature, as the
most useful thing built. (Inference, labelled: the report is
presumably what found the Firefox minimap freeze class of
problem; the post does not say so.)

### The human method, distilled

1. One zero-DOM simulation, three hosts: browser, worker,
   server. Authority on the server, prediction for self,
   interpolation for others, bots so matches start.
2. Damage where hit, cheap enough for phones; tornado as a
   physics actor, not scenery.
3. Phones get a ladder (KTX2, no CPU copy, dynamic
   resolution, effect step-down), driven by frame times.
4. Ship the telemetry key: F8, frame times + GPU, "the most
   useful thing I've built" (author, quoted).

**Depth status:** PARTIAL (full post text only; comments
unretrievable; no tick rates, no cost figures, no code, and
the game itself was not run).

## 5. "Open Ocean Simulation" (whdeboer)

Source: https://www.reddit.com/r/GraphicsProgramming/comments/1yhnt2j/ |
r/GraphicsProgramming post 1yhnt2j (score 57, 9 comments; all
9 retrieved) | native Reddit clip (not frame-reviewed).
"This is running in a browser using WebGL2. The idea is to port
this to UE5 at some point."

Tools used: no engine named for the current build (WebGL2 in
the browser); Gerstner waves; FFT "generated from the Philips
spectrum"; a "clipmap style heightmap"; "Cook-Torrance BRDF
with a Beckmann roughness term and a Fresnel reflectivity
term"; "a single refraction ray" for light transmission.
Wave parameters "taken from publicly available buoy ocean
data." AI use disclosed: "AI is used to quickly iterate on
ideas and write boilerplate including the UI. I am a graphics
programmer of 25+ years and a former CG researcher." A
commenter points to Jerry Tessendorf's "Simulating Ocean
Water" for Gerstner waves en masse; no wave counts,
resolutions, or frame rates are stated anywhere in the
retrieved evidence.

This audit reconstructs the method as stated in the post and
the author's comments. Every phase has three parts: **Do**,
**Check**, and **Why**. The video's core method is: split the
waves by scale, sum them into one heightfield, and shade the
result with a physical BRDF, with no raytracing.

### Phase 1: Split the waves by scale

**Do**
1. Use Gerstner waves "for swells and larger wind waves."
2. Use FFT "for the shorter wavelength waves and ripples,"
   generated from the Philips spectrum.
3. Take Gerstner parameters from "publicly available buoy
   ocean data."

**Check**
- Each scale must read at its own size: swells as swell,
  ripples as ripple. Buoy data is the reality anchor for the
  large end; no buoy dataset is named.

**Why**
One wave model cannot cover swell to ripple cheaply. Splitting
by scale lets each model do the range it is good at, and buoy
data keeps the swell end honest instead of hand-tuned.

### Phase 2: Drive the waves with a wind flow map, then sum

**Do**
1. Let "a wind flow map affect the direction, amplitude,
   wavelength and speed of the waves."
2. Sum the Gerstner and FFT results "and used to deform a
   clipmap style heightmap."

**Check**
- Wind must change the waves visibly in direction and size,
  not just push a uniform field. The clipmap must keep detail
  near the viewer and coarsen with distance (inference from
  the clipmap form; the author does not describe the clipmap
  levels).

**Why**
Wind is the weather input; the flow map is how weather
becomes local wave behaviour. Summing into one heightfield
keeps the shading stage single: one surface, however many
wave sources fed it.

### Phase 3: Shade with Cook-Torrance, foam from crests, one refraction ray

**Do**
1. Shade with "a Cook-Torrance BRDF with a Beckmann roughness
   term and a Fresnel reflectivity term."
2. Calculate "foam from crest information."
3. Calculate "light transmission through thin waves using a
   single refraction ray and some simplifying assumptions
   about how light gets transmitted. No raytracing is being
   done."

**Check**
- Foam must sit on crests, not everywhere. Transmission must
  read through thin waves without a raytracer. The single-ray
  simplification is stated as a simplification; its error is
  not quantified in the retrieved evidence.

**Why**
Foam from crests ties the whitest water to the physics that
made it. One refraction ray is the cheap end of transmission:
enough to read thin-wave light, without paying for a
raytracer the author explicitly is not running.

### Phase 4: Find the bottleneck and plan the bake

**Do**
1. Profile: the author, in a comment, says "Next step is
   working on making it run faster. The Gerstner wave
   evaluation seems to be the current bottleneck and could be
   optimised, probably by baking some information."
2. Keep the UE5 port as an intention, not a claim: "The idea
   is to port this to UE5 at some point."

**Check**
- The bottleneck claim is the author's own profiling, stated
  with "seems to be." No frame times are given, so no speed
  claim is made in this audit.

**Why**
The most expensive stage is the first optimisation target,
and baking is the named direction. Naming the bottleneck
before the port keeps the UE5 work from inheriting a
known-slow stage unexamined.

### The human method, distilled

1. Split by scale (Gerstner swells, FFT ripples), anchor the
   large end in buoy data, drive both with a wind flow map.
2. One summed heightfield, one physical BRDF, foam from
   crests, one refraction ray, no raytracer.
3. Profile before porting: Gerstner evaluation is the stated
   bottleneck; baking is the planned fix; UE5 is an intention.

**Depth status:** PARTIAL (full post text + all 9 comments;
no wave counts, resolutions, frame rates, or code; the
clipmap levels and the simplifying assumptions are not
described in the retrieved evidence).

## 6. "Procedurally animated pixel art spider" (Fit-Heat4806)

Source: https://www.reddit.com/r/Simulated/comments/1ygqaan/ |
r/Simulated post 1ygqaan (score 233, 15 comments; comments
unretrievable, Arctic Shift 422) | native Reddit clip (not
frame-reviewed).

Tools used: none named. No engine, language, or tool is stated
in the post. The author says: "I've used a pretty similar
pattern as week before with cars." The pattern is the whole
audit; no tool claim is made beyond it.

This audit reconstructs the pattern as stated in the post.
Every phase has three parts: **Do**, **Check**, and **Why**.
The video's core method is: move a leg only when the body has
got too far from it, and coordinate the legs so the spider
never falls over.

### Phase 1: Trigger leg moves from body-to-leg distance

**Do**
1. Track the distance from the body to each leg.
2. "Whenever body is too far from some leg, leg moves to a new
   position."

**Check**
- A leg must move only on the distance trigger, not on a
  timer. (Inference, labelled: a timer would desynchronise
  the gait from the body's actual travel; the author states
  only the distance rule.)

**Why**
Distance-triggered steps keep the gait honest to the body's
motion: the spider steps because it has travelled, not because
a clock said so.

### Phase 2: Coordinate leg pairs and keep ground contact

**Do**
1. "Coordinate pairs of legs" (author's words; which pairs,
   and how, are not stated).
2. "Make sure 2 legs are always touching the ground."
3. "Rotate entire thing when player switches from looking left
   to right."

**Check**
- At every moment, at least 2 legs touch the ground. The
  facing flip must rotate the whole sprite; a flip that
  mirrors only the body would break the leg positions.

**Why**
The 2-leg contact rule is the stability invariant: it is what
keeps a distance-triggered gait from becoming a fall. Pair
coordination is what keeps the invariant true while legs
move one at a time.

### The human method, distilled

1. Steps are distance-triggered, not timed.
2. Coordinate pairs; hold the 2-leg ground-contact invariant;
   rotate the whole thing on a facing flip.
3. Reuse the pattern across subjects: the same pattern drove
   the author's cars the week before.

**Depth status:** PARTIAL, thin (a 3-sentence post, no tools,
no code, no parameters, comments unretrievable; the algorithm
is fully stated but nothing else is).

## 7. "Just Fable 5.2 + Custom Skills + Blender MCP" (psdwizzard)

Source: https://www.reddit.com/r/aigamedev/comments/1yi432c/ |
r/aigamedev post 1yi432c (score 21, 2 comments; both
retrieved, both praise, no technique) | native Reddit clip
(not frame-reviewed). Full post text was NOT retrievable: the
godot/aigamedev Arctic Shift queries returned HTTP 422, so this
audit rests on the scan snippet (300 characters or shorter) and
the title.

Tools used: Fable 5.2; Custom Skills; Blender MCP. That is the
complete tool list in the retrieved evidence. The snippet
says: "I put together a [guide](https://x.com/psdwizzard/status/2131151980529860790?a=X7DWPbUANNsYDQhlekE&s=46)
on how to do hard surface modeling with Fable for game
development. This has custom skills and apps that help aid
Fable. All the links to everything you need are here for free
on my X as an [arti..." (snippet truncated). The guide itself
was not retrieved or inspected (no live browser in this loop;
the X link was not fetched by any other route). No Fable
version detail beyond "5.2", no Blender version, no MCP
server name, no skill list, no prompts, and no workflow steps
are in the retrieved evidence. Commenter tomayt0 asks the
author to share the links in-thread because "X is blocked for
me"; no links were shared in the retrieved comments.
Commenter HdoNChaos: "The quality is incredible! I love the
details and the weighty movement!" No technique is stated in
either comment.

This audit states only what the snippet and title support.
Every phase below is the workflow the snippet claims exists,
not a workflow verified step by step. The video's claimed core
method is: Fable, aided by custom skills and apps, drives
Blender through MCP to do hard-surface modeling for game
development. Whether it iterates visually, what the skills do,
and what "weighty movement" refers to are NOT in the retrieved
evidence and are not claimed.

### Phase 1: (claimed) Set up Fable with custom skills and apps

**Do**
1. (Claimed in the snippet) Assemble "custom skills and apps
   that help aid Fable." Their names, contents, and number are
   not stated.

**Check**
- Not verifiable from the retrieved evidence. The guide would
  be the check; it was not retrieved.

**Why**
- Not stated. No principle is quoted, because none is in the
  retrieved evidence.

### Phase 2: (claimed) Model hard surfaces in Blender via MCP

**Do**
1. (Claimed in the snippet) Do "hard surface modeling with
   Fable for game development" through Blender MCP.

**Check**
- The only quality evidence in the retrieved comments is
  praise for "the details and the weighty movement." No
  before/after, no iteration count, and no visual-review loop
  is shown in the retrieved evidence.

**Why**
- Not stated. The MCP pattern's value (an agent driving the
  DCC and iterating visually) is the P2 gap's rationale, not
  a claim this audit can attribute to this author from the
  retrieved evidence.

### The human method, distilled

Nothing distillable beyond the title: Fable 5.2 + custom
skills/apps + Blender MCP, aimed at hard-surface modeling for
games. No quoted principle exists in the retrieved evidence.

**Depth status:** DEPTH-LIMITED (title + truncated snippet +
2 comments; full post text unretrievable, 422; the X guide
not retrieved). A media download would NOT add the guide: the
tooling signal lives in the guide text, not in the native
clip. What would lift this audit: retrieving the guide (its
skill/app list and steps) or a full post text with the
workflow described. Until then it is adjacent evidence for
the P2 MCP-driven DCC gap, not a fill, and no skill is staged
from it.

## 8. "Procedural Crocodile Leather Material (Blender Tutorial)" (Ryan King Art)

Source: https://www.youtube.com/watch?v=tQTYThqGNvQ | Ryan
King Art | 17:14 (1,034 s), 121 views at summarize time,
uploaded 2026-12-11 | `yt_summarize` transcript source: none,
0 segments; metadata + description read firsthand. Two media
downloads attempted under the pre-approved allowance (high,
then low); both failed (see Depth status). No frames were
reviewed; no frame is described.

Tools used: Blender (procedural material); a "customizable"
node / node group (description keywords: "node group",
"customizable"); Poly Haven HDRI "small_hangar_02" (linked in
the description as the HDRI used). Project files are sold
(Gumroad / Patreon / Superhive links in the description; not
inspected, no contents claimed). No Blender version, no node
names, no parameter values, and no shader names are in the
retrieved evidence. Description keywords: Blender Tutorial,
leather, Crocodile Leather, material, shader, procedural,
node group, fabric, cloth, customizable.

The description's timestamps give the video's structure only.
Every phase below is that structure, labelled as such; no
phase content is claimed beyond the timestamp labels.

### Phase 1: Customizable Node (0:00-1:02, per timestamps)

**Do**
1. Per the description timestamps: Intro (0:00), "Customizable
   Node" (0:14), "Support the Channel" (1:02). What the
   customizable node exposes, and how, is not in the retrieved
   evidence.

**Check**
- Not verifiable from the retrieved evidence.

**Why**
- Not stated.

### Phase 2: Scene Setup (1:17-4:36, per timestamps)

**Do**
1. Per the description timestamps: "Scene Setup" (1:17), then
   "Procedural Setup" (4:36). The HDRI linked is Poly Haven
   small_hangar_02; whether it is used in this phase is an
   inference, labelled, not a stated fact.

**Check**
- Not verifiable from the retrieved evidence.

**Why**
- Not stated.

### Phase 3: Procedural Setup and Node Group (4:36-16:02, per timestamps)

**Do**
1. Per the description timestamps: "Procedural Setup" (4:36),
   "Node Group" (10:47), "Closing" (16:02). No node names,
   values, or techniques are in the retrieved evidence, so
   none is claimed. The video belongs to the author's
   "Procedural Material Playlist" and the material is sold as
   part of an "Ultimate Procedural Material Pack"; neither
   fact adds workflow content.

**Check**
- Not verifiable from the retrieved evidence.

**Why**
- Not stated.

### The human method, distilled

Nothing distillable: no principle, parameter, or technique is
stated in the retrieved evidence beyond "procedural" and
"customizable node group."

**Depth status:** DEPTH-LIMITED (no captions/transcript; both
media downloads failed with "only images are available for
download / requested format is not available," no approval
gate hit, 2 attempts on this one video, no third attempt made;
no Whisper transcription attempted). A media download that
succeeded, plus frame review, would add the node graph, node
names, and values, and would be expected to lift this audit to
PARTIAL. Re-checking later (formats may appear once the
upload-day processing completes) is the concrete next step;
no re-attempt was made in this run beyond the 2 allowed
attempts on this video.


## Have-vs-need: Aegis (primary)

Repo evidence is from `references/aegis-pipeline-inventory.md`
(repo-research audit of Emperiusm/aegis, 2026-09-26). HAVE only
with that evidence; everything else is NEED until verified
against the repo tree.

| Tool / stage | Found in | Status | Repo evidence | Recommendation |
|---|---|---|---|---|
| Prompt-iteration discipline for AI generation (skeleton first prompt, small specific follow-ups, round-vs-previous check) | Audit 1 (Pillowfort) | NEED | No AI-vendor generation/acceptance spec in the inventory; intake/ exists but no "what good means" per asset type | Backlog: adopt the iteration checklist as intake guidance (see Gap recommendations 1). Does not close the P1 spec gap |
| Rigging / skinning / animation-retarget stage | Audits 1, 6 (adjacent only) | NEED | Inventory: "No rigging / skinning / animation-retarget stage in the foundry" | Watchlist: audit 6's leg-coordination pattern is procedural animation, not rigging; audit 1 shows people staying plastic. No change |
| Per-asset performance budgets (tri counts, texel density, draw calls) | Audits 3, 4 (adjacent only) | NEED | Inventory: no per-asset performance budgets | Watchlist: FPS figures and a phone step-down ladder are runtime numbers, not per-asset budgets |
| Automated engine (UE) import validation gate | None | NEED | Inventory: no automated UE import validation | Skip this run: nothing found |
| Mesh compression + virtual-texture output standard | None | NEED | Inventory lists no such standard (P1 gap) | Skip this run: nothing found |
| Mesh-refinement stage with deviation metrics | None | NEED | Inventory lists no such stage (P1 gap) | Skip this run: nothing found |
| MCP-driven DCC loop (agents drive Blender/UE, iterate visually) | Audit 7 (adjacent only) | NEED | No MCP DCC loop in the inventory (P2 gap) | Backlog: guide retrieval is the next step (see Gap recommendations 2). Do not design from the title alone |
| TRELLIS image-to-3D generation | Audit 1 (explicitly NOT used) | HAVE | Inventory: TRELLIS-2 image-to-3D in trellis-pipe | Watchlist: Pillowfort's refusal to bring in Meshy/Tripo models is a contrast case, not new evidence about TRELLIS |
| LOD generation, UV unwrapping (xatlas), OptiX baking, ORM packing, QA gates | None directly | HAVE | Inventory: runtime/lods, runtime/uv_xatlas, runtime/bake_optix, runtime/orm_pack, runtime/qa, review/ | No change |
| Custom DXR path tracer replacing Lumen (UE 5.8, MegaLights, DLSS 4.5 RR) | Audit 3 | NEED | UE5 client lives in separate repo Emperiusm/Aetheria, not visible to the auditor; no path-tracer stage in the inventory | Skip: UE-only, hardware-gated, no code shared. Keep as a benchmark reference only |
| Deterministic headless sim + authoritative server pattern | Audit 4 | PARTIAL | Inventory: deterministic Rust zone sim (crates/zone, Q16.16 fixed-point) exists, but it is a Rust zone sim, not a zero-DOM TS sim shared across browser/worker/server | Watchlist: the zero-DOM same-code pattern is a transferable idea, not a replacement for the Rust sim |
| Procedural material / node-group authoring (Blender) | Audit 8 (DEPTH-LIMITED) | NEED | No material authoring stage or PBR material import policy in the inventory | Watchlist only: no node names or parameters were retrieved |

## Have-vs-need: 2d3d

Repo evidence from `references/2d3d-pipeline-inventory.md`
(Godot 4.7.2, Mobile renderer, Jolt physics; audit + roadmap,
2026-09-26).

| Tool / stage | Found in | Status | Repo evidence | Recommendation |
|---|---|---|---|---|
| Asset import validation gate (naming, dims, pivots, frame-manifest, provenance) | None | NEED | Roadmap rec 9, highest-value cheap gap; no gate in the inventory | Skip this run: nothing found. Audit 6's frame-manifest-free pixel animation is not a manifest |
| Production-conversion stage (retopo, UV, rig, LOD, compression) | None | NEED | Roadmap rec 20; no such stage in the inventory | Skip this run: nothing found |
| Written art bible / style enforcement | None | NEED | Roadmap rec 2; no art bible in the inventory | Skip this run: nothing found |
| Procedural pixel-art animation from one data source (distance-triggered gait) | Audit 6 | PARTIAL | Inventory: procedural texture/audio generators (pipeline/proc/) exist, but no procedural character-animation stage is listed; pixelize + asset installer with manifest exists | Watchlist: the leg-coordination pattern is a cheap procedural-animation idea for stand-in creatures; the repo's procedural rigs are stand-ins (beads 9le.25, p06.10) |
| Godot import validation / export budgets | Audits 4, 5 (adjacent only) | NEED | 2d3d inventory names no Godot import gate (that P1 row belongs to Solarempire); 2d3d QA gates are gdUnit4/qa gates, not import gates | Watchlist: Road Brawl's F8 telemetry idea is transferable to QA, not an import gate |
| Reference-driven reconstruction (Depth Anything 3 + SAM 2) | None | HAVE | Inventory: pipeline/reference/recon_pipeline.py | No change |
| AI image client with fail-closed spend gate | Audit 1 (adjacent only) | HAVE | Inventory: pipeline/image_client.py, $20 slice budget, $0.00 spent | Watchlist: Pillowfort's time cost (1-5 h first build, 1+ h follow-ups) is a different budget (time, not spend); no spend figures in audit 1 |

## Have-vs-need: Desktop City

Repo evidence from `references/desktop-city-pipeline-inventory.md`
(Godot 4.7.2, PRD v1.5; deliberately independent of Aegis).

| Tool / stage | Found in | Status | Repo evidence | Recommendation |
|---|---|---|---|---|
| Shader-driven skyline fill | None | NEED | Inventory: "No equivalent; every building is authored or generated" (P1 gap) | Skip this run: nothing found. The Earth globe (audit 2) is not skyline fill |
| AI-vendor acceptance spec per asset type | Audit 1 (adjacent only) | NEED | Inventory: generated code/images/geometry require execution + visual review and human approval (PRD 17.1), but no written "what good means" per asset class | Backlog: same intake-guidance input as Aegis (Gap recommendations 1), adapted to the repo's human-approval rule |
| Procedural authoring (buildings, facades, trees, streets) | Audits 1, 2, 4 (patterns only) | HAVE | Inventory: tools/procedural_art.py, building_families.py, facade_parts.py, city_trees.py, and related family modules | Watchlist: Pillowfort's place-building speed and the Earth globe's live-data compositing are pattern inputs, not replacements for the repo's own procedural authoring |
| Headless Blender sprite render + sprite contract | None | HAVE | Inventory: tools/gen_iso_sprites.py and related render tools, tools/asset_standards.py, data/asset_standards.json | No change |
| QA gates + fail-closed pre-spend checks | Audit 4 (telemetry idea) | HAVE | Inventory: tools/qa_*.py, run_suite.py + suite_floor.json, tools/spend.py | Backlog: consider an F8-style in-game perf report (frame times + GPU) as a QA addition; see Gap recommendations 3 |
| Ocean / water shader (Gerstner + FFT, Cook-Torrance) | Audit 5 | NEED | Inventory lists water-transit tests but no ocean wave shader stage | Watchlist: the split-scale wave method is a candidate if water ever needs open-water rendering; no adoption step now |
| Tree/plant package (drop-in, seasons/weather) | Scanned, not audited (tree.js v1.0.0, 1ygwkxo) | NEED | Inventory: city_trees.py exists; no drop-in tree package is listed | Skip: announcement only, no workflow retrieved; noted under Non-goals |

## Have-vs-need: Solarempire

Repo evidence from
`references/solarempire-pipeline-inventory.md` (Godot 4.7.x
direction, ADR 0016; engine-neutral asset pipeline).

| Tool / stage | Found in | Status | Repo evidence | Recommendation |
|---|---|---|---|---|
| Godot import validation gate + re-measured export budgets | Audits 3, 4 (adjacent only) | NEED | Inventory: no Godot project yet; export budgets are oracle budgets (ADR 0003 requires re-measuring); no import gate | Watchlist: DXR FPS and Road Brawl's phone ladder are not Godot measurements |
| AI-vendor acceptance spec for Meshy-class inputs | Audit 1 (adjacent only) | NEED | Inventory: concept PNG is visual authority, but no acceptance spec beyond that convention | Backlog: same intake-guidance input as Aegis (Gap recommendations 1) |
| Rigging stage | Audits 1, 6, 7 (adjacent only) | HAVE | Inventory: stages/rig.py and assetpipe/blender/rig.py; "unlike Aegis's foundry, Solarempire's pipeline rigs" | No change: none of the audits shows a rigging stage that beats the repo's own |
| Retopo / UV / bake / LOD / export pipeline | None directly | HAVE | Inventory: audit -> prepare -> segment -> retopo -> match_camera -> texture -> finish -> compare; LOD0-LOD3 + HLOD + collision GLBs, manifest.json | No change |
| Per-asset audit + optimization reports with measured figures | Audit 3 (contrast) | HAVE | Inventory: per-asset reports (e.g. Aurelia Ring Station 3,104,038 tris -> 299,998-tri LOD0, silhouette IoU 0.998) | Watchlist: DXR's FPS claims are unmeasured by comparison; the repo's measured-report discipline is the stronger pattern |
| Live-data globe / satellite propagation | Audit 2 | NEED | No such stage in the inventory | Skip: no transferable need stated for this repo; watchlist only |
| Authoritative-server multiplayer sim | Audit 4 | NEED | No multiplayer/sim stage in the inventory (asset pipeline only) | Skip: outside the pipeline's scope as inventoried; the zero-DOM pattern is noted for Aegis, not adopted here |

## Watchlist trending

`bin/trend_watchlist.py` was run with the extracted tool names,
but its token-overlap matching falsely tagged 28 rows (Claude
Code / Codex / GPT Astra / MiniMax H3 / procedural-material /
three.js rows that share a token with today's tools but not the
tool or workflow). Those tags were reverted from the watchlist
file, which was restored from its pre-run backup, and the
script's snippet is NOT pasted here because it is false.
Manual, genuine-only trending follows. The watchlist file
itself carries exactly 4 genuine "seen again 2026-12-11"
annotations, plus 8 genuinely new rows dated 2026-12-11 (see
below).

- **MCP servers driving Blender/Unreal (agentic DCC)** (first
  seen 2026-09-27, BACKLOGGED, P2 gap): GENUINE reappearance.
  Audit 7 names Fable 5.2 + Custom Skills + Blender MCP for
  hard-surface modeling. DEPTH-LIMITED evidence; adjacent
  only, not a fill. Annotated in the watchlist.
- **Fable 5.2 steering (Opus-class model driving Blender MCP
  plus Tripo)** (2026-11-10, WATCH): GENUINE reappearance for
  the Fable + Blender MCP part. Tripo was NOT named in today's
  retrieved evidence. Annotated in the watchlist.
- **Claude Fable 5.2 as Blender-Python 3D modeling code
  agent** (2026-11-19, WATCH): GENUINE reappearance. Audit 7
  names Fable 5.2 + custom skills/apps for hard-surface
  modeling via Blender MCP. DEPTH-LIMITED. Annotated in the
  watchlist.
- **Rapier physics (three.js WebGPU game)** (2026-11-10,
  WATCH): GENUINE reappearance for Rapier + three.js. Audit 4
  uses Rapier compat WASM with three.js r187 WebGLRenderer,
  not WebGPU as in this row; the renderer difference is noted
  in the annotation. Annotated in the watchlist.
- **Poly Haven base textures in scripted Blender pipelines**
  (2026-11-20, WATCH): ADJACENT ONLY, not annotated as a
  reappearance. Audit 8 links a Poly Haven HDRI
  (small_hangar_02) for scene setup; it is not "base textures
  as shader inputs in a scripted pipeline."
- **Rule-based seed-driven procedural music + pixel-art band
  sync** (2026-12-10, WATCH): NOT a reappearance. The script
  matched on the token "procedural pixel"; audit 6 is a
  different author, a different pattern (leg coordination),
  and no music. No annotation.
- **Claude Code + Tripo / Codex CLI + Blender MCP / GPT Astra
  rows**: NOT reappearances. Audit 1 uses Claude Code with
  Pillowfort and explicitly did NOT bring in Tripo/Meshy
  models; Codex and GPT Astra are not named in any audit
  today. No annotation.

New watchlist rows appended 2026-12-11 (append-only; nothing
deleted): Google Pillowfort AI game/world generation; UE 5.8
custom DXR path tracer + MegaLights + DLSS 4.5 RR; live-data
Earth globe (Vite + Three.js, Celestrak, NASA Black Marble,
USGS); authoritative-server browser multiplayer (three.js
r187 + Rapier, zero-DOM sim); granular-synthesis engine
sounds in AudioWorklet; Gerstner + FFT ocean on a clipmap
heightmap; procedural pixel-art leg-coordination animation;
Blender procedural crocodile leather material (Ryan King Art,
DEPTH-LIMITED). Fable 5.2 + Blender MCP was NOT added as a new
row: it already has three watchlist rows, annotated above.

## Gap recommendations

1. **Draft the Pillowfort iteration checklist as intake
   guidance (Aegis intake/, 2d3d, Solarempire, Desktop City
   human-approval rule).** From audit 1 only: skeleton first
   prompt (places, order, controls); small, specific, HOW-level
   follow-ups; max 3 worlds per message; check every round
   against the previous round; budget 1-5 hours for a first
   build and up to 1+ hour per follow-up; expect places to
   improve faster than people. Concrete next step: write the
   checklist as a guidance note, labelled as an iteration
   discipline, not as an acceptance spec. It does not close
   the P1 acceptance-spec gap, which still needs written "what
   good means" per asset type with scored thresholds.
2. **Retrieve the Fable guide before any P2 MCP-DCC design
   work.** Audit 7's guide (X link in the snippet) is the
   missing evidence: skill/app list, steps, and whether a
   visual iteration loop is shown. Concrete next step: fetch
   the guide through a permitted route on a later run and
   re-audit; do not design a foundry MCP loop from a title.
   If the guide stays unretrievable, the P2 evidence stays at
   title level.
3. **Spec an F8-style in-game perf report for Desktop City QA
   (and as a candidate for 2d3d's QA gates).** From audit 4:
   one key sends frame times + GPU identity; the author calls
   it "the most useful thing I've built." Concrete next step: a
   one-page spec naming the report fields (frame times, GPU)
   and the trigger, fitted to Desktop City's existing
   run_suite.py / suite_floor.json QA. This is a QA addition,
   not an import gate and not a per-asset budget.
4. **Keep the DXR path tracer as a benchmark reference only;
   do not adopt.** Audit 3 shares no code and no settings, is
   UE-only and RTX-4080-gated, and its FPS figures are the
   author's claims. Concrete next step: none, beyond keeping
   the watchlist row. If a code release appears, re-audit
   before any Aetheria-side discussion.
5. **Watch the Gerstner + FFT ocean method for any future
   open-water work.** Audit 5's split-scale method with buoy
   data and a stated Gerstner bottleneck is a clean reference
   for Desktop City water or Solarempire environments if
   either ever needs open water. Concrete next step: none now;
   the watchlist row carries the method. Do not start water
   work on the basis of this audit alone.

## Non-goals: tools found but correctly skipped

- **Bilbo's Treasure Chest high-to-low-poly workflow, 7 UDIM
  textures** (r/3Dmodeling, SpinokingPM, score 39): scanned,
  not audited (cap). One-line post, no tools named, comments
  unretrievable; a UDIM count is not a texturing workflow.
- **M.E.C. animation calculator rebuild** (r/blender,
  deathender, score 101): scanned, not audited (cap). Rich
  comments about weight, suspension, and a wheel-sliding
  defect, but no tool names or calculator parameters in the
  retrieved evidence.
- **Mr. Kim, PSX-style character** (r/blender + r/godot
  cross-posts, kotarix231, scores 551/234): scanned, not
  audited. "Made in Blender" is the whole tooling statement;
  no workflow, no Godot import detail.
- **tree.js v1.0.0 drop-in trees/plants/ivy package**
  (r/threejs, IDontMindMuch): scanned, not audited.
  Announcement + repo link only; no workflow, parameters, or
  generation method in the retrieved evidence.
- **Mix Fluids Fail R&D** (r/Houdini, Rnbdg): scanned, not
  audited. Old animation, camera tracked from a phone shot of
  a glass; comments debate Karma vs Redshift with no recipe.
- **Godot history visualisation (Gource), ammo factory,
  Zweihander rework, driving sim on a 404 page, seasons in a
  Zelda-like, and the remaining zero-tooling-signal posts**:
  scanned, not audited. Showcase or discussion posts with no
  extractable tooling workflow in the retrieved evidence.
- **YouTube channel videos other than audit 8** (12 videos):
  scanned only. Titles/descriptions only; no workflow claimed
  from a snippet. The two Dec 9 videos (Art Deco assets,
  Blender animation for beginners) remain scan-only, as on
  Dec 10.

## skill_library artifacts

Two skills are staged from this run (depth-calibration gate
applied: each is executable from the skill file alone on the
evidence retrieved; DEPTH-LIMITED audits 7 and 8 and thin
audit 6 staged nothing, per the rule that thin evidence is
never padded into `skills/`):

- `skills/procgen-worlds/pillowfort-ai-world-prompt-iteration/SKILL.md`
  (new; from audit 1; category procgen-worlds). Dedup: no
  Pillowfort skill existed.
- `skills/engine-runtime/threejs-rapier-authoritative-multiplayer/SKILL.md`
  (new variant; from audit 4; category engine-runtime).
  Dedup: distinct from `threejs-sim-render-split-horde`
  (headless sim, no netcode/Rapier) and
  `multiplayer-movement-smooth` (Unity, no Rapier/authoritative
  server); the Road Brawl contribution is the zero-DOM
  same-code sim across browser/worker/server, authoritative
  Node rooms, prediction/interpolation, bot-filled matches,
  and the phone perf ladder.

Also staged: this report at
`docs/scout-reports/have-vs-need-2026-12-11.md`, the synced
watchlist rows at
`video-tooling-scout/references/tooling-watchlist.md`, and
the grouped-table rows in `skills/README.md` plus the updated
skill/category counts in the root README. Push route: the
standing pre-approval (2026-10-17) via
`~/workspace/skills/video-tooling-scout/bin/push_skill_library.py`,
dry-run first, workflow files held back if present; ref
verified on GitHub after push.
