---
name: village-scale-drone-dslr-photogrammetry
description: "Scan a whole abandoned village for game-ready assets: fly a DJI Mini 3 Pro manually for large structures, shoot Canon 600D close-ups for detail, budget 600-1,000 drone photos and 900-1,500 ground photos per house at about 1.5 hours each, orient in RealityScan with Define Ground, and set scale from one tape-measured stone. Trigger when a building-scale photogrammetry capture needs field numbers instead of a generic shoot."
---

# Village-Scale Drone + DSLR Photogrammetry (RealityScan)

## Purpose

This skill reconstructs the field-capture workflow from the author's
post and comments, step by step, so another agent can follow the same
process. Every phase has three parts: **Do** (the action), **Check**
(how the human verifies it), and **Why** (the principle). The core
method is: shoot far more photos than feels reasonable, from the air
and from the ground, and let the scan's detail carry the game-ready
conversion later.

This is a variant of
`capture/photogrammetry-realitycapture-game-assets`: a different
workflow (village scale, drone plus DSLR, stated photo counts and a
tape-measure scale step) for a different capture problem
(building-scale architecture rather than single objects).

## Source

Creator: WildCupcake1625. Reddit post:
https://www.reddit.com/r/photogrammetry/comments/1yi6q1u/ive_been_3d_scanning_an_abandoned_village_in/
(r/photogrammetry post 1yi6q1u, score 143, 18 comments; all 18
retrieved on a second fetch after the first returned an Arctic Shift
422; full post text recovered) | 2026-12-12 scout run, audit 4.
Location: Kayakoy, an abandoned village in southwestern Turkey. The
scans are for sale via links in the author's profile (not inspected;
no live browser in this loop). Native Reddit clip not frame-reviewed.

## Tools used

**RealityScan** for reconstruction; **DJI Mini 3 Pro** drone for
larger structures; **Canon 600D** DSLR for high-resolution close-ups;
a tape measure for scale. No RealityScan version, alignment settings,
or decimation/retopo steps are stated; none are claimed here.

## Phase 1: Fly the drone manually for the large structures

**Do**
1. Fly the DJI Mini 3 Pro manually (no loaded flight path).
2. Budget about 1.5 hours of shooting per house, "just shooting time,
   no travel or tea breaks," for "around 600-1,000 drone photos."
3. The author sometimes turns off obstacle avoidance in the drone
   settings. The author: "I don't recommend to do that because I've
   already dropped the drone a couple of times."

**Check**
- Coverage is the check: enough overlap for the whole building, from
  the air. No overlap percentage is stated.

**Why**
- A village of whole buildings cannot be captured from the ground
  alone; the drone sees roofs and upper walls the DSLR cannot.
  (Inference, labelled.)

## Phase 2: Shoot close-ups with the DSLR

**Do**
1. Shoot high-resolution close-ups with the Canon 600D: "about the
   same amount of time but requires more photos (900-1,500)."
2. Target "entire buildings to individual walls, doorways and small
   architectural details."

**Check**
- Detail is the check: the author's goal is "a detailed scan and
  sharp textures." When offered a Gaussian-splat conversion, the
  author declined: the goal is a detailed scan with sharp textures,
  not splats.

**Why**
- Close-ups carry the texture sharpness the drone's distance shots
  cannot. The author explicitly rejects the Gaussian suggestion on
  these grounds.

## Phase 3: Orient and scale in RealityScan

**Do**
1. "I just take photos and then orient the model in RealityScan using
   the Define Ground tool."
2. "I also measure a stone or some other easily identifiable part of
   the object with a tape measure so I can set the correct scale of
   the scan later on."

**Check**
- A commenter advises measuring "as long a distance as you can to be
  a baseline to minimise errors, instead of just a stone." The
  author does not answer that advice in the retrieved comments; it
  is recorded as commenter advice, not author practice. The author's
  stated position: "the precision from a stone is enough for me."

**Why**
- Scale from a single known measurement is the author's whole
  metrology: one tape-measured stone sets the scale of the entire
  scan. No control points, GPS, or RTK are mentioned.

