# Video tooling scout: have-vs-need, 2026-12-29

Run: daily video-tooling-scout, scheduled 08:18 EST, 2026-12-29. Depth-escalation
mode: `pre-approved`, max 2 media downloads per run (Ehsan 2026-09-27).
Window: last 2 days of posts. No live browser anywhere in this loop.
Report location note: this run's report lives in the goal workspace
(`hidden_files/scout-2026-12-29/`); the public copy is published to
skill_library `docs/scout-reports/`, per the skill's step 8. The task body's
`~/workspace/your_files/` path is stale under the goal workspace rules.

## Gap alerts

**None this run.** No extracted tool matches a P1/P2 row in
`references/p1-gaps.md` by keyword or by meaning. Adjacent items, stated so
they are not mistaken for gap fills:

- The captions recovered today (below) reveal the 3D Secrets gamepad course
  workflow: photo scan, then retopologize, then buttons, lighting,
  materials, rendering. Retopology is adjacent by meaning to the 2d3d
  production-conversion P1 gap, but this is a course description with no
  scanner, software, parameters, or topology targets, and it fills no gap.
- P2Design's rigging courses remain adjacent to the Aegis P1
  rigging/skinning/retarget gap; captions add only that Alive teaches
  character-animation fundamentals and Art of Effective Rigging teaches
  rigging characters. Training, not a pipeline stage.

## Videos scanned

- Reddit (`bin/scan_videos.py 2`): 0 video posts kept from 23 configured
  subreddits (min score 20), and coverage failed entirely: all 23 subs
  returned `HTTP Error 429: Too Many Requests` from Arctic Shift (worse
  than 2026-12-28, when 11 of 23 were rate-limited and 12 fetched). The
  scan was not retried, per the 429 hard-stop rule. This zero is NOT a
  verified quiet window; Reddit coverage for this run is absent, not empty.
- YouTube (`bin/scan_youtube.py 2`, 11 channels): first scan failed on
  every channel with SSL CERTIFICATE_VERIFY_FAILED (egress CA rotated
  again). Per the skill, the current CA from
  `/usr/local/share/ca-certificates/hatch-egress-ca.crt` was appended to
  the certifi bundle of the venv that runs yt-dlp
  (`~/workspace/skills/video-summarizer/.venv`), and the scan was run once
  more. The re-scan recovered: 1 video, 0 warnings. The YouTube source is
  NOT down.
- Total scanned: 1 video (0 Reddit + 1 YouTube). Deeply analyzed: 1, and it
  is a re-audit, not a new video: "Blender Channels to Watch in 2027"
  (`epls5EeFc8o`, uploaded 2026-12-28), first audited DEPTH-LIMITED on
  2026-12-28. Its captions and comments, both blocked yesterday, were
  obtainable today, so the audit is upgraded below. No genuinely new
  video surfaced in the window from the sources that answered.

## Deeply analyzed videos

## 1. "Blender Channels to Watch in 2027" (Ryan King Art), captions-recovered re-audit

