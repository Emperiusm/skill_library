# Video tooling scout: have-vs-need, 2026-12-30

Run: daily video-tooling-scout, scheduled 08:18 EST, 2026-12-30. Depth-escalation
mode: `pre-approved`, max 2 media downloads per run (Ehsan 2026-09-27).
Window: last 2 days of posts. No live browser anywhere in this loop.
Report location note: this run's report lives in the goal workspace
(`hidden_files/scout-2026-12-30/`); the public copy is published to
skill_library `docs/scout-reports/`, per the skill's step 8. The task body's
`~/workspace/your_files/` path is stale under the goal workspace rules.

## Gap alerts

**None this run.** No extracted tool matches a P1/P2 row in
`references/p1-gaps.md` by keyword or by meaning. Adjacent items, stated so
they are not mistaken for gap fills:

- MeshWorks (below) is boolean cleanup: coplanar cuts and 90-degree
  connection points. It is adjacent by meaning to the Aegis P1
  mesh-refinement gap (Planer-class flatten, sharpen, deviation report,
  preserve UVs), but it reports no deviation metrics, does no planar
  flattening, and says nothing about UV preservation. It fills no gap.
- The soda-can video repeats the 3D Secrets gamepad course pitch (photo
  scan, retopologize, buttons, lighting, materials, rendering), already
  watchlisted 2026-12-29. Adjacent to the 2d3d production-conversion P1
  gap by the word retopology only; training, no parameters, fills nothing.

## Videos scanned

- Reddit (`bin/scan_videos.py 2`): 0 video posts kept from 23 configured
  subreddits (min score 20), and coverage failed entirely. Arctic Shift
  returned HTTP 500 for 20 subs and an HTTP 301 redirect loop for houdini,
  comfyui, and Simulated; PullPush returned HTTP 429 on the first sub
  (unity) and was skipped as rate-limited for the other 22. Per the skill,
  a 429 provider is not called again that run and the scan was not
  re-fired. This zero is NOT a verified quiet window; Reddit coverage for
  this run is absent, not empty. `served_by` is empty,
  `providers_rate_limited` is `["pullpush"]`.
- YouTube (`bin/scan_youtube.py 2`, 11 channels): first scan failed on
  every channel with SSL CERTIFICATE_VERIFY_FAILED (egress CA rotated
  again). Per the skill, the current CA from
  `/usr/local/share/ca-certificates/hatch-egress-ca.crt` was appended to
  the certifi bundle of the venv that runs yt-dlp
  (`~/workspace/skills/video-summarizer/.venv`), and the scan was run once
  more. The re-scan recovered: 3 videos, 0 warnings. The YouTube source
  is NOT down.
- Total scanned: 3 videos (0 Reddit + 3 YouTube). Deeply analyzed: 2 new
  videos. The third, "Blender Channels to Watch in 2027" (`epls5EeFc8o`,
  uploaded 2026-12-28, 21,045 views at scan), was already audited
  2026-12-28 and re-audited with recovered captions 2026-12-29; it is not
  re-audited a third time and does not count as a trending reappearance
  (same post, still inside the 2-day window).
- Depth escalation: 0 downloads attempted, 0 succeeded, 0 skipped. Both
  new videos yielded full captions, so the pre-approved allowance of 2
  was not needed. No approval gate was hit anywhere in this run.

## Deeply analyzed videos

## 1. "The Old Boolean Workflow is DEAD..." (Josh - Blender Bros)

Source: https://www.youtube.com/watch?v=ysw0F_mb3EM | 985 s (16:25) |
YouTube channel scan (JoshGambrell), uploaded 2026-12-29, 19,473 views at
scan, 19,489 views / 346 likes / 51 comments at metadata fetch. Evidence
read firsthand: full ASR captions (423 segments, track `en/asr`),
description, and all 51 comments (raw info JSON saved in the run dir).
This is the second MeshWorks video in a week: the product was first
audited 2026-12-24 from `yafLAslLmkk` (uploaded 2026-12-22) and
watchlisted then. ASR name spellings are unreliable ("Bull Works",
"Bull Snap", "Mesh Machine" for MeshWorks); the description, pinned
comment, and creator replies are the authority for names: MeshWorks,
BoolWorks, BoolSnap.

