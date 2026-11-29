---
name: rigged-vehicle-asset-pack-blender-unreal
description: "Ship a game-ready rigged vehicle asset the Indian Truck way: model in Blender to a stated polygon budget, texture in Substance Painter with five PBR slots at 2K, rig and weight-paint with constraints that drive shaft, axle, spring, and steering wheel, build four fully rigged LOD levels, and ship five packages including a working Unreal Chaos Vehicle project. Trigger when a vehicle asset must arrive rigged, LOD'd, and importable in both Blender and Unreal without rework."
---

# Rigged Vehicle Asset Pack (Blender, Substance Painter, Unreal Chaos Vehicle)

## Purpose

This skill reconstructs the exact workflow West_Entertainer_212 specifies for game-ready Indian truck 3D models: one truck modeled and textured to a stated budget, rigged once with constraints, LOD'd four times on the same rig, and shipped in five package formats. Every phase has three parts: **Do** (the action), **Check** (how the human verifies it), and **Why** (the principle). The core method is: model and texture to a stated polygon and texture budget, rig it once with constraints that drive every moving part, then ship the same rig in five package formats so the buyer never re-rigs it.

## Source

Creator: West_Entertainer_212. Post: "INDIAN TRUCK 3D MODELS" — https://www.reddit.com/r/blender/comments/1y86y6m/indian_truck_3d_models/ (score 322, 13 comments, all retrieved). Video: https://v.redd.it/vcg112w3oh4i1. Fab listing: https://www.fab.com/sellers/Uday (not opened in the scout run). Scout audit 2026-11-29, audit 1, PARTIAL. The model is a paid Fab listing; this skill reconstructs the author's stated specification, not a tutorial, and no wireframe or texture was read firsthand.

## Tools used

Blender (modeling, rigging), Substance Painter (texturing), Unreal Engine (Chaos Vehicle physics). No Blender or Unreal version is stated. Do not invent versions, bone counts, constraint lists, or per-LOD triangle counts: none is stated.

## Phase 1: Model in Blender to a stated polygon budget

**Do**
1. Model the truck in Blender as a single mesh with instanced wheels (the Blender files package).
2. Hold the polygon count to "around 45,000 to 75,000 polygons" (post text, verbatim), described as "greatly optimized to run on mobile phones and low end PC" (post text, verbatim).

**Check**
- The count range is the stated check; no per-model count is given. The author points to wireframe pictures on the Fab page, which was not opened, so no wireframe is claimed here.

**Why**
A stated count range plus a target hardware class is a budget, not a boast: the buyer can judge whether the model fits their scene before buying.

## Phase 2: Texture close to the real truck, with deliberate imperfection

**Do**
1. Texture in Substance Painter. "I texture these trucks as close to the real counter parts that we see on the road" (comment, verbatim, spelling as written).
2. Add imperfection deliberately: "adding imperfection to any 3d model makes it looks more real" (comment, verbatim).
3. Use five texture slots: Frame, Interior, Wheel, Cabin, Cargo (post text, verbatim).
4. Supply PBR maps in PNG at 2K resolution: base colour, roughness, metallic, packed (R+M), and normal map in both OpenGL and DirectX variants (post text, verbatim).

**Check**
- The textures read as the real trucks on the road, dirt, dust, and stain included. No texture image was read firsthand; the check is the author's stated intent.

**Why**
Imperfection is the realism decision: a clean truck reads as a model, a dirty one reads as a working vehicle. Supplying both normal-map conventions removes one import decision from the buyer.

## Phase 3: Rig and weight-paint, with constraints driving every moving part

**Do**
1. Rig the truck in Blender and weight-paint it "with accurate spring leaf deformation" (post text, verbatim).
2. Add constraints to the truck bones: "The truck bones have all the constraints which automatically moves all the shaft, axle, spring and steering wheel when you pose the rig in blender" (post text, verbatim).
3. Expose four pose controls in Blender: wheel position, steering angle, doors, and truck body (post text, verbatim).

**Check**
- Posing the rig moves the shaft, axle, spring, and steering wheel together, with the leaf springs deforming. No bone count or constraint list is given.

**Why**
Constraints make one rig poseable instead of a bag of parts: the driver poses four controls and the drivetrain follows.

## Phase 4: Build four LOD levels, fully rigged

**Do**
1. Produce "four level of details models" (post text, verbatim).
2. Keep every LOD fully rigged. In the LOD Blender files, "all the meshes of the truck are separated and parented to the single rig" (post text, verbatim), unlike the main Blender files where the truck is a single mesh with instanced wheels.

**Check**
- Each LOD keeps the same single rig, so swapping LOD does not re-rig the truck. No per-LOD triangle counts are stated.

**Why**
Separating the meshes per LOD while parenting them to one rig makes LOD a rendering choice, not a rigging redo.

## Phase 5: Ship five packages, including a working Unreal Chaos Vehicle project

**Do**
1. Ship five folders (post text, verbatim):
   - `INDIAN_TRUCK_3D_PACK_UNREAL`: the working Unreal project file "with all the working blueprints code to run the rigged truck with chaos physics", migratable to the buyer's own Unreal project provided "the chaos vehicle plug-in is turned on" (post text, verbatim).
   - `BLENDER_FILES`: fully rigged truck models with all constraints, single mesh with instance wheels.
   - `TRUCK_ASSET_LIBRARY`: a Blender asset library to link to "for quick access to any rigged truck for your scene" (post text, verbatim).
   - `LOD_BLENDER_FILES`: the four LOD models, fully rigged, meshes separated and parented to the single rig.
   - `LOD_FBX_FILES`: FBX files importable into Unreal "with its correct scale" (post text, verbatim).
2. State the one migration requirement plainly: Chaos Vehicle plugin on.

**Check**
- The Unreal project runs the truck with Chaos physics on migration with the plugin on; the FBX files land at correct scale. Neither was tested in the scout run.

**Why**
Five formats is the anti-rework decision: the buyer picks the format their pipeline consumes and never rebuilds the rig, the LODs, or the physics setup.

## Failure modes

- Shipping one format and forcing the buyer to rebuild the rig, LODs, or physics setup for their pipeline.
- Texturing the truck clean, so it reads as a model instead of a working vehicle.
- Rigging parts without constraints, so posing the rig does not drive the drivetrain.
- Hiding the Chaos Vehicle plugin requirement, so the Unreal migration fails silently.

## The human method, distilled

1. State the budget in numbers (polygon range, LOD count, texture resolution, texture slots) before the sale, not after.
2. Texture the truck as it looks on the road, dirt included, because imperfection is what makes it read as real.
3. Rig once, with constraints, so one pose drives shaft, axle, spring, and steering wheel.
4. Ship every format the buyer might need, with the one plugin requirement stated in the open.

**Depth status:** PARTIAL. The polygon range, LOD count, texture slots and resolution, rig behaviour, and five-package layout are all stated by the author. No version, per-LOD count, constraint list, texture workflow detail, or firsthand wireframe read supports a FULL rating. What would reach FULL: the Fab page wireframes and a rig breakdown naming the bones and constraints.
