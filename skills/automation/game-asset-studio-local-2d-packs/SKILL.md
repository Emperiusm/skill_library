---
name: game-asset-studio-local-2d-packs
description: "Generate 2D game assets 100% locally with GameAssetStudio (MIT, Docker + ComfyUI): blank prompt to 4/8-direction HD walk cycles with Qwen-Image-Edit turnarounds and Wan 2.2 motion, refined in the OKLab workbench, exported as schema-validated Godot 4 / Unity packs that pass 288 automated checks, on a single 16 GB GPU. PARTIAL: full post text + 7 comments; repo and cutout internals not inspected. Trigger when a 2D game needs consistent walkable sprites without cloud APIs."
---

# GameAssetStudio: Local 2D Asset Studio, Validated Engine Packs

## Purpose

This skill turns one blank prompt into a walkable 2D character and a validated engine pack, all on one local GPU, with no cloud APIs. Every phase has three parts: **Do** (the action), **Check** (how the human verifies it), and **Why** (the principle). The core method is: generate the turnaround and the motion from one prompt, refine without losing small details, then prove the export with automated checks before it touches an engine.

## Source

Post: "Open-sourced my 100% local 2D Game Asset Studio (MIT) — blank prompt to 4-dir HD walk cycles & validated Godot 4 / Unity packs on a single 16 GB GPU" by AdministrativeFlow68 — https://www.reddit.com/r/aigamedev/comments/1yep6r6/ (score 71, 7 comments). Evidence: the full post text (2,078 characters) and 7 comments, read firsthand. The native Reddit clip was not frame-reviewed. Repo: https://github.com/JaySpiffy/GameAssetStudio (MIT). The two-phase Wan 2.2 VRAM hand-off, the spark-safe BiRefNet cutout cleanup internals, and the repo itself were not inspected. Scout audit 2026-12-07, audit 1.

## Tools used

GameAssetStudio v1.2.0 (MIT); Docker + ComfyUI (100% local, zero cloud APIs); Qwen-Image-Edit; Wan 2.2; MiniMax H3; WSOLA; BiRefNet; Godot 4 (live-sync addon); Unity 2D; LDtk; Tiled; Aseprite; 126-tool local MCP server. Hardware: 16 GB RTX 5070 Ti (demo run); NVFP4 on RTX 50-series, GGUF Q4/Q6 + FP8 Wan 2.2 fallback on RTX 30/40-series 12–24 GB cards. No ComfyUI version stated; do not claim one.

## Phase 1: Start from a blank prompt, on one 16 GB GPU

**Do**
1. Type a blank prompt for a new character (demo: a medieval knight, 38.6 s).
2. Run everything locally in Docker + ComfyUI. No cloud APIs, no monthly subscriptions.

**Check**
- Total GPU time for the demo end-to-end run: 5 m 12 s on the 16 GB RTX 5070 Ti. If a step needs the cloud, the premise is broken.

**Why**
The studio's claim is locality: one GPU, no paywall. The timed run is the proof, not the feature list.

## Phase 2: Build the 4/8-direction turnaround

**Do**
1. Hand the generated character straight into the 4/8-Dir Studio (4 m 33 s): Qwen-Image-Edit generates the S/E/N/W views, Auto-Mirror derives W from E, and 8 real Wan 2.2 neural idle/walk clips supply the motion.
2. Preview all 4 directions live.

**Check**
- The author's stated failure modes are the checks: consistent 4/8-direction turnarounds, non-wobble walking animations with locked scale, clean alpha cutouts without losing sparks/weapons. A turnaround that wobbles or drops a weapon in the cutout fails.

**Why**
"Generating a single cool sprite is the easy part." Consistency across directions and locked scale are what make a sprite walkable instead of merely pretty.

## Phase 3: Refine in the Refine Workbench

**Do**
1. Use the Refine Workbench: OKLab pixel quantization, 1 px outlines, a pixel editor, and 2D normal/roughness/emissive maps.
2. Clean cutouts with the spark-safe BiRefNet cutout cleanup (author's offer to explain it under the hood; no parameters published in the post — do not invent them).

**Check**
- Sparks and weapons must survive the cutout. A clean edge that eats a spark is a fail, per the author's own criterion.

**Why**
Cutout cleanup is where generated sprites usually lose their small bright details. Naming the failure mode (sparks) is what makes the check specific.

## Phase 4: Export schema-validated engine packs

**Do**
1. Export a schema-validated Godot 4 `.tres` SpriteFrames pack (288 automated checks).
2. Export Unity 2D packs the same way, plus LDtk, Tiled, and Aseprite outputs.
3. Use the Godot 4 live-sync addon: `res://` SHA-256 sync plus lossless `.png.import` sidecars.

**Check**
- 288 checks pass on the export. The SHA-256 sync is the check that what the engine sees is what the studio exported.

**Why**
Validation at export is the import gate moved upstream: the engine never receives an unchecked pack. This pattern is the worked example for the aegis P1 automated import-validation gate and the 2d3d P1 asset import-validation gate; it does not fill either gap by itself, since the fixes must land in those repos.

## Phase 5: Choose the video backend, with synced audio

**Do**
1. Pluggable Local Video Backends (v1.2.0): Wan 2.2, native MiniMax H3 plus WSOLA-retimed 32 kHz synced stereo audio straight onto the animation timeline, or any custom ComfyUI Export (API) video workflow JSON dropped in.
2. Generate the other asset classes the same way: 47-tile autotiles, isometric diamonds, UI kits / layout builder, hero sprites, pose kits, modular layered rigs.

**Check**
- Audio must land synced on the animation timeline at 32 kHz (WSOLA retiming). A backend swap must not require rebuilding the studio: a workflow JSON is the whole integration.

**Why**
Backends are swappable; the studio is the constant. Audio synced to the timeline is what makes a walk cycle a finished animation instead of a silent loop.

## Getting started (author's tip, comments)

Author (comment, quoted): "stick to Simple Mode at the top right, generate a character in Hero Sprites (it auto-removes the background for you), and click 4/8-Dir right on the result card to turn them into a walkable character you can drop straight into Godot or Unity."

## Known defect

Commenter pupford: the second and third links in the post (the demo links) return "Not Found". The repo link in the post text is stated above and was not verified live in this run. Do not cite the demo links as working.

## Limits, stated plainly

- The "modular layered rigs" are 2D layered rigs. They do not answer a 3D rigging/skinning/retarget stage.
- The 126-tool MCP server drives the asset studio, not Blender/Unreal. It is adjacent to an MCP-driven DCC loop, not a fill for one.
- The 288 checks enforce acceptance criteria, but no written AI-vendor acceptance spec was published with the post.
- Hardware fallback figures (NVFP4, GGUF Q4/Q6, FP8 Wan 2.2) are the author's stated configuration, not measured in this run.

## The human method, distilled

1. **One prompt in, one validated pack out.** The studio owns the middle.
2. **Consistency is the product:** locked scale, no wobble, sparks survive.
3. **Checks at export, not at import:** 288 checks and a SHA-256 sync before the engine sees anything.
4. **Local is a constraint, not a preference:** one 16 GB GPU, hardware fallback by card generation, no cloud.

**Depth status:** PARTIAL (full post text + 7 comments; no frame review; repo and cutout/VRAM internals not inspected).
