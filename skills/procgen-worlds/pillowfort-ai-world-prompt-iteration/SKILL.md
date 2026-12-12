---
name: pillowfort-ai-world-prompt-iteration
description: "Iterate AI-generated Three.js/WebGPU game worlds with Google Pillowfort: skeleton first prompt, small specific HOW-level follow-ups, 3 worlds per message, check every round against the previous one; 119 rounds across 6 games, first builds 1-5 hours, follow-ups up to 1+ hour. PARTIAL: full post text and all 7 comments; no Pillowfort internals or code. Trigger when prompting an AI world/game generator and the first builds come back flat or fixes keep breaking unrelated places."
---

# Pillowfort AI World Prompt Iteration

## Purpose

This skill reconstructs the exact prompting workflow lionpal used
for 119 rounds of Google Pillowfort prompts across 6 games,
building Three.js/WebGPU worlds, step by step, so another agent
can follow the same process. Every phase has three parts: **Do**
(the action), **Check** (how the human verifies it), and **Why**
(the principle). The core method is: the first prompt only sets
the skeleton; quality comes from small, specific, checked
iterations.

## Source

Post: "119 rounds with Google Pillowfort building
Three.js/WebGPU worlds" by lionpal —
https://www.reddit.com/r/threejs/comments/1ygtjfi/ (score 32,
7 comments). Evidence: full post text and all 7 comments, read
firsthand. The native Reddit clip was not frame-reviewed; it
shows the current unfinished state of each game with its first
build in a small window in the corner. Scout audit 2026-12-11,
audit 1. Depth: PARTIAL.

## Tools used

