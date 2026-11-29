---
name: hand-painted-miniature-texture-projection
description: "Texture a Blender character the physical way AthanorLayers shows for Gunthor the barbarian: sculpt from scratch, 3D-print the model, hand-paint the miniature, photograph it, project the photos back onto the mesh, blend with a Kuwahara filter in the compositor for a painterly brush effect, and drive A-E-I-O-U phoneme shape keys from your own recorded voice with Sound to Samples. Trigger when a character texture must read as real hand-painted miniature paint, not as a digital imitation."
---

# Hand-Painted Miniature Texture Projection (Blender, 3D Print, Kuwahara, Sound to Samples)

## Purpose

This skill reconstructs the exact workflow AthanorLayers shows for a first 3D animation of Gunthor, a D&D-inspired barbarian: make the texture physical first, project it back, and drive the mouth from the author's own voice. Every phase has three parts: **Do** (the action), **Check** (how the human verifies it), and **Why** (the principle). The core method is: make the texture physical first (print it, paint it, photograph it), project the photographs back onto the mesh, and drive the mouth from the author's own voice recording.

## Source

Creator: AthanorLayers. Post: "[OC] My first 3D animation: making my hand-painted 3D printed barbarian talk in Blender (No AI)" — https://www.reddit.com/r/blender/comments/1y803my/oc_my_first_3d_animation_making_my_handpainted_3d/ (score 21, 0 comments). Video: https://v.redd.it/din8r8hmxf4i1. Scout audit 2026-11-29, audit 2, PARTIAL.

## Tools used

Blender (sculpt, compositor, Graph Editor, shape keys), a 3D printer (unnamed), hand painting (physical), photographs of the painted miniature, Kuwahara filter in the Blender compositor, the author's own recorded voice (.wav). No Blender version, printer model, paint, photo count, or filter parameter is stated. Do not invent them.

## Phase 1: Sculpt the character from scratch

**Do**
1. Sculpt the character from scratch in Blender. "I sculpted him from scratch" (post text, verbatim). No sculpt tool, brush, or polycount is stated.

**Check**
- The sculpt is the author's own character, built for a "Behind the Scenes" playlist launch. No sculpt stage image is described in the retrieved text.

**Why**
The sculpt is the form the whole physical detour serves: every later step exists to texture this one sculpt, not to replace it.

## Phase 2: Print, hand-paint, and photograph the miniature

**Do**
1. 3D-print the model.
2. Hand-paint the printed miniature.
3. Photograph the painted miniature. "I actually 3D-printed the model, hand-painted it, and projected photos of the real miniature back onto the mesh" (post text, verbatim). No printer, paint, camera, lighting, or photo count is stated.

**Check**
- The photographs carry the real painted surface, brush marks included, ready to project.

**Why**
Painting the physical miniature earns the "authentic hand-painted miniature look" the author wants: the texture is a record of real paint on a real object, not a digital imitation of paint.

## Phase 3: Project the photos and blend with a Kuwahara filter

**Do**
1. Project the photos of the painted miniature back onto the mesh as textures.
2. In the compositor, use a Kuwahara filter "to blend it all together with a painterly brush effect, keeping that authentic hand-painted miniature look" (post text, verbatim).

**Check**
- The projected texture reads as hand-painted miniature, blended rather than photographic. No filter parameter or node setup is stated.

**Why**
Projection transfers the real paint; the Kuwahara filter keeps the result painterly instead of photographic. Inference, labeled: the "without the filter" reading is the auditor's inference from the author's stated purpose for the filter, not a comparison the author shows.

## Phase 4: Drive lip-sync from your own voice with shape keys

**Do**
1. Create shape keys for the A-E-I-O-U phonemes.
2. Record your own voice as a .wav file.
3. In the Graph Editor, drive the shape keys using the recording via the "Sound to Samples" function (post text, verbatim).

**Check**
- The mouth moves with the recorded voice, phoneme by phoneme. No shape-key values or sample settings are stated.

**Why**
Five vowel shape keys plus your own voice is the minimum viable lip-sync: the mouth shapes are the phonemes that carry visible speech, and driving them from the actual audio keeps the timing honest instead of hand-keyed.

## Failure modes

- Painting the texture digitally and calling it hand-painted, when the look the author wants comes from real paint on a real object.
- Projecting the photos without the Kuwahara blend, so the texture reads as photos pasted on a mesh.
- Hand-keying lip-sync timing instead of driving the five vowel shapes from the recorded audio.

## The human method, distilled

1. When the look has to be real paint, make the paint real: print it, paint it, photograph it.
2. Project the physical result back, then filter it painterly, so the texture is a record, not an imitation.
3. For a first animation, keep the lip-sync to five vowel shapes driven by your own recorded voice.

**Depth status:** PARTIAL. The full method is stated by the author in the post text. Every parameter, count, and setting is unknown, and there are no comments. What would reach FULL: the photo setup (count, angles, lighting), the Kuwahara parameters and node setup, and the shape-key and Sound to Samples settings.
