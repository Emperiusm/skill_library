---
name: hand-painted-miniature-texture-projection
description: "Texture a Blender character the physical way AthanorLayers shows for Gunthor the barbarian: sculpt from scratch, 3D-print the model, hand-paint the miniature, photograph it, project the photos back onto the mesh, blend with a Kuwahara filter in the compositor for a painterly brush effect, and drive A-E-I-O-U phoneme shape keys from your own recorded voice with Sound to Samples. Trigger when a character texture must read as real hand-painted miniature paint, not as a digital imitation."
---

# Hand-Painted Miniature Texture Projection (Blender, 3D Print, Kuwahara, Sound to Samples)

## Purpose

This skill reconstructs the exact workflow AthanorLayers shows for a first 3D animation of Gunthor, a D&D-inspired barbarian: make the texture physical first, project it back, and drive the mouth from the author's own voice. Every phase has three parts: **Do** (the action), **Check** (how the human verifies it), and **Why** (the principle). The core method is: make the texture physical first (print it, paint it, photograph it), project the photographs back onto the mesh, and drive the mouth from the author's own voice recording.

## Source

Creator: AthanorLayers. Post: "[OC] My first 3D animation: making my hand-painted 3D printed barbarian talk in Blender (No AI)" — https://www.reddit.com/r/blender/comments/1y803my/oc_my_first_3d_animation_making_my_handpainted_3d/ (score 21, 0 comments). Video: https://v.redd.it/din8r8hmxf4i1. Scout audit 2026-11-29, audit 2, PARTIAL.

## Tools used

Blender (sculpt, compositor, Graph Editor, shape keys), a 3D printer (unnamed), hand painting (physical), photographs of the painted miniature, Kuwahara filter in the Blender compositor, the author's own recorded voice (.wav). No Blender version, printer model, paint, photo count, or filter parameter is stated. Do not invent them.
## AAA studio practice

**DICE, Star Wars Battlefront (GDC, The Art of Photogrammetry).** DICE's GDC talk on Battlefront's photogrammetry, as summarized from the talk, describes photographing real objects and locations (original film props, giant redwood trees, stormtrooper helmets) from every angle and in different lighting conditions, with a deliberately simple kit (a Canon 6D DSLR, 24 mm lens, tripod, and color chart), natural light with cast shadows avoided where possible, and trips planned in advance with a breakdown of which assets each session had to capture. The talk's governing rule for the technique is overlap: the same visual features must be present in multiple photos, which the team found easier by shooting from further away to cover more of the object at once, and by shooting from all possible angles to prevent time-consuming retouching. The transferable discipline for this skill is the shot list before the shoot: the author photographs a painted miniature with no stated count, angles, or lighting, and the AAA version is a written shot list (angles, distance, lighting, color chart in frame) executed before projection, because a missing angle cannot be invented in the compositor afterwards. Source: https://www.3dmag.com/inspiration/3d-scanning-star-wars-battlefront/

**DICE, Battlefield 1 (photogrammetry at scale).** DICE's Battlefield 1 work used the same discipline at larger scale: teams travelled to real locations with a Canon 6D, captured as many pictures as possible from every angle, edited the images in Photoshop, fed them to Agisoft PhotoScan (with RealityCapture also trialled) to align them into a point cloud and a textured mesh, then retopologized the result down to a game-affordable mesh and baked the surface detail into texture files. The talk also records the limit honestly: plants remained a challenge because they produce visual noise, and larger structures and buildings were still built with traditional modeling. The transferable discipline is the same two-stage honesty for this skill: the projected photos are the texture source, and the mesh they land on is a separate, retopologized decision, so a bad projection is diagnosed as a capture problem (missing angle, bad light) or a mesh problem (UVs, resolution), never as one undifferentiated "texture looks wrong". Source: https://3dprintingindustry.com/news/3d-scanning-tech-drives-major-success-battlefield-1-97353/

**Blizzard and Riot Games, hand-painted stylized texturing.** Research into hand-painted stylized character pipelines defines the style used by World of Warcraft, League of Legends, Battlerite, Darksiders, and Diablo 3 as hand-painted stylized: commonly albedo/diffuse maps only, often without specular, normal, or PBR maps, with the painted look carried by the diffuse painting itself rather than by material response. The same research notes that the studios most associated with the style (Blizzard, Riot, Stunlock) were absent from Allegorithmic's Substance client list at the time and were instead listed as 3DCoat clients, whose workflow is suited to hand-painted effects, and Riot's own current hiring describes League of Legends as built on "stylized, hand-painted treatments" inside a modern PBR-based pipeline, with stylized hand-painted techniques and PBR workflows both required of its character artists. The transferable discipline is to decide, before painting, which system carries the look: in the Blizzard/Riot lineage the diffuse painting carries it, while in this skill the real paint on the physical miniature carries it, and the Kuwahara filter is the bridge, not the look itself. No AAA source for a Kuwahara filter step was found in this research; the filter stays the author's stated step, and no studio precedent is claimed for it. Sources: https://www.gamedeveloper.com/art/procedural-texturing-for-hand-painted-stylized-character-pipelines and https://www.riotgames.com/en/work-with-us/job/8142698/rendering-technical-artist-ii-league-of-legends-contract-singapore

