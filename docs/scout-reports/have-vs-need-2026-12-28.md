# Video tooling scout: have-vs-need, 2026-12-28

Run: daily video-tooling-scout, scheduled 08:18 EST, 2026-12-28. Depth-escalation
mode: `pre-approved`, max 2 media downloads per run (Ehsan 2026-09-27).
Window: last 2 days of posts. No live browser anywhere in this loop.
Report location note: this run's report lives in the goal workspace
(`hidden_files/scout-2026-12-28/`); the public copy is published to
skill_library `docs/scout-reports/`, per the skill's step 8.

## Gap alerts

**None this run.** No extracted tool matches a P1/P2 row in
`references/p1-gaps.md` by keyword or by meaning. Adjacent items, stated so
they are not mistaken for gap fills:

- The new video's paid-learning chapter lists P2Design's "Art Of Effective
  Rigging 2" and "Advanced Rigify Course" (affiliate links in the
  description, read firsthand). Rigging training is adjacent to the Aegis
  P1 rigging/skinning/retarget gap and the 2d3d production-conversion gap,
  but a course listing is not a pipeline stage, no curriculum, price, or
  technique was extractable, and it fills neither gap.
- Part 5's "Lower Poly Count" chapter remains adjacent to the Aegis
  per-asset performance-budget and mesh-compression gaps and to 2d3d's
  production-conversion gap, still with no method, target count, or budget
  figure extractable (captions HTTP 429 for the third consecutive day).

## Videos scanned

- Reddit (`bin/scan_videos.py 2`): 0 video posts kept from 23 configured
  subreddits (min score 20), but coverage was partial: 11 subs returned
  `HTTP Error 429: Too Many Requests` (unity, unrealengine, godot, threejs,
  GraphicsProgramming, blender, houdini, substance3d, photogrammetry,
  gameassets, topology). The other 12 subs fetched successfully and
  returned no video posts at or above the score floor in the 2-day window.
  This zero is NOT a verified quiet window; the engine and DCC subs that
  usually carry tooling posts were exactly the ones rate-limited.
- YouTube (`bin/scan_youtube.py 2`, 11 channels): first scan failed on
  every channel with SSL CERTIFICATE_VERIFY_FAILED (the Hatch egress CA
  had rotated again). Per the skill, the current CA from
  `/usr/local/share/ca-certificates/hatch-egress-ca.crt` was appended to
  the certifi bundles of both summarizer venvs
  (`~/workspace/skills/video-summarizer/.venv` and
  `~/workspace/custom-skills/local-video-summarizer/.venv`), and the scan
  was run once more. The re-scan recovered: 2 videos, 0 warnings. The
  YouTube source is NOT down.
- Total scanned: 2 videos (0 Reddit + 2 YouTube). Deeply analyzed: 2.
  One is new today ("Blender Channels to Watch in 2027", `epls5EeFc8o`);
  the other is the Part 5 captions recheck owed from 2026-12-26/27
  (`I7jiFf180Q4`, uploaded 2026-12-26, still inside the 2-day window).
  Both are DEPTH-LIMITED (below). Part 4 (`U33LtiCdm24`, uploaded
  2026-12-25) fell out of the window and was not rechecked.

## Deeply analyzed videos

### 1. "Blender Channels to Watch in 2027" (Ryan King Art)

Source: https://www.youtube.com/watch?v=epls5EeFc8o | 685 s (11:25) |
YouTube channel scan (RyanKingArt), uploaded 2026-12-28, 647 views at
scan time, 818 views / 124 likes / 23 comments at metadata fetch.
Description, chapters, and subtitle listing read firsthand via yt-dlp
info JSON (raw JSON saved in the run dir). Comments could not be mined:
the comment API returned HTTP 403 Forbidden on the first page and was not
retried, so no comment gems are claimed for this video.

Tools used: none demonstrated. This is a recommendations video, not a
workflow. What the evidence supports is the chapter structure and the
description's lists, quoted below. No spoken content is claimed.

