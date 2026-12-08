---
name: filmworkbench-chat-driven-h3-films
description: "Make three-minute MiniMax H3 films chat-first with Filmworkbench: brief Claude Code or Codex in plain English, let the agent plan shots, write prompts, generate locally in ComfyUI and cut the film, stop after the first cut for human decisions, plan each clip end around the next clip start, fast mode pi-H3 1.5 at 768p or quality mode upscaled to 1080p. PARTIAL: full post text + 3 comments; repo and example films not inspected. Trigger when a multi-shot H3 film needs continuity across cuts without hand-prompting every shot."
---

# Filmworkbench: Chat-Driven MiniMax H3 Films, First-Cut Human Gate

## Purpose

This skill makes a three-minute film by describing it in plain English and deciding after the first cut, instead of hand-prompting every shot. Every phase has three parts: **Do** (the action), **Check** (how the human verifies it), and **Why** (the principle). The core method is: describe the film in plain English, let the agent plan and generate, and decide after the first cut.

## Source

Post: "I made 20 three-minute films with MiniMax H3 in ComfyUI. Here's the chat-driven workflow I used." by Eastern-Ad9515 — https://www.reddit.com/r/comfyui/comments/1ydqhw7/ (score 32, 3 comments). Evidence: the full post text (1,990 characters) and 3 comments, read firsthand. The native Reddit clip was not frame-reviewed. Repo: https://github.com/martinsommer3-oss/Filmworkbench (scene recipes, reference images, inspectable ComfyUI graphs; not inspected in this run). Scout audit 2026-12-07, audit 3.

## Tools used

Claude Code or Codex (agent); MiniMax H3 locally in ComfyUI; pi-H3 1.5 (fast mode). Hardware: RTX 5090. No ComfyUI version stated; do not claim one. Distinct from the konte skill (agent multi-shot system with stable asset addresses and accepted takes) and from IV Studio / triXope filmmaking nodes: Filmworkbench is the chat-brief + first-cut-gate workflow described here, not those systems.

## Phase 1: Brief in plain English, plan in the agent

**Do**
1. Open the Filmworkbench folder in Claude Code or Codex and give a brief, e.g. "Make a three-minute horror film about a woman who trades places with her portrait."
2. The agent plans the shots, writes the prompts, runs MiniMax H3 locally in ComfyUI to generate picture and sound, then cuts the clips together.

**Check**
- The repo's scene recipes, reference images, and ComfyUI graphs must be inspectable: the workflow is the deliverable, not just the films.

**Why**
The human's job is the decision, not the prompting: the agent does the mechanical generation so the human can judge the cut.

## Phase 2: Plan each clip's end around the next clip's start

**Do**
1. For a conversation: open wide showing both people, move in for their lines, then come back out before the clip ends, so when H3 continues from there it can see who is standing where.
2. Use the repo's scene recipes for recurring setups.

**Check**
- Continuity is judged at the join: people and props must stay in the right places across the cut. The author names the failure mode: action is harder, "especially when the camera cuts to the other side of a room and the people and props all need to stay in the right places."

**Why**
H3 continues from what it can see. A clip that ends on a close-up gives the next clip no geography; a clip that ends wide hands it the room.

## Phase 3: Pick a mode, and stop after the first cut

**Do**
1. Fast mode: pi-H3 1.5 at 768p; a finished three-minute film takes around 1–2 hours.
2. Quality mode: render a first pass, upscale and refine the shots to 1080p, keep the audio from the first pass; a film takes around 4–5 hours including planning and review.
3. Ask the agent to stop after the first cut so the human can decide what needs another take.

**Check**
- Dialogue-heavy drama is the author's most reliable genre. Action and reverse angles are the known weak spots; judge those first.

**Why**
The first-cut stop is the review gate: generation is cheap, judgement is the scarce resource, and the gate is placed where judgement changes the most.

## Corrections from the comments (labelled, not the author's)

Commenter purelawan (unanswered in part):

1. **Speech-to-text pass on every clip.** "H3 will happily invent extra lines on shots that should be silent, so I run a quick speech-to-text pass on every clip and mute or trim anything off-script before the cut." Do this before the cut, not after.
2. **Fixed still per shot on a 5090.** Keep a fixed still per shot rather than chaining from the previous clip: "it costs smooth transitions but the faces stop drifting over 20+ shots."
3. **Open question.** Whether pi-H3 1.5 holds faces better than the base model was asked and not answered in the retrieved comments. Do not claim an answer.

Commenter TheHollywoodGeek reports setting up "3d reference showing the space and the character geometry" for a reverse-angle problem, with a linked video that was not inspected. Treat it as an untested suggestion, not part of this workflow.

