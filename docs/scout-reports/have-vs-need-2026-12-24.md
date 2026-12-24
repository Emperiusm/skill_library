# Video tooling scout: have-vs-need, 2026-12-24

Run: daily video-tooling-scout, scheduled 08:18 EST, 2026-12-24. Depth-escalation
mode: `pre-approved`, max 2 media downloads per run (Ehsan 2026-09-27).
Window: last 2 days of posts. No live browser anywhere in this loop.
Report location note: this run's report lives in the goal workspace
(`hidden_files/scout-2026-12-24/`); the public copy is published to
skill_library `docs/scout-reports/`, per the skill's step 8. First scout
report since 2026-12-12; the 2-day window does not cover 2026-12-13 to
2026-12-21.

## Gap alerts

**None this run.** No extracted tool matches a P1/P2 row in
`references/p1-gaps.md` by keyword or by meaning. Adjacent items, stated
so they are not mistaken for gap fills:

- MeshWorks (audit 1) is a coplanar-boolean cleanup tool. It is not the
  Aegis P1 mesh-refinement stage (no flatten, sharpen, deviation report,
  or UV preservation is shown) and not the 2d3d P1 production-conversion
  stage (no retopo, UV, rig, LOD, or compression). Closest repo fit is
  Desktop City procedural buildings, which is a have-vs-need question,
  not a P1 gap.
- The stylized head sculpt series (audit 2) contains no retopo, UV,
  rigging, skinning, or texturing in its released parts. It does not fill
  the Aegis P1 rigging/retarget gap or the 2d3d production-conversion gap.
- The AI tri-view clay reference sheet (audit 2) is adjacent to the Aegis
  P1 AI-vendor acceptance spec as a possible input standard. It is not
  the spec itself.

## Videos scanned

- Reddit (`bin/scan_videos.py 2`): 0 video posts kept from 23 configured
  subreddits, and this zero is a source failure, not a finding. Direct
  re-checks during the run: Arctic Shift returned HTTP 500 for blender,
  godot, and gamedev; the PullPush fallback returned an empty result set
  for blender and HTTP 429 for godot. Reddit coverage this run is a gap.
- YouTube (`bin/scan_youtube.py 2`, 11 channels): first scan failed on
  every channel with SSL CERTIFICATE_VERIFY_FAILED (the Hatch egress CA
  had rotated again). Per the skill, the current CA from
  `/usr/local/share/ca-certificates/hatch-egress-ca.crt` was appended to
  the certifi bundle of the venv yt-dlp actually uses
  (`~/workspace/skills/video-summarizer/.venv`), and the scan was run once
  more. The re-scan recovered: 4 videos, 0 warnings. The YouTube source
  is NOT down this run.
- Total scanned: 4 videos (0 Reddit + 4 YouTube). Deeply analyzed: all 4,
  as 2 audits (the three Ryan King parts are one series, audited combined).
  Full captions were available for every video, so no media download was
  needed and none was attempted.

## Deeply analyzed videos

### 1. "We (Somehow) Created The 'Perfect' Boolean in Blender" (Josh - Blender Bros)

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

### 2. "Sculpting a Stylized Female Head in Blender", Parts 1 to 3 (Ryan King Art)

**Source:** Part 1, https://www.youtube.com/watch?v=CJphnCATUfU (2319s, uploaded 2026-12-22). Part 2, https://www.youtube.com/watch?v=pM_m86sgkxc (1940s, 2026-12-23). Part 3, https://www.youtube.com/watch?v=yGkSxADMjIQ (1938s, 2026-12-24). Full caption transcripts read firsthand for all three parts. Comments mined (12, 3, and 2 comments respectively): no technique gems, only unanswered questions about texturing and hair-curve parts.

**Series scope as stated in Part 1:** a multi-part series covering sculpting the head, sculpting the hair, sculpting the shirt, eyebrows and eyelashes, a pose, then lighting, materials, and rendering. It is explicitly not for beginners. Ryan points beginners to his sculpting-for-beginners tutorial and his generic female head series first, on the principle that generic proportions should be learned before unique or stylized characters. Project files are sold on Gumroad and Patreon. The series is planned as 5 parts; Parts 4 and 5 are not out yet, and Part 3 ends by announcing that the next part covers sculpting the hair.

## Tools used (exact, as named in captions)

- Blender 5.3 (named explicitly; the Quad Sphere primitive he uses is called out as a 5.3 feature, with a regular sphere as the fallback for older versions).
- Wacom drawing tablet, described only as a basic Wacom Pad tablet (no model named).
- An unnamed AI image model, used only to generate the reference sheet (see Phase 0).
- Blender Sculpt Mode brushes named on camera: Grab, Mask, Clay Strips, Draw, Crease, Crease Sharp (Part 2 opening), Crease Polish (named once in Part 2 while pinching the eyelid), Inflate, Smooth (mostly via holding Shift), and pinch actions performed by holding Ctrl with the Crease brush. Captions occasionally say "pinch" without naming a brush switch, so pinch is recorded here as an action, not confirmed as a separate brush.
- Annotate tool (red annotation color) for marking reference shapes and checking proportions on the model.
- Voxel Remesh (R to set voxel size visually, Ctrl+R to execute), used as a resolution ladder throughout.
- Modifiers: Mirror, Shrinkwrap, Solidify, Subdivision Surface (added with Ctrl+2).
- Separate modeled objects: eyeball (Quad Sphere), eyebrows (plane), eyelashes (duplicated brow object), shirt (cube).
- Image Editor in a split window holding the reference sheet; a second split for simultaneous front and three-quarter views in Part 2.
- Mentioned but not used in the workflow: DaVinci School for Sculptors by Isac Sculpt (Part 2 sponsor-style segment, affiliate link; Ryan credits it with improving his sculpting over a few months), his head sculpting course, Gumroad and Patreon project files.

