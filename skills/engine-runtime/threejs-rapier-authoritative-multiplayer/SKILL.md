---
name: threejs-rapier-authoritative-multiplayer
description: "Ship an 8-player browser car-combat game (Road Brawl) in three.js r187 + Rapier: one zero-DOM plain-TypeScript simulation running identically in browser, web worker, and Node room servers; authoritative server, predicted self, interpolated others, bot-filled matches; dent-where-hit damage, tornado physics actor, KTX2 + dynamic-resolution phone ladder, granular-synthesis engine sound, and an F8 frame-time/GPU telemetry report. PARTIAL: full post text only, comments unretrievable; no tick rates or cost figures. Trigger when building browser multiplayer where the same sim must run on client and server."
---

# Three.js + Rapier Authoritative Multiplayer (Road Brawl)

## Purpose

This skill reconstructs the exact architecture EricKeller2 used
for Road Brawl, an 8-player car combat game in three.js +
Rapier that runs in the browser on desktop and phones, step by
step, so another agent can follow the same process. Every phase
has three parts: **Do** (the action), **Check** (how the human
verifies it), and **Why** (the principle). The core method is:
one plain-TypeScript simulation with zero DOM runs identically
in the browser, in a web worker, and on the server, and
everything else (physics, damage, phones, sound) is built to
survive that constraint.

## Source

Post: "Built an 8 player car combat game with three.js +
Rapier, runs in the browser on desktop and phones" by
EricKeller2 —
https://www.reddit.com/r/threejs/comments/1yh9k0a/ (score 20,
4 comments). Evidence: full post text, read firsthand; the 4
comments were unretrievable (Arctic Shift 422). The native
Reddit clip was not frame-reviewed. Game: Road Brawl,
roadbrawl.com; "also on the Epic Games Store now as a Windows
app (same code wrapped in Electron)." Scout audit 2026-12-11,
audit 4. Depth: PARTIAL.

## Tools used

