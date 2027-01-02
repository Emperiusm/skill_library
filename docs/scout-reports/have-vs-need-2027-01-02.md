# Video tooling scout: have-vs-need, 2027-01-02

Run: daily video-tooling-scout, scheduled 08:18 EST, 2027-01-02. Depth-escalation
mode: `pre-approved`, max 2 media downloads per run (Ehsan 2026-09-27).
Window: last 2 days of posts. No live browser anywhere in this loop.
Report location note: this run's report lives in the goal workspace
(`hidden_files/run-2027-01-02/`); the public copy is published to
skill_library `docs/scout-reports/`, per the skill's step 8. The task body's
`~/workspace/your_files/` path is stale under the goal workspace rules.

## Gap alerts

**None this run.** The one new video (soda-can condensation droplets,
rendering, compositing, firefly removal) matches no P1/P2 row in
`references/p1-gaps.md` by keyword or by meaning: it is a product-render
finish stage, not rigging/retarget, perf budgets, import validation, mesh
compression/refinement, an acceptance spec, an MCP DCC loop, production
conversion, an art bible, skyline fill, or a Godot export gate.

## Videos scanned

- Reddit (`bin/scan_videos.py 2`): 0 video posts kept from 23 configured
  subreddits (min score 20), and coverage failed entirely, same pattern as
  2026-12-30 through 2027-01-01. Arctic Shift returned HTTP 500 on the
  first three subs (unity, unrealengine, godot) and was then marked down
  for the remaining 20; PullPush returned HTTP 429 on unity and was
  skipped as rate-limited for the other 22. `served_by` is empty,
  `providers_down` is `["arctic", "pullpush"]`,
  `providers_rate_limited` is `["pullpush"]`. This zero is NOT a verified
  quiet window; Reddit coverage for this run is absent, not empty. The
  scan was not re-fired.
- YouTube (`bin/scan_youtube.py 2`, 11 channels): 3 videos, 0 warnings.
  The YouTube source is NOT down.
- Total scanned: 3 videos (0 Reddit + 3 YouTube). Deeply analyzed: 1 new
  video. The other two were already audited and are not re-audited:
  "Part 2: Soda Can Product Animation (Blender Tutorial)" (`ZVh2s2MI9R8`,
  uploaded 2026-12-31, audited 2026-12-31) and "Part 3" (`t68sLCqt88A`,
  uploaded 2027-01-01, audited 2027-01-01). Their reappearance is the
  same posts still inside the 2-day window, not a trending signal.
- Depth escalation: 1 download attempted, 0 succeeded, 0 skipped on an
  approval gate (no approval gate was hit anywhere). The attempt first
  failed SSL CERTIFICATE_VERIFY_FAILED (egress CA rotated); the current
  CA from `/usr/local/share/ca-certificates/hatch-egress-ca.crt` was
  appended to the summarizer venv certifi bundle, and the retry then
  failed at YouTube itself: only images/storyboards available, requested
  format not available (SABR experiment warning). Per the skill, that
  video was not retried again this run. Captions: an English ASR track
  exists in metadata, but the caption fetch returned HTTP 429 and was
  not retried.

## Deeply analyzed videos

## 1. "Part 4: Soda Can Product Animation (Blender Tutorial)" (Ryan King Art)

Source: https://www.youtube.com/watch?v=Yjadw4n6gtM | 1081 s (18:01) |
YouTube channel scan (RyanKingArt), uploaded 2027-01-02, 76 views at
scan, 80 views / 18 likes / 6 comments at metadata fetch. Evidence read
firsthand: full description with resource links, chapters, and all 6
comments (pinned Construction Robot Course ad, praise, one question
about mouse screencasting, creator replies; no technique gems). No
captions were obtainable (ASR track listed, fetch HTTP 429) and no media
download succeeded (see Depth escalation above), so no spoken wording,
node names, or parameter values are quoted or claimed. Parts 1-3
(modeling; lighting/materials/UV/label start; label finish and apply)
were audited 2026-12-30, 2026-12-31, and 2027-01-01 at FULL depth;
part 5 (spin animation) is announced in the description as coming soon.