**Agent automation (agent-written checks, no creator values invented).** Write `miniature-manifest.json` beside the .blend file, with three records: (1) capture record, one row per photograph as found on disk (filename, angle description, lighting note, whether a color chart appears), with the total count recorded and any angle gap (for example no back view) flagged before projection starts; (2) projection record, the Kuwahara filter node settings as found in the compositor, plus before/after acceptance renders (projected photos without the filter, and with it), so the filter's contribution is visible rather than assumed; (3) lip-sync record, the five shape-key names as found in the file (A, E, I, O, U or the project's own names, recorded, not renamed), the .wav filename and duration, and a Graph Editor check that each shape key's curve is driven by the Sound to Samples output rather than hand-keyed. Run these gates with a headless Blender script where possible: shape keys present and named, the .wav file exists at the recorded path, and every photograph listed in the capture record exists on disk. No printer model, paint, camera, photo count, or filter parameter is invented: every one of those is unstated by the author and stays "unstated" in the manifest until recorded from the project.

## Phase 1: Sculpt the character from scratch

**Do**
1. Sculpt the character from scratch in Blender. "I sculpted him from scratch" (post text, verbatim). No sculpt tool, brush, or polycount is stated.

**Check**
- The sculpt is the author's own character, built for a "Behind the Scenes" playlist launch. No sculpt stage image is described in the retrieved text.

**Why**
The sculpt is the form the whole physical detour serves: every later step exists to texture this one sculpt, not to replace it.

## Phase 2: Print, hand-paint, and photograph the miniature

**Do**
1. 3D-print the model.
2. Hand-paint the printed miniature.
3. Photograph the painted miniature. "I actually 3D-printed the model, hand-painted it, and projected photos of the real miniature back onto the mesh" (post text, verbatim). No printer, paint, camera, lighting, or photo count is stated.

**Check**
- The photographs carry the real painted surface, brush marks included, ready to project.

**Why**
Painting the physical miniature earns the "authentic hand-painted miniature look" the author wants: the texture is a record of real paint on a real object, not a digital imitation of paint.

## Phase 3: Project the photos and blend with a Kuwahara filter

**Do**
1. Project the photos of the painted miniature back onto the mesh as textures.
2. In the compositor, use a Kuwahara filter "to blend it all together with a painterly brush effect, keeping that authentic hand-painted miniature look" (post text, verbatim).

**Check**
- The projected texture reads as hand-painted miniature, blended rather than photographic. No filter parameter or node setup is stated.

**Why**
Projection transfers the real paint; the Kuwahara filter keeps the result painterly instead of photographic. Inference, labeled: the "without the filter" reading is the auditor's inference from the author's stated purpose for the filter, not a comparison the author shows.

## Phase 4: Drive lip-sync from your own voice with shape keys

**Do**
1. Create shape keys for the A-E-I-O-U phonemes.
2. Record your own voice as a .wav file.
3. In the Graph Editor, drive the shape keys using the recording via the "Sound to Samples" function (post text, verbatim).

**Check**
- The mouth moves with the recorded voice, phoneme by phoneme. No shape-key values or sample settings are stated.

**Why**
Five vowel shape keys plus your own voice is the minimum viable lip-sync: the mouth shapes are the phonemes that carry visible speech, and driving them from the actual audio keeps the timing honest instead of hand-keyed.

## Failure modes

- Painting the texture digitally and calling it hand-painted, when the look the author wants comes from real paint on a real object.
- Projecting the photos without the Kuwahara blend, so the texture reads as photos pasted on a mesh.
- Hand-keying lip-sync timing instead of driving the five vowel shapes from the recorded audio.

## The human method, distilled

1. When the look has to be real paint, make the paint real: print it, paint it, photograph it.
2. Project the physical result back, then filter it painterly, so the texture is a record, not an imitation.
3. For a first animation, keep the lip-sync to five vowel shapes driven by your own recorded voice.

**Depth status:** PARTIAL. The full method is stated by the author in the post text. Every parameter, count, and setting is unknown, and there are no comments. What would reach FULL: the photo setup (count, angles, lighting), the Kuwahara parameters and node setup, and the shape-key and Sound to Samples settings.
