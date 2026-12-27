# Video tooling scout: have-vs-need, 2026-12-27

Run: daily video-tooling-scout, scheduled 08:18 EST, 2026-12-27. Depth-escalation
mode: `pre-approved`, max 2 media downloads per run (Ehsan 2026-09-27).
Window: last 2 days of posts. No live browser anywhere in this loop.
Report location note: this run's report lives in the goal workspace
(`hidden_files/2026-12-27/`); the public copy is published to
skill_library `docs/scout-reports/`, per the skill's step 8.

## Gap alerts

**None this run.** No extracted tool matches a P1/P2 row in
`references/p1-gaps.md` by keyword or by meaning. The one new extractable
detail (color node into SSS radius, below) is a skin-material technique; it
is adjacent to Aegis's missing PBR material validation gate only in the
sense that both concern materials, and it fills no part of that gap (no
import policy, no validation standard, no parameters). Part 5's "Lower Poly
Count" chapter remains adjacent to the Aegis per-asset performance-budget
and mesh-compression gaps and to 2d3d's production-conversion gap, still
with no method, target count, or budget figure extractable.

## Videos scanned

- Reddit (`bin/scan_videos.py 2`): 0 video posts kept from 23 configured
  subreddits (min score 20), no warnings. Second quiet day in a row
  (holiday window).
- YouTube (`bin/scan_youtube.py 2`, 11 channels): first scan failed on
  every channel with SSL CERTIFICATE_VERIFY_FAILED (the Hatch egress CA
  had rotated again). Per the skill, the current CA from
  `/usr/local/share/ca-certificates/hatch-egress-ca.crt` was appended to
  the certifi bundles of both summarizer venvs
  (`~/workspace/skills/video-summarizer/.venv` and
  `~/workspace/custom-skills/local-video-summarizer/.venv`), and the scan
  was run once more. The re-scan recovered: 2 videos, 0 warnings. The
  YouTube source is NOT down.
- Total scanned: 2 videos (0 Reddit + 2 YouTube), both already known:
  Ryan King Art Part 4 (`U33LtiCdm24`, uploaded 2026-12-25, 3,668 views at
  scan, 3,676 at comment fetch) and Part 5 (`I7jiFf180Q4`, uploaded
  2026-12-26, 2,710 views at scan, 2,717 at comment fetch). No new video
  entered the window. Deeply analyzed this run: 2, both captions rechecks
  owed from yesterday, both still DEPTH-LIMITED, with one new comment gem
  on Part 5.

## Deeply analyzed videos

### 1. "Part 5: Sculpting a Stylized Female Head in Blender (Tutorial)" (Ryan King Art), recheck

Source: https://www.youtube.com/watch?v=I7jiFf180Q4 | 1966 s (32:46) |
YouTube channel scan (RyanKingArt), uploaded 2026-12-26. Metadata,
chapters, and description re-read firsthand via yt-dlp info JSON (raw JSON
saved in the run dir); comments mined first page (6 comments, raw info
JSON saved): one technique gem, verified firsthand in the raw JSON (see
Phase 3).

Tools used: Blender (per series context from Parts 1 to 3 audited
2026-12-24); Poly Haven HDRI `rostock_laage_airport` (link in description,
read firsthand yesterday, unchanged); BlenderGrid render farm (affiliate
segment only). No version, brush, or parameter is stated in any evidence
available this run, so none is claimed, with the single SSS exception
below, which carries no values.

Chapter structure is unchanged from yesterday's audit (Intro 0:00,
BlenderGrid 0:21, Lower Poly Count 1:03, Lighting 3:40, Base Materials
6:43, Skin Painting 9:53, Skin Material 15:07, Eye Modeling 16:51, Eye
Materials 19:23, Rendering 25:17, Color Variation 27:42, Closing 32:15).
The phased audit from 2026-12-26 stands; only the new evidence is added
here.

### Phase 3 addendum: Skin Material (15:07 to 16:51), SSS radius from a color node

