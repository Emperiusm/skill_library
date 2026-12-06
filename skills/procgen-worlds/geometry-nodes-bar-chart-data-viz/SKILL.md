---
name: geometry-nodes-bar-chart-data-viz
description: "Build an animated 3D bar chart of population by country in Blender 4.5.0 with Geometry Nodes: Extrude Mesh (Faces, Top, Offset 0.200, Individual) plus Transform Geometry (Translation X -1.11 m, Y -1.25 m, Rotation X 90 deg) for the extruded number labels, country text and flag textures, Principled BSDF bars (Roughness 0.850, IOR 1.500), Cycles GPU render and a compositor Alpha Over finish. PARTIAL: no captions or transcript; workflow reconstructed from 12 frames read firsthand from a media download plus the video description. Trigger when a dataset must become a readable animated 3D chart instead of a flat graphic."
---

# Geometry Nodes Animated 3D Bar Chart (Population by Country)

## Purpose

This skill builds an animated 3D bar chart the way Ryan King Art does it: real
data in, extruded bars out, country labels and flags on the bars, a Cycles
render finished in the compositor. Every phase has three parts: **Do** (the
action), **Check** (how the human verifies it), and **Why** (the principle).
The core method is: source real numbers, extrude by value, label every bar,
render the chart like a scene.

**Depth status: PARTIAL.** No captions or transcript exist for this video, so
no spoken wording is quoted. The workflow below is reconstructed from 12
frames read firsthand from a media download (depth-escalation download 2 of 2)
plus the video description. Every value given is frame-read; node values and
animation steps that are not legible in the frames are not invented.

## Source

- Video: "Animated 3D Bar Chart Data Visualization with Geometry Nodes 📊
  (Blender Tutorial)" by Ryan King Art —
  https://www.youtube.com/watch?v=LlOWIdSuL9I (1,713 s, 4,152 views per
  scanner metadata, uploaded 2026-12-04). Scout audit 2026-12-06, audit 7.
- Same series as the census density-map skill
  (`blender-geometry-nodes-data-visualization`): that skill extrudes a
  density map; this one extrudes ranked bars with labels and flags. Different
  chart, different node setup, same creator and series.
- Project files sold (Gumroad / Patreon / Superhive / Fab / CGTrader /
  BlendSwap / TurboSquid); the workflow below uses only what the frames and
  description show.

## Tools used

Blender 4.5.0 (Geometry Nodes, Shading workspace, Compositor, Cycles GPU
Compute, frame-read from the status bar); data: World Population Review,
"Total Population by Country 2026"; HDRI: Poly Haven "blue_photo_studio";
font: Google Fonts "Cantata One"; flag images from Pixabay (India, China,
USA, Indonesia, Pakistan, Nigeria, Brazil). Render: Resolution X 2048 px
(frame-read), 30 fps, PNG output, Color Depth 16, timeline End 250.

## Phase 1: Source real population data

**Do**
1. Start from World Population Review's "Total Population by Country 2026"
   page (frame 0 shows the page: "Total Population by Country", "The Economic
   Power of Large and Small Nations", "Countries by Letter").
2. Take the ranked country totals as the chart's input values. The bars the
   video builds are labelled 1.476 (India), 1.412 (China), and the USA bar
   (frame 6, frame-read).

**Check**
- The data source is a real population table, not invented numbers: the
  World Population Review page is the on-screen source in frame 0.

**Why**
A data visualization needs real data as its input. The ranking is the
contract for what the bar heights will mean.

## Phase 2: Extrude the number labels with Geometry Nodes

**Do**
1. In the Geometry Nodes editor, build the extrusion network (frame 2,
   frame-read): Mesh → **Extrude Mesh** (Faces, Top, Mesh Selection, Offset
   **0.200**, Individual checked) → **Transform Geometry** (Translation X
   **-1.11 m**, Y **-1.25 m**, Z 0; Rotation X **90°**, Y 0°, Z 0°; Scale 1.000
   on all axes) → **Join Geometry** → Group Output (Geometry).
2. The viewport result (frame 2): extruded 3D number text (".000" visible),
   i.e. the numeric labels are geometry, not overlaid text.

**Check**
- The numbers must read as solid extruded text in the viewport before any
  material work. Frame 2 is that check.

**Why**
Extruded labels live in the same 3D space as the bars, so they catch the
same light and occlude the same way. A flat overlay would float above the
chart and break the render.

## Phase 3: Label each bar with its country name and flag

**Do**
1. Add a country-name text object per bar ("India" in frame 4, frame-read)
   and a flag image on a plane beneath it (India flag: saffron, white, green
   with the navy chakra, frame 4).
2. Flag sources are Pixabay vectors (India, China, USA, Indonesia, Pakistan,
   Nigeria, Brazil, per the description).

**Check**
- Every bar carries its name above and its flag below: frame 6 shows "1.476
  India" with the India flag and "1.412 China" with the China flag.
  [Inference: the 1.476 / 1.412 figures are billions of people, matching the
  World Population Review 2026 totals; the video never states the unit on
  screen in the frames reviewed.]

**Why**
A bar without a label is just a rectangle. Name plus flag is what turns the
extrusion into a chart a viewer can read without a legend.

## Phase 4: Shade the bars with Principled BSDF

**Do**
1. In the Shading workspace, give each bar a Principled BSDF (frame 6,
   frame-read): Base Color set per country (India yellow), Metallic **0.000**,
   Roughness **0.850**, IOR **1.500**, Alpha **1.000**, Thin Wall checked.
2. Keep the bar colours distinct per country: India yellow, China red, USA
   blue (frames 8 and 10).

**Check**
- The bars must read as separate solid colours at a glance: frame 8 (front
  orthographic) shows yellow, red, and blue bars under the "Total Population
  by Country 2026" title.

**Why**
Colour is the second encoding after height: a viewer reads the tallest bar
first, then the colour to know which country it is. Roughness 0.850 keeps
the bars matte so the colour, not a specular highlight, carries the read.

## Phase 5: Animate the bars and render in Cycles

**Do**
1. Animate the bars rising: frame 8 shows the front orthographic view with
   the bars mid-rise and the timeline at frame 174 of 250.
2. Render with Cycles, Device GPU Compute (frame 10, frame-read).
3. Finish in the Compositor (frame 10, frame-read): Render Layers → Alpha
   Over nodes → Composite, with the final image showing the three bars
   (India yellow, China red, USA blue) with flags and country names below.

**Check**
- The finished frame must read as a chart: title on top, bars in the
  middle, names and flags at the base. Frame 10 is that check.

**Why**
The compositor finish is what makes the render presentable: the chart is a
scene, and the Alpha Over chain is how the render layers become the final
image.

## The human method, distilled

1. **Real data in, ranked bars out:** the World Population Review table is
   the input; the bar heights are the output.
2. **Labels are geometry:** extrude the numbers and names in 3D instead of
   overlaying flat text.
3. **Colour is the second encoding:** height first, country colour second,
   flag third.
4. **Two numbers drive the extrusion:** Extrude Mesh Offset 0.200 and the
   Transform Geometry translation; record those, not the whole node tree.

## Failure modes

- **Flat-looking bars.** A Principled BSDF with low roughness turns the bars
  into mirrors; the video's 0.850 keeps them matte and readable.
- **Unlabelled bars.** Extrusion without the name-and-flag step is a set of
  coloured rectangles, not a chart.
- **Animation steps not recoverable.** No keyframe values are legible in the
  frames reviewed and none are invented: the rise is visible (frame 174 of
  250) but its easing and key positions are not stated. A transcript would
  add the narration and the animation steps; it would not change the
  frame-read values.
