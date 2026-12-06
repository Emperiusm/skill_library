---
name: threejs-terrain-tiles-ftms-trainer
description: "Stream real elevation data as three.js terrain tiles with smooth LOD blending and up to 60 km view distance, drive a smart bike trainer over Web Bluetooth FTMS (read power and cadence, send resistance from gradient, weight, air and rolling resistance, drafting), ship one TypeScript codebase to browser, Windows (Electron) and Android (Capacitor), and hold it together with about 1,400 automated tests, the way Rideloom does it. PARTIAL: no frame review of the native Reddit clip; workflow reconstructed from the author's full post text plus the comment thread, including a commenter's FTMS correction. Trigger when a 3D world must be driven by real-world hardware input instead of a keyboard."
---

# Three.js Elevation-Tile Terrain + FTMS Smart-Trainer Control (Rideloom)

## Purpose

This skill builds a 3D world a bicycle rides through, the way Rideloom does
it: real elevation data streamed in as terrain tiles, a smart trainer as
the controller over Web Bluetooth, and one TypeScript codebase shipped to
browser, Windows, and Android. Every phase has three parts: **Do** (the
action), **Check** (how the human verifies it), and **Why** (the
principle). The core method is: stream the real world in tiles, let the
trainer feel the gradient, and test the physics like a product.

**Depth status: PARTIAL.** The source is a native Reddit video clip, which
was not frame-reviewed. The workflow below is reconstructed from the
author's full post text plus the comment thread. The FTMS correction in
Phase 3 comes from a commenter (plus2link), not the author, and is labelled
as such.

## Source

- Post: "Indoor cycling world in three.js: real elevation tiles, 60 km view
  distance, drives your smart trainer over Web Bluetooth" by Childrenfeeder
  — https://www.reddit.com/r/threejs/comments/1ydw5rw/ (r/threejs post
  1ydw5rw, score 26, posted 2026-12-05). Scout audit 2026-12-06, audit 2.
- Project: Rideloom — https://rideloom.de/en/?von=reddit.

## Tools used

three.js; TypeScript; Web Bluetooth (FTMS — Fitness Machine Service);
Electron (Windows); Capacitor (Android). No three.js version is stated.
About 1,400 automated tests cover physics, gears, and limits (post text).

## Phase 1: Stream real elevation tiles with smooth LOD blending

**Do**
1. Source terrain from real elevation data.
2. Stream it in tiles, with smooth LOD blending between them (post text).
3. Hold a view distance of up to 60 km (post text).

**Check**
- Ride across a tile border: the terrain must not pop. The commenter's
  open question is the check to build: "How do you blend LOD seams at tile
  borders so the terrain does not pop while riding?" (Any-Session-737).
  If the seam is visible, the blend is not smooth yet.
- At 60 km, distant terrain must still be present: the view distance is
  the feature, not a setting to quietly shrink.

**Why**
Real elevation is what makes the ride feel like a place instead of a
procedural backdrop. Tile streaming is what makes 60 km affordable: only
the tiles around the rider are high detail, and LOD blending is what keeps
the streaming invisible.

## Phase 2: Drive the trainer over Web Bluetooth FTMS

**Do**
1. Read power and cadence from the smart trainer over Web Bluetooth (FTMS)
   (post text).
2. Send resistance back based on gradient, weight, air and rolling
   resistance, and drafting (post text).

**Check**
- On a climb, the resistance must rise with the gradient; on a descent or
  in a draft, it must fall. If the effort does not track the visible slope,
  the resistance calculation or the FTMS write is wrong.

**Why**
Resistance is what decides whether it feels like riding outside
(commenter plus2link). The world is the display; the trainer is the
physics. If the two disagree, the rider feels it in their legs before
they see it on screen.

## Phase 3: Write FTMS correctly (commenter's correction)

**Do**
1. Write grade to the Control Point characteristic (**0x2AD9**).
2. Prefer **Set Indoor Bike Simulation Parameters (0x11)** over **Set
   Target Resistance (0x04)** for gradient riding: "given grade, Crr and
   Cw the trainer works out the brake force itself, so weight and speed
   change the effort the way they do on a real climb." (plus2link, quoted).
