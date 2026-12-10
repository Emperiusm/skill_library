---
name: remotion-r3f-deterministic-timelapse-engine
description: "Render a narrated 3D timelapse film deterministically with Remotion plus React Three Fiber: narration first with every sentence resolved to a carrier and a build that fails when a sentence has nothing of its own on screen, camera beats keyed to word timings (no cuts mid-sentence, flights capped at 4.5 seconds, nothing moves less than 60 metres), people sized from stills (36px tall at 1080p), and everything a pure function of the frame number with seeded mulberry32 randomness so parallel chunks meet without jumps. PARTIAL: full post text plus 25 comments read firsthand, with the 800-character comment truncation noted; the 23-minute film was not retrieved; no frame review; no versions stated; the repo was not inspected. Trigger when a frame-by-frame render must be re-renderable bit-identically, or when a narrated film's camera keeps wandering away from what is being said."
---

# Remotion + R3F Deterministic Timelapse Film Engine

## Purpose

This skill renders a narrated 3D timelapse film deterministically, using Remotion with React Three Fiber and Three.js. Every phase has three parts: **Do** (the action), **Check** (how the human verifies it), and **Why** (the principle). The core method is: narration first, camera second, and everything a pure function of the frame number, so a film rendered in parallel chunks in any order comes out identical.

## Source

Post: "AMA: I built a advanced 3D Timelapse Storytelling project in ThreeJS" by TheAgesBuilt - https://www.reddit.com/r/threejs/comments/1yfw4kv/ (score 61, 27 comments; 25 retrieved, each truncated at 800 characters by the comment fetcher, so some long answers end mid-sentence and are quoted only up to the truncation). Evidence: the full post text plus 25 comments, read firsthand. The native Reddit clip was not frame-reviewed. The full-length 23-minute 4K HDR film (https://youtu.be/s0oqwHK2uEo) was not retrieved, and the repo was not inspected. Scout audit 2026-12-09, audit 7.

## Tools used

TypeScript monorepo; React Three Fiber / Three.js for the world; Remotion to render the film frame by frame (4K, about 0.4 seconds a frame on one RTX 5080 card); Zod and vitest (8,000+ tests); Claude and Opus 5.5 mentioned by the author as the AI assistance used; seeded mulberry32 RNG. Build time stated: "weeks and millions of tokens." No Three.js, R3F, or Remotion versions stated; do not claim them.

## Phase 1: Write the narration, resolve every sentence to a carrier