## Core method

Block a stylized female bust from a Quad Sphere at deliberately low voxel resolution, climb a remesh ladder only as fast as the forms are proven from front, side, top, and three-quarter views, keep every form soft and smooth because the target is a stylized female character, build eyes, brows, lashes, and shirt as separate objects so each can be shaped against the head, then break symmetry last (neck pose first, facial expression after the final remesh) so symmetry does the heavy lifting for as long as possible.

## Phased workflow

### Phase 0: Reference sheet (Part 1)

- **Do:** Gather several stylized female head reference images he liked, feed them to an AI model, and have it generate a front view, side view, and three-quarter view in a matcap clay render style. The reference image is offered as a free download and in the project files. He is explicit that he is anti-AI art and frames this as an acceptable use because the artwork itself is still hand sculpted; the AI only produces the reference.
- **Check:** The reference must be clear front, side, and three-quarter views, ideally a matcap clay render rather than a photo or render with camera angle, lighting, and materials baked in.
- **Why:** Clear multi-angle clay references make proportions readable from every sculpting angle. He also suggests an optional variant: ask the AI for the same image without hair, sculpt against the bald version, and switch back to the hair version when sculpting hair, if the hair in the reference is distracting. He does not do this himself in the series.

### Phase 1: Scene setup (Part 1)

- **Do:** Delete everything in a new scene. Add a Quad Sphere (Blender 5.3) with segments turned up to 12. Jump to the Sculpting workspace. Press N for the side panel and set the View tab value to 100 (focal length; he later sets focal length 100 in Layout view too so the two views match). Turn on X symmetry. Use the first, generic matcap. Split the window, set the new area to the Image Editor, drag in the reference image, shrink it, and park it beside the viewport. Save the project.
- **Check:** Symmetry on, matcap neutral, reference visible at all times, focal length consistent between Sculpt and Layout.
- **Why:** Matched focal length and a clay matcap keep the sculpt visually comparable to the clay reference; the docked reference removes the need to alt-tab while judging proportions.

### Phase 2: Primary blockout, skull, jaw, neck, bust (Part 1)

- **Do:** With a large Grab brush, pull the jaw down, push in the flat sides of the sphere, then work the side view: bring the jaw out, flatten the head slightly, pull out the back of the skull. In top view, shape the head like an upside-down egg. Mask the bottom of the sphere with the Mask brush (M), invert the mask (Ctrl+I), and pull the neck and bust mass out with Grab (G) from the side view. Clear the mask (Alt+M), remesh (R, then Ctrl+R) while staying low poly, and bulk with Clay Strips plus smoothing.
- **Check:** Jaw sits about halfway into the depth of the head in side view; neck height neither too low nor too high; female neck noticeably thinner than a male neck; shoulders and trapezius pulled out but kept small so she does not look buff; the bust bottom slants like a statue bust; Adam's apple essentially invisible on a stylized female character. He annotates a triangle shape of skin at the front of the neck and fills it in with Clay Strips.
- **Why:** "Keeping it really low poly at this stage, because we want to block in all the basic shapes first before we add the details." Big forms are cheap to move at low resolution and expensive to fix later.

### Phase 3: Face plane carve and stylization read (Part 1)

- **Do:** In front view, hold Ctrl with Clay Strips to push in the eye region at about the center of the head, maybe slightly above center (hair will sit higher). Carve around the brow and cheek area in three-quarter view so nose and mouth masses emerge. Remesh, still low poly, and smooth.
- **Check:** Read the reference for what is actually stylized versus realistic: eyes much bigger than realistic proportions, nose only mildly stylized, lips bigger. In side view the forehead profile runs fairly straight, dips in slightly, then the nose pops out with a small bump that gives the cute, Disney-like stylized female nose; the mouth comes out a little; the eyes sit back.
- **Why:** Stylization is a set of deliberate departures from generic proportions. Naming which features are exaggerated (eyes, lips, cheekbones) and which are near-realistic (nose) prevents uniform cartooning.

### Phase 4: Cheekbones, jaw softness, neck taper (Part 1)

- **Do:** Add the cheekbones with a larger Draw brush; use Grab to pull the side of the nose and push areas back in. Round the jaw rather than sharpening it. Fill and smooth the back of the neck with Clay Strips for subtle neck muscles.
- **Check:** In three-quarter view, the cheekbone is the farthest point out on the face, farther than the brow area; the profile sequence goes out at the brow, back for the eyes, out for the cheekbone, then fairly straight down. The neck tapers in and stays thin compared with where a male neck would reach. The jaw is a little sharp but mostly rounded, since female jaws read rounder.
- **Why:** Big cheekbones are a primary stylization and femininity cue in this design; checking the farthest-out landmark in three-quarter view is how he verifies the read.

