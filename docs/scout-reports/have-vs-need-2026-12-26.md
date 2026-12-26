# Video tooling scout: have-vs-need, 2026-12-26

Run: daily video-tooling-scout, scheduled 08:18 EST, 2026-12-26. Depth-escalation
mode: `pre-approved`, max 2 media downloads per run (Ehsan 2026-09-27).
Window: last 2 days of posts. No live browser anywhere in this loop.
Report location note: this run's report lives in the goal workspace
(`hidden_files/run-2026-12-26/`); the public copy is published to
skill_library `docs/scout-reports/`, per the skill's step 8.

## Gap alerts

**None this run.** No extracted tool matches a P1/P2 row in
`references/p1-gaps.md` by keyword or by meaning, because no workflow
detail was extractable from either video audited (both DEPTH-LIMITED,
below). Adjacent items, stated so they are not mistaken for gap fills:
Part 5's "Lower Poly Count" chapter (1:03 to 3:40) is adjacent to the
Aegis per-asset performance-budget and mesh-compression gaps and to
2d3d's production-conversion gap, but with no transcript there is no
method, target count, or budget figure to extract, so it fills none of
them. Skin/eye materials and rendering chapters are adjacent to
material-validation concerns, again with no extractable standard.

## Videos scanned

- Reddit (`bin/scan_videos.py 2`): 0 video posts kept from 23 configured
  subreddits (min score 20), no warnings. A genuine quiet window
  (day after Christmas) on the evidence returned.
- YouTube (`bin/scan_youtube.py 2`, 11 channels): first scan failed on
  every channel with SSL CERTIFICATE_VERIFY_FAILED (the Hatch egress CA
  had rotated again). Per the skill, the current CA from
  `/usr/local/share/ca-certificates/hatch-egress-ca.crt` was appended to
  the certifi bundle of the venv that runs yt-dlp
  (`~/workspace/skills/video-summarizer/.venv`; the same CA was also
  appended to `~/workspace/custom-skills/local-video-summarizer/.venv`
  before summarizing), and the scan was run once more. The re-scan
  recovered: 3 videos, 0 warnings. The YouTube source is NOT down.
- Total scanned: 3 videos (0 Reddit + 3 YouTube), all Ryan King Art
  stylized female head series: Part 3 (`yGkSxADMjIQ`, uploaded
  2026-12-24, deeply analyzed 2026-12-24, not re-audited), Part 4
  (`U33LtiCdm24`, uploaded 2026-12-25, DEPTH-LIMITED yesterday,
  rechecked this run), Part 5 (`I7jiFf180Q4`, uploaded 2026-12-26, new).
  Deeply analyzed this run: 2 (Part 5 new, Part 4 recheck), both
  DEPTH-LIMITED.

## Deeply analyzed videos

### 1. "Part 5: Sculpting a Stylized Female Head in Blender (Tutorial)" (Ryan King Art)

Source: https://www.youtube.com/watch?v=I7jiFf180Q4 | 1966 s (32:46) |
YouTube channel scan (RyanKingArt), uploaded 2026-12-26, 83 views at
scan time, 98 at comment-fetch time. Metadata, chapters, and
description read firsthand; comments mined first page (2 comments, raw
info JSON saved in the run dir): no technique gems, only the creator's
BlenderGrid affiliate comment and a greeting.

Tools used: Blender (per series context from Parts 1 to 3 audited
2026-12-24); Poly Haven HDRI `rostock_laage_airport` (link in
description, read firsthand); BlenderGrid render farm (affiliate
segment only, not shown in use in any evidence available). No version,
node setup, brush, or parameter is stated in any evidence available
this run, so none is claimed.

This audit cannot reconstruct the workflow step by step: there is no
transcript. What the evidence supports is the chapter structure only.
The video's core method, at chapter level, is: finish the sculpt by
reducing poly count first, then lighting, materials, skin, eyes,
render, and color variation, in that order.

### Phase 1: Lower Poly Count (1:03 to 3:40)

**Do**
1. Reduce the sculpt's poly count before any lighting or material work.
   Method (decimate, remesh, or other), starting and target counts, and
   whether UVs are created here are not in the available evidence and
   are not inferred.

**Check**
- Not observable without captions or frames. No check is claimed.

