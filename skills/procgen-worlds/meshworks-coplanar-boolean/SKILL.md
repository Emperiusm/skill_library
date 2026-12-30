---
name: meshworks-coplanar-boolean
description: "Run flush, coplanar booleans in Blender with the MeshWorks plugin (Blender Bros) where native Float and Exact solvers glitch: prove the failure first, turn off competing boolean add-ons, snap cutters exactly coplanar, apply and inspect in Edit Mode and wireframe, keep cutters non-destructive until the design settles. Trigger when a boolean cutter must land exactly flush with a surface, or when evaluating MeshWorks before purchase."
---

# MeshWorks Coplanar Booleans in Blender

## Purpose

Reconstructs the workflow Josh (Blender Bros) demonstrates in "We (Somehow)
Created The 'Perfect' Boolean in Blender": native Blender booleans fail on
coplanar geometry, and MeshWorks' own boolean buttons handle the same cases
cleanly. Every phase has Do, Check, and Why. Evidence limits are part of the
skill: the mechanism is undisclosed, all demos are cubes and extrusions, and
the creator's late-video "Mesh Machine" naming conflicts with the MeshWorks
product name, so verify product identity before buying.

## Source

Source: https://www.youtube.com/watch?v=yafLAslLmkk | 526 s (8:46) |
YouTube channel scan (JoshGambrell), uploaded 2026-12-22, 4,076 views at
scan time. Full captions read (241 segments). Comments mined: 6 retrieved.

