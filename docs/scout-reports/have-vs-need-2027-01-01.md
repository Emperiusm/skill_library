# Video tooling scout: have-vs-need, 2027-01-01

Run: daily video-tooling-scout, scheduled 08:18 EST, 2027-01-01. Depth-escalation
mode: `pre-approved`, max 2 media downloads per run (Ehsan 2026-09-27).
Window: last 2 days of posts. No live browser anywhere in this loop.
Report location note: this run's report lives in the goal workspace
(`hidden_files/scout-2027-01-01/`); the public copy is published to
skill_library `docs/scout-reports/`, per the skill's step 8. The task body's
`~/workspace/your_files/` path is stale under the goal workspace rules.

## Gap alerts

**None this run.** No extracted tool matches a P1/P2 row in
`references/p1-gaps.md` by keyword or by meaning. Adjacent items, stated so
they are not mistaken for gap fills:

- The UV-island rotate/flip and seam-in-gradient placement touch the word
  UV in the 2d3d production-conversion P1 gap (retopo, UV, rig, LOD,
  compression), but this is orientation correction on an already-clean
  rectangle island for a subdivision prop: no retopology, no rig, no LOD,
  no compression. It fills no gap.
- The clear-coat material finish (metallic 1, roughness 0.4, coat weight
  1, coat roughness 0.07) touches Aegis's inventory NEED for a PBR
  texture/material import policy, but four tuned values on one label
  material are not a policy or a validation gate. It fills no gap.
- The advertised sci-fi decal normal-map pack is a texture product pitch,
  not demonstrated in the workflow and not a rig, budget, validation, or
  conversion stage. It fills no gap.

## Videos scanned

- Reddit (`bin/scan_videos.py 2`): 0 video posts kept from 23 configured
  subreddits (min score 20), and coverage failed entirely, same as
  2026-12-30 and 2026-12-31. Arctic Shift returned HTTP 500 for all 23
  subs; PullPush returned HTTP 429 on the first sub (unity) and was
  skipped as rate-limited for the other 22. Per the skill, a 429 provider
  is not called again that run and the scan was not re-fired. This zero
  is NOT a verified quiet window; Reddit coverage for this run is absent,
  not empty. `served_by` is empty, `providers_rate_limited` is
  `["pullpush"]`.
- YouTube (`bin/scan_youtube.py 2`, 11 channels): first scan failed on
  every channel with SSL CERTIFICATE_VERIFY_FAILED (egress CA rotated
  again). Per the skill, the current CA from
  `/usr/local/share/ca-certificates/hatch-egress-ca.crt` was appended to
  the certifi bundle of the venv that runs yt-dlp
  (`~/workspace/skills/video-summarizer/.venv`), and the scan was run once
  more. The re-scan recovered: 3 videos, 0 warnings. The YouTube source
  is NOT down.
- Total scanned: 3 videos (0 Reddit + 3 YouTube). Deeply analyzed: 1 new
  video. The other two were already audited and are not re-audited:
  "Part 1: Soda Can Product Animation" (`-NeMAiF0EUY`, uploaded
  2026-12-30, audited 2026-12-30) and "Part 2: Soda Can Product Animation
  (Blender Tutorial)" (`ZVh2s2MI9R8`, uploaded 2026-12-31, audited
  2026-12-31). Their reappearance is the same posts still inside the
  2-day window, not a trending signal.
- Depth escalation: 0 downloads attempted, 0 succeeded, 0 skipped. The
  new video yielded full ASR captions, so the pre-approved allowance of
  2 was not needed. No approval gate was hit anywhere in this run.

## Deeply analyzed videos

## 1. "Part 3: Soda Can Product Animation (Blender Tutorial)" (Ryan King Art)

