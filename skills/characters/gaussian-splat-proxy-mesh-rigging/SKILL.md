---
name: gaussian-splat-proxy-mesh-rigging
description: "Rig a Gaussian splat in Blender by building a low-resolution proxy mesh from the splat (points to volume to mesh in Geometry Nodes), rigging the proxy with an existing rig, and parenting the splat to it; walking and jumping demonstrated, with the known defect that legs lag the body. PARTIAL: short post + 25 comments; no conversion parameters stated; rig not described. Trigger when a Gaussian splat needs to be animated in Blender and no mesh exists to skin."
---

# Gaussian Splat Proxy-Mesh Rigging (Blender)

## Purpose

This skill rigs a Gaussian splat in Blender when there is no mesh to skin. Every phase has three parts: **Do** (the action), **Check** (how the human verifies it), and **Why** (the principle). The core method is: a splat is still just points, so rig a low-resolution proxy mesh built from it and parent the splat to the proxy.

## Source

Post: "Procedurally rigging a gaussian splat spider (WIP)" by Br4mGunst — https://www.reddit.com/r/blender/comments/1yfg3pr/ (score 422, 42 comments; 25 retrieved). Evidence: the short post text and 25 comments, read firsthand, including the author's repeated recipe and the open leg-lag defect. The native Reddit clip was not frame-reviewed. Scout audit 2026-12-08, audit 1.

## Tools used

Blender; Geometry Nodes (points → volume → mesh); a pre-existing spider rig. No Blender version stated; do not claim one. The workflow is credited by the author to Houdini, but no Houdini step is shown in this post.

## Phase 1: Build a low-resolution proxy mesh from the splat

**Do**
1. Take the Gaussian splat (points only).
2. In Geometry Nodes, convert points to a volume, then the volume back to a mesh: "I made like a lowres proxy mesh from it (points to volume and from a volume back to mesh in geonodes)".
3. Do all rigging work on that low-resolution mesh.

**Check**
- The proxy must read as the spider's volume at low resolution: it is a stand-in for deformation, not a render mesh. No voxel size, density, or remesh parameter is stated in the evidence; do not invent one.

**Why**
A splat has no surface to skin. The proxy gives the rig something to deform, and the splat inherits the deformation by parenting.

## Phase 2: Rig the proxy with an existing rig, parent the splat

**Do**
1. Use a rig that already exists. The author: "I don't really make tutorials but I also had a spider rig laying around." Building the rig is not part of this workflow's evidence.
2. Parent the Gaussian splat to the rigged low-resolution mesh.
3. Animate walking and jumping on the proxy; the splat follows.

**Check**
- The spider must walk and jump in the clip. The author's own open defect is the check that fails: "the legs update relative to the body position. I couldn't figure it out on how to fix it." Commenter Dantarrion: "it doesn't look realistic. It is noticable that the body moves before the legs do, spiders don't move like that. I guess it's an IK thing, but I've seen people work around it." The author replies "I should look into it!"

**Why**
Parenting transfers motion, not correctness. A leg that follows the body instead of planting to the ground reads as floating. "Procedurally" in the post title means the proxy is generated, not that the rig is generated: no auto-rigging is claimed.

## The human method, distilled

1. **Points are not riggable; a proxy is.** Convert, rig the proxy, parent the splat.
2. **Borrow the rig.** The workflow assumes a rig exists; building one is not part of the evidence.
3. **Legs plant, bodies follow.** If the legs lag the body, the rig is wrong, however good the splat looks.

**Depth status:** PARTIAL (short post text + 25 comments; no frame review; no parameters for the points-to-volume conversion; the rig itself was not described). This is adjacent evidence for a rigging/retarget stage, not a fill: it is manual, WIP, splat-only, and has no skinning or retargeting.