3. Low-pass the gradient over a few hundred metres, and send it slightly
   ahead of the visual slope (plus2link).

**Check**
- The catch, quoted from plus2link: "most trainers apply simulation
  parameters on their own cycle, roughly once a second, with an internal
  ramp. Send a grade sampled straight off the tile mesh and it lands about
  a second late, which reads as pedalling through treacle."
- The fix is the check: after low-passing and sending ahead, the effort
  must arrive with the slope, not a second after it.

**Why**
The trainer is not a dumb brake: given grade, rolling resistance (Crr),
and air resistance (Cw), it computes the brake force itself, so weight
and speed change the effort the way they do on a real climb. Sending a
raw target resistance bypasses that computation. And the trainer's ~1 Hz
apply cycle plus internal ramp is a latency you must design around: the
gradient you send has to be the gradient the rider is about to hit, not
the one under their wheel right now.

## Phase 4: Ship one codebase to browser, Windows, and Android

**Do**
1. Keep a single TypeScript codebase for browser, Windows (Electron), and
   Android (Capacitor); only the Bluetooth layer differs per platform
   (post text).
2. Add automatic quality levels that lower the graphics when frames drop
   (post text).

**Check**
- The same ride must run in the browser, on Windows, and on Android with
  only the Bluetooth layer changing. If a platform needs a fork of the
  terrain or physics code, the shared-codebase rule is broken.
- On a phone, the quality scaler must engage before the frame rate
  collapses. The commenter's open question is the check to answer:
  "does the quality scaler drop view distance first or tile resolution on
  phones?" (Any-Session-737). The post does not answer it; decide it
  deliberately and record the order.

**Why**
Three platforms from one codebase is what makes a side project shippable.
The Bluetooth layer is the only honest difference: the radio stack is
platform-specific, the world is not.

## Phase 5: Test the physics like a product

**Do**
1. Hold about 1,400 automated tests covering physics, gears, and limits
   (post text).

**Check**
- A physics change must break a test before it breaks a ride. If a change
  to gradient, gearing, or resistance can ship without a failing test,
  the coverage has a hole in that area.

**Why**
A trainer that lies about resistance is worse than no trainer: the rider
trusts their legs. Automated tests on physics, gears, and limits are what
let the author change the world without re-testing every gradient by hand.

## Open questions (from the comment thread, unanswered in the post)

- **LOD seam blending:** how are tile-border seams blended so the terrain
  does not pop while riding? (Any-Session-737)
- **Quality scaler order:** on phones, does the scaler drop view distance
  first or tile resolution? (Any-Session-737)
- **Trees and greenery:** "what did you use for your trees and greenery?"
  (Loose-Grab-848) — unanswered.
- **AI disclosure:** "What Claude workflow do you have? Should def
  disclose you are using ai. 1400 'tests' is a dead giveaway haha"
  (Brave-History-6502) — the author has not answered in the thread as
  retrieved. The 1,400 tests are stated as automated tests in the post;
  whether AI wrote them is not established here and is not claimed either
  way.

## The human method, distilled

1. **Real data in, tiles out:** elevation tiles are the world; the 60 km
   view distance is the feature.
2. **The trainer computes, you describe:** send grade and let the trainer
   work out the brake force; do not micromanage resistance.
3. **Design around the radio's latency:** low-pass the gradient and send
   it ahead, because the trainer applies it a second late.
4. **One codebase, one radio layer:** the platform difference is Bluetooth
   only.
5. **Tests are the product:** 1,400 automated tests on physics, gears, and
   limits are what make the world trustworthy.

## Failure modes

- **Pedalling through treacle.** Raw grade sampled off the tile mesh, sent
  without low-passing or look-ahead, lands a second late through the
  trainer's apply cycle. Fix: Phase 3, step 3.
- **Visible tile seams.** LOD blending that does not hide the border.
  Fix: Phase 1's check; the seam question is still open, so treat any
  visible pop as a bug, not a rendering quirk.
- **Quality scaler collapses the wrong thing.** Dropping tile resolution
  before view distance (or vice versa) without deciding. Fix: answer the
  scaler-order question deliberately and record it.