### Phase 5: Ears before high poly (Part 1, refined in Parts 2 and 3)

- **Do:** Raise the remesh value slightly first, because ears need a bit more topology. Mask the ear silhouette with a small Mask brush, following the ear's slight slant (nearly vertical), invert the mask, and pull the ear out with a large Grab brush from the front. Clear the mask, remesh, and shape. Crease the inner ear lightly; the topology is too low for real detail, so he stops early and returns at each resolution step: sharpen the ear edge with Crease, smooth the sides, carve the nine shape and the smoothed-out Y shape of the inner ear, push in the ear canal and the second, shallower hollow, and shape the tragus flap, which he calls the built-in ear plugs as a memory aid instead of learning medical anatomy names.
- **Check:** Ear top and bottom sit around eye level and a little above the nose. The ear is small, which he says reads cuter and more feminine, and it does not stick far out from the head. The stylized ear keeps most real features but heavily smoothed.
- **Why:** Ears are added before going high poly because pulling them out of the head mass is a blockout operation; detail is layered in only as resolution allows. He turns on Front Faces Only for Clay Strips during ear work so strokes cannot punch through and damage the far side of thin geometry.

### Phase 6: Nose and eye-socket masses (Part 1)

- **Do:** Push the eye region back in for depth, which also defines the nose. Round the nose wings with Clay Strips, crease the side of the nose, then gently smooth the crease back out. Round the eyeball masses with Clay Strips so there is a form to lay eyelids over, and add the brow-to-eyelid step: brow, a crease, then the eyelid.
- **Check:** The nose ridge is smooth and not too sharp, which he repeats as a femininity cue. Face forms stay soft with no wrinkle-like creases, because wrinkles age the character and fight the stylized look.
- **Why:** Crease-then-smooth is his standard move: the crease establishes where a form boundary is, the smoothing keeps it stylized rather than realistic.

### Phase 7: Mouth and lips (Part 1, refined in Part 3)

- **Do:** Crease the mouth line, then with Grab pull the top lip up and the bottom lip down to form the M shape of the upper lip. Pull the lips out in side view, keeping the top lip farther out than the bottom lip. Pinch the mouth corners, push in the chin area, add clay to the chin, and push in the small dimple above the lip (the philtrum, which he does not name). Inflate the lips with the Inflate brush to make them plump, smooth, and re-crease the mouth line. Add the puffy lower-lip forms with Inflate and a subtle center crease. She smiles slightly, so the mouth corners come up a little.
- **Check:** Lip ends are very sharp in the reference, sharper than a real person, and the mouth overall is bigger than generic proportions. The mouth wraps round the face, verified from top and bottom views, not just front. In side view the profile is an S curve, and the landmarks step progressively backward: nose, then top lip, then bottom lip, then chin. The back of the mouth sits almost as high as the eye, and the eye-to-nose distance is checked against the reference.
- **Why:** Lips are one of the exaggerated features, so they get extra volume (Inflate) and extra sharpness (Crease) relative to everything else, which stays soft.

### Phase 8: Nostrils and resolution ladder discipline (Part 1 into Part 2)

- **Do:** Only after another remesh increase, draw oval nostril shapes pointed toward the center ball of the nose with the Draw brush, push them back, remesh again, and sharpen the nose wing edges with Crease. Throughout Parts 1 and 2 he repeats the same loop: increase remesh a little, smooth everything, re-crease the forms that the remesh softened, increment the save with Ctrl+Alt+S.
- **Check:** Nostrils thinner and the nose narrower than realistic for the stylized look; he calls the Part 1 state medium detail. He zooms out frequently and rotates angles constantly, and takes breaks or returns the next day for fresh eyes.
- **Why:** "Once you go higher poly, it will be harder to fix things," and detail added before the big shapes are smooth just makes shaping harder. Incremental saves (Ctrl+Alt+S) give versioned backups at every stage, a habit he applies to all his projects.

### Phase 9: Eye sculpting and the separate eyeball (Part 2)

- **Do:** Raise the remesh value again. With the Crease Sharp brush, hold Ctrl to pop out the eye shape: the eye slants, with the center-bottom point low and the top point offset, the top edge rounding up then running straighter, the bottom edge dropping then running fairly straight. Adjust placement with a small Grab brush against nose, chin, and jaw. Push the socket way back in with Ctrl+Clay Strips, smooth the interior (it will be hidden), and remesh to even the topology. Bulk up the skin and fat fold above the eye and the brow with Clay Strips (Inflate also works), then cut a strong crease separating that fold from the actual eyelid. Make the bottom eyelid very tiny: cut it in, smooth it, keep it small and sharp in side view. Re-enable Front Faces Only on Clay Strips, noting the setting was lost because he closed Blender between filming Part 1 and Part 2.
- **Check:** The eyes are big and long, far beyond realistic size. The eye form is round from top and bottom views because it must wrap an eyeball. Placement is judged zoomed out and against the ear: he moves the eyes up and in after a zoomed-out check, and compares eye height to ear height with the Annotate tool. In side view the top eyelid sits farther forward and the bottom eyelid farther back. The three-quarter silhouette of the eye is a teardrop: sharp at one end, rounding over.
- **Why:** He calls eyes probably the hardest part of the face to sculpt. The separate eyeball is added specifically as a form guide: "the eye object will be very round, so that will be very helpful for getting the shape down."

