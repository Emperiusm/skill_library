---
name: blender-soda-can-product-modeling
description: "Model a hard-surface product prop in Blender at real-world scale for a product animation: measured reference rig (12.3 by 6.6 cm can), locked unselectable references, 20-vertex cylinder profile by extrude-and-scale rings, asymmetric detail under Mirror, subdivision sharpening with loop cuts and bevels judged at render distance, centimeter-scale clip and merge retuning, then HDRI plus Track-To product lighting, brushed-chrome material values, rectangle label UV with Follow Active Quads and Subsurf UV Smooth All, and label authoring as emission geometry in a second Blender file under Standard color management, finished with duplicate-text copy density, a 10-sample emission render-to-texture, UV-island orientation flips, seam-in-gradient placement, and a clear-coat printed-metal finish. Trigger when modeling a small product prop that will be lit, labeled, and animated, or when scale accuracy matters for depth of field."
---

# Soda Can Product Modeling in Blender (Parts 1-3: Modeling, Lighting/Materials/UV, Label Finish and Apply)

## Purpose

Reconstructs parts 1 to 3 of Ryan King Art's 5-part soda can product
animation series: modeling the entire can, then lighting, materials, UV
unwrapping, and label authoring as emission geometry in a second file,
then finishing the label, rendering it to a texture, applying it to the
can, and the clear-coat material finish. Parts 4 and 5 (water
droplets/render/composite, spin animation) were announced but
unpublished when part 3 was audited; do not invent them. Every phase
has Do, Check, and Why.

## Source

Source: https://www.youtube.com/watch?v=-NeMAiF0EUY | 1773 s (29:33) |
Ryan King Art, uploaded 2026-12-30. Full manual captions read (385
segments). Comments mined: 9 retrieved, no technique gems.

Tools used: Blender (version not stated). Resources locked for the
series: Pixabay side/top can references and label images (gluten-free,
recycle, raspberry icons, barcode, registered-trademark mark), Visendo
and Source Sans Pro fonts from 101fonts.com, Poly Haven climbing gym
HDRI at 1K HDR, creator's brushed chrome procedural material (free
tutorial, Gumroad, or his Ultimate Blender Procedural Material Pack; no
price stated).

Core method: model at real-world scale against locked references,
starting from a low-segment cylinder, shaping the silhouette by
extrude-and-scale loops, mirroring the asymmetric detail, then
sharpening a subdivision surface with loop cuts and bevels judged at
final render distance.

### Phase 1: Lock the series plan and resources first

**Do**
1. Plan all stages before modeling: model; lighting/materials/UV; label
   texture; droplets/render/composite; animation.
2. Gather references, label art, fonts, HDRI, and hero material up
   front. Choose the HDRI for reflection behavior in motion: the
   climbing gym HDRI's bright overhead and window lights give vertical
   reflections on a moving metal can. 1K HDR is enough.

**Check**
- A product animation is judged on reflections in motion, so the
  lighting environment is decided before the model exists.

**Why**
Resource lock keeps a multi-part build reproducible and prevents
modeling detail the final lighting will never show.

### Phase 2: Real-world scale reference rig

**Do**
1. Delete the default scene. Add a plane, rotate 90 degrees on X, front
   view. Turn on the edge-length overlay. Set scene units length to
   centimeters.
2. Scale the plane to exactly 12.3 cm tall by 6.6 cm wide. Remove its
   faces so it stays a pure size reference. Save.
3. Add a cylinder, vertices = 20. Scale it to fit the reference.
4. Drag in side and top reference images, scale/rotate to match in
   wireframe, delete the measuring plane, and set references
   unselectable in the outliner.

**Check**
- Close to real scale is enough: "I'm really not concerned about
  getting it 100% accurate. I just want to get it pretty close to the
  real life scale."
- References cannot be moved by accident once selectable is off.

**Why**
"Model this to the real life scale in Blender... that just is a good
workflow and also can produce more accurate renders, especially when
depth of field is involved." Measure with a primitive and fit photos to
the measure, never the reverse; photos carry perspective distortion.
Twenty vertices is the base resolution subdivision will smooth, decided
before detail.

### Phase 3: Silhouette by extrude-and-scale rings