Source: https://www.youtube.com/watch?v=t68sLCqt88A | 1771 s (29:31) |
YouTube channel scan (RyanKingArt), uploaded 2027-01-01, 221 views at
scan, 259 views / 28 likes / 7 comments at metadata fetch. Evidence read
firsthand: full ASR captions (954 segments, track `en/asr`), description
with resource links, chapters (0:15 Can Label, 22:16 Add to Can, 24:53
Fix the Label, 26:06 Decal Normal Maps, 26:44 Fix the UV Map, 27:56
Improve Materials, 29:06 Closing), and all 7 comments (no technique
gems; one pinned decal-pack link, praise, creator replies). ASR spellings
are unreliable; the description is the authority for names. Parts 1
(modeling) and 2 (lighting/materials/UV/label start) were audited
2026-12-30 and 2026-12-31; part 4 (condensation droplets, final renders)
and part 5 (spin animation) are announced, unpublished at scan.

Tools used: Blender (version not stated), Cycles (label render at 10
samples), Import Images as Planes (emission shader option), Pixabay
label images (raspberry, registered-trademark, recycle, gluten-free,
barcode; description links), Vincendo Italic font (logo, from part 2),
Source Sans Pro fonts (semi-bold, thin, and black weights named in the
video; free, 1001fonts.com, per description), RGB Curves and Hue
Saturation Value nodes, the creator's brushed chrome material (top
pieces), and, advertised but not used in this workflow, the creator's
Sci-Fi Decal Normal Maps Texture Pack (50 decal normal maps, PNG and
JPEG versions; no price stated). Project files sold via Gumroad,
Patreon, Superhive, CGTrader, BlendSwap, TurboSquid (Fab "Coming Soon");
no price stated.

This audit reconstructs the exact workflow shown in the video, step by
step, so another agent can follow the same process. Every phase has three
parts: **Do** (the action), **Check** (how the human verifies it), and
**Why** (the principle). The video's core method is: finish the label as
editable emission geometry and text objects in the second Blender file
until it reads like a real can at wrap distance, render it to a PNG at
10 samples because everything is emission, apply it to the can, fix
orientation by rotating and flipping the UV island (scale -1) instead of
re-authoring art, iterate label size/position through a
render-overwrite-refresh loop between the two files, hide the seam in a
plain gradient band where texture repeat makes it invisible, and finish
the label material with metallic plus clear coat judged in rendered view.

### Phase 1: Slogan text and a gray backing shape traced around the logo letters