Tools used: Blender (version not stated in the video; creator comment
says the video was recorded about 2 months ago and he has since updated
to 5.3, in context his Blender version, labeled inference), MeshWorks
add-on by Blender Bros (description link
https://www.blenderbros.com/meshworks/), its BoolWorks cutter-drawing
mode, BoolSnap, and Guide Snap. Native comparison solvers: Float, Exact,
and, from comments, Manifold. Named in comments only: Hard Ops, Boxcutter
(competitors), Plasticity (guide-snap inspiration, stated in captions),
MaterialWorks (creator's earlier product, 2022 per his comment). No price
is stated in this video; the creator says only that it will be "at the
lowest price possible during the launch period" (15:46 to 15:50). The
$97 list / $47 launch figures are from the 2026-12-24 audit, not this
video, and are not re-verified here.

This audit reconstructs the exact workflow shown in the video, step by
step, so another agent can follow the same process. Every phase has three
parts: **Do** (the action), **Check** (how the human verifies it), and
**Why** (the principle). The video's core method is: prove native
booleans fail exactly where cutters land coplanar or connect at harsh
tangents, then draw cutters with BoolWorks and let MeshWorks recalculate
every connection point to 90 degrees, non-destructively, with snapping
that makes flush placement exact instead of nudged.

### Phase 1: Prove the coplanar failure natively (0:19 to 2:57)

**Do**
1. Move a boolean cutter across a cube so its face is coplanar with the
   cube's face ("overlapping with the same faces as the base object",
   0:41 to 0:45). Observe glitching.
2. Try the Exact solver, because Float "won't know how to calculate it"
   (0:52 to 0:54). Run a union (1:09 to 1:11).
3. Add a bevel on top of the Exact result (1:20 to 1:23).
4. Apply the booleans and inspect topology (1:33 to 1:43).
5. Control case: elevate the cutter slightly above the surface (1:53 to
   2:00), where it works; then snap it exactly down to the corner (2:04
   to 2:09), where it breaks again.
6. Union variant: line the cutter up on the top face so the union should
   connect flush (2:28 to 2:36).

**Check**
- Exact still produces "really nasty geometry" (1:13 to 1:16); Float
  "just won't work" (1:18 to 1:20); the bevel is "not even working
  properly" (1:25 to 1:27).
- After applying: "the topology here is still fundamentally messed up. We
  have all this weird kind of stray geometry" (1:35 to 1:43).
- The flush union is "not connecting properly" and leaves "geometry
  artifacts" you then "have to clean" and "sometimes it doesn't even
  clean" (2:33 to 2:50).

**Why**
Coplanarity is the normal hard-surface case, not an edge case: cutters
are meant to land flush. A solver that only works when the cutter hovers
forces a choice between a wrong dimension and broken topology. The check
must be after Apply, in wireframe or Edit Mode, because the live preview
hides stray geometry. Same standard as the 2026-12-24 audit, re-proven
here with union and bevel added to the failure set.

### Phase 2: BoolWorks cutters snapped perfectly coplanar (3:04 to 5:35)

**Do**
1. Enable MeshWorks, enter wireframe, add a bevel (3:15 to 3:20).
2. Turn on BoolWorks, "which is basically what allows us to draw
   cutters" (3:22 to 3:26).
3. Use BoolSnap to snap cutters onto the object so they are "perfectly
   coplanar geometry... literally perfectly aligned" (3:32 to 3:48).
4. Run difference cuts coplanar, toggle the bevel back on (3:59 to
   4:07), keep cutting.
5. In a corner, run a union boolean snapped flush (4:18 to 4:26).
6. Apply all booleans and inspect (4:47 to 4:56).
7. Reverse test: remove a piece with a difference boolean, then union
   the object back into the default cube (5:02 to 5:21).

**Check**
- "Absolutely zero topology artifacts" with bevel off and on (3:48 to
  3:50, 4:07 to 4:10).
- The corner union "repaired the geometry perfectly, non-destructively
  with zero mesh artifacts" (4:26 to 4:34).
- After applying everything: "there is not a single... mesh artifact in
  here. Zero" (4:50 to 4:59).
- Rebuilding the default cube by union is claimed "physically impossible
  in native Blender or with any other add-on" (5:23 to 5:28). Creator
  claim, demoed on a cube only.

**Why**
Snapping is half the product: if flush placement is exact by
construction, the solver never sees the near-coplanar ambiguity that
breaks Float and Exact. Non-destructive repair by union means a cut is
reversible by geometry, not by undo history.

### Phase 3: The connection-point problem, native (5:36 to 8:15)

**Do**
1. Turn MeshWorks off. Add many arbitrary booleans to a cube: rectangles,
   rotated cuts, circles, an N-gon cut (5:46 to 6:40), in wireframe so
   connection points are visible (6:08 to 6:13).
2. Inspect where cutter edges meet the base mesh (6:45 to 6:59).
3. Toggle loop slide off and on (7:03 to 7:11).
4. Apply all booleans and examine the connection points (7:20 to 7:24).

**Check**
- Connection points are "a freaking mess" because they run "at a very,
  very harsh tangent" (6:45 to 6:59), producing "really nasty
  artifacts" (7:00 to 7:02).
- Loop slide is not a fix: "that doesn't always work. In fact, sometimes
  it makes the result worse" (7:05 to 7:11).
- The ideal, stated as a rule with an on-screen diagram (7:56 to 8:03):
  "the most ideal connection point is not like this, it's 90 degrees...
  every Boolean needs two connection points. And then when you have two
  at 90 degrees, you can actually go in here and get rid of this junk"
  (7:20 to 7:42). Bad connections "limit your bevels" (8:11 to 8:15).

**Why**
This is the transferable principle of the video, independent of the
product: a boolean cut is only as clean as its two connection points,
and 90-degree connections are the ones that dissolve out and bevel
cleanly. Harsh tangents are where artifacts and bevel failures are born.
Any boolean workflow, native or add-on, can be judged by this metric.

### Phase 4: Dynamic 90-degree recalculation (8:16 to 11:05)

**Do**
1. Turn MeshWorks back on, default cube, bevel on, wireframe shown
   (8:18 to 8:27). Turn on BoolWorks and draw cutters (8:29 to 8:34).
2. Add a weighted normal for shading (8:43 to 8:45).
3. Escalate complexity: rotate cuts, add a circle, draw an N-gon cut
   with the N-gon tools (8:57 to 9:18). Move cuts around after placing
   them (9:35 to 9:44).
4. Fill the scene with booleans "all over the place" (9:55 to 10:01),
   then apply them all in one click when performance matters (10:53 to
   10:59).

**Check**
- "Perfectly 90-degree connection points, which dynamically update...
  No matter where I place these cuts, it recalculates these connection
  points at perfect 90-degree angles" (8:37 to 8:51), including while
  moving cuts (9:38 to 9:48).
- Stated limit: "you might have natural limitations if the bevel's
  overlapping. That's just native to Blender. That's just polygon
  software" (9:21 to 9:27).
- Performance: fine in the demo; lag is attributed to Blender's modifier
  stack generally ("the more Booleans you have in the modifier stack,
  the slower the scene might get", 10:43 to 10:48), with one-click apply
  as the fix and "you're never really going to need 100 Booleans in the
  modifier stack anyways" (11:00 to 11:02). No timings, counts, or
  benchmarks are given; these are creator assertions, not measurements.
- Mechanism, as disclosed: "we basically fed this add-on like a ton of
  different scenarios, really, really complex situations. So it has data
  in the code that knows, okay, this is how I should run the
  connections... This is pretty complex mathematics" (10:13 to 10:33).
  That is a scenario-table claim, not an algorithm disclosure. Whether it
  builds on Blender's Manifold solver is still not answered by the
  creator (see comments).

**Why**
If connection points are recalculated continuously, the artist stops
doing topology janitor work after every cut and the bevel stack stays
valid while the design moves. The honest boundary the creator himself
states: overlapping bevels still break, because that is polygon software,
not solver choice.

### Phase 5: BoolSnap and Guide Snap precision placement (11:06 to 14:03)

**Do**
1. New scene, MeshWorks enabled, BoolWorks on, BoolSnap on (11:06 to
   11:29).
2. Hold Control for automatic snap to corners; hover to choose the snap
   axis, shown by a yellow square (11:33 to 11:53). Works with bevels
   off or on (11:38 to 12:12).
3. Turn on the toggle snap so snapping stays on without holding Control;
   it snaps "to all the edges or to the vertices" (12:14 to 12:24).
4. Repair cuts by snapping and pressing X, then X again for union
   (12:28 to 12:37, repeated 13:10 to 13:13 and 13:33 to 13:35).
5. Guide Snap for off-view alignment: click, hold Shift while hovering
   reference points to set purple guide lines, align to them, X X for
   union (12:57 to 13:13). Stated provenance: "we basically built the
   same feature that Plasticity has" (12:57 to 13:02).
6. A/B close: turn MeshWorks off, snap a plain cube cutter to the same
   vertex, scale it up, bevel on, native difference boolean (14:07 to
   14:31); then turn MeshWorks back on and re-run (14:53 to 15:05).

**Check**
- Snapped cuts are "all coplanar... the topology has zero issues. You
  don't have to worry about float Booleans or exact Booleans" (11:56 to
  12:05).
- Guide-snapped union: "Zero topology artifacts. It's perfectly
  patched" (13:13 to 13:17). Two misaligned attempts are shown and
  corrected on camera (13:26 to 13:43), so alignment is operator-checked,
  not automatic.
- Native A/B: "Blender cannot handle coplanar Booleans like this. You
  have this really nasty mesh artifacts in edit mode" (14:31 to 14:40);
  MeshWorks on: "Zero issues. It perfectly calculates this
  non-destructively" (15:01 to 15:07).

**Why**
Precision placement is what makes coplanar work usable: corner snap,
axis choice, edge/vertex snap, and guide lines copied from Plasticity
(a CAD-style modeler) bring CAD alignment habits into a polygon tool.
The X X union repair loop turns boolean modeling into reversible Lego,
in one commenter's words, "seamless lego" (@MaorHazon, 4 likes).

### The human method, distilled
1. Prove the failure on the exact geometry class before selling the fix:
   coplanar, union, bevel-on-top, applied and inspected, with a hovering
   control case.
2. Judge every boolean by its two connection points: 90 degrees dissolves
   and bevels clean; harsh tangents are the artifact source.
3. Make flush placement exact by snapping (corner, axis, edge, vertex,
   guide lines) instead of nudging cutters off the surface and accepting
   sliver geometry.
4. Keep cuts non-destructive and reversible by union repair; apply in
   one click only when modifier-stack performance demands it.
5. State the boundary honestly: overlapping bevels still break; that is
   polygon software, not a solver bug.
6. Answer the strongest objection in comments, not in the pitch (see
   Manifold exchange below).

### Comments mined (51 retrieved, gems only, verified in raw JSON)
- Manifold objection, the load-bearing one: @mkotechno3972 (6 likes):
  "dude you can just use boolean manifold mode and have coplanar stuff
  since a year ago, in vanilla blender". Creator reply (@JoshGambrell,
  4 likes): "Manifold does not work in every situation. Give it a try on
  unions, insets and others. It still produces geometry artifacts as
  shown in the video." So the omitted-solver question from the
  2026-12-24 audit now has a creator answer: Manifold is claimed
  insufficient for unions and insets. Still creator-asserted, not
  independently benchmarked; the regression-scene test in the existing
  skill stands.
