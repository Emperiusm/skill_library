---
name: blender-stylized-head-sculpt
description: "Sculpt a stylized female head bust in Blender 5.3 from a Quad Sphere: AI tri-view clay reference sheet, voxel remesh resolution ladder (final 0.004 to 0.002), soft-form brush grammar, separate sculpted eyeball, Shrinkwrap/Solidify/Subdivision modeled brows and lashes, cube shirt, mask-border pivot neck pose, symmetry-break expression last. Trigger when sculpting a stylized character head in Blender, or deciding what a sculpt workflow does and does not deliver for a game pipeline (no retopo, UV, rig, or texturing in parts 1 to 3)."
---

# Sculpting a Stylized Female Head in Blender (Parts 1 to 3)

## Purpose

Reconstructs Ryan King Art's multi-part stylized female head sculpt as
released in parts 1 to 3 (of a planned 5): reference sheet, blockout,
features, separate-object eyes/brows/lashes/shirt, pose, and expression.
Every phase has Do, Check, and Why. Parts 4 to 5 (hair, lighting,
materials, rendering) were unreleased at audit time, 2026-12-24.

## Source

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

## AAA studio practice

Added 2026-12-24 from production sources. This section does not turn the
bust sculpt above into a game character. It records what shipped-game and
studio character pipelines do around a sculpt like this, so an agent stops
at the right checkpoint and hands off the right artifacts.

- **The sculpt is an intermediate, not the shipping asset.** Blizzard's
  Overwatch team shared high-poly ZBrush work explicitly as work that
  "helped support the final assets you see in the game", used to concept,
  sculpt, and block out in 3D, with concept, tech art, animation, audio,
  story, and game design feeding the result (80 Level, The Character Art
  of Overwatch, Renaud Galand quoted):
  https://80.lv/articles/the-character-art-of-overwatch
  Applied here: keep the Phase 15 symmetric, neutral head as the source
  sculpt. The Phase 14 neck pose and Phase 16 expression are presentation
  derivatives. Never let the posed, asymmetry-broken file become the only
  copy, because retopology, rigging, and facial work need the neutral.
- **Stay in primary form longer than feels finished.** In an
  Overwatch-style stylized breakdown, Patrick Yeung (Lightstorm
  Entertainment, Avatar sequels) reports Leticia Gillet's Gnomon method:
  build primary blockout from duplicated subdivided cubes with the Move
  brush only, and stay there to protect primary form, silhouette, and
  clean surfaces, which he calls especially effective for Overwatch
  characters: https://80.lv/articles/stylized-character-production-tips-and-tricks
  Applied here: this validates the voxel ladder, and sharpens its gate.
  Do not climb from one remesh value to the next until the silhouette
  reads at thumbnail size from front, side, and three-quarter. Detail
  that only reads zoomed in is not a reason to raise resolution.
- **Retopology is a separate, deformation-driven mesh, and clothing
  topology must agree with body topology.** Yeung decimates the sculpt to
  about 100k polygons, retopologizes in Maya Quad Draw, and lines up
  topology from body to outfit and accessories so a rigger gets even
  deformation without penetration from inconsistent topology; his hair,
  loincloth, and bracelet loops run in continuity with the head, legs,
  and arm: https://80.lv/articles/stylized-character-production-tips-and-tricks
  Applied here: the shirt, brows, and lashes being separate objects is
  only half the game requirement. If this bust goes to a game, the shirt
  collar and neck loops, and the brow and lash pieces against the face,
  need loop continuity planned before anyone rigs a head turn or a blink.
  The 100k figure is that artist's retopo working density, not a budget
  for this head. Do not copy it as a target.
