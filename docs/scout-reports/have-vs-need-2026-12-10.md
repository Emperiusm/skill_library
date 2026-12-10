# Video tooling scout: have-vs-need - 2026-12-10

Run: daily-video-tooling-scout, Thu 2026-12-10 08:18 ET. Depth mode:
`pre-approved`, max 2 media downloads (enabled by Ehsan 2026-09-27).
Window: last 2 days of Reddit posts (Dec 8-10, 2026); YouTube 14-day
channel window. No live browser used anywhere in this loop. Report file
(internal bookkeeping location for this goal): this file under
`hidden_files/scout-2026-12-10/`; the same report is published to
`docs/scout-reports/` in the skill_library staging tree.

## Gap alerts

**No P1/P2 gap is filled this run.** Two adjacent-only items, stated
plainly so they are not mistaken for fills:

1. **Seed Hunter's seed-hunt + Image Compare loop is NOT the P1
   AI-vendor acceptance spec.** Audit 8 tries many seeds, compares
   Stage 1 vs Stage 2 images, and keeps the best take, but no written
   "what good means" per asset type, no scored thresholds, and no
   acceptance record is shown. The selection habit is useful; the
   spec gap stands.
2. **The MiniMax H3 8GB settings are NOT per-asset performance
   budgets.** Audit 7 names samplers and a 319-second render on an
   RTX 5050, but no tri counts, texel density, or draw-call budget.
   The low-VRAM recipe gap and the perf-budget gap both stand.

Re-scan note, not new evidence: the Unreal "Retarget Pose From Mesh"
post (audit 8 on 2026-12-09) and the Props Pixaroma Ep46 video
(audit 5 on 2026-12-09) both reappeared in the overlapping 2-day
window. Neither was re-audited. The retarget post remains adjacent
evidence only for the aegis P1 rigging/retarget stage: a retarget
that works in the animation blueprint and breaks in real time, with
no fix demonstrated.

## Videos scanned

- **Reddit:** 15 video posts returned across 23 subreddits (unity,
  unrealengine, godot, threejs, GraphicsProgramming, blender, houdini,
  substance3d, photogrammetry, gameassets, topology, aigamedev,
  comfyui, vibecoding, technicalart, proceduralgeneration, vfx,
  RealTimeVFX, shaders, VoxelGameDev, Simulated, 3Dmodeling, gamedev),
  min score 20, via Arctic Shift. 2-day window. Coverage gap: 8
  subreddits returned HTTP 429 on the scan (unity, godot, threejs,
  blender, aigamedev, technicalart, vfx, Simulated); their posts are
  missing from this run. No retry was made (429 is a hard stop).
  Full post text was re-fetched for the proceduralgeneration and
  Houdini audited posts; the comfyui and Substance3D re-fetch returned
  HTTP 422 (same failure as 2026-12-08/09), so audits 3, 6, and 7
  rest on 300-character (or shorter) scan snippets plus, for audit 8,
  the comment thread. The comment fetch returned HTTP 422 for every
  post except audit 8; no fallback retry was made.
- **YouTube:** 11 verified channels scanned; 13 videos inside the
  14-day window. First attempt failed on all 11 channels with SSL
  CERTIFICATE_VERIFY_FAILED (the sandbox egress CA had rotated
  again). The current Hatch egress CA was refreshed from
  `/usr/local/share/ca-certificates/hatch-egress-ca.crt` into both
  yt-dlp venv certifi bundles and the re-scan returned 13 videos with
  zero warnings. All 13 were already scanned in prior runs; the two
  newest (Art Deco assets, Dec 9; Blender animation beginners, Dec 9)
  were scanned only, title/description/score, no workflow claimed
  from a snippet. No YouTube channel video was deep-analyzed this
  run; the one deep-analyzed YouTube video (audit 8) came in via its
  Reddit post.
- **Deeply analyzed:** 8 (the cap), all new this run. Depth-escalation
  usage: 1 download attempted, 1 succeeded, 0 skipped, 0 approval
  gates hit. The download was audit 8 (Seed Hunter): captions were
  unavailable, so the 720p download (66 MB) plus 12 frame reads were
  what lifted it from DEPTH-LIMITED to PARTIAL. The second allowance
  was unused: no other YouTube audit lacked captions, and every
  Reddit audit is a native clip where the tooling signal is in the
  post text and comments. No Whisper transcription was attempted
  (sandbox model download is forbidden; see the skill).

## Deeply analyzed videos

| # | Title | Creator / channel | URL | Duration | Depth |
|---|-------|-------------------|-----|----------|-------|
| 1 | River Scars | flight404 / Robert Hodgin (r/proceduralgeneration) | https://rivers.roberthodgin.com/ (video: https://v.redd.it/wqoj0re9te6i1) | native clip | PARTIAL |
| 2 | I built a rule-based band that writes and plays its own songs (no AI in the music) | plainoldcodes (r/proceduralgeneration) | https://v.redd.it/kf6pd12zgc6i1 | native clip | PARTIAL |
| 3 | ComfyUI MiniMax H3: Copy Any Image Style to AI Videos + 2K Upscaling (With RTX3060 6GB) | r/comfyui post 1yfx9t2 | https://v.redd.it/ws7otuhg7c6i1 | native clip | DEPTH-LIMITED |
| 4 | A coral atoll that's rebuilt on every visit: GPU-sculpted seabed, procedural corals and creatures, live synthesized sound, in the browser (WebGPU) | Awkward-Horror-9182 (r/proceduralgeneration) | https://v.redd.it/0gjfjvrywi6i1 | native clip | PARTIAL |
| 5 | Happy Holidays VFX | Prestigious_Hunt6837 (r/Houdini) | https://v.redd.it/o4901yff0g6i1 | native clip | PARTIAL |
| 6 | Vidu S3 real time video editing model | r/comfyui post 1yg6j2k | https://v.redd.it/vmcswis34e6i1 | native clip | DEPTH-LIMITED |
| 7 | MiniMax H3 - 8GB VRAM | r/comfyui post 1yh3o22 | https://v.redd.it/s4lu9w4w6m6i1 | native clip | DEPTH-LIMITED |
| 8 | h3 Seed Hunter v3.5 release + FULL usage guide! Hunting & upscaling, seamless video continuation, voice gen, v2v, etc. | foxdit / Fox Fur Essence Films (r/comfyui) | https://www.youtube.com/watch?v=oD85kYLJ5LA | 24:30, 7,077 views | PARTIAL |