- @khalilb12 (the same commenter who asked the Manifold question on
  2026-12-24) now reports from use: "even with manifold, meshworks does
  other cleaning geo nodes (normal weights, auto shading, auto
  organizing modifers, ...) the latter is a real headache solved by
  meshworks". New feature evidence not in captions: geometry-nodes
  cleaning, normal weights, auto shading, automatic modifier-stack
  organization. Single-user report, labeled as such.
- Naming conflict resolved by the creator: "@Arcana_XVIII Mesh Machine
  isn't our addon, just fyi. Glad you're enjoying MeshWorks tho"
  (@JoshGambrell). The 2026-12-24 audit's verify-identity warning can be
  retired: MeshWorks is Blender Bros' product, Mesh Machine is a
  different add-on, and the creator's on-camera "Mesh Machine" slips are
  just slips.
- Positioning vs incumbents: @williamcousert asks "What can MeshWorks do
  that I can't do with Hard Ops/Boxcutter?", unanswered in thread.
  Creator on Boxcutter: "Boxcutter is fantastic, btw. We just needed
  more base functionality added on top of it, which is what MeshWorks is
  for." So MeshWorks is pitched as base functionality under Hard
  Ops/Boxcutter-class tools, not a replacement for them.
- Included training: @ksharpe10 asks if tutorials are included; creator:
  "yes full set of tutorials for using it are included!" @danielzin_f is
  "waiting for the MeshWorks acceleration course", so a course is
  expected but not announced in this evidence.