- **Reproject sculpt detail onto retopology, then bake from topology plus
  UVs.** Blender Studio's realistic character workflow reprojects sculpted
  detail onto the retopology with a Multires modifier subdivided to a
  similar detail level and a Shrinkwrap modifier below it in Project,
  Above Surface, Negative mode, applying the shrinkwrap so it lands on
  the multires subdivisions rather than the base mesh, because sculpt
  detail is eventually baked from that topology and its UV map:
  https://studio.blender.org/training/realistic-human-research/reprojection-sculpt-layers/
  Applied here: if a game version is commissioned, the sequence is
  neutral sculpt, retopology with eye and mouth loops, UVs, reprojection,
  then bake. Vertex painting at voxel size 0.002, the density rationale
  in Phase 15, is a presentation choice and does not substitute for any
  of those steps.
- **Keep tertiary detail and expression on separable layers where the
  tool allows it.** The same Blender Studio workflow puts pores, wrinkles,
  aging, and complexion on individual sculpt layers to make sculpting
  less destructive and to sculpt directional wrinkle and expression
  variations, with clothing tertiary detail on its own layer for separate
  baking: https://studio.blender.org/training/realistic-human-research/reprojection-sculpt-layers/
  Applied here, labeled inference: Blender voxel remesh sculpting as
  shown in Parts 1 to 3 has no such layer separation, so the equivalent
  discipline is file and collection separation. Neutral, posed, and
  expression states live as separate saved checkpoints, never as
  successive destructive edits to one mesh. Note the source's own warning
  that its Sculpt Layers add-on is required and has pitfalls with
  modifiers and shape keys, so do not adopt that add-on silently.

### Agent automation

Executable checks an agent can run around the human sculpting above. The
sculpting judgment stays human. These gates protect the checkpoints.

1. **Neutral-checkpoint gate, before Phase 14.** Duplicate the collection
   or incrementally save, then record a manifest next to the .blend:
   object names (head, eyeball, brows, lashes, shirt), symmetry state per
   object, Mirror modifiers still unapplied, head remesh voxel size, and
   focal length 100. Fail the gate if the only saved state is already
   posed or expression-broken. Why: the Overwatch and Blender Studio
   sources both treat the sculpt as an input to later stages, and later
   stages need the neutral.
2. **Silhouette contact sheet at every remesh step.** Render front, side,
   top, and three-quarter clay views at the matched focal length 100 from
   Phase 1, plus one thumbnail-size front view, into a dated folder per
   remesh value (for example `checks/remesh-0.0035/`). The human compares
   the sheet against the tri-view reference before the next remesh.
   Check: cheekbone is the farthest-out point in three-quarter, profile
   landmarks recede nose, top lip, bottom lip, chin, eyes sit at about
   head-center height. Why: it makes the Phase 8 zoom-out habit an
   artifact that survives the session instead of a memory.
3. **Separate-object audit.** Script or manually list every object and
   verify: eyeball is its own object with Mirror mirrored from the head,
   brows carry Mirror, Shrinkwrap to head, Solidify, Subdivision in that
   order, lashes have no Shrinkwrap, shirt is separate, and no Mirror
   modifier has been applied before Phase 16. Record modifier stacks in
   the manifest from step 1. Why: applied mirrors and merged parts are
   the silent failure that destroys the game handoff while the render
   still looks fine.
4. **Game-handoff verdict, written, not implied.** If anyone asks whether
   this is game-ready, answer from a checklist with each item marked
   present or absent: retopology, UVs, baked maps, rig and skinning,
   blendshapes or facial rig, hair, LODs. On Parts 1 to 3 evidence every
   item is absent, so the verdict is presentation bust. Why: the skill's
   own relevance section already says this, and the checklist stops a
   polished render from being misread as a production asset.
5. **Retopo working copy, only if a game version is commissioned.**
   Decimate a copy of the neutral sculpt for retopology reference and
   keep the full sculpt untouched for reprojection and baking, following
   the decimate-then-retopologize and reproject-then-bake order in the
   sources above. Record the decimated copy's polygon count and the
   target budget given by the project. If no budget was given, stop and
   ask for one instead of inventing a number. Why: budgets come from the
   target game and camera, not from a tutorial.
