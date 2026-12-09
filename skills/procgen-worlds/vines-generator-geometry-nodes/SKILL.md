---
name: vines-generator-geometry-nodes
description: "Build a curve-driven Vines Generator in Blender Geometry Nodes: low-poly alpha-cut leaf cards (scale 0.4 applied), an editable Bezier curve path with extrudable ends, and modifier controls for offset (0.02, absolute), noise strength/scale/seed/details/distortion, leaf minimum distance, leaf seed, and leaf min/max scale. PARTIAL: full captions + 12 storyboard frames; node graph illegible at storyboard resolution, node names not claimed. Trigger when editable, placeable vines are needed from a curve rather than a regenerated scatter."
---

# Vines Generator with Geometry Nodes (Blender)

## Purpose

This skill builds a vines generator driven by an editable curve. Every phase has three parts: **Do** (the action), **Check** (how the human verifies it), and **Why** (the principle). The core method is: drive the vine from an editable Bézier curve, scatter low-poly alpha-cut leaves along it, and expose the look as modifier controls (offset, noise, leaf spacing, scale, seeds).

## Source

Video: "Create a Vines Generator with Geometry Nodes (Blender Tutorial)" by Ryan King Art — https://www.youtube.com/watch?v=Ge-t_phusBw (48:20, 176 views). Evidence: full captions (1,634 segments) and the description, read firsthand, plus 12 storyboard frames reviewed. Product files are sold separately (Gumroad/Patreon/Superhive); the tutorial rebuilds the generator. Scout audit 2026-12-08, audit 6.

## Tools used

Blender Geometry Nodes; a Bézier curve object as the vine path; leaf texture from AmbientCG (LeafSet029) and bark texture from Poly Haven (bark_bluegum); HDRI from Poly Haven (whipple_creek_gazebo). No Blender version stated in the captions retrieved; do not claim one.

## Phase 1: Prepare low-poly leaf cards from a texture

**Do**
1. Download the leaf set (LeafSet029 from AmbientCG, per the description).
2. Add the leaf objects and scale one down: the captions record "scale this object down, and I'll type a 0.4, just 0.4 … and I'll hit Ctrl A and just apply the scale."
3. Cut around the leaf with the knife tool (K), "a little bit outside of the leaf … keep it low poly, and then also it's going to use the transparency on the edge to make the edge look a bit sharper and crisper."
4. Bend the flat leaf so it is not perfectly flat (side view check in the captions), then separate islands so "each leaf [is] a separate object" (subdivisions set to 1, "pretty low resolution", per the captions).

**Check**
- The leaf must read from the side, not just head-on: a perfectly flat card is the failure the bend fixes. The alpha edge must stay crisp: cutting outside the leaf is what preserves it.

**Why**
Leaves are cards with transparency, not modelled geometry. Low-poly plus alpha is the budget; the bend is what stops the card from reading as paper.

## Phase 2: Drive the vine from an editable Bézier curve

**Do**
1. Add a Bézier curve (Shift+A → Curve), scale it down ("maybe so it's half the size"), and edit its handles: "select the curve handles and you can move them around and scale them and rotate them to place the vines."
2. Extend a vine by selecting an end handle and pressing E to extrude.
3. To add the generator to an existing project: open the product file, File → Append, locate the downloaded folder, and append the generator object (captions).

**Check**
- Handles must move, scale, and rotate the vine in Edit Mode: if the vine only moves as a whole object, the curve drive is not wired. Extruding an end must lengthen the vine along the curve.

**Why**
A curve-driven generator is editable after the fact. The artist places vines by moving handles, not by re-running a generator, and the same object works in any scene by append.

## Phase 3: Expose the look as modifier controls

**Do**
1. Offset: the captions show turning "this offset to something like a 0.02" and turning on absolute offset.
2. Noise: noise strength randomizes vine direction ("if you want to make them more random, you can turn up that noise"), with noise scale, a randomize/seed control ("change that for a seed"), "details one and two for the noise", and a noise distortion value.
3. Leaves: a minimum distance between leaves, a leaf seed ("change the seed of the leaves if you don't like where they are"), and smallest/largest leaf scale values.

**Check**
- Each control must change only its own thing: offset moves the vine off the surface, noise changes direction, leaf seed changes placement, leaf scales change size range. A control that changes two things is miswired.

**Why**
A generator product is its controls. The node graph is the implementation; the offset/noise/leaf controls are what the buyer actually touches, and the tutorial's value is naming them with values (0.02 offset, 0.4 leaf scale).

## Limitation, stated plainly