- Version floor signal: @v..7-y6l: "Great addon too bad I'm stuck at
  blender 4.1" (3 likes). Inference, labeled: MeshWorks likely requires
  a newer Blender than 4.1; no version range is stated anywhere in the
  evidence.
- Price sensitivity: a Japanese commenter says at roughly $30 to $35
  they would buy, otherwise they will make do with Boxcutter already
  purchased. No price is confirmed in this video.
- Adoption signals: @JerryBWagoner installed it the night before;
  @AllThingsFilm1: "I'm so glad I got MeshWorks. It's a game changer!
  (Not a sponsored comment.)"; @Fuzzyfeltz, a Hard Ops and Boxcutter
  owner, expects MeshWorks to be "another valuable tool".
- Pushback: @basspig (10 likes, top comment): "They should be
  considered bugs and blender Foundation should fix the bugs. It
  shouldn't be necessary to build an add-on to patch around a bug."
  @Kreuzrippengewoelbe calls it "literally vibe coded"; creator replies
  they did not vibe-code MaterialWorks in 2022 either and cites
  financial resources and education behind the tool. No evidence either
  way in thread; recorded as dispute, not fact.

**Depth status:** FULL for what the video shows (full ASR captions, all
51 comments mined, no download needed), with evidence limits stated:
every demo is still cubes, rectangles, circles, and N-gon cuts on a box;
no organic or curved coplanar case; no price, version range, license, or
benchmark numbers in this video; mechanism described only as scenario
data in code; Manifold insufficiency is creator-asserted in comments,
not benchmarked on camera.

## 2. "Part 1: Soda Can Product Animation (Blender Tutorial)" (Ryan King Art)

Source: https://www.youtube.com/watch?v=-NeMAiF0EUY | 1773 s (29:33) |
YouTube channel scan (RyanKingArt), uploaded 2026-12-30, 218 views at
scan, 224 views / 55 likes / 9 comments at metadata fetch. Evidence read
firsthand: full manual captions (385 segments, track `en/manual`),
description, and all 9 comments (raw info JSON saved in the run dir).
Part 1 of a 5-part series; parts 2 to 5 (lighting/materials/UV, label
texture, water droplets/render/composite, product animation) are
announced, not yet published at scan time ("Watch Part 2: (Coming
Soon)" in description).

Tools used: Blender only for modeling (version not stated). Resources
named for the series: Pixabay reference and label images (side and top
can views, gluten-free icon, recycle icon, raspberry icon, barcode,
registered-trademark mark), Visendo font and Source Sans Pro from
101fonts.com, Poly Haven "climbing gym" HDRI at 1K HDR, and the
creator's brushed metal / brushed chrome procedural material (free
tutorial, Gumroad purchase, or included in his Ultimate Blender
Procedural Material Pack). Paid project files include the finished and
animated .blend, renders, textures, and fonts; no price stated in
captions. The 3D Secrets gamepad course pitch repeats (35% off code
RYANKING until January 7th per description; course over 6 hours, 43
lessons, Discord access, per captions 2:32 to 2:41).

This audit reconstructs the exact workflow shown in the video, step by
step, so another agent can follow the same process. Every phase has three
parts: **Do** (the action), **Check** (how the human verifies it), and
**Why** (the principle). The video's core method is: model a hard-surface
prop at real-world scale against locked reference images, starting from
a low-segment cylinder, shaping the silhouette by extrude-and-scale
loops, mirroring the asymmetric detail, then sharpening a subdivision
surface with loop cuts and bevels judged at final render distance.

### Phase 1: Series plan and resource lock (0:00 to 5:44)

**Do**
1. State the 5-part plan: part 1 model the can; part 2 basic lighting,
   materials, UV unwrap; part 3 build the label texture in Blender
   (images, decals, text); part 4 water droplets, rendering,
   compositing; part 5 spin animation with animated camera (0:35 to
   1:15).
2. Set audience and pace: intermediate users, basics assumed, repetitive
   parts skipped (0:18 to 0:34).
3. Lock resources before modeling: side and top reference images, label
   icons, barcode, trademark mark, two fonts, the Poly Haven climbing
   gym HDRI at 1K, brushed chrome material (3:37 to 5:43). All free
   except the optional project files and material.