**Why**
- Inference, labeled: reducing first means every later stage (painting,
  materials, render) works on the mesh that will actually be presented,
  so no finish work is thrown away by a later topology change.

### Phase 2: Lighting (3:40 to 6:43)

**Do**
1. Set up lighting, with the Poly Haven HDRI `rostock_laage_airport`
   linked in the description as the environment source. Strength,
   rotation, and any additional lights are not in the evidence.

**Check**
- Not observable without captions or frames.

**Why**
- Inference, labeled: locking lighting before materials means material
  colors are judged under the final light, not re-judged after.

### Phase 3: Base Materials, Skin Painting, Skin Material (6:43 to 16:51)

**Do**
1. Base Materials (6:43 to 9:53), then Skin Painting (9:53 to 15:07),
   then Skin Material (15:07 to 16:51), as three separate chapters.
   Whether painting is vertex paint, texture paint, or node-driven is
   not in the evidence.

**Check**
- Not observable without captions or frames.

**Why**
- Inference, labeled: the chapter split separates flat base color,
  painted variation, and the final skin shader response, so each can be
  adjusted without disturbing the others.

### Phase 4: Eye Modeling and Eye Materials (16:51 to 25:17)

**Do**
1. Eye Modeling (16:51 to 19:23), then Eye Materials (19:23 to 25:17),
   the longest single finish chapter. Construction (separate eyeball
   object was established in Part 1, segments about 100) is series
   context; Part 5 specifics are not in the evidence.

**Check**
- Not observable without captions or frames.

**Why**
- Inference, labeled: eyes get their own modeling and material stages,
  separate from skin, consistent with the series' separate-object
  construction for brows, lashes, shirt, hair, and ponytail.

### Phase 5: Rendering and Color Variation (25:17 to 32:15)

**Do**
1. Rendering (25:17 to 27:42), then Color Variation (27:42 to 32:15).
   Render engine, samples, resolution, and what varies (skin tone,
   hair color, or other) are not in the evidence.

**Check**
- Not observable without captions or frames.

**Why**
- Inference, labeled: color variation after a locked render setup
  turns one finished sculpt into multiple presentable variants without
  re-doing finish work.

### The human method, distilled

1. Nothing new can be distilled from Part 5 itself this run. The series
   method from Parts 1 to 3 (reference sheet first, generic proportions
   before stylization, separate objects for brows/lashes/shirt, symmetry
   broken only at the end) stands as recorded in the 2026-12-24 report.
   The one chapter-level addition Part 5 supports: finish order is
   poly reduction, lighting, base materials, skin, eyes, render, color
   variation.

**Depth status:** DEPTH-LIMITED. No transcript was obtainable: the
summarizer returned `metadata_only`, transcript source `none`, 0
segments. Auto-captions are listed in the video metadata (`en` and
`en-orig` present in `automatic_captions`), but the yt-dlp subtitle
fetch returned HTTP 429 Too Many Requests and was not retried. Depth
escalation was enabled (`pre-approved`, max 2) and used: this video was
attempt 1 of 2, mid quality. The download failed before any media
transferred: yt-dlp's Android player client returned only images
("Only images are available for download", SABR experiment, yt-dlp
issue 12482). No approval gate was hit. What a successful download
would add: local transcription plus frame review, supporting a FULL
audit with the exact poly-reduction method and counts, HDRI settings,
skin/eye node setups, and render settings. The cheaper path is
rechecking captions next run; Parts 1 to 3 all had captions by the
next day's run, though Part 4 (below) is now a counterexample.

### 2. "Part 4: Sculpting a Stylized Female Head in Blender (Tutorial)" (Ryan King Art), recheck

Source: https://www.youtube.com/watch?v=U33LtiCdm24 | 2995 s (49:55) |
uploaded 2026-12-25, 2,949 views at scan time, 2,952 at summarize time.
This is the captions recheck owed from the 2026-12-25 run.

