---
name: screen-space-parallax-compositor-aov
description: "Fake material displacement in Blender's compositor: pass a displacement map and view vectors out of the shader as AOV passes, then nested-raymarch in the compositor to offset pixels on a flat plane, with optimized self shadows; occlusion behind shifted pixels is the unresolved main limitation and no benchmarks exist. PARTIAL: full post + 25 comments; no node names, step counts, or benchmarks; breakdown promised, not published. Trigger when flat geometry needs to read as displaced without per-material parallax node groups."
---

# Screen-Space Parallax in the Compositor (Blender AOV + Raymarch)

## Purpose

This skill fakes displacement on flat materials in Blender's compositor instead of building real geometry. Every phase has three parts: **Do** (the action), **Check** (how the human verifies it), and **Why** (the principle). The core method is: keep the geometry flat (a single plane, 2 triangles), and fake the displacement in the compositor from a displacement map and view vectors passed as AOVs. Inspired by Crimson Desert graphics.

## Source

Post: "Inspired by Crimson Desert graphics I made my own screen-space parallax shader that gives materials displacement just using the compositor." by MindCrafterReddit — https://www.reddit.com/r/blender/comments/1yfq4r1/ (score 332, 29 comments; 25 retrieved). Evidence: the full post text and 25 comments, read firsthand, including the author's method, ELI5 explanation, and named limitation. The native Reddit clip was not frame-reviewed. Scout audit 2026-12-08, audit 3.

## Tools used

Blender (shader + compositor); displacement map; view-vector AOV passes. No Blender version stated; do not claim one.

## Phase 1: Pass the displacement map and view vectors out of the shader as AOVs

**Do**
1. In the material shader, pass the displacement map and "some view-vectors from the shaders as AOV passes" (author, post text).
2. Render the flat geometry normally; the depth effect is "completely done in post-processing" (commenter CookieArtzz, uncontradicted).

**Check**
- The geometry stays flat: "I think this is just a single plane, 2 triangles" (CookieArtzz). If the mesh has real displacement, this is not the workflow. The AOVs must carry both the height map and the view vectors, or the compositor has nothing to raymarch against.

**Why**
Doing it in the compositor means one setup serves every material: "Beats wiring parallax node groups into every material" (commenter Tall_Government_1530). The shader's job is reduced to exporting data; the effect lives downstream.

## Phase 2: Raymarch in the compositor, nested, and offset the pixels

**Do**
1. In the compositor, "do some simple nested raymarching math … to offset the pixels" from the displacement map and view vectors (author).
2. Render "some optimized self shadows" in the same pass (author: "It also lets me render some optimized self shadows as well"). Commenter afsdel asked how the self shadows are done; no answer in the retrieved comments. Do not invent the self-shadow method.