**Check**
- HDRI choice is justified by reflection behavior, not brightness: "it
  has kind of these bright lights up here... window lights... these
  lights will add some really nice reflections... vertical reflections
  to the metal can" when it moves (4:52 to 5:09). 1K is enough; no
  larger size is used.

**Why**
A product animation is judged on reflections in motion, so the lighting
environment is chosen in part 1, before the model exists. Resource lock
up front keeps a 5-part series reproducible for followers.

### Phase 2: Real-world scale reference rig (5:44 to 8:28)

**Do**
1. Delete the default scene. Add a plane (Shift+A, Mesh, Plane), rotate
   90 degrees on X in Edit Mode, front view (5:47 to 6:15).
2. Turn on edge-length overlay; switch scene units length from meters to
   centimeters (6:19 to 6:31).
3. Scale the plane to exactly 12.3 cm tall by 6.6 cm wide, "about the
   size of a soda can" (6:31 to 6:50). Delete its vertices' faces so it
   remains a size reference, turn edge length back off, save (6:54 to
   7:11).
4. Add a cylinder with vertices set to 20 (7:13 to 7:19), scale it to
   fit the reference in front view.
5. Drag in the side reference image, scale and rotate it 90 degrees to
   match, wireframe to compare (7:34 to 7:53). Delete the measuring
   plane. Make the reference unselectable via the outliner selectable
   toggle (7:57 to 8:10). Repeat for the top reference in top view
   (8:13 to 8:28).

**Check**
- "I'm really not concerned about getting it 100% accurate. I just want
  to get it pretty close to the real life scale" (7:47 to 7:53).
- References cannot be accidentally moved once selectable is off.

**Why**
Stated: "model this to the real life scale in Blender... that just is a
good workflow and also can produce more accurate renders, especially
when depth of field is involved" (5:51 to 6:01). Scale is set by a
measured primitive (12.3 by 6.6 cm), not eyeballed against the photo,
which has perspective distortion (noted at 9:29 to 9:38). Twenty cylinder
vertices is the base resolution the subdivision surface will smooth;
segment count is a topology decision made before any detail.

### Phase 3: Silhouette by extrude-and-scale loops (8:28 to 10:10)

**Do**
1. Bottom: select the bottom loop, raise it, extrude down and scale in
   twice (8:31 to 8:46). Inset the bottom face in solid view (8:52 to
   8:56); set viewport clip start to 0.1 so close zoom does not clip
   (8:56 to 9:05). Extrude the inset up, scale in (9:05 to 9:10).
2. Top: bring the top down, extrude up and scale in repeatedly to form
   the neck; add a loop cut, scale it up; box-select and scale loops
   along Z (9:14 to 9:55).
3. Lip: inset the top face, scale in, extrude down (9:57 to 10:05).

**Check**
- Work alternates front orthographic (profile truth) and solid view
  (form truth); the apparent rounding in perspective view is identified
  as camera perspective, not geometry (9:26 to 9:38).

**Why**
A lathed profile built from extrude-scale steps keeps every ring a clean
loop, which is what later loop-cut sharpening and UV unwrapping (part 2)
depend on. Clip start 0.1 is a small-object workflow necessity at
centimeter scale.

### Phase 4: Asymmetric top detail under Mirror (10:10 to 16:44)

**Do**
1. Read the top reference as stacked features: outer lip, dip, rise,
   then the non-circular triangular opener recess (10:15 to 10:35).
2. Hide the bottom and a loop with H so wireframe box-select cannot grab
   them (11:03 to 11:15). Delete the top faces, extrude the boundary
   loop inward in steps, add loop cuts for the dip, edge-slide with
   double-tap G (11:17 to 12:07).
3. Add a Mirror modifier with clipping on, after deleting one side's
   vertices (12:47 to 13:01), so only one side of the asymmetric detail
   is modeled. Drag vertices to fit the lip (13:10 to 13:28).
4. Continue extrude-scale rings inward, fill gaps with F fills, shape
   the triangular recess by moving ring vertices unevenly (13:28 to
   15:47). Clean topology with the knife tool (K, click, click, Enter)
   so loops run around (15:49 to 16:07).
5. Final shaping: rotate and raise loops, extrude the center face down,
   bring an edge in (16:07 to 16:34). Unhide all (Alt+H), save
   (16:50 to 16:56).