Tools used: Blender (version not stated in the evidence read), an IOR
reference list (pixelandpoly.com/ior.html, linked in the description
for the droplet material chapter; the exact IOR value used is not in
the evidence). Advertised, not demonstrated in the evidence: the
Construction Robot Course (trailer linked, purchase via Gumroad, no
price stated in the description) and the soda-can project files (sold
via Gumroad, Patreon, Superhive, CGTrader, BlendSwap, TurboSquid; Fab
coming soon; no prices stated).

This audit reconstructs only the chapter-level workflow the evidence
supports. The video's core method, per its chapters, is: model a
droplet, give it a refractive material, scatter it over the can
surface, render, composite, prepare the scene for animation, and clean
fireflies from the render.

### Phase 1: Model droplets (0:20-2:33)

**Do**
1. Model the condensation droplet geometry as its own object/stage
   before any scattering (chapter title "Model Droplets").

**Check**
- Not in evidence (no captions, no frames).

**Why**
- Inference: a single hero droplet modeled once can be instanced
  hundreds of times by the scatter stage, so shape quality is decided
  once, not per droplet.

### Phase 2: Droplets material (2:33-3:39)

**Do**
1. Build the droplet material using a real-world index of refraction
   from the linked IOR list (description links pixelandpoly.com/ior.html
   directly under the playlist link; exact value not in evidence).

**Check**
- Not in evidence.

**Why**
- Inference: water droplets read as water mostly through refraction;
  a physically correct IOR is the cheapest realism lever, consistent
  with part 1's measured real-world scale rig (12.3 x 6.6 cm).

### Phase 3: Scatter on surface (4:24-7:55)

**Do**
1. Distribute the droplet over the can surface (chapter title "Scatter
   on Surface"; the mechanism, Geometry Nodes vs particle system, is
   not in the evidence and is not claimed).

**Check**
- Not in evidence.

**Why**
- Inference: condensation is a distribution problem, not a modeling
  problem; density and size variation sell it.

### Phase 4: Rendering and compositing (7:55-14:19)

**Do**
1. Render the finished can (chapter "Rendering", 7:55-12:00), then
   composite (chapter "Compositing", 12:00-14:19). Sample counts,
   passes, and node setup are not in the evidence.

**Check**
- Not in evidence.

**Why**
- Inference: matches the series pattern from parts 2-3 (Cycles,
  transparent film, Filmic + Very High Contrast), but that carry-over
  is an inference, not a part 4 fact.

### Phase 5: Setup for animation, remove fireflies (14:19-17:37)

