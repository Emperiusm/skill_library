---
name: blender-soda-can-product-modeling
description: "Model a hard-surface product prop in Blender at real-world scale for a product animation: measured reference rig (12.3 by 6.6 cm can), locked unselectable references, 20-vertex cylinder profile by extrude-and-scale rings, asymmetric detail under Mirror, subdivision sharpening with loop cuts and bevels judged at render distance, centimeter-scale clip and merge retuning. Trigger when modeling a small product prop that will be lit, labeled, and animated, or when scale accuracy matters for depth of field."
---

# Soda Can Product Modeling in Blender (Part 1: Modeling)

## Purpose

Reconstructs part 1 of Ryan King Art's 5-part soda can product animation
series: modeling the entire can. Parts 2 to 5 (lighting/materials/UV,
label texture in Blender, water droplets/render/composite, spin
animation) were announced but unpublished when this was audited; do not
invent them. Every phase has Do, Check, and Why.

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

**Depth status:** FULL for part 1 (full manual captions, comments
mined). Parts 2 to 5 pending publication; extend this skill when they
land instead of guessing their workflows.
