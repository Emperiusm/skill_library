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

## The human method, distilled

1. **Flat geometry, post-processed depth.** One plane, AOVs out, raymarch in the compositor.
2. **One setup for every material.** No per-material parallax node groups.
3. **Occlusion is the limit.** Cropping the clipped areas is the demo fix; the real fix is pending.

**Depth status:** PARTIAL (full post text + 25 comments; no frame review; no node names, no raymarch step counts, no benchmarks; breakdown promised, not published). Distinct from shell-raymarching SPOM and from the normal-map-only per-pixel parallax technique: this is compositor + AOV + nested raymarching.
