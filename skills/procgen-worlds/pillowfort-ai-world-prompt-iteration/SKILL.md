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