The Geometry Nodes graph itself is not recoverable from the evidence reviewed: node names are not spoken in the captions (a node-name search across all 1,634 caption segments returned only the Bézier-curve setup), and the 12 storyboard frames are 320 px wide, so node labels are illegible (one frame shows a "Vines Thickness" group box, unreadable beyond the title). No node names are claimed in this skill. A media download with full-resolution frames would add the node graph; none was attempted, because captions were obtainable and the download allowance is reserved for caption-less audits.

## AAA studio practice

SpeedTree is the AAA precedent for curve-and-number vegetation generation. Its co-founder describes the method as procedural: curves and numbers go into an algorithm that generates the tree, changing them changes the tree, and one button randomizes a similar-but-different variation to populate a unique forest quickly. The common misconception the same account corrects is that SpeedTree generates trees on the fly in game; it is an offline procedural tool, and artists generate a wholly unique forest in development, touch it up and arrange it by hand, while the runtime handles loading, culling, level-of-detail, lighting and wind effects for entire forests. Source: https://www.pcgamer.com/from-the-elder-scrolls-to-the-us-secret-service-where-videogame-trees-come-from

The vine-specific AAA-adjacent practice is SpeedTree 10's physics-based Vine Generator, which creates hanging, drooping and crawling vines that respond to gravity and environmental geometry, alongside a Rules scripting system in Lua for custom dashboards that combine properties into single controls and automate repetitive modeling. That is the production form of this skill's modifier controls: one exposed control should combine the properties an artist actually changes, and vines should react to the surface they grow on rather than float through it. The SpeedTree source is a vendor product page, labeled as such, not a shipped-title case study, and no claim is made that any named game used this vine generator. Source: https://www.motionmedia.com/speedtree-pro-annual/

Far Cry 5 supplies the world-scale discipline this single-vine generator lacks. Ubisoft Montreal built an ecosystem of Houdini and Houdini Engine procedural tools that generated freshwater networks, cliffs and vegetation as interlinked features, with biome recipes reacting to terrain humidity, slope and sunlight, and vegetation patterns that could be rebuilt nightly. The spline pattern is the direct transfer: designers sketch layouts for roads, rivers, fences and power lines with splines, and the tools repopulate vegetation when terrain changes, clearing trees from roads and power lines. A vine generator that cannot re-run cleanly after its curve moves, or that leaves vines floating after the surface moves, fails that discipline. Source: https://blog.playstation.com/archive/2018/03/22/how-the-stunning-open-world-of-far-cry-5s-hope-county-montana-was-created

**Agent automation**

Keep a `vines-manifest.json` beside the generator, written by the agent, with: `leaf_scale` (0.4, the author's recorded value), `offset` (0.02 with absolute offset on, the author's recorded value), `noise_seed`, `leaf_seed`, `leaf_min_scale`, `leaf_max_scale`, `leaf_min_distance`, and `node_graph_status` (unrecovered, until a full-resolution graph is inspected; the node names in this skill stay unclaimed).

Agent-executable gates:

1. Value-record gate: read the modifier values from the file and write them into the manifest. The 0.02 offset and 0.4 leaf scale are the tutorial's values, recorded here as the author's, not as recommended defaults for other scenes.
2. Seed-determinism gate: set the noise and leaf seeds, record a placement hash (for example a hash of leaf positions), change the seeds, restore them, and check the hash matches. A generator whose restored seeds do not reproduce the same vine is not deterministic, whatever its controls claim.
3. Curve-edit gate: move a Bezier handle, extrude an end, and confirm the vine follows the edited curve without regenerating leaf placement from scratch. If editing the curve re-rolls leaf seeds, record that as a defect; the skill's Phase 2 promise is placement by handles, not regeneration.
4. Card-acceptance gate: render the vine at near, middle and far distances and record whether the alpha edge stays crisp and the bend reads from the side at each distance. A card that reads as paper at any distance fails Phase 1's bend check at that distance.
5. Graph-recovery gate: the manifest keeps `node_graph_status` as unrecovered until node names are read from a full-resolution frame or the product file. No node name may be added to the skill from storyboard frames.

## The human method, distilled

1. **Cards, not geometry, for leaves.** Alpha edge, slight bend, low poly.
2. **Curves place vines.** Handles and extrusion, not regeneration.
3. **Controls are the product.** Offset 0.02, noise seed, leaf spacing and scale range.

**Depth status:** PARTIAL (full captions + description + 12 storyboard frames reviewed; node graph illegible at storyboard resolution; product file not inspected).
