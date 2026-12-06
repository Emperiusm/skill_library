# Video tooling scout: have-vs-need — 2026-12-06

Run: daily-video-tooling-scout, Sun 2026-12-06 08:18 ET. Depth mode:
`pre-approved`, max 2 media downloads (enabled by Ehsan 2026-09-27).
Window: last 2 days of posts (Dec 4–6, 2026). No live browser used anywhere
in this loop.

## Gap alerts

**1. Unity per-build texture budgets → aegis P1 "Per-asset performance
budgets" gap (texel density).** Today's re-scanned r/unity post gives a
concrete staged recipe: normal maps to 512, metallic/smoothness maps to 256,
base colour maps to 1024, with a short 2048 whitelist (ground, walls, gate,
mill platform) for surfaces that fill the screen — 3.9 GB to 896 MB without
touching the full game's assets. That is exactly the texture-budget evidence
the aegis P1 gap ("no per-asset performance budgets: tri counts, texel
density, draw calls") has been missing. Status: the fix artifact is already
FIX PREPARED (`aegis-pipeline/perf-budgets.md` + `.json`, 2026-10-21, not
yet landed in the repo), and the workflow is already a skill
(`engine-runtime/unity-addressables-demo-trim-texture-budget`, from the
2026-12-05 run). No new action beyond landing the prepared fix. Audit 4.

No other extracted tool matches a P1/P2 gap by keyword or by meaning this
run: KeyBox easing is not the aegis rigging/retarget gap; PhysX5 is not the
solarempire import-validation gate; Rideloom terrain streaming is not the
desktop-city shader skyline-fill gap; Unlimited-SVG is not the 2d3d
production-conversion (mesh) gap.

## Videos scanned

- **Reddit:** 34 video posts across 23 subreddits (unity, unrealengine,
  godot, threejs, GraphicsProgramming, blender, houdini, substance3d,
  photogrammetry, gameassets, topology, aigamedev, comfyui, vibecoding,
  technicalart, proceduralgeneration, vfx, RealTimeVFX, shaders,
  VoxelGameDev, Simulated, 3Dmodeling, gamedev), min score 20, via Arctic
  Shift. 2-day window.
- **YouTube:** 11 verified channels scanned; 3 videos inside the window.
  First attempt failed on all 11 channels with SSL
  CERTIFICATE_VERIFY_FAILED (stale sandbox egress CA in the yt-dlp venv's
  certifi bundle); the current Hatch egress CA was appended from
  `/usr/local/share/ca-certificates/hatch-egress-ca.crt` and the re-scan
  returned 3 videos with zero warnings.
- **Deeply analyzed:** 8 (the cap).

## Deeply analyzed videos

| # | Title | Creator / channel | URL | Duration | Depth |
|---|-------|-------------------|-----|----------|-------|
| 1 | Raymarched pixel fire you can walk into, and gas cylinders that hiss, torch, then BOOM!!! | nklbdev (r/godot) | https://v.redd.it/vkpcraew8t5i1 | native clip | PARTIAL |
| 2 | Indoor cycling world in three.js: real elevation tiles, 60 km view distance, drives your smart trainer over Web Bluetooth | Childrenfeeder / Rideloom (r/threejs) | https://v.redd.it/5bg9z8ntzt5i1 | native clip | PARTIAL |
| 3 | I'm a Pathfinder tabletop game master, not a programmer. AI is helping me build my dream tabletop tactics game: My actual workflow. (930 hours in 7 months) | CrusherEAGLE (r/aigamedev) | https://v.redd.it/6gcrc8y8gu5i1 | native clip | DEPTH-LIMITED |
| 4 | Our demo build went from 3.9 GB to 896 MB. Almost all of it was Addressables groups and build-time texture sizes | Fun_Tomorrow_5283 (r/unity) | https://v.redd.it/6aq6zhc8ek5i1 | native clip | PARTIAL (re-scan) |
| 5 | I built a motion design tool for Houdini (KeyBox) | SoftKeyLabs (r/Houdini) + YouTube demo | https://v.redd.it/l8nuw42zps5i1 / https://www.youtube.com/watch?v=ibrS_P92YXI | 55 s demo | PARTIAL |
| 6 | FREE Local AI: Any Image to VECTOR - Baidu Unlimited SVG Guide | Olivio Sarikas | https://www.youtube.com/watch?v=io09xKsBDQc | 7:59 | PARTIAL |
| 7 | Animated 3D Bar Chart Data Visualization with Geometry Nodes (Blender Tutorial) | Ryan King Art | https://www.youtube.com/watch?v=LlOWIdSuL9I | 28:33 | PARTIAL |
| 8 | Godot 4 - PhysX5 - Volumetric Sky Atmosphere & Beta Release! | Wild Ox Studios | https://www.youtube.com/watch?v=9ArOzwik5g0 | 27:13 | DEPTH-LIMITED |

## 1. "Raymarched pixel fire you can walk into, and gas cylinders that hiss, torch, then BOOM!!!" (nklbdev)

Source: https://www.reddit.com/r/godot/comments/1ydu510/ | r/godot post 1ydu510 (score 72) | native Reddit clip (not frame-reviewed)

Tools used: Godot (everything except maps and models); TrenchBroom for maps; Blockbench for models. No Godot version stated.

This audit reconstructs the exact workflow shown in the video, step by step, so another agent can follow the same process. Every phase has three parts: **Do** (the action), **Check** (how the human verifies it), and **Why** (the principle). The video's core method is: render the fire volume from the inside out, let the depth buffer carve it around the room, and drive the explosions with a state machine.

### Phase 1: Build the level pipeline

**Do**
1. Author maps in TrenchBroom, models in Blockbench, everything else in Godot. (Post text: "Tools: TrenchBroom for maps, Blockbench for models, and Godot for everything else.")

**Check**
- Three tools, no overlap: a map change happens in TrenchBroom, not in Godot.

**Why**
Brush-based maps and boxy models fit the alternate-1990s FPS look, and keeping each tool to its job keeps the level editable at the source.

### Phase 2: Give every surface a type with matching feedback

**Do**
1. Different surfaces produce distinct sounds when walked or jumped upon.
2. Surfaces show damage (decals, particles, sound effects), tailored to the surface type (wood, metal, glass, concrete, etc.).
3. Object types shatter into pieces when destroyed, with specific fragments for different substances.

**Check**
- Walk on wood, then metal: the sound must change. Shoot glass, then concrete: the damage decal, particles, and fragments must differ.

**Why**
Surface typing is what makes the world feel physical instead of painted. The fire is the spectacle; the surface system is what makes the player believe the room first.

### Phase 3: Drive barrels and gas cylinders with a state machine

**Do**
1. Barrels do not ignite from knife and wrench strikes, but they do ignite from gunshots. The more you shoot them, the sooner they explode.
2. Gas cylinders, in order: the first hit knocks off the valve, causing gas to jet out. A shot ignites the stream, turning it into something like a blowtorch. If the gas in the cylinder does not run out in time, then in a few seconds the cylinder will burst, and there will be an explosion of flying gas.

**Check**
- Hit a cylinder once with a wrench: gas jets, no fire. Shoot the jet: it becomes a torch. Wait: it bursts after a few seconds unless the gas runs out first. Each state must be reachable and visible on its own.

**Why**
Visible intermediate states (jet, torch, burst) make the explosion feel earned instead of random. The hiss-then-torch delay telegraphs the blast, and the gas-running-out branch is the escape hatch that keeps the system fair.

### Phase 4: Build the walk-into-it fire volume

**Do**
1. Contain the fire in a volume: a cylinder or a sphere.
2. Render only the back faces of the volume, with depth testing disabled. "This ensures the shader triggers for every fragment that intersects with the volume - even when the camera is inside it." (post text, quoted).
3. Use the depth buffer to calculate how much of the fire volume is actually visible: "Objects like barrels or canisters 'carve out' the center of the flames, and walls occlude them too. This keeps the fire visible - even from within its own shape - without any visual artifacts." (post text, quoted).
4. Calculate the brightness of the flames in several sequential steps, from the foreground to the background: "Consequently, the flames in the foreground partially overlap those behind them." (post text, quoted).
5. Anchor the noise to a voxel grid in world space: "which makes 'pseudo-texels' visible. Their density matches that of the texels on the walls." (post text, quoted).
6. Make the sphere of fire a hollow shell: "It appears brighter at the edges because the expanding gas burns along its surface. The noise sample varies from layer to layer, creating a sense of boiling motion." (post text, quoted).

**Check**
- Stand inside the fire: it must still render, with no missing fragments and no artifacts at the volume boundary.
- Put a barrel in the fire: the flame centre must be carved out around it; a wall between player and fire must occlude it.
- The pseudo-texel density of the noise must match the wall texels, or the fire reads at a different resolution from the world.

**Why**
Back faces plus disabled depth testing is the trick that makes the volume work from the inside. The depth buffer keeps the fire honest about occlusion, so it reads as a volume in the room instead of a screen-space overlay. Matching the noise to the wall texel density is what sells "pixel" fire.

### Phase 5: Keep sprite fire alongside, and sweep for test leftovers

**Do**
1. Standard sprite-based fire exists alongside the raymarched volume. Author (comment, quoted): "I'd have standard sprite-based fire as well; you can see it on the floor (without any visible fire source) near one of the columns in the video. It was left there from a test, and I forgot to remove it before recording."
2. Before recording or shipping, sweep the scene for test objects.

**Check**
- Every visible flame must have a visible source. A flame with no source is a leftover, not a feature.

**Why**
Two fire systems are fine; a third, accidental one is not. The author's own leftover is the lesson.

### The human method, distilled
1. **Render the volume from the inside out:** back faces, depth testing off, or the camera can never stand in the fire.
2. **Let the depth buffer carve:** barrels hollow the flame centre, walls occlude.
3. **Match the world's texel density:** world-space voxel noise makes the flame read as pixel fire in a pixel world.
4. **State machines, not bursts:** hiss, torch, boom, each visible, each escapable.
5. **Sweep the scene before recording.**

Criticism to carry (commenter sabudum): "Doesn't look too good, though. I'd take classic texture fire over that any day, or 3d explosions like quake 2." The technique trades classic look for a volume the player can stand inside; judge it against that goal, not against a billboard's polish.

**Depth status:** PARTIAL (author's full written breakdown + 3 comments; no frame review of the native clip; no shader code published).

Skill: `simulation-vfx/godot-raymarched-pixel-fire` (new).

## 2. "Indoor cycling world in three.js: real elevation tiles, 60 km view distance, drives your smart trainer over Web Bluetooth" (Childrenfeeder / Rideloom)

Source: https://www.reddit.com/r/threejs/comments/1ydw5rw/ | r/threejs post 1ydw5rw (score 26) | native Reddit clip (not frame-reviewed)

Tools used: three.js; TypeScript; Web Bluetooth (FTMS); Electron (Windows); Capacitor (Android). About 1,400 automated tests cover physics, gears, and limits. No three.js version stated.

This audit reconstructs the exact workflow shown in the video, step by step, so another agent can follow the same process. Every phase has three parts: **Do** (the action), **Check** (how the human verifies it), and **Why** (the principle). The video's core method is: stream the real world in tiles, let the trainer feel the gradient, and test the physics like a product.

### Phase 1: Stream real elevation tiles with smooth LOD blending

**Do**
1. Source terrain from real elevation data.
2. Stream it in tiles, with smooth LOD blending between them.
3. Hold a view distance of up to 60 km.

**Check**
- Ride across a tile border: the terrain must not pop. Open question from the comments (Any-Session-737): "How do you blend LOD seams at tile borders so the terrain does not pop while riding, and does the quality scaler drop view distance first or tile resolution on phones?"

**Why**
Real elevation makes the ride feel like a place instead of a procedural backdrop. Tile streaming makes 60 km affordable; LOD blending keeps the streaming invisible.

### Phase 2: Drive the trainer over Web Bluetooth FTMS

**Do**
1. Read power and cadence from the smart trainer over Web Bluetooth (FTMS).
2. Send resistance back based on gradient, weight, air and rolling resistance, and drafting.

**Check**
- On a climb the resistance must rise with the gradient; in a draft it must fall. If the effort does not track the visible slope, the resistance calculation or the FTMS write is wrong.

**Why**
"Resistance is what decides whether it feels like riding outside" (commenter plus2link). The world is the display; the trainer is the physics.

### Phase 3: Write FTMS correctly (commenter's correction, not the author's)

**Do**
1. Write grade to the Control Point characteristic (**0x2AD9**).
2. Prefer **Set Indoor Bike Simulation Parameters (0x11)** over **Set Target Resistance (0x04)** for gradient riding: "given grade, Crr and Cw the trainer works out the brake force itself, so weight and speed change the effort the way they do on a real climb." (plus2link, quoted).
3. Low-pass the gradient over a few hundred metres, and send it slightly ahead of the visual slope.

**Check**
- The catch (plus2link, quoted): "most trainers apply simulation parameters on their own cycle, roughly once a second, with an internal ramp. Send a grade sampled straight off the tile mesh and it lands about a second late, which reads as pedalling through treacle."

**Why**
The trainer is not a dumb brake: given grade, rolling resistance (Crr), and air resistance (Cw), it computes the brake force itself. And the trainer's ~1 Hz apply cycle plus internal ramp is a latency to design around: the gradient sent has to be the one the rider is about to hit.

### Phase 4: Ship one codebase to browser, Windows, and Android

**Do**
1. Keep a single TypeScript codebase for browser, Windows (Electron), and Android (Capacitor); only the Bluetooth layer differs per platform.
2. Add automatic quality levels that lower the graphics when frames drop.

**Check**
- The same ride must run on all three targets with only the Bluetooth layer changing. On a phone, the quality scaler must engage before the frame rate collapses; the scaler order (view distance vs tile resolution) is an open question from the comments, to be decided deliberately and recorded.

**Why**
Three platforms from one codebase is what makes a side project shippable. The radio stack is the only honest platform difference.

### Phase 5: Test the physics like a product

**Do**
1. Hold about 1,400 automated tests covering physics, gears, and limits.

**Check**
- A physics change must break a test before it breaks a ride.

**Why**
A trainer that lies about resistance is worse than no trainer. Automated tests are what let the author change the world without re-testing every gradient by hand.

### The human method, distilled
1. **Real data in, tiles out:** elevation tiles are the world; 60 km is the feature.
2. **The trainer computes, you describe:** send grade, let the trainer work out the brake force.
3. **Design around the radio's latency:** low-pass the gradient and send it ahead.
4. **One codebase, one radio layer.**
5. **Tests are the product.**

Open questions: LOD seam blending; quality-scaler order on phones; trees/greenery source (Loose-Grab-848, unanswered); AI disclosure — "What Claude workflow do you have? Should def disclose you are using ai. 1400 'tests' is a dead giveaway haha" (Brave-History-6502), unanswered in the thread as retrieved; not established either way here.

**Depth status:** PARTIAL (author's full post text + 4 comments; no frame review of the native clip; FTMS details from a commenter, labelled as such).

Skill: `engine-runtime/threejs-terrain-tiles-ftms-trainer` (new).

## 3. "I'm a Pathfinder tabletop game master, not a programmer. AI is helping me build my dream tabletop tactics game: My actual workflow. (930 hours in 7 months)" (CrusherEAGLE)

Source: https://www.reddit.com/r/aigamedev/comments/1ydy11g/ | r/aigamedev post 1ydy11g (score 106, 34 comments) | native Reddit clip

Tools used: Claude (map/code iteration); Pixellab.ai (pixel art). Game: The Shattered Isles, a turn-based tactics game on Pathfinder 2e rules (three actions, Multiple Attack Penalty, four degrees of success, flanking, reactions). Fully controller / Steam Deck compatible. 930 hours in 7 months.

This audit reconstructs the exact workflow shown in the video, step by step, so another agent can follow the same process. Every phase has three parts: **Do** (the action), **Check** (how the human verifies it), and **Why** (the principle). The video's core method is: a non-programmer drives Claude through multiple revisions per map, and buys pixel art from a generator instead of drawing it.

### Phase 1: Build maps with Claude through multiple revisions

**Do**
1. "I have claude start them with multiple revisions on my end. I fine-tune and edit things that I don't like and make multiple iterations." (CrusherEAGLE, quoted). [Inference: "them" is the maps, from the question "Do you make each level with a map editor? Or does Claude do it for you?"]
2. So far: "i only have like 6 maps so far" (CrusherEAGLE, quoted) — 930 hours in 7 months for 6 maps.

**Check**
- The creator's own efficiency complaint is the check: "Tbh, i wish it was more efficient" — the loop works but is slow, roughly 155 hours per map at the current pace. [Inference: 930 hours / 6 maps.]

**Why**
A non-programmer's leverage is revision, not code: Claude drafts, the human (a Pathfinder GM with 1,000+ sessions run) judges the result against rules knowledge and iterates. The bottleneck is iteration count, not coding ability.

### Phase 2: Source pixel art from Pixellab.ai

**Do**
1. Pixel art comes from Pixellab.ai: "Pixel art from pixalab" / "No, I used [Pixellab.ai](http://Pixellab.ai)" (CrusherEAGLE, quoted, spelling as written).
2. Creator's judgement on the style choice: "Yeah, pixel graphics is probably the least sloppy looking stuff out there imo" (CrusherEAGLE, quoted).

**Check**
- The combat log is clickable for more details (CrusherEAGLE, quoted) — UI feedback the community asked for is already in.

**Why**
Pixel art is the forgiving style for AI-assisted art: at low resolution, generator artefacts read as pixels rather than mistakes. That is the same reason the creator picked it, in their own words.

### Phase 3: Keep the rules faithful and the game playable

**Do**
1. Implement the full PF2e ruleset named in the post: three actions, Multiple Attack Penalty, four degrees of success, flanking, reactions.
2. Ship controller / Steam Deck compatible from the start.

**Check**
- Community rules feedback is already shaping the design: trash enemies with the same initiative should move at the same time; daily-spell auto-buffer; turn off dice cubes; character dolls (Owlcat-style) if not planned. (Commenter Kiriima; creator has not confirmed which are adopted.)

**Why**
A tabletop GM's credibility is rules fidelity: the audience is PF2e players who will notice a wrong degree of success. The workflow's value is that the domain expert (the GM) stays in the loop while the AI does the implementation.

### The human method, distilled
1. **Revise, don't code:** Claude drafts, the human fine-tunes and edits, multiple iterations per map.
2. **Pick the forgiving style:** pixel art hides generator sloppiness.
3. **Rules knowledge is the moat:** 1,000+ PF2e sessions run is what lets a non-programmer judge the output.

**Depth status:** DEPTH-LIMITED. The full post text could not be retrieved this run (Arctic Shift returns HTTP 422 for r/aigamedev; PullPush returns HTTP 429 after two attempts with a 45-second breather; old.reddit.com JSON is policy-blocked for browser.open). The audit is built from the 300-character scan snippet, the title, and 34 retrieved comments. A media download would not add the post text; only a working Arctic Shift / PullPush read (or the author re-posting) would reach FULL. No skill: the workflow is thin (3 phases from comments only) and the depth-calibration gate bars padding it into `skills/`.

## 4. "Our demo build went from 3.9 GB to 896 MB. Almost all of it was Addressables groups and build-time texture sizes" (Fun_Tomorrow_5283)

Source: https://www.reddit.com/r/unity/comments/1ycrljw/ | r/unity post 1ycrljw (score 38, up from 25 yesterday) | native Reddit clip

Tools used: Unity; Addressables groups; a build script that applies texture importer overrides before the demo build and restores them afterwards. UI atlases untouched. No Unity or Addressables versions stated.

**Re-scan note:** this is the same post audited on 2026-12-05 (audit 4 there), re-surfaced in the overlapping 2-day window. The skill already exists in full (`engine-runtime/unity-addressables-demo-trim-texture-budget`), including the commenter's fix (dump original importer settings to JSON first, restore inside a `finally` block, plus a menu-item recovery for hard crashes). No new evidence this run except the score (25 → 38). Comments could not be re-retrieved this run (Arctic Shift HTTP 422 for this post; the 2026-12-05 skill already holds the one retrieved comment).

This audit reconstructs the exact workflow, step by step. Every phase has three parts: **Do**, **Check**, and **Why**. The core method is: exclude by reachability, spend resolution where the screen is, and let the build script own the shrink.

### Phase 1: Exclude unreachable tier prefabs (3.9 GB to 2.68 GB)

**Do**
1. "The demo stops at upgrade tier 4, so every tier prefab above that moved to a separate Addressables group that the demo build leaves out."

**Check**
- The demo still contains everything it can reach: tier 4 and below stay in.

**Why**
A demo that stops at tier 4 has no business shipping tier 5+ prefabs. An excluded Addressables group is a shipping decision, not a deletion.

### Phase 2: Exclude whole unreachable upgrade lines (2.68 GB to 2.28 GB)

**Do**
1. "Whole upgrade lines that can't be reached inside the demo went into the same excluded group."

**Check**
- Exclude by line, not by prefab: a reachable line with one missing prefab would break the demo.

**Why**
Excluding by line makes the cut complete; a leftover unreachable prefab is dead weight.

### Phase 3: Shrink the cast and the maps (2.28 GB to 1.05 GB)

**Do**
1. "The demo ships a smaller cast, so the other character prefabs got their own excluded group."
2. "In the same pass normal maps went to 512 and metallic/smoothness maps to 256."

**Check**
- Largest single cut (1.23 GB). Normal maps at 512, metallic/smoothness at 256. No before-sizes stated.

**Why**
Character prefabs are the heaviest single items after the tier content, and normal/metallic maps are the heaviest maps per pixel of visible return at demo scale.

### Phase 4: Shrink base colour, keep a 2048 whitelist (1.05 GB to 896 MB)

**Do**
1. "Base colour maps on the tier models went to 1024."
2. "A short whitelist stays at 2048 (ground, walls, gate, the mill platform) because those fill the screen."

**Check**
- Whitelisted surfaces are the ones that fill the screen. No other surface is whitelisted.

**Why**
Resolution is spent where the screen is: a surface that fills the screen earns 2048, a tier model seen at a distance does not.

### Phase 5: Apply and restore overrides by build script, safely

**Do**
1. "The texture sizes are importer overrides that a build script applies right before the demo build and puts back afterwards, so the full game still builds at full resolution. UI atlases weren't touched."
2. The author's stated flaw: "if the build dies halfway you're left cleaning up by hand" — and the ask: "Is anyone doing per-build texture budgets in a cleaner way?" (The 2026-12-05 skill records the commenter's fix: JSON dump first, restore in `finally`, menu-item recovery for hard crashes.)

**Check**
- The full game still builds at full resolution after the demo build.

**Why**
Per-build budgets only work if the full-resolution source of truth survives the demo build.

### The human method, distilled
1. **Exclude by reachability, not by size.**
2. **Spend resolution where the screen is.**
3. **The build script owns the shrink.**
4. **Dump first, restore in `finally`.**

**Depth status:** PARTIAL (full post text; comments unretrievable this run; Unity/Addressables versions and script code not stated). Gap alert 1 applies (aegis P1 per-asset perf budgets). Skill already exists; no new skill this run.

## 5. "I built a motion design tool for Houdini" — KeyBox (SoftKeyLabs)

Source: https://www.reddit.com/r/Houdini/comments/1ydqpfn/ | r/Houdini post 1ydqpfn (score 20) | demo: https://www.youtube.com/watch?v=ibrS_P92YXI (55 s, 192 views)

Tools used: Houdini 20.0, 20.5, or 21+ (tested on Windows; Linux/macOS: contact the author before buying); KeyBox by SoftKeyLabs (paid, Gumroad; launch code `KEYLAUNCH` for 25% off this week; free trial coming soon). Works with MOPs. Licences: Indie (commercial work included) and Studio; all v1 updates free.

This audit reconstructs the exact workflow, step by step. Every phase has three parts: **Do**, **Check**, and **Why**. The core method is: choose the ease shape, apply it to the keys, chain the moves, never rebuild the same ease twice.

### Phase 1: Pick an ease from the palette and see it play

**Do**
1. Quick Ease: a palette of bezier ease shapes for any parameter or selected keys, live while the shot plays.
2. Storyboard frame 2 shows the Animation Editor with an easing curve and a viewport preview while the shot plays.

**Check**
- The move must play with the new ease immediately. If it reads wrong in motion, pick another shape instead of editing curve handles.

**Why**
Easing is judged in motion, not on the curve. The slowest part of motion design in Houdini is easing keys in the Animation Editor (description).

### Phase 2: Apply the ease as clean standard keys

**Do**
1. Apply the chosen ease. KeyBox writes the move as clean, standard Houdini keys you can keep editing.
2. Works on any float or integer parameter: each axis of a vector, solver settings. Undo works everywhere.

**Check**
- After applying, the keys must be ordinary Houdini keys: selectable, editable, undoable, and the scene must open and render without KeyBox installed.

**Why**
A tool that locks the scene to itself is a liability. Standard keys keep the scene editable by anyone.

### Phase 3: Reshape keys without breaking the ease

**Do**
1. Transform Keys: scale and slide keys in time and value around a pin; every ease keeps its shape.
2. Mirror & Invert: flip any ease in one click.
3. Ease Range: retime existing keys to a new start and end.

**Check**
- After a transform, the ease shape must be unchanged: same curve, new timing or value range.

**Why**
Hand-retiming an ease usually destroys it. Scaling and sliding around a pin keeps the shape while the timing moves.

### Phase 4: Chain moves on one timeline and reuse them

**Do**
1. Track View: chain moves on one timeline, add holds, or keep things drifting.
2. Clips: save animation and reuse it on other nodes.
3. KeyBox Cam: a ready-to-animate camera rig.
4. The ease button sits on every Animation Editor, plus your own hotkey.

**Check**
- A chained sequence must play as one continuous move with holds where you put them; a saved Clip on another node must reproduce the move.

**Why**
Motion design is rarely one move: it is a chain of moves with holds between them. Clips turn finished motion into reusable assets.

### Phase 5: Learn it from the offline docs

**Do**
1. Read the offline docs inside Houdini: 48 short video clips.

**Check**
- The docs are inside Houdini and offline, so they are available without internet.

**Why**
A tool with 48 clips of docs is a tool the author expects people to learn in the app.

### The human method, distilled
1. **Audition, don't calculate.**
2. **Standard keys out.**
3. **Retiming preserves shape.**
4. **Save the move, not just the keys.**

Authorship note (creator's own words, thread): "I used AI as a coding assistant, but the design, the workflow and the months of testing in Houdini are mine." Thread scepticism exists ("'I built' is a strong word"; "You mean AI..."). Neither claim is verified here; judge the tool on the keys it writes.

**Depth status:** PARTIAL (full product description + 6 storyboard frames of the 55 s demo; no captions/transcript; ease shapes and parameter values on screen not legible at storyboard resolution).

Skill: `simulation-vfx/keybox-houdini-easing-tool` (new).

## 6. "FREE Local AI: Any Image to VECTOR - Baidu Unlimited SVG Guide" (Olivio Sarikas)

Source: https://www.youtube.com/watch?v=io09xKsBDQc | 479 s, 9,286 views, uploaded 2026-12-04

Tools used: ComfyUI with the ComfyUI-UnlimitedSVG custom node (Nynxz; node folder holds `integration.py` and `nodes.py`); Unlimited-SVG model (Baidu, MIT license); text encoder from Hugging Face `nynxz/Unlimited-SVG`; a vector editor; the vibe-coded "Image to SVG Converter" web UI (Potrace); ChatGPT.

This audit reconstructs the exact workflow, step by step. Every phase has three parts: **Do**, **Check**, and **Why**. The core method is: local model first, check the paths are really editable, fix the rough edges with a second tool instead of re-running the first one.

### Phase 1: Install the Unlimited-SVG node and model

**Do**
1. Download the single self-contained ComfyUI checkpoint (`unlimited_svg`, includes an embedded tokenizer, MIT license) from `nynxz/Unlimited-SVG` (frame 2).
2. Download the text encoder from Hugging Face `nynxz/Unlimited-SVG` and place it in `ComfyUI/models/text_encoders/`; load it with ComfyUI's stock loader — Unlimited-SVG is auto-detected from its weights (frame 2).
3. Alternative (frame 2): build `unlimited_svg_bf16.safetensors` yourself from the upstream `baidu/Unlimited-SVG` weights.
4. Install the node pack (`integration.py` + `nodes.py`, frame 4).

**Check**
- The checkpoint loads and the model is auto-detected from its weights. If not, the checkpoint or the text encoder is in the wrong place.

**Why**
Local and free: one checkpoint plus one text encoder, no cloud call, no per-image price.

### Phase 2: Convert an image to SVG in ComfyUI

**Do**
1. Feed an input image into the Unlimited-SVG workflow (description 2:03, "Workflow analysis and settings").
2. Run it and take the SVG output.

**Check**
- Open the SVG in a vector editor: frame 6 shows "Layer 1" with many `<Path>` and `<Compound Path>` entries. Real editable paths are the pass condition; an embedded raster inside an `.svg` wrapper is a fail.

**Why**
"Vector" that is secretly a bitmap is the failure mode this video guards against. Paths you can select, rename, and edit are the proof.

### Phase 3: Compare AI results and know where it struggles

**Do**
1. Compare the AI-generated results side by side (description 3:39).
2. Expect the weak spot the video names: "where it works great and where it still struggles."

**Check**
- Faces are the known weak spot (frame 10): "The face parts of the lion look completely pixelated somehow. This needs to be smoother."

**Why**
Judging the tool on its best case (a clean logo) hides the failure mode. The lion face is the honest test.

### Phase 4: Smooth pixelated faces with ChatGPT (Bezier reconstruction)

**Do**
1. Prompt ChatGPT with the rough SVG (frame 10, quoted): "The face parts of the lion look completely pixelated somehow. This needs to be smoother."
2. Take ChatGPT's rebuilt SVG: "Download the improved, smoother Lion SVG. I've manually reconstructed the facial features using smooth Bézier curves instead of relying on the pixel-based tracing." (frame 10, quoted).

**Check**
- ChatGPT's listed improvements (frame 10, quoted): "Smooth facial contours and muzzle. Clean, symmetrical eyes and ears. Smooth nose and whiskers. Sharper, intentional corners on the beard. Individually named paths and organized layer groups. The face is now fully editable, with significantly fewer control points, and can be scaled without pixelation. I've preserved the original mane and color palette."

**Why**
Re-tracing the same pixels would repeat the same pixelation. Rebuilding the face as Bézier curves is a different operation: fewer control points, named paths, a result that scales.

### Phase 5: Use the Potrace web UI as the second route

**Do**
1. Open the vibe-coded "Image to SVG Converter" web UI (frame 8): "Grab color separation + Potrace (the high quality method). Requires the local server." Status: "Server connected — ready to convert."
2. Drop an image in (PNG, JPG, etc.).
3. Set the controls (frame 8): Number of colors slider at **6**; Optional blur before quantizing.
4. Click "Convert to SVG", then "Download SVG" or "Copy SVG code". Preview shows Original vs SVG Result side by side (frame 8: coffee cup with steam, moon, stars).

**Check**
- The preview must show the SVG result next to the original. If small details are lost, raise the color count or add blur before quantizing and re-run.

**Why**
Potrace is the deterministic route: color separation plus tracing, no model. Right for flat logos and icons; wrong for photos with gradients. The two routes cover different inputs.

### The human method, distilled
1. **Local first, cloud never.**
2. **Check the paths, not the extension.**
3. **Fix the weak spot with a different operation.**
4. **Keep two routes:** AI model for organic images, Potrace for flat logos.

**Depth status:** PARTIAL (12 frames read firsthand from a media download + description with chapter timestamps; no captions/transcript; exact ComfyUI node settings beyond the frames not recoverable).

Skill: `ai-video/unlimited-svg-image-to-vector-comfyui` (new).

## 7. "Animated 3D Bar Chart Data Visualization with Geometry Nodes 📊 (Blender Tutorial)" (Ryan King Art)

Source: https://www.youtube.com/watch?v=LlOWIdSuL9I | 1,713 s, 4,152 views, uploaded 2026-12-04

Tools used: Blender 4.5.0 (Geometry Nodes, Shading workspace, Compositor, Cycles GPU Compute, frame-read from the status bar); data: World Population Review, "Total Population by Country 2026"; HDRI: Poly Haven "blue_photo_studio"; font: Google Fonts "Cantata One"; flag images from Pixabay (India, China, USA, Indonesia, Pakistan, Nigeria, Brazil). Render: Resolution X 2048 px (frame-read), 30 fps, PNG, Color Depth 16, timeline End 250.

This audit reconstructs the exact workflow, step by step. Every phase has three parts: **Do**, **Check**, and **Why**. The core method is: source real numbers, extrude by value, label every bar, render the chart like a scene.

### Phase 1: Source real population data

**Do**
1. Start from World Population Review's "Total Population by Country 2026" page (frame 0).
2. Take the ranked country totals as input. Bars labelled 1.476 (India), 1.412 (China), USA (frame 6).

**Check**
- The data source is a real population table, not invented numbers.

**Why**
The ranking is the contract for what the bar heights mean.

### Phase 2: Extrude the number labels with Geometry Nodes

**Do**
1. Geometry Nodes network (frame 2, frame-read): Mesh → **Extrude Mesh** (Faces, Top, Offset **0.200**, Individual checked) → **Transform Geometry** (Translation X **-1.11 m**, Y **-1.25 m**, Z 0; Rotation X **90°**; Scale 1.000) → **Join Geometry** → Group Output.
2. Viewport result: extruded 3D number text (".000" visible).

**Check**
- The numbers must read as solid extruded text in the viewport before any material work.

**Why**
Extruded labels live in the same 3D space as the bars, catching the same light. A flat overlay would float above the chart.

### Phase 3: Label each bar with its country name and flag

**Do**
1. Add a country-name text object per bar ("India", frame 4) and a flag image on a plane beneath it (India flag, frame 4).
2. Flag sources are Pixabay vectors (description).

**Check**
- Every bar carries its name above and its flag below: frame 6 shows "1.476 India" with the India flag and "1.412 China" with the China flag. [Inference: 1.476 / 1.412 are billions of people, matching the 2026 totals; the video never states the unit on screen in the frames reviewed.]

**Why**
A bar without a label is a rectangle. Name plus flag turns the extrusion into a chart a viewer can read without a legend.

### Phase 4: Shade the bars with Principled BSDF

**Do**
1. Principled BSDF per bar (frame 6, frame-read): Base Color per country (India yellow), Metallic **0.000**, Roughness **0.850**, IOR **1.500**, Alpha **1.000**, Thin Wall checked.
2. Keep bar colours distinct: India yellow, China red, USA blue (frames 8, 10).

**Check**
- The bars must read as separate solid colours at a glance (frame 8, front orthographic).

**Why**
Colour is the second encoding after height. Roughness 0.850 keeps the bars matte so the colour, not a specular highlight, carries the read.

### Phase 5: Animate the bars and render in Cycles

**Do**
1. Animate the bars rising (frame 8: front orthographic, bars mid-rise, timeline at frame 174 of 250).
2. Render with Cycles, Device GPU Compute (frame 10).
3. Finish in the Compositor (frame 10): Render Layers → Alpha Over nodes → Composite.

**Check**
- The finished frame must read as a chart: title on top, bars in the middle, names and flags at the base (frame 10).

**Why**
The compositor finish is what makes the render presentable: the chart is a scene, and the Alpha Over chain is how the render layers become the final image.

### The human method, distilled
1. **Real data in, ranked bars out.**
2. **Labels are geometry.**
3. **Colour is the second encoding.**
4. **Two numbers drive the extrusion:** Extrude Mesh Offset 0.200 and the Transform Geometry translation.

**Depth status:** PARTIAL (12 frames read firsthand from a media download + description; no captions/transcript; animation keyframe steps not recoverable).

Skill: `procgen-worlds/geometry-nodes-bar-chart-data-viz` (new variant of `blender-geometry-nodes-data-visualization`, which covers the census density-map extrusion from the same series).

## 8. "Godot 4 - PhysX5 - Volumetric Sky Atmosphere & Beta Release!" (Wild Ox Studios)

Source: https://www.youtube.com/watch?v=9ArOzwik5g0 | 1,633 s, 2,900 views, posted to r/godot as 1ydq65z (score 21) | also: https://github.com/uno1982/godot/tree/feature/physx5-module, example project https://github.com/uno1982/godot-physx-example, Godot proposal discussion https://github.com/godotengine/godot-proposals/discussions/15471

Tools used: Godot 4 with the PhysX5 module (Wild Ox Studios, beta); new Atmosphere sky class with volumetric clouds. No Godot version, parameter values, or setup steps stated in the evidence reviewed.

This audit reconstructs the exact workflow shown in the video, step by step, so another agent can follow the same process. Every phase has three parts: **Do** (the action), **Check** (how the human verifies it), and **Why** (the principle). The video's core method is: a hardware-agnostic PhysX5 module plus a volumetric sky, shown on a test scene.

### Phase 1: Get the module (beta)

**Do**
1. Take the source branch: https://github.com/uno1982/godot/tree/feature/physx5-module.
2. Take the example project: https://github.com/uno1982/godot-physx-example.
3. Note the claim (description): "PHYSX5 & PXTGI IS HARDWARE AGNOSTIC!" — non-NVIDIA GPU support is the headline of this beta release.

**Check**
- The module is a beta release, not a stable release. The example project is the check that it builds and runs before it is adopted anywhere.

**Why**
A physics module is infrastructure: the example project is the proof it works before any game depends on it.

### Phase 2: See the Atmosphere sky class on the test scene

**Do**
1. Load the test scene (storyboard frames 3, 6, 9): the same scene with red/green walls and a white ground, first under a flat sky, then under volumetric clouds, then as a mountain vista with sun and clouds.
2. The new Atmosphere sky class provides the volumetric sky and clouds (description: "Going over the new Atmosphere sky class in the Module").

**Check**
- The before/after on the same test scene is the check: flat sky vs volumetric clouds over identical geometry. If the clouds do not change the read of the scene, the sky class is not doing its job.

**Why**
A sky is judged against the same scene, not against a different one. The test scene exists so the sky can be compared, not admired.

### The human method, distilled
1. **Beta means example project first:** build and run the example before adopting.
2. **Judge a sky on the same scene:** before/after over identical geometry.

**Depth status:** DEPTH-LIMITED. No captions or transcript; 12 storyboard frames (low resolution) plus the description. No setup steps, parameter values, performance numbers, or PhysX5-vs-Jolt comparison are recoverable from the evidence reviewed, and none are invented. A media download with frame review would add the on-screen parameters and the demo's narration (transcription is a local-machine step); it would not add what the video never states. No skill: no extractable workflow beyond "get the beta branch, run the example, look at the sky."

## Scanned but not deep-analyzed (cap reached at 8)

- **"Godot Process material is so fun"** (r/godot 1ye2wx3, score 68, 6 comments): no selftext; comments are reactions only ("Please bless us with the knowledge of this godly art"). No extractable workflow. NO-TOOLING.
- **"First look at Relict Sol, my WIP RTS / tower defense in Godot"** (r/godot 1ydulzq, score 30): procedurally generated maps, augment cards, research/commander abilities carry over; mods flagged the post for AI-generated content (Rule 4). Showcase, no workflow. NO-TOOLING.
- **"Messing around with the shader nodes"** (r/blender 1ye0gfw, score 1984, 52 comments): star-bits shader, no selftext; one comment links a YouTube tutorial (https://youtu.be/TPy2bkf1iPI) that was not summarized (cap). Not analyzed.
- **"Sculpting a Superhero Bust in Blender (Full Tutorial)"** (Ryan King Art, 2:13:35, 144 views, uploaded 2026-12-06): in the YouTube window, not analyzed (cap + length). Noted for a future run.
- **"Real-time procedural planet in our own C++ engine – underwater, open ocean, coastline and sunset, ~60 fps on a RTX 5060 Ti"** (r/proceduralgeneration 1ibcap4m6k5i1, score 147, 86 comments): not analyzed (cap). Own C++ engine, no named DCC tools in the snippet.
- **"A Devonian pool diorama, drawn in Three.js"** (r/threejs 1ydxgf6, score 117): "Rendered offline, frame by frame, with real refraction through the glass-sided water. The animal models are from Tripo; the code was written with Claude Code." Tripo + Claude Code signal noted, not deep-analyzed (cap). The watchlist Tripo row was not re-annotated on this signal alone.
- **"The Maths Behind Face Morphing in 1991"** (r/vfx 1ycuw8h, YouTube xAFb4Mo5ElQ): history/educational, no workflow. Not analyzed.

## Per-repo have-vs-need tables

### Aegis (primary)

| Tool / stage | Found in | Status | Repo evidence | Recommendation |
|---|---|---|---|---|
| Raymarched pixel fire shader (Godot) | Audit 1 | NEED | No volumetric/fire shader stage in trellis-pipe; foundry is mesh-centric (`runtime/*`) | Watchlist: VFX reference for Aetheria cinematics, not a foundry stage |
| TrenchBroom + Blockbench level pipeline | Audit 1 | NEED | No level-authoring stage in the inventory | Skip: Aegis levels are not authored this way; note the surface-typing pattern (Phase 2) as a design reference |
| three.js elevation-tile terrain streaming + LOD blending | Audit 2 | NEED | No terrain streaming stage; LOD generation exists (`runtime/lods`) but is mesh LOD, not tile streaming | Watchlist: tile-streaming pattern if a large terrain ever enters scope |
| Web Bluetooth FTMS trainer control | Audit 2 | NEED | No hardware-input stage | Skip: not game-relevant except as a Bluetooth-input pattern |
| Claude + Pixellab.ai AI-assisted gamedev workflow | Audit 3 | PARTIAL | `intake/` concept-to-input generation exists; no AI pixel-art stage and no acceptance spec (P1 gap) | Watchlist: Pixellab.ai as a pixel-art source candidate, quality-gated by an acceptance spec that does not exist yet |
| Unity Addressables per-build texture budgets | Audit 4 | NEED | P1 gap: no per-asset performance budgets (tri counts, texel density, draw calls); fix artifact FIX PREPARED | Adopt now (as evidence): land the prepared `aegis-pipeline/perf-budgets.md` fix; the recipe is the worked example |
| KeyBox Houdini easing | Audit 5 | NEED | No Houdini stage in the foundry | Skip: no Houdini in the Aegis pipeline |
| Unlimited-SVG image-to-vector (ComfyUI) | Audit 6 | PARTIAL | `intake/` exists; no SVG/vector stage; ComfyUI custom-node wrapping is a WATCH row (ecosystem signal) | Watchlist: vector-art intake experiment; the node pack is the pattern to copy if intake ever takes vectors |
| Potrace Image-to-SVG web UI | Audit 6 | NEED | No vectorization stage | Watchlist: deterministic vectorization route, same experiment as above |
| Geometry Nodes data-viz bar chart | Audit 7 | NEED | No Geometry Nodes stage; `sprite2d/` render pipeline is the 2D-data route | Skip: data-viz is not a foundry stage; the extrusion pattern is a Blender reference only |
| PhysX5 Godot module + volumetric sky | Audit 8 | NEED | No Godot module stage; UE5 client lives in separate repo Aetheria | Skip: physics/sky choice belongs to the game repo, not the foundry |

### 2d3d

| Tool / stage | Found in | Status | Repo evidence | Recommendation |
|---|---|---|---|---|
| Raymarched pixel fire shader (Godot) | Audit 1 | PARTIAL | Shader infra exists (`shaders/projection.gdshaderinc`); no volumetric fire shader | Watchlist: VFX reference; the depth-carve + texel-density-match principles transfer to 2d3d's pixel look |
| TrenchBroom + Blockbench level pipeline | Audit 1 | NEED | No TrenchBroom/Blockbench stage; levels are projection-painted (`pipeline/reference/`) | Skip: different authoring route |
| three.js elevation-tile terrain streaming | Audit 2 | NEED | No terrain streaming; 2d3d is a side-scroller with authored levels | Skip |
| Claude + Pixellab.ai workflow | Audit 3 | PARTIAL | `pipeline/pixelize` + asset installer with manifest/provenance exist; AI pixel-art generation is not a stage; art bible gap (P1) still open | Backlog: Pixellab.ai as a pixel-art source candidate, gated by the written art bible (roadmap rec 2) |
| Unity Addressables texture budgets | Audit 4 | NEED | No per-build texture budgets; QA gates exist (`qa/`) but no texture-budget gate | Backlog: the whitelist-by-screen-coverage rule ports to 2d3d's sprite budgets |
| KeyBox Houdini easing | Audit 5 | NEED | No Houdini stage | Skip |
| Unlimited-SVG image-to-vector | Audit 6 | PARTIAL | `pipeline/image_client.py` + pixelize exist; no vector stage | Backlog: vector-art intake experiment (logos/UI art → SVG → pixelize); SVG is a cleaner source than raster for pixelization |
| Geometry Nodes data-viz bar chart | Audit 7 | NEED | No Geometry Nodes stage; procedural textures exist (`pipeline/proc/make_textures.py`) | Skip: data-viz is not a 2d3d stage |
| PhysX5 Godot module | Audit 8 | NEED | Jolt physics is the locked physics (Godot 4.7.2, Mobile renderer); PhysX5 is an alternative module | Skip: Jolt is locked; note the volumetric-sky Atmosphere class as a sky reference only |

### Desktop City

| Tool / stage | Found in | Status | Repo evidence | Recommendation |
|---|---|---|---|---|
| Raymarched pixel fire shader | Audit 1 | NEED | No fire/VFX shader stage; sprites are the presentation | Skip: cozy city-builder has no explosion VFX need |
| three.js elevation-tile terrain streaming + LOD blending | Audit 2 | PARTIAL | Procedural authoring exists (`tools/procedural_art.py`, `tools/city_*`); no real-elevation tile streaming, no 60 km view distance | Watchlist: tile-streaming + LOD-blend pattern for large-map rendering; the seam-blending question is the same one Desktop City will face |
| Claude + Pixellab.ai workflow | Audit 3 | PARTIAL | AI inputs optional (`tools/openai_key.py`, `tools/tripo_key.py`); no written acceptance spec per asset class (NEED) | Watchlist: same acceptance-spec gap as Aegis |
| Unity Addressables texture budgets | Audit 4 | PARTIAL | Sprite contract + decoded-memory bounds exist (`data/asset_standards.json`, PRD 17.2); no per-build texture-budget concept (Godot, not Unity) | Backlog: the whitelist-by-screen-coverage rule ports to sprite texture-page budgets |
| KeyBox Houdini easing | Audit 5 | NEED | No Houdini stage; headless Blender sprite render is the path | Skip |
| Unlimited-SVG image-to-vector | Audit 6 | NEED | No vector stage; Blender sprite path is the source | Watchlist: UI/logo art vectorization candidate |
| Geometry Nodes data-viz bar chart | Audit 7 | PARTIAL | Headless Blender sprite render exists (`tools/gen_iso_sprites.py`); no Geometry Nodes data-viz stage | Watchlist: GeoNodes extrusion as a Blender-side technique reference for procedural props |
| PhysX5 Godot module + volumetric sky | Audit 8 | NEED | Godot 4.7.2, no PhysX5; no volumetric sky stage | Watchlist: sky/atmosphere reference for the city view |

### Solarempire

| Tool / stage | Found in | Status | Repo evidence | Recommendation |
|---|---|---|---|---|
| Raymarched pixel fire shader | Audit 1 | NEED | No fire shader stage; pipeline is mesh-focused | Skip |
| three.js elevation-tile terrain streaming | Audit 2 | PARTIAL | LOD0-LOD3 GLBs + HLOD proxy exist per asset; no terrain tile streaming | Watchlist: LOD discipline transfers; tile streaming does not apply to spacecraft |
| Claude + Pixellab.ai workflow | Audit 3 | NEED | No AI pixel-art stage; concept PNG is visual authority | Skip: pixel art is not a Solarempire input |
| Unity Addressables texture budgets | Audit 4 | PARTIAL | Per-class export profiles exist; 1024 hull texture cap is an oracle budget (ADR 0003: re-measure against a real Godot importer) | Backlog: the whitelist rule is evidence for re-measuring the oracle budgets with screen-coverage reasoning |
| KeyBox Houdini easing | Audit 5 | NEED | Blender stages, no Houdini | Skip |
| Unlimited-SVG image-to-vector | Audit 6 | NEED | No vector stage; concept PNG is visual authority | Watchlist: concept-art vectorization is a possible intake experiment, low priority |
| Geometry Nodes data-viz bar chart | Audit 7 | NEED | No Geometry Nodes stage | Skip |
| PhysX5 Godot module + volumetric sky | Audit 8 | NEED | No Godot project exists yet; export budgets are oracle budgets | Watchlist: physics/sky choice is open until the Godot project exists; the beta status means do not adopt now |

## Watchlist trending (corrected)

`bin/trend_watchlist.py` was run with all 18 extracted tool names. Its
token-overlap matcher (2 shared tokens = a match) annotated 86 rows as
"seen again 2026-12-06", including every ComfyUI row in the file on the
bare token "ComfyUI" and every Godot-shader row on "Godot"/"shader". That
is the known auto-match failure mode the watchlist itself documents
repeatedly ("auto-match was token overlap on ...; not a genuine
reappearance"). All 86 annotations were reverted; only the 2 genuine
reappearances below were re-applied with bracketed evidence. The script's
printed snippet is therefore NOT pasted verbatim; this corrected snippet
replaces it.

## Watchlist trending (corrected)
- ComfyUI custom nodes wrapping intake/ stages (first seen 2026-09-27, status WATCH; seen again 2026-09-27, 2026-09-28, 2026-10-02, 2026-10-05, 2026-10-16, 2026-10-21, 2026-10-22, 2026-10-23, 2026-10-27, 2026-10-28, 2026-10-29, 2026-11-03, 2026-11-12, 2026-11-13, 2026-11-17, 2026-11-18, 2026-11-30, 2026-12-06 [ecosystem signal only; Unlimited-SVG image-to-vector node pack (Nynxz) in the Olivio Sarikas video, not intake wrapping]) **TRENDING**
- Blender Geometry Nodes data-visualization extrusion (census density map) (first seen 2026-11-26, status WATCH; seen again 2026-11-30, 2026-12-01, 2026-12-06 [same creator and series; animated 3D bar chart of population by country, Extrude Mesh + Transform Geometry in Blender 4.5.0; bar-chart sibling of the census density map]) **TRENDING**

New watchlist rows appended (9): Unlimited-SVG (Baidu) + ComfyUI-UnlimitedSVG
node (Nynxz); Potrace Image-to-SVG Converter web UI (Olivio); Pixellab.ai;
KeyBox (SoftKeyLabs); Godot raymarched pixel fire shader (nklbdev);
Rideloom three.js elevation-tile terrain streaming + Web Bluetooth FTMS;
Unity Addressables per-build texture budgets; PhysX5 Godot module +
volumetric sky Atmosphere class (Wild Ox Studios); TrenchBroom + Blockbench
+ Godot FPS level pipeline (nklbdev).

Not genuine reappearances (script matched, reverted, no annotation): all
other ComfyUI rows (Scumble, Asset System, MiniMax H3 rows, Flux Klein,
YEDP, SelfLift, RefMod, RelayVSR, Qwen, H3MD, MOSS-Image, Soran't, Paint a
plate, Brennglas, Ripple, Continuity Studio, HyperFlash, etc. — none of
these tools appear in today's videos); all other Godot-shader rows
(procgen shader-window city, window + raindrop, compute-shader creature
brain, silk-boss VFX, fake frustum culling, noise sky, raymarched
jet-exhaust, SimpleGrassTextured, Item Box, face rig, stylized character,
post-process outline, biome-reactive weather, PSX water, frost windscreen,
leaf physics); Raup shell morphospace; GeoNodes flower / upright-billboard
/ voxel-remesh / hidden-geometry / glitch render / calculator rows;
Geometry Nodes 3D pie-chart row (the bar chart is a new sibling video, not
a re-show of the pie chart); per-frame geometry-clipmap rings (Rideloom
streams tiles — the opposite approach); three.ez/simplify-geometry + LOD
Editor (no evidence Rideloom uses it).

## Gap recommendations (highest-leverage NEEDs)

1. **Land the aegis perf-budget fix.** The Unity texture-budget recipe is
   the worked example the P1 gap was missing; the fix artifact
   (`aegis-pipeline/perf-budgets.md` + `.json`) is FIX PREPARED since
   2026-10-21. Next step: land it in the repo (waits on Ehsan reminting
   fine-grained GitHub tokens) and record the caps as texel-density
   targets, not bare resolutions.
2. **Try Unlimited-SVG as a 2d3d vector-art intake experiment.** Logos and
   UI art as SVG vectorize cleanly and pixelize from a cleaner source than
   raster. Next step: one test image through ComfyUI-UnlimitedSVG, check
   the `<Path>` output, pixelize it, and compare against the raster route.
3. **Take the Rideloom tile-streaming pattern to Desktop City's large-map
   rendering.** 60 km view distance with smooth LOD blending is the
   city-scale problem in miniature. Next step: answer the open seam-blend
   and scaler-order questions against Desktop City's own map before
   adopting anything.
4. **Use the raymarched-fire depth-carve principle as a 2d3d VFX
   reference.** Back-face volumes + depth-buffer carve-out + texel-density
   matching is directly applicable to 2d3d's pixel look. Next step: a
   prototype fire volume in a test scene, judged from inside the volume.
5. **Gate Pixellab.ai behind the 2d3d art bible.** Pixel art is the
   forgiving AI-art style, but without the written art bible (P1, roadmap
   rec 2) there is no "what good means" to judge it against. Next step:
   finish the art bible first; Pixellab.ai stays a candidate until then.

## Explicit non-goals (tools found but correctly skipped)

- **PhysX5 for 2d3d:** Jolt is the locked physics; an alternative physics
  module is not adopted on a beta announcement.
- **KeyBox for any repo without Houdini:** Aegis, 2d3d, Desktop City, and
  Solarempire have no Houdini stage; the easing discipline transfers, the
  tool does not.
- **FTMS trainer control as a game feature:** the trainer pattern is a
  Bluetooth-input reference only; no repo needs a bike trainer.
- **Sculpting-bust tutorial (Ryan King Art, 2:13:35):** character sculpting
  reference, no new technique extracted; held for a future run.
- **Face-morphing maths video (1991):** history/educational, no workflow.
- **Procedural planet (own C++ engine, ~60 fps on RTX 5060 Ti):** no named
  DCC tools in the snippet; held for a future run.

## Depth-escalation usage

- Downloads attempted: 2 (the pre-approved allowance). Succeeded: 2.
  Skipped: 0. Approval gates hit: 0.
  - `io09xKsBDQc` (Unlimited-SVG, 7:59): 13.3 MB, 720p, 12 s.
  - `LlOWIdSuL9I` (GeoNodes bar chart, 28:33): 39.4 MB, 720p, 19 s.
- No Whisper transcription was attempted (sandbox model-download ban;
  the model fetch would loop approval cards). All four YouTube videos have
  no captions, so their audits rest on descriptions plus frames read
  firsthand (12 high-res frames each for the two downloads; 12 and 6
  storyboard frames for PhysX5 and KeyBox).
- 1ydy11g (Pathfinder) is DEPTH-LIMITED for a different reason: the full
  post text is unobtainable this run, and a media download would not
  supply it.

## Run notes and failures

- YouTube scan first attempt failed on all 11 channels (SSL
  CERTIFICATE_VERIFY_FAILED); the sandbox egress CA in the yt-dlp venv's
  certifi bundle was stale (rotated; on-disk copies did not match the
  current fingerprint). Current CA appended from
  `/usr/local/share/ca-certificates/hatch-egress-ca.crt`; re-scan clean
  (3 videos, zero warnings). Source recovered, not down.
- Arctic Shift HTTP 422 for r/aigamedev full-post fetch (twice) and for
  r/unity comments on 1ycrljw; PullPush HTTP 429 twice for the aigamedev
  post. The 2026-12-05 skill already holds the 1ycrljw commenter's fix.
- `browser.open` is policy-blocked for old.reddit.com; the Arctic Shift /
  PullPush APIs were used instead. No live browser was used anywhere in
  this loop.
- `trend_watchlist.py` over-matched on token overlap (86 rows annotated);
  all reverted, 2 genuine re-applied with evidence notes. The script's
  printed snippet was not pasted verbatim; the corrected snippet above
  replaces it. Two pre-existing malformed watchlist rows (escaped/unescaped
  `|` in the "Seen in" cell, lines 134 and 222) were left as-is.
- The 2026-12-05 Unity skill already covers audit 4 in full; this run
  adds no new evidence to it beyond the score (25 → 38).

## skill_library artifacts

- New skills (5): `procgen-worlds/geometry-nodes-bar-chart-data-viz`,
  `ai-video/unlimited-svg-image-to-vector-comfyui`,
  `simulation-vfx/keybox-houdini-easing-tool`,
  `simulation-vfx/godot-raymarched-pixel-fire`,
  `engine-runtime/threejs-terrain-tiles-ftms-trainer`.
- No expansions: audit 4 re-scans a post already covered in full by
  `engine-runtime/unity-addressables-demo-trim-texture-budget` (2026-12-05).
- No skill for audits 3 (DEPTH-LIMITED, thin) and 8 (DEPTH-LIMITED, no
  extractable workflow): report only, per the depth-calibration gate.
- Report published to `docs/scout-reports/have-vs-need-2026-12-06.md`;
  watchlist rows synced to the repo mirror; `skills/README.md` grouped
  table and root README counts updated (346 → 351 skills).