**Do**
1. Deepen the existing logo shadow offset slightly ("a little bit deeper
   shadow. I think this looks a little bit nicer").
2. Duplicate the two flavor-line text objects, scale down, edit the white
   copy to "the 3D artist's beverage of choice". Center it in Text
   settings (Data Properties, horizontal alignment = center) and reduce
   line spacing. Delete the old shadow copy, duplicate the new text,
   offset it down as the new shadow, assign the black text material.
3. Gray backing: add a plane at the 3D cursor, scale it down behind the
   logo, new emission material, gray hex 5B5759.
4. Shape the plane around the italic letterforms by hand: Ctrl+2
   subdivision, then raise the modifier level to 4 ("very round"); loop
   cuts dragged to sharpen edges, edge slide (double-tap G), Ctrl+B
   bevels on selected edge pairs, flatten the bottom by scaling to 0,
   delete faces where the backing must open around descenders (the B, the
   D, the N, the E are named), vertex nudges so the outline rises and
   falls around each letter. Repeat for all letters; the creator narrates
   it as continuing the same loop-cut/slide/delete-face pass.
5. Slogan backing: instead of tracing letters, one tilted square: select
   a face of the backing, duplicate it down, stretch edges, tilt via
   vertex select, loop cuts on both sides to sharpen.

**Check**
- The backing reads as one continuous gray ribbon around the logo in
  camera view; straight runs stay straight ("this here is all pretty
  straight, so I think I'll just keep that straight").
- Thickness judged by eye and thinned where it reads heavy.

**Why**
The label is still geometry, so a backing shape is modeled, not painted:
subdivision at level 4 plus supporting loop cuts gives a smooth
hand-traced outline with locally sharpened corners, the same
sharpen-by-loop-cut discipline as the can body in part 1, applied to flat
design. Text stays as text objects so copy and alignment remain editable
until the render.

### Phase 2: Berry art via Import Images as Planes, contrast and saturation nodes

**Do**
1. Add, Image, Mesh Plane; pick the Pixabay raspberry; shader =
   emission; Import Images as Planes. Scale down in camera view.
2. Duplicate the berry twice, rotate and scale each copy, three berries
   of varying sizes.
3. Brighten in the Shading workspace: add an RGB Curves node, pull the
   curve up at the top and down at the bottom for contrast ("make the
   colors more vivid"); add a Hue Saturation Value node, saturation up
   to 2 ("fully saturated").

**Check**
- "That just looks a bit nicer": judged in camera view against the
  gradient, no numeric target beyond saturation 2.

**Why**
Stock art enters the label at final color through emission, then two
nodes (curves for contrast shape, HSV for saturation amount) grade it to
match the saturated gradient instead of editing the source image.
Duplicated, rotated, rescaled copies fake variety from one asset.

### Phase 3: Technical copy as duplicated text objects, three font weights

**Do**
1. Duplicate an existing text object, change its font in Data Properties
   to Source Sans Pro semi-bold (the creator says "choose the thin one"
   then names semi-bold; ASR/description authority: Source Sans Pro from
   1001fonts.com). Type "12 fluid ounces, also 355 milliliters" (the
   standard 12 oz can size from reference images), scale down into a
   corner.
2. Duplicate-and-retype for each added line: "contains caffeine",
   "naturally flavored", plus Blender nods ("blend fizz, the 3D artist
   beverage of flavor" as narrated).
3. Registered mark: Add Image Mesh Plane (registered image, emission),
   scale way down beside the logo, lift on Z. Duplicate it as the white
   version, offset on Z, duplicate the material, disconnect the emission
   color, set emission and base color fully white. Note the join limit:
   Ctrl+J cannot join the text object and the mesh plane ("this is a
   text object and then this is like a mesh object, so it's a little bit
   different"), so they stay separate objects with two materials.

**Check**
- Copy density judged against real-can references: more small technical
  lines make the can read detailed ("I just want to add more information
  just so that the bottle looks more detailed").

**Why**
One duplicated text object is the template for every line: font, size,
and material inherit, only the string changes. Font weight is the
hierarchy system (semi-bold/thin for technical copy, black for headings,
Vincendo Italic reserved for the logo). Detail is faked with plausible
copy density, not accuracy.

### Phase 4: Nutrition label built from a reference, then parented as one group

**Do**
1. Add a plane for the panel. Bring a nutrition-label reference image
   found online into the scene as a drag-and-drop reference (top view),
   hide the gradient background (H) while placing it, scale the
   reference to the panel area.
2. Panel: edit the plane in wireframe, extrude and scale to inset the
   center, making a thin outer frame; delete the overlapping extra face
   (face select, delete faces). Outer material = white text material;
   inner face gets a new emission material, hex 8155FF as stated (the
   creator calls it a dark red/purple background; the hex is recorded as
   spoken, not reinterpreted), assigned via material slot Assign.
3. Rule bars: add a plane, squish it thin in wireframe, duplicate it
   down the panel at varying thicknesses (white bars; the creator notes
   real cans vary, white vs black). Box-select the middle bars in vertex
   select and scale them up to center.
4. Copy by the same duplicate-text method: "nutrition facts" in Source
   Sans Pro black (bold), "serving size" / "one can" thin, "calories"
   thick with "140", "amount per serving" thin, "percentage daily
   value", "0%" rows, a joke row "blender power" at "100%" / "100 g",
   legal line "not a significant source of saturated fat, trans fat,
   cholesterol, dietary fiber, vitamin D, calcium, iron, or potassium"
   (copied from reference images), "daily values are based on a 2,000
   calorie diet". The creator jump-cuts the repetitive middle: "this is
   pretty tedious. It's not really that hard. You just have to basically
   type everything in and duplicate the font."
5. Group it: hide the background, select everything, Shift+select the
   background piece last, Ctrl+P, Object (Keep Transform). Delete the
   reference image, Alt+H unhide. Now the whole label moves/scales as
   one. Leave extra space at the top because the can tapers there.

**Check**
- Material preview vs wireframe alternation: wireframe to place, material
  preview to judge. "It doesn't have to be exact to the reference. We're
  just kind of using it as a general guide."
- Moving the parent moves every piece; scaling the group is how label
  size is later tuned on the can.

**Why**
A reference image supplies layout truth (what rows exist, in what order)
while every element is rebuilt as editable geometry/text, so nothing is
traced pixel-for-pixel and joke rows can be inserted. Parenting to the
background converts dozens of objects into one layout unit before the
label ever meets the can. Named failure mode: extrude-inset leaves an
overlapping face that must be deleted or it z-fights in the render.

### Phase 5: Ingredients, company block, icons, barcode, seam space

**Do**
1. More duplicate-text lines: "ingredients" heading (thick), ingredient
   list mixing real and joke items (carbonated water, open source code,
   default cubes, salt, organic cane sugar, natural 3D flavor,
   procedural nodes, natural cranberry juice, caffeine, lots of love, as
   narrated), "best by 10/2027" (about 10 months out from recording),
   "Blendfizz beverage company", a fake address (25997 Blendworks
   Boulevard, Blend City BL 35677 as narrated), copyright line pasted
   from a symbol website into a text object ("copyright Blendfizz 2027";
   recorded about a week before 2027). Reduce line spacing where blocks
   read loose; scale blocks down because wrapped can text "really
   shouldn't be that big".
2. Lock the canvas: in the Outliner, turn off selectable for the
   background (and optionally the camera), so box-select grabs label
   elements only.
3. Icons: Shift+A, Image, Mesh Plane for the recycle icon (emission,
   Import Images as Planes), scale down, add "please recycle" text;
   convert the icon to white in Shading (disconnect emission color,
   emission and base color fully white). Repeat for the gluten-free
   icon, same white conversion; the creator notes base color white may
   be unnecessary if emission strength is all the way up.
4. Reserve seam space: leave a blank band where the UV seam will land
   ("if the material's the same, then that way there won't be any
   messing up the UVs").
5. Barcode: Add Image Mesh Plane (Pixabay barcode), scale down; add a
   white backing plane behind it (new emission material, fully white,
   named "barcode white", assigned after L-selecting the backing piece)
   so the barcode has even white margin instead of cutting off.
6. Final line "manufactured in blend layout" (narrated; a Blender nod).
   Save.

**Check**
- Overlapping planes glitch in one viewport mode and fix in material
  preview ("if two planes are overlapping each other, there can be some
  glitching"); judged in material preview, the mode that matches the
  render.
- Icon white conversion checked in Shading zoomed in.

**Why**
Real-label conventions (ingredients, best-by, company, address,
copyright, recycle/gluten-free marks, barcode with quiet-zone margin)
are the detail signal; each is one duplicated text object or one imported
plane. The selectable lock is the same accident-proofing as part 1's
locked references, applied to the canvas itself. Seam space is reserved
in the art, before wrapping, so the wrap has somewhere harmless to land.

### Phase 6: Render the label to a PNG at 10 samples

**Do**
1. Render Properties, Sampling: set samples to 10 ("we can actually
   render with very low samples cuz everything is basically an
   emission").
2. Save, F12 render, save the image as "can label" PNG in the project
   files. Save and close the label file.

**Check**
- Render is fast because emission surfaces need almost no sampling; the
  PNG is the texture that crosses into the can file.

**Why**
The second-file rig from part 2 (orthographic camera, emission,
Standard color management) makes the render a literal color texture, so
sample count collapses to a formality. The PNG, not the .blend, is the
interface between label authoring and the product scene.

### Phase 7: Apply to the can; fix orientation in the UV island, not the art

**Do**
1. Reopen the can file, Shading workspace, Add Image Texture, open the
   can label PNG, connect Color to Base Color of the can label material.
2. First preview is wrong because the part 2 UV island was rotated.
   Fix in UV Editing: A select all, rotate the island 90 degrees, move
   and scale it into place, scale along X constrained with the mouse
   wheel.
3. Label reads flipped: select the island, set pivot back to Median
   Point (it had been scaling by the 3D cursor), S, constrain axis,
   type -1, Enter. Still flipped on the other axis: scale -1 again on
   the other axis. Text now reads correctly front and back.
4. Judge at wrap: orthographic view (numpad 5) zoomed in on the back,
   then the front. Findings: nutrition block could sit higher, logo
   wraps too far around the front and is hard to read, text slightly
   big. Scaling rule stated: scale the island to the size of the image
   and proportions are correct; stretch only if scaled off-image.

**Check**
- Front logo legibility and back information block read at orthographic
  zoom; seam area checked for cut-off content.

**Why**
Orientation errors belong to the UV island, not the artwork: rotate 90
plus two -1 flips is a reversible, numeric fix that leaves the label
file untouched. Pivot discipline matters: scaling by the 3D cursor
instead of Median Point moves the island while flipping it. The wrap
check is the first true layout review; flat-label judgment cannot see
wrap-around legibility.

### Phase 8: Fix-the-label loop between the two files

**Do**
1. Back in the label file (material preview): drag ingredients up,
   scale some blocks up, select the whole logo group and scale it down
   ("a bit easier to read"), shrink one text block.
2. Save, F12 render, Image, Save As, overwrite "can label" (the creator
   names the alternative: save as version two; he overwrites).
3. Back in the can file: rendered view refreshes the texture; material
   preview does not. Refresh it manually in Shading by re-choosing the
   can label image on the Image Texture node. Verify: nutrition block
   higher, front logo smaller. Save and close the label file.

**Check**
- Both viewports checked after refresh; a stale material preview is not
  mistaken for a failed overwrite.

**Why**
The two-file split costs a render-overwrite-refresh cycle per layout
change, and the cycle has a named trap: material preview caches the old
image until the node image is re-picked, while rendered view reloads.
Overwriting keeps one canonical texture name; versioning is available
but the creator chooses overwrite for speed.

### Phase 9: Decal normal-map pack (advertised, not used)

**Do**
1. Mid-video product segment: the creator's Sci-Fi Decal Normal Maps
   Texture Pack, 50 sci-fi decal normal map textures, PNG and JPEG
   versions (JPEG for smaller file size, PNG for maximum quality), with
   a separate product video showing application. Links in description;
   no price stated in this video.

**Check**
- None in this workflow; the pack is not applied to the can.

**Why**
Recorded as extracted tooling because it is a named, purchasable
pipeline input (normal-map decals for hard-surface detail), but it is a
pitch inside a tutorial, not a demonstrated stage, so it earns no skill
and no adoption recommendation.

### Phase 10: Hide the seam in the gradient; center the logo by dragging UVs

**Do**
1. Front of can identified in front view; logo must sit at the front.
   In UV Editing, drag the island left/right to position the logo.
2. Back seam inspection: zoom into the seam (red in edit mode). It
   blends because the texture repeats by default: where the island ends,
   the texture continues. Deliberately mis-scaling shows the seam
   breaking, proving the alignment is scale-dependent.
3. Robust placement: drag the island so the seam falls inside a plain
   colored gradient band, not overlapping text; then even slight scale
   error is invisible ("there's just like a plain color right here. And
   the gradient color is the same").
4. Final centering: front view logo centered, back information centered,
   layout workspace, material preview check.

**Check**
- Seam invisible at the back in material preview; logo centered on the
  front face.

**Why**
Texture repeat wrap is a feature: a rectangle island exactly one repeat
wide tiles seamlessly if scale is exact, and parking the seam in a
uniform gradient band makes the join robust to small scale error. UV
dragging is the fine positioner; the art file is never reopened for
placement.

### Phase 11: Material finish: metallic, roughness, clear coat

**Do**
1. Shading workspace, rendered viewport. Label material: metallic all
   the way up to 1, roughness down to 0.4.
2. Coat: coat weight all the way up to 1, coat roughness 0.07.
3. Judge reflections: HDRI bright reflections and the part 2 lights now
   reflect in the label; lights can be moved now that the material is
   final. Before/after stated: before "just looks a bit bland", after
   clear coat adds "that extra layer of shininess".
4. Apply brushed chrome to the two top pieces (tab-side pieces named by
   selection). Layout, rendered view, final look. Ctrl+S save.
5. Announced part 4: condensation water droplets ("cold and fresh") and
   final renderings.

**Check**
- Rendered view only; material values judged by reflection behavior,
  not by the numbers alone.

**Why**
A printed aluminum label is metal under a glossy coat: metallic 1 plus
roughness 0.4 gives the metal read, coat weight 1 at roughness 0.07 adds
the sharp clear layer real cans have. Four numbers, judged against the
HDRI reflections the lighting was chosen for in part 2.

### The human method, distilled

1. Finish flat design as editable geometry: text objects duplicated per
   line, font weight as hierarchy, backing shapes modeled with
   subdivision and loop cuts.
2. Detail is copy density from real references, rebuilt element by
   element, never traced; joke rows are allowed because plausibility,
   not accuracy, is the signal.
3. Parent the whole label to its background and lock the background
   unselectable, so layout is one-object and box-select cannot grab the
   canvas.
4. Reserve seam space in the art; import icons as emission planes and
   convert them to white in the shader, not in an image editor.
5. Render the texture at 10 samples because everything is emission; the
   PNG is the interface between files.
6. Fix orientation in the UV island (rotate 90, scale -1 per axis,
   Median Point pivot), never by re-authoring art.
7. Iterate through render-overwrite-refresh, and know material preview
   caches the old texture until the node image is re-picked.
8. Park the seam in a uniform gradient band so texture repeat hides it
   even under small scale error; center the logo by dragging UVs.
9. Finish printed metal with metallic 1, roughness 0.4, coat weight 1,
   coat roughness 0.07, judged by HDRI reflections in rendered view.

**Depth status:** FULL (full ASR captions, description chapters and
resource links, all 7 comments mined, no technique gems in comments).
Parts 4 to 5 pending publication; extend when they land.

## Watchlist trending

- Actionable table (`bin/trend_watchlist.py`, 10 extracted tool names):
  "No extracted tools reappeared on the watchlist this run." Verified:
  no genuine match among the 32 actionable rows.
- Watch-index files (manual grep of every
  `tooling-watchlist-watch-index-*.md`): one genuine reappearance. The
  soda-can series continues: the Part 2 row (2026-12-31, W9, "Soda-can
  lighting/materials/UV + label-in-Blender stage (Ryan King Part 2)")
  is annotated "seen again 2027-01-01", and Part 3's new stage gets its
  own row below. The Part 1 row already carries "seen again 2026-12-31"
  and is not re-annotated for the same series continuation. Generic
  decal/clear-coat/label token hits in older eras are different
  workflows, not reappearances, and were not annotated.

New watchlist addition (WATCH, W9/D9): "Soda-can label finish + apply
stage (Ryan King Part 3)" with detail entry. Counts updated: 507 rows
total (32 actionable, 475 WATCH), D9/W9 at 14.

## Per-repo have-vs-need

### Aegis (primary)

| Tool/stage | Found in | Status | Repo evidence | Recommendation |
| --- | --- | --- | --- | --- |
| Emission-geometry label finish, render-to-texture at 10 samples | Soda Can Part 3 | NEED | Intake is concept-to-input generation (`intake/`); no texture-authoring rig in inventory | Watchlist; pattern transfers to decal/label textures |
| Import Images as Planes + RGB Curves/HSV grading | Soda Can Part 3 | NEED | No image-plane label stage evidenced | Skip; label art intake only |
| Duplicate-text-object copy system, font-weight hierarchy | Soda Can Part 3 | NEED | No text/label authoring stage evidenced | Watchlist; signage text is the use case |
| UV island rotate 90 / scale -1 flip, seam-in-gradient, repeat wrap | Soda Can Part 3 | PARTIAL | UV unwrapping via xatlas (`runtime/uv_xatlas`); no orientation/seam-placement check evidenced | Backlog as a QA check for cylindrical label islands |
| Render-overwrite-refresh two-file iteration loop | Soda Can Part 3 | NEED | Evidence publishing per run exists (`docs/evidence/`); no texture iteration loop evidenced | Watchlist; name the stale-preview trap in any texture stage doc |
| Clear-coat printed-metal values (metallic 1, rough 0.4, coat 1, coat rough 0.07) | Soda Can Part 3 | NEED | Inventory NEED: no PBR material import policy or validation gate | Watchlist values; a material is not a policy |
| Sci-fi decal normal-map pack (50, PNG/JPEG) | Soda Can Part 3 ad | NEED | No decal normal library evidenced | Skip purchase; pitched, not demonstrated, no price stated |

### 2d3d

| Tool/stage | Found in | Status | Repo evidence | Recommendation |
| --- | --- | --- | --- | --- |
| Emission-geometry label finish, render-to-texture | Soda Can Part 3 | PARTIAL | Procedural textures and pixelize/installer with manifest exist; no ortho-camera emission texture rig | Watchlist; Standard-transform rule from part 2 remains the transferable part |
| Import Images as Planes + curves/HSV grading | Soda Can Part 3 | NEED | Reference reconstruction is the art pipeline; no label-plane stage | Skip |
| Duplicate-text copy system | Soda Can Part 3 | NEED | No text authoring stage evidenced | Watchlist for in-world signage |
| UV flip/seam-in-gradient/repeat wrap | Soda Can Part 3 | NEED | Production-conversion stage (retopo/UV/rig/LOD) is a verified NEED | Backlog inside that stage |
| Two-file render-overwrite-refresh loop | Soda Can Part 3 | PARTIAL | Manifest/provenance acceptance exists; no texture refresh loop evidenced | Watchlist; stale-preview trap noted |
| Clear-coat printed-metal values | Soda Can Part 3 | PARTIAL | Procedural texture generators (`pipeline/proc/make_textures.py`, seeded) | Watchlist values only |
| Decal normal-map pack | Soda Can Part 3 ad | NEED | No decal library evidenced | Skip purchase |

### Desktop City

| Tool/stage | Found in | Status | Repo evidence | Recommendation |
| --- | --- | --- | --- | --- |
| Emission-geometry label finish, render-to-texture | Soda Can Part 3 | PARTIAL | Procedural art and sprite contract/standards exist; no emission texture rig | Watchlist; signage/label sprites are the only plausible use |
| Import Images as Planes + grading nodes | Soda Can Part 3 | NEED | Headless Blender sprite render exists; no label-plane stage | Skip |
| Duplicate-text copy system | Soda Can Part 3 | NEED | No text authoring stage evidenced | Watchlist for storefront signage sprites |
| UV flip/seam placement | Soda Can Part 3 | NEED | By design: no retopology/UV imposed on static buildings (PRD 17.1) | Skip; correct absence |
| Two-file iteration loop | Soda Can Part 3 | PARTIAL | Asset measurement and QA gates exist; no texture refresh loop | Watchlist only |
| Clear-coat values | Soda Can Part 3 | PARTIAL | Procedural authoring family exists | Watchlist values only |
| Decal normal-map pack | Soda Can Part 3 ad | NEED | No decal library evidenced | Skip purchase |

### Solarempire

| Tool/stage | Found in | Status | Repo evidence | Recommendation |
| --- | --- | --- | --- | --- |
| Emission-geometry label finish, render-to-texture | Soda Can Part 3 | PARTIAL | Texture stage and per-class export profiles exist; no second-file emission rig | Watchlist; hull markings/labels are the use case |
| Import Images as Planes + grading nodes | Soda Can Part 3 | NEED | Concept PNG is visual authority; no label-plane stage evidenced | Skip; do not override concept authority |
| Duplicate-text copy system | Soda Can Part 3 | NEED | No text authoring stage evidenced | Watchlist for hull stencils/markings |
| UV flip/seam-in-gradient/repeat wrap | Soda Can Part 3 | PARTIAL | UV stage exists (`assetpipe/blender/uv`); orientation/seam-placement check not evidenced | Backlog as a stage check for cylindrical hull sections |
| Two-file iteration loop | Soda Can Part 3 | PARTIAL | Per-asset audit/optimization reports exist; no texture refresh loop evidenced | Watchlist; stale-preview trap noted |
| Clear-coat values | Soda Can Part 3 | PARTIAL | Texture stage exists; concept PNG remains authority | Watchlist values only |
| Decal normal-map pack | Soda Can Part 3 ad | NEED | No decal library evidenced | Skip purchase; pitched, not demonstrated |

## Gap recommendations

1. **Seam placement as a named UV check** (Aegis, 2d3d, Solarempire):
   for cylindrical label/marking islands, park the seam in a uniform
   color band and verify texture-repeat continuity at exact scale, so
   small scale error cannot open a visible seam. Next step: add to the
   2d3d production-conversion checklist and Solarempire UV stage notes,
   beside the part 2 UV Smooth = All check.
2. **Orientation fix in the island, not the art** (all repos with UV
   stages): rotate/flip (scale -1 per axis, Median Point pivot) is the
   recorded fix for a flipped label texture. Next step: one line in each
   UV stage doc; never re-export art to fix orientation.
3. **Stale texture preview trap** (2d3d, Desktop City, Solarempire):
   Blender material preview caches the old image after an overwrite;
   rendered view reloads, or re-pick the image on the node. Next step:
   name it in any texture-iteration doc so a correct overwrite is not
   misread as a failed export.
4. **Copy-density detail for props and signage** (Desktop City, 2d3d):
   plausible small technical copy (weights, ingredients, legal lines)
   built from duplicated text objects is cheap detail that reads at
   distance. Next step: prototype one storefront signage sprite with
   duplicated text lines before any hand-painted signage pass.

## Explicit non-goals

- Sci-Fi Decal Normal Maps pack purchase: skipped, pitched not
  demonstrated, no price stated, no repo needs a stock decal library.
- Project-file and course sales links: distribution, not tooling.
- Fake-brand copy itself (Blendfizz, joke ingredients): skipped as art;
  the duplicate-text and copy-density technique is what was extracted.
- Nutrition-label accuracy: explicitly not a goal in the video and not
  extracted as data; layout convention only.

## skill_library artifacts

- Expanded `skills/procgen-worlds/blender-soda-can-product-modeling/`
  with Part 3 phases (same series, same workflow; no new skill, no count
  change). Category unchanged: procgen-worlds.
- This report at `docs/scout-reports/have-vs-need-2027-01-01.md`, index
  row added.
- Watchlist rows synced to the repo mirror
  `video-tooling-scout/references/tooling-watchlist.md`.
