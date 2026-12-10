---
name: godot-compositor-edge-detection-pixel-art
description: "Move a Godot 3D pixel-art edge-detection effect off the screen quad and into the Godot 4.4 Compositor: a tool script extending the compositor effect class gathers color, depth, and normal-roughness buffers plus scene size and inverse projection, a GLSL compute shader runs the edge detection with a normal-roughness compatibility conversion and a UV offset, and the WorldEnvironment compositor element must have needs-normal-roughness enabled. PARTIAL: full ASR captions (141 segments) plus description read firsthand; no frame review; the demo project and the previous pixelation tutorial were not inspected; no shader source is quoted beyond the caption narration. Trigger when a Godot screen-quad post effect needs to stack with other effects or run at a chosen pipeline stage."
---

# Godot Compositor Edge Detection for 3D Pixel Art

## Purpose

This skill moves an edge-detection post effect for 3D pixel art off the screen quad and into the Godot Compositor, so it can hook into a chosen stage of the rendering pipeline and stack with additional effects. Every phase has three parts: **Do** (the action), **Check** (how the human verifies it), and **Why** (the principle). The core method is: the script gathers every buffer and matrix the shader needs, the GLSL compute shader does the edge detection, and the WorldEnvironment wiring (including one hidden toggle) makes it run.

## Source

Video: "Compositor- 3D Pixel Art Tutorial" by Eduardo Schildt - https://www.youtube.com/watch?v=jCWyXKJdHCk (5:20, 14,261 views). Evidence: full captions (141 segments, ASR track `en/asr`) and the description, read firsthand. No frame review. The demo project (https://pixelagegames.itch.io/godot-compositor-3d-pixel-art) and the author's previous pixelation tutorial were not inspected. Linked from the r/godot post by Altruistic-Tear4087 (post 1yggugn, score 35; comments unretrievable, Arctic Shift 422). Scout audit 2026-12-09, audit 3.

## Tools used

Godot 4.4; Godot Compositor with a GLSL compute shader; a script extending the compositor effect class; the Godot documentation's example compositor code as the starting point. A pixelation effect from the author's previous tutorial is assumed already set up; that tutorial was not reviewed. Note: the ASR captions render the engine name as "Goro" and "Godo"; the engine is Godot, per the post, the channel, and the demo project. Do not quote ASR wording as code.

## Phase 1: Set up the compositor effect script

**Do**
1. Start from the example code in the Godot documentation; the video focuses on the changes needed for edge detection, not on covering the whole compositor system.
2. Create a script that extends the compositor effect class, gives it a class name, and is a tool script so it runs in the editor.
3. Create a custom parameter to pass data into the shader. In the init function, initialise it as an array to hold the information needed later.
4. Load the shader in the same script. If the script and shader are copied to a different project, the shader path in that line may need changing.

**Check**
- The script must run in the editor (tool script) and carry a class name matching the effect type added later in Phase 3. A script that only runs at play time, or a mismatched class name, is the wiring failure.

**Why**
The script is the contract between the scene and the compute shader: it gathers every input the shader needs before the rendering thread ever runs.

## Phase 2: Gather render buffers and build the uniform set in the render callback

**Do**
1. In the render callback (called by the rendering thread every frame), grab the render buffers: the color layer (screen texture), the depth layer, and the normal-roughness layer.
2. Create a texture sampler state, required when working with the depth and normal textures.
3. Add the data to pass into the shader to the parameter storage buffer: specifically the scene size and the camera's inverse projection matrix.
4. Create one uniform per input, each with a different binding value: the parameter uniform as a storage buffer, the screen texture as an image type, and the depth and normal textures as sampler texture types. For the depth and normal uniforms, include the sampler state in their ids.
5. Create a uniform set, add all uniforms to it, and bind it to the compute list.

**Check**
- All three buffers must be present: color, depth, and normal-roughness. A missing normal-roughness buffer is the silent failure the author warns about in Phase 3. The binding values must differ per uniform, or the shader reads the wrong input.

**Why**
Edge detection needs more than the finished picture: depth and normals are what distinguish a real edge from a painted one, and the inverse projection matrix is what lets the shader reason about the scene behind the pixels.

## Phase 3: Convert the shader to GLSL and wire it into the WorldEnvironment

**Do**
1. Convert the previous screen-quad shader into a GLSL file. GLSL files cannot be edited directly in Godot; create the file manually in the project's file system and edit it in any code editor.
2. In the shader, define the layout for the uniforms set up in Phase 2: parameters for the data passed from the script, plus uniforms for the screen texture, depth, and normal. The screen texture uses the image data type; depth and normal use sampler 2D. Access the image texture with the image load function.
3. Keep most of the previous shader the same, with two changes: pass the normal texture through the normal-roughness compatibility function (it is stored in an optimised format in the buffer and must be converted), and add a small offset to the UV coordinates when sampling textures to avoid artefacts.
4. In the scene's WorldEnvironment node, in the compositor properties, create a new array and add an element of the type matching the post-processing effect, with the name matching the class name defined in the script.
5. Expand the compositor element and enable the "needs normal roughness" option.

**Check**
- The effect must work "just like when using a screen quad," with the added choice of exactly which rendering-pipeline stage it runs in, and with additional effects easier to add. The author flags the hidden setting directly: missing "needs normal roughness" leaves the normal-roughness buffer empty, and he jokes that it would be embarrassing to spend hours on that one toggle.
- The demo project in the description is the reference implementation; it was not inspected, so no code beyond the captions is claimed here.