Result: still DEPTH-LIMITED, unchanged. The summarizer again returned
`metadata_only`, transcript source `none`, 0 segments, a day after
upload and at roughly 2,950 views, so the "captions land by next day"
pattern from Parts 1 to 3 did not hold here. Auto-captions are listed
in metadata but the subtitle fetch returned HTTP 429 and was not
retried. Comments mined first page (7 comments, raw info JSON saved):
no technique gems. Depth escalation attempt 2 of 2 was spent on this
video (mid quality) and failed identically: Android client returned
only images (SABR), no approval gate hit, not retried. Chapter
structure stands as recorded 2026-12-25 (Sculpt Hair 1:12 to 39:42,
Pony Tail 39:42 to 49:30); nothing new is extractable. Recheck again
next run; if captions remain unobtainable, the series skill expansion
for hair and finish stages waits on a working download route or a
local-machine transcription, neither of which this run can force.

## Tooling extracted

| Tool / stage | Found in | Evidence |
|---|---|---|
| Lower-poly-count finish stage before lighting/materials | Part 5, ch. 1:03-3:40 | Chapter title and timestamps, read firsthand |
| HDRI lighting (Poly Haven `rostock_laage_airport`) | Part 5, ch. 3:40-6:43 | Chapter plus HDRI link in description, read firsthand |
| Base materials / skin painting / skin material as separate stages | Part 5, ch. 6:43-16:51 | Chapter titles and timestamps, read firsthand |
| Eye modeling / eye materials as separate stages | Part 5, ch. 16:51-25:17 | Chapter titles and timestamps, read firsthand |
| Rendering then color variation | Part 5, ch. 25:17-32:15 | Chapter titles and timestamps, read firsthand |
| BlenderGrid render farm | Part 5, ch. 0:21-1:03 | Affiliate segment and description/comment links; distribution, not shown in use |
| Stylized hair + ponytail sculpt stage (recheck, unchanged) | Part 4, ch. 1:12-49:30 | Chapters re-read firsthand; still no transcript |

No parameters, costs, benchmarks, or quoted principles were
extractable. None are invented.

## Per-repo have-vs-need

### Aegis (primary)

| Tool/stage | Found in (video) | Status | Repo evidence | Recommendation |
|---|---|---|---|---|
| Lower-poly-count finish stage | Part 5 | PARTIAL | Inventory: LOD generation (`runtime/lods`) and weld/QA exist; no per-asset perf budgets, no mesh-compression standard | Watchlist. Chapter-adjacent to two P1 gaps but no method or counts extractable; revisit only if captions land |
| HDRI lighting + skin/eye material finish | Part 5 | NEED | Inventory: no PBR material import policy or validation gate; foundry is TRELLIS-2 generation plus weld/QA/LOD/UV/bake | Watchlist. Presentation finish for a hand sculpt does not slot into the foundry |
| Render + color variation | Part 5 | PARTIAL | Inventory: multi-view render QA (`review/`) exists; no color-variant presentation stage | Skip for now. Render QA already covers the verification need |

### 2d3d

| Tool/stage | Found in (video) | Status | Repo evidence | Recommendation |
|---|---|---|---|---|
| Lower-poly-count finish stage | Part 5 | NEED | Inventory: production-conversion stage (retopo/UV/rig/LOD/compression) verified absent | Watchlist. Adjacent to that P1 gap, not a substitute; no method extractable |
| HDRI lighting + skin/eye materials | Part 5 | NEED | Inventory: projection painting and pixelize/install; no character material finish stage | Skip. 2d3d's look is projection/toon, not HDRI skin rendering |
| Render + color variation | Part 5 | PARTIAL | Inventory: reference fidelity machine-measured, golden-path QA; no variant presentation stage | Skip |

### Desktop City

| Tool/stage | Found in (video) | Status | Repo evidence | Recommendation |
|---|---|---|---|---|
| Lower-poly-count finish stage | Part 5 | NEED | Inventory: headless Blender sprite render, procedural building families; no character finish, by design for fixed-view sprites | Skip. No character busts in scope |
| HDRI lighting + skin/eye materials | Part 5 | NEED | Same as above | Skip |
| Render + color variation | Part 5 | PARTIAL | Inventory: sprite render pipeline with asset standards and QA gates | Skip. Existing sprite render covers its need |

### Solarempire

