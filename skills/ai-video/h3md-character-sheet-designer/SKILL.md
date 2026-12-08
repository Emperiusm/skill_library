---
name: h3md-character-sheet-designer
description: "Build a full character sheet from one face photo with the H3MD Character Sheet Designer (free, AGPL-3.0, ComfyUI node, Qwen Image 2.1): assign face/outfit/background/prop roles, pick a layout, tune 16 micro-expression sliders with no GPU rerun, fix one cell at a time, upscale to 4K and export as an H3 RefMod for MiniMax H3. PARTIAL: full post text, 0 comments; tutorials, repo and Civitai page not inspected. Trigger when H3 video needs a character identity specification before generation."
---

# H3MD Character Sheet Designer: One Photo to a Full Sheet and RefMod

## Purpose

This skill turns one face photo into a full character sheet and then into an H3 RefMod, so MiniMax H3 has an identity specification instead of a prompt. Every phase has three parts: **Do** (the action), **Check** (how the human verifies it), and **Why** (the principle). The core method is: one photo in, one full character sheet out, with expressions tuned after generation without another GPU run.

## Source

Post: "H3MD Character Sheet Designer: one reference photo to a full character sheet with Qwen Image 2.1 (free, open source, ComfyUI node)" by ReferenceFluffy6159 — https://www.reddit.com/r/comfyui/comments/1yeih84/ (score 52, 0 comments). Evidence: the full post text (1,128 characters) only, read firsthand. The native Reddit clip was not frame-reviewed. GitHub (AGPL-3.0): https://github.com/1113800942/ComfyUI-H3MD-Character-Sheet-Designer. Civitai: https://civitai.com/models/3076073. Tutorials (Part 1 install/settings/first example, Part 2 micro-expressions/advanced example) were not inspected. Scout audit 2026-12-07, audit 4. Same author/family as the H3MD Expression Studio skill (2026-11-26); this is a distinct tool (sheets, not expressions). Do not merge them.

## Tools used

H3MD Character Sheet Designer (one ComfyUI node, point-and-click panel); Qwen Image 2.1 with the official prompt enhancer; VOSR2 or SeedVR2 (4K upscale); H3 RefMod export for MiniMax H3; H3MD Director (makes 2–3 minute MiniMax H3 videos from these sheets). No ComfyUI version or VRAM figure stated; do not claim one.

## Phase 1: Load one face photo, assign roles

**Do**
1. Load a face photo into the single ComfyUI node.
2. Give each loaded picture a role: face, outfit, background, or prop; "take a whole outfit or just one piece."
3. Pick a layout; a plain sentence is enough as a prompt (Qwen Image 2.1 + official prompt enhancer).

**Check**
- The sheet must be built from the roles assigned: a prop picture must not become the face. Role assignment is the control; the sentence prompt is deliberately minimal.

**Why**
Roles separate identity from wardrobe from setting, so one photo can drive a sheet without the model blending them together.

## Phase 2: Build the sheet

**Do**
1. Build the sheet from the chosen layout: turnarounds, hero view + 4 cells, head grids, full-body views, expressions, and close-ups.
2. Use the pose library for full-body cells.

**Check**
- Every cell type in the layout must be present: turnaround, hero + 4, head grid, full-body, expressions, close-ups. A missing cell type is an incomplete sheet, not a style choice.

**Why**
A character sheet is a specification: each view answers a different downstream question (identity, proportion, expression, detail).

## Phase 3: Tune expressions without a GPU rerun

**Do**
1. Apply the 16 micro-expression sliders to the result; they apply "with no GPU rerun."
2. Work at the 2 / 8 / 25-step speed tiers; reroll one cell, or rerun one cell with a new prompt.

**Check**
- A slider change must not cost a generation: if it triggers a rerun, the tool is not doing what it claims. A bad cell is fixed cell-by-cell (reroll/rerun), never by regenerating the whole sheet.

**Why**
Expressions are the most-iterated part of a sheet. Making them free to tune is what makes the sheet finishable.

## Phase 4: Upscale and export as a RefMod

**Do**
1. Work at 720 to 1440, then 4K upscale with VOSR2 or SeedVR2.
2. Export as an H3 RefMod for MiniMax H3. The tool belongs to the H3MD family; H3MD Director makes 2–3 minute MiniMax H3 videos from these sheets.

**Check**
- The export must be a RefMod the H3 workflow accepts: the sheet's job ends when H3 can use it as identity reference.

**Why**
A sheet that cannot leave the node is a picture, not an asset. RefMod export is the handoff to video.

## AAA studio practice

No named AAA studio uses the H3MD Character Sheet Designer itself (a free AGPL-3.0 ComfyUI node), and none is claimed here. What AAA character production does establish is the shape this tool is imitating: one scanned identity driving a whole cast through a shared rig and LOD design, with variation generated from a controlled gene pool rather than re-sculpted per character, and the face treated as a specification that every downstream department reads from.