### Phase 10: Eyeball object, iris, pupil, gaze (Part 2)

- **Do:** In Object Mode, Shift+A and add a Quad Sphere (chosen over a UV sphere for more even geometry) with segments turned up to about 100. Scale it down, place it in the socket, and add a Mirror modifier mirrored from the head object. Position the eyeball slightly high so only the bottom half shows and the top eyelid comes forward over it. Return to sculpting the head and wrap the eyelids around the sphere, checking top and bottom views and making sure eyelids do not clip through the eye. Then sculpt the eye itself (Alt+Q to jump between objects): with the round Draw brush and Ctrl, push in the iris disc, smooth and round it with Grab, crease its edge, then sculpt the pupil inside it with Clay Strips. He names the parts plainly: sclera is the white, iris the colored part, pupil the black part. Relax the expression by bringing the top eyelid down over the eye. Rotate the mirrored eye object on the Z axis (R) and drag it slightly outward so the gaze focuses forward instead of looking cross-eyed or wall-eyed.
- **Check:** The top of the eye is covered by the lid and the bottom mostly visible, which he notes is the common real arrangement. Iris and pupil are large, matching the stylized reference. After relaxing the lid she no longer looks wide-eyed or surprised. Gaze direction is checked in three-quarter view.
- **Why:** Sculpting iris and pupil into the sphere, rather than texturing, "will really add life to the character and can help us to notice errors" while there is still time to fix proportions. The smallest gaze change strongly affects how she looks.

### Phase 11: Modeled eyebrows (Part 2)

- **Do:** Shift+C to center the 3D cursor, add a plane, rotate and scale it onto the brow in Edit Mode, extrude (E) to shape it, and add a loop cut (Ctrl+R). Modifier stack in order: Mirror, Shrinkwrap targeted at the head, Solidify for thickness (thickness and offset adjusted so the brow sits partly sunk into the head), then Subdivision Surface via Ctrl+2. Enable the On Cage display toggle on Shrinkwrap, Solidify, and Subdivision so the edit cage shows the evaluated shape while modeling. Add a loop cut to sharpen the brow edge and one in the middle. Shade smooth. In Layout view, set focal length 100 and the same matcap so it matches Sculpt Mode. He moves the object origin out from the forehead in Layout because the origin is hidden by overlays in Sculpt Mode.
- **Check:** Brows carry expression; the reference brows are sharp, but rounding them reads softer. Thinner brows read more feminine, thick and bushy reads more masculine. He thins them further by dragging the Solidify offset so more of the brow sinks into the head, making them subtler.
- **Why:** Modeling brows as shrinkwrapped planes gives clean, controllable stylized shapes that would be slow to sculpt, and the modifier stack keeps them editable. He notes they could be sculpted later if wanted.

### Phase 12: Modeled eyelashes (Part 2)

- **Do:** Duplicate the brow object, delete its Shrinkwrap modifier, and remodel it into the eyelash: rotate, scale down, turn Solidify thickness way down so it is thin, extrude the big stylized lash piece, scale it on Z, add loop cuts, and point the end. He puts the drawing tablet aside for this part because modeling is easier with a mouse. He splits the window into front and three-quarter views to judge it. When the mirror looks off because the object was moved in Object Mode, he fixes it by setting the Mirror modifier's mirror object to the head, so it mirrors from the head center rather than the object's own origin.
- **Check:** The lash is one big stylized piece, not individual hairs; he explicitly skips the tiny lash details in the reference. It should not clip through the eye (he defers that fix).
- **Why:** Same rationale as the brows: a modeled plane with Solidify and Subdivision reads as a clean stylized lash mass and stays editable. He flags that the head topology will need to rise to match the smoothness of these modeled pieces.

### Phase 13: Shirt from a cube (Part 3)

- **Do:** Shift+C, Shift+A, add a cube. In Edit Mode and wireframe, rotate and position it, add two loop cuts in the middle, box-select and pull the middle in, then in front view select the bottom and scale it with proportional editing (O) while scrolling the mouse wheel to set the falloff. Apply rotation and scale (Ctrl+A), enter Sculpt Mode, remesh (R, Ctrl+R), turn on symmetry and symmetrize, then sculpt: Grab to round it around the shoulders and form the V-neck, Clay Strips to fill it in so it has thickness like a bust rather than a shell, flatten the sides and bottom, and crease the collar edge in and out to form a lip. As resolution rises through repeated remeshes, cut the collar line all the way around with a smaller Crease brush at higher strength, add a layer of clay along the collar, then re-sharpen with Crease at lower strength, smoothing beside the crease rather than on it.
- **Check:** Shoulders come down so she does not look like she is shrugging; the collar wraps close to the neck with a small raised collar; the back is only smoothed, since it will barely be seen; the front view matters most because that is the main render angle. He skips the small seam-like details in the reference. Local view (forward slash) is used to lower the head's shoulders when the shirt hides them, then Alt+Q jumps back to the shirt.
- **Why:** Modeling the basic shirt shape first, then sculpting it, is faster than sculpting from a sphere, and working low poly keeps the big shapes movable. The repeated crease, smooth beside it, remesh, re-crease loop is the same ladder discipline as the head.

