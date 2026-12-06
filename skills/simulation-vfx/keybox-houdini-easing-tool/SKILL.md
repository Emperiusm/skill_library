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
