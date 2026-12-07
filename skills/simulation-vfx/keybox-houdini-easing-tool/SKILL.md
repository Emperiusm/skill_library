---
name: keybox-houdini-easing-tool
description: "Ease motion-design keys in Houdini in one click with KeyBox (SoftKeyLabs): Quick Ease bezier-shape palette live while the shot plays, Transform Keys that scale and slide keys around a pin, Mirror and Invert, Ease Range retiming, Track View chaining with holds, reusable Clips, and a KeyBox Cam rig, all written as clean standard Houdini keys on any float or integer parameter. PARTIAL: no captions or transcript; workflow reconstructed from the full product description plus 6 storyboard frames of the 55-second demo. Trigger when easing keys by hand in the Animation Editor is the slowest part of a Houdini motion-design shot."
---

# KeyBox: One-Click Easing for Houdini Motion Design

## Purpose

This skill makes motion-design easing in Houdini fast the way SoftKeyLabs'
KeyBox does it: pick an ease shape, see it play, keep animating, and let the
tool write clean standard keys you can keep editing. Every phase has three
parts: **Do** (the action), **Check** (how the human verifies it), and
**Why** (the principle). The core method is: choose the shape, apply it to
the keys, chain the moves, never rebuild the same ease twice.

**Depth status: PARTIAL.** The demo video (55 s) has no captions or
transcript, so no spoken wording is quoted. The workflow below is
reconstructed from the full product description (feature list, compatibility,
licences) plus 6 storyboard frames read firsthand. The easing shapes and
parameters the demo shows on screen are not legible at storyboard
resolution and are not invented.

## Source

- Post: "I built a motion design tool for Houdini" by SoftKeyLabs —
  https://www.reddit.com/r/Houdini/comments/1ydqpfn/ (r/Houdini post 1ydqpfn,
  score 20, posted 2026-12-05). Scout audit 2026-12-06, audit 5.
- Demo: "Fast Motion Design Tool in Houdini | KeyBox Easing Tool" by
  SoftKeyLabs — https://www.youtube.com/watch?v=ibrS_P92YXI (55 s, 192 views
  per scanner metadata).
- Product page: https://softkeylabs.gumroad.com/l/lkxmb. Launch offer: code
  `KEYLAUNCH` for 25% off this week (description). Paid tool, free trial
  coming soon (post text).

## Tools used

Houdini 20.0, 20.5, or 21+ (tested on Windows; Linux / macOS: contact the
author before buying, per the description); KeyBox by SoftKeyLabs. Works
with MOPs. Licences: Indie (freelancers and solo artists, commercial work
included) and Studio (teams and companies); all version 1 updates are free.
Contact: softeyframe@gmail.com.

## Phase 1: Pick an ease from the palette and see it play

**Do**
1. Open KeyBox's Quick Ease palette: a library of bezier ease shapes
   (post text).
