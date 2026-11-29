---
name: character-backpack-production-pipeline
description: "Take a character backpack from ZBrush blockout through Marvelous Designer cloth simulation, Blender retopology, Maya UV unwrap, Marmoset Toolbag baking, and Substance Painter texturing to Unreal Engine look dev: one tool per stage in a fixed order, simulate cloth instead of sculpting it, and judge the asset in the engine while it is still open to improvement. Trigger when a sculpted character prop must become a production-ready game asset through the manual retopo, UV, bake, and texture chain."
---

# Character Backpack Production Pipeline (ZBrush, Marvelous Designer, Blender, Maya, Marmoset, Substance Painter, Unreal)

## Purpose

This skill reconstructs the exact workflow skillerdose shows for a production-ready game backpack for a character in Unreal Engine. Every phase has three parts: **Do** (the action), **Check** (how the human verifies it), and **Why** (the principle). The core method is: block out in sculpt, simulate the cloth where cloth is, then run the manual production chain (retopo, UV, bake, texture) in a fixed order before judging the result in the engine.

## Source

Creator: skillerdose. Post: "Kiruna Day Pack Backpack Model I did for my Character" — https://www.reddit.com/r/3Dmodeling/comments/1y6tlj5/kiruna_day_pack_backpack_model_i_did_for_my/ (score 31, 1 comment, the only comment is AutoModerator). Video: https://v.redd.it/knk8bs1ts54i1. Scout audit 2026-11-28, audit 1, PARTIAL.

## Tools used

ZBrush (blockout), Marvelous Designer (cloth simulation), Blender (retopology, "Retopo Planes" as written by the author), Maya (UV unwrap), Marmoset Toolbag (baking), Substance Painter (texturing), Unreal Engine (look dev). No versions, polycounts, texture sizes, bake settings, or cloth parameters are stated in the post. Do not invent them.
## AAA studio practice

**CD Projekt Red, Cyberpunk 2077 (Marvelous Designer case study).** Principal character artist Grzegorz Chojnacki describes Marvelous Designer as one of the most important tools in the character creation pipeline: almost all the characters' clothes were created with it, and it was also used for cybernetic parts, backpacks, ammo bags, and even weapons. The backpack in this skill is exactly the non-garment use he names. His stated technique for realistic folds is the two-layer approach: a firm fabric preset (Leather_Cowhide) as the cloth base, sewn to a softer top layer (Nylon_Featherweight) with slightly increased shrinkage to finalize fold detail, plus seam taping and hand-edited fabric parameters (bending, shear, buckling). The transferable discipline is to simulate the cloth on a pattern with named fabric behaviour, not to sculpt folds freehand, and to keep the two layers as separate, named decisions. Source: https://www.cartoonbrew.com/sponsored-by-marvelous-designer/how-marvelous-designer-helped-bring-the-immersive-dystopia-of-cyberpunk-2077-to-life-210422.html (a vendor-sponsored case study quoting the CD Projekt Red artist; the technique claims are his, not the vendor's).

**Naughty Dog, Uncharted 4: A Thief's End (GDC 2016).** Artists Bradford Smith and Rogelio Olguin presented the Substance workflow Naughty Dog adopted for Uncharted 4: Substance was used as a content management system holding meshes, Maya files, bitmaps, and high-polygon meshes, about 80% of the textures in the E3 demo involved Substance, and the character and prop team were starting to use Substance Painter. Lead environment artist Tate Mosesian's account adds the governing principle: the PBR pipeline required correct material parameters for a believable, consistent response to lighting, so the team needed a workflow that generated vast amounts of content while keeping the handcrafted look. The transferable discipline is bake-and-texture as a managed pipeline with correct PBR parameters, not as loose painting: the bake must be verified before texturing starts, because a texture painted over a bad bake inherits the bake's errors. Sources: https://www.dualshockers.com/amazing-uncharted-4-pictures-show-environments-and-more-naughty-dog-talks-texture-design-at-gdc/ and https://gamesbeat.com/how-uncharted-4s-artists-created-their-amazing-landscapes/.

**Splash Damage, Gears Tactics.** The character art shading workflow was designed entirely around the Substance toolset, with Unreal Engine 4 integration letting the team prototype customization in Substance Designer, import a .sbsar into the Unreal Editor, and iterate there, while Substance Painter's project structure was customized for the team's needs. The team also built PBR validation view modes (in Unreal and as a Substance filter) so artists could check albedo and metallic values against recommended ranges and correct them at the source. The transferable discipline is to validate PBR values at authoring time and to judge the asset in the engine early, which is this skill's Phase 6 stated as a production rule: look dev is not a final polish pass, it is where wrong material values are caught. Source: https://magazine.substance3d.com/destroyed-beauty-texturing-gears-tactics-with-splash-damage/ and https://80.lv/articles/how-splash-damage-built-efficient-material-systems-for-gears-tactics?amp=1.