## 1. "River Scars" (flight404)

Source: https://www.reddit.com/r/proceduralgeneration/comments/1yg9wot/ |
r/proceduralgeneration post 1yg9wot (score 700, 40 comments; comments
unretrievable, Arctic Shift 422) | native Reddit clip (not
frame-reviewed) | Live site: https://rivers.roberthodgin.com/ (not
inspected; no live browser in this loop)

Tools used: Houdini (original version); WebGPU (ported version);
Claude (porting + erosion simulation). No Houdini version, no
WebGPU framework, no erosion parameters, and no code stated.

This audit reconstructs the workflow as stated in the post. Every
phase has three parts: **Do**, **Check**, and **Why**. The video's
core method is: keep the river system code, change the runtime, and
add erosion so the landscape earns the rivers.

### Phase 1: Explore meandering river systems in code, over years

**Do**
1. Build meandering river systems in code, iterating over "nearly a
   decade" (author's words). This installment is the latest one.
2. Add hierarchical branching: rivers branch, and branches branch.

**Check**
- The system must play well in desktop browsers. Mobile is the
  stated weak spot: "fine on mobile, at least on my Pixel 11, but
  has limited controls." Press 'f' for fullscreen mode.

**Why**
A river system is judged by whether it reads as a landscape in a
browser, not by its node graph. Branching hierarchy is what makes a
river look like a river system rather than a single line.

### Phase 2: Port the Houdini original to WebGPU with Claude, adding erosion

**Do**
1. Start from the original version, made in Houdini.
2. Use Claude to port it to WebGPU and "to create a reasonable
   erosion simulation for more interesting landscapes" (author's
   words, quoted exactly).

**Check**
- No erosion parameters, no before/after comparison, and no
  performance figure are stated in the retrieved evidence. Do not
  claim the erosion model was verified in this run.

**Why**
Erosion is what connects the rivers to the land. Without it, rivers
sit on top of a landscape; with it, the landscape is shaped by the
water that runs over it. That is the author's stated reason for
adding the simulation in the port, not in the original.

### The human method, distilled
1. **Iterate for years on one system.** The installment, not the
   demo, is the unit of work.
2. **Port the system, add the physics the new runtime needs.**
   Erosion arrived with the WebGPU port.
3. **Browser playability is the check.** Desktop first; mobile
   controls are a known limitation, stated openly.

**Depth status:** PARTIAL (full post text, 510 characters, read
firsthand; 40 comments unretrievable, Arctic Shift 422; the live
site and any code were not inspected; no parameters). No skill: a
two-paragraph post with no parameters or code is not an executable
workflow; padding it into `skills/` would fail the
depth-calibration gate.

## 2. "I built a rule-based band that writes and plays its own songs" (plainoldcodes)

Source: https://www.reddit.com/r/proceduralgeneration/comments/1yfye9e/ |
r/proceduralgeneration post 1yfye9e (score 84, 41 comments; comments
unretrievable, Arctic Shift 422) | native Reddit clip (not
frame-reviewed)