| Tool/stage | Found in (video) | Status | Repo evidence | Recommendation |
|---|---|---|---|---|
| Lower-poly-count finish stage | Part 5 | HAVE | Inventory: retopo stage plus LOD0-LOD3 GLBs and optimization reports (`tools/asset-pipeline/`) | No action. Already stronger than a chapter-level sculpt finish |
| HDRI lighting + skin/eye materials | Part 5 | PARTIAL | Inventory: texture and finish stages exist, character profile present; input is Meshy GLB plus concept PNG, not hand-painted skin | Watchlist. If a hero character needs hand-painted skin/eyes, this series is a reference once captions land |
| Render + color variation | Part 5 | PARTIAL | Inventory: compare stage and per-asset reports exist | Skip |

## Watchlist trending

Script output, verbatim:

## Watchlist trending
- OSM → Blender Python → R3F low-poly map… (first seen 2026-11-18, status WATCH; seen again 2026-12-26)
- Poly Haven base textures in scripted… (first seen 2026-11-20, status WATCH; seen again 2026-12-26)
- Blender 5.3 Quad Sphere sculpt base (first seen 2026-12-24, status WATCH; seen again 2026-12-26)
- Blender procedural hamburger-bun material +… (first seen 2026-10-26, status WATCH; seen again 2026-12-26)
- Stylized hair + ponytail sculpt stage (Ryan King Part 4) (first seen 2026-12-25, status WATCH; seen again 2026-12-26)

Correction, recorded so the snippet is not taken at face value: four of
the five are token-overlap false positives. No OSM map, hamburger-bun
material, or Quad Sphere base appears in Part 4 or Part 5 evidence this
run; the Poly Haven hit is an HDRI link, not the scripted base-texture
workflow that entry records. Those four "seen again 2026-12-26"
annotations were reverted in `references/tooling-watchlist.md`.
**Genuine trending reappearance this run: 1**, the Part 4 hair +
ponytail stage, rescanned and rechecked (still DEPTH-LIMITED).

New watchlist additions: 1.
- `Stylized head finish stage: lower poly, HDRI lighting, skin/eye
  materials, render, color variation (Ryan King Part 5)` (D9, WATCH,
  DEPTH-LIMITED, captions unobtainable, recheck), with a detail entry
  in `tooling-watchlist-detail-2026-12-24.md`. This is a recheck
  marker, not an extracted technique.

## Gap recommendations

Nothing found this run moves a P1/P2 gap, so no new gap recommendation
is made. The standing highest-leverage NEEDs are unchanged from
`references/p1-gaps.md` (fix artifacts prepared 2026-10-21, not yet
landed in their repos). The one concrete next step from this run:
recheck Part 4 and Part 5 captions in the next daily run. Note the
changed evidence: Part 4 still had no obtainable transcript a day
after upload, and the subtitle endpoint returned HTTP 429, so caption
recovery is not guaranteed by waiting. If captions land, complete the
hair and finish audits at FULL depth and expand the existing
`blender-stylized-head-sculpt` skill rather than creating duplicates.
The series is now complete at 5 parts, so no Part 6 is expected.

## Explicit non-goals

- BlenderGrid render farm affiliate segment (Part 5, 0:21-1:03):
  advertising; render farms are a known category and no usage,
  pricing, or settings were shown in available evidence. Skipped.
- Project-file marketplaces in both descriptions (Gumroad, Patreon,
  Superhive, CGTrader, TurboSquid, Fab): distribution channels, not
  pipeline tooling. Skipped.
- CG Cookie Animation Bootcamp affiliate segment (Part 4, 0:13-1:12)
  and drawing-tablet affiliate links: advertising. Skipped.

## Depth-escalation usage

Mode `pre-approved`, allowance 2. Attempted: 2 (Part 5 first, then
Part 4, both mid quality). Succeeded: 0. Skipped: 0. Failure mode for
both: yt-dlp Android client returned only images (SABR experiment,
issue 12482); no approval gate was hit, no host prompted for approval,
nothing was retried. Separately, the caption subtitle fetch returned
HTTP 429 for both videos and was not retried; that is a rate limit,
not an approval gate.

## skill_library artifacts

No new or expanded skill this run: both audits are DEPTH-LIMITED with
no extractable workflow, and the skill's rule is that such audits stay
in the daily report only, never padded into `skills/`. The full report
is published to `docs/scout-reports/have-vs-need-2026-12-26.md` (index
updated), and the watchlist rows are synced to the repo mirror.
