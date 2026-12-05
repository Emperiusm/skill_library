---
name: meshy-mixamo-quaternius-boss-pipeline
description: "Build a game boss from a Meshy image-to-3D body with Mixamo and Quaternius animations fitted to its skeleton, Suno music and Sonniss GDC bundle sounds, and all code written by Claude Fable 5.2 in Claude Code under a one-change-one-build playtest loop with headless self-checks. Trigger when a solo dev needs a moving boss fast from a generated body plus library animation. PARTIAL: post text and comments only; the fitting step, the engine, and all retarget settings are unstated and must not be assumed."
---

# Boss Pipeline: Meshy Body + Mixamo/Quaternius Moves + Claude Code Playtest Loop

## Purpose

This skill builds a boss the way najsonepls built Hyperion: a generated body, library animations fitted to it, library audio, and a code loop where the model writes and self-checks while the human judges only feel. Every phase has three parts: **Do** (the action), **Check** (how the human verifies it), and **Why** (the principle). The core method is: the model writes the code and checks itself headlessly, the human judges only feel by playing, and the boss's body and moves come from a generated mesh plus library animations fitted to it.

**Depth status: PARTIAL.** Built from the author's full post text and the 25 retrieved comments (of 92 reported), which are mostly play feedback. The fitting step is a black box: no retarget tool, bone mapping, or fitting step is stated, and the engine is never named. Do not invent a fitting process from this skill; the fitting gap is labelled wherever it matters.

## Source

- Post: "My wizard game's first boss: Hyperion!" by najsonepls — https://www.reddit.com/r/aigamedev/comments/1yd8kyk/my_wizard_games_first_boss_hyperion/ (r/aigamedev post 1yd8kyk, score 276, posted 2026-12-04 23:25 ET).
- Game: a browser wizard game, free at patch.gg (link in the post, not opened in this run). Hyperion is "a giant of cracked rock with a sun for a head", fought "with nine different spells".
- Scout audit 2026-12-05.

## Tools used

Claude Fable 5.2 in Claude Code (all code); Meshy (image to 3D, body); Mixamo and Quaternius animations fitted to the body skeleton; Suno (music); Sonniss GDC bundles (sounds). The engine is unstated. No versions are stated for any tool.

## Phase 1: Direct the model, playtest the feel

**Do**
1. "All the code was written by Claude Fable 5.2 in Claude Code. I directed and playtested: it changes one thing, gives me a build, I play it and say what feels wrong, repeat."
2. Let the model check itself headlessly: "It checks itself by running the game headless, but it can't watch him move or hear anything, so the feel of every move and sound was me playing."

**Check**
- Correctness is the model's job (headless runs); feel is the human's job (playing). The author draws that line explicitly: the model cannot watch or hear, so no headless check stands in for a playtest.
- The loop is one change per build, judged by play. No build count, test harness, or headless-check detail is stated.

**Why**
A headless check can prove the game runs; it cannot prove a move feels right. Splitting the loop keeps the model on what it can verify and the human on the one thing only a player can judge, and one change per build keeps the blame for a feel regression on exactly one change.

## Phase 2: Generate the body, fit library animations to it

**Do**
1. "Not code: his body is from Meshy (image to 3D), his moves are Mixamo and Quaternius animations fitted to his skeleton."

**Check**
- The body must accept both animation libraries on one skeleton: "fitted to his skeleton" is the only statement of the fitting. No retarget tool, bone mapping, or fitting step is stated, and no failure (foot sliding, joint mismatch) is mentioned. Verify the fit on your own skeleton; do not assume a tool from this skill.
- The boss must read as one character, not a mesh plus borrowed moves. No check for that is stated beyond the video itself, which was not frame-reviewed.

**Why**
A generated body plus library animations is the fastest route to a boss that moves: Meshy supplies the unique silhouette, Mixamo and Quaternius supply the motion vocabulary, and fitting is the one joint that has to hold. This skill records the joint as undescribed rather than inventing a fitting process for it.

## Phase 3: Source music and sounds from libraries

**Do**
1. "The music is from Suno and the sounds are from the Sonniss GDC bundles."

**Check**
- No check is stated for music or sounds beyond the author's playtest of feel (Phase 1). No track names, bundle versions, or licences are stated; verify licence terms for your release.

**Why**
Library audio keeps the one-person loop moving: the human's playtest time goes to the boss's feel, not to composing or recording.

## The human method, distilled

1. **One change, one build, one playtest.** The model changes one thing; the human says what feels wrong; repeat.
2. **Headless checks prove it runs; playing proves it feels right.** The model cannot watch or hear, so feel is never delegated.
3. **Generated body, library moves, one fitted skeleton.** Meshy for the silhouette, Mixamo and Quaternius for the motion, fitting undescribed.
4. **Library audio.** Suno for music, Sonniss GDC bundles for sounds; playtest time stays on feel.

## Failure modes

- **Undescribed fitting.** The single largest gap in this skill. If the fit slides, pops, or mismatches joints, the source gives no fix; budget time to discover the fitting process yourself.
- **Unnamed engine.** The author never names the engine in the post or retrieved comments. Do not cite this skill as evidence for any engine choice.
- **Feel feedback that is only intensity.** Most retrieved comments concern camera shake, speed, and damage numbers ("damage numbers are like 50, 90" against "overwhelming madness"). Treat intensity feedback as tuning, not as a defect in the pipeline.
