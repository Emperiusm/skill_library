---
name: unity-urp-2d-water-line-shader
description: "Build a 2D water shader in Unity URP the way AltruisticFox6486 tests it for a giant mech entrance: a small script tells each leg's shader every frame where the water line is and how wet the leg is, the shader hides everything below the line, wobbles the edge like little waves, and snaps everything to the pixel grid so the edge stays crisp pixel art. Trigger when a 2D character or mech must wade through water with a per-part waterline under URP lighting."
---

# 2D Water Line Shader (Unity, URP)

## Purpose

This skill reconstructs the exact workflow AltruisticFox6486 shows for a custom 2D water shader with URP lighting and rain effects in Unity, tested with a giant mech entrance. Every phase has three parts: **Do** (the action), **Check** (how the human verifies it), and **Why** (the principle). The core method is: tell each leg's shader, every frame, where the water line is and how wet the leg is, and let the shader hide, wobble, and snap the result to the pixel grid.

## Source

Creator: AltruisticFox6486. Post: "Testing out my custom 2D water shader, URP lighting, and rain effects with a giant mech entrance in Unity." — https://www.reddit.com/r/unity/comments/1y7uann/testing_out_my_custom_2d_water_shader_urp/ (score 31, 2 comments, both retrieved, neither technical). Video: https://v.redd.it/hfzls4lzle4i1. The game is Diseased (Steam demo page linked in the post, not opened in the scout run). Scout audit 2026-11-29, audit 3, PARTIAL.

## Tools used

Unity, URP lighting, a custom 2D water shader (shader code not given), a small per-frame script. No Unity version, shader language detail, or lighting settings are stated. Do not invent shader code, wetness values, wobble parameters, or grid sizes: none is stated.
## AAA studio practice

**Naughty Dog, Uncharted (GDC 2012, Water Technology of Uncharted).** Carlos Gonzalez-Ochoa's GDC 2012 talk describes a water system built from distinct, artist-controlled layers rather than one water material: a flow shader scrolling normal-map UVs by a vector field, refraction with depth-based jitter and coloring, reflection blended with refraction by a Fresnel coefficient computed from the jittered normal, and foam modulated by wave height and moved by a threshold on a gradient field, with churn as a further depth-based coloring pass for a pseudo-volumetric effect. The talk's governing rule, stated in the slides, is "all parameters are artist controlled", and water is classified by type (calm puddle, river, stormy ocean) with a different setup per type. The transferable discipline for this skill is the same layering: the waterline is not one shader trick, it is three separable jobs (hide below the line, wobble the edge, snap to the pixel grid), each with its own artist-controlled parameter, so the wobble can be tuned without touching the hide, and the pixel snap can be verified independently of both. Sources: https://www.slideshare.net/slideshow/water-technologyofunchartedgdc2012/12977478 and https://www.naughtydog.com/blog/naughty_dog_at_gdc_2012

**Pearl Abyss, Crimson Desert (BlackSpace Engine, GDC 2025 showcase).** At the GDC 2025 BlackSpace Engine showcase, Pearl Abyss demonstrated per-body-part partial wetness: water could selectively dampen a horse's legs, and when asked whether a character who lands face-down in a shallow river would have a dry back on standing, the team answered that "only the arm part would be wet", that "the back and cloak would be dry", and that "we've distinguished the parts of the body so that when there's partial wetness, it can be distinctively wet". That is the shipped-studio precedent for exactly this skill's Phase 1 contract: wetness is per part, per frame, computed from where each part is relative to the water, not a single global wetness value for the whole character. The report is a journalist's account of a live showcase demo, not a shipped-title verification, and it is cited as the precedent for the per-part contract, not as proof of the final game's behaviour. Source: https://www.gamesradar.com/games/open-world/at-a-ridiculously-detailed-showcase-of-the-open-world-engine-behind-the-rpg-crimson-desert-i-asked-a-ridiculously-detailed-question-about-water-and-all-hell-broke-loose/

