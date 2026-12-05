---
name: godot-forest-faking-lod-impostors-culling
description: "Fake a horizon-spanning forest in Godot 4 with three LOD tiers per tree, billboard and multi-view impostors for far trees, frustum and occlusion culling, and atmospheric fog plus a painted mountain backdrop: 19,034 trees measured at ~17M triangles naive versus ~190,000 finished on an RTX 5080. Trigger when an open-world forest must reach the horizon without drawing every tree at full detail. FULL: post, comment, and the tutorial's 334 caption segments; no scene setup, LOD distances, or fade parameters shown, and the 144-view figure is a cited Epic practice, not a built one."
---

# Godot Forest Faking: LOD Tiers, Impostors, Culling, Fog, and a Painted Backdrop

## Purpose

This skill builds a forest the way CodingQuests does it: never draw more tree than the player's eye can resolve at that distance, skip what the camera cannot see, and end the world in fog and a painted backdrop so the forest feels endless. Every phase has three parts: **Do** (the action), **Check** (how the human verifies it), and **Why** (the principle). The core method is: never draw more tree than the eye can resolve at that distance, skip what the camera cannot see, and end the world in fog and a painted backdrop.

**Depth status: FULL.** Built from the author's full post text, the one retrieved comment, and the tutorial's 334 caption segments plus its description, read firsthand. No Godot scene setup, LOD distances, fade parameters, fog density, or impostor implementation is shown, and the 144-view impostor figure is a cited Epic practice, not something the author built. The transcript's "frustum calling"/"occlusion calling" are read as frustum/occlusion culling.

## Source

- Post: "New Video on how to add Thousands of trees into an OpenWorld game" by Prize_Ordinary_6213 ("Omar from CodingQuests") — https://www.reddit.com/r/godot/comments/1yd1hsc/ (r/godot post 1yd1hsc, score 74, posted 2026-12-04 17:35 ET).
- Tutorial: "How Open World Games Fake Forests" by Coding Quests — https://www.youtube.com/watch?v=HCwiPzI1x5Q (652 s, 334 caption segments).
- Scout audit 2026-12-05.

## Tools used

Godot 4 (version not stated beyond "Godot 4"). No addons, shaders by name, or tree model source is stated. Measured on an RTX 5080 (description).

## Phase 1: Give each tree three representations and swap by distance (LOD)

**Do**
1. Start with one detailed tree model ("a 3D model made of a bunch of little triangles"), then "make a second version of this tree... remove a bunch of the triangles". Up close it "looks significantly worse"; moved further away, "it becomes a lot harder to actually tell them apart".
2. Use three versions: "When we're close, we will use this. When we're a little further away, we use this one. And when we're really far away, we use this one. Now this is called level of detail or LOD."
3. Colour-code the tiers in the demo to see the swap: "The green ones are our full models. The yellow ones are the simpler models and the red ones have barely any detail."
4. "Make that transition less noticeable by fading between the two versions."

**Check**
- The swap is hard to notice at play distance: the author's check is walking toward the trees and watching them change. Fading is the stated softening; no fade distance or duration is stated, so pick and measure your own.
- The justification is pixel budget: "When this tree is close to us, it might take up hundreds of pixels across the screen... as it moves further away, the same tree takes fewer and fewer pixels. Eventually, a lot of the detail we've given it becomes too small to actually distinguish."

**Why**
Detail below pixel resolution is wasted work: the screen cannot show it, but the GPU still pays for it. LOD tiers pay for detail only where the eye can resolve it, and the painter's rule the author cites (Bob Ross tapping blobs for background trees, detail only in the foreground) is the same rule in another medium.

## Phase 2: Replace far trees with pictures (billboards, then impostors)

**Do**
1. Take "a 2D image of our tree and... put that picture on a completely flat rectangle" as a cardboard cutout. From a distance the cutout and the model "can look pretty similar"; moving sideways breaks the illusion.
2. Make the picture turn toward the player as the player moves ("similar to Doom"), so "we're always looking at the front of the picture".
3. Note the cross-plane variant: "Skyrim's traditional distance tree system uses two pictures crossed over each other", so something is visible from different sides.
4. Note the advanced variant, cited not built: "Fortnite, when it's running with Nanite disabled, uses a more advanced version... instead of taking one picture of an object, you can take pictures of it from a bunch of different angles. Epic actually described using 144 different views for most of its distant foliage assets... as the camera moves, the impostor can blend the closest views together."
5. For the author's own forest, "start with a simpler version of this technique" (the single billboard), with the rule: "The picture doesn't need to look good from everywhere. It just needs to look good as long as the game is using it... if we know that the tree starts looking obviously fake when we get too close, we can just switch it back to a 3D model before we reach that point."