three.js r187 (WebGLRenderer); Rapier physics ("the compat
WASM build, single threaded"); TypeScript + Vite; Node room
servers; Electron (Windows/Epic wrap); KTX2 textures; granular
synthesis in an AudioWorklet "built from recorded engine
cycles." No Rapier version, no server code, no tick rate, and
no synthesis parameters are stated; do not claim any.

## Phase 1: Write the simulation with zero DOM in it

**Do**
1. Write "the simulation is plain TS with zero DOM in it, so
   the exact same code runs in the browser, in a web worker,
   and on the Node room servers."
2. Keep every DOM access (rendering, input capture, UI) out
   of the sim module. The sim takes inputs in and produces
   state out; the hosts own everything else. (Inference,
   labelled: the post states the zero-DOM property and the
   three hosts, not the module boundary; the boundary is the
   only way the property holds.)

**Check**
- The same code must run in all three places without a DOM
  shim. If a DOM call creeps into the sim, the three-way
  identity breaks and the architecture's central claim fails.

**Why**
One sim, three hosts, no divergence: the browser, the worker,
and the server cannot drift apart if they are literally the
same code. The zero-DOM rule is the enforcement mechanism.

## Phase 2: Authoritative server, predicted self, interpolated others

**Do**
1. Run the server authoritative: "Server is authoritative,
   your own car is predicted and everyone else is
   interpolated."
2. Fill empty seats with bots: "8 cars per match, guns and
   rams, bots fill any empty seats so you never wait for a
   lobby." "Free, no signup."

**Check**
- Your own car must feel immediate (prediction) while other
  cars must read smoothly (interpolation) under server
  authority. No tick rate, latency figures, or reconciliation
  details are stated; none is claimed here.

**Why**
Authority decides truth; prediction decides feel. Bots decide
whether a match starts at all. The lobby problem is solved by
not having a lobby wait.

## Phase 3: Dent and crumple cars where they are actually hit

**Do**
1. Deform damage at the hit point: "Cars dent and crumple
   where they actually get hit instead of swapping to a
   'wrecked' model."
2. Pay for it on phones: "Getting that cheap enough for
   phones took a while." No cost figures are stated.

**Check**
- Damage must read as located (dent where hit) and must run
  on phones. A wrecked-model swap would pass the second test
  and fail the first; a per-vertex deform that tanks phones
  would pass the first and fail the second.

**Why**
Located damage is the visible payoff of having a real physics
sim; a model swap would throw that payoff away. The phone
constraint is what makes it engineering rather than a demo.

## Phase 4: Build the tornado map as layered shells + a raymarched core

**Do**
1. Build the funnel from "layered shells plus a raymarched
   core on high settings."
2. Colour the dust from the ground it rips through: "the dust
   takes the color of whatever ground it's ripping through,
   and the stuff it tears off buildings comes down downwind a
   while later."
3. Let the tornado pick cars up: "It can also pick your car up
   and throw it."

**Check**
- Debris must land downwind and delayed, not straight down.
  The tornado must be a physics actor (it throws cars), not a
  backdrop.

**Why**
A tornado that only looks violent but never touches the sim
is scenery. Tying dust colour to ground, debris to wind, and
cars to the funnel ties the effect to the same sim the rest
of the game runs on.

## Phase 5: Survive phones with a step-down ladder and KTX2

**Do**
1. On the low tier: "loads KTX2 textures and drops the CPU
   copy after upload, dynamic resolution, and a step down
   ladder that turns effects off when frame times go bad."
2. Hunt platform-specific freezes outside the renderer: "At
   one point Firefox froze every single match and it turned
   out to be CSS rotated canvases on the minimap. That one
   took a while to find."

**Check**
- Frame times decide the ladder, not device names. The
  Firefox freeze is the cautionary case: the cause was a CSS
  detail on the minimap, nowhere near the renderer. When a
  freeze is browser-wide and every match, suspect the page
  around the canvas, not only the canvas.

**Why**
Phones are not one tier; they are a ladder. KTX2 plus
dropping the CPU copy attacks memory, dynamic resolution
attacks fill, and the step-down ladder attacks the long tail
of bad frame times. Each rung is a different resource.

## Phase 6: Synthesize engine sound, and ship a telemetry key

**Do**
1. Synthesize, don't loop: "Engine sounds aren't loops,
   they're granular synthesis in an AudioWorklet built from
   recorded engine cycles."
2. Ship self-reporting: "if it runs like garbage on your
   machine, hit F8 in game. It sends me a report with frame
   times and your GPU, which has honestly been the most
   useful thing I've built."

**Check**
- The F8 report must carry frame times and GPU identity; that
  pair is what turns "runs like garbage" into a diagnosable
  report. No report format or sample is given.

**Why**
Loops repeat; granular synthesis from recorded cycles varies
with the engine state. And telemetry beats guessing: the
author names the F8 report, not any rendering feature, as the
most useful thing built.

## Failure modes (all from the post)

- **Sim divergence across hosts.** Cause: a DOM call in the
  sim. Fix: keep the sim plain TS with zero DOM; same code in
  browser, worker, and server.
- **Lobby wait kills matches.** Fix: bots fill empty seats;
  8 cars per match regardless.
- **Damage reads as a swap, or tanks phones.** Fix: dent at
  the hit point, and pay the phone cost (the author: it "took
  a while").
- **Tornado is scenery.** Fix: debris downwind and delayed,
  dust coloured by ground, cars pickable and throwable.
- **Firefox freezes every match.** Cause found: CSS rotated
  canvases on the minimap. Fix: look outside the renderer
  when the freeze is browser-wide.
- **"Runs like garbage" reports with no data.** Fix: F8
  sends frame times + GPU.

## AAA studio practice

No named AAA studio use of Rapier was found in this research, and none is claimed. The AAA practices below are analogues from shipped studio netcode and physics work for the same architecture this skill already uses: one simulation, server authority, prediction and interpolation, and a deterministic physics step. Where the skill states no value, the AAA figure is cited as that studio's choice, never as a prescription for Road Brawl.

Riot Games supplies the netcode discipline behind Phase 2. For VALORANT, Riot states that the game uses a server-authoritative networking model, that communication is designed around the idea that a server must never trust a client's view of the world, and that the client is always locally predicting the results of its inputs while the server remains the authority on how everyone moves. If the server disagrees with a client, it issues a correction, which can cause rubber-banding; Riot's stated goal is to prevent disagreements entirely under reasonable networking conditions and minimize their impact otherwise. Riot also quantifies its own buffering problem: peeker's advantage measured about 141 milliseconds against human reaction times often around 300 milliseconds, reduced by about 40 milliseconds (28 percent) through Riot Direct, worldwide servers aiming at 35 millisecond ping for 70 percent of players, 128 server tickrate, and minimal buffering targets of one buffered frame for clients and half a frame on average for servers. The transferable discipline is threefold: record the fixed tick rate, the buffering budget, and the correction behavior as first-class facts, because peeker's advantage in a car-combat game is the same shape, rounding a corner and seeing a rival before the rival's client is told. The missing piece in this skill is reconciliation: the post states prediction and interpolation but no tick rate, no input sequence or acknowledgement, and no replay of unacknowledged inputs after a server correction. That mechanism is a gap to implement and record, not a property to claim the skill already has. The 128 tick figure is VALORANT's choice, not a recommendation for a browser game. Source: https://technology.riotgames.com/node/111

Wube Software supplies the determinism discipline behind Phase 1. Factorio multiplayer uses deterministic lockstep: only the inputs that control the game are sent, rather than the state of the objects, so all players must simulate every tick identically, and any computer doing something ever so slightly different causes a desynchronization that forces a reconnect and map re-download. When a desync occurs, Factorio generates a desync report containing the game state from server and client. In Friday Facts 47, the team describes the debugging method: run in a special mode that computes a CRC of the whole map every tick and saves the map with human-readable tags every tick, replay with the same CRC every tick, and diff the two tagged saves from the first tick whose CRC differs, where the difference is usually a single variable. The transfer to this skill is the three-host parity test: the same input script run through the browser, the web worker, and the Node room server must produce identical per-tick state hashes, and debugging starts at the first differing tick. The zero-DOM rule is the precondition, not the proof; determinism across a WASM physics build in three hosts is unproven in the skill's evidence and must be tested, not assumed. Factorio is a lockstep simulation game, not an authoritative-server shooter; the hash discipline is the transfer, not the networking model. Sources: https://www.factorio.com/blog/post/fff-188 and https://direct.factorio.com/blog/post/fff-47

Guerrilla Games supplies the physics-engine discipline behind Phases 1 and 3, as a contrast. For Horizon Forbidden West, Guerrilla replaced its physics engine with Jolt Physics, architected to remove lock contention: the previous engine required a full lock to add or remove objects, often causing 5 to 10 millisecond stalls, while Jolt's mostly lock-free broad phase allows concurrent query and modification, background navmesh jobs, and streaming, with roughly 20,000 bodies active across scenes and 256 metre streaming tiles. Rapier in this skill is the opposite constraint, stated in the skill itself as the single-threaded compat WASM build, so no Jolt concurrency property is claimed for it. The transferable lesson is measurement on the physics path: body add and remove cost, sim step cost, and query cost are logged per build, and streaming or scene changes are kept off the critical path where the engine allows. A dent-where-hit system that is cheap on desktop but unmeasured on phones has not met the Phase 3 test, which is a measured phone cost, not a desktop impression. Jolt is the AAA analogue; Rapier determinism and performance in this stack remain to be measured. Source: https://jrouwe.nl/architectingjolt/ArchitectingJoltPhysics_Rouwe_Jorrit_Notes.pdf

**Agent automation**

Keep a `road-brawl-netcode-manifest.json` beside the project, written by the agent, with: `tick_record` (the chosen fixed tick rate, snapshot rate, and interpolation delay, each recorded as this project's values, with no value borrowed from VALORANT or any other title), `input_log` (per session: input sequence numbers sent, server acknowledgements received, and corrections received, with the count of inputs replayed after each correction), `reconciliation_record` (whether replay of unacknowledged inputs after a server correction is implemented, and if not, the divergence risk recorded as an open gap, never as a working feature), `sim_hashes` (per tick: a state hash from each of the three hosts, browser, web worker, and Node server, for the same scripted input sequence, plus the first differing tick when hashes diverge), `physics_cost_log` (per build: sim step time, body add and remove time, and the body count, measured on desktop and on a phone, with no cost figure carried from the author's unquantified "took a while"), `phone_ladder_log` (per tier: KTX2 and CPU-copy state, dynamic resolution state, effects enabled, and measured frame times that triggered each step down), and `telemetry_reports` (per F8 report: frame times and GPU identity received, and the defect each report diagnosed, or an explicit record that no report was received).

Agent-executable gates:

1. Tick-record gate: fail before any multiplayer test if the tick rate, snapshot rate, and interpolation delay are not recorded in the manifest. A test run with unrecorded rates cannot be compared with the next run, per the Riot buffering discipline above.
2. Reconciliation gate: fail any claim that prediction is safe if the reconciliation record shows no replay mechanism. Prediction without replay is recorded as a known rubber-banding risk, and correction events must be logged with their input sequence numbers, per Phase 2.
3. Three-host parity gate: run the same scripted input sequence in the browser, the web worker, and the Node server, hash state per tick, and fail on the first differing tick. Debugging starts by diffing state at that tick, per the Factorio first-difference method. Passing on one host alone is not a pass.
4. Physics-cost gate: measure sim step time and body add and remove time on every build that changes physics, damage, or the tornado actor, and record them against the previous build in the manifest. A build with no new measurement may not claim the phone cost improved, per Phase 3.
5. Phone-ladder gate: a ladder step down may only be triggered by measured frame times recorded in the phone ladder log, never by device name alone, per Phase 5. Each rung change records the frame times that caused it and the effects turned off.
6. Telemetry gate: fail any "runs like garbage" report that lacks frame times and GPU identity, per Phase 6. The F8 report format is recorded in the manifest on first receipt; until then, no telemetry claim is made. When a freeze is browser-wide and every match, the checklist must include page elements outside the renderer, per the Firefox CSS rotated canvas case in Phase 5, before the renderer is blamed.

## The human method, distilled

1. One zero-DOM simulation, three hosts: browser, worker,
   server. Authority on the server, prediction for self,
   interpolation for others, bots so matches start.
2. Damage where hit, cheap enough for phones; tornado as a
   physics actor, not scenery.
3. Phones get a ladder (KTX2, no CPU copy, dynamic
   resolution, effect step-down), driven by frame times.
4. Ship the telemetry key: F8, frame times + GPU, "the most
   useful thing I've built" (author, quoted).

**Depth status:** PARTIAL. Full post text was read firsthand.
Comments were unretrievable, no tick rates, no cost figures,
no code, and the game itself was not run. Distinct from
`threejs-sim-render-split-horde` (headless sim, no netcode or
Rapier) and `multiplayer-movement-smooth` (Unity, no
Rapier/authoritative-server pattern): this skill's
contribution is the zero-DOM same-code sim plus the
authoritative Node rooms, prediction/interpolation, and phone
ladder.
