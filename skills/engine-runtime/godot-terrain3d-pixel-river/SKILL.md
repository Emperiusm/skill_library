---
name: godot-terrain3d-pixel-river
description: "Make a pixel-art river in Godot with Terrain3D: generate the river path and water with the terrain3d_scatter water-path add-on, apply the PSX-style pixelation water shader, contain waterfall tops with a TerrainArea node in Paint mode, and check the three stated failure modes (steep-slope cut-off, tight-curve pinching, overlap face ordering). PARTIAL: full post plus all comments including the add-on author's replies; no shader parameters, add-on version, or Godot version stated, and the clip was not frame-reviewed. Trigger when a Godot game needs a retro pixel river on Terrain3D terrain. Variant, distinct from godot-terrain3d-heightmap: water-path generation plus a pixel shader, not heightmap editing."
---

# Pixel River in Godot: Terrain3D Water Path plus PSX Water Shader

## Purpose

This skill reconstructs the workflow from the author's post and comments, step by step, so another agent can follow the same process. Every phase has three parts: **Do** (the action), **Check** (how the human verifies it), and **Why** (the principle). The core method is: generate the river path and water with the add-on, then make it read as pixel art with the shader, and fix the terrain where the water escapes.

## Source

Creator: evoshostudios. Reddit post: https://www.reddit.com/r/godot/comments/1ya93g7/i_made_this_cool_pixel_river_in_godot_terrain3d/ (r/godot post 1ya93g7, score 134, 5 comments, all retrieved). Video: https://v.redd.it/1npjye37ez4i1. 2026-12-02 scout run, audit 1. Add-on author Single_Swing1859 replied in the comments. This is a variant of `godot-terrain3d-heightmap`: that skill covers Terrain3D heightmap editing, tessellated rendering, and decoupled collision; this one covers the water-path add-on built on Terrain3D plus a pixel-art water shader. Do not merge their settings.

## Tools used

