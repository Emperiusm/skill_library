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
## AAA studio practice

**Turn 10 Studios, Forza Motorsport (GDC content-production talk).** Turn 10's production talk describes a single car as a multi-role pipeline (outsourced modeling plus around 10 internal people in various roles), repeated at the scale of about 500 cars and 26 tracks, where 530 cars from scratch was calculated at 3,180 months, or 265 man-years, of car work. The talk's stated lesson is discipline at scale: production staff must know the status of every piece of content, each piece spans multiple internal and external teams, and the content pipeline has to stay "on rails" to meet a delivery date. The transferable discipline for this skill is the stated-numbers contract: the author already states a polygon range, an LOD count, texture slots, and a resolution, and the AAA upgrade is to track each of those numbers per package as a status record, so a buyer (or a later import) can verify the budget instead of trusting the listing text. Source: https://www.sambuz.com/doc/introduction-of-tatyana-and-arthur-1-turn-10-is-known-for-document-699015

**Polyphony Digital, Gran Turismo 7.** Series creator Kazunori Yamauchi stated in interview that creating one Gran Turismo 7 car from scratch takes roughly 270 days, with output around 60 cars per year, and the studio's pipeline blends laser scanning, photogrammetry, LiDAR, manufacturer CAD data, color sampling, and high-resolution photography of the real car, plus recorded engine and exhaust sounds, with measured weight distribution, suspension geometry, and aerodynamics feeding the physics model. The transferable discipline is reference-first, measurement-driven vehicle work: the truck in this skill is textured "as close to the real counterparts that we see on the road", and the AAA version of that claim is a reference pack (photographs, measurements, and the real truck's proportions) kept with the asset, plus physics values measured from the real vehicle rather than tuned by eye. The 270-day figure is reported from the Yamauchi interview, not verified firsthand here, and it is cited as scale context, not as a target for this asset. Source: http://www.neogaf.com/threads/it-takes-almost-300-days-for-gran-turismo-7-developers-to-make-one-of-the-games-cars.1649785/

**Epic Games, Unreal Engine 5 Vehicle Template and Chaos Vehicle.** The official UE5 Vehicle Template shipped with every Unreal Engine 5 installation contains two fully drivable vehicle types (sports car and off-road), each with double-wishbone suspension feedback via Control Rig, Chaos Vehicle physics tuned for distinct handling profiles, Enhanced Input integration, and a UMG HUD, built on a pipeline of Blender mesh prep, Physics Asset setup, Control Rig suspension, and handling tuning. The Chaos Vehicle system itself requires a skeletal mesh for the vehicle, and can be driven by the Chaos solver. The transferable discipline is the import contract this skill already states in prose: a skeletal mesh with named wheel bones, a Physics Asset, and the Chaos Vehicle plugin enabled, verified in the shipped template project before the asset is declared migratable, rather than discovered by the buyer at migration time. Source: https://psouza.inparvis.com/ and https://www.cgchannel.com/2020/12/10-key-features-for-cg-artists-from-unreal-engine-4-26/

**Agent automation (agent-written checks, no creator values invented).** Write `vehicle-manifest.json` beside the pack, with one record per package folder, each holding the values discovered from the files themselves, never asserted: polygon count per model (checked against the author's stated 45,000 to 75,000 range, with any model outside it flagged, not silently accepted), texture slots present (Frame, Interior, Wheel, Cabin, Cargo), map list and resolution per slot (2K PNG, OpenGL and DirectX normal variants both present), and per-LOD triangle counts as measured. Then run these gates: (1) rig-pose gate, in Blender, pose each of the four stated controls (wheel position, steering angle, doors, truck body) through its range on a copy and record whether shaft, axle, spring, and steering wheel transforms move with it, failing if any control leaves a stated part static; (2) LOD-rig gate, verify every LOD mesh is parented to the same single rig (same armature object name in each LOD file) and record the armature name; (3) FBX scale gate, import each LOD FBX into a clean Unreal test project, or record the export unit scale from the FBX header, and require the "correct scale" claim to be a measured import result, not a listing statement; (4) Chaos gate, a checklist record confirming the Chaos Vehicle plugin is enabled in the shipped Unreal project, the skeletal mesh has wheel bones, and the project opens and drives in the template's own test map, with the result recorded per package. No bone count, constraint list, per-LOD count, or handling value is invented: every one of those is unstated by the author and stays "unstated" in the manifest until measured from the files.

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
