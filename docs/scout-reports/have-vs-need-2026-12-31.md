# Video tooling scout: have-vs-need, 2026-12-31

Run: daily video-tooling-scout, scheduled 08:18 EST, 2026-12-31. Depth-escalation
mode: `pre-approved`, max 2 media downloads per run (Ehsan 2026-09-27).
Window: last 2 days of posts. No live browser anywhere in this loop.
Report location note: this run's report lives in the goal workspace
(`hidden_files/scout-2026-12-31/`); the public copy is published to
skill_library `docs/scout-reports/`, per the skill's step 8. The task body's
`~/workspace/your_files/` path is stale under the goal workspace rules.

## Gap alerts

**None this run.** No extracted tool matches a P1/P2 row in
`references/p1-gaps.md` by keyword or by meaning. Adjacent items, stated so
they are not mistaken for gap fills:

- The cylindrical label UV unwrap (below) touches the word UV in the 2d3d
  production-conversion P1 gap (retopo, UV, rig, LOD, compression), but it
  is a manual seam-and-straighten pass on an already-clean subdivision
  prop: no retopology of a generated mesh, no rig, no LOD, no compression.
  It fills no gap.
- The brushed-chrome material touches Aegis's inventory NEED for a PBR
  texture/material import policy, but a purchased procedural material with
  two tuned values is not a policy or a validation gate. It fills no gap.

## Videos scanned

- Reddit (`bin/scan_videos.py 2`): 0 video posts kept from 23 configured
  subreddits (min score 20), and coverage failed entirely, same as
  2026-12-30. Arctic Shift returned HTTP 500 for all 23 subs; PullPush
  returned HTTP 429 on the first sub (unity) and was skipped as
  rate-limited for the other 22. Per the skill, a 429 provider is not
  called again that run and the scan was not re-fired. This zero is NOT a
  verified quiet window; Reddit coverage for this run is absent, not
  empty. `served_by` is empty, `providers_rate_limited` is `["pullpush"]`.
- YouTube (`bin/scan_youtube.py 2`, 11 channels): first scan failed on
  every channel with SSL CERTIFICATE_VERIFY_FAILED (egress CA rotated
  again). Per the skill, the current CA from
  `/usr/local/share/ca-certificates/hatch-egress-ca.crt` was appended to
  the certifi bundle of the venv that runs yt-dlp
  (`~/workspace/skills/video-summarizer/.venv`), and the scan was run once
  more. The re-scan recovered: 3 videos, 0 warnings. The YouTube source
  is NOT down.
- Total scanned: 3 videos (0 Reddit + 3 YouTube). Deeply analyzed: 1 new
  video. The other two were already audited 2026-12-30 and are not
  re-audited: "Part 1: Soda Can Product Animation" (`-NeMAiF0EUY`,
  uploaded 2026-12-30) and "Blender Modeling Just Got CRAZY..."
  (`ysw0F_mb3EM`, MeshWorks, uploaded 2026-12-29). Their reappearance is
  the same posts still inside the 2-day window, not a trending signal.
- Depth escalation: 0 downloads attempted, 0 succeeded, 0 skipped. The
  new video yielded full ASR captions, so the pre-approved allowance of
  2 was not needed. No approval gate was hit anywhere in this run.

## Deeply analyzed videos

## 1. "Part 2: Soda Can Product Animation (Blender Tutorial)" (Ryan King Art)

Source: https://www.youtube.com/watch?v=ZVh2s2MI9R8 | 1255 s (20:55) |
YouTube channel scan (RyanKingArt), uploaded 2026-12-31, 106 views at
scan, 107 views / 25 likes / 3 comments at metadata fetch. Evidence read
firsthand: full ASR captions (710 segments, track `en/asr`), description
with chapters (0:40 Kitchen Course, 1:38 Lighting, 4:16 Materials, 7:02
UV Unwrap, 12:00 Make Label, 20:37 Closing), and all 3 comments (no
technique gems; one pinned course link, one follower comment, one creator
reply). ASR spellings are unreliable ("Vicendo" for the Vincendo font in
the description; "track two" for Track To); the description is the
authority for names. Part 1 (modeling) was audited 2026-12-30; parts 3 to
5 (finish label and render it onto the can, droplets/render/composite,
spin animation) are announced, unpublished at scan.

