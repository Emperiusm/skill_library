# Tooling watchlist

Index of every tool and stage the scout has seen: 508 rows first seen 2026-09-27 to 2027-01-02. This file holds the 32 actionable rows (30 BACKLOGGED, 1 SKIPPED, 1 ADOPTED) and the rules. The 476 WATCH rows live in the per-era watch-index files under Detail Files, so this file stays readable whole. Tool names are shortened in every index row; the full name, source, parameters and reasoning are in the detail file named in the Detail column. Detail entries state price, version and roadmap claims as of their first-seen date unless a later reappearance updates them.

How to use it:
- Before adding a tool, check the table below and grep every watch-index file for its name and keywords, then open the detail entry for any near-match. Short names hide real distinctions (Flux Klein 9B/4B is not FLUX 3 Klein; Krea 2 and MiniMax H3 rows are different workflows).
- The Note column gives the reason for BACKLOGGED rows; other rows carry a short distinguishing note only when the short name needs one, plus the two most recent genuine reappearance dates. Do not record false token-overlap matches, re-scans of the same post or pattern-only matches. Add every genuine reappearance to the detail entry; prune its index row to the two most recent genuine dates.
- `bin/trend_watchlist.py` matches the Tool column by token overlap, but it reads only this file, so it annotates only the actionable rows below and can hit several of them for one extracted tool: verify each match is genuine before keeping its seen-again tag, and delete the tag when it is not, without annotating why. For WATCH rows, do the same check by grepping the watch-index files and annotate genuine reappearances there by hand. The script rewrites this file with spaces around the pipes; keep it small by keeping WATCH rows in the watch-index files, never by deleting rows.
- Put a new BACKLOGGED row at the end of the BACKLOGGED block below, a SKIPPED, ADOPTED or SUPERSEDED row after that block, and a new WATCH row at the end of the current watch-index file (W9). When a status changes, move the row between this table and its era watch-index file and update the detail entry; never delete a row. Keep five columns, with no pipe characters inside cells. Status is WATCH, BACKLOGGED, ADOPTED, SUPERSEDED or SKIPPED.
- Entries first seen after 2026-12-12 get their detail entry in D9, not D8, and a WATCH row among them goes in watch-index W9, not W8. Name each new detail and watch-index file for its first-seen date range, start the next pair before either reaches 40,000 bytes, list both under Detail Files with their entry counts, and make the new watch-index the current one named above. Whenever a row is added or moves between this table and a watch-index file, update the row counts and first-seen date range in the opening paragraph and the counts under Detail Files to match.

## Actionable rows

| Date | Tool / stage | Detail | Status | Note |
| --- | --- | --- | --- | --- |
| 2026-09-27 | Auto-rig + animation retarget stage | D1 | BACKLOGGED | P1: audit-verified rig/retarget gap in trellis-pipe; recommend runtime/rig stage |
| 2026-09-27 | Procedural construction shader | D1 | BACKLOGGED | UE material functions first; foundry stage later |
| 2026-09-27 | Deterministic-vs-learned bot eval harness | D1 | BACKLOGGED | first real milestone candidate for the ai service |
| 2026-09-27 | Nano Banana-class image edit in intake/ | D1 | BACKLOGGED | define intake image stage as model-swappable; seen again 2026-11-21 |
| 2026-09-27 | MCP servers driving Blender/Unreal | D1 | BACKLOGGED | P2: spike Blender MCP behind review stage; agents iterate visually; seen again 2026-11-16; seen again 2026-11-26 |
| 2026-09-27 | Planer-class mesh refinement | D1 | BACKLOGGED | P1: fits between weld and qa in trellis-pipe |
| 2026-09-27 | Intelligent frame extraction w/ quality… | D1 | BACKLOGGED | front door if intake ever accepts video |
| 2026-09-27 | Mesh compression recipe | D1 | BACKLOGGED | P1: adopt as foundry output standard; answers perf-budget gap |
| 2026-09-27 | Virtual texturing w/ GPU feedback rendering | D1 | BACKLOGGED | pairs with mesh compression; only if scenes get large |
| 2026-09-27 | Agentic cinematic from game source | D1 | BACKLOGGED | validates MCP bet; review-stage cinematic artifact |
| 2026-09-28 | konte | D1 | BACKLOGGED | P1 acceptance-spec near-hit and P2 agentic-DCC prior art; wrap, never replace |
| 2026-09-28 | Tripo Smart Mesh P2.0 | D1 | BACKLOGGED | partial answer to P1 rig gap; clean 4-view turnaround required; seen again 2026-12-03 |
| 2026-10-03 | HBLink | D1 | BACKLOGGED | technique-transfer candidate for foundry caching |
| 2026-10-03 | comfyui-minimax-h3-studio | D1 | BACKLOGGED | SAM3 color-inversion character swap; describe the finished result |
| 2026-10-03 | Per-shot lock lists + 4-agent QC crew for… | D1 | BACKLOGGED | practice evidence for P1 acceptance-spec gap |
| 2026-10-05 | OmniChar/.char portable character format +… | D1 | BACKLOGGED | scored-identity template for P1 AI-vendor acceptance-spec gap; GPL-3.0 |
| 2026-10-07 | Constraint-driven "fake simulation" rigging | D2 | BACKLOGGED | manual fake cloth/jiggle at zero sim cost; does not fill P1 rig gap |
| 2026-10-09 | MiniMax H3 no-masking character-swap LoRA… | D2 | BACKLOGGED | no-masking swap LoRA, 6GB VRAM; seed-dependent, poor facial likeness; seen again 2026-11-08 |
| 2026-10-16 | RefMod | D2 | BACKLOGGED | identity without LoRA training; P1 acceptance-spec evidence; seen again 2026-11-05; seen again 2026-11-08 |
| 2026-10-23 | SyncTile MiniMax H3 single-trajectory… | D3 | BACKLOGGED | single-trajectory long video, no tile seams or clip chaining; seen again 2026-11-18 |
| 2026-10-25 | MiniMax H3 Chain Director V1.0 | D3 | BACKLOGGED | multi-segment Director node; identity/props drift across segments; seen again 2026-11-11 |
| 2026-10-27 | 2x2 storyboard-grid reference prompting for… | D3 | BACKLOGGED | grid reference beats prompt-only and first/last-frame for complex scenes |
| 2026-10-29 | MiniMax H3 Face Refiner workflow | D3 | BACKLOGGED | face isolation plus second sampling stage, 6GB VRAM |
| 2026-11-08 | h3-motion-transfer agent skill | D4 | BACKLOGGED | agentic-video pattern; compare with konte |
| 2026-11-09 | Gauntlet-Loop | D5 | BACKLOGGED | acceptance-record pattern for P1 AI-vendor acceptance-spec gap |
| 2026-11-10 | Bots-as-tests automated playtest | D5 | BACKLOGGED | 2d3d already has this; Aegis, Desktop City, Solarempire do not |
| 2026-11-11 | GEM-X markerless motion capture ->… | D5 | BACKLOGGED | P1 rig/retarget gap meaning-match; code not public |
| 2026-11-13 | triXope ComfyUI nodes for MiniMax H3… | D5 | BACKLOGGED | script-to-screen H3 automation; cross-shot context in one node; seen again 2026-11-14 |
| 2026-11-13 | three.ez/simplify-geometry + LOD Editor | D5 | BACKLOGGED | P1 per-asset perf-budget evidence: error-budget LOD thresholds; seen again 2026-11-14 |
| 2026-11-19 | H3MD multi-person character swap | D6 | BACKLOGGED | multi-person swap, SAM3.1 identity tracking; first seen at 0.5, 0.6 on 2026-11-23; seen again 2026-11-23 |
| 2026-09-30 | LoL model ripping pipeline | D1 | SKIPPED | IP-sensitive; conversion pattern noted, not adoptable |
| 2026-10-31 | Terrain3D v1.1.0 | D4 | ADOPTED | Valkyrie terrain system; v1.1.0 tessellation watch |