**Agent automation (agent-written checks, no creator values invented).** Write `backpack-manifest.json` beside the asset, with one record per stage: stage name, tool used, input file, output file, and file hash. Then run these gates in order: (1) stage-order gate, the records must appear in the author's order (ZBrush, Marvelous Designer, Blender retopo, Maya UV, Marmoset bake, Substance Painter, Unreal) and a missing or reordered stage fails the run; (2) bake gate, the bake record must list the map files actually produced (names discovered from the output folder, never asserted), and texturing may not start until the bake record exists; (3) cloth-record gate, the Marvelous Designer record must name the fabric behaviour used for each cloth part as found in the project, or record "unstated" rather than inventing a preset; (4) look-dev gate, the Unreal record must hold an in-engine screenshot and a written list of open improvements, or the asset is not declared done. No polycount, texture size, bake setting, or cloth parameter from outside this skill may be entered into the manifest: every one of those is unstated by the author.

## Phase 1: Blockout in ZBrush

**Do**
1. Build the blockout of the backpack in ZBrush. The post calls the result "Production Ready Game" and the backpack is for the author's own character in Unreal Engine.

**Check**
- The blockout reads as the backpack's large forms before any cloth detail exists. No blockout image or measurement is given in the retrieved text.

**Why**
The blockout fixes the silhouette and proportions that every later stage has to preserve. Cloth detail added before the blockout is settled would be reworked.

## Phase 2: Simulate cloth details in Marvelous Designer

**Do**
1. Import the ZBrush blockout into Marvelous Designer.
2. "Simulate the cloth details" (post text, verbatim). No garment pattern, fabric preset, or simulation setting is stated.

**Check**
- The cloth detail reads on the pack (straps, folds) in the clip.

**Why**
Cloth simulated in a cloth tool carries folds a sculpt brush would have to fake one by one. The stage order matters: simulation happens on the blockout, before retopology, so the retopo mesh follows the simulated shape rather than the other way round.

## Phase 3: Retopologize in Blender

**Do**
1. Import the simulated result into Blender.
2. Retopologize "using Retopo Planes" (post text, verbatim; the author does not expand the term, and no expansion is assumed here).

**Check**
- The retopologized mesh is the game mesh that goes forward. No triangle count, edge-flow description, or wireframe is given.

**Why**
Retopology is what makes the sculpted/simulated shape into a mesh an engine can afford. It sits after simulation and before UVs because UVs are laid out on the final topology.

## Phase 4: UV unwrap in Maya

**Do**
1. Export the retopologized model into Maya.
2. "UV Unwrap the model" (post text, verbatim). No UV layout, texel density, or seam placement is stated.

**Check**
- Unwrapped UVs ready for baking. No UV image is given.

**Why**
Baking and texturing both consume UVs, so the unwrap has to be finished before either. Moving tools at this stage (Blender to Maya) is the author's stated chain, not a recommendation; no reason for the switch is given.

## Phase 5: Bake in Marmoset Toolbag, texture in Substance Painter

**Do**
1. Export into Marmoset Toolbag "for baking" (post text, verbatim). No bake settings, map list, or resolution is stated.
2. Import into Substance Painter "for Texturing" (post text, verbatim). No material, layer, or map information is stated.

**Check**
- Baked maps carry the high-detail shape onto the game mesh; the Painter textures are the visible surface. Neither map set is shown in the retrieved text.

**Why**
Baking transfers detail from the detailed shape to the light mesh; texturing is a separate pass on top of the bake. Collapsing the two hides bake errors inside texture work.

## Phase 6: Look dev in Unreal Engine

**Do**
1. "Currently working on Look Dev in Unreal Engine and seeing if I can improve anything." (post text, verbatim). The work is in progress at the time of posting.

**Check**
- The pack judged in-engine, under game lighting, against the character it belongs to. No look-dev result is reported.

**Why**
The engine view is the only view that counts for a game asset. A pack that reads in Painter but not in Unreal is not finished.

## Failure modes

- Adding cloth detail before the blockout is settled, then reworking it after retopology.
- Texturing before baking, so bake errors hide inside texture work.
- Declaring the asset done before the in-engine look-dev pass.

## The human method, distilled

1. One tool per stage, in a fixed order: sculpt, cloth, retopo, UV, bake, texture, engine. No stage is skipped and none is reordered.
2. Simulate what is cloth instead of sculpting it.
3. Judge the asset in the engine, while it is still open to improvement, not after declaring it done.

**Depth status:** PARTIAL. The stage order and the tool at each stage are fully stated by the author in the post text. Every parameter, count, and setting is unknown. What would reach FULL: the author's answers on polycounts, texture sizes, bake settings, and the Retopo Planes method, or a breakdown post.
