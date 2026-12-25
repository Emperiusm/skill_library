# Video tooling scout: have-vs-need, 2026-12-25

Run: daily video-tooling-scout, scheduled 08:18 EST, 2026-12-25. Depth-escalation
mode: `pre-approved`, max 2 media downloads per run (Ehsan 2026-09-27).
Window: last 2 days of posts. No live browser anywhere in this loop.
Report location note: this run's report lives in the goal workspace
(`hidden_files/scout-2026-12-25/`); the public copy is published to
skill_library `docs/scout-reports/`, per the skill's step 8.

## Gap alerts

**None this run.** No extracted tool matches a P1/P2 row in
`references/p1-gaps.md` by keyword or by meaning. The only new video is a
stylized hair sculpt stage with no captions yet (audit 1); it contains no
rigging, skinning, retargeting, retopo, UV, import validation, perf budget,
mesh compression, mesh refinement, acceptance spec, MCP loop, art bible,
skyline fill, or Godot export-budget content, and no workflow detail was
extractable at all. Adjacent item, stated so it is not mistaken for a gap
fill: sculpted hair is adjacent to the character-pipeline gaps (Aegis
rigging/retarget, 2d3d production conversion) as a future input stage, but
a presentation-bust hair sculpt with no retopo, cards, curves, or rig
shown fills neither.

## Videos scanned

- Reddit (`bin/scan_videos.py 2`): 0 video posts kept from 23 configured
  subreddits (min score 20). One warning: `gamedev: HTTP Error 429: Too
  Many Requests` (both Arctic Shift and the PullPush fallback failed for
  that sub). The other 22 subs fetched successfully and returned no video
  posts at or above the score floor in the 2-day window. Unlike
  2026-12-24, this zero is mostly a genuine quiet window (Christmas Day),
  with r/gamedev coverage as the one source gap.
- YouTube (`bin/scan_youtube.py 2`, 11 channels): first scan failed on
  every channel with SSL CERTIFICATE_VERIFY_FAILED (the Hatch egress CA
  had rotated again, one day after the same fix). Per the skill, the
  current CA from `/usr/local/share/ca-certificates/hatch-egress-ca.crt`
  was appended to the certifi bundles of both summarizer venvs
  (`~/workspace/skills/video-summarizer/.venv` and
  `~/workspace/custom-skills/local-video-summarizer/.venv`), and the scan
  was run once more. The re-scan recovered: 3 videos, 0 warnings. The
  YouTube source is NOT down this run.
- Total scanned: 3 videos (0 Reddit + 3 YouTube). Two of the three
  (Ryan King Parts 2 and 3, `pM_m86sgkxc` and `yGkSxADMjIQ`) were deeply
  analyzed in the 2026-12-24 run and are not re-audited. Deeply analyzed
  this run: 1 new video, Part 4, which is DEPTH-LIMITED (below).

## Deeply analyzed videos

### 1. "Part 4: Sculpting a Stylized Female Head in Blender (Tutorial)" (Ryan King Art)

Source: https://www.youtube.com/watch?v=U33LtiCdm24 | 2995 s (49:55) |
YouTube channel scan (RyanKingArt), uploaded 2026-12-25, 40 views at scan
time, 44 views at summarize time. Metadata and chapters read firsthand;
comments mined first-page (3 comments, raw info JSON saved in the run
dir): no technique gems, only a CG Cookie affiliate comment from the
creator and a Christmas greeting exchange.

Tools used: Blender (sculpt mode, per series context from Parts 1 to 3
audited 2026-12-24). No version, brush, add-on, or parameter is stated in
any evidence available this run, so none is claimed.

This audit cannot reconstruct the workflow step by step: there is no
transcript. What the evidence supports is the chapter structure only:

### Phase 1: Sculpt Hair (1:12 to 39:42)

**Do**
1. Sculpt the hair mass on the finished head from Parts 1 to 3. The
   chapter runs 38 minutes 30 seconds, the bulk of the video. Technique,
   brushes, remesh values, and whether the hair is one object or several
   are not in the available evidence and are not inferred here.