Source: https://www.youtube.com/watch?v=epls5EeFc8o | 685 s (11:25) |
YouTube channel scan (RyanKingArt), uploaded 2026-12-28, 14,935 views at
scan, 14,976 views / 451 likes / 68 comments at metadata fetch. Evidence
read firsthand today: full ASR captions (346 segments, summarizer status
`complete`, transcript source `captions`, track `en/asr`), description,
and all 68 comments (raw info JSON saved in the run dir). Yesterday this
audit was DEPTH-LIMITED (captions HTTP 429, comments HTTP 403, download
bot-blocked); all three blocks are gone for captions and comments today.
ASR name spellings are unreliable ("Issac", "Pk Picko", "Nature
Prophet"); description handles are the authority for names.

Tools used: none demonstrated. This is a recommendations video, not a
making workflow. What captions add over yesterday's description-only
audit is the rationale per pick, the learning method, and course
curriculum shapes, quoted or paraphrased with timestamps below.

This audit reconstructs the exact workflow shown in the video, step by
step, so another agent can follow the same process. Every phase has three
parts: **Do** (the action), **Check** (how the human verifies it), and
**Why** (the principle). The video's core method is: pick one channel per
learning category, learn fundamentals with feedback and consistent
practice, then buy depth only from courses the recommender has personally
reviewed.

### Phase 1: Frame the list and teach learning fundamentals first (0:00 to 1:14)

**Do**
1. State the format: "I decided to pick one YouTuber for each category of
   what kind of topic you want to learn in Blender" (0:12 to 0:17), e.g.
   modeling, game art, sculpting, motion graphics.
2. Before any pick, point to last year's video for "learning
   fundamentals": "getting regular feedback, practicing consistently,
   avoiding distractions, learning the art fundamentals, and other art
   hobbies" (0:45 to 0:58).
3. Invite additions in the comments for channels not mentioned (1:05 to
   1:13).

**Check**
- Comment thread confirms the invitation worked as a routing device:
  viewers added Artisans of Vaul for 3D print (@TomasTiden; creator:
  "I will check it out") and Hendy August alongside Polygon Runway and
  Max Hay (@Unknown3DBlender). Both verified firsthand in raw comments.

**Why**
- Stated: "having good training material is very important to learning
  Blender and to learning any art, but there's also lots of learning
  skills and learning techniques which can really improve your learning"
  (0:33 to 0:44). Material quality and learning technique are separate
  levers; he teaches the second before listing the first.

### Phase 2: One channel per category, with the reason (1:14 to 7:20)

**Do**
1. Sculpting, @ishaqsculpt: the pick is evidence-based, not taste. He
   watched a tutorial, joined the community, got one-on-one feedback,
   practiced "consistently at least one hour a day", watched the course
   videos, and "in just a couple of months, my sculpts massively
   improved" (1:36 to 1:50). Free one-month sculpting challenge on Skool;
   paid DaVinci School for advanced learning and character anatomy.
2. Stylized art, @lana.easteregg: beginner-friendly cute scenes and
   stylized artworks. Game art, @grabbitt (Grant Abbitt): character
   modeling, texture painting, baking, game props. Nature/VFX/Geo-Nodes,
   @KenanProffitt: nature and environment tutorials plus geometry-nodes
   and VFX tutorials. Beginner, @blenderguru: breaks down the basics,
   famous donut series. 3D general, @PIXXO3D: covers almost everything.
   Arch-viz, @SFE-Viz: interior rendering, furniture modeling. Hard
   surface, @JoshGambrell (Blender Bros): sci-fi modeling, robots.
   Motion graphics, @TheDucky3D: "mainly uses geometry nodes to create
   his motion graphics", so also a geometry-nodes source. Geometry
   nodes, @mtranimation: node setups and animations. Simulations,
   @BlenderMadeEasy. General animation, @CBaileyFilm. Character
   animation, @PierrickPicaut_P2DESIGN: character animation and rigging.
   Video editing, @BlenderFrenzy: mask editor, compositor, video editor.
   Materials/rendering/realism, @christopher3d475: render and material
   settings, new Blender features and nodes. Product viz, @DerekElliott.
   Low poly, @polygonrunway: beginner-friendly low-poly scenes. Envi-
   ronments, @maxhayart: process/breakdown videos, explicitly "better
   for intermediate users because not all of his videos are step by
   step" (7:03 to 7:10).
3. Cross-check against this scout's `youtube.yaml` (11 channels),
   unchanged from yesterday: JoshGambrell, Ducky3D, and MaxHayArt are
   already watched; the other 15 are not. The 8 pipeline-relevant
   proposals stand, now with stated rationale: @KenanProffitt
   (nature/geo-nodes/VFX), @grabbitt (game art incl. baking),
   @mtranimation (geometry nodes), @polygonrunway (low poly),
   @christopher3d475 (materials/realism/new nodes), @ishaqsculpt
   (sculpting with feedback loop), @lana.easteregg (stylized),
   @PierrickPicaut_P2DESIGN (character animation/rigging). Handles as
   printed in the description; none verified to resolve; new channels
   are proposed to Ehsan, never added silently.

**Check**
- Three already-watched matches verified against `youtube.yaml`
  firsthand (yesterday, unchanged). Pick rationales verified against
  today's captions. One counterpoint in comments, not endorsed by the
  creator: @BenskeeyBrad calls Blender Guru "the biggest trap for
  beginners" and a funnel to expensive courses; creator replied only
  "thanks for sharing your viewpoint". Recorded as a dissenting view on
  the beginner pick, not as a finding.

**Why**
- One pick per category makes the list a routing table (where to learn
  X), and each pick carries its evidence or its audience level (Max Hay
  intermediate, Lana beginner-friendly), so the viewer self-routes
  instead of ranking channels against each other. Inference, labeled,
  from the stated format and per-pick framing.

### Phase 3: Paid learning, only what he has reviewed (7:20 to 11:08)

**Do**
1. State the gate before the list: "paid courses are often more
   in-depth, more detailed, and higher quality... I only recommend
   quality content on this channel that I've reviewed myself" (7:20 to
   7:33), despite sponsorship and affiliate offers; affiliate links
   disclosed in the description. Repeated in comments: "I only
   recommend paid content to my audience that I've reviewed myself for
   quality" (verified in raw comments).