- **Guerrilla Games / 3Lateral, Horizon Forbidden West: 168 heads, one system.** Guerrilla generated 168 unique characters using MetaHuman core technology: 20 people were scanned for hero characters, additional talent formed a data gene pool used to generate another 67 characters, and every character used the same LOD design supported by MetaHuman assets, so the same heads served marketing, cinematics, and in-game open-world use. The DNA file format and RigLogic were used for the facial rigs, recognised as a data standard for digital humans in AAA production. (https://www.3lateral.com/portfolio/horizon-forbidden-west)
  The direct parallel to this skill: the character sheet is the gene pool and the LOD design in one document. One face photo must yield every downstream view (turnaround, head grid, full body, expressions, close-ups) from the same identity, the way Guerrilla's 168 heads all read from the same system. A sheet that re-derives the face per cell is not a specification; it is 20 unrelated pictures.
- **Guerrilla Games, GDC 2022: Gene Splicer and faceprint.** Lead character artist Arno Schmitz described creating 168 high-quality heads in three years with 3Lateral's custom Gene Splicer tool, which created new faces by mixing pre-existing assets, plus faceprint decals whose transparency is influenced by the cavity map unique to each head, so each person's wrinkles carry through the faceprint and hide reuse. Guerrilla also baked normal maps per platform and used costuming and tribal facepaint to hide face reuse. (https://www.gamedeveloper.com/marketing/creating-and-integrating-the-many-faces-of-horizon-forbidden-west)
  The lesson for this skill: identity is carried by the details that survive reuse. For a sheet, the check is that the same distinguishing details (wrinkles, cavity, proportions) appear in every cell, not just the hero view. The cell-consistency gate below is that check, applied cell by cell instead of trusting the sheet at a glance.
- **Ninja Theory / Epic, MetaHuman Animator: identity as a transferable rig.** MetaHuman Animator, demonstrated with Ninja Theory on Senua's Saga: Hellblade II, captures an actor's performance and transfers it onto any MetaHuman, with the rig predicting the actor's facial expressions in minutes from video and depth data; 3Lateral's history with Ninja Theory includes the live Hellblade performance at GDC 2017, where Melina Juergens drove Senua live. (https://www.3lateral.com/about-us)
  The discipline this adds: a character specification is only finished when it drives performance. The RefMod export (Phase 4) is this skill's version of that handoff: the sheet must be tested by generating from it, not merely inspected as an image.

### Agent-executable upgrades

1. **Sheet manifest JSON.** Keep `sheet-manifest.json`: source photo hash, role assignments (face / outfit / background / prop per picture), layout chosen, cell list with each cell type present (turnaround, hero + 4, head grid, full-body, expressions, close-ups), the 16 micro-expression slider values applied, step tier used (2 / 8 / 25), upscale tool (VOSR2 or SeedVR2), and the RefMod export hash. A sheet with no manifest cannot be rebuilt or audited cell by cell.
2. **Cell-consistency gate.** For every cell, record a pass/fail verdict on identity continuity: same face, same outfit role, same proportions as the hero cell. A cell that drifts identity is rerolled or rerun individually (Phase 3 rule), and the verdict is recorded; regenerating the whole sheet to fix one cell is a fail of the Phase 3 discipline, not a fix.
3. **Slider audit.** Record the slider values before and after each expression tune, and verify no tune triggered a GPU rerun (the tool's claim in Phase 3). Any tune that costs a generation is recorded as a claim failure with the step tier and cell affected; the audit is what turns "no GPU rerun" from a claim into a verified property of the run.
4. **RefMod acceptance test.** Before the sheet is treated as a pipeline input, generate one H3 test clip from the exported RefMod and record whether H3 follows the identity (face, outfit, proportions) across the clip. The sheet's job ends at the RefMod handoff only if the test passes; an untested export is a picture, per the skill's own Limits section.
5. **Single-cell fix log.** Log every reroll/rerun with cell name, new prompt if any, and the resulting verdict. The log is the proof that fixes stayed cell-local; a log showing whole-sheet regenerations shows the workflow was not followed.

## The human method, distilled

1. **Roles before prompts.** Assign face/outfit/background/prop, then write one sentence.
2. **Tune expressions for free.** Sliders, no rerun.
3. **Fix one cell, never the sheet.**
4. **Export the identity.** RefMod is the deliverable.

## Limits, stated plainly

No comments exist on the post, so there is no independent verification, correction, or failure report for any claim above. The tutorials, repo, and Civitai page were not inspected in the scout run. Verify one sheet end-to-end (photo in, RefMod out, H3 follows it) before treating this tool as a pipeline input.

**Depth status:** PARTIAL (full post text, 0 comments; tutorials, repo, and Civitai page not inspected).