**Check**
- The challenge at the video's start is the check: three trees, one a picture, "See if you can spot it before the reveal". The reveal and the fly-out at the end show what was really built.
- The top view is the known failure: a front picture "isn't what the top of the tree looks like", which is why the multi-view impostor exists. No top-view check is shown for the simple billboard.

**Why**
A far tree is a green blob at a few pixels; a picture of a tree is a green blob at zero triangles. The billboard is honest about what the eye can resolve, and the swap-back distance is the contract that keeps it honest: the picture is only ever used where it cannot be caught.

## Phase 3: Skip what the camera cannot see (frustum + occlusion culling)

**Do**
1. Skip trees behind the camera: "why would my computer need to draw the trees behind me?... Everything outside that view is still part of the world, but the main camera doesn't actually need to draw it... This is called frustum culling". "Godot already does this automatically for objects outside of the camera's views."
2. Skip trees hidden behind terrain: "these trees are technically in front of me, but there's a giant mountain in the way. So if the game has a way of determining that they're completely hidden, it may be able to skip drawing those as well. Now that is called occlusion culling."

**Check**
- The author's check is positional: standing in a forest looking one way, "I'm only looking in one direction", so the work behind the camera is pure waste. No culling measurement is given separately from the Phase 5 total.
- Occlusion culling is presented conditionally ("if the game has a way of determining..."), with no Godot occlusion setup shown in the captions. Verify your own occlusion setup rather than assuming it is on.

**Why**
Culling is the other half of LOD: LOD reduces the cost of what is drawn, culling removes what need not be drawn at all. Where the player stands and looks decides the frame's cost, so skipping the unseen is the cheapest performance win in the whole stack.

## Phase 4: End the forest in fog and a painted backdrop

**Do**
1. "Use atmospheric fog to create a similar effect" to real distance haze: "The further away they are, the harder it becomes to make out their details... The air between us and the mountain changes the way they look."
2. "Behind that fog, I'm going to put something that isn't even a part of the playable landscape. It's just a picture of some mountains."

**Check**
- The forest edge must disappear: "Our forest will eventually end, and from up here we can pretty clearly see where it ends" is the failure the fog and backdrop fix. No fog density or backdrop resolution is stated.
- The final composition reads as one world: "detailed trees around us, simpler trees beyond those, pictures further away, and a backdrop at the very end... all of those things come together to make the world feel much bigger."

**Why**
A visible edge breaks the open-world illusion more cheaply than any pop. Fog is the honest version of distance haze, and a painted backdrop is the cheapest possible horizon: neither is part of the playable world, and neither needs to be, because the player never reaches the horizon.

## Phase 5: Measure the whole stack, and take the commenter's impostor upgrade

**Do**
1. Measure the finished forest against the naive version: "The forest has 19,034 trees: with every one a full model, about 17 million tree triangles are in view from the hilltop, and the finished version draws about 190,000 for the same view (measured in Godot 4 on an RTX 5080)." (description) That is roughly a 89x reduction in drawn triangles for the same view.
2. The one retrieved comment (aguycalledluke, +5) proposes the upgrade: "Don't use 2d impostors, use octahedral impostors for trees, if your VRAM target allows. They are far better when viewed from angles." No author reply is in the retrieved set.

**Check**
- Same view, same hilltop, two counts: about 17M versus about 190,000. No frame rate is stated in the description or captions for either version; the 60 fps figure in the captions is a general target, and the transcript's millisecond figure is garbled, so no frame-time number is claimed from it.
- The octahedral impostor tip is VRAM-conditional: "if your VRAM target allows". No VRAM figure for either impostor kind is stated.

**Why**
A technique stack without a measurement is a story. The hilltop count is the proof that the four fakes compose: LOD, billboards, culling, and fog together cut the drawn triangles by about 89x for the same view, which is the number that justifies every shortcut in Phases 1-4.

## The human method, distilled

1. **Draw only what the eye can resolve.** Full model near, simpler model mid, picture far; fade the swaps.
2. **A picture is honest at picture distance.** Billboard, cross-plane, or 144-view impostor; swap back before it can be caught.
3. **Skip the unseen.** Frustum culling is automatic in Godot; occlusion culling is the mountain case.
4. **End the world in fog and paint.** The horizon is a picture behind haze, not geometry.
5. **Measure the same view both ways.** 19,034 trees, about 17M triangles naive, about 190,000 finished, RTX 5080.

## Failure modes

- **A visible LOD pop.** The swap is noticeable when the fade is absent or the swap distance is too close. Fade between versions and set the swap distance beyond the point where the difference resolves.
- **A billboard caught from the side or above.** The single billboard fails on angle and on top views. The fixes are the cross-plane variant, the multi-view impostor, or the octahedral impostor the commenter recommends, each at a VRAM cost.
- **A visible forest edge.** Fog too thin or no backdrop leaves the edge readable from a hilltop. The backdrop must sit behind the fog, not beside it.