### Phase 14: Neck pose with mask-border pivot (Part 3)

- **Do:** Pose before going super high poly on the head. Mask the top of the head with the Mask brush (F to enlarge the brush), then hold Shift and smooth the mask edge hard so there is a blended transition between head and neck. Turn on gizmos, open the side panel (T), choose the Rotate tool, and turn off X symmetry. Because rotation initially pivots from the top of the head, he goes to Sculpt, Set Pivot, Pivot to Mask Border, which drops the pivot to the neck. Rotate the neck on the Z axis a small amount to her right, with a slight cock of the head, while the head itself stays straight and symmetric. Increment the save (Ctrl+Alt+S). Then rotate and move the shirt object in top view to fit the new neck angle, and push in any shirt areas that clip.
- **Check:** She appears to look to the side, but front, side, and top views (1, 3, 7 keys) confirm the head is still symmetric, so brows and eyes are undisturbed. Symmetry is broken only in the neck and shirt.
- **Why:** A straight-on symmetrical bust is boring; breaking symmetry in the neck gives pose and expression while preserving facial symmetry for further sculpting. Posing at lower poly avoids glitches and makes the neck muscles easier to repair afterward. He is explicit that this would be much harder and glitchier at high poly.

### Phase 15: Neck repair and final high-poly pass (Part 3)

- **Do:** Clear the mask (Alt+M), smooth the pose glitches with Shift, and re-state the neck muscles with Clay Strips: the muscle on the turning side more visible, the opposite one stretched into thin lines, both kept subtle so she does not look like a bodybuilder. Increment the save, then remesh the head to its highest resolution. Captioned values: he first remeshes at about 0.004, then types a specific value of 0.0035 (the caption renders the prior value ambiguously, so only the 0.0035 target is recorded here), turns symmetry back on for the face, and gently smooths the remesh artifacts off the surface. He makes a low-strength, large Smooth brush and works in circles like a polishing brush so even hard pressure only smooths surface vertices without destroying detail, avoiding the creases themselves. Then a full re-crease pass at the new resolution: lips re-inflated and re-creased, mouth corners cut in, philtrum dimple creased, nostril edges creased, eyelids cut in and smoothed beside the crease, tear duct added with Clay Strips inside the eye, ear re-checked. He then remeshes once more: 0.003 produced no visible change so he undid it (Ctrl+Z) and used 0.002 as the final, highest remesh, noting the dense geometry will also serve the later vertex painting. One last pinch and smooth pass over eyes, nostrils, mouth, and ear.
- **Check:** Skin and large forms (cheeks, jaw, neck) completely smooth with no remesh artifacts, because stylized female skin must read smooth. Creases sharp but not smoothed away. Eyelid runs right up to the eyelash piece and ends cleanly.
- **Why:** Every remesh softens and slightly glitches the surface even at high detail, so each resolution step is followed by a polish and re-crease pass. The final density is chosen for render sharpness at the intended viewing distance plus vertex paint resolution, not for further form changes.

### Phase 16: Break facial symmetry for expression (Part 3)

- **Do:** Turn symmetry off and increment the save first, since the file is large. With a larger Grab brush, nudge one side of the mouth up and the other down, shift the nose slightly, raise one eyelid and lower the other. Apply the Mirror modifier on the eyelash object, box-select one side in wireframe (turning proportional editing off when it drags the other side), and lift that lash to match the more open eye. Apply the Mirror on the eyebrows and rotate one brow up and the other down. Shade all objects smooth. Fix an eye clipping through the lid by bringing the sculpt forward slightly with Grab, symmetry still off.
- **Check:** The asymmetry is subtle, almost unnoticeable feature by feature, but the expression reads immediately, especially through the brows.
- **Why:** "These subtle things will make it feel less like a sculpt and more like a real character." Symmetry is broken only at the very end, after it has done all the work it can.

## Exact parameters, values, and shortcuts supported by captions