**Do**
1. Bottom: raise the bottom loop, extrude down and scale in twice,
   inset the bottom face, extrude up, scale in. Set viewport clip start
   to 0.1 so centimeter-scale zoom does not clip.
2. Top/neck: extrude up and scale in repeatedly, add loop cuts, scale
   loops along Z, inset the top for the lip.

**Check**
- Alternate front orthographic (profile truth) and solid view (form
  truth). Apparent rounding in perspective view is camera perspective,
  not geometry.

**Why**
Extrude-scale rings keep every feature a clean loop, which later
sharpening and UV unwrapping depend on.

### Phase 4: Asymmetric top detail under Mirror

**Do**
1. Read the top reference as stacked rings: outer lip, dip, rise,
   triangular opener recess.
2. Hide the bottom and stray loops (H) so wireframe box-select cannot
   grab them. Delete top faces, extrude the boundary inward in steps,
   loop-cut the dip, edge-slide with double-tap G.
3. After the symmetric outside is done, delete one side and add a
   Mirror modifier with clipping. Drag vertices to fit the lip, fill
   with F, shape the triangular recess by uneven ring movement, clean
   with the knife tool (K) so loops run around. Unhide all (Alt+H),
   save.

**Check**
- Mirror is added only after the outside exists, so symmetric work is
  not doubled and asymmetric work is halved.
- Hidden geometry cannot be box-selected by accident.

**Why**
Concentric rings first, asymmetry second. Applying the mirror later is
the commitment point, so it gets its own save.

### Phase 5: Subdivision sharpening and mirror apply

**Do**
1. Ctrl+2 subdivision, shade smooth. Disable the modifier in Edit Mode
   (cage while editing, smoothed in object mode). Fill the bottom loop.
2. Sharpen with loop cuts (Ctrl+R) dragged toward edges; inset faces,
   toggle boundary with B.
3. Save incremental, then apply the mirror modifier.
4. Ctrl+B bevels on lip and top edges: about four cuts on the main lip,
   about three on smaller edges. Iterate loop cuts, checking object
   mode after each cluster; edge-slide stretched vertices back.

**Check**
- Sharpness is judged in object mode with subdivision on, never on the
  cage. "The size of the bevel is going to control the sharpness."
- Distance cap: "this is a very tiny detail. We're not going to be
  looking at it that close."

**Why**
Loop cuts tighten subdivision locally; bevels add real rounded edge
geometry that catches light. Detail below final render distance is
waste.

### Phase 6: Tab and rivet as separate objects

**Do**
1. Pull tab from a plane in top view: extrude, loop cuts, shape,
   delete one side, Mirror from center origin. Lower merge distance
   from 0.1 to about 0.01 and enable clipping so small vertices do not
   merge prematurely. Flatten edges by scaling loops on X by zero.
   Extrude for thickness, Ctrl+2, shade smooth.
2. Rivet from a 12-vertex circle: fill, extrude, subdivision, inset
   top and bottom faces, edit in local view (numpad slash).
3. Place both on the can top. Final proportion pass by eye: scale the
   can thicker with Shift+Z (exclude Z) if it reads thin. Delete
   references, save.

**Check**
- The reference tab sits slightly offset; that is factory reality, not
  modeling error. Model it straighter anyway.
- Accuracy cap: rendering distance decides, not the reference photo.

**Why**
Separate objects keep each part's topology simple and placement
adjustable. Merge distance and clip start are scale-dependent settings:
at centimeter scale the defaults swallow detail.

### The human method, distilled
1. Lock scale, references, and the reflection environment before
   modeling.
2. Measure with a primitive (12.3 by 6.6 cm); fit photos to the measure.
3. Build profiles from extrude-scale rings so features stay clean loops.
4. Mirror only the asymmetric part; save incremental before applying.
5. Sharpen subdivision with loop cuts and bevels, judged at render
   distance.
6. At centimeter scale, retune the tools: centimeters, clip start 0.1,
   merge distance about 0.01.
7. Small parts as separate objects; final proportion by eye, even
   against the reference.


## Part 2: Lighting, materials, UV, label start

Source: https://www.youtube.com/watch?v=ZVh2s2MI9R8 | 1255 s (20:55) |
Ryan King Art, uploaded 2026-12-31. Full ASR captions read (710
segments). Comments mined: 3 retrieved, no technique gems. Chapters:
1:38 Lighting, 4:16 Materials, 7:02 UV Unwrap, 12:00 Make Label.