**Why**
The screen quad worked but could not stack: one effect, one quad. The compositor is the pipeline-native replacement, and the normal-roughness toggle is the price of admission for any effect that reads normals.

## AAA studio practice

Godot's own documentation is the production contract for this skill, and it is stricter than the tutorial narration. `CompositorEffect` is an abstract base class: the effect is a callback called during rendering at a given pipeline stage, running on the rendering thread, and the callback type chooses the stage from five named points: before opaque, after opaque but before sky, after sky but before back buffers, before transparent, and after transparent but before built-in post-processing and output. The effect must declare the buffers it needs up front with flags such as `needs_normal_roughness`, which triggers normal and roughness output during the depth pre-pass and applies only to the Forward+ renderer. The documentation also supplies the normal-roughness compatibility conversion function itself, because the raw buffer is stored in an optimized format different from the one in spatial shaders. The transferable discipline is declaration before sampling: an effect that reads a buffer it did not declare, or samples the raw buffer without the conversion, is broken by construction, and the tutorial's hidden toggle is that declaration made visible in the editor. Source: https://docs.godotengine.org/en/stable/classes/class_compositoreffect.html

The contrast case is Arc System Works' Guilty Gear Xrd, from its GDC 2015 talk as summarised in a stylized-shader survey: inverted-hull outlines, where each mesh is drawn a second time pushed out along its normals with front faces culled, vertex colours set line thickness, normals were hand-edited to control where shadows fall, and animation ran at a lowered frame rate to read as hand-drawn keyframes. That is the opposite construction from this skill: per-mesh, art-directed line width, authored normals, versus this skill's screen-space pass over depth and normal jumps, where line width cannot be art-directed per object. Do not conflate the two. The transferable practice is the authored-data lesson: in Xrd, normals and vertex colours are authored content that decides the look, not incidental mesh data. For this skill, that means the normal-roughness buffer is an authored input to respect (with its conversion function applied), and any future per-object line-width control must come from authored per-object data, not from tuning a screen-space threshold and hoping. The survey also states the screen-space rule directly for Borderlands: a full-screen pass over the finished frame drawing a line wherever depth or surface angle jumps, cheap and catching every object, but with the same line width everywhere. That is exactly the limitation this compositor effect inherits, and the reason the skill's value is stacking and pipeline placement, not line art direction. Source: https://csarko.sh/research/stylized-shader-looks

**Agent automation**

Keep an `edge-effect-manifest.json` beside the project, written by the agent, with: `effect_callback_type` (the named stage, one of the five documented values), `buffers_declared` (color, depth, normal-roughness, with the `needs_normal_roughness` flag value recorded), `uniforms` (one entry per uniform: binding value, type, and sampler state where applicable, with binding values checked unique), `shader_path` (filesystem path of the GLSL file, since GLSL cannot be edited in the editor), `conversion_applied` (whether the normal-roughness compatibility conversion is present in the shader, recorded by reading the shader text), `uv_offset` (the offset value added when sampling, as written in the shader), and `stack` (every compositor effect in the WorldEnvironment compositor array, in order, with this effect's position recorded).

Agent-executable gates:

1. Declaration gate: parse the effect script and fail if `needs_normal_roughness` is false while the shader samples the normal texture, or if the callback type in the script does not match the stage the effect is expected to run at. The silent empty-buffer failure in Phase 3 is what this gate prevents.
2. Uniform gate: parse the script's uniform setup and fail if any two uniforms share a binding value, if the screen texture is not the image type, or if a depth or normal uniform lacks its sampler state. A wrong binding is a wrong-input failure, per Phase 2.
3. Conversion gate: read the GLSL file and fail if the normal texture is sampled without the documented compatibility conversion. Sampling the raw optimized buffer is a format failure, not a tuning issue.
4. Shader-path gate: verify the GLSL file exists at the path the script loads, and that the path was updated after any copy to a different project. A stale path is the copy failure flagged in Phase 1.
5. Stack-order gate: read the WorldEnvironment compositor array and record every effect in order, failing if this effect's class name does not match the element type added, or if a second edge effect is present without an explicit stacking order recorded. Stacking is the stated reason for moving off the screen quad, so an unrecorded order is an unproven stack.
6. Pixelation-prerequisite gate: record whether the previous pixelation tutorial's effect is present and at which stage it runs, since this skill assumes it is already set up and the tutorial was not reviewed. An absent pixelation effect is a missing prerequisite, not an edge-detection failure.

## The human method, distilled

1. **Start from the docs example, change only the effect.** The compositor is complex; the tutorial narrows to the delta.
2. **Buffers first, shader second.** Color, depth, normal-roughness, scene size, inverse projection: all gathered before the shader runs.
3. **GLSL lives outside the editor.** Create it in the file system; the shader path in the script must follow it.
4. **The hidden toggle is the bug.** Enable "needs normal roughness" or the effect silently has no normals.

**Depth status:** PARTIAL (full ASR captions, 141 segments, plus description read firsthand; no frame review; the demo project and the previous pixelation tutorial were not inspected; no shader source is quoted beyond the caption narration, and ASR mis-renders the engine name, so no caption wording is treated as code). This is a genuine evolution of the 2026-11-22 Godot outline-shader watchlist row: same edge-detection effect, rebuilt the compositor way.