**Rare, Sea of Thieves (SIGGRAPH 2018, The Technical Art of Sea of Thieves).** Rare's SIGGRAPH talk describes an FFT ocean where foam is generated at wave peaks and also "added around objects that intersect the water surface within a camera centered window using depth buffer comparisons", then progressively blurred with feedback to simulate dispersion, and blended with artist-authored textures for a stylized appearance, with the foam behaviour modified by whether the water is calm, normal, or stormy. The transferable discipline is the intersection rule: the waterline effect belongs where a body meets the water surface, computed from depth against the surface, and it changes with the water state, so a mech standing still in calm water and a mech striding through a storm should not share one fixed edge treatment. The FFT ocean itself does not transfer to this 2D skill; the depth-based intersection mask and the calm/normal/stormy state split do. Source: https://history.siggraph.org/wp-content/uploads/2022/09/2018-Talks-Ang_The-Technical-Art-of-Sea-of-Thieves.pdf

**Agent automation (agent-written checks, no creator values invented).** Write `waterline-manifest.json` beside the shader, with one record per body part (each leg in the author's test, extensible to any part): the shader input names as found in the shader source, the water-line and wetness values sampled at three recorded depths (ankle, knee, hip, or the part's own named landmarks as found in the project), and the pixel-grid size as found in the project settings. Then run these gates in a scripted play-mode or editor test: (1) per-part independence gate, place two legs at different depths in the same frame and record both wetness values, failing if they are identical (a global water height would make them match); (2) monotonicity gate, drive one leg deeper in recorded steps and require wetness to rise (or fall, per the project's own sign convention, recorded in the manifest) monotonically, with any reversal flagged as a script or shader bug; (3) three-job separation gate, capture acceptance renders with wobble on and off and with pixel snap on and off, and record which visual change each toggle produces, so a future edit that breaks the snap cannot hide inside a wobble change; (4) URP/rain presence gate, record the URP renderer and rain setup names as found in the project, or record "unstated" rather than asserting settings the author never gave. No wobble amplitude, frequency, wetness range, or grid size is invented: every one of those is unstated by the author and is recorded only as measured from the project.

## Phase 1: Feed the water line and wetness to each leg, every frame

**Do**
1. "Each frame a small script tells each leg's shader where the water line is and how wet the leg is" (post text, verbatim). No script code, variable names, or wetness range is stated.

**Check**
- Each leg knows its own water line and wetness independently: a leg deeper in the water reads wetter than a leg above it.

**Why**
Per-leg, per-frame data makes the waterline follow the mech instead of sitting at a fixed height: the shader cannot know where the water is unless the script tells it, every frame, for every leg.

## Phase 2: Hide below the line, wobble the edge, snap to the pixel grid

**Do**
1. "The shader hides everything below that line" (post text, verbatim).
2. "Makes the line wobble a bit so it looks like little waves" (post text, verbatim).
3. "Snaps everything to the pixel grid, so the edge stays crisp pixel art" (post text, verbatim).

**Check**
- The hidden part reads as submerged, the edge reads as small waves, and the edge stays crisp instead of blurring across pixels. No wobble amplitude, frequency, or grid size is stated.

**Why**
Hiding, wobbling, and snapping are three separate jobs: hiding sells submersion, wobble sells water movement, and pixel snapping sells the art style. A shader that only hid below the line would read as a flat cut.

## Phase 3: Light it with URP and add rain

**Do**
1. Light the scene with URP lighting (title, verbatim). No URP settings are stated.
2. Add rain effects (title, verbatim). No rain implementation is stated.

**Check**
- The giant mech entrance reads under URP lighting with rain in the clip. No lighting or rain detail is given in the retrieved text.

**Why**
The title claims URP lighting and rain as part of the test, but the post text only evidences the water shader. The lighting and rain are reported as present, not as explained; no claim is made here about how either is built.

## Failure modes

- Using one global water height for the whole character, so the waterline does not follow individual legs.
- Hiding below the line without the wobble, so the cut reads as flat instead of water.
- Skipping the pixel-grid snap, so the edge blurs and breaks the pixel-art look.

## The human method, distilled

1. Drive the shader with per-frame, per-part data (water line and wetness per leg), not with a global water height.
2. Make the waterline do three things at once: hide, wobble, snap to the grid.

**Depth status:** PARTIAL. The per-frame script contract and the three shader behaviours are stated exactly by the author. Shader code, wetness values, wobble parameters, grid size, URP settings, and rain implementation are all unknown. What would reach FULL: the shader source and the per-frame script, with the wetness and wobble values.