**Do**
1. At 16:25 (timestamp per commenter @DubsonDubious), plug a color node
   output into the subsurface scattering (SSS) radius input of the skin
   material, instead of manually adjusting the per-channel radius colors
   to hit the skin tone. Exact node type, color values, and any scale
   factor are not in the available evidence and are not inferred.
   Evidence, quoted from the comment thread: "16:25 WHAT you can just plug
   a color node into the SSS radius!?!?!??! And here I was trying to
   manually adjust the colors to get the perfect skin tone". Creator reply:
   "Yeah you actually can, and it works pretty well".

**Check**
- Creator-confirmed in-thread (quoted above). No visual check is
  observable without captions or frames.

**Why**
- Inference, labeled: driving SSS radius from a color node ties the
  scattering tint to a single editable color source, so skin-tone changes
  propagate instead of requiring three hand-matched radius values to be
  re-tuned together.

### The human method, distilled

1. Nothing new beyond yesterday's chapter-level finish order, plus this:
   when a shader input takes a color, feed it from a node you can edit in
   one place rather than hand-tuning the raw values (SSS radius instance
   above; the general form is an inference, labeled).

**Depth status:** DEPTH-LIMITED, unchanged. No transcript was obtainable:
the innertube extract returned oEmbed-only metadata ("Sign in to confirm
you're not a bot"), auto-captions are listed in metadata (`en` and
`en-orig`) but the yt-dlp subtitle fetch returned HTTP 429 Too Many
Requests and was not retried, and storyboard frame extraction failed with
the same bot/cookies block. Depth escalation was enabled (`pre-approved`,
max 2) and used: this video was attempt 1 of 2, mid quality. The download
failed before any media transferred (yt-dlp bot check demanding cookies);
no approval gate was hit and it was not retried. What a successful
download would add: local transcription plus frame review, supporting a
FULL audit with the exact poly-reduction method and counts, HDRI settings,
skin/eye node setups including the SSS color values, and render settings.
Recheck captions next run; this is now the second consecutive day the
subtitle endpoint returned 429 for this series, so recovery by waiting is
not established.

### 2. "Part 4: Sculpting a Stylized Female Head in Blender (Tutorial)" (Ryan King Art), recheck

Source: https://www.youtube.com/watch?v=U33LtiCdm24 | 2995 s (49:55) |
uploaded 2026-12-25, 3,676 views at comment fetch. This is the second
captions recheck (first recheck 2026-12-26).

Result: still DEPTH-LIMITED, unchanged. Innertube extract returned
oEmbed-only metadata (bot check); auto-captions listed (`en`, `en-orig`)
but the subtitle fetch returned HTTP 429 and was not retried; storyboard
frames failed on the bot/cookies block. Comments mined first page (8
comments, raw info JSON saved): no technique gems (greetings, an
Animation Bootcamp affiliate thread, a Christmas sculpt request).
Depth escalation attempt 2 of 2 was spent on this video (mid quality) and
failed as yesterday: yt-dlp Android client returned only images (SABR
experiment, issue 12482), no approval gate hit, not retried. Chapter
structure stands as recorded 2026-12-25 (Sculpt Hair 1:12 to 39:42,
Pony Tail 39:42 to 49:30); nothing new is extractable. Recheck again next
run; the hair and finish audits wait on captions landing, a working
download route, or local-machine transcription, none of which this run
can force.

## Tooling extracted