Tools used: Blender (version not stated), MeshWorks plugin by Blender Bros
(the product being sold; description link:
https://www.blenderbros.com/meshworks/), Bool Tool (named only as an add-on
to turn off), Mesh Machine (named at the end; see naming note below).
Price stated in the video: $97 list, launch promo "50% off, only 47 bucks"
(the arithmetic is the creator's; 50% of $97 is $48.50).

This audit reconstructs the exact workflow shown in the video, step by step,
so another agent can follow the same process. Every phase has three parts:
**Do** (the action), **Check** (how the human verifies it), and **Why**
(the principle). The video's core method is: prove native Blender booleans
fail on coplanar (flush, face-sharing) geometry, then run the same cases
through MeshWorks' own boolean buttons and inspect the applied result in
Edit Mode and wireframe.

Naming note, stated plainly because it matters for any purchase decision:
the description and the first half of the video call the plugin MeshWorks,
but from about 6:45 the creator repeatedly says "Mesh Machine" ("this is
why you want to use Mesh Machine for hard surface modeling", "grab a copy
of Mesh Machine", "Hope you enjoy Mesh Machine"). Mesh Machine is also the
name of a long-standing third-party Blender hard-surface add-on by a
different author. The video never explains the two names. Inference,
labelled: a script slip, or a rename mid-production. Do not buy on the
assumption that MeshWorks and Mesh Machine are the same product; verify on
the sales page first.

### Phase 1: Reproduce the native failure on coplanar cutters

**Do**
1. Place several cubes so cutter faces sit exactly flush with the target
   mesh's faces (coplanar: "these are on the same exact face. They're
   sharing the face").
2. Run a basic (Float solver) difference boolean on the first cutter.
3. Run the second, then switch its solver to Exact ("change this over to
   exact, so that way it hopefully works").
4. Run a regular boolean on a non-coplanar cutter as the control.
5. Duplicate a cutter, scale it up, run a difference boolean, then switch
   that one to Exact as well.
6. Apply all the booleans, hide the cutters, enter Edit Mode.

**Check**
- The coplanar Float boolean glitches; the coplanar Exact boolean also
  glitches or leaves stray geometry after applying ("if we actually go in
  and apply these here, you're going to see it actually didn't work. We
  [have] this stray geometry right here").
- The non-coplanar control "works just fine", isolating coplanarity as the
  variable.
- Edit Mode verdict: "we basically have a disaster of geometry on this
  mesh."

**Why**
The failure is numerical, not user error: "Blender unfortunately can't
calculate that well" when cutter and target share a face exactly. Exact
solver (created "about four years ago", per the creator) "tends to work,
but sometimes it doesn't work", and a result that looks right unapplied
can still be wrong once applied, so the check must happen after Apply, in
Edit Mode or wireframe, never on the live preview.

### Phase 2: Reject the standard workaround (move the cutter off the surface)

**Do**
1. Take the flush union case that Exact appears to fix, inspect it in
   wireframe: "it's has this weird, you know, issue even with the exact
   Boolean."
2. Nudge the cutter slightly off the surface, as commenters usually
   advise ("why don't you move it a little bit off the surface?").
3. Apply and inspect the seam.

**Check**
- Moving off-surface trades the glitch for a defect: "you're going to end
  up with this little gap right here... this really, really tiny, you
  know, set of faces and vertices right here."

**Why**
Flush is often the design intent, not sloppiness: "We want to keep this
coplanar. We want to keep this flush." A workaround that changes the
intended geometry (a gap, a sliver face strip) is not a fix for hard-surface
work where the cutter face is meant to land exactly on the surface.

### Phase 3: Run the same cases through MeshWorks

**Do**
1. Start a new scene. Turn OFF other boolean add-ons first: the first
   MeshWorks attempt fails because Bool Tool is still enabled ("the reason
   that's not working is because I think I have Bool Tool turned on. I need
   to turn that off... turn off any Boolean add-ons you have").
2. Vertex-snap a cutter so it is "perfectly overlapped" (coplanar), run
   MeshWorks difference.
3. Run a MeshWorks union on a second coplanar cutter; apply it.
4. Repeat difference and union on coplanar surfaces in wireframe view.
5. Recreate the tiny-extrusion case: small extrusion, cube snapped flush
   over it, scaled to cover it, MeshWorks difference.
6. A/B control: disable MeshWorks, delete that boolean, re-run the same
   cut natively (Float, then Exact), then re-enable MeshWorks and re-run.

**Check**
- Each MeshWorks result after Apply: "Zero issues. It's perfect."
  "Zero geometry issues. Zero, right?"
- The A/B control fails natively both ways ("we're going to get a
  disaster... If I go in here and change this to exact, it's still not
  going to work. We have these really weird mesh artifacts"), then passes
  again with MeshWorks on, same geometry, one button click.

**Why**
The claim is a replacement boolean calculation, not a solver setting: "You
don't need to use exact, float. You don't have to use any of these
anymore... The whole point of MeshWorks is you don't have to use these
other bad Boolean calculations." The A/B on identical geometry is the
evidence offered; the mechanism itself is never disclosed in the video.

### Phase 4: Non-destructive cutter workflow and re-union

**Do**
1. Keep cutters unapplied and revisit them ("this is completely
   non-destructive. I can go in here and I can, you know, go to Bull
   scroll [caption garble, likely a cutter-scroll feature] and just, you
   know, go back to my Boolean cutters unless I've applied them").
2. Use the default cutting mode ("which is what I prefer") to cut a
   coplanar section off in wireframe.
3. Grid-snap to a corner and re-union the cut piece back into its own
   object; apply; adjust in Edit Mode.
4. Fill a remaining small gap with another union.

**Check**
- Wireframe after each op: "everything looks fantastic. There's zero
  issues here."
- Edit Mode after apply and adjustment: "it's going to look completely
  fine" (with the caveat that pre-apply Edit Mode "looks weird... because
  this is before I use Mesh Machine" [sic]).

**Why**
Non-destructive cutters keep hard-surface decisions reversible until the
apply point, and re-union of a cut-off piece is the stress test: the piece
lands exactly coplanar with its parent, the precise case native solvers
fail.

### Phase 5: Product shape and install

**Do**
1. Install by drag and drop into Blender ("Literally, you drag and drop it
   into Blender and you're good to go... start using it in the next 20
   seconds").
2. Access via pie menu with all boolean options and cutting tools; pitched
   as "an all-in-one type of plugin" for hard-surface problems beyond
   booleans, though no other feature is demonstrated in this video.

**Check**
- No check offered in the video beyond the boolean demos. No version
  requirement, Blender version range, license terms, or refund terms are
  stated.

**Why**
Positioning, quoted: "using default Blender booleans or any other tools is
like driving horse and carriage in 2026."

### The human method, distilled
1. Isolate the variable before selling the fix: same cutters, coplanar vs
   not, Float vs Exact, add-on on vs off, applied and inspected every time.
2. Never trust the unapplied preview: "it might look like it worked here,
   but if we actually go in and apply these here, you're going to see it
   actually didn't work."
3. Flush is a design requirement, not an error to nudge away: "We want to
   keep this coplanar. We want to keep this flush."
4. One conflicting add-on silently breaks the tool: turn off every other
   boolean add-on before judging the result.
5. Keep cutters alive and non-destructive until the design settles; apply
   is the commitment point.

### Comments mined (6 retrieved, gems only)
- @appuser (mechanism hypothesis, unconfirmed by the creator): "it should
  tweak the object being used as the 'cutter' so it lines up exactly,
  compensating for the inaccuracies which cause the issues. It's surprising
  I haven't seen this before now in other plugins." This is a commenter's
  inference about how MeshWorks might work, not a disclosed mechanism.
- @khalilb12 asks the load-bearing question, unanswered in the retrieved
  thread: "arent you relying on blender 's existing manifold bool?" If the
  answer is yes, the value is in cutter preparation, not a new solver.
- @AGW3D asks how it handles organic shapes (sphere, torus), unanswered.
  Every demo in the video is cubes and extrusions; curved coplanar cases
  are untested on camera.
- @tbt_2.0 reports buying it two days earlier and being "totally happy";
  no parameters or defect reports in the thread.

**Depth status:** FULL for what the video shows (full captions, comments
mined, no download needed), with three evidence limits stated: the boolean
mechanism is undisclosed, all demos are box/extrusion geometry (no organic
or curved coplanar case), and the MeshWorks vs Mesh Machine naming conflict
is unresolved in the video itself.

## Update 2026-12-30: BoolWorks, 90-degree connection points, BoolSnap, Guide Snap

Second source: "The Old Boolean Workflow is DEAD..." (Josh - Blender Bros),
https://www.youtube.com/watch?v=ysw0F_mb3EM | 985 s (16:25), uploaded
2026-12-29. Full ASR captions read (423 segments); all 51 comments mined.
No price stated in this video (launch-period lowest price only; the $97 /
$47 figures above are from the first video). Creator comment: recorded
about 2 months before upload, since updated to 5.3. Full tutorials are
included with purchase (creator comment). Naming conflict resolved by the
creator in comments: "Mesh Machine isn't our addon, just fyi." MeshWorks
is Blender Bros' product; on-camera "Mesh Machine" slips are slips. The
verify-identity warning above can be retired.

### Phase 6: Draw cutters with BoolWorks, snapped coplanar

**Do**
1. Wireframe on, bevel on, BoolWorks on ("which is basically what allows
   us to draw cutters").
2. BoolSnap cutters onto the object perfectly coplanar; run difference
   cuts with bevel off and on; run a flush corner union.
3. Apply everything and inspect; reverse-test by difference-removing a
   piece and union-rebuilding the default cube.

**Check**
- "Absolutely zero topology artifacts" in both bevel states; applied
  result has "not a single mesh artifact. Zero."
- Flush union "repaired the geometry perfectly, non-destructively."

**Why**
Exact snap placement means the solver never sees near-coplanar
ambiguity. Non-destructive union repair makes cuts reversible by
geometry, not undo history.

### Phase 7: Judge booleans by their two connection points

**Do**
1. Native control: many arbitrary booleans (rectangles, rotated cuts,
   circles, N-gon) on a cube in wireframe; inspect connection points;
   toggle loop slide; apply and inspect.
2. MeshWorks on: draw cutters with BoolWorks, add weighted normal,
   escalate to rotated cuts, circles, N-gon cuts; move cuts after
   placement. Apply all in one click when modifier-stack performance
   matters.

**Check**
- Native connection points run "at a very, very harsh tangent" and
  produce artifacts; loop slide "doesn't always work... sometimes it
  makes the result worse."
- The rule: "the most ideal connection point is not like this, it's 90
  degrees... every Boolean needs two connection points. And then when
  you have two at 90 degrees, you can actually go in here and get rid of
  this junk." Bad connections limit bevels.
- MeshWorks claim: "Perfectly 90-degree connection points, which
  dynamically update... it recalculates these connection points at
  perfect 90-degree angles," including while moving cuts.
- Stated limit: overlapping bevels still break. "That's just polygon
  software."
- Mechanism as disclosed: scenario data in code ("we basically fed this
  add-on like a ton of different scenarios... it has data in the code
  that knows... how I should run the connections"). No algorithm, no
  benchmarks, no timings disclosed.

**Why**
The 90-degree connection-point rule is product-independent: any boolean
workflow can be scored by connection tangents before bevel or bake.
Dynamic recalculation removes topology janitor work after every cut.

### Phase 8: BoolSnap and Guide Snap placement

**Do**
1. BoolSnap: hold Control for corner snap, hover to choose the snap axis
   (yellow square); or toggle snap on for edge/vertex snapping without
   holding Control. Works with bevels on or off.
2. Repair loop: snap, press X, then X again for union.
3. Guide Snap: click, hold Shift while hovering reference points to set
   purple guide lines, align, X X for union. Stated provenance: "we
   basically built the same feature that Plasticity has."
4. A/B close: native snapped cube cutter fails coplanar; MeshWorks on,
   same cut passes non-destructively.

**Check**
- Guide-snapped union: "Zero topology artifacts. It's perfectly
  patched." Two misaligned attempts are shown and corrected on camera;
  alignment is operator-checked.
- "You don't have to worry about float Booleans or exact Booleans" once
  snapped coplanar (creator claim).

**Why**
CAD-style alignment (corner, axis, edge, vertex, guide lines) is what
makes flush boolean work usable instead of nudged.

### Comments mined 2026-12-30 (51 retrieved, gems only)
- Manifold objection answered: @mkotechno3972: "you can just use boolean
  manifold mode and have coplanar stuff since a year ago, in vanilla
  blender." Creator: "Manifold does not work in every situation. Give it
  a try on unions, insets and others. It still produces geometry
  artifacts as shown in the video." Creator-asserted, not benchmarked;
  add union and inset cases to the solver matrix below.
- @khalilb12 from use: "even with manifold, meshworks does other
  cleaning geo nodes (normal weights, auto shading, auto organizing
  modifers, ...) the latter is a real headache solved by meshworks."
  Single-user report of features not in captions.
- Positioning: creator on Boxcutter: "Boxcutter is fantastic, btw. We
  just needed more base functionality added on top of it, which is what
  MeshWorks is for." Base functionality under Hard Ops/Boxcutter-class
  tools, not a replacement. @williamcousert's "what can it do that Hard
  Ops/Boxcutter can't" went unanswered.
- Version floor signal: "Great addon too bad I'm stuck at blender 4.1"
  (@v..7-y6l). Inference, labeled: likely needs newer than 4.1; no
  version range stated.
- Top comment pushback (@basspig, 10 likes): coplanar failures "should
  be considered bugs and blender Foundation should fix the bugs."
  "Vibe coded" accusation disputed by creator citing MaterialWorks
  (2022) and development resources; no evidence either way in thread.

**Depth status (update):** FULL for what the video shows. Demos remain
cubes, rectangles, circles, and N-gon cuts on a box; organic or curved
coplanar cases still untested; mechanism still undisclosed beyond
scenario data; Manifold insufficiency creator-asserted in comments.


## AAA studio practice

Added 2026-12-24 from production sources. The video proves a narrow claim
on cubes. Shipped-game hard-surface practice shows where booleans sit in a
full asset pipeline, and what has to be checked after any boolean, flush
or not, before the result can ship.

- **Booleans are a blockout and high-poly tool inside a blockout, high-poly,
  low-poly sequence, not the final topology.** Ron Frölich, Principal Hard
  Surface Artist at Remedy Entertainment (Alan Wake II, Max Payne 1 & 2
  Remake; earlier Crytek, Crysis series, Ryse: Son of Rome, Hunt: Showdown),
  divides modeling into detailed blockout, high-poly, then final unwrapped
  low-poly, spends the bulk of his time in blockout, and uses Blender
  Boolean modifiers with Box Cutter there because modifier booleans can be
  changed or reordered, stay live and non-destructive, and do not care much
  about topology while shapes are being found:
  https://80.lv/articles/hard-surface-modeling-tips-tricks-for-creating-a-vintage-quirky-looking-gun
  Applied here: a clean coplanar cut solves the blockout problem. It does
  not by itself produce a game low-poly, UVs, or a bake. Judge MeshWorks
  on the stage it actually serves.
- **Messy boolean wireframe is acceptable in the high-poly if it bakes
  cleanly, and that is the real acceptance test.** Henrique Lopes, whose
  hard-surface credits include Rise of the Tomb Raider, Call of Duty, Rage
  2, Prey, and Spider-Man, uses sub-d for simple shapes and booleans for
  complex ones, builds booleans with enough geometry to be dynameshed and
  polished in ZBrush, and states of the resulting high-poly that it is a
  complete mess wireframe-wise but what matters is whether it bakes well
  to the low poly: https://80.lv/articles/004adk-modeling-animating-a-rhino-revolver
  Applied here: extend the video's Edit Mode and wireframe inspection
  with a bake test. A flush cut that looks perfect applied can still
  shade or bake badly, and a topologically ugly high-poly that bakes
  clean is production-acceptable. Neither direction is visible in the
  video's demos.
- **High-poly finish after booleans is its own step: bevels, weighted
  normals, or remesh and smooth.** Frölich finishes boolean blockouts
  either with Bevel and Weighted Normal modifiers, which he prefers first
  because the result stays close to the low-poly in volume and silhouette
  and bakes cleanly, or with a Lazy Remesh approach: crease sharp edges,
  Subdivision, Triangulate with Minimum Vertices 5 ahead of subdivision,
  Remesh set to Sharp with Octree Depth raised until smoothing shows no
  artifacts, then Corrective Smooth set to Only Smooth:
  https://80.lv/articles/hard-surface-modeling-tips-tricks-for-creating-a-vintage-quirky-looking-gun
  Applied here: if a flush boolean edge must catch light in game, plan
  the bevel or remesh finish explicitly. A mathematically flush, razor
  edge is a shading decision, not a finished edge.
- **Live, non-destructive boolean stacks are the established production
  pattern, with an explicit commit step.** Maxon's ZBrush documentation
  describes Live Boolean as a real-time preview of addition, subtraction,
  and intersection SubTools that stays editable, including sculpting and
  duplicating, until Make Boolean Mesh processes the final model, and
  notes the preview must be on before final creation so the result can be
  anticipated: https://help.maxon.net/zbr/en-us/Content/html/user-guide/3d-modeling/modeling-basics/creating-meshes/live-boolean/live-boolean-mode/live-boolean-mode.html
  Applied here: MeshWorks keeping cutters alive matches this pattern.
  Keep the same discipline the documentation implies: preview freely,
  commit deliberately, inspect the committed mesh, never the preview.
  This source is vendor documentation for ZBrush, not evidence about
  MeshWorks internals, and it says nothing about coplanar cases.
- **Native Blender already documents a solver tradeoff for coplanar faces,
  so any replacement must be benchmarked against all three solvers.**
  Blender's Python API describes Exact as the slower solver with the best
  results for coplanar faces, Float as simple and fast without support
  for overlapping geometry, and Manifold as fastest but working only on
  manifold meshes: https://docs.blender.org/api/5.1/bpy.types.GeometryNodeMeshBoolean.html
  Applied here: the video tests Float and Exact. A purchase or pipeline
  decision in current Blender also needs the Manifold solver in the A/B,
  on watertight inputs, before concluding a paid plugin is required.
  Labeled inference: solver availability depends on Blender version,
  which the video never states, so record the version in every test.

### Agent automation

Executable checks an agent can run before anyone pays for, or standardizes
on, a boolean plugin. No result below is claimed in advance. The harness
exists because the video's evidence is cubes, an undisclosed mechanism,
and an unresolved product name.

1. **Boolean regression scene.** Build one .blend with named cases:
   coplanar difference, coplanar union, tiny extrusion covered flush
   (the video's Phase 3 case), re-union of a cut-off piece (Phase 4), and
   the unanswered commenter cases, a sphere and a torus cutter landing
   flush. Keep every cutter as a separate, named object. Why: it converts
   the video's one-off demos plus its open questions into a repeatable
   test that survives plugin and Blender updates.
2. **Solver matrix, same geometry every time.** For each case run Float,
   Exact, and Manifold where the Blender version offers it, then
   MeshWorks if installed, with all other boolean add-ons disabled as
   Phase 3 requires. Record Blender version, solver, operation, and
   pass or fail per case in a table. Why: the A/B on identical geometry
   is the video's own evidence standard, extended to the solver it
   omitted.
3. **Applied-mesh audit, scripted.** After applying each result, count
   non-manifold edges, loose vertices and edges, internal faces where
   detectable, face count, and signed volume, and compare volume against
   the expected result for the cube cases where it is computable by
   hand. Fail any case with stray geometry even if the viewport looks
   clean. Why: Phase 1's lesson is that unapplied previews lie. Counts
   make the Edit Mode inspection repeatable by an agent.
4. **Bake gate before adoption.** Take one representative hard-surface
   part through the full sequence the production sources describe:
   boolean blockout, bevel and weighted normals or remesh finish,
   low-poly, UVs, bake. Adopt the plugin for production only if the bake
   is clean, per the Lopes acceptance test above. Why: flush geometry
   that bakes badly is not a production win, however perfect the cut.
5. **Identity and license check, recorded.** Before purchase, verify on
   the sales page that the product is MeshWorks by Blender Bros and not
   Mesh Machine by its different author, and record Blender version
   range, license terms, and price actually paid against the video's
   stated $97 list and $47 launch figures. Why: the naming conflict is
   unresolved in the source, and no version or license terms were stated.