## AAA studio practice

No named AAA studio runs Filmworkbench (a solo-authored open-source workflow), and none is claimed here. What AAA and VFX production does establish is the shape this workflow is imitating: previs that decides the film before expensive rendering, techvis that proves a camera move can actually be shot, and a review gate placed where human judgement changes the most.

- **Halon Entertainment, previs and techvis.** Halon, the previs house behind Star Wars: The Force Awakens, Ford v Ferrari, War for the Planet of the Apes, and The Mandalorian, describes previs as moving as fast as possible to get ideas onto a monitor so a director can see them, comment, and iterate, with creative decisions made upfront producing higher-quality output at lower expenditure; on Ford v Ferrari Halon produced shots as footage edited into sequences and provided techvis for all shots so production knew how to recreate the camera moves on set, including a camera-car pass to prove the cameras were based in reality. (https://www.unrealengine.com/spotlights/halon-entertainment-puts-real-time-tools-at-the-heart-of-its-business?lang=fr ; https://www.fxguide.com/fxfeatured/ford-v-ferrari-stylised-previs-in-ue4/)
  The direct parallel to this skill: Filmworkbench's agent-planned shots are previs, and its first-cut stop is the Halon review. The techvis lesson is the one this skill must borrow explicitly: a planned camera move (Phase 2, especially reverse angles) is not approved until it is proven shootable, which here means the geography survives the cut, not that it merely looked good in one clip.
- **ILM StageCraft, final pixel and VR scouting.** ILM's StageCraft, built for The Mandalorian, renders environments on LED volumes redrawn from the tracked camera position so background parallax is correct and the viewfinder shows an image close to the final pixel; the show's sets were scouted by the director and cinematographer in VR before they were finished for the LED wall, and more than 50 percent of season one was filmed with the method. (https://vrarwiki.com/wiki/StageCraft)
  The lesson for this skill: decide in the cheap medium. StageCraft moves the decision onto the set by scouting in VR first; Filmworkbench moves it into the first cut by stopping there. In both cases the expensive pass (final render, or the 1080p upscale in quality mode) only starts after a human has judged the cheap version. The first-cut gate below records that judgement instead of trusting it to memory.
- **Halon, Force Awakens: previs without a locked script (inference, labeled).** On The Force Awakens, Halon started animating before a solid script existed, fleshing out ideas and moments for beats the director had in mind, with reviews very often and the VFX supervisor a phone call away. No source states Filmworkbench works this way, and the inference is labeled: the parallel is that a plain-English brief (Phase 1) is a beat, not a script, and the workflow's value is that the agent can start from beats. The shot manifest below is what turns beats into a reviewable plan before generation starts.

### Agent-executable upgrades

1. **Shot manifest JSON.** Keep `shot-manifest.json`: one entry per shot with brief text, mode (fast pi-H3 1.5 at 768p / quality upscaled to 1080p), genre tag (dialogue drama / action / reverse angle), the end-frame geography (who stands where, props, camera position), and the next shot's start requirement. A shot whose end frame does not hand the next shot its geography fails the Phase 2 rule before it is generated.
2. **First-cut review record.** At the first-cut stop, record a verdict per shot (keep / re-take / drop) with the reason, and the re-take list in shot order. Generation resumes only from the recorded verdicts; a second run without a review record re-generates blind, which is the failure the gate exists to prevent.
3. **Speech-to-text gate (from the comments, formalised).** Run the speech-to-text pass on every clip before the cut (commenter purelawan's correction), and record per clip: lines spoken vs lines scripted, and every mute/trim applied for off-script invention. A clip that reaches the cut without a transcript record has not passed the gate, whatever it sounds like.
4. **Fixed-still vs chain decision record.** Record per film whether faces are chained from the previous clip or held to a fixed still per shot (purelawan's 5090 fix: fixed stills stop face drift over 20+ shots at the cost of smooth transitions), and the face-drift verdict after the first cut. The choice is a recorded trade, not a default left to chance.
5. **Reliability tagging.** Tag every shot dialogue-heavy, action, or reverse-angle at plan time, and review action and reverse-angle shots first at the first cut, per the author's reliability ordering. A review that starts with the easy shots has reviewed backwards.

## The human method, distilled

1. **Brief, don't prompt.** The agent plans shots and writes prompts.
2. **End wide.** The next clip inherits its geography from the last frame.
3. **Stop after the first cut.** Decide, then re-take.
4. **Drama first, action last.** Reliability follows the genre.

**Depth status:** PARTIAL (full post text + 3 comments; no frame review; repo and example films not inspected).