| Tool / stage | Found in | Evidence |
|---|---|---|
| Color node plugged into SSS radius (skin material) | Part 5, 16:25, Skin Material chapter | Comment gem + creator confirmation, quoted above, verified in raw comments JSON |
| Lower-poly-count finish stage before lighting/materials (recheck, unchanged) | Part 5, ch. 1:03-3:40 | Chapter title and timestamps, re-read firsthand |
| HDRI lighting (Poly Haven `rostock_laage_airport`) (recheck, unchanged) | Part 5, ch. 3:40-6:43 | Chapter plus HDRI link in description |
| Base materials / skin painting / skin material as separate stages (recheck, unchanged) | Part 5, ch. 6:43-16:51 | Chapter titles and timestamps, re-read firsthand |
| Eye modeling / eye materials as separate stages (recheck, unchanged) | Part 5, ch. 16:51-25:17 | Chapter titles and timestamps, re-read firsthand |
| Rendering then color variation (recheck, unchanged) | Part 5, ch. 25:17-32:15 | Chapter titles and timestamps, re-read firsthand |
| Stylized hair + ponytail sculpt stage (recheck, unchanged) | Part 4, ch. 1:12-49:30 | Chapters re-read firsthand; still no transcript |

No parameters, costs, benchmarks, or further quoted principles were
extractable. None are invented.

## Per-repo have-vs-need

### Aegis (primary)

| Tool/stage | Found in (video) | Status | Repo evidence | Recommendation |
|---|---|---|---|---|
| Color node into SSS radius | Part 5 | NEED | Inventory: no PBR material import policy or validation gate; foundry is TRELLIS-2 generation plus weld/QA/LOD/UV/bake | Watchlist. A hand-authored skin shader trick does not slot into the foundry; recorded for character work |
| Lower-poly-count finish stage | Part 5 | PARTIAL | Inventory: LOD generation (`runtime/lods`) and weld/QA exist; no per-asset perf budgets, no mesh-compression standard | Watchlist. Unchanged from yesterday; no method or counts extractable |
| HDRI lighting + skin/eye material finish | Part 5 | NEED | Inventory: no PBR material import policy or validation gate | Watchlist. Unchanged |
| Render + color variation | Part 5 | PARTIAL | Inventory: multi-view render QA (`review/`) exists; no color-variant presentation stage | Skip for now. Unchanged |

### 2d3d

| Tool/stage | Found in (video) | Status | Repo evidence | Recommendation |
|---|---|---|---|---|
| Color node into SSS radius | Part 5 | NEED | Inventory: projection painting and pixelize/install; no character skin shader stage | Skip. 2d3d's look is projection/toon, not SSS skin rendering |
| Lower-poly-count finish stage | Part 5 | NEED | Inventory: production-conversion stage (retopo/UV/rig/LOD/compression) verified absent | Watchlist. Unchanged; adjacent to that P1 gap, not a substitute |
| HDRI lighting + skin/eye materials | Part 5 | NEED | Same as above | Skip. Unchanged |
| Render + color variation | Part 5 | PARTIAL | Inventory: reference fidelity machine-measured, golden-path QA; no variant presentation stage | Skip. Unchanged |

### Desktop City

| Tool/stage | Found in (video) | Status | Repo evidence | Recommendation |
|---|---|---|---|---|
| Color node into SSS radius | Part 5 | NEED | Inventory: headless Blender sprite render, procedural building families; no character finish, by design for fixed-view sprites | Skip. No character busts in scope |
| Lower-poly-count finish stage | Part 5 | NEED | Same as above | Skip. Unchanged |
| HDRI lighting + skin/eye materials | Part 5 | NEED | Same as above | Skip. Unchanged |
| Render + color variation | Part 5 | PARTIAL | Inventory: sprite render pipeline with asset standards and QA gates | Skip. Unchanged |

### Solarempire

| Tool/stage | Found in (video) | Status | Repo evidence | Recommendation |
|---|---|---|---|---|
| Color node into SSS radius | Part 5 | PARTIAL | Inventory: texture and finish stages exist, character profile present; input is Meshy GLB plus concept PNG, not hand-painted skin | Watchlist. The one repo where a hero character skin shader could plausibly land; needs the actual node values, which wait on captions |
| Lower-poly-count finish stage | Part 5 | HAVE | Inventory: retopo stage plus LOD0-LOD3 GLBs and optimization reports (`tools/asset-pipeline/`) | No action. Unchanged |
| HDRI lighting + skin/eye materials | Part 5 | PARTIAL | Same as above | Watchlist. Unchanged |
| Render + color variation | Part 5 | PARTIAL | Inventory: compare stage and per-asset reports exist | Skip. Unchanged |