**Godot**, **Terrain3D**, **Terrain3D Water path add-on** (`terrain3d_scatter`, aL1-robot, https://github.com/aL1-robot/terrain3d_scatter), **PSX-style water surface pixelation shader** (https://godotshaders.com/shader/psx-style-water-surface-pixelation-waves-scrolling-textures/, shader page linked in the post, not opened in this run). No Godot version, add-on version, or shader parameter is stated; do not claim any.

## AAA studio practice

No named AAA studio case for a pixel-art river on Terrain3D was found, and none is claimed; the pixelation is this skill's stylization. The practices below are the AAA river and water discipline behind the add-on's three jobs: spline-driven water generation, flow-driven foam, and baked/simulated water assembled for artists to control.

- **Splines in, water surface and terrain texturing out.** On Far Cry 5, Ubisoft Montreal's procedural pipeline had artists lay down a network of curves and splines defining rivers and other water bodies, and procedural generation then created the water surface, waterside assets, and terrain texturing from spline parameters such as width. The tools ran sequentially and exported data for later tools, so the freshwater tool's water mask fed the biome tool, and nightly builds refreshed the whole world. The discipline to borrow is the contract: the spline is the single source of truth for path, width, surface, and banks, and a hand edit to the terrain after generation must be recorded as a divergence from the spline, not silently re-generated away. Sources: https://christianjmills.com/posts/procedural-tools-far-cry-5-notes/index.html and https://blog.playstation.com/archive/2018/03/22/how-the-stunning-open-world-of-far-cry-5s-hope-county-montana-was-created
- **River flow is a vector field, foam is a threshold, churn is depth.** In the GDC 2012 "Water Technology of Uncharted" talk, Naughty Dog's Carlos Gonzalez-Ochoa and Doug Holder described Uncharted's water across puddles, streams, rivers, pools, lakes, and ocean, with the river case driven by scrolling UVs of a normal map by a vector field, depth-based refraction jitter and coloring, foam movement from a threshold operation on a gradient field, and churn as further depth-based coloring with a foam texture modulating water depth, all artist-controlled. The lesson for this skill is diagnostic: when foam repeats or reads wrong, the cause is in the flow field, the foam threshold, or the depth coloring, three separate controls, not one "water look" slider. Sources: https://www.slideshare.net/slideshow/water-technologyofunchartedgdc2012/12977478 and https://www.naughtydog.com/blog/naughty_dog_at_gdc_2012
- **Simulate, then bake into artist-controlled deformations.** For Horizon Forbidden West, Guerrilla processed Houdini simulations into localized water surface deformations, assembled them into wavefronts, and built tools for artists to control their shape and animation. The sim is therefore an input to an authored surface, not the surface itself, which is the same split as this skill: the add-on's simulation is the intended mode for branching rivers, and the hand-shaped terrain in Phase 3 is the authored correction where the generated surface escapes. Source: https://advances.realtimerendering.com/s2022/index.html
- **Foam where water meets something, dispersed, not tiled.** In Rare's SIGGRAPH 2018 "Technical Art of Sea of Thieves" talk, foam was generated at wave peaks and around objects intersecting the water surface within a camera-centered window using depth-buffer comparisons, progressively blurred with feedback to simulate dispersion, blended with artist-authored textures, and varied by calm, normal, or stormy state. A single repeating foam texture is the opposite of that practice: foam placement is driven by depth and peaks, and its repetition is broken by dispersion and authored variation. The repeating foam in this skill is therefore recorded as an open defect with a named direction (depth/peak-driven placement plus a second, offset foam layer), not as a settings fix, since no foam fix is stated in the source thread. Source: https://history.siggraph.org/wp-content/uploads/2022/09/2018-Talks-Ang_The-Technical-Art-of-Sea-of-Thieves.pdf

**Agent automation (this skill only, no settings imported)**

1. Write a `river-manifest.json` before accepting the river: spline/path name, one entry per segment with slope, curve radius, and whether it branches, the add-on version and Godot version as read from the project (record "unstated" if absent, do not invent either), the shader file path, and the foam texture path as read from the shader. Refuse to call the river done until every segment has an entry.
2. Run the three failure-mode gates from the manifest, one verdict per segment: steep-slope cut-off (path present or cut off), tight-curve pinching (none, or pinching at the near edge), and overlap face ordering (correct top face, or confused). Record the verdict per segment; a segment that fails its gate goes back to terrain shape, curve radius, or overlap layout respectively, per Phase 4, not to a shader change.
3. Branching gate: if any segment branches, verify simulation mode is on and record it in the manifest. Non-simulated branching water is a known weak spot in blending per the add-on author, so a branching river rendered without simulation is flagged as expected-to-blend-poorly before any visual check.
4. Foam and containment acceptance renders: render the river from the gameplay camera and from directly overhead, plus a close view of the waterfall top before and after the TerrainArea Paint-mode shaping. Record in the manifest whether foam repetition is visible in each view and whether water escapes at the waterfall top. The foam verdict stays open until a non-repeating placement is implemented; do not mark the foam defect fixed on the strength of a single flattering angle.

## Phase 1: Generate the path and water with the add-on

**Do**
1. Use aL1-robot's add-on for Terrain3D path and water generation. The author: "I combined aL1-robot's add-on to terrain3d path and water generation with the pixel art water shader and I think it came out really nice."
2. Use simulation for branching rivers. The add-on author states: "Regarding branching rivers, its meant to be used with simulation. Still looking into how to improve blending non simulated water mesh."
3. Know the add-on's origin: the add-on author states the river path "was a last minute idea, i really just needed a fast scattering tool for foliage" and that "The simulation is much improved in the latest release with water interaction and obstacles."

**Check**
- The river follows its path and the water sits in the terrain. Branching water that is not simulated is a known weak spot in blending, not a settings error.

**Why**
The add-on generates the path and the water together, so the river does not have to be hand-placed against the heightmap. The simulation is the intended mode for branching water, not a later polish step.

## Phase 2: Apply the pixel-art water shader

**Do**
1. Apply the PSX-style water surface pixelation shader (pixelation, waves, scrolling textures, per the shader page slug) over the generated water.
2. Accept the one stated defect as open: "Still need to work on the repeating foam texture though."

**Check**
- The chunky pixel foam reads as retro while sitting in 3D space (commenter asror_tme: "The chunky pixel foam gives it a great retro vibe while still sitting nicely in 3D space"). The foam repetition is the visible failure: it repeats, and no fix is stated.

**Why**
The shader is what makes generated water read as pixel art instead of smooth 3D water. The foam is part of that read, so a repeating foam texture breaks the illusion even when the path and the shader are right.

## Phase 3: Contain the water and shape the terrain by hand

**Do**
1. To contain water at the top of a waterfall, add a TerrainArea node (available on the latest release, per the add-on author) set to Paint mode, and manually shape the terrain.
2. Use the newer manual carving tools the add-on author mentions: "More tools were added to allow you to carve the terrain manually."

**Check**
- Water stays where it should at the waterfall top. The check is visual: the shaped terrain holds the water instead of letting it escape over the edge.

**Why**
Generated water follows the generated path; containment at a waterfall is a terrain-shape problem, and Paint mode puts the shape back under human control instead of regenerating the path.

## Phase 4: Check the three failure modes before trusting the path

**Do**
1. Expect steep-slope behavior: the author reports the add-on "seems to do some auto manipulation of the terrain3d heightmap to make sure that a path3d is supported. If the difference is too high, it seems to just cut off, like behind the 3rd slope in the video."
2. Expect pinching on tight curves: "it seems to handle it okay with a bit of pinching at the near edge."
3. Expect overlap confusion: "overlaps get very confused on which faces to render on top of which. Maybe I could explore that more to see if I can fix overlaps."

**Check**
- Check steep slopes for cut-off paths, tight curves for pinching at the near edge, and overlaps for wrong face ordering. All three are author-observed, in reply to asror_tme asking how the shader handles bends and steeper slopes.

**Why**
Each failure mode is a different cause: heightmap auto-manipulation hitting its limit, curve geometry pinching, and face ordering at overlaps. Naming which one is happening decides whether the fix is terrain shape, curve radius, or overlap layout.

## The human method, distilled

1. Combine a generator with a look. The add-on makes the river; the shader makes it pixel art. Neither alone is the result.
2. Use simulation for branching water. Non-simulated water blending is a known weak spot, not a settings error.
3. Shape the terrain by hand where water must be contained. Paint mode is the fix at waterfall tops.
4. Check slopes, curves, and overlaps separately. Cut-off, pinching, and face-order confusion are three different defects with three different fixes.

## Failure modes

- **Repeating foam texture.** Stated by the author as unresolved. No fix is given; do not claim one.
- **Steep-slope cut-off, tight-curve pinching, overlap face ordering.** All three are author-observed; check each separately before redesigning the river.
- **Expecting shader parameters.** None are stated in the post or comments. The shader page was not opened in this run; get its parameter list from the linked page before tuning.

**Depth status:** PARTIAL (full post text plus all 5 comments, including the add-on author's replies; no shader parameters, add-on version, or Godot version stated, and the native clip was not frame-reviewed).