2. Pick a shape for the parameter or the selected keys. The ease applies
   live while the shot plays (description: "Quick Ease – a palette of ease
   shapes for any parameter or selected keys, live while the shot plays").
3. The demo frame (storyboard frame 2) shows the Animation Editor with an
   easing curve and a viewport preview (pink triangle) while the shot plays.

**Check**
- The move must play with the new ease immediately, without a separate
  preview render. The live playback is the check: if the ease reads wrong
  in motion, pick another shape from the palette instead of editing curve
  handles.

**Why**
Easing is judged in motion, not on the curve. A palette you can audition
live turns "which ease?" from a guess into a one-click test, which is the
whole point of the tool: the slowest part of motion design in Houdini is
easing keys in the Animation Editor (description).

## Phase 2: Apply the ease as clean standard keys

**Do**
1. Apply the chosen ease. KeyBox writes the move as clean, standard Houdini
   keys you can keep editing (description).
2. It works on any float or integer parameter: each axis of a vector, solver
   settings (description). Undo works everywhere.

**Check**
- After applying, the keys in the Animation Editor must be ordinary Houdini
  keys: selectable, editable, undoable. If a later artist opens the scene,
  they see normal keys, not a KeyBox dependency.

**Why**
A tool that locks the scene to itself is a liability. Standard keys mean
the scene stays editable and renderable by anyone, with or without KeyBox
installed ("Your scenes don't need KeyBox to open or render").

## Phase 3: Reshape keys without breaking the ease

**Do**
1. **Transform Keys:** scale and slide keys in time and value around a pin;
   every ease keeps its shape (description).
2. **Mirror & Invert:** flip any ease in one click (description).
3. **Ease Range:** retime existing keys to a new start and end
   (description).

**Check**
- After a transform, the ease shape must be unchanged: same curve, new
  timing or value range. If the shape deforms, the transform was applied
  to the wrong keys.

**Why**
Retiming is the most common motion-design edit, and hand-retiming an ease
usually destroys it. Scaling and sliding around a pin keeps the shape
while the timing moves, so a retime is a one-step edit instead of a
rebuild.

## Phase 4: Chain moves on one timeline and reuse them

**Do**
1. **Track View:** chain moves on one timeline, add holds, or keep things
   drifting (description).
2. **Clips:** save animation and reuse it on other nodes (description).
3. **KeyBox Cam:** use the ready-to-animate camera rig for camera moves
   (description).
4. The ease button sits on every Animation Editor, plus your own hotkey
   (description).

**Check**
- A chained sequence must play as one continuous move with holds where you
  put them, and a saved Clip applied to another node must reproduce the
  move. If either fails, the chain or the Clip was saved against the wrong
  node.

**Why**
Motion design is rarely one move: it is a chain of moves with holds
between them. Saving the chain as a Clip turns a finished move into a
reusable asset instead of a one-off keyframe session.

## Phase 5: Learn it from the offline docs

**Do**
1. Read the offline docs inside Houdini: 48 short video clips
   (description).

**Check**
- The docs are inside Houdini and offline, so they are available on a
  machine without internet. If a feature is unclear, the clip for it is
  the first place to look, not a forum search.

**Why**
A tool with 48 clips of docs is a tool the author expects people to learn
in the app. The docs are part of the product, not an afterthought.

## AAA studio practice

No named AAA studio was found using KeyBox itself (a paid indie tool launched in 2026, tested on Windows only), and none is claimed here. What production practice does establish is the shape KeyBox is imitating: reusable animation, retiming that preserves the work, and timing judged against a written three-stage discipline.

- **SideFX, Houdini for motion graphics.** SideFX's motion-graphics practice is procedural systems instead of one-off shots: motion designers build effects on flat ground, refine simulations after the fact, and wrap them onto the final screen, and for commercials they build timing into the simulation itself so retiming does not leave pieces intersecting or losing contact. (https://www.sidefx.com/industries/motion-graphics/)
  The direct parallel to this skill: KeyBox's Transform Keys and Ease Range are the small-scale version of that rule. A retime that deforms the ease is the Houdini equivalent of retiming in post; the shape-preservation regression below is what catches it.
- **Tumblehead Animation Studio, Turbulence (SideFX collaboration, 80 Level).** Turbulence was made entirely in Houdini, with Houdini central to rigging and animation through the KineFX and APEX workflows, plus Solaris for scene setup and Karma XPU for rendering, in collaboration with SideFX and its R and D team. (https://80.lv/articles/experience-turbulent-flight-in-this-animated-short-film-made-in-collaboration-with-sidefx ; https://www.sidefx.com/tech-demos/turbulence/)
  The lesson for this skill: a Houdini animation pipeline that stays inside Houdini, writing standard keys and reusable rigs, is a proven production shape. KeyBox's standard-keys output (Phase 2) is what lets a shot made with it sit in the same kind of pipeline without locking the scene to the tool.
- **SideFX, KineFX and APEX animation tooling (Houdini 21/22 release notes).** Houdini's animation tooling lets artists save, manage, and apply animations and single-frame poses through an animation catalog for reuse across projects, combine clips in a motion mixer, retarget animation onto a character, and add secondary motion (lag, overshoot, jiggle, spring) as a tool over existing animation instead of hand-keying it. (https://www.sidefx.com/docs/houdini/news/22/kinefx.html)
  The direct parallel to this skill: KeyBox Clips are the same idea at motion-design scale, a saved move reused on other nodes. The clip-reuse test below proves a Clip reproduces its move on a second node, the way a catalog entry must.
- **Riot Games, League of Legends VFX Style Guide (timing discipline).** Riot's guide states that linear timing curves ruin gameplay immersion, and that high-performance VFX rely on a compressed, non-linear three-stage lifetime curve: anticipation (a rapid wind-up), impact (the peak, fully activating within the first quarter of the effect's lifespan), and dissipation (a smooth fade-out, secondary to the main). (https://www.vfxapprentice.com/blog/10-league-of-legends-vfx-design-tips)
  The discipline this adds: an ease shape is not judged by its curve alone but by which stage of the three it serves. An ease auditioned live (Phase 1) should be named for its stage, anticipation, main, or dissipation, and a linear ease on a main beat is a defect under this rule, not a neutral choice.

### Agent-executable upgrades

1. **KeyBox manifest JSON.** Keep `keybox-manifest.json`: one entry per applied ease with ease name, affected parameters, frame range, key counts before and after, Clip name if saved, and the Houdini version and platform. A shot whose eases live only in the Animation Editor has no record to audit.
2. **Shape-preservation regression.** Before any Transform Keys or Ease Range edit, sample the ease curve at a fixed set of normalized times and record the values; after the edit, resample at the same normalized times and record the maximum deviation. The Phase 3 rule (same curve, new timing) becomes a measured comparison; any deviation beyond rounding is a deformed ease, and the edit is reverted, not eyeballed.
3. **Three-stage timing audit.** Label every chained move in Track View with its stage (anticipation, main, or dissipation) and its frame range in the manifest, and flag any linear segment on a main beat. The Riot timing rule above is the standard; an unlabelled chain has not been timed, only assembled.
4. **Clip reuse test.** Apply each saved Clip to a second node and compare the sampled motion against the original; record pass or fail in the manifest. A Clip that only works on the node it was saved from is not a reusable asset.
5. **Standard-key interchange gate.** After applying, verify in a copy of the scene that the keys are ordinary Houdini keys (selectable, editable, undoable, no KeyBox dependency required to open or render) and record the result. The Phase 2 promise is the gate; a scene that needs KeyBox installed to open fails it, whatever the product description says.

## The human method, distilled

1. **Audition, don't calculate:** pick an ease shape and watch it play;
   the eye decides, not the curve math.
2. **Standard keys out:** the tool's output must be editable by anyone,
   with or without the tool.
3. **Retiming preserves shape:** scale and slide around a pin; never
   rebuild an ease to move it in time.
4. **Save the move, not just the keys:** Clips turn finished motion into
   reusable assets.

## Authorship note (creator's own words)

The author states in the thread: "I used AI as a coding assistant, but the
design, the workflow and the months of testing in Houdini are mine." The
thread also carries scepticism about the "I built" framing ("'I built' is a
strong word"; "You mean AI..."). Neither claim is verified here. Judge the
tool on the keys it writes (Phase 2's check), not on how its code was
produced.

## Failure modes

- **Ease shape deforms on retime.** Hand-editing key times instead of
  using Transform Keys around a pin. Fix: use Ease Range / Transform Keys.
- **Scene depends on the tool.** Not a failure here by design: scenes open
  and render without KeyBox, and the keys are standard Houdini keys.
- **Wrong platform.** Tested on Windows only; Linux / macOS buyers are told
  to get in touch before buying. Check compatibility before paying.
- **Spoken demo content not recoverable.** The 55-second demo has no
  captions; the exact ease shapes and parameter values shown on screen are
  not legible at storyboard resolution and are not stated here. A
  transcript or a full-resolution frame review would add them.