Tools used: Blender (version not stated), Cycles, Poly Haven climbing
gym HDRI (free, description link https://polyhaven.com/a/climbing_gym;
part 1 locked it at 1K HDR), the creator's Ultimate Blender Procedural
Material Pack via the Asset Browser (brushed chrome material; also sold
singly on Gumroad, and a free metal tutorial is linked; no price stated
in this video), Node Wrangler (Ctrl+T), Vincendo Italic font (free,
1001fonts.com, per description), Pixabay label icons and Source Sans Pro
fonts listed in the description for later label work (not used yet in
this part). Project files sold via Gumroad, Patreon, Superhive, CGTrader,
BlendSwap, TurboSquid (Fab "Coming Soon"); no price stated.

This audit reconstructs the exact workflow shown in the video, step by
step, so another agent can follow the same process. Every phase has three
parts: **Do** (the action), **Check** (how the human verifies it), and
**Why** (the principle). The video's core method is: light the hero prop
with an HDRI chosen for its reflections plus Track-To area/rim lights
judged against a throwaway metallic material, swap in the real procedural
metal, then make the label UV a perfect rectangle (back seam, Follow
Active Quads, Subsurf UV Smooth = All) and author the label itself as
emission geometry in a second Blender file under Standard color
management, sized from the exported UV layout.

### Phase 1: HDRI environment, Cycles, and color management

**Do**
1. World Properties, Surface, Color dot, Environment Texture, open the
   Poly Haven climbing gym HDRI.
2. Rendered viewport, Cycles ("we're going for a realistic render").
3. Color Management: View Transform = Filmic, Look = Very High Contrast.
4. Film tab: Transparent on, so the HDRI lights and reflects but is not
   visible in the background.

**Check**
- The HDRI's vertical light strips read as lines down the can sides:
  "I really like these lines here. It makes the material look pretty
  nice."

**Why**
The environment is chosen for reflection shape on a metal cylinder, not
for background. Transparent film decouples lighting from backdrop, so
the composite background (part 4, announced) stays a separate decision.

### Phase 2: Throwaway metallic material, then Track-To area and rim lights

**Do**
1. Add a basic material to the can: gray, metallic up, roughness down.
   Explicitly temporary: "just for right now so we can kind of get the
   lighting right."
2. Front view, Add, Light, Area. Move up, scale down, side view rotate,
   top view rotate, position to the side of the can.
3. Constraints, add Track To, eyedropper target = the can. Now the light
   can be orbited and always points at the can.
4. Duplicate the light to the back, scale up along Z for a rim strip;
   duplicate again to the other side and turn that rim light's power
   down to 2 ("so it's not quite as bright"). Main light power is not
   stated.

**Check**
- Orbit the main light until a bright reflection sits on the can side;
  rim lights separate the silhouette from the background.
- "If you want to adjust the lights later, we can, but for now, I'll just
  keep them how they are": lighting is provisional until the real
  material lands.

**Why**
Judge lighting against a neutral metal before the hero material exists,
so material tuning does not chase lighting errors. Track To turns light
placement into a one-variable orbit instead of position-plus-rotation.

### Phase 3: Brushed chrome from the asset library, camera, label slot

**Do**
1. Delete the throwaway material. Asset Browser, search "brushed", drag
   the brushed chrome material onto the can.