**Check**
- Mirror is added only after the outside is modeled ("since we've
  already modeled the outside, let's now add a mirror", 12:43 to 12:47),
  so symmetric profile work is not doubled and asymmetric work is halved.
- Hidden geometry is the selection-safety check: what is hidden cannot
  be box-selected by accident.

**Why**
Decompose a complex top into concentric rings first, asymmetry second.
The mirror boundary is a workflow decision with a save point before it
is applied later (Phase 5), because applying mirror is the commitment
point for full-circumference editing.

### Phase 5: Subdivision sharpening, mirror apply, bevels (16:44 to 22:07)

**Do**
1. Add subdivision surface with Ctrl+2, shade smooth (16:56 to 17:01).
   Disable the modifier in Edit Mode so editing shows the cage while
   object mode shows the smoothed result (17:09 to 17:17).
2. Fill the bottom loop with F (17:19 to 17:23). Sharpen edges with loop
   cuts (Ctrl+R) dragged toward each edge; inset a face and toggle
   boundary with B (17:26 to 17:40).
3. Save incremental before applying the mirror ("just in case you want
   to come back to this file in case you want to use the mirror", 18:07
   to 18:15), then apply the mirror modifier (18:15 to 18:24).
4. Round the circular lip and top edges with Ctrl+B bevels, scrolling
   for about four cuts on the main lip, fewer (about three) on smaller
   edges (18:28 to 19:00, 19:53 to 20:02).
5. Iterate loop cuts around top, middle, and bottom, checking in object
   mode after each cluster; edge-slide stretched vertices back (19:03
   to 22:07).

**Check**
- Sharpness is judged in object mode with subdivision on, never on the
  cage: "back in object mode, you can see that's a bit sharper" is the
  repeated verdict (17:37 to 17:40 and throughout).
- Bevel width controls sharpness: "the size of the bevel is going to
  control the sharpness" (19:00 to 19:03).
- Distance check caps the effort: "this is a very tiny detail. We're not
  going to be looking at it that close... from this far away, that looks
  pretty nice" (21:27 to 21:35).

**Why**
Loop cuts and bevels are two sharpening currencies: loop cuts tighten
subdivision locally, bevels add real rounded edge geometry that catches
light. Spending either beyond final render distance is waste; the
distance check is the budget rule.

### Phase 6: Tab and rivet as separate objects (22:07 to 29:33)

**Do**
1. Model the pull tab as a separate object from a plane in top view:
   scale tiny, extrude, loop cuts, shape by moving and rotating
   vertices, delete one side, Mirror modifier from the center origin
   (22:42 to 23:38).
2. Fix merge behavior at small scale: lower the merge distance from 0.1
   to about 0.01 so vertices do not merge prematurely; enable clipping
   (23:54 to 24:11). Flatten edges by scaling selected loops on X by
   zero (25:02 to 25:07). Extrude for thickness, squash, Ctrl+2
   subdivision, shade smooth (25:11 to 26:04).
3. Model the rivet button as a separate 12-vertex circle, filled,
   extruded, subdivision, inset faces top and bottom, local view with
   numpad slash to edit in isolation (27:00 to 28:03).
4. Place tab and rivet on the can top; final proportion pass: scale the
   whole can thicker with Shift+Z (exclude Z) because it "felt a little
   bit too thin" (28:28 to 28:44). Delete reference images, save
   (28:49 to 29:03).

**Check**
- The reference tab is slightly offset in the photo, and that is read as
  manufacturing reality, not modeling error: "it would be mass-produced
  in a factory. So, it wouldn't be exactly straight" (22:16 to 22:24).
  The reference is rotated straighter for modeling anyway.
- Accuracy cap repeated: "I'm not super concerned with giving
  everything super perfectly accurate because we're going to be
  rendering it like... this far away" (26:22 to 26:29).

**Why**
Separate objects for tab and rivet keep each part's topology simple and
let placement be adjusted without touching the can. Merge distance is a
scale-dependent setting: at centimeter scale the default 0.1 swallows
detail, the same lesson as clip start 0.1 in Phase 3. Final proportion
is judged by eye at render distance, overriding the reference when the
reference reads wrong.

### The human method, distilled
1. Lock scale, references, and the reflection environment before
   modeling; a product shot is judged in motion, not in the viewport.
2. Measure with a primitive (12.3 by 6.6 cm), fit photos to the measure,
   never the reverse; photos carry perspective lies.
3. Build the profile from extrude-scale rings so every feature stays a
   clean loop for later sharpening and UVs.
4. Mirror only the asymmetric part, save incremental before applying
   the mirror, and treat apply as the commitment point.
5. Sharpen subdivision with loop cuts and bevels, judged in object mode
   at final render distance; detail below that distance is not modeled.
6. At centimeter scale, retune the tools: clip start 0.1, merge distance
   about 0.01, units in centimeters.
7. Keep small parts as separate objects; adjust proportion by eye at the
   end even against the reference.

### Comments mined (9 retrieved, gems only, verified in raw JSON)
- No technique gems. The thread is requests and thanks: @Sam-wo4wn
  confirms the series answers their condensation request (part 4 water
  droplets), creator confirms he remembered the request. One beginner
  asks how to judge whether a model is "optimal" versus "a mess"
  (@theauditorbob6328), unanswered in the retrieved thread; that
  question is exactly what Phase 5's render-distance check answers in
  the video itself.

**Depth status:** FULL for part 1 (full manual captions, all 9 comments
mined, no download needed). Series is incomplete: parts 2 to 5
(lighting/materials/UV, label texture, droplets/render/composite,
animation) are announced only. No price for project files or material
pack is stated; Blender version not stated.

## Tooling extracted

| Tool / stage | Found in | Evidence |
|---|---|---|
| MeshWorks coplanar boolean add-on (Blender Bros) | video 1 | captions 3:04 to 5:35; description link; pinned comment |
| BoolWorks cutter drawing | video 1 | captions 3:22 to 3:26, 8:29 to 8:34 |
| Dynamic 90-degree boolean connection points | video 1 | captions 7:20 to 7:42 (rule), 8:37 to 8:51 (dynamic) |
| BoolSnap (corner, axis, edge, vertex, toggle) | video 1 | captions 11:29 to 12:24 |
| Guide Snap (Plasticity-style guide lines) | video 1 | captions 12:57 to 13:13 |
| X X union repair loop | video 1 | captions 12:32 to 12:37 |
| MeshWorks geo-nodes cleaning, auto shading, modifier auto-organization | video 1 comments | @khalilb12 report, single user |
| Native Manifold solver limits (unions, insets) | video 1 comments | @mkotechno3972 claim, creator rebuttal |
| Real-world-scale reference rig (12.3 by 6.6 cm) | video 2 | captions 5:51 to 7:11 |
| 20-vertex cylinder + subdivision prop profile | video 2 | captions 7:13 to 7:19, 16:56 to 17:01 |
| Mirror-then-apply with incremental save | video 2 | captions 12:47 to 13:01, 18:07 to 18:24 |
| Loop-cut and bevel subdivision sharpening at render distance | video 2 | captions 17:26 to 22:07 |
| Centimeter-scale tool retuning (clip 0.1, merge 0.01) | video 2 | captions 8:56 to 9:05, 23:54 to 24:11 |
| Poly Haven climbing gym HDRI 1K for metal reflections | video 2 | captions 4:47 to 5:09 |
| Brushed chrome procedural material (creator's pack) | video 2 | captions 5:19 to 5:43 |

## Per-repo have-vs-need

### Aegis (primary)

| Tool/stage | Found in | Status | Repo evidence | Recommendation |
|---|---|---|---|---|
| MeshWorks coplanar booleans + BoolWorks | video 1 | NEED | inventory has weld/merge, UV xatlas, LODs, QA; no boolean modeling stage, no Blender add-on set | watchlist: relevant only if a human hard-surface modeling seat is staffed; foundry input is generated meshes, not hand booleans |
| 90-degree connection-point rule | video 1 | PARTIAL | QA gates exist (`runtime/qa`), but no connection-point or tangent metric is in the inventory | backlog as a QA metric idea: score boolean connection tangents in mesh QA; cheap, product-independent |
| BoolSnap / Guide Snap placement | video 1 | NEED | no DCC placement tooling in inventory | skip for now: placement UX for a human modeler Aegis does not currently staff |
| Real-world-scale reference rig | video 2 | PARTIAL | intake/ concept generation exists; no measured-reference modeling stage | watchlist: scale discipline transfers to intake specs (state real dimensions per asset type) |
| Subdivision prop profile workflow | video 2 | NEED | TRELLIS-2 generation plus weld/UV/LOD, no hand-modeled sub-D stage | skip: generated-mesh pipeline, hand modeling is not the bottleneck |
| Poly Haven HDRI / brushed chrome material | video 2 | NEED | ORM packing and OptiX baking exist; no HDRI look-dev stage in inventory | watchlist for review/ render QA lighting only |

### 2d3d

| Tool/stage | Found in | Status | Repo evidence | Recommendation |
|---|---|---|---|---|
| MeshWorks coplanar booleans + BoolWorks | video 1 | NEED | pipeline is reference reconstruction, projection painting, pixelize; no boolean stage | skip: 2d3d assets are plates and projection, not boolean hard surface |
| 90-degree connection-point rule | video 1 | NEED | QA gates are image/manifest/compliance; no mesh tangent metric | skip unless generated meshes enter 2d3d |
| Real-world-scale reference rig | video 2 | PARTIAL | reference-driven pipeline with plate extraction and fidelity measurement | watchlist: measured-scale discipline already partly present via fidelity docs |
| Subdivision prop profile workflow | video 2 | NEED | no hand-modeling stage in inventory | skip |
| Poly Haven HDRI / brushed chrome | video 2 | NEED | procedural texture generators exist; no HDRI product look-dev | skip: toon/plate look, not product render |

### Desktop City

| Tool/stage | Found in | Status | Repo evidence | Recommendation |
|---|---|---|---|---|
| MeshWorks coplanar booleans + BoolWorks | video 1 | NEED | headless Blender sprite renders and procedural authoring (`tools/gen_iso_sprites.py`, `procedural_art.py`); no boolean add-on | watchlist: city props are procedural; hand boolean cleanup would only matter for hero props |
| 90-degree connection-point rule | video 1 | PARTIAL | asset standards and measurement tools exist (`asset_standards.py`, `measure_*`); no tangent metric | backlog idea: add connection-tangent check to asset measurement if boolean props appear |
| Real-world-scale reference rig | video 2 | PARTIAL | sprite contract with stable IDs, anchors, decoded-memory bounds; reference extraction tools | watchlist: centimeter-scale discipline fits sprite prop authoring |
| Subdivision prop profile workflow | video 2 | PARTIAL | Blender authoring exists headless; hand sub-D modeling not in inventory | watchlist as technique reference for prop modeling |
| Poly Haven HDRI / brushed chrome | video 2 | NEED | art-judge and comparison tools; no HDRI look-dev | skip: isometric sprite look, not product render |

### Solarempire

| Tool/stage | Found in | Status | Repo evidence | Recommendation |
|---|---|---|---|---|
| MeshWorks coplanar booleans + BoolWorks | video 1 | NEED | asset pipeline is Meshy GLB audit/prepare/segment/retopo/rig/uv/bake/lods; Blender stages exist but no boolean add-on | watchlist: closest fit of the four repos (Blender stages, hard-surface ships); evaluate only if hand-modeled parts join the Meshy flow |
| 90-degree connection-point rule | video 1 | PARTIAL | audit stage and optimization reports exist; no tangent metric named | backlog idea: connection-point scoring in the audit stage for boolean-heavy parts |
| Real-world-scale reference rig | video 2 | PARTIAL | concept PNG is visual authority, per-class export profiles; measured real scale not named | watchlist: ship scale discipline by class could borrow the measured-primitive rig |
| Subdivision prop profile workflow | video 2 | PARTIAL | Blender retopo/rig/uv/bake stages; hand sub-D profile modeling not named | watchlist as technique reference |
| Poly Haven HDRI / brushed chrome | video 2 | NEED | texture and compare stages; no HDRI product look-dev named | skip for now |

## Watchlist trending

- Actionable table (`bin/trend_watchlist.py --date 2026-12-30` with all
  extracted tool names): "No extracted tools reappeared on the watchlist
  this run." Verified genuine: none of today's tools token-match an
  actionable row in a way that is a real reappearance, so no seen-again
  tag was kept or needed deleting.
- Watch-index files (manual grep of every
  `tooling-watchlist-watch-index-*.md`): one genuine reappearance.
  MeshWorks coplanar boolean (Blender Bros), first seen 2026-12-24 in W9,
  seen again 2026-12-30 in a second video with new sub-tools (BoolWorks,
  BoolSnap, Guide Snap, dynamic 90-degree connection points). Annotated
  in W9 and in the D9 detail entry. Source: watch-index W9, manual.
- Near-match checked and rejected as trending: Poly Haven appears in W6
  as "Poly Haven base textures in scripted..." (2026-11-20), a different
  workflow (base textures) from today's climbing gym HDRI for metal
  reflections. Not annotated as a reappearance.
- No matches for BoolWorks, BoolSnap, Guide Snap, Hard Ops, Boxcutter,
  brushed metal, product animation, or soda can in any watch-index file:
  BoolWorks/BoolSnap/Guide Snap are new sub-features of the existing
  MeshWorks row, recorded in its detail entry rather than as duplicate
  rows.

## New watchlist additions

One new WATCH row, appended to watch-index W9 with its detail entry in
D9; counts updated in `tooling-watchlist.md` (505 rows total, 473 WATCH,
W9/D9 at 12):

- 2026-12-30, Soda-can real-world-scale sub-D prop modeling (Ryan King
  Part 1): 12.3 by 6.6 cm measured reference rig, 20-vertex cylinder,
  mirror-then-apply, loop-cut/bevel sharpening at render distance,
  centimeter-scale clip/merge retuning, Poly Haven climbing gym HDRI 1K,
  brushed chrome material. Parts 2 to 5 pending.

MeshWorks row annotated seen again 2026-12-30 (not a new row).

## Gap recommendations

1. **Connection-point tangent metric for mesh QA (Aegis, Solarempire).**
   The 90-degree rule is product-independent and measurable: score
   boolean connection tangents in the existing QA/audit stages and flag
   harsh tangents before bevel or bake. Replaces eyeball wireframe
   inspection. Next step: prototype the metric on one boolean-heavy test
   mesh; no purchase involved.
2. **Manifold-inclusive boolean regression scene before any MeshWorks
   decision.** The creator now claims Manifold fails on unions and
   insets; that is testable. Extend the existing skill's solver matrix
   (Float, Exact, Manifold, MeshWorks if installed) with union and inset
   coplanar cases from this video. Next step: build the scene in stock
   Blender and run the native solvers first; buy nothing until native
   results are recorded.
3. **Measured-scale intake spec (Aegis intake, Solarempire classes).**
   Borrow the measured-primitive rig as a spec habit: every asset type
   states real-world dimensions up front, the way the can is locked at
   12.3 by 6.6 cm before modeling. Next step: add a dimensions field to
   one intake spec template and check generated assets against it.
4. **Render-distance detail budget as a written rule (Desktop City,
   Solarempire).** Both videos converge on judging detail at final view
   distance. Next step: state the rule in asset standards with the
   distance per asset class, so loop-cut/bevel-equivalent effort in
   procedural props has a stop condition.

## Explicit non-goals

- Buying MeshWorks now: no repo staffs a human boolean-modeling seat
  today, mechanism still undisclosed, demos still box-only. Watchlist
  stands.
- Hard Ops / Boxcutter: named only as incumbents in comments, no
  workflow shown. Skipped.
- 3D Secrets gamepad course and project-file purchases: training and
  distribution, already watchlisted; no parameters extractable.
- Soda-can label, droplets, and animation stages: not published yet;
  revisit when parts 2 to 5 land, do not pre-extract from the plan.
- Ryan King channel recommendations: already audited twice; no third
  pass.

## skill_library artifacts

- Expanded existing skill `skills/procgen-worlds/meshworks-coplanar-boolean/`
  with this video's evidence (BoolWorks, 90-degree rule, BoolSnap, Guide
  Snap, X X repair, Manifold answer, naming resolution, comment gems).
  Same tool, same workflow: expand, do not duplicate.
- New skill `skills/procgen-worlds/blender-soda-can-product-modeling/`
  for the part 1 workflow, with parts 2 to 5 marked pending.
- This report published to `docs/scout-reports/have-vs-need-2026-12-30.md`
  with the index updated; watchlist rows synced to the repo mirror;
  `skills/README.md` row added and root README counts updated (378
  skills, procgen-worlds 69).
