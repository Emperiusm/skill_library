---
name: comfyui-pose-composer-single-file
description: "Set up composition references for ComfyUI with a standalone single-file 3D pose composer: pose one or more stylized figures (standing, supine, prone) in the browser, set camera orbit and Front/Top presets, background and floor grid, export a clean PNG at a custom aspect ratio and 0.5 to 24 MP, and save scenes as JSON with automatic localStorage. Use posemy.art instead when Canny, Depth, or OpenPose control maps are needed. Trigger when a pose or camera angle must be fixed before generating. PARTIAL: post text and comments only; no framework, posing controls, or JSON schema stated."
---

# Pose Composer: Single-File 3D Pose References for ComfyUI

## Purpose

This skill sets up composition references the way MayaProphecy's poser does it: pose a stylized figure and camera in the browser, export a clean PNG at the exact resolution the generation needs, and reuse the scene from JSON instead of re-posing it. Every phase has three parts: **Do** (the action), **Check** (how the human verifies it), and **Why** (the principle). The core method is: pose a stylized figure and camera in the browser, export a clean PNG at the exact resolution the generation needs, and reuse the scene from JSON instead of re-posing it.

**Depth status: PARTIAL.** Built from the author's full post text and the 2 retrieved comments (of 3 reported). No framework, language, posing controls beyond the three figure states, JSON schema, or default resolution is stated. The GitHub repo was not opened in this run.

## Source

- Post: "A simple single-file 3D pose composer to quickly export composition references for ComfyUI" by MayaProphecy — https://www.reddit.com/r/comfyui/comments/1ycwoc3/ (r/comfyui post 1ycwoc3, score 65, posted 2026-12-04 14:14 ET).
- GitHub (link in the post, not opened): https://github.com/domg73/poser
- Scout audit 2026-12-05.

## Tools used

A standalone single-file web app (no build step, no installation, runs locally in the browser). No framework or library is stated. ComfyUI is the downstream consumer, not part of the tool. Commenter alternative: posemy.art (website; Canny, Depth, and OpenPose outputs; pre-made poses; blocking cubes; paid tier with different models).

## Phase 1: Pose stylized figures directly in the viewport

**Do**
1. "Add and pose one or more stylized 3D figures (standing, supine, or prone) directly in the viewport."
2. The author built it for himself first: "I just wanted a fast and lightweight way to set up basic poses and camera angles before generating images or videos in ComfyUI."

**Check**
- The pose is settable without installation or a build step: single file, local browser, no install. No posing controls (joint list, IK, presets) are named beyond the three figure states; verify controls in the repo.
- Multiple figures are poseable in one scene: "one or more" is the stated capacity. No figure count limit is stated.

**Why**
A reference that takes longer to set up than the generation it guides is not worth making. A single file that opens in a browser removes every setup cost, and posing before generating keeps the composition decision in the artist's hands instead of in the model's latent space.

## Phase 2: Set camera, background, and floor

**Do**
1. "Adjust camera orbit, presets (Front/Top), background (dark, light, or transparent), and floor grid."

**Check**
- The camera matches the intended generation angle: orbit plus Front/Top presets. No focal length or orbit range is stated.
- The background suits the downstream use: dark, light, or transparent. A transparent background is the one that lets the reference composite cleanly; no compositing step is described.

**Why**
Pose without camera is only half a composition: the angle decides what the model sees. Background and grid are the readability controls: dark/light for contrast against the figure, transparent for compositing, grid for grounding the figure in space.

## Phase 3: Export at generation resolution, save the scene as JSON

**Do**
1. "Export a clean PNG reference with custom aspect ratio and resolution (0.5 to 24 MP)."
2. "Save and load scenes as JSON, plus automatic localStorage saving."

**Check**
- The export matches the generation's aspect ratio and resolution: custom ratio, 0.5 to 24 MP range. No default resolution is stated.
- A scene survives the session: JSON save/load plus automatic localStorage. No JSON schema is shown.

**Why**
A reference at the wrong aspect ratio silently re-crops the composition the artist just set. Exporting at the generation's own ratio and resolution keeps the reference honest, and JSON scenes plus autosave keep a good pose from being a one-off.

## Phase 4 (alternative): Use posemy.art for control-map outputs

**Do**
1. A commenter (sitefall) names the tool he uses "all the time": posemy.art, "a website, outputs Canny, Depth, and OpenPose in any resolution, and has lots of other models and junk you can use (I basically just use cubes to block out walls or whatever). It has pre-made poses you can load onto each model."
2. Note the free tier's limit, as far as the retrieved comment goes: "after you load too many poses onto a model it won" (comment truncated at 800 characters in retrieval; the rest of the sentence was not retrieved, and no limit is claimed from it). A paid version "has different models".