Tools used: Claude (development; the author's coding skills are
"extremely limited" and he "heavily relied on Claude for the
development parts"); the author's own music theory and taste. No
language, engine, audio library, or pixel-art tool named. No AI
generates any music or video, by the author's explicit statement.
The voice is built from real recorded vocals, stitched by rules;
"no synthesized or AI voice."

This audit reconstructs the workflow as stated. Every phase has
three parts: **Do**, **Check**, and **Why**. The video's core
method is: one seed, one song, one data source, so the sound and
the picture cannot disagree.

### Phase 1: Write the song as rules, driven by a seed

**Do**
1. Encode the author's music theory and taste as rules covering
   chords, riffs, drums, bass, solos, lyrics, and the vocal tune.
2. Drive everything from a seed: "Same seed, same song."
3. Stitch the voice from real recorded vocals by rules. No AI voice,
   no synthesized voice.

**Check**
- The author is "lukewarm on most of what it generates," and says
  "now and then it makes a track I really like." Quality is a
  taste judgment, and the author does not claim otherwise. Do not
  report a quality score; none is stated.

**Why**
Rules plus a seed make the output reproducible and attributable:
a bad song can be traced to a rule or a seed, not to a model's
mood. The author's framing is explicit that the questionable
quality is visible ("you can tell probably from the questionable
quality of output").

### Phase 2: Drive the pixel-art band from the same data

**Do**
1. Drive a pixel-art band that plays the song from the same data
   that made the song.
2. Match the performance to the music exactly: "The drum hits and
   guitar finger positions match what's actually being played,
   since it all comes from the same data."

**Check**
- Watch the guitar playing: finger positions must match the notes
  being played. That match is the part the author says he is
  "particularly kind of happy about."

**Why**
One data source for sound and picture removes the sync problem
instead of solving it. A band animated from a separate timeline
can drift; a band animated from the song's own data cannot play a
note the song does not contain.

### The human method, distilled
1. **Rules you can trace, seeds you can replay.** Reproducibility
   over surprise.
2. **Same data, sound and picture.** Sync is a property of the
   data source, not a post-process.
3. **Real voice, stitched by rules.** Recorded vocals, no AI voice,
   stated as a deliberate boundary.
4. **Taste is the author's, stated as taste.** "Lukewarm on most"
   is the honest quality report; do not upgrade it.

**Depth status:** PARTIAL (full post text, 1,498 characters, read
firsthand; 41 comments unretrievable, Arctic Shift 422; no code,
no tool names beyond Claude, no parameters). No skill: no
executable steps, languages, or libraries are stated.

## 3. "ComfyUI MiniMax H3: Copy Any Image Style to AI Videos + 2K Upscaling" (r/comfyui)

Source: https://www.reddit.com/r/comfyui/comments/1yfx9t2/ | r/comfyui
post 1yfx9t2 (score 48, 5 comments; full post text and comments
unretrievable, Arctic Shift 422) | native Reddit clip (not
frame-reviewed)

Tools used: ComfyUI; MiniMax H3; a "MiniMax H3 Style Transfer LoRA"
(post title); 2K upscaling; an RTX 3060 6GB (title). No LoRA name,
no workflow name, no steps, sampler, resolution, or timings stated
in the retrieved evidence.

This audit reconstructs the workflow as stated in the scan snippet.
Every phase has three parts: **Do**, **Check**, and **Why**. The
video's core method is: give the video model a style image plus
system prompting, and let the style image carry the look.

### Phase 1: Combine a style reference image with dedicated system prompting

**Do**
1. Supply a reference image as the visual style reference.
2. Combine it with "dedicated system prompting" (snippet wording)
   to guide video generation to reproduce the reference's visual
   aesthetic. The snippet ends mid-sentence ("reproduce the visual
   aes..."); the rest of the sentence was not retrieved, so no
   further claim is made about what exactly is reproduced.

**Check**
- No check, comparison, or example is stated in the retrieved
  evidence. The 2K upscaling claim in the title is unaccompanied by
  a resolution, a model, or a time in the retrieved evidence.

**Why**
Style as an image, not as adjectives: the reference image is the
specification. That is the whole stated idea in the retrieved
evidence, and it is also its limit in this audit.

### The human method, distilled
1. **Show the style, do not describe it.** A reference image plus
   system prompting, on a 6GB card, is the claim. Nothing else is
   evidenced.

**Depth status:** DEPTH-LIMITED (300-character scan snippet only;
full post text unretrievable, Arctic Shift 422; 5 comments
unretrievable; no LoRA name, steps, or parameters). A media
download would not help: this is a native Reddit clip, and the
tooling signal lives in the post text and comments that the APIs
did not return. No skill. Watchlist row added for the Style
Transfer LoRA name.

## 4. "A coral atoll that's rebuilt on every visit" (Awkward-Horror-9182)

Source: https://www.reddit.com/r/proceduralgeneration/comments/1ygofvo/ |
r/proceduralgeneration post 1ygofvo (score 52, 16 comments; comments
unretrievable, Arctic Shift 422; the author says "Links in the
comments," and those links were not retrieved) | native Reddit clip
(not frame-reviewed)

Tools used: WebGPU; Chrome or Edge on a computer (the stated
runtime); Claude (wrote the code; the author: "I can't write
graphics code," but is a Python developer who "used to create 3d
games for fun"); Abyssal Garden by Noniv (MIT licensed), forked as
the starting point. "No engine, no 3D models: one HTML file." No
framework, no performance figures, no code stated.

This audit reconstructs the workflow as stated. Every phase has
three parts: **Do**, **Check**, and **Why**. The video's core
method is: build everything at load, store nothing, and let the
GPU do the sculpting.

### Phase 1: Sculpt the seabed on the GPU at load, then dress it

**Do**
1. Sculpt the seabed on the GPU at load.
2. Dress it with "dense meadows of seagrass and soft corals, plus
   thousands of corals, sponges and fish" (author's list).
3. Store nothing: "Nothing is stored: every visit builds a new
   reef."

**Check**
- The reef must be swimmable "around and off the edge of." No
  frame rate, tri count, or load time is stated; do not report
  one.

**Why**
Building at load, every visit, trades storage for generation:
there is no reef asset to ship, version, or go stale. The cost
is load-time generation, which the author does not quantify.

### Phase 2: Light the water, animate the creatures, synthesize the sound

**Do**
1. Underwater light: "Snell's window overhead, caustics on the
   sand, and on Ultra the underside of the surface as a true mirror
   of the reef."
2. Dolphin splashes "worked out from where the body meets the
   water: threads peeling into drops, a crown of spray, foam
   turning to lace, rings, a bubble plume."
3. Creatures: "Sharks, mantas, humpbacks with calves, a marlin
   hunting a sardine ball, lanternfish in the deep."
4. "All sound synthesized live, no audio files."

**Check**
- No check or measurement is stated for any of these. The
  "Ultra" mirror is a quality tier, not a measured result, in the
  retrieved evidence.

**Why**
Light, splash, and sound are all computed, not sampled: the
same no-assets principle as Phase 1, extended to audio. The
splash is derived from the body/water intersection, so the
effect follows the creature instead of being pasted on it.

### The human method, distilled
1. **Direction and testing, not graphics code.** The author
   directed and tested; Claude wrote the code. Stated openly.
2. **Fork, then make it yours.** Abyssal Garden (MIT) is the
   starting point, named with its licence.
3. **Nothing stored, everything built.** One HTML file, no engine,
   no models, no audio files.

**Depth status:** PARTIAL (full post text, 1,127 characters, read
firsthand; 16 comments, including the author's links,
unretrievable, Arctic Shift 422; no code or figures inspected).
No skill: a feature list with no code, parameters, or steps is not
an executable workflow.

## 5. "Happy Holidays VFX" (Prestigious_Hunt6837)

Source: https://www.reddit.com/r/Houdini/comments/1ygevxx/ |
r/Houdini post 1ygevxx (score 20, 0 comments) | native Reddit clip
(not frame-reviewed)

Tools used: a Panasonic S1ii camera ("S1ii", author's spelling) for
the plate/test; openGate room capture for photogrammetry; Houdini
with "standard bullet for the rbd and vellum fluids"; Karma XPU
("KarmaXPU as always"). No Houdini version, no openGate version or
parameters, no sim settings stated.

This audit reconstructs the workflow as stated. Every phase has
three parts: **Do**, **Check**, and **Why**. The video's core
method is: capture the real room, then sim in it.

### Phase 1: Capture the room with openGate, for light, reflection, and collision

**Do**
1. Capture the room using "the wonderful openGate capabilities"
   for photogrammetry.
2. Use that capture to light and reflect the shot, and to provide
   collisions for the sim.

**Check**
- No capture count, resolution, or reconstruction check is
  stated. The capture's job is threefold in the post: light,
  reflect, collide. A capture that only looks right but has no
  collision geometry would fail the third job, but no such check
  is reported.

**Why**
One capture serving three jobs is the economy of the workflow:
the same real room is the lighting reference, the reflection
source, and the collider. Photogrammetry is the front door, not
an afterthought.

### Phase 2: Sim with Bullet RBD and Vellum, render in Karma XPU

**Do**
1. Run "standard bullet for the rbd and vellum fluids" (author's
   wording; "bullet" is the Bullet solver as named in the post).
2. Render in Karma XPU, "as always" (the author's habitual
   renderer).

**Check**
- No sim parameters, particle counts, or render times are stated.
  "Standard" is the author's word for the setup, not a measured
  claim in this audit.

**Why**
Standard solvers, habitual renderer: this is a weekend test
project ("fun weekend project to test out my S1ii and do some
simming"), so the workflow deliberately spends its novelty on
the capture, not on solver tuning.

### The human method, distilled
1. **Capture once, use three ways.** Light, reflection, collision.
2. **Standard sim, familiar render.** Novelty budget goes to the
   capture.

**Depth status:** PARTIAL (full post text, 273 characters, read
firsthand; 0 comments; no parameters, versions, or frame review).
No skill: a tool list with no steps or values. Watchlist row added
for openGate room capture.

## 6. "Vidu S3 real time video editing model" (r/comfyui)

Source: https://www.reddit.com/r/comfyui/comments/1yg6j2k/ | r/comfyui
post 1yg6j2k (score 99, 24 comments; full post text and comments
unretrievable, Arctic Shift 422) | native Reddit clip (not
frame-reviewed)

Tools used: Vidu S3 (GensPI), at
https://huggingface.co/GensPI/Vidu-S3/tree/main (link from the
snippet; not inspected, no live browser in this loop). Lucy 2.6
(Decart) is named only as the unavailable predecessor. No workflow,
no parameters, no demo by the poster in the retrieved evidence.

This audit reconstructs what the post actually is: a model
announcement, not a workflow. Every phase below is the post's own
framing, not a demonstrated process.

### Phase 1: Point at the model as a real-time alternative

**Do**
1. Share the HuggingFace link for Vidu S3, described in the
   snippet as "Real-time video interaction and editing."
2. Frame it against Lucy 2.6 being "no longer available following
   Decart's acquisition by Amazon," making Vidu S3 "an interesting
   alternative for real-time video interaction and editing."

**Check**
- No check is stated. "A few things worth..." begins in the
  snippet and is cut off at 300 characters; the rest was not
  retrieved, so no further claim is made.

**Why**
The post's value, as far as the retrieved evidence goes, is
awareness: a real-time video model exists at a named location,
at a moment when the previous option disappeared. Awareness is
not a workflow, and this audit does not present it as one.

### The human method, distilled
1. **Name the replacement, link the repo.** That is all the
   retrieved evidence supports.

**Depth status:** DEPTH-LIMITED (300-character scan snippet only;
full post text and 24 comments unretrievable, Arctic Shift 422;
the HuggingFace page was not inspected). A media download would
not help: the tooling signal is in the post text and comments.
No skill. Watchlist row added for Vidu S3.

## 7. "MiniMax H3 - 8GB VRAM" (r/comfyui)

Source: https://www.reddit.com/r/comfyui/comments/1yh3o22/ | r/comfyui
post 1yh3o22 (score 85, 17 comments; full post text and comments
unretrievable, Arctic Shift 422) | native Reddit clip (not
frame-reviewed)

Tools used: MiniMax H3; "turbo fusion 4 step lora + taomate"
(snippet wording, reproduced exactly; "taomate" lowercased as
written); two samplers, "1 Sampler is euler/beta" and "2 Sampler
is res_sde/beta" (snippet wording, with the snippet's escaped
underscore); RTX 5050; 319 seconds (render time as stated, for
what length/resolution is not stated in the snippet). The post
asks whether newer, faster models exist at the same quality on
8GB after a break from AI.

This audit reconstructs the workflow as stated in the snippet.
Every phase has three parts: **Do**, **Check**, and **Why**. The
video's core method is: a 4-step LoRA recipe that fits 8GB, with
two samplers compared side by side.

### Phase 1: Run the 4-step LoRA recipe on 8GB

**Do**
1. Use the turbo fusion 4-step LoRA plus taomate.
2. Run sampler 1 as euler/beta and sampler 2 as res_sde/beta.
3. Render on an RTX 5050 in 319 seconds (stated time; clip length
   and resolution are not stated in the retrieved evidence, so no
   seconds-per-second claim is made).

**Check**
- The comparison is the two samplers, side by side. No quality
  verdict between them is stated in the retrieved evidence, and
  the post's own question (are there faster models at the same
  quality?) is unanswered in the retrieved evidence.

**Why**
On 8GB, the recipe is the product: steps, LoRA, and sampler
choices are what make a model runnable at all. The author is
asking the thread whether the recipe has been superseded, which
is itself the check: a recipe's value is relative to what else
runs on the same card.

### The human method, distilled
1. **Name the card, the steps, and the time.** RTX 5050, 4 steps,
   319 seconds: the numbers are the audit, such as it is.
2. **Compare samplers, ask the thread.** The recipe is presented
   as a question, not a conclusion.

**Depth status:** DEPTH-LIMITED (235-character scan snippet;
whether that snippet is the whole selftext is unverified, because
the full-text re-fetch returned Arctic Shift 422; 17 comments
unretrievable; no workflow name, LoRA link, clip length, or
resolution). The snippet may be complete, but completeness is
not verified, so the audit is marked limited rather than
upgraded on a guess. No skill. The TaoMate name match with the
2026-11-12 Singularity V2 row is adjacent only (see Gap alerts
and Watchlist trending): that recipe was not used here.

## 8. "Seed Hunter v3.5 FULL GUIDE" (foxdit / Fox Fur Essence Films)

Source: https://www.youtube.com/watch?v=oD85kYLJ5LA | Fox Fur Essence
Films | 24:30, 7,077 views | No captions/transcript available
(`yt_summarize` transcript source: none, 0 segments); description
and 20 comments read firsthand; 720p media downloaded under the
pre-approved allowance (66 MB, no approval gate) and 12 frames
reviewed firsthand; no frame is described that was not read.
Linked from the r/comfyui post by foxdit (post 1ygz099, score 28,
20 comments; 20 retrieved). Workflow: Civitai model 2881362
(link in description and comments; not retrieved or inspected).
Discord download link likewise not retrieved.

Tools used: ComfyUI; MiniMax H3 (Seed Hunter v3.5 workflow);
Qwen 2.1 / Qwen 2.0 EDIT tabs visible in frames (Qwen image-edit
nodes; exact model names beyond the tab labels were not read);
KREA EDIT tab visible in one frame; KJ Image Compare nodes
("Image Compare KJ", "Finalization Compare Stage 1 / Stage 2" in
frames); voice-clone / dialogue-gen nodes (Gen Mode, Audio
Shifter, scheduler, vocal LoRA, in frames); DaVinci Resolve
timeline visible in the final frame (inference from the timeline
UI; the editor is not named in the frame text). Hardware stated
in the author's comment: 12 GB VRAM and 32 GB system RAM (the
comment is truncated at 800 characters in the fetch; the exact
wording after "32 GB sy..." was not retrieved). The author says
the video "took like 20 hours to make."

This audit reconstructs the workflow from the description's
timestamps, the comments, and the 12 frames. Every phase has
three parts: **Do**, **Check**, and **Why**. The video's core
method is: hunt seeds at low cost, extend only while quality
holds, and keep voice generation on a separate toggle from
regular generation.

### Phase 1: Set up and learn the workflow layout (00:38-02:24 in the description)

**Do**
1. Download the workflow from Civitai (model 2881362) or the
   author's Discord #announcements channel.
2. Load it in ComfyUI. Frame 0 shows the ComfyUI Settings panel
   with "Nodes 2.0" and "Modern Node Design (Nodes 2.0)" toggled
   on, and a generated character image in the preview. Frame 1
   shows the H3 Seed Hunter v3.5 graph with the H3 Prompt Editor
   open: subject definitions, camera, reference generation, and a
   detailed description field, plus a 03:37 timer visible in the
   corner (a generation timer in the UI, not a claimed render
   time for the whole workflow).
3. Read the workflow's own instructions: commenter hobbesx
   reports the author "had great instructions in the workflow
   over many versions for months," and that "very few people read
   them."

**Check**
- The prompt editor must show the subject, camera, and detailed
  description fields before generating (frame 1). A graph that
  opens without the Seed Hunter v3.5 header is the wrong
  workflow version.

**Why**
The workflow is an all-in-one graph with instructions inside it;
the guide video exists because, per the comments, users do not
read those instructions. The video is the quick-start the graph
already contains in text.

### Phase 2: Hunt seeds and upscale (02:24-08:02)

**Do**
1. Run the seed-hunting section: generate many seeds, keep the
   good ones. Frame 4 summarises the single-pass idea on screen:
   one starting image (circled in green) with later passes
   crossed out in red, captioned "Single Pass, in a nutshell,"
   with a green arrow looping back to the start.
2. Use the latent upscaler in the same workflow (title claim;
   no upscaler name or factor was read from the frames).
3. Compare takes with the Image Compare KJ nodes: frame 3 shows
   "Finalization: Compare Stage 1 / Stage 2" with the same
   character image on both sides and prompt text on the left
   ("lighting from the video are preserved," "it's the last
   second of source video" fragments visible).

**Check**
- Compare Stage 1 against Stage 2 before accepting a take: the
  shape, outfit, and lighting must be preserved from the source
  video. Frame 10 shows the same discipline as a 2x2 compare:
  reference frames (top) against generated frames (bottom) with
  the same character, outfit, and basket prop.
- A take that changes the character's identity or outfit between
  stages is rejected; the hunt continues. No numeric acceptance
  threshold is stated anywhere in the retrieved evidence.

**Why**
Seed hunting is cheap selection: generating many seeds and
keeping one costs less than fixing a bad take. Comparison is
the gate, and it is visual, not scored.

### Phase 3: Extend with seamless video continuation (08:02-14:14)

**Do**
1. Use the seamless continuation section to extend a video past
   its first pass.
2. In the foxfur workflow, set the output checkbox to "output
   overlap+new video only, or output both videos, stitched"
   (commenter Mysterious-String420, describing the checkbox).
   The continuation frames are "spoken for": the workflow
   outputs the overlap or stitches the previous video instead of
   cutting the overlapping frames out for a "true seamless
   continuation" (same commenter; the author did not dispute the
   description in the retrieved thread, and another commenter
   reports the 3.0 version was seamless in their use).
3. Expect degradation with repeated extension: the on-screen
   subtitle in frame 6 reads, "that's what I did with this
   seamless video test, and degradation begins to appear in the
   4th or 5th extension shot at the end." Treat that as the
   author's own stated limit.

**Check**
- Watch the 4th and 5th extension shots for degradation. The
  author's own test shows it beginning there; an extension
  chain that claims no degradation past five shots contradicts
  the author's own evidence, not just a reviewer's opinion.
- If a seamless cut is required without overlap, the workflow
  does not automate cutting the overlapping frames (commenter
  request, unanswered as automation in the retrieved thread);
  cutting is manual work outside the graph.

**Why**
Continuation is extension, not regeneration: each new shot is
built on the previous video, so errors compound. The 4th/5th
shot limit is the compounding made visible, and the overlap
checkbox is the author's chosen trade: keep the overlap, stitch
it, rather than pretend the join is frame-perfect.

### Phase 4: Generate dialogue with the voice-clone tool, on its own toggle (14:14-21:23)

**Do**
1. Toggle the voice-clone nodes ON to generate dialogue, then
   toggle them OFF to use the generated dialogue in regular
   generations. Author (foxdit) in comments: "The voice clone
   nodes are mutually exclusive to the regular genning nodes.
   They don't interact at all with anything unless you toggle
   them on to generate dialogue. Then you toggle it off when
   you want to use the dialogue you genned in your regular
   gens."
2. In the voice-cloning mode (frame 8): choose the voice actor
   audio source ("Use Custom Voice Reference" / "Load Audio
   (15-45 sec is sweet spot)"); write the line of dialogue and
   its tone/line delivery; add character details, subject's
   actions/scene context, and extra sound effects as optional
   fields; set the Audio Shifter (12/3 is default, visible in
   frame 8), the scheduler ("12-20 steps is sweet spot"), and
   the vocal LoRA; set dialogue length and speed-vs-quality.
3. Save the audio outputs with the "Saved Audio Output" / "Audio
   #1/#2/#3 Save" nodes (frame 8, right side), each showing
   0:00/0:08 durations in the frame.

**Check**
- The voice-clone nodes must be OFF during regular generation:
   if they are left on, they interact with nothing (per the
   author) and the dialogue step is silently skipped. The
   toggle, not an error message, is the check.
- Audio reference length: 15-45 seconds is the stated sweet
   spot; scheduler 12-20 steps is the stated sweet spot. Values
   outside those ranges are untested in the retrieved evidence,
   not proven wrong.

**Why**
Mutual exclusion by toggle keeps two graphs in one file: the
voice graph and the video graph share a workflow but never run
together. The toggle is the mode switch, and forgetting it is
the failure mode the author explains in the comments.

### Phase 5: Extras, V2V, and sparse-attention speedup (21:23-end), then edit

**Do**
1. Use the extras section: V2V (video-to-video), sparse
   attention speedup, and RefMods (title/description claims;
   no RefMod names or speedup figures were read from the
   frames).
2. For alternatives to the stitching section, commenter
   ShutUpYoureWrong_ points to
   github.com/NikoDemon80/ComfyUI-H3-Motion-Context and
   github.com/roycho87/geiru_context_suite (links as given in
   the comment; not inspected), and to the
   ComfyUI-Fantastic-MiniMaxH3-PromptBuilder node pack
   (github.com/Adudeguyman/ComfyUI-Fantastic-MiniMaxH3-PromptBuilder).
3. Edit the finished clips outside ComfyUI: frame 11 shows a
   multi-track timeline editor with the generated clips on the
   timeline and a "Subscribe" overlay on the preview (editor
   inferred as DaVinci Resolve from the timeline UI; not named
   in the frame).

**Check**
- The stitching section must be findable to be reusable:
   commenter Synchronauto "can't figure out where in the
   workflow the stitching happens, in order to isolate it and
   reuse the stitching part," and Aaron_rowe81 asks for "a tiny
   example with two video passes." No stitching-only workflow
   was shared in the retrieved comments. Reusability is the
   open defect, stated by users, not fixed in this guide.

**Why**
An all-in-one graph that cannot be taken apart cannot be
adopted in pieces. The guide's value is the full run; its
limit, stated by its own users, is that the parts do not come
out cleanly.

### The human method, distilled
1. **Hunt seeds, compare stages, keep one.** Selection before
   fixing.
2. **Extend only to the 4th/5th shot.** Degradation is the
   author's own limit, not a reviewer's guess.
3. **Voice on its own toggle.** Clone nodes on for dialogue,
   off for regular gens; the toggle is the mode.
4. **Sweet spots are stated, not derived.** Audio 15-45
   seconds, scheduler 12-20 steps, Audio Shifter 12/3 default.
5. **Read the instructions in the workflow.** The author wrote
   them for months; the video exists because few people read
   them, per a commenter who has watched the pattern.
6. **A graph nobody can take apart cannot be reused.** The
   stitching section's findability is the open defect.

**Depth status:** PARTIAL (description + 20 comments + 12 frames
from the downloaded 720p video read firsthand; no
captions/transcript, so no quoted narration is claimed; the
Civitai workflow JSON, the Discord download, and the linked
GitHub repos were not inspected; no node-level wiring beyond
what the frames show is claimed). No skill: the workflow JSON
was not inspected and there is no transcript, so a skill staged
from frames and timestamps alone would fail the
depth-calibration gate (another agent could not execute the
graph from it). The audit, the watchlist row, and the Civitai
link are recorded here for a follow-up that inspects the JSON.
This is a new workflow from the same author as the H3 Image
Pose Studio workflow (2026-11-12 watchlist row); it is a
distinct video workflow, not a variant of the image pose
workflow.

## Per-repo have-vs-need

Inventory baselines are the 2026-09-26/27 repo-research audits
cited in `references/*-pipeline-inventory.md`. A tool is HAVE
only with repo evidence from those inventories; "probably has
it" is NEED until verified. No repo tree was re-inspected this
run.

### Aegis (primary)

| Tool / stage | Found in | Status | Repo evidence | Recommendation |
|---|---|---|---|---|
| Houdini-to-WebGPU erosion + hierarchical river branching | Audit 1 | NEED | No WebGPU/erosion/river stage in trellis-pipe inventory | Watchlist: erosion-as-port pattern; no adoption step without code |
| Seed-driven single-data-source sync (audio + animation from same data) | Audit 2 | NEED | No music/animation-sync stage; foundry is mesh/texture/UE | Watchlist: sync principle only; music is out of foundry scope |
| MiniMax H3 image-style-to-video + 2K upscale | Audit 3 | NEED | No AI-video stage; intake is image/concept only | Watchlist: style-as-image idea; blocked on LoRA identity |
| GPU-sculpted procedural world at load, nothing stored | Audit 4 | NEED | No GPU-sculpt/load-time generation stage; LOD + bake stages exist for authored meshes | Watchlist: load-time generation pattern for procgen worlds |
| Room capture (openGate) for lighting/reflection/collisions | Audit 5 | NEED | Intake has image-to-3D (TRELLIS-2); no room-capture-for-lighting/collision stage | Backlog: test openGate capture as an intake front door; verify capture quality first |
| Real-time video interaction/editing model (Vidu S3) | Audit 6 | NEED | No real-time video stage | Skip: announcement only, no workflow; revisit if a workflow appears |
| MiniMax H3 4-step low-VRAM recipe (RTX 5050, 319 s) | Audit 7 | NEED | No H3 stage; fleet GPU runs exist but no 8GB recipe | Watchlist: low-VRAM pattern for fleet cost; blocked on workflow identity |
| Seed Hunter v3.5: seed hunt + compare + continuation + voice clone | Audit 8 | NEED | No ComfyUI/H3 workflow stage; QA gates exist for meshes, not video takes | Watchlist/backlog: seed-hunt + compare discipline as a review-flywheel pattern; cap extensions at 3-4 shots per the author's degradation limit |

### 2d3d

| Tool / stage | Found in | Status | Repo evidence | Recommendation |
|---|---|---|---|---|
| Houdini-to-WebGPU erosion + river branching | Audit 1 | NEED | No erosion/river stage; reference reconstruction (Depth Anything 3 + SAM 2) exists | Watchlist |
| Seed-driven sync from one data source | Audit 2 | PARTIAL | Pixelize + asset installer with manifest/provenance exist; no audio/animation sync from one seed | Watchlist: manifest-driven sync check is the transferable part |
| H3 style transfer + 2K upscale | Audit 3 | NEED | No video stage; AI image client exists with spend gate | Skip: blocked on LoRA identity |
| GPU-sculpted world at load | Audit 4 | NEED | Procedural texture/audio generators exist (seeded); no GPU sculpt stage | Watchlist: prototype only if a Godot/WebGPU terrain need appears |
| Room capture for lighting/reflection/collisions | Audit 5 | PARTIAL | Reference-driven reconstruction exists; room capture for lighting/collisions is not stated | Backlog: compare openGate capture against Depth Anything/SAM reconstruction on one room |
| Vidu S3 | Audit 6 | NEED | No video stage | Skip |
| MiniMax H3 4-step low-VRAM recipe | Audit 7 | NEED | No H3 stage | Watchlist |
| Seed Hunter v3.5 | Audit 8 | NEED | No ComfyUI/H3 stage; QA gates are for game assets, not video | Watchlist: compare/seed-hunt discipline only |

### Desktop City

| Tool / stage | Found in | Status | Repo evidence | Recommendation |
|---|---|---|---|---|
| River branching / erosion | Audit 1 | PARTIAL | Procedural authoring (`tools/procedural_art.py`, `city_*` families) exists; no river/erosion stage | Watchlist: river as a coast/water-probe variant, gated by PRD scope |
| Seed-driven music + band sync | Audit 2 | NEED | Procedural audio (`tools/make_audio.py`) exists; no band/animation sync | Skip: music performance is out of city-builder scope |
| H3 style transfer | Audit 3 | NEED | No video stage; AI inputs optional | Skip |
| GPU-sculpted reef at load | Audit 4 | PARTIAL | Procedural authoring + sprite render exist; no GPU-sculpt/load-time stage; skyline-fill P1 gap is NOT filled by this (a reef is not a skyline) | Watchlist: load-time sculpt pattern only |
| Room capture for lighting/collisions | Audit 5 | NEED | No photogrammetry stage; sprite contract/standards exist | Skip: fixed-view sprites do not need room capture |
| Vidu S3 | Audit 6 | NEED | No video stage | Skip |
| MiniMax H3 4-step recipe | Audit 7 | NEED | No H3 stage | Skip |
| Seed Hunter v3.5 | Audit 8 | NEED | No video stage | Skip: trailer tooling, not city pipeline |

### Solarempire

| Tool / stage | Found in | Status | Repo evidence | Recommendation |
|---|---|---|---|---|
| River branching / erosion | Audit 1 | NEED | Spacecraft pipeline (audit/prepare/segment/retopo); no terrain/river stage | Skip: no terrain scope |
| Seed-driven sync | Audit 2 | NEED | No music/animation sync stage | Skip |
| H3 style transfer | Audit 3 | NEED | No video stage; concept PNG is visual authority | Skip |
| GPU-sculpted reef | Audit 4 | NEED | No GPU-sculpt stage; deterministic topology via VDBs documented | Watchlist: VDB/topology pattern is the only overlap; reef itself is out of scope |
| Room capture | Audit 5 | NEED | No capture stage; Blender stages exist for meshes | Skip |
| Vidu S3 | Audit 6 | NEED | No video stage | Skip |
| MiniMax H3 4-step recipe | Audit 7 | NEED | No H3 stage; per-class export profiles exist, no perf-budget fill | Skip |
| Seed Hunter v3.5 | Audit 8 | NEED | No video stage; Godot import gate P1 gap is NOT filled (no import validation shown) | Skip |

## Watchlist trending

`bin/trend_watchlist.py` was run with the distinctive extracted
names, but its token-overlap matching falsely tagged dozens of
MiniMax H3 rows (SelfLift, SyncTile, character-swap LoRA, Chain
Director, and others) as reappearing. Those tags were reverted
from the watchlist file, which was restored from its pre-run
backup, and the script's snippet is NOT pasted here because it
is false. Manual, genuine-only trending follows:

- **AI video generation (Minimax H3, Seedance 2.0 Fast)** (first
  seen 2026-09-27, WATCH): genuine ecosystem reappearance.
  MiniMax H3 is used in audits 3, 7, and 8, in three distinct
  workflows, with no shared workflow JSON in the retrieved
  evidence. Annotated in the watchlist with the 2026-12-10 date
  and this qualification.
- **MiniMax H3 Singularity V2** (2026-11-12, WATCH): adjacent
  only. Audit 7's "turbo fusion 4 step lora + taomate" shares
  the TaoMate name, but the Singularity V2 recipe (int8/GGUF,
  SLA attention, 6GB) was not used. Annotated as adjacent only,
  not a genuine reappearance.
- **ComfyUI custom nodes wrapping intake stages** (2026-09-27):
  ecosystem signal only. Today's ComfyUI use is Seed Hunter and
  H3 workflows, not intake wrapping. Not annotated as a
  reappearance.
- **Karma XPU / Vellum rows** (2026-09-30, 2026-10-14, 2026-10-24):
  adjacent only. Audit 5 uses Karma XPU as its habitual renderer
  with Bullet RBD and Vellum fluids, but none of the specific
  rows' workflows (ocean creature-emergence, Vellum+COPs leaf
  loop, 2D-Pyro advection) is used. Not annotated.
- **H3 Image Pose Studio (foxdit)** (2026-11-12, WATCH): same
  author, different workflow. Seed Hunter v3.5 is a video
  workflow; Pose Studio is an image workflow. Not a
  reappearance; Seed Hunter gets its own new row.

New watchlist additions (append-only, 7 rows, 2026-12-10): Vidu
S3; openGate room capture; Seed Hunter v3.5; MiniMax H3 Style
Transfer LoRA; WebGPU GPU-sculpted procedural reef (Atoll);
rule-based seed-driven music + band sync; River Scars
hierarchical-branching rivers. No watchlist entries were
deleted.

## Gap recommendations

1. **Test openGate room capture as a 2d3d/Aegis intake front
   door (audit 5).** One capture serving lighting, reflection,
   and collision is the highest-leverage concrete pattern today.
   Next step: one phone/room capture, compared against the
   existing Depth Anything 3 + SAM 2 reconstruction on the same
   room, before any pipeline change. Blocked on openGate version
   and capture parameters, which were not stated.
2. **Adopt Seed Hunter's extension cap as a rule for any future
   H3 trailer work (audit 8).** Degradation begins at the 4th/5th
   extension shot, per the author's own test. Next step: cap
   continuation chains at 3 extensions and re-seed, and keep the
   Stage 1/Stage 2 compare as the gate. No adoption of the graph
   itself until the Civitai workflow JSON is inspected.
3. **Prototype GPU-sculpt-at-load for one terrain tile
   (audit 4).** Nothing stored, everything built at load, is the
   pattern worth testing against Desktop City's authored-sprite
   route and 2d3d's procedural generators. Next step: a single
   WebGPU/Godot prototype tile with a measured load time; no
   figure is claimed from today's post.
4. **Keep the 8GB H3 recipe on the watchlist, do not adopt it
   (audit 7).** The 319-second RTX 5050 claim cannot be
   reproduced from the retrieved evidence (no workflow, clip
   length, or resolution). Next step: nothing until the workflow
   or a fuller post appears; the TaoMate name match alone is not
   evidence.
5. **Borrow the single-data-source sync principle, not the band
   (audit 2).** Same seed/data driving sound and picture is the
   transferable idea for 2d3d's manifest-driven assets. Next
   step: a manifest check that a sprite set and its audio share
   one seed/data source. Music generation itself stays out of
   scope.

## Explicit non-goals

- "900 Free 3D Models in ComfyUI" (Pixaroma Ep46) and "Working as
  intended." (Unreal retarget): already deeply analyzed on
  2026-12-09 as audits 5 and 8; re-scans only, no re-audit, no
  new skill.
- "Infinite PCB Islands (TypeScript/Three.js)" (1yg37zr, score 25):
  title only, empty selftext, comments unretrievable; no workflow
  claimed from a title.
- "Husqvarna Husky 35 VR Chainsaw" (three duplicate posts across
  r/Substance3D and r/3Dmodeling, 1ygu3fm / 1ygu4rm / 1ygumkj):
  prop showcase with an ArtStation link (not inspected); no
  workflow, parameters, or Substance settings stated.
- "Re-gifting" (r/Houdini, 1yg9afc, score 136): joke post, no
  tooling signal; engagement alone does not make it an audit.
- YouTube channel videos (13 scanned): Realistic Clouds, Vines
  Generator, Candy Canes, Animated 3D Bar Chart, ChatGPT ComfyUI
  frontend, custom ComfyUI nodes, Sculpting a Superhero Bust,
  Animation for Complete Beginners, Unlimited-SVG, Impossible
  Operation, Art Deco Assets, Urbanify city generator, Kaizen
  personal video. Scanned only; no workflow claimed from a
  title, description snippet, or score. Clouds, Vines, and
  Unlimited-SVG already have skills from prior runs.
- No skill staged this run. No audit reached FULL depth, and the
  strongest PARTIAL audit (Seed Hunter) lacks a transcript and a
  workflow-JSON inspection; staging it would fail the
  depth-calibration gate. The report, the watchlist rows, and
  the Civitai link are the durable artifacts.

## skill_library artifacts

- No new, expanded, or variant skill staged (see above).
- Report published to `docs/scout-reports/have-vs-need-2026-12-10.md`
  in the staging tree, with the `docs/scout-reports/README.md`
  index updated. Watchlist mirror synced:
  `video-tooling-scout/references/tooling-watchlist.md`. Root
  README and `skills/README.md` unchanged (no skill count change).
- Push status: to be recorded after the push step in this run's
  bookkeeping (see `hidden_files/scout-2026-12-10/push*.log`).