2. Add a camera, Ctrl+Alt+Numpad 0 to bring it to the current view, focal
   length 100 ("zooms everything in and makes things look a bit more
   flat"), move the camera out.
3. Select all three objects (can, tab, rivet), Ctrl+A, Apply Scale.
4. Material values: scale 40, base color hex C6C6C6, roughness value 0.7
   (creator's words: "play around with this roughness value to make it
   more rough and more shiny... make this value a 0.7, so it's a little
   bit more shiny"; direction as stated, not reinterpreted). Brush
   rotation and clear coat left at defaults.
5. Label material slot: Edit Mode, face select, Alt+click and
   Shift+Alt+click the label loops top to bottom, add material slot,
   name it "can label", Assign, set a placeholder dark blue.

**Check**
- Brushed texture reads on the can top, where the metal will actually be
  visible; the label area will be covered by the label texture.
- Apply Scale before judging material scale 40, so the procedural scale
  is in world units, not object-scale units.

**Why**
A library material with three tuned numbers beats hand-building brushed
metal per project. The 100 mm camera flattens perspective for a product
read. Placeholder color makes the label region legible before its texture
exists.

### Phase 4: Back seam, angle-based unwrap, rectangle straightening

**Do**
1. Go to the back of the can: "the back is going to be less visible, so
   it's a better place to add seams." Edge-select the full vertical edge
   column through the label region, U, Mark Seam.
2. Deselect, click "can label" material, Select, U, Unwrap (angle based).
3. UV Editing workspace: the island is rounded; the goal is a straight
   rectangle. Rotate and move the island so one corner is straight.
4. Straighten that corner's edges exactly: select two vertices (then each
   edge), S, constrain axis with mouse wheel, type 0, Enter. Repeat for
   all four edges so they are perfectly horizontal/vertical.
5. Face select, A (select all), Shift+click the straightened face last
   so it is the active face, right-click (W in his right-click-select
   setup), Follow Active Quads. Every quad straightens to the active
   face.
6. Scale the island down into the UV corner, set pivot to 2D Cursor at
   that corner, scale up from the corner to fill the UV space.

**Check**
- Zoomed out, all UVs are "perfectly straight"; the island is a
  rectangle that a flat label image can map onto without distortion
  along its length.

**Why**
A cylindrical label is a rectangle wrapped once: one hidden seam at the
back, and a rectangular island, makes label authoring a flat-design
problem. Follow Active Quads propagates one hand-straightened face across
the whole grid instead of straightening every loop.

### Phase 5: UV grid stretch check and the Subsurf UV Smooth fix

**Do**
1. Shading workspace, can label material, Shift+A Image Texture, Color
   to Base Color, New, Generated Type = UV Grid. Inspect in rendered or
   material preview.
2. Finding: mild stretch at the top curve (acceptable, "this here is
   just going to be like a gradient color, so you're not going to notice
   that it's stretched"), but a big problem at the seam: text there
   would round over.
3. Cause and fix: the Subdivision Surface modifier. Disabling it fixes
   the seam but loses smoothing; instead, with Subsurf enabled, Advanced,
   UV Smooth = All. "Even though we have a seam there, it's going to
   make it flat and not stretch it."
4. Delete the UV grid image; it was test-only.

**Check**
- Grid squares stay square across the seam after the fix; remaining
  stretch is only where the label art is a gradient.

**Why**
Verify UVs with a generated grid before authoring art on them. The seam
defect is a modifier setting (UV smoothing across the seam), not a UV
layout error, so the fix is one dropdown, not a re-unwrap. Named failure
mode: subdivision UV smoothing rounds texture across seams; fix is UV
Smooth = All for label-type islands.

### Phase 6: Export the UV layout as the label-authoring template

**Do**
1. Edit Mode, vertex select, label faces selected and nothing else, UV
   menu, Export UV Layout, PNG.
2. Save the can file, close it. Open the exported UV image to confirm
   the rectangle and its scale.

**Check**
- The exported PNG is the contract between the two files: "we can use
  this to make sure that we're getting the scale accurate."

**Why**
The label is authored in a separate file (next phase) so its scene,
camera, and color management can be a flat texture rig, while the UV
layout PNG carries exact aspect and scale across.

### Phase 7: Second Blender file as a flat label-design rig

**Do**
1. New file, delete everything, save as "soda can label". Top view (7),
   drag in the UV layout image as reference, rotate 90 degrees so the
   label reads upright instead of sideways, center it.
2. Add camera, Object Data Properties, Type = Orthographic (no
   perspective; reference images are visible in orthographic view by
   default). Shift-drag Orthographic Scale for fine adjustment.
3. Output Properties resolution: drag to match the reference aspect
   ratio, scaling reference and resolution alternately, pivot = 3D
   Cursor at a corner for corner-anchored scaling. "I'm not concerned
   with getting it perfectly exact. I just want to get pretty close."
4. Delete the reference image. Raise resolution percentage to 150 to get
   a higher-resolution texture without changing aspect. Save.

**Check**
- Camera frame corners sit on the UV rectangle corners, zoomed in;
  resolution aspect matches the UV layout aspect.

**Why**
Orthographic camera plus matched aspect turns a Blender scene into a 2D
design canvas whose render is the label texture. Percentage scaling
raises texture resolution while preserving the aspect contract.

### Phase 8: Gradient background plane under Standard color management

**Do**
1. Add a plane, scale to fill the frame, pivot back to Median Point.
2. Shading: Emission shader to Surface, delete Principled. Ctrl+B camera
   boundary so only the camera view shows.
3. Color Management: View Transform = Standard, Look = None. "I
   basically don't want to have any like the filmic color management or
   AGX. I just want it to be standard because this is just a texture.
   It's a color texture."
4. Gradient Texture into Emission Color; Node Wrangler enabled in
   preferences, Ctrl+T adds Texture Coordinate and Mapping; Mapping Z
   rotation = -90 degrees (black at bottom, white at top).
5. ColorRamp after the gradient, stops dragged together for contrast;
   stops colored red hex E52924 and blue hex 2D31FF, pink/purple blend
   in the middle. Scale the plane to move the blend.
6. Overlays off (grid, floor, axes) in both workspaces.

**Check**
- Rendered view shows only the gradient in frame; colors are the exact
  hex values because Standard transform does not filmic-shift them.

**Why**
Emission plus Standard transform makes the render a literal color
texture: what you pick is what lands on the can. Filmic/AgX belong to
the beauty render (part 1's scene), never to texture authoring.

### Phase 9: Text logo with offset shadow duplicates

**Do**
1. Add Text object, scale down, Text settings, Font, Regular, open
   Vincendo Italic (free from 1001fonts.com per description).
2. Type "blend"; duplicate the object, type "fizz": fake brand
   "Blendfizz", a nod to Blender. Separate objects because materials
   differ: "blend" emission fully white, "fizz" emission orange hex
   FF5400 (Blender logo orange).
3. Shadow: select both, Shift+D duplicate, move down, new emission
   material fully black. Rename materials text black / text orange /
   text white.
4. Parenting: select all text objects, Shift+click the main logo last,
   Ctrl+P, Object (Keep Transform), so the whole logo moves as one.
5. Flavor line: duplicate the pair, scale down, edit text to "berry
   flavor" in both the white and shadow copies, parent shadow to the
   white text the same way. Placement judged against reference images of
   real soda cans.
6. Save. Part 3 (announced): finish the label, render it, apply it to
   the can.

**Check**
- Logo reads white/orange over the gradient with a black offset shadow;
  moving the parent moves every piece together.

**Why**
Text objects keep the logo editable until render; emission materials
keep colors exact; duplicated black copies are the drop shadow, parented
so layout stays one-object. Inventing a fake brand avoids trademark art
while following real-can layout conventions from references.

### The human method, distilled

1. Light against a throwaway neutral metal; swap in the hero material
   only after lighting reads right.
2. Choose the HDRI for reflection shape on the product, and hide it with
   transparent film.
3. Track To constraints turn light placement into orbiting; rim lights
   are scaled strips, one dimmed to power 2.
4. Apply object scale before judging procedural material scale.
5. Put the UV seam where the camera will not look (the back), and make
   the island a rectangle with Follow Active Quads from one
   hand-straightened active face.
6. Prove UVs with a generated UV grid before authoring art; know the
   Subsurf UV Smooth = All fix for seam rounding.
7. Export the UV layout as the aspect contract, then author the texture
   in a second file: orthographic camera, emission materials, Standard
   color management, exact hex colors.
8. "Pretty close" on aspect and scale, exact on color values and seam
   placement: precision is spent where the render shows it.

**Depth status:** FULL (full ASR captions, description chapters and
resource links, all 3 comments mined, no technique gems in comments).
Parts 3 to 5 pending publication; extend when they land.

## Watchlist trending

- Actionable table (`bin/trend_watchlist.py`, 9 extracted tool names):
  "No extracted tools reappeared on the watchlist this run." Verified:
  no genuine match among the 32 actionable rows.
- Watch-index files (manual grep of every
  `tooling-watchlist-watch-index-*.md`): one genuine reappearance. The
  soda-can series row (2026-12-30, W9, "Soda-can real-world-scale sub-D
  prop modeling (Ryan King Part 1)") continues with Part 2 today;
  annotated "seen again 2026-12-31" on that row, and Part 2's new stage
  gets its own row below. The climbing gym HDRI and brushed chrome were
  named in Part 1's detail entry as locked series resources and are now
  actually used; they have no separate rows, so no separate annotation.
  Generic HDRI/gradient/label token hits in older eras are different
  workflows, not reappearances, and were not annotated.

New watchlist addition (WATCH, W9/D9): "Soda-can lighting/materials/UV +
label-in-Blender stage (Ryan King Part 2)" with detail entry. Counts
updated: 506 rows total (32 actionable, 474 WATCH), D9/W9 at 13.

## Per-repo have-vs-need

### Aegis (primary)

| Tool/stage | Found in | Status | Repo evidence | Recommendation |
| --- | --- | --- | --- | --- |
| HDRI + Cycles product lighting, transparent film | Soda Can Part 2 | NEED | Review multi-view render QA exists (`review/`); no Cycles product-lighting stage in inventory | Watchlist; only if hero-prop marketing renders are ever staffed |
| Track-To area/rim light rig | Soda Can Part 2 | NEED | No lighting rig in foundry inventory | Skip; product-viz, not foundry output |
| Brushed chrome procedural material (scale 40, C6C6C6, roughness 0.7) | Soda Can Part 2 | NEED | Inventory NEED: no PBR material import policy or validation gate | Skip purchase; a material is not a policy |
| Follow Active Quads rectangle UV straightening | Soda Can Part 2 | PARTIAL | UV unwrapping via xatlas (`runtime/uv_xatlas`); no manual rectangle-straighten stage | Backlog; cylindrical label-type islands are the case xatlas handles worst |
| Subsurf UV Smooth = All seam fix | Soda Can Part 2 | NEED | No subdivision UV-smoothing check in inventory | Backlog as a QA check wherever subdivision meshes carry label textures |
| UV grid stretch verification | Soda Can Part 2 | PARTIAL | Automated QA gates (`runtime/qa`) exist; no UV-stretch grid check evidenced | Backlog; cheap generated-texture gate |
| Label authoring in second .blend (ortho camera, emission, Standard) | Soda Can Part 2 | NEED | Intake is concept-to-input generation (`intake/`); no texture-authoring rig | Watchlist; pattern transfers to decal/label textures |

### 2d3d

| Tool/stage | Found in | Status | Repo evidence | Recommendation |
| --- | --- | --- | --- | --- |
| HDRI + Cycles product lighting | Soda Can Part 2 | NEED | Reference reconstruction and projection painting are the art pipeline; no product lighting | Skip |
| Track-To area/rim light rig | Soda Can Part 2 | NEED | No equivalent in inventory | Skip |
| Brushed chrome procedural material | Soda Can Part 2 | PARTIAL | Procedural texture generators (`pipeline/proc/make_textures.py`, seeded) | Watchlist; values noted, no purchase |
| Follow Active Quads rectangle UV | Soda Can Part 2 | NEED | Production-conversion stage (retopo/UV/rig/LOD) is a verified NEED | Backlog inside that stage; manual rectangle UV for cylindrical props |
| Subsurf UV Smooth = All | Soda Can Part 2 | NEED | No subdivision label-texture check evidenced | Backlog with production-conversion |
| UV grid stretch verification | Soda Can Part 2 | PARTIAL | 198 QA gates and manifest/provenance acceptance exist; no UV-stretch gate evidenced | Backlog; fits the existing gate culture |
| Label-in-Blender texture authoring | Soda Can Part 2 | PARTIAL | Procedural textures and pixelize/installer with manifest exist; no ortho-camera emission texture rig | Watchlist; Standard-transform rule is the transferable part |

### Desktop City

| Tool/stage | Found in | Status | Repo evidence | Recommendation |
| --- | --- | --- | --- | --- |
| HDRI + Cycles product lighting | Soda Can Part 2 | NEED | Headless Blender sprite render (`tools/gen_iso_sprites.py` etc.); no HDRI product stage | Skip; fixed-view sprites do not need it |
| Track-To area/rim light rig | Soda Can Part 2 | NEED | No equivalent; sprite lighting is pipeline-fixed | Skip |
| Brushed chrome procedural material | Soda Can Part 2 | PARTIAL | Procedural authoring family (`tools/procedural_art.py`, facade/street kits) | Watchlist only |
| Follow Active Quads rectangle UV | Soda Can Part 2 | NEED | By design: no retopology/UV imposed on static buildings (PRD 17.1) | Skip; correct absence |
| Subsurf UV Smooth = All | Soda Can Part 2 | NEED | No subdivision label textures in sprite path | Skip |
| UV grid stretch verification | Soda Can Part 2 | PARTIAL | Asset measurement and QA gates exist (`tools/measure_*`, `qa_*`); no UV-grid check | Watchlist |
| Label-in-Blender texture authoring | Soda Can Part 2 | PARTIAL | Procedural art and sprite contract/standards exist; no emission texture rig | Watchlist; signage/label sprites are the only plausible use |

### Solarempire

| Tool/stage | Found in | Status | Repo evidence | Recommendation |
| --- | --- | --- | --- | --- |
| HDRI + Cycles product lighting | Soda Can Part 2 | NEED | Blender render stage exists (`assetpipe/blender/` render, camera_match); no HDRI product lighting evidenced | Watchlist; ship hero renders only |
| Track-To area/rim light rig | Soda Can Part 2 | NEED | No lighting rig in inventory | Skip |
| Brushed chrome procedural material | Soda Can Part 2 | PARTIAL | Texture stage exists; concept PNG is visual authority, Meshy GLB is bake source | Watchlist; do not override concept authority with a stock material |
| Follow Active Quads rectangle UV | Soda Can Part 2 | PARTIAL | UV stage exists (`stages/`, `assetpipe/blender/uv`); rectangle-straighten for cylindrical labels not evidenced | Backlog; hull markings/labels are the use case |
| Subsurf UV Smooth = All | Soda Can Part 2 | NEED | No subdivision UV-smoothing check evidenced | Backlog as a stage check |
| UV grid stretch verification | Soda Can Part 2 | PARTIAL | Per-asset audit and optimization reports with measured figures exist; no UV-stretch metric evidenced | Backlog; add stretch figure to audit report |
| Label-in-Blender texture authoring | Soda Can Part 2 | PARTIAL | Texture stage and per-class export profiles exist; no second-file emission rig | Watchlist; Standard-transform rule transfers |

## Gap recommendations

1. **Subsurf UV Smooth = All as a named check** (Aegis, 2d3d,
   Solarempire): wherever a subdivision mesh carries a label/decal
   texture across a seam, the default UV smoothing rounds the texture.
   Next step: add the setting to the production-conversion checklist
   (2d3d) and the Solarempire UV stage notes; one dropdown, named failure
   mode.
2. **UV grid stretch verification as a QA gate** (all repos with UV
   stages): generated UV grid, inspect seam and pole stretch before art
   is authored. Next step: prototype as a render-and-measure check in
   Solarempire's audit report, where measured figures already live.
3. **Standard color management for texture authoring** (2d3d, Desktop
   City, Solarempire): any Blender scene whose render becomes a texture
   uses Standard transform and emission materials, never Filmic/AgX, so
   hex colors land exact. Next step: one line in each pipeline's texture
   stage docs; audit existing procedural texture outputs for transform
   drift.
4. **Follow Active Quads rectangle UV for cylindrical label islands**
   (2d3d production-conversion, Solarempire): back seam plus one
   straightened active face. Next step: record as the manual fallback
   when automatic unwrap (xatlas) distorts a label island.

## Explicit non-goals

- Ultimate Material Pack / brushed chrome purchase: skipped, no price
  stated and no repo needs a stock metal material; values recorded.
- Track-To product light rig and 100 mm product camera: skipped for all
  repos, product-viz presentation, not pipeline output.
- Kitchen Interior course and project-file sales links: distribution,
  not tooling.
- Fake-brand text logo itself: skipped as art; the emission/parenting
  technique is what was extracted.

## skill_library artifacts

- Expanded `skills/procgen-worlds/blender-soda-can-product-modeling/`
  with Part 2 phases (same series, same workflow; no new skill, no count
  change). Category unchanged: procgen-worlds.
- This report at `docs/scout-reports/have-vs-need-2026-12-31.md`, index
  row added.
- Watchlist rows synced to the repo mirror
  `video-tooling-scout/references/tooling-watchlist.md`.