**Check**
- Not observable without captions or frames. No check is claimed.

**Why**
- Series-level principle carried from Part 1 (2026-12-24 audit): the
  series covers head, hair, shirt, brows/lashes, pose, then lighting,
  materials, and rendering, in that order. Hair comes after the face,
  shirt, pose, and expression are locked. Inference, labeled: sculpting
  hair last keeps it from being reworked every time the head shape
  changes.

### Phase 2: Pony Tail (39:42 to 49:30)

**Do**
1. Sculpt the ponytail as its own chapter (9 minutes 48 seconds),
   separate from the main hair mass. Whether it is a separate object is
   not stated in the available evidence.

**Check**
- Not observable without captions or frames. No check is claimed.

**Why**
- Inference, labeled: giving the ponytail its own stage mirrors the
  separate-object construction used for brows, lashes, and shirt in
  Parts 2 to 3, and keeps the most silhouette-defining hair element
  independently adjustable.

### The human method, distilled

1. Nothing new can be distilled from Part 4 itself this run. The series
   method from Parts 1 to 3 (reference sheet first, generic proportions
   before stylization, separate objects for brows/lashes/shirt, symmetry
   broken only at the end) stands as recorded in the 2026-12-24 report;
   Part 4 neither confirms nor revises it on current evidence.

**Depth status:** DEPTH-LIMITED. Captions are not yet available (video
uploaded the same morning, 44 views; the summarizer returned
`metadata_only`, transcript source `none`, 0 segments). Depth escalation
was enabled (`pre-approved`, max 2) and used: 1 download attempted,
0 succeeded, 0 skipped. The attempt failed before any media transferred:
yt-dlp's Android player client returned only images for this video
("Only images are available for download", SABR experiment, yt-dlp issue
12482), so the requested format was unavailable. No approval gate was
hit. Per the skill, a failed download is not retried in the same run, so
the second allowance slot was not spent on this video. What a successful
download would add: local transcription with the already-cached
faster-whisper large-v3-turbo model (no model download needed) plus
frame review, which together would support a FULL audit with exact
brushes, remesh values, and object structure. The cheaper path is
waiting for captions, which Parts 1 to 3 all had by the next day's run;
recheck in the next run.

## Tooling extracted

| Tool / stage | Found in | Evidence |
|---|---|---|
| Stylized hair sculpt stage (Blender) | Part 4, ch. 1:12-39:42 | Chapter title and timestamps in description/metadata, read firsthand |
| Ponytail as separate sculpt stage | Part 4, ch. 39:42-49:30 | Chapter title and timestamps, read firsthand |
| Project-file sales channels (Gumroad, Patreon, Superhive, CGTrader, TurboSquid, Fab) | Part 4 description | Description links read firsthand; distribution, not pipeline tooling |

No parameters, costs, benchmarks, or quoted principles were extractable.
None are invented.

## Per-repo have-vs-need

### Aegis (primary)

| Tool/stage | Found in (video) | Status | Repo evidence | Recommendation |
|---|---|---|---|---|
| Stylized hair sculpt stage | Part 4 | NEED | Inventory: no character sculpt stage; foundry is TRELLIS-2 image-to-3D plus weld/QA/LOD/UV/bake; no rigging/retarget stage | Watchlist. A hand-sculpted bust hair stage does not slot into the foundry; revisit only if captions show a transferable technique (e.g. separate-object hair construction for generated characters) |
| Ponytail separate-stage construction | Part 4 | NEED | Same as above | Watchlist, same condition |

### 2d3d

| Tool/stage | Found in (video) | Status | Repo evidence | Recommendation |
|---|---|---|---|---|
| Stylized hair sculpt stage | Part 4 | NEED | Inventory: reference reconstruction, projection painting, pixelize/install; production-conversion stage (retopo/UV/rig/LOD) verified absent | Watchlist. Hair sculpting is upstream of the missing production-conversion stage, not a substitute for it |
| Ponytail separate-stage construction | Part 4 | NEED | Same as above | Watchlist |

### Desktop City