**Check**
- The alternative outputs the control maps ComfyUI conditioning consumes: Canny, Depth, OpenPose. The author's tool exports a clean PNG only; no control-map output is stated for it.
- Pre-made poses and blocking cubes are the alternative's speed features: load a pose, block the scene with cubes. No pose count is stated.

**Why**
A PNG reference guides the model by example; Canny/Depth/OpenPose guides it by structure. The two outputs answer different needs, and the commenter's alternative is the one to reach for when the generation must follow a pose exactly rather than approximately.

## Production practice

No named AAA studio publishes a pose-composer workflow for AI image generation, and none is claimed here. The practice below comes from production tools that do the same job for game and film concept artists, and the discipline they share is: pose is decided on a mannequin before generation, and the reference set stays on one skeleton and one camera.

- **GameShipKit 3D Pose Studio.** A browser pose tool for indie game developers: pose a 3D mannequin (female, male, child, elderly) from a pose library or animate it with ready motions and keyframes, then export reference images, sprite sheets, GIFs, or GLB. The AI guides export the current pose and camera as a ControlNet map (OpenPose, Depth, Normals, Canny) to feed Stable Diffusion, so the model draws the artist's own character in the exact pose. The consistency rule is stated explicitly: every pose runs the same skeleton and the same proportions, so the character never shifts between frames, which is what keeps a sprite sheet or a set of reference drawings consistent. A transparent PNG of the current pose is free; Pro adds batch sprite sheets, frame ZIPs, a posed GLB, and an animated GLB that drops straight into Godot, Unity, or Blender. (https://gameshipkit.com/tools/pose-studio/)
  The direct parallel to this skill: MayaProphecy's poser exports a clean PNG only, which guides by example; GameShipKit exports the same pose as a ControlNet map, which guides by structure. The skill's Phase 4 alternative (posemy.art) is the same fork. The rule to carry over is that a reference set for one character must share one skeleton and one camera, or the set drifts.
- **Layer, Pose to Mannequin.** Turns any character or person into a clean grey mannequin in the same pose: upload an image, get a smooth neutral 3D base model that keeps the exact pose and proportions, with no clothing, face, or details. The stated uses are pose references for character art and animation, posing guides for game and film concept work, storyboard blocking, and clean inputs for pose transfer workflows. (https://layer.ai/tools/layer--pose-to-mannequin)
  The lesson for this skill: a neutral mannequin is the intermediate between a reference photo and a generated character. When the pose comes from a photo rather than a viewport, convert to a mannequin first, then generate from the mannequin, so identity and clothing do not leak into the pose reference.
- **ControlNet OpenPose conditioning.** An OpenPose map supplies joint layout as a conditioning input alongside the text prompt, so the model keeps body arrangement close to the supplied pose while clothing, style, lighting, and background stay free. Pose data can come from a reference image, a 3D render, an animation frame, or a manually created skeleton, and the same stick-figure pose can become a realistic portrait, anime character, or comic-book hero depending on checkpoint, prompt, and LoRA. (https://freedom251.com/using-openpose-with-stable-diffusion/)
  The discipline this adds to the skill: separate pose control from style control. A PNG reference bundles both; an OpenPose map carries only the pose, which is why it is the right export when the generation must follow a pose exactly rather than approximately.

### Agent-executable upgrades

1. **Pose manifest JSON.** Keep `pose-manifest.json`: one entry per pose with pose name, figure state (standing, supine, prone), camera preset and orbit, background, aspect ratio, export resolution in MP, export path, and SHA-256 of the exported PNG. The manifest is the record that a pose was exported at the generation's own ratio and resolution, not re-posed from memory.
2. **Same-camera batch check.** When exporting a set (multiple poses for one character), verify every PNG in the set shares one camera preset and one aspect ratio before generating. A set that drifts camera or ratio between poses fails the check; re-export from the saved scene JSON.
3. **Control-map gate.** When the generation must follow the pose exactly, the PNG alone does not pass the gate: export the matching OpenPose (or Depth) map from posemy.art or an equivalent and verify the map's skeleton matches the posed figure joint for joint. PNG-only is the pass for example-guided generation; the map is required for structure-guided generation.
4. **Scene JSON schema check.** On save, validate the scene JSON loads back into the poser with the same figure count, poses, and camera. A JSON that saves but does not round-trip is a lost pose; the check runs before the browser tab closes.

## The human method, distilled

1. **Pose before generating.** Composition is decided in the viewport, not re-rolled in the model.
2. **Single file, no install.** If it needs a build step, it will not get used for a quick reference.
3. **Export at the generation's own ratio and resolution.** 0.5 to 24 MP, custom aspect, or the reference re-crops the idea.
4. **Save the scene.** JSON plus autosave; a good pose is reusable.
5. **PNG for example, control maps for structure.** Posemy.art's Canny/Depth/OpenPose outputs are the alternative when exact pose following matters.