- Blender 5.3; head Quad Sphere segments 12; eyeball Quad Sphere segments about 100.
- View focal length 100 in both Sculpt and Layout; X symmetry on for all symmetric work; first generic matcap.
- Final head remesh voxel sizes: about 0.004, then 0.0035, then 0.002 as the last and highest (0.003 tried, no visible change, undone). Earlier remesh values are never spoken; he only says to increase a little each time, so no earlier numbers are recorded here.
- Shirt cube: two loop cuts in the middle; proportional editing (O) with scroll-wheel falloff.
- Brow and lash modifier stack: Mirror, Shrinkwrap (brows only, target is the head), Solidify (thickness and offset tuned by eye, no numbers spoken), Subdivision Surface at Ctrl+2, On Cage toggles on for editing. Mirror object set to the head when origins drift.
- Shortcuts named: N side panel, T side panel, M Mask brush, G Grab brush, F brush size, Ctrl+I invert mask, Alt+M clear mask, R remesh size, Ctrl+R remesh (also Ctrl+R loop cut in Edit Mode), Ctrl+S save, Ctrl+Alt+S incremental save, Shift+A add, Shift+C center 3D cursor, Ctrl+A apply rotation and scale, Alt+Q jump to hovered object, O proportional editing, E extrude, R rotate (Z axis for gaze and neck), 1, 3, 7 for front, side, top views, forward slash local view, period to zoom to last sculpted point, Ctrl+Z undo.
- Brush modifiers: Ctrl inverts Clay Strips to push in, Ctrl with Crease pinches or pops a form out, Ctrl with Inflate deflates (used to thin the ear), Shift is the Smooth brush.
- Proportions stated: eyes at about head center height, slightly above; jaw about halfway into head depth; ear spanning roughly eye level to a little above the nose; profile landmarks receding in order nose, top lip, bottom lip, chin; cheekbone the farthest-out point in three-quarter view.
- No brush sizes, strengths (beyond "turn up a bit" and "really small" for the polishing Smooth brush), costs, or render settings are spoken in Parts 1 to 3. Inference, labeled: the 100 focal length is a long-lens choice to flatten perspective against the reference; he does not state that reasoning.

## Quoted principles

- "Keeping it really low poly at this stage, because we want to block in all the basic shapes first before we add the details."
- "It's good to always be changing your angles. You don't want to sculpt anything for too long in one angle because we're working with 3D shapes."
- "It's a good idea to zoom out farther away every now and then and kind of take a look at it from farther away."
- "I want to use as little topology as I need... because the higher poly it is, the harder it's going to be to move everything around."
- "If there's wrinkles, she'll look older and she just won't look as stylized."
- "The third quarter view is extremely helpful."
- "I think the eyes are probably the hardest part of the face to sculpt."
- On anatomy names: "just easy ways to remember the anatomy rather than learning all the medical terms... you're just wasting time."
- On the AI reference: "I am very anti-AI art... I do think this is an appropriate way to use AI because we're just using it to generate the reference image, but we're still hand sculpting the artwork."
- On final asymmetry: "These subtle things will make it feel less like a sculpt and more like a real character."

## Distilled human method

Ryan's method is ladder discipline plus softness discipline. Resolution is a budget he spends reluctantly: every form must be proven at the current voxel size, from front, side, top, bottom, and three-quarter views, zoomed out as well as in, before the next remesh. Creases are placed to locate boundaries and then immediately softened, because the whole character read depends on smooth, unwrinkled, feminine forms with a few deliberately sharp or exaggerated accents (lip ends, brow shape, cheekbones, huge eyes). Anything that benefits from clean edges or independent movement (eyeballs, brows, lashes, shirt) becomes a separate object, and the eyeball doubles as a sculpting guide and an error detector. Symmetry is treated as a tool with an expiration date: it stays on through blockout, features, and even the neck pose, and is only switched off in the final minutes for expression. Versioned incremental saves at every risky step (pose, symmetry break, final remesh) make each irreversible move recoverable. He also manages his own perception as part of the pipeline: constant angle changes, zoom-outs, breaks, and next-day fresh eyes are scheduled checks, not habits of convenience.

## Depth status

PARTIAL for the series, FULL for the released parts. All three released parts have complete caption transcripts read firsthand, and the sculpting workflow through the finished face, shirt, pose, and expression is covered at full depth above. The series is incomplete, though: Parts 4 and 5 are unreleased, Part 3 ends by announcing hair sculpting next, and the promised lighting, materials, and rendering have not appeared. The final remesh density is justified partly by upcoming vertex painting, which is also not yet shown. So the head-sculpt pipeline is auditable end to end, but the full promised character pipeline is not. Parameter gaps that captions cannot close: early remesh voxel values, brush sizes and strengths, and Solidify thickness numbers are adjusted on screen without being spoken.

## Extracted tool and technique names (for watchlist trending)

- Blender 5.3 Quad Sphere primitive
- AI-generated tri-view matcap clay reference sheet (front, side, three-quarter), plus optional bald variant
- Voxel remesh resolution ladder (R, Ctrl+R)
- Grab, Mask, Clay Strips, Draw, Crease, Crease Sharp, Crease Polish, Inflate, Smooth brushes; Ctrl-invert brush behavior; Shift-smooth
- Front Faces Only brush setting
- Mask, invert mask, clear mask workflow (M, Ctrl+I, Alt+M)
- Annotate tool for proportion checks
- Separate sculpted eyeball object with sculpted iris and pupil
- Mirror modifier with mirror object set to the head
- Shrinkwrap plus Solidify plus Subdivision modeled eyebrows
- Solidify plus Subdivision modeled eyelash piece (duplicated brow object)
- On Cage modifier display for edit-mode feedback
- Cube base mesh with loop cuts and proportional editing for clothing blockout, then sculpt
- Mask-border pivot neck posing (Sculpt, Set Pivot, Pivot to Mask Border) with smoothed mask blend
- Low-strength large Smooth brush as a polishing brush
- Incremental save versioning (Ctrl+Alt+S)
- Alt+Q object switching in Sculpt Mode
- Focal length 100 matched across Sculpt and Layout, generic matcap
- Symmetry-break expression pass (apply Mirror, per-side brow and lash adjustment)
- DaVinci School for Sculptors by Isac Sculpt (mentioned learning resource, affiliate)