Tools used in part 2: Blender (version not stated), Cycles, Poly Haven
climbing gym HDRI (free; 1K HDR locked in part 1), creator's Ultimate
Blender Procedural Material Pack via the Asset Browser (brushed chrome;
no price stated), Node Wrangler, Vincendo Italic font (free,
1001fonts.com).

### Phase 7: HDRI environment and throwaway-metal lighting check

**Do**
1. World Properties, Surface, Color, Environment Texture, open the
   climbing gym HDRI. Cycles. Color Management Filmic, Look Very High
   Contrast. Film Transparent on so the HDRI reflects but is not seen.
2. Temporary can material: gray, metallic up, roughness down, explicitly
   "just for right now so we can kind of get the lighting right."
3. Area light to the side; Constraints, Track To, target the can, so it
   orbits while always pointing at the can. Duplicate to the back,
   scale up along Z as a rim strip; duplicate again, power down to 2.

**Check**
- HDRI vertical strips read as lines down the can sides; main light
  orbited until a bright reflection sits on the side. Lighting stays
  provisional until the real material lands.

**Why**
Choose the environment for reflection shape, hide it with transparent
film, and judge lighting on neutral metal so material tuning never
chases lighting errors.

### Phase 8: Brushed chrome, 100 mm camera, label slot

**Do**
1. Delete the throwaway material. Asset Browser search "brushed", drag
   brushed chrome onto the can.
2. Camera via Ctrl+Alt+Numpad 0, focal length 100, move out.
3. Select can, tab, rivet; Ctrl+A Apply Scale before judging material
   scale.
4. Values: material scale 40, base color hex C6C6C6, roughness 0.7 as
   stated by the creator. Brush rotation and clear coat at defaults.
5. Label slot: Alt+click and Shift+Alt+click label loops, new material
   "can label", Assign, placeholder dark blue.

**Check**
- Brushed metal reads on the can top where it will be visible; label
  region is legible placeholder color.

**Why**
Three tuned numbers on a library material beat hand-building brushed
metal; 100 mm flattens perspective for a product read; procedural scale
is only meaningful after object scale is applied.

### Phase 9: Back seam and rectangle UV with Follow Active Quads

**Do**
1. Seam on the back edge column through the label: "the back is going
   to be less visible, so it's a better place to add seams." U, Mark
   Seam.
2. Select by "can label" material, U, Unwrap angle based.
3. Straighten one island corner: rotate/move, then scale each corner
   edge to 0 on its axis (S, axis constrain, 0, Enter) until edges are
   perfectly horizontal/vertical.
4. A select all, Shift+click the straightened face last (active face),
   Follow Active Quads. Scale island into the UV corner, pivot 2D
   Cursor at the corner, scale up to fill UV space.

**Check**
- Whole island is a rectangle; a flat label image maps without length
  distortion.

**Why**
A cylindrical label is a rectangle wrapped once. One hidden seam plus
a rectangular island turns label design into flat design; Follow Active
Quads propagates one hand-straightened face across the grid.

### Phase 10: UV grid verification and Subsurf UV Smooth = All

**Do**
1. Image Texture node, New, Generated Type UV Grid, into Base Color.
   Inspect stretch in rendered or material preview.
2. Accept mild top-curve stretch where art is a gradient. Fix seam
   rounding (text would round over) in the Subdivision modifier:
   Advanced, UV Smooth = All. Do not disable subdivision.
3. Delete the grid image after the check.

**Check**
- Grid squares stay square across the seam.

**Why**
Prove UVs before authoring art. Named failure mode: subdivision UV
smoothing rounds texture across seams; the fix is one dropdown, not a
re-unwrap.

### Phase 11: Label authored as emission geometry in a second file

**Do**
1. In the can file: label faces selected only, UV, Export UV Layout
   PNG. Save, close. The PNG is the aspect/scale contract.
2. New file "soda can label": drag in UV layout, rotate 90 degrees
   upright, orthographic camera, match output resolution aspect to the
   reference (corner pivot = 3D Cursor; "pretty close" is enough),
   delete reference, resolution percentage 150.