## Detail Files

One line per era: the watch-index file holds that era's WATCH rows, the detail file holds the full entry behind every row of the era (actionable rows included). Open either with `muse.read` when a row's Detail column names its era, or grep the watch-index files for a tool name before adding it. D3 and D6 detail files summarise each entry and point to subject detail files for the full text.

- D1/W1, first seen 2026-09-27 to 2026-10-05: `tooling-watchlist-watch-index-w1-2026-09-27-to-2026-10-05.md` (48 WATCH rows); `tooling-watchlist-detail-2026-09-27-to-2026-10-05.md` (65 entries).
- D2/W2, first seen 2026-10-06 to 2026-10-21: `tooling-watchlist-watch-index-w2-2026-10-06-to-2026-10-21.md` (59 WATCH rows); `tooling-watchlist-detail-2026-10-06-to-2026-10-21.md` (62 entries).
- D3/W3, first seen 2026-10-22 to 2026-10-29: `tooling-watchlist-watch-index-w3-2026-10-22-to-2026-10-29.md` (58 WATCH rows); `tooling-watchlist-detail-2026-10-22-to-2026-10-29.md` (62 entries).
- D4/W4, first seen 2026-10-30 to 2026-11-08: `tooling-watchlist-watch-index-w4-2026-10-30-to-2026-11-08.md` (59 WATCH rows); `tooling-watchlist-detail-2026-10-30-to-2026-11-08.md` (61 entries).
- D5/W5, first seen 2026-11-09 to 2026-11-16: `tooling-watchlist-watch-index-w5-2026-11-09-to-2026-11-16.md` (56 WATCH rows); `tooling-watchlist-detail-2026-11-09-to-2026-11-16.md` (61 entries).
- D6/W6, first seen 2026-11-17 to 2026-11-25: `tooling-watchlist-watch-index-w6-2026-11-17-to-2026-11-25.md` (64 WATCH rows); `tooling-watchlist-detail-2026-11-17-to-2026-11-25.md` (65 entries).
- D7/W7, first seen 2026-11-26 to 2026-12-04: `tooling-watchlist-watch-index-w7-2026-11-26-to-2026-12-04.md` (62 WATCH rows); `tooling-watchlist-detail-2026-11-26-to-2026-12-04.md` (62 entries).
- D8/W8, first seen 2026-12-05 to 2026-12-12: `tooling-watchlist-watch-index-w8-2026-12-05-to-2026-12-12.md` (57 WATCH rows); `tooling-watchlist-detail-2026-12-05-to-2026-12-12.md` (57 entries).
- D9/W9, first seen 2026-12-24 onward: `tooling-watchlist-watch-index-w9-2026-12-24.md` (15 WATCH rows); `tooling-watchlist-detail-2026-12-24.md` (15 entries).