## Genuinely new versus generic Blender sculpting

Genuinely new or distinctive relative to generic sculpting practice: the Blender 5.3 Quad Sphere as the sculpting base (and as the eyeball, for even geometry); the AI-generated front, side, three-quarter matcap clay reference sheet with the optional bald variant, which is a reference-prep technique rather than a sculpting one; the mask-border pivot neck pose that breaks bust symmetry while keeping the face symmetric; and the shrinkwrap, solidify, subdivision plane construction for brows and lashes with On Cage editing, which is a modeling solution inside a sculpting workflow. The separate sculpted eyeball as form guide, gaze control, and error detector is a known character-sculpting practice but is applied here with unusual completeness (sculpted iris and pupil before any texturing). Everything else is standard, well-executed Blender sculpting: the voxel remesh ladder, Clay Strips and Crease form building, Ctrl-invert and Shift-smooth brush grammar, Front Faces Only, incremental saves, and the symmetry-until-the-end rule. No new brushes, add-ons, or external tools appear; the value is in sequencing and proportion judgment, not tooling novelty.

## Relevance to game pipelines

This is a high-poly character sculpt stage only, for a presentation bust. It does not cover retopology, UV unwrapping, baking, rigging, skinning, blendshapes, PBR texturing, or hair (neither curves nor cards); hair is announced for Part 4, materials and rendering for later, and the only texturing hint is that final voxel density (0.002) is partly chosen to support vertex painting. Commenters asking about texturing and hair curves got no answers, which matches the gap: those stages simply are not in the released material. Adjacency notes for a game pipeline: the separate-object segmentation (eyeball, brows, lashes, shirt) maps reasonably onto game character part separation, and the modeled brow and lash pieces are closer to game-ready geometry than the sculpt. Against that, the workflow is actively anti-pipeline in places a game asset would care about: voxel remesh topology is not deformation topology, the pose and expression are baked into the sculpt, mirrors are applied and symmetry destroyed at the end, and there is no neutral-pose, retopo-ready checkpoint preserved on camera beyond the incremental saves. Verdict: useful as a stylized head sculpting reference and for the reference-sheet and mask-pivot techniques; it does not fill retopo, UV, rig, texture, or hair gaps, and nothing in Parts 1 to 3 should be mistaken for a game-ready character workflow.

## Watchlist trending
- Blender voxel-remesh merged-geometry repair (first seen 2026-10-26, status WATCH; seen again 2026-12-24)
- Nomad Sculpt live link to Blender/PC apps (first seen 2026-10-12, status WATCH; seen again 2026-12-24)

Note on the trending snippet: the voxel-remesh match is genuine (audit 2's
remesh ladder reappears against the 2026-10-26 merged-geometry repair
entry, and its seen-again tag was kept). The Nomad Sculpt match is a
token-overlap false positive from the phrase "Blender sculpt stylized
head"; verified against the audit, no Nomad Sculpt or live link appears,
and its seen-again tag was removed from the watchlist index per the
watchlist's own pruning rule.

## Per-repo have-vs-need

### Aegis (primary)

| Tool/stage | Found in | Status | Repo evidence | Recommendation |
|---|---|---|---|---|
| MeshWorks coplanar boolean | Audit 1 | NEED | trellis-pipe has weld, QA, LODs, xatlas UV, OptiX bake (aegis inventory); no hard-surface boolean cleanup stage, and generated meshes are not boolean-cut flush | Watchlist. Only relevant if a hard-surface authoring step enters the foundry; verify mechanism and product identity before any $47 purchase |
| Blender 5.3 Quad Sphere base | Audit 2 | NEED | No character sculpt stage in trellis-pipe; intake is image-to-3D | Watchlist, technique note for any future hand-sculpted character work |
| AI tri-view clay reference sheet | Audit 2 | PARTIAL | intake/ does concept-to-input generation, but no multi-view clay reference sheet standard | Backlog candidate: cheap intake upgrade, front/side/three-quarter clay views as the generation spec input; adjacent to the P1 AI-vendor acceptance spec, does not fill it |
| Voxel remesh resolution ladder | Audit 2 | PARTIAL | Weld and QA stages exist; no sculpt-resolution ladder | Watchlist; trending reappearance (first seen 2026-10-26 as merged-geometry repair) |
| Mask-border pivot posing, modeled brows/lashes | Audit 2 | NEED | No rigging, skinning, or retarget stage (P1 gap) | Skip for the foundry; presentation-bust technique, baked pose works against a rigged pipeline |

### 2d3d