Google Pillowfort (free until 12/14 per the author, "not
affiliated"); Claude Code (the author has "used Claude Code
since the day it came out" and talks to it by voice, "one never
ending back and forth per chat"); Three.js/WebGPU worlds as the
output. Meshy/Tripo models were explicitly NOT brought in: "I
didn't bring in Meshy/Tripo/etc models, so what you're seeing is
what the tool itself managed to produce." No Pillowfort version,
model name, or settings are stated; do not claim any.

## Phase 1: Set the skeleton with the first prompt, and stop there

**Do**
1. Write a first prompt that sets up the places, their order,
   and the controls. The author tried ~400-word first prompts
   and ~2,000-word first prompts "with every place and every
   character described" for the newer games.
2. Accept the first build as a skeleton. Every first build was
   "a pretty camera tour," not a game. This post is about world
   building; the author planned a separate post on game
   mechanics later.

**Check**
- Compare first builds: the 2,000-word starts "looked about as
  flat as the ones I'd started with 400 words." If a longer
  first prompt does not visibly beat a short one, stop
  lengthening it.

**Why**
"The first prompt really just sets up the skeleton, meaning the
places, their order and the controls." Detail spent up front
does not buy quality; iteration does. Quoted principle:
"knowing how to iterate is WAY more important than writing a
really detailed first prompt."

## Phase 2: Iterate with small, specific follow-ups that say HOW

**Do**
1. Ask for one small, specific change at a time. "Make the
   trees better" did nothing. "Kyoto cherry trees with
   twisting dark trunks and clouds of small blossoms, no sphere
   canopies" worked on the first try.
2. Tell it HOW to build something, not just what to change:
   "Telling it HOW to build something works even better."
3. Spell out interactivity as an exact moment. "Dodges with
   slow motion and speed lines only showed up once I described
   the exact moment I wanted." The tool "won't make anything
   interactive unless you spell it out."

**Check**
- The follow-up either lands on the first try or it does not;
  vague follow-ups are the failure signal, not the tool. If a
  follow-up does nothing, rewrite it smaller and more specific
  instead of repeating it louder.

**Why**
Specificity is the control surface. A vague request leaves the
agent to guess; a named construction (twisting dark trunks,
clouds of small blossoms, no sphere canopies) leaves it one
thing to build.

## Phase 3: Cap each message at 3 worlds

**Do**
1. Upgrade at most 3 worlds per message. The author asked for
   all 12 worlds of one game in a single message and it
   "failed twice with 'I couldn't finish that update.'"
2. Budget time accordingly: "A first build takes 1-5 hours and
   every follow-up takes up to an hour or more, so this really
   is a time investment and you can't rush it." 119 rounds
   across 6 games ran "over the last couple of days."

**Check**
- "3 worlds at a time worked every time." If a batch fails
  with an unfinished-update message, split it to 3 and retry;
  do not treat the failure as a prompt-quality problem.

**Why**
There is a per-message work ceiling. Asking past it loses the
whole batch; asking under it completes reliably. Speed here is
batch discipline, not prompt cleverness.

## Phase 4: Check every round against the round before it

**Do**
1. After each round, check the whole build against the
   previous round, not just the thing that was changed.
   "Fixes also break other things. I fixed the whale's breach
   camera and the whale started flying way too high. Whole
   places went black after changes that had nothing to do with
   them."
2. Keep the first-build view alongside the current build (the
   video itself does this: first build in the small corner
   window) so regression is visible.
3. Ban lazy primitives by name when they appear, and tell the
   agent to throw the old mesh away instead of patching it.
   Commenter technique (Amazing-Motor-2093, describing the same
   pattern with coding agents in Three.js): "Once a scene
   starts out as boxes and sphere canopies, follow-up prompts
   almost always just tack extra junk onto those same
   primitives instead of rebuilding the silhouette." Labelled
   as commenter evidence, not the author's.

**Check**
- Every round is a regression check first and a quality
  judgment second. A fix that breaks an unrelated place is a
  failed round even if the target change landed.

**Why**
"So you have to check every round against the one before it."
With an agent that rewrites freely, the previous round is the
only spec that holds still.

## Phase 5: Expect places to work and people to stay plastic

**Do**
1. Build places first; they improve fast. "Storms, neon
   streets and temples on the Ganges all got good fast."
2. Do not keep burning rounds on people expecting the same
   curve: "the people stayed plastic toys round after round."

**Check**
- Judge places and people on separate curves. A round that
  improves a temple and leaves the people plastic is progress
  on the place curve, not a failed round.

**Why**
The tool's strengths are uneven, and the author's evidence
says so plainly: "It's great at places and bad at people."
Planning around that split beats hoping iteration erases it.

## Failure modes (all from the post or comments)

- **Long first prompt, flat first build.** Cause: length does
  not buy quality. Fix: shorten to the skeleton (places,
  order, controls) and start iterating.
- **Vague follow-up does nothing** ("Make the trees better").
  Fix: name the construction and how to build it.
- **Batch of 12 worlds fails twice** with "I couldn't finish
  that update." Fix: split to 3 worlds per message.
- **A fix breaks something unrelated** (whale flies too high;
  whole places go black). Fix: check every round against the
  previous round; treat it as a failed round.
- **Primitives never get rebuilt** (boxes and sphere canopies
  accumulate junk). Fix (commenter): ban the primitives by
  name; tell the agent to throw the old mesh away instead of
  patching it.
- **People stay plastic round after round.** Not a fixable
  prompt failure on the author's evidence: plan places first
  and judge people separately.

## AAA studio practice

No AAA studio use of Pillowfort was found in this research, and none is claimed. Pillowfort is a new experimental tool: Google Labs introduced it on December 3, 2026, as a Gemini 4 powered canvas that turns sketches, sprites, or short briefs into playable 2D and 3D games. The author of the post behind this skill ran his 119 rounds days after launch. The AAA practices below are therefore analogues from shipped studio pipelines for the same underlying problem, iterating a generated world without losing what already worked, not evidence that any studio prompts Pillowfort. Source for the launch facts: https://ainewsdir.com/news/google-labs-pillowfort-gemini-4-playable-game-canvas

Insomniac Games supplies the preservation rule behind Phase 4. For Marvel's Spider-Man, procedural systems authored at least the first pass of the open world: street and alley curves generated streets, curbs, sidewalks, alleys, plazas, and building spaces, and buildings were blocked in by designers using primitives and then procedurally modularized as a starting point for artist iteration and polish. To accommodate iterations on city layout, Insomniac added three improvements, the first being to preserve hand-authored work if it continues to meet specifications, alongside higher fidelity placement and guidance for encounters needing more attention. Insomniac also built a tagging mechanism so tuned encounters could remain when reprocessing an area, and a validation scan that could adjust, flag, or remove assets left in invalid positions by an iteration, such as penetrating a wall or floating in space. That is Phase 1 and Phase 4 in production form: the skeleton prompt is the primitive block-in, each approved round is hand-authored work to preserve while it still meets the spec, and the every-round regression check is the validation scan. The transfer is the rule only. No Insomniac tagging or validation implementation is borrowed here. Source: https://history.siggraph.org/wp-content/uploads/2022/09/2019-Talks-Santiago_Procedural-System-Assisted-Authoring.pdf

Ubisoft Montreal supplies the regenerate-from-the-rules discipline behind Phases 2 and 3. For Far Cry 5, Houdini tools let designers sketch layouts for roads, rivers, fences, and power lines with splines while procedural tools rebuilt the world around every change, repopulating vegetation whenever the terrain changed and chaining tools so trees cleared themselves from roads and power lines. SideFX reports the whole world rebuilt every night, over 600,000 entities per square kilometre across about 70 maps, with performance managed by moving a slider in a Digital Asset and having everything updated by the next morning. The transferable discipline is that a fix goes into the rule and the world is regenerated, rather than hand-patching every affected instance, and that regeneration is repeatable enough to run overnight. For this skill, the small specific follow-up is the rule change, the 3-world cap is the rebuild budget that keeps a regeneration completable, and a follow-up that fixes one world while breaking an unrelated one has failed the regeneration test, not merely produced a bad detail. Far Cry 5 is a Houdini pipeline, not a prompt pipeline; the regeneration habit is the transfer, not the tooling. Source: https://www.sidefx.com/industries/games/

Ubisoft La Forge supplies the curation model behind the whole method. Ghostwriter, presented at GDC 2023 by Ben Swanson, generates first-draft NPC barks inside Ubisoft's Omen narrative tool. The writer is given two possible outputs and may accept the line, edit it, or ditch it entirely, and writers give feedback on which lines are good, which feeds back into the tool. Ghostwriter was explicitly not used for game cinematics or lore. The transferable model is accept, edit, or ditch as a formal verdict on every generated round, with the verdict feeding the next prompt, and a boundary on what the generator is allowed to decide. For this skill, the first prompt is the first draft, every follow-up is a curation decision, and the author already draws the matching boundary in practice: this post covers world building, with game mechanics planned as a separate post later. A Pillowfort round that is merely looked at, without a recorded accept, edit, or ditch verdict, is an unfinished Ghostwriter loop. Ghostwriter drafts dialogue, not worlds; the verdict discipline is the transfer. Source: https://www.gamedeveloper.com/marketing/here-are-more-details-on-ubisoft-s-narrative-ai-tools-from-gdc-2023?hl=en-US

**Agent automation**

Keep a `pillowfort-manifest.json` beside the project, written by the agent before the next prompt is sent, with: `skeleton` (the first prompt text verbatim, the places, their order, and the controls it sets, and its word count, recorded without judging length against any threshold, since the author's evidence is only that 400-word and 2,000-word starts looked about equally flat), `rounds` (per round: round number, date, prompt text verbatim, worlds touched as a list, world count, duration in minutes as reported by the human, and the verdict, one of accept, edit, or ditch, plus the feedback note that shapes the next prompt), `regression_log` (per round: every world checked against the previous round, not only the changed one, each break found with the world named and the break described, and whether the round was failed for a regression even when the target change landed), `primitive_bans` (primitives banned by name per round, and whether the agent was told to throw the old mesh away instead of patching it, per the commenter technique in Phase 4), and `place_people_split` (per round: a separate verdict for places and for people, so a round that improves a temple while people stay plastic is recorded as progress on one curve, not as a failed round).

Agent-executable gates:

1. Skeleton gate: fail before iterating if the first prompt has no recorded places, order, and controls. A first prompt that tries to describe every place and character in detail is recorded as a skeleton violation, per Phase 1, even if it was already sent; the next prompt must return to skeleton scope.
2. Batch gate: fail any message whose worlds-touched list has more than 3 entries. Split it to 3 or fewer and retry; an unfinished-update failure on a larger batch is recorded as a batch violation, not a prompt-quality failure, per Phase 3.
3. Regression gate: fail any round whose regression log does not list a check of every world against the previous round. Checking only the changed world is not the method in Phase 4. A round with an unrelated break is failed even if the target change landed.
4. HOW-specificity gate: record the follow-up prompt text and flag any follow-up that names only a vague outcome with no named construction and no HOW. The flag is an agent judgment, labeled as such; the human verdict in the manifest is final. A flagged follow-up must be rewritten smaller and more specific before it is sent again, per Phase 2.
5. Verdict gate: fail any round with no recorded accept, edit, or ditch verdict and no feedback note. An unverdicted round may not be followed by another prompt, per the Ghostwriter loop above.
6. Places-people gate: fail any round summary that gives a single verdict for the whole build. Places and people are judged on separate curves, per Phase 5, and a people verdict must never block a places verdict from being recorded.

## The human method, distilled

1. "knowing how to iterate is WAY more important than writing a
   really detailed first prompt" (author, quoted).
2. First prompt = skeleton (places, order, controls). Nothing
   more is bought by length.
3. Small, specific, HOW-level follow-ups; 3 worlds per message;
   1-5 hours for a first build, up to 1+ hour per follow-up.
4. Check every round against the previous round; fixes break
   unrelated things.
5. Places improve fast; people stay plastic. Plan for the split.

**Depth status:** PARTIAL. Full post text and all 7 comments
were read firsthand. No Pillowfort internals, no code, and no
parameters beyond the counts and times quoted above exist in
the retrieved evidence. The author's background-tab WebGPU
quirk note from the comments (three@0.187 WebGPURenderer) is
deliberately NOT included as a phase: the comment body was
truncated at 800 characters in the fetch and the suggested fix
call is incomplete in the retrieved evidence.