| Tool/stage | Found in (video) | Status | Repo evidence | Recommendation |
|---|---|---|---|---|
| Stylized hair sculpt stage | Part 4 | NEED | Inventory: headless Blender sprite render, procedural building families; no character sculpting, by design for fixed-view sprites | Skip. No character busts in scope; nothing here serves building sprites |
| Ponytail separate-stage construction | Part 4 | NEED | Same as above | Skip |

### Solarempire

| Tool/stage | Found in (video) | Status | Repo evidence | Recommendation |
|---|---|---|---|---|
| Stylized hair sculpt stage | Part 4 | PARTIAL | Inventory: Blender asset pipeline has audit/prepare/segment/retopo/rig/uv/bake/lods stages and a character profile, but input is Meshy GLB plus concept PNG, not hand sculpting | Watchlist. If a hero character ever needs hand-sculpted hair, this series is a reference; the pipeline stage it would feed (segment/retopo/rig) already exists |
| Ponytail separate-stage construction | Part 4 | PARTIAL | Segment stage exists (`tools/asset-pipeline/stages/`) | Watchlist |

## Watchlist trending

Script output, verbatim:

## Watchlist trending
- Nomad Sculpt live link to Blender/PC apps (first seen 2026-10-12, status WATCH; seen again 2026-12-25)
- Blender 5.3 Quad Sphere sculpt base (first seen 2026-12-24, status WATCH; seen again 2026-12-25)

Correction, recorded so the snippet is not taken at face value: both are
token-overlap false positives from the extracted names "Blender hair
sculpting" and "Blender ponytail sculpt". Neither Nomad Sculpt nor the
Quad Sphere base appears in any Part 4 evidence available this run. The
script's two "seen again 2026-12-25" annotations were reverted in
`references/tooling-watchlist.md` to keep the record accurate.
**Genuine trending reappearances this run: none.**

New watchlist additions: 1.
- `Stylized hair + ponytail sculpt stage (Ryan King Part 4)` (D9, WATCH,
  DEPTH-LIMITED, captions pending, recheck), with a detail entry in
  `tooling-watchlist-detail-2026-12-24.md`. This is a recheck marker, not
  an extracted technique.

## Gap recommendations

Nothing found this run moves a P1/P2 gap, so no new gap recommendation is
made. The standing highest-leverage NEEDs are unchanged from
`references/p1-gaps.md` (fix artifacts prepared 2026-10-21, not yet
landed in their repos). The one concrete next step from this run:
recheck Part 4 captions in the next daily run; if captions have landed,
complete the hair audit at FULL depth and expand the existing stylized
head sculpt skill rather than creating a duplicate. Part 5 (lighting,
materials, rendering per the series scope stated in Part 1) is announced
as coming soon in the Part 4 description and is the more pipeline-relevant
installment.

## Explicit non-goals

- Project-file marketplaces in the Part 4 description (Gumroad, Patreon,
  Superhive, CGTrader, TurboSquid, Fab): distribution channels, not
  pipeline tooling. Skipped.
- CG Cookie Animation Bootcamp affiliate segment (0:13-1:12): advertising,
  no tooling extracted. Skipped.
- Drawing tablets in the description (Wacom Intuos Small, Huion KAMVAS
  20): hardware affiliate links, already known category. Skipped.

## Depth-escalation usage

Mode `pre-approved`, allowance 2. Attempted: 1 (Part 4, mid quality).
Succeeded: 0. Skipped: 0. Failure mode: yt-dlp Android client returned
only images (SABR experiment); no approval gate was hit, no host prompted,
nothing was retried. The remaining allowance slot was not spent, because
the only other scanned videos were already audited at FULL depth on
2026-12-24 and the failed video is not retried in the same run.

## skill_library artifacts

No new or expanded skill this run: the only new audit is DEPTH-LIMITED
with no extractable workflow, and the skill's rule is that such audits
stay in the daily report only, never padded into `skills/`. The full
report is published to `docs/scout-reports/have-vs-need-2026-12-25.md`
(index updated), and the watchlist row is synced to the repo mirror.