**Do**
1. Prepare the scene for the part 5 spin animation (chapter "Setup for
   Animation").
2. Remove fireflies from the render (chapter "Remove Fireflies",
   15:52-17:37; whether by clamping, denoising, or light-path changes
   is not in the evidence).

**Check**
- Not in evidence.

**Why**
- Inference: refractive droplets over brushed metal are a classic
  firefly source in path tracing; dedicating a chapter to it after
  the animation setup suggests the fix must hold across moving frames,
  not just one still.

### The human method, distilled

1. Finish the still before animating it: droplets, render, and
   composite land in part 4; motion is part 5.
2. Real-world anchors again: measured can in part 1, IOR table in
   part 4 (inference from the description link).
3. Sell the series assets in the gaps: a course chapter (3:39-4:24)
   and project-file links sit inside the tutorial, not after it.

**Depth status:** DEPTH-LIMITED (captions unobtainable: ASR track
listed but fetch HTTP 429, not retried; media download blocked by
YouTube format availability after the egress-CA fix, 1 of 2 pre-approved
attempts used; evidence is description, chapters, and comments only).
A successful media download would add frame review of the droplet
model, scatter setup, and compositor nodes; captions on a later run
(parts 2-3 yielded full ASR the day after upload) would likely restore
FULL depth without any download. Recheck tomorrow before spending the
second download slot on this video.

## Have-vs-need

### Aegis (primary)

| Tool/stage | Found in | Status | Repo evidence | Recommendation |
|---|---|---|---|---|
| Condensation droplet scatter on product surface | Part 4 ch. 0:20-7:55 | NEED | No droplet/condensation stage in aegis inventory (foundry: TRELLIS-2, weld, QA, LODs, ORM, xatlas UV, OptiX bake) | Watchlist; product-render polish, not a foundry stage |
| IOR-table refractive material | Part 4 description | NEED | No material/IOR standard in inventory; PBR import policy already a known NEED | Watchlist; fold into PBR policy when written |
| Render + composite finish, firefly removal | Part 4 ch. 7:55-17:37 | PARTIAL | Multi-view render QA exists (`review/`); no compositor/firefly stage cited | Skip for now; QA renders are validation, not beauty renders |

### 2d3d

| Tool/stage | Found in | Status | Repo evidence | Recommendation |
|---|---|---|---|---|
| Droplet scatter / refractive material | Part 4 | NEED | Reference/projection pipeline, procedural textures; no droplet stage | Skip; toon plate look does not need condensation |
| Render/composite/firefly cleanup | Part 4 | PARTIAL | Fidelity measurement + QA gates exist; no Cycles beauty-render stage | Skip |

### Desktop City

| Tool/stage | Found in | Status | Repo evidence | Recommendation |
|---|---|---|---|---|
| Droplet scatter on surface | Part 4 | NEED | Procedural authoring + headless Blender sprite render; no condensation scatter | Watchlist; could dress hero props, low leverage |
| IOR refractive material | Part 4 | NEED | Sprite contract/standards exist; no IOR material standard | Skip |
| Render/composite/firefly cleanup | Part 4 | PARTIAL | Headless Blender renders + art-judge/compare; no compositor stage cited | Watchlist |

### Solarempire

| Tool/stage | Found in | Status | Repo evidence | Recommendation |
|---|---|---|---|---|
| Droplet scatter / refractive material | Part 4 | NEED | Blender asset pipeline (audit to compare, rig present); no droplet stage | Skip; spacecraft pipeline, no condensation use case |
| Render/composite/firefly cleanup | Part 4 | PARTIAL | Per-asset audit/optimization reports + camera match; no beauty composite stage | Skip |

## Watchlist trending

- Actionable table (`bin/trend_watchlist.py`, run with the extracted
  tool names): no matches. Script output: "No extracted tools
  reappeared on the watchlist this run."
- Watch-index files (manual grep of every
  `tooling-watchlist-watch-index-*.md` for droplet, condensation,
  fireflies, scatter-on): no matches. The soda-can series rows in W9
  are this same series continuing, annotated as seen-again on the
  part 3 row, not a trending reappearance of an older tool.
- New watchlist addition: 1 WATCH row (soda-can condensation droplet
  scatter + render/composite/firefly stage, Ryan King Part 4,
  DEPTH-LIMITED, recheck captions) in W9 with detail in D9. Header
  counts updated: 508 rows, 476 WATCH.

## Gap recommendations

1. Recheck part 4 captions on the 2027-01-03 run before any download:
   parts 2 and 3 both yielded full ASR a day after upload, and the
   scatter mechanism plus firefly fix are exactly the parameters a
   FULL audit needs. Next step: captions fetch first, download only
   if still blocked.
2. No repo action from this video alone. If a beauty-render stage is
   ever added for Aegis marketing shots, the droplet/IOR/firefly
   sequence is the reference; until then it stays WATCH.

## Explicit non-goals

- Construction Robot Course (advertised chapter + pinned comment):
  a paid course pitch, not a demonstrated workflow; skipped, no price
  stated.
- Soda-can project files on six storefronts: purchase links only,
  nothing to extract; skipped.
- Parts 2 and 3 reappearing in the window: already audited at FULL
  depth; not re-audited, not trending.

## skill_library artifacts

- No new or expanded skill this run: the only new audit is
  DEPTH-LIMITED with no extractable parameters, and per the skill it
  stays in the daily report only rather than padding
  `skills/procgen-worlds/blender-soda-can-product-modeling/`. That
  skill gets its part 4 expansion when captions or frames land.
- This report published to `docs/scout-reports/have-vs-need-2027-01-02.md`
  with the index row added; watchlist mirror synced.
