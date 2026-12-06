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

## AAA studio practice

- **37 Interactive Entertainment: Meshy in a production pipeline.** The studio (THREE SEVEN GAMES, 37 Online Games, 37 Mobile Games) uses Meshy Image-to-3D across two production scenarios: rapid prototype validation in pre-production, and part-based generation for complex character and creature assets. Concept goes to playable prototype in 1-2 days after light cleanup in DCC tools and the engine, and on casual and mobile titles the workflow cuts total modeling time by about 50 percent (5 days to 2.5 days). For complex monsters, the team splits the character into components (head, torso, limbs, wings) and generates each separately, which concentrates compute on the demanding areas and improves form accuracy per part. (https://www.meshy.ai/customers/37-interactive-entertainment-use-case)
  The direct parallel to this skill: Hyperion's body is the prototype-validation scenario, and the 50 percent figure is the honest scale of the saving. The part-based split is the upgrade when a single-pass body comes back wrong in one area: regenerate the part, not the whole boss.
- **Meshy's five-point game-ready acceptance check.** A generated asset is production ready when it passes five checkable fronts: appropriate polycount for its role and platform, clean topology that deforms predictably, non-overlapping UVs, a full PBR texture set (albedo, normal, roughness, metallic), and an engine-compatible format (GLB, FBX, or OBJ). Published budgets: mobile hero character 1,000-3,000 triangles, PC/console hero character 10,000-50,000 triangles. Static props and environment pieces clear the bar with the least friction; hero characters and anything bound for animation clear it after a deliberate topology pass. (https://www.meshy.ai/topics/ai-3d-in-practice/ai-game-assets-production-ready)
  The lesson for this skill: the fitting step is a black box in the source, but the body can still be gated. Run the five-point check on the Meshy body before any animation is fitted to it; a body that fails topology or UVs will fail the fit in ways that look like a retarget problem.
- **Epic Games, IK Retargeter (Unreal Engine 5).** UE5's retargeting toolset reuses existing animations across characters with different skeletons and proportions: IK Retargeter transfers animations between characters (a human's animation to a wolf is Epic's own example), and IK Rig adjusts animations additively at runtime. The same workflow is the documented route for sharing one animation library across many characters, and runtime retargeting from it is used in Fortnite. (https://www.unrealengine.com/blog/unreal-engine-5-is-now-available?lang=en-US ; https://forums.unrealengine.com/t/preferred-retargeting-workflow-for-meshes-with-different-proportions-using-the-same-skeleton/2675308/2)
  Labelled clearly: the author's engine is unstated, so this is not the author's route, it is the documented fitting route when the engine is Unreal. The retarget chain (spine, arms, legs), the retarget pose alignment (T-pose vs A-pose), and the foot-contact IK goals are the three things the skill's undescribed fitting step must answer, in whatever engine is used.

### Agent-executable upgrades

1. **Boss manifest JSON.** Keep `boss-manifest.json`: body source and generation settings, five-point acceptance verdict per point, animation library entries (Mixamo clip, Quaternius clip, retarget route and tool), and the one-change-one-build log. The manifest is the record that the body was gated before the moves were fitted.
2. **Retarget acceptance checklist.** For every fitted clip, check foot slide on a flat walk, joint mismatch at elbows and knees, and pose/frame inheritance at the swap boundary. A clip that slides or pops fails the checklist and goes back to the retarget pose, not to the playtest.
3. **Playtest loop log.** Keep `playtest-log.jsonl`: one entry per build with the single change, the headless self-check verdict, and the human feel verdict. A build with two changes has no attributable cause when the feel regresses; the log enforces the one-change rule.
4. **Licence record.** Record the licence for the Meshy body output, the Suno track, and the Sonniss bundle version in the manifest. Library audio and generated bodies ship under terms that must be checked per release, not assumed.

## The human method, distilled

1. **One change, one build, one playtest.** The model changes one thing; the human says what feels wrong; repeat.
2. **Headless checks prove it runs; playing proves it feels right.** The model cannot watch or hear, so feel is never delegated.
3. **Generated body, library moves, one fitted skeleton.** Meshy for the silhouette, Mixamo and Quaternius for the motion, fitting undescribed.
4. **Library audio.** Suno for music, Sonniss GDC bundles for sounds; playtest time stays on feel.

## Failure modes

- **Undescribed fitting.** The single largest gap in this skill. If the fit slides, pops, or mismatches joints, the source gives no fix; budget time to discover the fitting process yourself.
- **Unnamed engine.** The author never names the engine in the post or retrieved comments. Do not cite this skill as evidence for any engine choice.
- **Feel feedback that is only intensity.** Most retrieved comments concern camera shake, speed, and damage numbers ("damage numbers are like 50, 90" against "overwhelming madness"). Treat intensity feedback as tuning, not as a defect in the pipeline.