**Check**
- Camera movement must slide and stretch the flat surface so it reads as 3D bumps (author's own ELI5 in comments: "We give the computer a secret map showing which parts are 'high' and 'low.' When you move the camera, the computer just slides and stretches the flat sticker around based on that map."). Commenter Shot-War4037: "That looks pretty stable too. Even crimson desert has slipping at hard angles." Stability at hard angles is the quality bar, not a measured result.
- The known failure mode is occlusion: "How do you deal with the stuff behind the shifted pixels that was occluded in render but now should be visible?" (commenter Ok_Access7385). The author: "That is the main limitation right now, I am trying a few different things to fix that." Clipping is handled crudely in the demo: "It has clipping too, I just scale the image to crop out the clipped areas lol" (author).

**Why**
Parallax by pixel offset can only move what was rendered. Newly revealed pixels behind a shifted edge were never drawn, so occlusion is the structural limit of the whole approach, and the author's crop-out-the-clipping fix is a demo workaround, not a solution.

## Phase 3: Wait for the breakdown; no benchmarks yet

**Do**
1. Do not treat this skill as the full recipe: the author promises a breakdown ("Coming soon :)", "Yeah I am cleaning it up and fixing some issues, I'll publish it soon :)") and a tutorial was requested repeatedly.
2. Note the performance claim as unmeasured: "performance is incredible so far, havent properly done any benchmarks yet though" (author, in reply to diiscotheque).

**Check**
- "Incredible" with no benchmark is not a number. Record the claim and the absence of measurement together.

**Why**
A compositor effect that is fast on one material and slow on a full scene is a different tool. Until the breakdown and a benchmark exist, this is a demonstrated technique with a named limitation, not an adoptable stage.

## AAA studio practice

Pearl Abyss's BlackSpace Engine is the direct precedent for this skill's move: community research confirmed it uses Screen Space Displacement Mapping internally, which is why Crimson Desert's surface depth looks consistent and predictable and applied universally, holding up at every viewing angle, rather than like standard parallax occlusion mapping confined to hero surfaces. The recreation work that followed found traditional POM still had untapped potential around silhouettes, self-shadowing and UV rotation handling. Source: https://80.lv/articles/how-to-create-rich-surface-details-like-crimson-desert-using-pom-silhouettes

The production reason to do displacement in screen space or in the shader, rather than with geometry, is cost predictability. POM sits between normal maps and geometry displacement: normal maps are cheap but flat, with no self-occlusion, self-shadowing or silhouettes, while geometry displacement gives all of that at a mesh-complexity cost that scales unpredictably. POM's cost is per-pixel and predictable: step count times pixel coverage, generating no triangles and not interacting with LOD systems. That is the same budget argument as this skill's compositor version, with one difference to keep explicit: the compositor version pays its cost once per frame in post, while shader POM pays per covered pixel, so the two are not interchangeable numbers. Source: https://80.lv/articles/how-to-create-rich-surface-details-like-crimson-desert-using-pom-silhouettes

The foundational GDC presentation on practical parallax occlusion mapping presents a novel algorithm for complex surfaces with perspective-correct details and soft self-occlusion shadows under varying light, a continuous level-of-detail approach with smooth transitions, and a real case study of integrating it into a shipping game engine. Crytek's Crysis 3 work is the shipped-title corroboration: parallax occlusion mapping giving silhouettes and self-shadowing with absolutely no polygons, made to run on Xbox 360 hardware where it theoretically should not have run. Sources: https://gdcvault.com/play/1013438/Practical-Parallax-Occlusion-Mapping-for and https://mp1st.com/news/crysis-3-crytek-aiming-for-the-best-looking-game-thats-ever-been-made-dx11-graphics-running-on-consoles

**Agent automation**

Keep a `parallax-manifest.json` beside the blend file, written by the agent, with: `aov_list` (every AOV the shader exports, with height map and view vectors named separately), `raymarch_steps` (the step count actually configured, recorded from the compositor, never a default), `self_shadow_method` (the method as built, or the literal value `unrecorded` if the author never answered, as in the source), `occlusion_status` (open, with the clipping workaround recorded if cropping is used), and `benchmark_log` (measured frame times per material count, or `unmeasured`).

Agent-executable gates:

1. AOV-presence gate: list the render passes in the file and check the height map and view-vector AOVs both exist. A missing AOV fails before any compositor work.
2. Step-sweep gate: render the same camera move at the configured step count and at half that count, and record both outputs. If the two are indistinguishable, the step count is waste; if the half-count output slips at hard angles, record the angle where it slips.
3. Hard-angle gate: capture the surface at grazing angles and record whether the offset stays stable or slips. Stability at hard angles is the quality bar named in Phase 2; a capture that was never taken cannot pass it.
4. Occlusion-record gate: record every shot where newly revealed pixels behind a shifted edge show missing content, and whether cropping was used to hide it. Cropping stays labeled a demo workaround in the manifest; it must never be recorded as a fix.
5. Benchmark gate: measure and log frame time for one material and for a full scene. Until a measurement exists, the manifest keeps `unmeasured` and the skill's Phase 3 statement stands: "incredible" with no benchmark is not a number.

## The human method, distilled

1. **Flat geometry, post-processed depth.** One plane, AOVs out, raymarch in the compositor.
2. **One setup for every material.** No per-material parallax node groups.
3. **Occlusion is the limit.** Cropping the clipped areas is the demo fix; the real fix is pending.

**Depth status:** PARTIAL (full post text + 25 comments; no frame review; no node names, no raymarch step counts, no benchmarks; breakdown promised, not published). Distinct from shell-raymarching SPOM and from the normal-map-only per-pixel parallax technique: this is compositor + AOV + nested raymarching.