3. Gradient plane: Emission shader (delete Principled), Ctrl+B camera
   boundary, Color Management Standard with Look None ("this is just a
   texture. It's a color texture"), Gradient Texture, Node Wrangler
   Ctrl+T, Mapping Z rotation -90, ColorRamp stops hex E52924 (red) to
   2D31FF (blue) dragged together for contrast. Overlays off.
4. Text logo: Vincendo Italic, "blend" emission white and "fizz"
   emission orange hex FF5400 as separate objects; Shift+D black
   emission duplicates offset as shadow; rename materials; Ctrl+P
   Object Keep Transform parenting so the logo moves as one. Duplicate
   pair scaled down for "berry flavor", shadow parented to white copy.
5. Save. Part 3 announced: finish label, render it, apply to the can.

**Check**
- Hex colors render exact under Standard transform; logo plus shadow
  moves as one parented group; layout judged against real-can
  references.

**Why**
A second file is a flat design canvas: orthographic camera, emission
materials, and Standard transform make the render a literal color
texture. Filmic/AgX belong to the beauty render, never texture
authoring. Fake brand avoids trademark art while following real layout
conventions.

### The human method, distilled (part 2 additions)

8. Light on throwaway neutral metal; hero material after lighting.
9. Seam where the camera will not look; rectangle island via one
   straightened active face and Follow Active Quads.
10. UV grid check before art; UV Smooth = All for seam rounding.
11. Texture authoring is its own scene: exported UV layout as contract,
    orthographic camera, emission, Standard transform, exact hex.



## Part 3: Label finish, render to texture, apply, material finish

Source: https://www.youtube.com/watch?v=t68sLCqt88A | 1771 s (29:31) |
Ryan King Art, uploaded 2027-01-01. Full ASR captions read (954
segments). Comments mined: 7 retrieved, no technique gems. Chapters:
0:15 Can Label, 22:16 Add to Can, 24:53 Fix the Label, 26:06 Decal
Normal Maps, 26:44 Fix the UV Map, 27:56 Improve Materials.

Tools used in part 3: Blender (version not stated), Cycles at 10 samples
for the label render, Import Images as Planes (emission), Pixabay label
images (raspberry, registered, recycle, gluten-free, barcode), Source
Sans Pro semi-bold/thin/black, RGB Curves and Hue Saturation Value
nodes, brushed chrome material on the top pieces. Advertised, not used:
Sci-Fi Decal Normal Maps pack (50 decals, PNG/JPEG, no price stated).

### Phase 12: Slogan and hand-traced gray backing around the logo

**Do**
1. Deepen the logo shadow offset. Duplicate the flavor-line text pair,
   edit to "the 3D artist's beverage of choice", center alignment in
   Text settings, reduce line spacing, replace the shadow copy with a
   fresh black duplicate offset down.
2. Backing plane behind the logo, emission gray hex 5B5759. Ctrl+2
   subdivision, level raised to 4. Trace the italic letterforms with
   loop cuts dragged to sharpen, edge slide (double-tap G), Ctrl+B
   bevels, bottom flattened by scaling to 0, faces deleted where the
   backing opens around descenders. Slogan gets one tilted square
   backing instead of a letter trace (duplicate a face down, stretch,
   tilt, loop cuts to sharpen).

**Check**
- Backing reads as one continuous ribbon in camera view; straight runs
  stay straight; thickness thinned where it reads heavy.

**Why**
Flat design is still geometry in this rig: subdivision plus supporting
loop cuts gives a smooth traced outline with locally sharp corners,
the part 1 sharpening discipline applied to a label.

### Phase 13: Imported art graded in the shader; copy density from duplicated text

**Do**
1. Add, Image, Mesh Plane, raspberry image, emission, Import Images as
   Planes. Three copies, rotated and rescaled for variety. Grade in
   Shading: RGB Curves pulled up at top and down at bottom for
   contrast, Hue Saturation Value saturation 2.
2. Technical copy: duplicate a text object, set Source Sans Pro
   semi-bold, type "12 fluid ounces, also 355 milliliters". Duplicate
   and retype per line ("contains caffeine", "naturally flavored").
   Registered mark as an imported emission plane scaled tiny beside
   the logo, duplicated and converted to white in the shader
   (disconnect emission color, emission and base color fully white).
   Ctrl+J cannot join a text object to a mesh plane; they stay
   separate.
3. Nutrition panel from an online reference dragged into the scene
   (background hidden with H while placing): plane extruded and inset
   to a thin frame, overlapping extra face deleted, inner emission
   hex 8155FF as stated, duplicated thin white rule bars, duplicate-
   text rows in Source Sans Pro black for headings and thin for body
   ("nutrition facts", "serving size", "calories 140", "percentage
   daily value", joke row "blender power 100%", legal line copied from
   reference, "daily values are based on a 2,000 calorie diet").
4. Parent the whole label: select all, Shift+select background last,
   Ctrl+P Object (Keep Transform). Delete the reference, Alt+H. Leave
   top space for the can taper.
5. Ingredients, best-by 10/2027, company, fake address, copyright line
   pasted into a text object: all duplicate-text. Lock the background
   unselectable in the Outliner so box-select grabs elements only.
   Recycle and gluten-free icons as emission planes whitened in the
   shader; "please recycle" text. Reserve a blank seam band in the
   art. Barcode plane plus a white emission backing plane ("barcode
   white") for even quiet-zone margin.

**Check**
- Wireframe to place, material preview to judge; overlapping planes
  glitch outside material preview. "It doesn't have to be exact to the
  reference. We're just kind of using it as a general guide."
- Moving the parent moves the whole label; that group scale is the
  later on-can size control.

**Why**
Detail is plausible copy density rebuilt element by element from real
references, never traced. One duplicated text object is the template
for every line; font weight is the hierarchy. Icons are whitened in
the shader, not an image editor. Seam space is reserved in the art
before wrapping.

### Phase 14: Render the label at 10 samples; apply; flip the island, not the art

**Do**
1. Sampling = 10 ("everything is basically an emission"), save, F12,
   save PNG as "can label". Close the label file.
2. Can file, Shading, Image Texture node, open the label PNG, Color to
   Base Color. Preview is rotated because the part 2 island was
   rotated: UV Editing, A, rotate island 90 degrees, move/scale into
   place with axis-constrained scaling.
3. Label flipped: pivot to Median Point (not 3D Cursor), S, constrain
   axis, type -1, Enter; repeat -1 on the other axis. Text reads
   correctly front and back. Scale island to the image size for
   correct proportions.
4. Wrap check in orthographic view (numpad 5): nutrition block low,
   logo wraps too far around the front and reads poorly.

**Check**
- Front legibility and back block judged wrapped, not flat; seam area
  free of cut-off content.

**Why**
Emission plus Standard transform makes the render a literal texture,
so samples collapse to 10. Orientation errors belong to the UV island:
rotate 90 plus two -1 flips is numeric and reversible, and pivot
choice decides whether the island also translates while flipping.

### Phase 15: Fix-the-label loop and the stale-preview trap

**Do**
1. Label file: raise ingredients, scale blocks, shrink the whole logo
   group for readability, shrink one text block. Save, F12, Save As,
   overwrite "can label" (version-two naming named as the alternative).
2. Can file: rendered view reloads the texture; material preview does
   not. Refresh by re-picking the image on the Image Texture node in
   Shading. Verify nutrition higher, logo smaller. Close label file.

**Check**
- Both viewports agree after refresh before judging the change.

**Why**
The two-file split costs one render-overwrite-refresh cycle per
change, with a named trap: material preview caches the old image.
Overwriting keeps one canonical texture name.

### Phase 16: Seam in the gradient; logo centered by UV drag

**Do**
1. Drag the UV island left/right to center the logo on the front face.
2. Inspect the back seam (red in edit mode): it blends because the
   texture repeats by default. Mis-scaling deliberately breaks it,
   proving alignment is scale-dependent.
3. Park the seam inside a plain gradient band, away from text, so
   small scale error stays invisible. Final front/back centering in
   material preview.

**Check**
- Seam invisible at the back; logo centered front, information
  centered back.

**Why**
A rectangle island one repeat wide tiles seamlessly at exact scale;
a uniform band at the join makes it robust to small error. UV dragging
is the fine positioner; the art file is never reopened for placement.

### Phase 17: Clear-coat printed-metal finish

**Do**
1. Shading, rendered viewport. Label material: metallic 1, roughness
   0.4. Coat weight 1, coat roughness 0.07.
2. Judge HDRI and light reflections in the label; move lights now
   that the material is final. Before clear coat "just looks a bit
   bland"; after adds "that extra layer of shininess".
3. Brushed chrome on the two top pieces. Layout, rendered view,
   Ctrl+S. Part 4 announced: condensation droplets and final renders.

**Check**
- Reflection behavior in rendered view, not the numbers alone.

**Why**
Printed aluminum is metal under a glossy coat: metallic 1 with
roughness 0.4 for the metal read, full coat at roughness 0.07 for the
sharp clear layer.

### The human method, distilled (part 3 additions)

12. Detail is copy density: duplicated text objects, font-weight
    hierarchy, real-label conventions rebuilt, never traced.
13. Parent the label to its background and lock the background
    unselectable; layout becomes one object.
14. Render emission textures at 10 samples; the PNG is the interface
    between files.
15. Fix orientation in the UV island (rotate 90, scale -1, Median
    Point pivot), never by re-authoring art.
16. Know the stale-preview trap in the render-overwrite-refresh loop.
17. Park the seam in a uniform gradient band; center by dragging UVs.
18. Printed metal finish: metallic 1, roughness 0.4, coat 1, coat
    roughness 0.07, judged by reflections.

**Depth status:** FULL for parts 1 to 3 (part 1 full manual captions,
parts 2 and 3 full ASR captions, comments mined all). Parts 4 and 5
pending publication; extend this skill when they land instead of
guessing their workflows.


## AAA studio practice

Added 2026-12-30 from production sources on AAA prop and environment
modeling. No source below shows a AAA studio modeling a soda can, and
none is claimed to. They show how shipped-title prop work differs from
this product-animation workflow, and which of its habits transfer.

- **Exact size and viewing distance are an information sheet, not an
  eyeball target, when the prop is interacted with.** Kevin Le,
  Environment Artist at Striking Distance Studios on The Callisto
  Protocol, starts from concept silhouette and function, then for
  static props records sizes, age, utility, and color scheme, and for
  interactable props requests an information sheet with the exact size
  of the prop, the height of its location, and how far away it is,
  working with animation so movable parts align:
  https://80.lv/articles/creating-props-for-the-callisto-protocol
  Applied here: Phase 2's 12.3 by 6.6 cm rig and Phase 5's render-
  distance cap are the same two facts, but the video treats both as
  approximations ("pretty close", "not looking at it that close").
  For a product hero shot, record them as numbers before modeling:
  target height and diameter, closest camera distance, and which
  parts move (tab, rivet) so their placement is measured against the
  animation, not fitted by eye in Phase 6.
- **Hard-surface game props are usually mid-poly, not subdivision
  renders, and that choice is made per project.** Le: "I tend to do a
  mid-poly for a hard surface asset and then push it a little
  further", blockout in Maya, ZBrush for organic, UV in Maya, bake
  high-to-low in Substance 3D Painter with Marmoset as the alternative
  baker when Painter's result is wrong (same source as above).
  Applied here: this skill's Ctrl+2 subdivision plus loop-cut
  sharpening is a render/product-viz finish. It is correct for a
  spinning product animation and wrong as a default game export. If
  the can ever goes into an engine, the AAA route is a separate
  mid-poly or low-poly mesh with bevels, UVs, and a bake from this
  subdivision model as the high-poly, never the subdivided mesh
  itself. Labeled inference: no triangle budget is stated in either
  source, so none is prescribed here.
- **Reference first, block mesh second, bigger shapes to smaller, one
  area to near-final before spreading detail.** Martin Teichmann,
  Environment Modeler at Naughty Dog on Uncharted 4 (previously
  Crytek Crysis 2/3, Rocksteady Batman: Arkham Knight), starts with
  reference and concept, then the design team's block mesh, works
  bigger to smaller shapes, and brings one or two areas to almost
  final quality first to learn what final looks like everywhere:
  https://80.lv/articles/martin-teichmann-uncharted-4-interviiew
  Applied here: Phases 1 to 3 already lock resources, scale, and
  silhouette before detail. The transferable upgrade is the near-
  final sample: finish one slice of the can (for example the neck,
  lip, and tab at final subdivision and bevel settings) and judge it
  at final camera distance before sharpening the whole model, so
  bevel cut counts (about four on the lip, about three on smaller
  edges) are calibrated once instead of iterated per cluster.
- **Detail must earn its place at the viewing distance, judged on the
  macro read, not the cage.** Teichmann's optimization rule is "Does
  that detail add to the look here?", with silhouette detail usually
  paying off, and he checks the macro picture by stepping back,
  squinting, or using thumbnails because micro detail loses the
  overall look (same source as above). Applied here: this is the
  production form of Phase 5's distance cap. Judge every loop cut
  and bevel in object mode at final framing and at thumbnail size;
  a sharpening pass that only reads zoomed into the top recess is
  deleted, not kept because the reference photo shows it.
- **Named, organized parts are part of the asset, because other teams
  consume the file.** Le notes environment artists also set the asset
  up correctly for rigging, lighting, and design, and that organizing
  and naming parts saves headaches downstream (Callisto Protocol
  source above). Applied here: the can, tab, and rivet are already
  separate objects in Phase 6. Name them as parts (body, tab, rivet),
  keep references in their own locked collection until deletion, and
  keep the pre-mirror-apply incremental save, so lighting, label, and
  animation stages (parts 2 to 5) inherit a file they can navigate
  without the modeler present.
- **Variants are planned, not improvised.** Le produced rusty, broken,
  and burnt variants of the fusebox and chose per environment (same
  source). Applied here, labeled inference: a product can has the
  same fork in miniature, clean hero versus dented or condensation-
  covered (part 4 announces droplets). Decide before UV and label
  work whether variants share the body mesh, because that decision
  changes what the label texture must cover. No variant workflow is
  claimed from the video, which models one clean can.

### Agent automation

Executable checks that convert the manual judgments above into gates.
No result is claimed in advance; each gate records what it measured.

1. **Prop manifest before modeling.** Write `can-manifest.json` with
   target height_cm 12.3, diameter_cm 6.6, closest camera distance,
   moving parts (tab, rivet), reference image paths, HDRI path and
   resolution, and the planned stages. Fail Phase 1 if any field is
   empty. Why: it is Le's information sheet as a file an agent can
   check, replacing "pretty close" with recorded numbers.
2. **Dimension gate, scripted.** After Phase 3 and again after the
   Phase 6 proportion pass, read the body object's bounding box in
   Blender Python (`obj.dimensions`) and log height and diameter
   against the manifest. Flag any deviation the modeler did not
   record as intentional, especially the by-eye Shift+Z thickening,
   which must update the manifest or be reverted. Why: scale is the
   skill's core claim (depth of field, reflections), so it is
   measured, not eyeballed twice.
3. **Reference-lock audit.** Before Phase 4, list reference objects
   and assert each is unselectable (`hide_select` true) and in the
   reference collection; after Phase 6, assert no reference objects
   remain. Why: Phase 2 locks references by hand in the outliner;
   the audit proves the lock held and that cleanup happened.
4. **Near-final slice gate.** Before sharpening the whole can, render
   the finished neck/lip/tab slice at final camera framing and at
   thumbnail size, and record the bevel cut counts and loop-cut
   positions that passed. Apply those recorded settings to the rest
   of the model; re-render the slice if settings change. Why:
   Teichmann's one-area-to-final and thumbnail checks, made into a
   recorded calibration instead of per-cluster iteration.
5. **Modifier and naming audit before handoff.** List every object
   with its modifier stack and assert: body, tab, and rivet are
   separate named objects; subdivision level matches the manifest;
   mirror is applied only on the saved incremental copy, with the
   pre-apply file present; scene units are centimeters, clip start
   0.1, merge distance about 0.01 recorded where set. Why: parts 2
   to 5 (lighting, label, droplets, animation) consume this file,
   and Le's naming/organization point is only real if it is checked.
6. **Engine-export fork, recorded.** If the can is ever exported to a
   game engine, record in the manifest that this subdivision model
   is the high-poly and a separate mid-poly/low-poly plus bake is
   required, per the Callisto Protocol workflow above. Never export
   the subdivided mesh as the game asset by default. Why: it stops
   a product-viz finish silently becoming a production asset.