### Phase 1: Intro (0:00 to 1:14)

**Do**
1. Frame the video as the 2027 edition of a channel-recommendations list.
   The description links last year's art-advice video
   (https://youtu.be/SkRdc0ShV_U) and a "YouTuber Shout-Outs Playlist"
   (https://www.youtube.com/playlist?list=PLsGl9GczcgBuNS1OCjeoKVmj_q2sOZP5s).

**Check**
- Not observable without captions or frames. No check is claimed.

**Why**
- Inference, labeled: an annual list with a persistent shout-outs playlist
  turns one-off recommendations into a maintained directory.

### Phase 2: YouTube Channels (1:14 to 7:20)

**Do**
1. Recommend 18 channels, one per category, exactly as listed in the
   description (read firsthand): Sculpting @ishaqsculpt; Stylized Art
   @lana.easteregg; Game Art @grabbitt; Nature/VFX/Geo-Nodes
   @KenanProffitt; Beginner Tutorials @blenderguru; 3D General @PIXXO3D;
   Architectural Visualization @SFE-Viz; Hard Surface @JoshGambrell;
   Motion Graphics @TheDucky3D; Geometry Nodes @mtranimation;
   Simulations @BlenderMadeEasy; General Animation @CBaileyFilm;
   Character Animation @PierrickPicaut_P2DESIGN; Video Editing
   @BlenderFrenzy; Rendering/Materials/Realism @christopher3d475;
   Product Visualization @DerekElliott; Low Poly @polygonrunway;
   Environments @maxhayart.
2. Cross-check against this scout's configured channel list
   (`youtube.yaml`, 11 channels): three recommendations are already
   watched (JoshGambrell, Ducky3D as @TheDucky3D, MaxHayArt as
   @maxhayart). The other 15 are not in the scout's list. Per the skill,
   new channels are proposed to Ehsan, never added silently. The
   pipeline-relevant proposals, in relevance order: @KenanProffitt
   (Nature/VFX/Geo-Nodes), @grabbitt (Game Art), @mtranimation
   (Geometry Nodes), @polygonrunway (Low Poly), @christopher3d475
   (Rendering/Materials/Realism), @ishaqsculpt (Sculpting),
   @lana.easteregg (Stylized Art), @PierrickPicaut_P2DESIGN (Character
   Animation). Handles are as printed in the description; none was
   verified to resolve, and verification is required before adding.

**Check**
- The three already-watched matches were verified against `youtube.yaml`
  firsthand. No other check is observable.

**Why**
- Inference, labeled: one channel per category keeps the list a routing
  table (where to learn X) rather than a ranking.

### Phase 3: Paid Learning (7:20 to 11:08)

**Do**
1. List paid courses with affiliate links (disclosed in the description:
   "The links below are affiliate links, I will earn a commission from
   affiliate sales"), exactly as printed: Ishaq Sculpt (Davinci Skool,
   "I Month Sculpting Challenge" Skool, plus two free videos "How I
   Improved my Sculpting" and "How I Learned Character Anatomy");
   CG Cookie (All Courses, Animation Bootcamp, Modeller's Journey, and
   "CORE", whose URL names a Blender 5.2 LTS core path); CG Boost (All
   Courses, Urban Environments, Launchpad 2, Robotic Planet, Cubic
   Worlds, Master Sculpting, 3D Environments); 3D Secrets (Gamepad
   Course, All Courses); P2Design (Alive Animation Course, All Courses,
   Art Of Effective Rigging 2, Advanced Rigify Course). No prices are
   stated in the description, so none are claimed.

**Check**
- Not observable without captions or frames. No check is claimed.

**Why**
- Inference, labeled: free channels first, paid depth second, with the
  affiliate relationship disclosed up front.

### Phase 4: Closing (11:08 to 11:25)

**Do**
1. Close the list. Content not in the available evidence.

**Check**
- Not observable. No check is claimed.

**Why**
- Nothing extractable.

### The human method, distilled

1. Nothing about a making workflow can be distilled; this is a directory
   video. The one transferable habit, at description level: maintain a
   per-category routing table of sources and refresh it on a cadence,
   which is the same shape as this scout's own channel list. Inference,
   labeled.

**Depth status:** DEPTH-LIMITED. No transcript was obtainable: the
summarizer returned `metadata_only` (transcript source `none`, 0
segments, oEmbed-level metadata), auto-captions are listed (`en`,
`en-orig` among others) but the yt-dlp subtitle fetch returned HTTP 429
Too Many Requests and was not retried, and the comment API returned
HTTP 403. Depth escalation was enabled (`pre-approved`, max 2) and used:
this video was attempt 1 of 2, high quality. The download failed before
any media transferred (yt-dlp bot check demanding cookies); no approval
gate was hit and it was not retried. What a successful download would
add: local transcription plus frame review, i.e. the creator's stated
reasons for each channel pick and any course prices or curriculum
claims. For a directory video the description already carries the
actionable content (the 18 handles and course names), so the loss is
rationale, not inventory.

### 2. "Part 5: Sculpting a Stylized Female Head in Blender (Tutorial)" (Ryan King Art), recheck

Source: https://www.youtube.com/watch?v=I7jiFf180Q4 | 1966 s (32:46) |
uploaded 2026-12-26, 3,360 views at scan, 3,420 views / 43 likes /
7 comments at metadata fetch. Metadata, chapters, and description
re-read firsthand via yt-dlp info JSON (raw JSON saved in the run dir);
comments mined first page (7 comments, raw info JSON saved): no new
technique gems. The SSS-radius color-node gem from 2026-12-27
(@DubsonDubious at 16:25, creator-confirmed) is still the only
technique comment; the two comments not seen yesterday are a 3D-print
preparation suggestion (@TomasTiden) and a tutorial-series question
(@blade8424), neither a technique.

Tools used: Blender (per series context from Parts 1 to 3 audited
2026-12-24); Poly Haven HDRI `rostock_laage_airport` (link in
description, unchanged); BlenderGrid render farm (affiliate segment
only). Chapter structure unchanged (Intro 0:00, BlenderGrid 0:21, Lower
Poly Count 1:03, Lighting 3:40, Base Materials 6:43, Skin Painting
9:53, Skin Material 15:07, Eye Modeling 16:51, Eye Materials 19:23,
Rendering 25:17, Color Variation 27:42, Closing 32:15). The phased
audit from 2026-12-26 and the SSS addendum from 2026-12-27 stand; no
new phase detail was extractable today, so none is restated as new.

### The human method, distilled

1. Unchanged from 2026-12-27: finish order is poly reduction, lighting,
   materials, skin, eyes, render, color variation; and when a shader
   input takes a color, feed it from a node editable in one place
   rather than hand-tuning raw values (SSS radius instance).

**Depth status:** DEPTH-LIMITED, unchanged, third consecutive day. No
transcript was obtainable: summarizer `metadata_only`, auto-captions
listed but subtitle fetch HTTP 429 and not retried. Depth escalation
was enabled (`pre-approved`, max 2) and used: this video was attempt 2
of 2, high quality. The download failed before any media transferred
(yt-dlp bot check demanding cookies, same as 2026-12-27); no approval
gate was hit and it was not retried. What a successful download would
add: local transcription plus frame review, supporting a FULL audit
with the exact poly-reduction method and counts, HDRI settings,
skin/eye node setups including SSS color values, and render settings.
Recovery by waiting is not established: the subtitle endpoint has now
returned 429 on 2026-12-26, 2026-12-27, and 2026-12-28 for this series.
Part 5 leaves the 2-day window after today, so the standing recheck
ends unless Ehsan wants it carried explicitly.

## Tooling extracted

| Tool / stage | Found in | Evidence |
|---|---|---|
| 18 per-category Blender channel recommendations (handles above) | Channels video, ch. 1:14-7:20 | Description list read firsthand in info JSON |
| Proposed scout channels: KenanProffitt, grabbitt, mtranimation, polygonrunway, christopher3d475, ishaqsculpt, lana.easteregg, PierrickPicaut_P2DESIGN | Channels video description vs `youtube.yaml` | Cross-checked firsthand; 3 of 18 already watched |
| P2Design rigging courses (Art Of Effective Rigging 2, Advanced Rigify) | Channels video, ch. 7:20-11:08 | Affiliate links in description, read firsthand; no price/curriculum |
| CG Cookie CORE (Blender 5.2 LTS core path, per URL) | Channels video description | Link read firsthand |
| Stylized head finish stage (Part 5, unchanged) | Part 5 chapters | Re-read firsthand; no new detail |

No parameters, costs, benchmarks, or quoted principles were extractable
beyond the lists above. None are invented.

## Per-repo have-vs-need

### Aegis (primary)

| Tool/stage | Found in (video) | Status | Repo evidence | Recommendation |
|---|---|---|---|---|
| Proposed scout channels (geo-nodes/VFX/game-art/low-poly) | Channels video | NEED | `youtube.yaml` has 11 channels; none of the 8 proposed is among them | Propose to Ehsan, verify handles resolve, add only on his word. KenanProffitt and mtranimation are the highest-leverage for procgen/worlds coverage |
| P2Design rigging courses | Channels video | NEED | Inventory: no rigging/skinning/retarget stage in foundry | Watchlist. Training, not a stage; revisit only if a human rigging workflow is ever staffed |
| Part 5 finish stage | Part 5 | NEED | Inventory: TRELLIS-2 foundry plus weld/QA/LOD/UV/bake; no hand-finished character material stage | Watchlist, unchanged. SSS color-node technique already recorded 2026-12-27 |

### 2d3d

| Tool/stage | Found in (video) | Status | Repo evidence | Recommendation |
|---|---|---|---|---|
| Proposed scout channels | Channels video | NEED | Same `youtube.yaml` gap | Same proposal; grabbitt (Game Art) and polygonrunway (Low Poly) are the closest to 2d3d's stylized low-poly direction |
| P2Design rigging courses | Channels video | NEED | Inventory: production-conversion stage (retopo/UV/rig/LOD) verified absent | Watchlist. A Rigify course does not substitute for the missing conversion stage |
| Part 5 finish stage | Part 5 | NEED | Inventory: reference reconstruction, projection painting, pixelize/install | Watchlist, unchanged |

### Desktop City

| Tool/stage | Found in (video) | Status | Repo evidence | Recommendation |
|---|---|---|---|---|
| Proposed scout channels | Channels video | NEED | Same `youtube.yaml` gap | Watchlist only; polygonrunway (Low Poly) is the only one adjacent to building-sprite work |
| P2Design rigging courses | Channels video | NEED | Inventory: no rigging by design for fixed-view sprites | Skip |
| Part 5 finish stage | Part 5 | NEED | Inventory: headless Blender sprite render, procedural building families; no character materials | Skip, unchanged |

### Solarempire

| Tool/stage | Found in (video) | Status | Repo evidence | Recommendation |
|---|---|---|---|---|
| Proposed scout channels | Channels video | NEED | Same `youtube.yaml` gap | Same proposal; christopher3d475 (materials/realism) is the closest fit |
| P2Design rigging courses | Channels video | PARTIAL | Inventory: rig stage present (`stages/rig.py`, `assetpipe/blender/rig.py`) | Watchlist. Pipeline already rigs; course is human skill depth, not a missing stage |
| Part 5 finish stage | Part 5 | PARTIAL | Inventory: audit/prepare/segment/retopo/rig/uv/bake/lods stages exist; input is Meshy GLB plus concept PNG | Watchlist, unchanged |

## Watchlist trending

Script output, verbatim:

No extracted tools reappeared on the watchlist this run.

Correction, recorded so the snippet is not taken at face value:
`bin/trend_watchlist.py` scans only the main `tooling-watchlist.md`
table, which no longer holds the W9 WATCH rows (they live in
`tooling-watchlist-watch-index-w9-2026-12-24.md`), so it cannot see
them. Checked manually against the W9 index: the Part 5 finish-stage
row genuinely reappeared today (still in window, rechecked) and its
index row was annotated "seen again 2026-12-28" by hand. The SSS-radius
row was NOT annotated: today's evidence is the same comment already
recorded on 2026-12-27, not a new occurrence. Genuine trending
reappearances this run: 1 (Part 5 finish stage, third consecutive day,
still DEPTH-LIMITED).

New watchlist additions: 2.
- `Ryan King 2027 Blender channel recommendations (proposed scout channels)`
  (D9, WATCH, 18 handles, 8 pipeline-relevant proposals, unverified),
  with a detail entry in `tooling-watchlist-detail-2026-12-24.md`.
- `P2Design rigging courses (Art Of Effective Rigging 2, Advanced Rigify)`
  (D9, WATCH, adjacent to P1 rig gap, training not a stage), with a
  detail entry in the same file.

## Gap recommendations

Nothing found this run moves a P1/P2 gap, so no new gap recommendation
is made. The standing highest-leverage NEEDs are unchanged from
`references/p1-gaps.md` (fix artifacts prepared 2026-10-21, not yet
landed in their repos). Concrete next steps from this run, in order:

1. Ehsan's call on the 8 proposed scout channels (KenanProffitt,
   grabbitt, mtranimation, polygonrunway, christopher3d475,
   ishaqsculpt, lana.easteregg, PierrickPicaut_P2DESIGN). Handles must
   be verified to resolve before any is added to `youtube.yaml`; none
   was added today.
2. Part 5 (and Part 4) captions have returned HTTP 429 three days
   running and downloads are bot-blocked. Either carry an explicit
   recheck outside the 2-day window, or let the series rest at
   DEPTH-LIMITED with the SSS gem as its only extracted technique.

## Explicit non-goals

- Affiliate course links beyond the rigging pair (CG Boost, 3D Secrets,
  Ishaq Skool, CG Cookie bootcamps): distribution, no curriculum or
  price extractable. Skipped, except CG Cookie CORE noted above because
  its URL pins a Blender 5.2 LTS core path.
- BlenderGrid affiliate segment (Part 5, 0:21-1:03): advertising,
  already recorded. Skipped.
- Drawing-tablet and marketplace links in both descriptions: hardware
  and distribution, known categories. Skipped.
- The 10 non-proposed recommended channels (arch-viz, motion graphics,
  simulations, general/character animation beyond P2Design, video
  editing, product viz, beginner, 3D general): off-pipeline for the
  four repos. Listed in the audit for completeness, not proposed.

## Depth-escalation usage

Mode `pre-approved`, allowance 2. Attempted: 2 (Channels video first,
then Part 5, both high quality). Succeeded: 0. Skipped: 0. Failure
mode for both: yt-dlp bot check demanding cookies before any media
transferred. No approval gate was hit, no host prompted, nothing was
retried. Captions were attempted first for both videos (subtitle fetch
HTTP 429 both, not retried), and the Channels video's comment fetch
returned HTTP 403, also not retried.

## skill_library artifacts

No new or expanded skill this run: both audits are DEPTH-LIMITED with
no extractable workflow (a directory list and a chapter-level recheck),
and the skill's rule is that such audits stay in the daily report only,
never padded into `skills/`. The full report is published to
`docs/scout-reports/have-vs-need-2026-12-28.md` (index updated), and
the two new watchlist rows plus the Part 5 seen-again annotation are
synced to the repo mirror.
