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

## AAA studio practice

The proxy-deformation idea in this skill is independently the production method for rigging splats. Bogdan Lazar's Houdini tutorial rigs and animates Gaussian splats with a proxy deformation workflow: import and segment the splats, build a KineFX skeleton, bind it to proxy geometry, drive it with APEX logic, and deform the splat by point deformation, finishing with Karma look development. The project files demonstrate the full setup. Source: https://80.lv/articles/free-tutorial-on-animating-rigging-gaussian-splats-in-houdini

That tutorial is Houdini and KineFX/APEX, not Blender Geometry Nodes, so do not present it as the same steps. The transferable AAA practice is the split it enforces: segment first, bind a skeleton to a proxy, deform points from the proxy, and keep the splat itself unskinned. The Blender version in this skill does the same split with a volume-derived proxy and parenting instead of point deformation, which is weaker: parenting moves whole splats with the proxy, while point deformation can move individual points. Record which mechanism was actually used; do not call parenting point deformation.

Production splat renderers treat a proxy mesh as a normal citizen, not a hack. Magnopus built a non-Niagara Unreal splat renderer because splats are all technically translucent and sorting them against other geometry was the hard problem; its observation is that rendering with scene proxies, static meshes and materials is the normal Unreal path, since those are the building blocks of almost every Unreal-rendered frame. Its renderer is reported at about 7 million splats at 60 fps, stated as the author's claim, not a measured result here. Source: https://www.magnopus.com/blog/how-i-ended-up-rendering-unlimited-gaussian-splats-in-unreal

Virtual-production practice makes the proxy's second job explicit: splats have no collision geometry, so a proxy mesh must be added for physics, navigation and character interaction, and proxy geometry is one of the five decisions a virtual-production splat workflow must settle, alongside format, LOD, frame rate and colour pipeline. Source: https://www.xgrids.com/us/blogs/tech-insights/unreal-engine-gaussian-splatting-virtual-production

**Agent automation**

Keep a `splat-rig-manifest.json` beside the blend file, written by the agent, with: `proxy_method` (the exact Geometry Nodes chain used, including the voxel size or density actually set, recorded from the file, never a default invented here), `rig_name`, `parent_link` (splat object to proxy object), `deformation_mechanism` (parenting or point deformation, as built), `segment_list` (which splat regions were segmented, if any), and `leg_lag_status` (open or fixed, with evidence).

Agent-executable gates:

1. Proxy-record gate: read the Geometry Nodes modifier values from the file and write them into the manifest. A proxy with no recorded voxel size or density is unverifiable; do not fill it with a guessed value.
2. Leg-plant gate: render a contact sheet of the walk, then for each leg record the frame the body starts moving and the frame the leg starts moving. If any leg starts more than 0 frames after the body, log the frame delta in the manifest and keep `leg_lag_status` open. The author's defect stays open until a sheet shows legs planting before the body moves.
3. Segmentation gate: if the splat was not segmented, record that legs and body share one proxy region. A single-region proxy cannot fix leg lag by weighting, since there is nothing to weight separately; say so in the manifest instead of claiming an IK fix.
4. Mechanism-label gate: the manifest must name parenting or point deformation exactly as built. If parenting was used, the skill's Check in Phase 2 still applies, and no claim about per-point deformation may be added.

## The human method, distilled

1. **Points are not riggable; a proxy is.** Convert, rig the proxy, parent the splat.
2. **Borrow the rig.** The workflow assumes a rig exists; building one is not part of the evidence.
3. **Legs plant, bodies follow.** If the legs lag the body, the rig is wrong, however good the splat looks.

**Depth status:** PARTIAL (short post text + 25 comments; no frame review; no parameters for the points-to-volume conversion; the rig itself was not described). This is adjacent evidence for a rigging/retarget stage, not a fill: it is manual, WIP, splat-only, and has no skinning or retargeting.