2. DaVinci School for Sculptors (Ishaq): breaks down character anatomy
   "so it's easy to remember all the forms and he doesn't overwhelm you
   with all the technical or medical anatomy names" (7:50 to 7:59).
3. CG Cookie Animation Bootcamp (Wayne Dixon, professional animator):
   animation fundamentals, squash and stretch, timing and spacing,
   pre-rigged characters, follow-along exercises. Plus CG Cookie
   sculpting/modeling beginner courses and CORE (Blender 5.2 LTS core
   path per URL, from yesterday's description read).
4. CG Boost Launch Pad 2 (Zach Reinhardt): Blender basics end to end
   (interface, modeling, materials, basic texturing, lighting,
   compositing), builds a low-poly pickup truck, "learn some basic
   rigging and animation", desert environment. Other CG Boost courses
   listed: Robotic Planet, Urban Environments, Cubic Worlds, Master
   Sculpting, Master 3D Environments.
5. 3D Secrets 90s gamepad course, the one extractable workflow shape in
   the video: "the course starts out by showing you how to photo scan
   the gamepad. Then the course covers how to re-topologize the
   gamepad... if you want to learn proper re-topology. And then it also
   covers modeling all the different buttons, doing the lighting and
   materials and rendering" (10:22 to 10:40). 3D Secrets also covers
   sci-fi and hard-surface modeling. No scanner, software, parameters,
   or price stated; none invented.
6. P2Design Alive (character-animation fundamentals) and Art of
   Effective Rigging (rigging characters). No price or technique.

**Check**
- Curriculum claims are the creator's spoken descriptions, verified
  against captions; no course was opened, so no curriculum is verified
  beyond his statement. His review gate is stated twice (video and
  comments), which is the check he offers his audience.

**Why**
- Stated: paid depth is worth buying only when the recommender has
  personally reviewed it; the affiliate relationship is disclosed up
  front so the gate, not the commission, is the stated reason. This is
  the same shape as an acceptance spec: a named reviewer, a stated bar,
  disclosure of interest. Inference, labeled, on the parallel.

### Phase 4: Close and reopen the list (11:08 to 11:25)

**Do**
1. Invite further course/tutorial/channel mentions in the comments and
   close ("happy New Year", 11:22).

**Check**
- 68 comments mined today; beyond the gems above, the thread is thanks,
  shout-outs from featured creators (@ishaqsculpt, @KenanProffitt,
  @PierrickPicaut_P2DESIGN, @BlenderMadeEasy all replied), AI-and-art
  discussion (creator, repeatedly: "I make art because I enjoy it"),
  and one procedural-texture question answered with a pointer to his own
  "procedural shading for beginners" tutorial (@darwdoog647 thread).
  No parameters, corrections, or tool mentions beyond those recorded.

**Why**
- The list stays open by design: comment additions feed next year's
  edition, the same maintained-directory shape as this scout's channel
  list. Inference, labeled.

### The human method, distilled

1. One source per category, each with its evidence or audience level;
   a routing table, not a ranking.
2. Learning technique before training material: regular feedback,
   consistent practice (his instance: at least one hour a day, one-on-one
   feedback, a couple of months to a large improvement), avoid
   distractions, art fundamentals.
3. Paid recommendations only from personal review, with the affiliate
   interest disclosed before the list: "I only recommend quality
   content on this channel that I've reviewed myself."
4. Teach anatomy by memorable forms, not technical names (DaVinci
   School rationale he endorses).
5. Keep the directory open: invite additions, refresh on a cadence.

**Depth status:** FULL for spoken content (captions recovered, 346 ASR
segments; description and 68 comments read firsthand). No frames were
reviewed and no media download was attempted today, because captions
answered the questions yesterday's DEPTH-LIMITED audit left open
(rationale per pick, curriculum shapes); frames would add only on-screen
visuals of a talking-head list video. Still no making workflow is
demonstrated, so this remains a directory audit, not a technique audit.

## Tooling extracted

| Tool / stage | Found in | Evidence |
|---|---|---|
| 18 per-category Blender channel recommendations, now with rationale | Channels video, 1:14-7:20 | Captions + description read firsthand |
| Proposed scout channels: KenanProffitt, grabbitt, mtranimation, polygonrunway, christopher3d475, ishaqsculpt, lana.easteregg, PierrickPicaut_P2DESIGN | Channels video vs `youtube.yaml` | Cross-checked firsthand; 3 of 18 already watched |
| 3D Secrets 90s gamepad course: photo scan, retopologize, buttons, lighting/materials/render | Channels video, 10:22-10:40 | Captions quoted above; new today |
| P2Design Alive + Art of Effective Rigging (curriculum shape only) | Channels video, 10:48-11:08 | Captions; no price/technique |
| CG Cookie Animation Bootcamp (Wayne Dixon; squash/stretch, timing/spacing, pre-rigged exercises) | Channels video, 8:12-8:35 | Captions |
| CG Boost Launch Pad 2 (basics end to end, low-poly truck, basic rigging/animation, desert environment) | Channels video, 8:50-9:28 | Captions |
| DaVinci School anatomy-by-forms teaching method | Channels video, 7:44-8:06 | Captions quoted above |
| Artisans of Vaul (3D print site suggestion) | Comments, @TomasTiden | Raw comments; creator will check it out; unverified |
| Hendy August (channel suggestion) | Comments, @Unknown3DBlender | Raw comments; mention only |

No parameters, costs, or benchmarks were extractable beyond the above.
None are invented.

## Per-repo have-vs-need

### Aegis (primary)

| Tool/stage | Found in (video) | Status | Repo evidence | Recommendation |
|---|---|---|---|---|
| Proposed scout channels (geo-nodes/VFX/game-art/low-poly) | Channels video | NEED | `youtube.yaml` has 11 channels; none of the 8 proposed is among them | Propose to Ehsan, verify handles resolve, add only on his word. KenanProffitt and mtranimation highest-leverage for procgen/worlds coverage |
| 3D Secrets photo-scan + retopology course | Channels video | NEED | Inventory: TRELLIS-2 image-to-3D foundry, weld/QA/LOD/UV/bake; no photo-scan intake, no hand retopology stage | Watchlist (new row today). Training shape only; revisit if photo-scan intake is ever staffed |
| P2Design rigging courses | Channels video | NEED | Inventory: no rigging/skinning/retarget stage in foundry | Watchlist, unchanged. Training, not a stage |

### 2d3d

| Tool/stage | Found in (video) | Status | Repo evidence | Recommendation |
|---|---|---|---|---|
| Proposed scout channels | Channels video | NEED | Same `youtube.yaml` gap | Same proposal; grabbitt (game art, baking) and polygonrunway (low poly) closest to 2d3d's stylized direction |
| 3D Secrets photo-scan + retopology course | Channels video | PARTIAL | Inventory: Depth Anything 3 + SAM 2 reconstruction, plate extraction; production-conversion stage (retopo/UV/rig/LOD) verified absent | Watchlist. Photo-scan intake has a partial analogue in recon; retopology training does not substitute for the missing conversion stage |
| P2Design rigging courses | Channels video | NEED | Inventory: production-conversion stage verified absent | Watchlist, unchanged |

### Desktop City

| Tool/stage | Found in (video) | Status | Repo evidence | Recommendation |
|---|---|---|---|---|
| Proposed scout channels | Channels video | NEED | Same `youtube.yaml` gap | Watchlist only; polygonrunway (low poly) only adjacent pick |
| 3D Secrets photo-scan + retopology course | Channels video | NEED | Inventory: headless Blender sprite render, procedural building families; no photo-scan or retopology by design for fixed-view sprites | Skip |
| P2Design rigging courses | Channels video | NEED | Inventory: no rigging by design | Skip, unchanged |

### Solarempire

| Tool/stage | Found in (video) | Status | Repo evidence | Recommendation |
|---|---|---|---|---|
| Proposed scout channels | Channels video | NEED | Same `youtube.yaml` gap | Same proposal; christopher3d475 (materials/realism) closest fit |
| 3D Secrets photo-scan + retopology course | Channels video | PARTIAL | Inventory: Meshy GLB + concept PNG in; audit/prepare/segment/retopo/rig/uv/bake/lods stages exist | Watchlist. Retopo stage already HAVE; photo-scan is an alternate intake the pipeline does not use |
| P2Design rigging courses | Channels video | PARTIAL | Inventory: rig stage present (`stages/rig.py`) | Watchlist, unchanged |

## Watchlist trending

Script output, verbatim:

No extracted tools reappeared on the watchlist this run.

Manual check, both halves: `bin/trend_watchlist.py` reads only the
actionable table in `tooling-watchlist.md`. Grepping the watch-index
files by hand, the genuine matches are in W9
(`tooling-watchlist-watch-index-w9-2026-12-24.md`): the Ryan King 2027
channel-recommendations row and the P2Design rigging-courses row. Both
are the same video re-audited after captions recovered, which the
watchlist rules explicitly exclude from seen-again annotation ("Do not
record... re-scans of the same post"), so neither row was annotated as
trending; instead their D9 detail entries were updated with today's
captions/comments evidence. Genuine trending reappearances this run: 0.

New watchlist additions: 1.
- `3D Secrets 90s gamepad photo-scan + retopology course` (D9, WATCH),
  with a detail entry in `tooling-watchlist-detail-2026-12-24.md`.
  Header counts updated: 504 rows total, 472 WATCH, D9/W9 at 11.

## Gap recommendations

Nothing found this run moves a P1/P2 gap, so no new gap recommendation
is made. Standing next steps, in order:

1. Ehsan's call on the 8 proposed scout channels (KenanProffitt,
   grabbitt, mtranimation, polygonrunway, christopher3d475,
   ishaqsculpt, lana.easteregg, PierrickPicaut_P2DESIGN), now with
   stated rationale for each. Handles must be verified to resolve
   before any is added to `youtube.yaml`; none was added today.
2. Reddit coverage is now fully rate-limited (23 of 23 subs HTTP 429,
   up from 11 of 23 yesterday). If Arctic Shift stays at 429, the
   Reddit half of the scout is blind until it recovers or a fallback
   source is approved; the YouTube half is healthy after today's CA
   refresh. No fallback was attempted today beyond the configured
   sources, and the 429 was not retried.

## Explicit non-goals

- Artisans of Vaul and Hendy August: comment mentions only, unverified,
  off the configured pipeline. Recorded in the audit, not watchlisted,
  not proposed as scout channels.
- Affiliate course links beyond the shapes above (Ishaq Skool pricing,
  CG Boost catalog beyond Launch Pad 2, CG Cookie catalog): distribution,
  no price or technique extractable. Skipped.
- AI-and-art comment discussion: creator's stated position recorded
  ("I make art because I enjoy it"); no tooling content. Skipped.
- Blender Guru dissent (@BenskeeyBrad): one commenter's view, creator
  did not endorse. Recorded as counterpoint, not a finding.

## Depth-escalation usage

Mode `pre-approved`, allowance 2. Attempted: 0. Succeeded: 0. Skipped:
0. Captions were obtained first for the only video in the window, so no
download was needed; the allowance was not used. No approval gate was
hit anywhere in the run. The Reddit 429 and the initial YouTube SSL
failure were handled per the skill (no retry on 429; one CA-refresh
re-scan for YouTube, which recovered).

## skill_library artifacts

No new or expanded skill this run: the sole audit is a directory video
with no extractable making workflow, even at FULL spoken depth, and
yesterday's identical conclusion stands (such audits stay in the daily
report only, never padded into `skills/`). The full report is published
to `docs/scout-reports/have-vs-need-2026-12-29.md` (index updated), and
the new watchlist row plus the two updated detail entries are synced to
the repo mirror.