**Do**
1. Build the engine around a place and a span of years that becomes a narrated 3D timelapse film (the author's influences: Age of Empires 3 and 4, Anno; the model is the YouTube 3D timelapse videos, "mainly made in blender (probably with mcp)," rebuilt in Three.js from scratch).
2. Produce the script through a research step, voice it, and let the word timings from the voice become the timeline that the years, events, cards, and camera beats hang off.
3. Resolve every sentence of the narration to a "carrier": something in the scene that can show it. A carrier can be a staged event (a fire, troops marching in, a ship arriving), a landmark of the year it names, a map feature, a card, or the people/vehicles the sentence talks about. If a sentence names nothing, it falls back to the spot the story is about at that moment.
4. Lay out camera shots so the carrier is in frame for most of its sentence. Fail the build if a sentence has nothing of its own on screen: in an early Montreal pass, that check caught 38 of 135 sentences (the comment is truncated at 800 characters at that point; the exact detail beyond "38 of 135 sent" is not quoted further).

**Check**
- The narration exists before any camera does: "Narration first, camera second. The script and voice exist before any camera does, and the camera's whole job is 'show what's being said, while it's being said'."
- The build-fail check is the gate: a sentence with a pretty town and nothing to do with what is being heard is invisible shot by shot and obvious when watched through, in commenter manuellost's words ("fail the build if a sentence has nothing of its own on screen is the bit I'm stealing").

**Why**
A timelapse film is a narration with pictures, not pictures with narration. Resolving sentences to carriers before planning shots is what stops the camera from wandering over a growing town while the words talk about something else.

## Phase 2: Plan camera beats on word timings, with hard movement rules

**Do**
1. While the voice talks about something, the camera sits on it or drifts around it slowly, so the viewer gets a few seconds to look. It travels between sentences and in stretches where the narration is not pointing at anything.
2. Never whip, punch-zoom, or cut mid-sentence: one early pass cut four times inside a single sentence about Expo 67, and the rule was added.
3. When a 12-second sentence names three places, give it a beat per name, keyed to the word itself, not the sentence. Each beat sets off a few seconds before its word, so the flight has landed by the time the name is heard. Flights are capped at 4.5 seconds, and nothing moves less than 60 metres, so the camera does not twitch between two things next door. If two names are close enough, they share one wider view that holds both.
4. Camera travel inside a sentence is allowed only as a continuous move (for example a crane down from a facade into the stands); the writing step is never told to split a sentence, the script stage only caps how long a whole chapter can run. What cannot change under a sentence is what is on screen: no cut, no vanishing card mid-sentence.

**Check**
- A beat must land before its word: a flight still moving when the name is spoken is late. A move under 60 metres, or a flight over 4.5 seconds, breaks the stated rules even if it looks smooth.

**Why**
The camera serves the sentence, not the scenery. Beats keyed to words, with a floor on move distance and a cap on flight time, are what keep a 23-minute timelapse from becoming one slow orbit over the same town getting bigger, which the author names as the core worry.

## Phase 3: Size people so they read, with numbers from stills

**Do**
1. Set the minimum person height at 36 pixels tall at 1080p (about 24 pixels at 720p). The author started at 28, which "held up fine on a monitor," then looked at stills: a marching column at 23 pixels and an early camp at 21 to 26 pixels were "still just specks in the grass." The original failure was a camp of twelve people filmed from 300 metres, with the men about 10 pixels tall: "You could not tell there was anyone there at all."
2. Give fights their own numbers: the nearer line about 40 pixels, the far line about 18, "otherwise it reads as two" (comment truncated at 800 characters at that point; the comparison is not completed in the retrieved text, so it is not finished here).

**Check**
- Judge person size from stills, not from the monitor while editing: 28 pixels looks fine live and fails in a still. The test is whether a viewer can tell it is a person and see the colour of the coat, not just that something is there.

**Why**
A timelapse lives or dies on whether the people in it read as people. The numbers came from looking at failures, not from guessing.

## Phase 4: Render deterministically with Remotion, as a pure function of frame number

**Do**
1. Use Remotion with Three.js via the Remotion/Three `ThreeCanvas`: R3F does not run its own loop. Set `frameloop="never"` plus `advance()` per Remotion frame, so the canvas advances once per Remotion frame, with "no live loop and screenshot" (author's words; the comment is truncated after "screenshot," and the remainder is not quoted).
2. Make everything a pure function of the frame number: camera keyframes, walkers, ships, carts, battles, seasons, weather, and fires all compute state from `useCurrentFrame()/fps`, with no `useFrame` deltas in the scene and no `Math.random` in the renderer. Anything random comes from a seeded mulberry32 keyed on the scene seed plus the object's id, so a crowd or a battle plays out the same in every pass.
3. Render in chunks in parallel, and resume when a chunk dies: two chunks must meet at the seam without a jump.
4. Fix the rule, not the shot: "When a shot is wrong I try to fix the rule that made it rather than nudge th" (comment truncated at 800 characters; the sentence is not completed in the retrieved text).

**Check**
- Re-rendering must be identical: anything reading `performance.now()`, `Math.random()`, or a per-frame delta drifts between passes, because Remotion can render frames out of order and in parallel tabs (commenter plus2link's framing, answered by the author's frameloop and pure-function description). A seeded crowd that teleports between chunks is the failure the object-id seeding exists to prevent: "the seeded-by-object-id part is a nice call, it's the kind of thing you only learn after a crowd teleports between two chunks" (manuellost).
- The test suite is part of the check: Zod and vitest, 8,000+ tests, per the post text. No test names or coverage figures are stated.

**Why**
Determinism is what makes parallel rendering possible at all. A live loop with deltas and unseeded randomness produces a different film on every pass, and chunk seams jump. Pure functions of frame number turn rendering into a repeatable computation, which is also what makes the rule-fixing habit work: the same rule, the same frames, every time.

## AAA studio practice

Remotion's own documentation states the determinism rule this skill is built on, in the same terms: think of the component as a function that transforms a frame number into an image. A component must always display the same visual when called multiple times, must not rely on frames being rendered in order, must not animate when paused, and must not rely on randomness except for the seeded `random()` helper. Remotion opens multiple tabs to render, tabs do not share state, and animations independent of `useCurrentFrame()` break. The `--concurrency=1` flag is explicitly a bypass, not a fix: it is slower, correct timing is still not guaranteed, results differ across machines, and it blocks Remotion Lambda rendering. The skill's frameloop-never plus pure-function rule is therefore not a style preference; it is the condition for parallel rendering at all, and a render that only passes at concurrency 1 has not passed. Source: https://www.remotion.dev/docs/flickering

The same documentation forbids the specific failure modes by name: CSS animations, transitions, keyframes, and JavaScript timers such as `setTimeout` must not drive animation, and `Math.random()` is forbidden, with the seeded `random()` function from Remotion as the replacement taking a static seed. Animations must be driven by `useCurrentFrame()` so the state is derived from the frame number and is deterministic. That gives the skill an executable audit vocabulary beyond the author's mulberry32 rule: any occurrence of `Math.random`, `Date.now`, `performance.now`, a CSS animation, or a timer in scene code is a determinism defect, and any random value must carry a static seed traceable to the scene seed plus the object id, as in Phase 4. Source: https://www.remotion.dev/docs/troubleshooting/css-animations

Ensemble Studios' Age of Empires work is the shipped-title precedent for the hash discipline. In the GDC 2001 paper "1500 Archers on a 28.8", Bettner and Terrano describe simultaneous simulations: every machine runs the exact same simulation from the same starting point with the same commands in the same order, commands are tagged to execute two communication turns in the future, and state checksums catch divergence, illustrated by a deer landing in a slightly different spot on one machine, after which hunters, resources, and the whole game diverged within minutes. The transfer to this skill is the seam check in Phase 4: two chunks meeting without a jump is the film-rendering version of two simulations agreeing, and the check must be a hash comparison of the seam frames, not a visual glance, because a one-variable drift at the seam is exactly the kind of difference that looks fine shot by shot and breaks the film. Age of Empires is a real-time strategy game, not a film renderer; the analogy is the checksum habit, not the networking model. Source: https://web.cs.wpi.edu/~claypool/courses/4513-B03/papers/games/aoe.pdf

Wube Software's Factorio practice supplies the debugging method when a seam or replay check fails. In Friday Facts 47, the team describes running the game in a special mode that computes a CRC of the whole map every tick and saves the map with human-readable tags every tick, then replaying and taking the same CRC every tick; the first tick whose CRC differs throws a desynchronization exception, and the two tagged saves from that first differing tick are diffed, where the difference is usually a single variable. The transferable rule for this skill is first-difference debugging: when a re-render differs, bisect to the first differing frame, diff the state that produced it (camera keyframe, walker, seed, carrier), and fix the rule that produced that state, per Phase 4's fix-the-rule habit, rather than nudging the shot. Factorio is a deterministic simulation game; no Factorio code or CRC scheme is imported here. Source: https://direct.factorio.com/blog/post/fff-47

**Agent automation**

Keep a `timelapse-manifest.json` beside the project, written by the agent, with: `sentences` (every narration sentence: its carrier, the carrier type, and whether the build-fail check passed), `camera_beats` (per beat: word timing, flight duration, move distance, and whether it lands before its word), `person_sizes` (per measured still: person height in pixels at the stated render resolution, with the 36-pixel 1080p floor recorded), `forbidden_calls` (every occurrence of `Math.random`, `Date.now`, `performance.now`, CSS animation, timer, or `useFrame` delta found by scanning scene code, each with file and line), `seeded_random` (every seeded random call: seed expression, scene seed, and object id it is keyed on), `chunks` (chunk boundaries, frames per chunk, and the hash of each rendered frame at each boundary), and `test_count` (the test-suite count as stated, kept separate from any count measured locally).

Agent-executable gates:

1. Forbidden-call gate: scan all scene code for `Math.random`, `Date.now`, `performance.now`, CSS animations or transitions, timers, and `useFrame` deltas. Any hit fails the build before rendering, per the Remotion documentation rule. The seeded `random()` helper with a static seed is the only permitted randomness.
2. Carrier-coverage gate: parse the narration and fail the build if any sentence has no carrier of its own on screen, recording the count of failing sentences. The author's precedent is 38 of 135 sentences caught in one early pass; the gate records this run's count, it does not reuse the author's.
3. Camera-rule gate: check every beat against the stated rules: no cut mid-sentence, flight at most 4.5 seconds, no move under 60 metres, beat landed before its word. A beat violating any rule fails, even if it looks smooth.
4. Person-size gate: measure person heights in rendered stills (not live preview) and fail any carrier person below 36 pixels at 1080p, or any fight line outside the nearer-line and far-line sizes stated in Phase 3. A still measurement is the check; a monitor impression is not.
5. Seam-hash gate: hash the last frame of each chunk and the first frame of the next with SHA-256, and also re-render the boundary frame from each chunk's context and compare hashes. Any mismatch fails, and debugging starts at the first differing frame, per the Factorio first-difference method.
6. Re-render parity gate: render the same frame range twice, in a different chunk order, and compare frame hashes. Any differing hash is a determinism failure, even if the two renders look identical to the eye.

## The human method, distilled

1. **Narration first, camera second.** The script and voice exist before any camera; the camera shows what is being said, while it is being said.
2. **Every sentence gets a carrier, or the build fails.** 38 of 135 sentences caught in one early pass.
3. **No cut mid-sentence; beats land before their words.** Flights capped at 4.5 seconds, nothing moves less than 60 metres.
4. **Size people from stills, not from the monitor.** 36 pixels at 1080p; fights 40 and 18.
5. **Pure function of the frame number.** No deltas, no unseeded random, seeded mulberry32 per object id; frameloop never, advance per frame.
6. **Fix the rule, not the shot.** A wrong shot is a wrong rule.

**Depth status:** PARTIAL (full post text plus 25 comments read firsthand, with the 800-character comment truncation noted above; the 23-minute film was not retrieved; no frame review; no versions stated; the repo was not inspected). The workflow rules, numbers, and determinism mechanism are all stated in the author's own answers, so the skill is executable as a set of rules; the code itself is what would deepen it to FULL.
