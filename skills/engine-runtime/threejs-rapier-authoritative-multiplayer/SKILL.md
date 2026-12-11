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
