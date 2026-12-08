---
name: threejs-rapier-procedural-stacking-game
description: "Build a physics stacking game in Three.js + Rapier with zero external models: procedural geometry with 2D canvas textures, hand-built compound-primitive colliders (12-wall hollow mug collider), Rapier sleep for settled pieces, matte roughness 0.45-0.8 with PMREM lighting, shipped to iOS via Capacitor. PARTIAL: empty post body, 7 comments carrying all parameters; sleep-threshold tuning unanswered. Trigger when a stack of props needs to catch edges, sleep calmly, and collapse on a heavy drop."
---

# Three.js + Rapier Procedural Stacking Game

## Purpose

This skill builds a physics stacking game with procedural props and Rapier physics. Every phase has three parts: **Do** (the action), **Check** (how the human verifies it), and **Why** (the principle). The core method is: build every prop procedurally, collide with compound primitives so edges catch, let settled pieces sleep, and make it look un-plastic with matte materials and soft lighting.

## Source

Post: "I built a weird physics stacking game in Three.js + Rapier with zero external 3D models (all procedural geometry + canvas textures)" by fuzzwaa — https://www.reddit.com/r/threejs/comments/1yentxu/ (score 28, 7 comments). Evidence: 7 comments, read firsthand, carrying all parameters; the post body is empty. The native Reddit clip was not frame-reviewed. Shipped to iOS via Capacitor. Scout audit 2026-12-08, audit 5.

## Tools used

Three.js; Rapier physics; procedural Three.js geometry; 2D canvas textures; Capacitor (iOS ship). No versions stated; do not claim any.

## Phase 1: Build every prop procedurally, no external models

**Do**
1. Build every prop (vintage radio, biplane, pudding, kitchen scale, mug, and more) as procedural Three.js geometry with 2D canvas textures. "Zero external 3D models" (title); kept in code "for tiny mobile bundle size and easy animation hooks" (author).
2. Rig the props with moving parts: the vintage radio's handle folds back and its 3-segment antenna telescopes "when heavier stuff lands on it" (author).

**Check**
- The bundle must stay tiny (mobile): procedural code is the size control. Animation hooks must exist in code: a prop whose parts cannot move is a static mesh, not a toy.

**Why**
Procedural props trade authoring time for bundle size and animation control. On mobile, that trade is the point; on desktop it would be a preference.

## Phase 2: Collide with compound primitives, carve the hollow parts

**Do**
1. Use hand-built compound primitives (boxes, cylinders, spheres) "rather than single convex hulls, with simple ones like books and cans kept crisp so edges catch cleanly" (author).
2. Carve a 12-wall hollow collider for the coffee mug "so small things actually plop inside instead of sitting on an invisible lid" (author).

**Check**
- The tower in the clip grows from 2.35 m to 3.40 m "with a cake balanced on top" (commenter Any-Session-737, who asks the collider question the author answers). Edges must catch: a can that slides off a book edge is a collider failure, not a physics failure.
- Small things must land inside the mug, not on its lid: the 12-wall hollow collider is the check.

**Why**
A single convex hull wraps the empty space a mug or a radio handle needs. Compound primitives cost more authoring and buy the edge-catching and hollow behaviour the game is about.

## Phase 3: Let settled pieces sleep, wake them on heavy drops

**Do**
1. Let settled pieces sleep normally in Rapier "so the base doesn't jitter, and wake right back up whenever a heavy drop or late shift disturbs the stack" (author). No sleep-threshold tuning is stated: commenter Any-Session-737 asks "Did you tune the sleep thresholds at all, or did Rapier defaults hold up once the tower gets tall and the contact count climbs?"; the author's retrieved replies do not answer the tuning question, so do not claim defaults or tuned values.

**Check**
- The base must stay calm until a heavy drop wakes it: "Compound primitives plus normal sleep explains why the base stays calm until a heavy drop wakes it" (commenter Any-Session-737). A jittering base is a sleep failure; a stack that never wakes is a wake failure.

**Why**
Sleep is the performance and stability budget for a tall stack: awake contacts scale with the tower, sleeping contacts do not. The game's feel depends on both halves working: calm when settled, collapsible when hit.

## Phase 4: De-plasticize with matte materials and soft light

**Do**
1. "Dropping heavy clearcoat for matte roughness (around 0.45 to 0.8), subtle satin metal, and soft box-room PMREM lighting" (author). "The biggest jump in making it feel less like plastic WebGL" was that change.

**Check**
- The look must read matte, not plastic: roughness 0.45–0.8 is the stated band. A prop outside that band (glossy clearcoat) is the old look.

**Why**
The physics sells the stack; the materials sell the objects. Clearcoat reads as plastic under the same lighting that makes matte roughness read as ceramic, paper, and metal.

## The human method, distilled

1. **Procedural in code, tiny on mobile.** No external models, animation hooks built in.
2. **Compound colliders, hollow where it matters.** Edges catch, mugs hold things.
3. **Sleep the base, wake it with weight.** Calm until disturbed.
4. **Matte over clearcoat.** Roughness 0.45–0.8 plus PMREM is the look.

**Depth status:** PARTIAL (empty post body; 7 comments carrying all parameters; no frame review; sleep-threshold tuning unanswered).
