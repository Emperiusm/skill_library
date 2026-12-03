---
name: single-photo-objects-houdini-growth-sculpture
description: "Grow a sculpture from 682 objects photographed once each over a year of travel: rebuild each from its single photo with ML models, normalize heights onto a log scale in Houdini, scatter about 30,000 instances in photo-date order onto a procedural coral structure, and fit almost 700 textures into VRAM with vertex attributes for Redshift. Trigger when a collection of photographed objects must become one readable, time-ordered sculpture."
---

# Borrowed Matter: Single-Photo Objects Grown into a Houdini Sculpture

## Purpose

This skill reconstructs the workflow from myshli's "Grew a sculpture out of 682 objects I photographed over a year of travel" (r/Houdini, 2026-12-02) so another agent can follow the same process: rebuild one object from each single phone photo, then grow a sculpture whose height is time. Every phase has three parts: **Do** (the action), **Check** (how the human verifies it), and **Why** (the principle). The core method is: one photo per object, height as time in strict date order, and vertex attributes where textures do not fit.

## Source

Creator: myshli. Work: "Organic Growth: Borrowed Matter", published online as a Gaussian splat at borrowed-matter.myshli.com (linked in the post, not opened in this run).

Source: https://www.reddit.com/r/Houdini/comments/1yb49oh/grew_a_sculpture_out_of_682_objects_i/ (r/Houdini post 1yb49oh, score 53, 2 comments, posted 2026-12-02 12:09 ET).

Evidence: full post text read firsthand (about 1,100 characters) plus both retrieved comments, which add no technique. The native Reddit clip was not frame-reviewed, and no workflow detail here depends on it. The linked Vimeo process clips were not opened (no live browser in this loop); their titles are quoted from the post text only, and no workflow detail is claimed from them. No ML model names, Houdini version, Redshift version, mesh counts per object, VRAM figure, or render time is stated.

## Tools used

Tools used: **Houdini** (growth setup, cleaning, normalization, scatter, decimation per a linked clip title), **unnamed ML models** (single photo to four views, then mesh), **Redshift** (render), **Gaussian splat** (online presentation). No model names or versions are stated; do not guess them.

## Phase 1: Photograph one object per encounter, rebuild it from the single photo

**Do**
1. Over a year, while the author's family moved through 12 countries, take one phone photo of each object that caught the eye and walk on. Examples named: "a parking bollard in Seoul, a payphone in Tokyo, coral a storm threw onto a beach in Thailand".
2. Rebuild each object in 3D from that single photo "with ML models (four views first, then the mesh)". No model names, view-generation settings, or mesh-cleanup parameters are stated.

**Check**
- Each of the 682 objects must survive as a recognizable rebuild from one photo. No acceptance check, success rate, or rejected-object count is stated. Do not claim one.

**Why**
One photo per object is the constraint that makes the collection possible (a year of travel, no scanning rig), and the four-views-then-mesh order is the stated ML route: views first, mesh second. The constraint is also the quality risk, and the post states no quality gate for it.

## Phase 2: Normalize heights on a log scale, scatter in photo-date order

**Do**
1. In Houdini, clean and normalize all 682 meshes.
2. Map their real heights onto a log scale: "a 1 cm brooch next to Taipei 101 at 508 m". The log scale is what makes a 50,800x height range readable in one sculpture.
3. Scatter "about 30,000 instances onto a procedural coral structure, strictly in photo-date order. So height is time, and every country ends up as its own layer."

**Check**
- Height must read as time and country as layer: the ordering check is the date order of the instances up the structure. No instance-count-per-country or layer-boundary check is stated.

**Why**
Date order turns a pile of objects into a timeline: the sculpture's vertical axis is the year, and each country's layer is a contiguous band. The log scale is what keeps the smallest and largest objects in the same structure without the brooch disappearing or Taipei 101 swallowing the rest.

## Phase 3: Solve the VRAM problem with vertex attributes and proxies

**Do**
1. Face the stated constraint: "almost 700 unique textures didn't fit in VRAM".
2. Put albedo into vertex colours, and metallic and roughness "into a second vertex attribute".
3. Put "every object into a proxy" for the Redshift render. The author: "The part that took the longest" was this Redshift step.
4. Present the whole thing online "as a Gaussian splat you can turn and click" (linked, not opened).

**Check**
- The render must fit in VRAM with almost 700 unique textures represented as vertex data. No VRAM figure, vertex-count figure, or render time is stated. The check is the author's statement that this step took the longest, not a measured result.

**Why**
Vertex attributes move the texture problem from texture memory to vertex data: albedo, metallic, and roughness travel with the mesh instead of as 700 separate textures. Proxies keep the render scene manageable. The trade is stated implicitly by the method itself: per-vertex colour cannot carry the same detail as a unique texture, and the post does not claim otherwise.

## Failure modes

- **No quality gate for single-photo rebuilds.** 682 objects, no success rate or rejection count stated. Do not present the rebuild step as validated.
- **No numbers for the VRAM fix.** No VRAM figure, vertex count, or render time. The workaround is recorded as the author's method, not as a measured saving.
- **Process clips not opened.** The Vimeo links (project presentation, one-photo-to-3D, flight through the layers, splat training and decimation in Houdini) were not opened in this run. The decimation step is named only in a link title; no decimation parameter is claimed here.
- **Unnamed ML models.** The four-views-then-mesh route is stated; the models are not. Do not substitute a named model (such as MoGe-2, which appears in a different library skill) for this workflow.

## The human method, distilled

1. **One photo, one object, no rig.** The collection exists because the capture cost was one phone photo per encounter.
2. **Height is time.** Log-scale heights plus strict date order make the sculpture a readable timeline, not a pile.
3. **Move the data where it fits.** When 700 textures do not fit in VRAM, the textures become vertex attributes and the objects become proxies, and the longest step in the project is the one that solves the fit.

**Depth status:** PARTIAL. Full post text plus both comments. No ML model names, no Houdini node or parameter detail, no VRAM or vertex figures, the Vimeo process clips were not opened, and the clip was not frame-reviewed. What would reach FULL: the Houdini setup (scatter, log-scale mapping, proxy, and vertex-attribute wiring) and the named ML models with their settings. Distinct from the library's MoGe-2 single-image GSplat skill: this is a 682-object collection with a log-scale growth scatter and a vertex-attribute VRAM workaround, not a single-image splat.