## Watchlist trending

Script output, verbatim:

## Watchlist trending
- Stylized head finish stage: lower poly, HDRI lighting, skin/eye materials, render, color variation (Ryan King Part 5) (first seen 2026-12-26, status WATCH; seen again 2026-12-27)
- Poly Haven base textures in scripted… (first seen 2026-11-20, status WATCH; seen again 2026-12-27)
- Stylized hair + ponytail sculpt stage (Ryan King Part 4) (first seen 2026-12-25, status WATCH; seen again 2026-12-26, 2026-12-27) **TRENDING**

Correction, recorded so the snippet is not taken at face value: the Poly
Haven hit is a token-overlap false positive (an HDRI link, not the
scripted base-texture workflow that entry records); its "seen again
2026-12-27" annotation was reverted in `references/tooling-watchlist.md`.
**Genuine trending reappearances this run: 2**, the Part 4 hair +
ponytail stage (third consecutive day, marked TRENDING by the script) and
the Part 5 finish stage, both rescanned and rechecked, both still
DEPTH-LIMITED. These are recheck markers, not new corroboration of the
techniques.

New watchlist additions: 1.
- `Color node plugged into SSS radius (Blender skin material)` (D9,
  WATCH, Part 5 at 16:25, comment gem, creator-confirmed), with a detail
  entry in `tooling-watchlist-detail-2026-12-24.md`.

## Gap recommendations

Nothing found this run moves a P1/P2 gap, so no new gap recommendation is
made. The standing highest-leverage NEEDs are unchanged from
`references/p1-gaps.md` (fix artifacts prepared 2026-10-21, not yet landed
in their repos). The one concrete next step from this run: recheck Part 4
and Part 5 captions in the next daily run. Evidence note: the subtitle
endpoint has now returned HTTP 429 for this series on two consecutive
days and the innertube extract is bot-blocked, so if captions stay
unobtainable, completing the hair and finish audits needs a local-machine
download/transcription or a cookies-backed route, which is Ehsan's call,
not something this loop can force. If captions land, complete both audits
at FULL depth and expand the existing `blender-stylized-head-sculpt` skill
(including the SSS-radius technique with its actual values) rather than
creating duplicates. The series is complete at 5 parts; no Part 6 is
expected, and both videos leave the 2-day window after today, so tomorrow's
recheck is a deliberate owed-item recheck, not a scan hit.

## Explicit non-goals

- BlenderGrid render farm affiliate segment (Part 5, 0:21-1:03):
  advertising; skipped yesterday and again today.
- CG Cookie Animation Bootcamp affiliate segment (Part 4, 0:13-1:12) and
  project-file marketplace links in both descriptions (Gumroad, Patreon,
  Superhive, CGTrader, TurboSquid, Fab): distribution and advertising, not
  pipeline tooling. Skipped.

## Depth-escalation usage

Mode `pre-approved`, allowance 2. Attempted: 2 (Part 5 first, then
Part 4, both mid quality). Succeeded: 0. Skipped: 0. Failure modes:
Part 5, yt-dlp bot check demanding cookies before any media transferred;
Part 4, yt-dlp Android client returned only images (SABR experiment,
issue 12482), as yesterday. No approval gate was hit, no host prompted
for approval, nothing was retried. Separately, the caption subtitle fetch
returned HTTP 429 for both videos and was not retried, and storyboard
frame extraction failed on the bot/cookies block for both; those are rate
limit / bot block, not approval gates.

## skill_library artifacts

No new or expanded skill this run: both audits remain DEPTH-LIMITED with
no extractable workflow beyond the single SSS-radius comment gem, and the
skill's rule is that such audits stay in the daily report only, never
padded into `skills/`. The full report is published to
`docs/scout-reports/have-vs-need-2026-12-27.md` (index updated), and the
watchlist rows are synced to the repo mirror.