| Tool/stage | Found in | Status | Repo evidence | Recommendation |
|---|---|---|---|---|
| MeshWorks coplanar boolean | Audit 1 | NEED | pipeline/ is reference reconstruction, projection painting, pixelize/install; no boolean stage | Skip unless hard-surface props enter the pipeline; production-conversion P1 (retopo, UV, rig, LOD, compression) is not filled by a boolean tool |
| AI tri-view clay reference sheet | Audit 2 | PARTIAL | Reference-driven pipeline with plate extraction exists; no AI-generated tri-view sheet step | Watchlist; could seed reference plates for hawk/boar-class subjects, check against the art bible first |
| Stylized head sculpt workflow | Audit 2 | NEED | No character sculpt stage; procedural rigs are stand-ins | Watchlist as reference only; voxel topology and baked expression are not game-ready output |

### Desktop City

| Tool/stage | Found in | Status | Repo evidence | Recommendation |
|---|---|---|---|---|
| MeshWorks coplanar boolean | Audit 1 | NEED | Headless Blender sprite render and procedural building families exist (tools/gen_iso_sprites.py, building_families.py); no coplanar-boolean fix | Backlog candidate, strongest fit of the four repos: procedural buildings are exactly flush-face hard-surface geometry. Adopt only if boolean glitches actually appear in building generation; $47 launch price stated, verify product identity first |
| AI tri-view clay reference sheet | Audit 2 | PARTIAL | Reference extraction tools exist (extract_reference_world.py, real_world_refs.py) | Watchlist; building reference sheets are a plausible variant, unproven |
| Sculpt workflow rows | Audit 2 | NEED | Fixed-view sprites, no character sculpting by design (PRD 17.1) | Skip |

### Solarempire

| Tool/stage | Found in | Status | Repo evidence | Recommendation |
|---|---|---|---|---|
| MeshWorks coplanar boolean | Audit 1 | PARTIAL | Blender asset-pipeline stages include audit, prepare, segment, retopo, rig, uv, bake, lods, export; no coplanar boolean cleanup named | Watchlist; hard-surface ships and stations are the second-best fit after Desktop City, but Meshy GLB input rarely needs flush booleans |
| AI tri-view clay reference sheet | Audit 2 | PARTIAL | Concept PNG is visual authority; no tri-view sheet standard | Watchlist; tri-view concept sheets could tighten Meshy input consistency |
| Sculpt workflow rows | Audit 2 | NEED | Pipeline rigs (stages/rig.py) but does not sculpt characters from scratch | Skip; sculpt is upstream of this pipeline's input contract |

## Gap recommendations

1. **Desktop City coplanar boolean check (cheapest real test).** Before
   buying anything, grep the building-family generation for boolean
   modifiers landing flush on facades and render one known-flush case
   through the current Blender path. If it glitches, MeshWorks at the
   stated $47 launch price is a targeted fix; if it does not, the tool
   stays watchlist. Next step: one test scene, no purchase.
2. **AI tri-view clay reference sheet as an intake standard (Aegis,
   Solarempire).** Front, side, and three-quarter matcap-clay views are a
   better generation input than a single concept image and cost one image
   generation. Next step: draft the sheet spec into the AI-vendor
   acceptance spec work (P1), as an input requirement, not a replacement
   for it.
3. **Nothing else this run clears the bar.** The sculpt series is a
   presentation-bust workflow with no retopo, UV, rig, or texturing; it
   does not move any P1 gap. Parts 4 to 5 (hair, lighting, materials,
   rendering) may change that for hair technique specifically; re-check
   when they land.

## Explicit non-goals

- MeshWorks purchase now: mechanism undisclosed, organic shapes untested,
  MeshWorks vs Mesh Machine naming unresolved in the video. Watchlist
  until a repo demonstrates the failure it fixes.
- Stylized head sculpt as a game-character pipeline: voxel topology, baked
  pose and expression, applied mirrors, no retopo/UV/rig. Reference value
  only.
- DaVinci School for Sculptors, head sculpting course, Gumroad project
  files: paid training products mentioned in the videos, not tooling.

## Depth-escalation usage

Mode `pre-approved`, max 2 media downloads. Used: 0 attempted, 0
succeeded, 0 skipped. All 4 videos had full captions (241, 1,185, 996, and
950 segments), so no audit was DEPTH-LIMITED for lack of text and no
download was needed. No approval gate was hit anywhere in the run. No
model files were downloaded. No live browser was used.

## Source health and coverage limits

- Reddit source degraded this run: Arctic Shift returned HTTP 500 on
  direct re-check (blender, godot, gamedev sampled) and the PullPush
  fallback returned empty results and HTTP 429 on re-check. The scan's
  zero is a source failure, not evidence of no posts. Reddit coverage for
  2026-12-22 to 2026-12-24 is a gap.
- YouTube source recovered after the egress CA refresh described above;
  11 of 11 channels scanned, 0 warnings on the re-scan.
- This is the first scout report since 2026-12-12. The 2-day window means
  2026-12-13 to 2026-12-21 posts were not scanned by this run and are not
  covered here.
- Comment mining: YouTube comments retrieved for all 4 videos (6, 12, 3,
  and 2 comments), raw JSON saved under the run work dir. Gems are in the
  audits; the sculpt threads had no technique gems.