## Phase 4: Keep the raw geometry detailed for game-ready conversion

**Do**
1. Keep "high detailed raw geometry to make gameready assets"
   (author's words). No retopo, decimation, UV, or baking step is
   stated in the retrieved evidence; the conversion from raw scan
   to game-ready asset is a stated goal, not a described step.

**Check**
- A commenter warns "50 million is too big to open and work with on
  most computers" and suggests exporting sections plus
  lower-resolution simplified models. The "50 million" figure is the
  commenter's, not the author's; no poly count from the author is in
  the retrieved evidence. The author replies only that it "depends
  on your goals."

**Why**
- Detail first, optimization later: the author wants the raw
  geometry to hold the stone-level precision, and treats
  simplification as a downstream export choice.

## AAA studio practice

- **DICE, GDC 2016, "Star Wars: Battlefront and the Art of
  Photogrammetry" (Keneth Brown, Andrew Hamilton).** DICE
  photographed real locations and original props from every angle
  and reconstructed them, using mainly Agisoft software while
  experimenting with RealityCapture. The talk's central lesson,
  as summarised in contemporary coverage, is that overlap is the
  single most important capture factor, and that shooting from
  further away makes overlap easier to achieve. The same coverage
  reports the pipeline ran the traditional asset phases but faster,
  with the high-topology sculpt phase becoming retouching, and an
  estimated 50% time saving at first, rising toward 70% with
  pipeline refinements. Sources:
  https://www.3dmag.com/inspiration/3d-scanning-star-wars-battlefront/
  and
  https://3dprintingindustry.com/news/3d-scanning-tech-drives-major-success-battlefield-1-97353/
- **Scale is not a check: RealityScan control and check points.**
  Published guidance drawn from the RealityScan and Metashape
  documentation separates the two jobs: a measured distance or
  control point sets scale, while separate points held back from
  the fit are what validate it. RealityScan recommends at least
  2 control points in 2 to 5 images, with test points distributed
  evenly in the scene. That is the production correction to this
  skill's single-stone method: the stone sets scale, it does not
  prove the scan is dimensionally correct. Source:
  https://www.3dmag.com/3d-wikipedia/terrestrial-photogrammetry-explained/

**Agent-executable upgrades**

1. **Capture manifest (`capture.json`).** One record per house:
   drone photo count, ground photo count, shooting minutes per
   tier, camera and lens, the tape-measured feature and its
   measured length, and a second, longer baseline measurement
   held back as a check (adopting the commenter's advice in
   Phase 3 as the check, not as author practice). Reject a house
   record that has only the single stone measurement and no
   held-back check.
2. **Count gate.** Before reconstruction, count image files per
   house and tier and compare them with the author's budgets
   (600 to 1,000 drone, 900 to 1,500 ground). Log any house
   below budget as under-covered rather than reconstructing it
   and discovering holes later.
3. **Scale-and-check gate.** After Define Ground and scaling in
   RealityScan, measure the held-back baseline in the model and
   record the difference from the tape value in `capture.json`.
   A house with no recorded check measurement stays unscaled
   for game-ready use, however detailed it looks.
4. **Section-export gate.** If the raw mesh is too large to open
   and work with on the target machine (the commenter's 50
   million polygon warning in Phase 4), export sections plus a
   lower-resolution simplified model and record both in the
   manifest. Do not silently decimate the only copy.

## The human method, distilled

1. **Shoot more than feels reasonable**: 600-1,000 drone plus
   900-1,500 ground photos per house, 1.5 hours each.
2. **Manual flight, author's own risk**: obstacle avoidance
   sometimes off, drones already dropped twice, not recommended.
3. **One tape-measured stone sets the scale**; that precision is
   enough for the author's game-asset goal.
4. **Sharp textures over splats**: decline conversions that trade
   the scan's detail for a lighter format.

**Depth status:** PARTIAL (full post text + all 18 comments; no
reconstruction settings, no poly counts from the author, no
retopo/UV/bake steps stated).
