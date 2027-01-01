# Tooling watchlist

Index of every tool and stage the scout has seen. BACKLOGGED rows come first, then SKIPPED, then WATCH, ADOPTED and SUPERSEDED in first-seen order. Tool names are shortened here; the full name, source, parameters and reasoning are in the detail file named in the Detail column. Detail entries state price, version and roadmap claims as of their first-seen date unless a later reappearance updates them.

How to use it:
- Before adding a tool, check this index, then open the detail entry for any near-match. Short names hide real distinctions (Flux Klein 9B/4B is not FLUX 3 Klein; Krea 2 and MiniMax H3 rows are different workflows).
- The Note column gives the reason for BACKLOGGED rows; other rows carry a short distinguishing note only when the short name needs one, plus the two most recent genuine reappearance dates. Do not record false token-overlap matches, re-scans of the same post or pattern-only matches. `bin/trend_watchlist.py` matches the Tool column by token overlap and can hit many rows for one extracted tool: verify each match is genuine before keeping its seen-again tag, and delete the tag when it is not, without annotating why. Add every genuine reappearance to the detail entry; after the script runs, prune this index to the two most recent genuine dates per row. Keep this file under 40,000 bytes after the script rewrites its rows with spaces around the pipes, by shortening names and notes, never by deleting rows.
- Put a new BACKLOGGED row at the end of the BACKLOGGED block, a SKIPPED row after that block, and any other new row at the end of the table in first-seen order. When a status changes, move the row to the matching block and update the detail entry; never delete a row. Keep five columns, with no pipe characters inside cells. Status is WATCH, BACKLOGGED, ADOPTED, SUPERSEDED or SKIPPED.
- Entries first seen after 2026-12-12 go in a new detail file, D9, not D8. Name each new detail file for its first-seen date range, start the next one before it reaches 40,000 bytes, and list it under Detail Files with its entry count. Update that count when entries are added to it.

|Date|Tool / stage|Detail|Status|Note|
|---|---|---|---|---|
| 2026-09-27 | Auto-rig + animation retarget stage | D1 | BACKLOGGED | P1: audit-verified rig/retarget gap in trellis-pipe; recommend runtime/rig stage |
| 2026-09-27 | Procedural construction shader | D1 | BACKLOGGED | UE material functions first; foundry stage later |
| 2026-09-27 | Deterministic-vs-learned bot eval harness | D1 | BACKLOGGED | first real milestone candidate for the ai service |
| 2026-09-27 | Nano Banana-class image edit in intake/ | D1 | BACKLOGGED | define intake image stage as model-swappable; seen again 2026-11-21 |
| 2026-09-27 | MCP servers driving Blender/Unreal | D1 | BACKLOGGED | P2: spike Blender MCP behind review stage; agents iterate visually; seen again 2026-11-16; seen again 2026-11-26 |
| 2026-09-27 | Planer-class mesh refinement | D1 | BACKLOGGED | P1: fits between weld and qa in trellis-pipe |
| 2026-09-27 | Intelligent frame extraction w/ quality… | D1 | BACKLOGGED | front door if intake ever accepts video |
| 2026-09-27 | Mesh compression recipe | D1 | BACKLOGGED | P1: adopt as foundry output standard; answers perf-budget gap |
| 2026-09-27 | Virtual texturing w/ GPU feedback rendering | D1 | BACKLOGGED | pairs with mesh compression; only if scenes get large |
| 2026-09-27 | Agentic cinematic from game source | D1 | BACKLOGGED | validates MCP bet; review-stage cinematic artifact |
| 2026-09-28 | konte | D1 | BACKLOGGED | P1 acceptance-spec near-hit and P2 agentic-DCC prior art; wrap, never replace |
| 2026-09-28 | Tripo Smart Mesh P2.0 | D1 | BACKLOGGED | partial answer to P1 rig gap; clean 4-view turnaround required; seen again 2026-12-03 |
| 2026-10-03 | HBLink | D1 | BACKLOGGED | technique-transfer candidate for foundry caching |
| 2026-10-03 | comfyui-minimax-h3-studio | D1 | BACKLOGGED | SAM3 color-inversion character swap; describe the finished result |
| 2026-10-03 | Per-shot lock lists + 4-agent QC crew for… | D1 | BACKLOGGED | practice evidence for P1 acceptance-spec gap |
| 2026-10-05 | OmniChar/.char portable character format +… | D1 | BACKLOGGED | scored-identity template for P1 AI-vendor acceptance-spec gap; GPL-3.0 |
| 2026-10-07 | Constraint-driven "fake simulation" rigging | D2 | BACKLOGGED | manual fake cloth/jiggle at zero sim cost; does not fill P1 rig gap |
| 2026-10-09 | MiniMax H3 no-masking character-swap LoRA… | D2 | BACKLOGGED | no-masking swap LoRA, 6GB VRAM; seed-dependent, poor facial likeness; seen again 2026-11-08 |
| 2026-10-16 | RefMod | D2 | BACKLOGGED | identity without LoRA training; P1 acceptance-spec evidence; seen again 2026-11-05; seen again 2026-11-08 |
| 2026-10-23 | SyncTile MiniMax H3 single-trajectory… | D3 | BACKLOGGED | single-trajectory long video, no tile seams or clip chaining; seen again 2026-11-18 |
| 2026-10-25 | MiniMax H3 Chain Director V1.0 | D3 | BACKLOGGED | multi-segment Director node; identity/props drift across segments; seen again 2026-11-11 |
| 2026-10-27 | 2x2 storyboard-grid reference prompting for… | D3 | BACKLOGGED | grid reference beats prompt-only and first/last-frame for complex scenes |
| 2026-10-29 | MiniMax H3 Face Refiner workflow | D3 | BACKLOGGED | face isolation plus second sampling stage, 6GB VRAM |
| 2026-11-08 | h3-motion-transfer agent skill | D4 | BACKLOGGED | agentic-video pattern; compare with konte |
| 2026-11-09 | Gauntlet-Loop | D5 | BACKLOGGED | acceptance-record pattern for P1 AI-vendor acceptance-spec gap |
| 2026-11-10 | Bots-as-tests automated playtest | D5 | BACKLOGGED | 2d3d already has this; Aegis, Desktop City, Solarempire do not |
| 2026-11-11 | GEM-X markerless motion capture ->… | D5 | BACKLOGGED | P1 rig/retarget gap meaning-match; code not public |
| 2026-11-13 | triXope ComfyUI nodes for MiniMax H3… | D5 | BACKLOGGED | script-to-screen H3 automation; cross-shot context in one node; seen again 2026-11-14 |
| 2026-11-13 | three.ez/simplify-geometry + LOD Editor | D5 | BACKLOGGED | P1 per-asset perf-budget evidence: error-budget LOD thresholds; seen again 2026-11-14 |
| 2026-11-19 | H3MD multi-person character swap | D6 | BACKLOGGED | multi-person swap, SAM3.1 identity tracking; first seen at 0.5, 0.6 on 2026-11-23; seen again 2026-11-23 |
| 2026-09-30 | LoL model ripping pipeline | D1 | SKIPPED | IP-sensitive; conversion pattern noted, not adoptable |
| 2026-09-27 | Seed-generated texture-LOD pyramid | D1 | WATCH |  |
| 2026-09-27 | ComfyUI custom nodes wrapping intake/ stages | D1 | WATCH | ecosystem signal only; not intake wrapping |
| 2026-09-27 | AI video generation | D1 | WATCH | MiniMax H3 ecosystem; revisit when a trailer is needed; seen again 2026-12-08; seen again 2026-12-09 |
| 2026-09-27 | Shader-driven skyline fill | D1 | WATCH |  |
| 2026-09-27 | Gaussian Splatting preview in review… | D1 | WATCH |  |
| 2026-09-27 | SAM background removal for scan cleanup | D1 | WATCH | seen again 2026-11-17; seen again 2026-11-18 |
| 2026-09-27 | Houdini Engine queued SaaS pattern | D1 | WATCH |  |
| 2026-09-27 | Non-manifold weld fix for surface-nets… | D1 | WATCH |  |
| 2026-09-27 | Obi Physics | D1 | WATCH |  |
| 2026-09-27 | Squishy Volumes | D1 | WATCH |  |
| 2026-09-27 | Facepunch.Steamworks + interpolation… | D1 | WATCH |  |
| 2026-09-27 | Procedural ribbon cables | D1 | WATCH |  |
| 2026-09-27 | Tideglass.app target-driven real-time GPU… | D1 | WATCH |  |
| 2026-09-27 | Light Wrangler Blender add-on | D1 | WATCH |  |
| 2026-09-27 | SPH fracture/contact modeling | D1 | WATCH |  |
| 2026-09-28 | SYF Motion Blur Pro | D1 | WATCH |  |
| 2026-09-28 | UE 5.8 Media Framework video-in-materials +… | D1 | WATCH |  |
| 2026-09-28 | Codex CLI driving Blender via MCP | D1 | WATCH |  |
| 2026-09-28 | GPT Astra | D1 | WATCH | seen again 2026-10-04 |
| 2026-09-28 | dream-loop | D1 | WATCH |  |
| 2026-09-28 | GrandpaCAD | D1 | WATCH |  |
| 2026-09-28 | Nilo | D1 | WATCH |  |
| 2026-09-30 | Pixel Era 3.4 | D1 | WATCH |  |
| 2026-09-30 | Scumble | D1 | WATCH |  |
| 2026-09-30 | PopcornFX stylized laser VFX | D1 | WATCH |  |
| 2026-09-30 | Houdini 2D-Pyro-advected particle sim +… | D1 | WATCH |  |
| 2026-09-30 | Rigify manual character rigging | D1 | WATCH |  |
| 2026-09-30 | TreeSculpt | D1 | WATCH |  |
| 2026-10-01 | ComfyUI native Asset System | D1 | WATCH |  |
| 2026-10-01 | Mass Battle | D1 | WATCH |  |
| 2026-10-01 | VDB-proxy collider simplification for… | D1 | WATCH |  |
| 2026-10-01 | All-math procedural creature generation +… | D1 | WATCH | seen again 2026-10-04; seen again 2026-10-14 |
| 2026-10-02 | TouchDesigner POPs GPU XPBD softbody | D1 | WATCH | seen again 2026-10-03 |
| 2026-10-02 | Surface-turbulence wave-detail pass | D1 | WATCH |  |
| 2026-10-02 | UE5.8 Substrate stylized material pattern | D1 | WATCH |  |
| 2026-10-02 | Viggle motion transfer | D1 | WATCH | seen again 2026-11-17; seen again 2026-12-04 |
| 2026-10-03 | Pocket AI + Tensor Master | D1 | WATCH |  |
| 2026-10-03 | Genjutsu | D1 | WATCH |  |
| 2026-10-04 | Godot 4.5 .NET procedural creature pipeline | D1 | WATCH |  |
| 2026-10-04 | Raup shell morphospace | D1 | WATCH |  |
| 2026-10-04 | StyleGAN3-trained shell morphospace | D1 | WATCH |  |
| 2026-10-04 | EmberGen real-time volumetric… | D1 | WATCH |  |
| 2026-10-05 | Marigold V2 single-photo depth estimation | D1 | WATCH |  |
| 2026-10-05 | Flux klein 9B/4B distilled variants +… | D1 | WATCH | not FLUX 3 Klein; seen again 2026-11-25 |
| 2026-10-05 | YEDP Action Director | D1 | WATCH |  |
| 2026-10-05 | Hillaire LUT-based atmosphere rendering | D1 | WATCH |  |
| 2026-10-05 | One-seed asset-less procedural game… | D1 | WATCH |  |
| 2026-10-05 | Ink Fauna sumi-e procedural creature system | D1 | WATCH |  |
| 2026-10-06 | Blender + After Effects + DaVinci Resolve… | D2 | WATCH |  |
| 2026-10-07 | Hand-painted stylized character texturing | D2 | WATCH | seen again 2026-10-30 |
| 2026-10-08 | SelfLift dual sampling + Color Transfer… | D2 | WATCH |  |
| 2026-10-08 | LayerProcGen open framework + fast erosion… | D2 | WATCH |  |
| 2026-10-08 | GPU Instancer Pro + Microsplat + Amplify… | D2 | WATCH |  |
| 2026-10-08 | TOPs wedge parameter sweeps for FX breakage… | D2 | WATCH |  |
| 2026-10-08 | Glue-constraint net/tear FX | D2 | WATCH |  |
| 2026-10-08 | Labeled breakdown-panel VFX reels + 100GB+… | D2 | WATCH |  |
| 2026-10-08 | Fake animated tire marks | D2 | WATCH |  |
| 2026-10-09 | Houdini procedural multi-row pave solver | D2 | WATCH |  |
| 2026-10-09 | Pebblecrete exposed-aggregate shader recipe | D2 | WATCH |  |
| 2026-10-09 | Procedural galaxy generator | D2 | WATCH | seen again 2026-10-13 |
| 2026-10-09 | Ultrapolis Godot procgen city + documented… | D2 | WATCH |  |
| 2026-10-09 | Photoshop hand-drawn foliage alpha cards | D2 | WATCH |  |
| 2026-10-09 | wan2gp low-VRAM video-gen wrapper | D2 | WATCH |  |
| 2026-10-09 | LTX 2.5 low-VRAM video tier | D2 | WATCH | seen again 2026-12-01 |
| 2026-10-09 | Qwen3VL-32B-minimax Q2.gguf CLIP for H3… | D2 | WATCH | seen again 2026-11-12 |
| 2026-10-11 | CodeFormer mouth restoration as avatar… | D2 | WATCH |  |
| 2026-10-11 | LatentSync 1.6 / HighSync lip-sync refiner… | D2 | WATCH |  |
| 2026-10-11 | AvatarForever long-video avatar pipeline | D2 | WATCH |  |
| 2026-10-11 | LongCat Avatar 1.5 | D2 | WATCH |  |
| 2026-10-11 | Talus diffusion terrain | D2 | WATCH |  |
| 2026-10-11 | Orogen + Infinite Diffusion terrain stack | D2 | WATCH |  |
| 2026-10-11 | Coupled thermodynamics + Box2D rigid bodies… | D2 | WATCH |  |
| 2026-10-11 | Billboard-canvas 1000px-brush pressure-test… | D2 | WATCH |  |
| 2026-10-12 | Substance Painter 3D-space blur filter | D2 | WATCH |  |
| 2026-10-12 | UE 5.8 Materials Masterclass Ch9… | D2 | WATCH |  |
| 2026-10-12 | Spirula 3DGS anti-floater recipe | D2 | WATCH |  |
|2026-10-12|Nomad Sculpt live link to Blender/PC apps|D2|WATCH||
| 2026-10-12 | Recursive branch spawner parameter-space… | D2 | WATCH |  |
| 2026-10-13 | Terrain-adaptive procedural settlement… | D2 | WATCH |  |
| 2026-10-13 | Seed-driven web pixel-creature generator | D2 | WATCH |  |
| 2026-10-13 | Kronos retiming plugin | D2 | WATCH |  |
| 2026-10-14 | Grid-constrained procedural forest scatter… | D2 | WATCH |  |
| 2026-10-14 | Miniature proxy map-gen rendered to 2D… | D2 | WATCH |  |
| 2026-10-14 | Houdini Vellum + COPs + Karma… | D2 | WATCH |  |
| 2026-10-15 | Godot 3D engine-ceiling inventory | D2 | WATCH |  |
| 2026-10-15 | Blender Geometry Nodes flower motion-design… | D2 | WATCH |  |
| 2026-10-16 | FLUX 3 Image Klein | D2 | WATCH | not Flux Klein 9B/4B; seen again 2026-11-25 |
| 2026-10-16 | WETA Bubble Solver in Blender | D2 | WATCH |  |
| 2026-10-16 | Hammer-inspired in-Godot mesh editor | D2 | WATCH |  |
| 2026-10-16 | Godot Movie Maker scripted re-shoot | D2 | WATCH |  |
| 2026-10-16 | Engine-decoupled rules library + JSON… | D2 | WATCH | seen again 2026-11-10 |
| 2026-10-16 | Godot tile-based flood/water sim | D2 | WATCH |  |
| 2026-10-17 | Scans Factory Barcelona… | D2 | WATCH |  |
| 2026-10-17 | Seeded deterministic browser sim | D2 | WATCH |  |
| 2026-10-18 | OctaneRender for Houdini | D2 | WATCH |  |
| 2026-10-19 | Midpoint-displacement + bezier-handle… | D2 | WATCH |  |
| 2026-10-19 | Real-time Kerr black-hole GR ray tracer in… | D2 | WATCH |  |
| 2026-10-19 | Single-file ASCII raymarched web game w/… | D2 | WATCH |  |
| 2026-10-19 | Cbirds C99 zero-dependency terminal flock… | D2 | WATCH |  |
| 2026-10-20 | Greenscreen plate production library | D2 | WATCH |  |
| 2026-10-20 | Phosphor-CRT code-drawn game visuals +… | D2 | WATCH |  |
| 2026-10-20 | Dynamic-target-point toon texture | D2 | WATCH | seen again 2026-10-27 |
| 2026-10-20 | Code-drawn 2D vector character portrait… | D2 | WATCH |  |
| 2026-10-21 | MOSS-Image | D2 | WATCH | seen again 2026-11-25; seen again 2026-11-27 |
| 2026-10-21 | UE 5.8 Chaos Flesh soft-body physics via… | D2 | WATCH |  |
| 2026-10-21 | Parametric sci-fi ship generator | D2 | WATCH |  |
| 2026-10-21 | ComfyUI 0.36 native loops recursion bug | D2 | WATCH |  |
| 2026-10-22 | Pixaroma FLUX 3 Klein 19-workflow pack | D3 | WATCH | seen again 2026-11-25 |
| 2026-10-22 | Z-Image Turbo realism pass | D3 | WATCH |  |
| 2026-10-22 | BFL prompt upsampler | D3 | WATCH |  |
| 2026-10-22 | Layout Boxes node | D3 | WATCH |  |
| 2026-10-22 | Arborea by Sweeper3D | D3 | WATCH |  |
| 2026-10-22 | Geometry Nodes upright-billboard flat-line… | D3 | WATCH |  |
| 2026-10-23 | Qwen Image Edit 2.1 in AI-video pipelines | D3 | WATCH | seen again 2026-12-04 |
| 2026-10-23 | Krea 2 image-to-video in AI music-video… | D3 | WATCH | seen again 2026-10-27 |
| 2026-10-23 | Corridor Key 2.0 | D3 | WATCH |  |
| 2026-10-23 | Unity DOTS fake-ragdoll crowd recipe | D3 | WATCH |  |
| 2026-10-23 | Houdini fabric/knitted-asset HDA | D3 | WATCH |  |
| 2026-10-24 | Reallusion Rigger HDA | D3 | WATCH |  |
| 2026-10-24 | MiniMax H3 Reference-to-Video character… | D3 | WATCH |  |
| 2026-10-24 | Swap LoRA + facerefine second stage, up to… | D3 | WATCH |  |
| 2026-10-24 | ComfyUI-MAINodes | D3 | WATCH |  |
| 2026-10-24 | Ring-world shader-curvature illusion | D3 | WATCH |  |
| 2026-10-24 | C++ branch-propagation tree generator | D3 | WATCH |  |
| 2026-10-24 | Houdini ocean creature-emergence shot | D3 | WATCH |  |
| 2026-10-25 | IllusionFX | D3 | WATCH | seen again 2026-12-09 |
| 2026-10-25 | Houdini crowd sim: archers vs 100 agents… | D3 | WATCH |  |
| 2026-10-25 | Zenith physically based lens flare node for… | D3 | WATCH |  |
| 2026-10-25 | realflare | D3 | WATCH |  |
| 2026-10-25 | Surface-constrained boids | D3 | WATCH |  |
| 2026-10-25 | FLIP sim with local viscosity changes +… | D3 | WATCH |  |
| 2026-10-25 | Blender inverted hull outline | D3 | WATCH | seen again 2026-10-26 |
| 2026-10-25 | Tiny Glade-inspired procedural cliffs | D3 | WATCH |  |
| 2026-10-26 | Blender voxel-remesh merged-geometry repair | D3 | WATCH | seen again 2026-12-24 |
| 2026-10-26 | Blender three-point lighting setup | D3 | WATCH |  |
| 2026-10-26 | Blender square-to-round shape | D3 | WATCH |  |
| 2026-10-26 | Blender Decimate Planar + Triangulate… | D3 | WATCH |  |
| 2026-10-26 | Blender hidden-geometry separation fix | D3 | WATCH |  |
| 2026-10-26 | Blender bevel tips | D3 | WATCH |  |
| 2026-10-26 | Blender shade-smooth smearing explained | D3 | WATCH |  |
| 2026-10-26 | Blender sub-D impossible-bevel workaround +… | D3 | WATCH |  |
| 2026-10-26 | Blender procedural hamburger-bun material +… | D3 | WATCH |  |
| 2026-10-27 | Aquaris GPU liquid simulation add-on for… | D3 | WATCH |  |
| 2026-10-27 | WebGPU Gaussian-splat portal system… | D3 | WATCH |  |
| 2026-10-27 | Automated AI documentary pipeline | D3 | WATCH |  |
| 2026-10-27 | Arduino sketch tree-walking interpreter +… | D3 | WATCH | seen again 2026-11-13 |
| 2026-10-28 | Freefield: Higgsfield rebuilt on ComfyUI | D3 | WATCH |  |
| 2026-10-28 | Godot 1M-agent ECS-style SoA crowd + GPU… | D3 | WATCH |  |
| 2026-10-28 | Godot procgen shader-window city | D3 | WATCH |  |
| 2026-10-28 | CyberVGA JIT software raytracer | D3 | WATCH |  |
| 2026-10-28 | MiniMax H3 native 3MP low-VRAM recipe | D3 | WATCH |  |
| 2026-10-28 | Godot window + raindrop shader | D3 | WATCH |  |
| 2026-10-28 | Blender creature animation to live… | D3 | WATCH |  |
| 2026-10-29 | Jet Studio | D3 | WATCH |  |
| 2026-10-29 | Despair physics | D3 | WATCH |  |
| 2026-10-29 | delirium-physics | D3 | WATCH |  |
| 2026-10-29 | Zironic H3-Optimizations custom node pack | D3 | WATCH |  |
| 2026-10-29 | MoGe-2 & SHARP single-image-to-GSPlat in… | D3 | WATCH |  |
| 2026-10-29 | FrameForge | D3 | WATCH |  |
| 2026-10-29 | SpAItial Echo-3 | D3 | WATCH |  |
| 2026-10-29 | Simulon Reality-Aware Rendering | D3 | WATCH |  |
| 2026-10-29 | Elysmere companion terrain web-app | D3 | WATCH |  |
| 2026-10-29 | three.js web-game asset diet | D3 | WATCH |  |
| 2026-10-29 | Godot compute-shader creature brain | D3 | WATCH |  |
| 2026-10-29 | MiniMax H3 toy-to-real transition | D3 | WATCH |  |
| 2026-10-30 | Per-frame rebuilt geometry-clipmap rings… | D4 | WATCH |  |
| 2026-10-30 | agentY | D4 | WATCH | seen again 2026-10-31 |
| 2026-10-30 | CityDiffusion2 | D4 | WATCH |  |
| 2026-10-30 | KeenFace | D4 | WATCH |  |
| 2026-10-30 | three.js environment perf recipe | D4 | WATCH |  |
| 2026-10-30 | Scalable Vector Shapes 2D | D4 | WATCH |  |
| 2026-10-31 | Crushform | D4 | WATCH |  |
| 2026-10-31 | ComfyUI Motion Previs Studio | D4 | WATCH |  |
| 2026-10-31 | Open-H3-Regenerate-2K ComfyUI wrapper | D4 | WATCH |  |
| 2026-10-31 | Opsis | D4 | WATCH |  |
| 2026-10-31 | ComfyUI-ldoi | D4 | WATCH |  |
| 2026-10-31 | Terrain3D v1.1.0 | D4 | ADOPTED | Valkyrie terrain system; v1.1.0 tessellation watch |
| 2026-10-31 | ZBrush Dynamesh-extract character workflow… | D4 | WATCH |  |
| 2026-10-31 | Generative Lexicon Press | D4 | WATCH |  |
| 2026-11-01 | material-painter | D4 | WATCH | seen again 2026-11-02 |
| 2026-11-01 | Exolune planet engine | D4 | WATCH |  |
| 2026-11-01 | Infinite Language Generator | D4 | WATCH |  |
| 2026-11-01 | LayerShop | D4 | WATCH | seen again 2026-11-25 |
| 2026-11-02 | INFINITRA | D4 | WATCH |  |
| 2026-11-02 | Godot silk-boss VFX | D4 | WATCH |  |
| 2026-11-02 | UE5 stable 3D pixel-art rendering plugin | D4 | WATCH |  |
| 2026-11-02 | Magic Studios | D4 | WATCH |  |
| 2026-11-02 | sprite_h3 | D4 | WATCH |  |
| 2026-11-02 | three.js sim/render split + instanced horde… | D4 | WATCH |  |
| 2026-11-02 | Cel Studio | D4 | WATCH |  |
| 2026-11-02 | Procedural marble sculpt material | D4 | WATCH |  |
| 2026-11-02 | Houdini knitted-fabric tutorial series | D4 | WATCH |  |
| 2026-11-03 | MeshletDrawingPipeline | D4 | WATCH | seen again 2026-11-04 |
| 2026-11-03 | EasyComfee V2 | D4 | WATCH |  |
| 2026-11-03 | IV Studio | D4 | WATCH | seen again 2026-11-04 |
| 2026-11-03 | Open-source ComfyUI video app with… | D4 | WATCH |  |
| 2026-11-03 | Tiny neural net replacing in-scattering in… | D4 | WATCH |  |
| 2026-11-03 | Godot fake frustum culling shader | D4 | WATCH |  |
| 2026-11-03 | MIDI fingering precalculation for robot… | D4 | WATCH | seen again 2026-11-04 |
| 2026-11-03 | Voronoi Distance-to-Edge + Noise… | D4 | WATCH |  |
| 2026-11-04 | Reshoot 4D | D4 | WATCH |  |
| 2026-11-04 | Rind | D4 | WATCH |  |
| 2026-11-04 | Hiraeth agentic game-dev process | D4 | WATCH |  |
| 2026-11-04 | Infinity Castle | D4 | WATCH |  |
| 2026-11-05 | FragmentsUnreal | D4 | WATCH |  |
| 2026-11-05 | ComfyUI-VFX-Suite | D4 | WATCH |  |
| 2026-11-05 | Pruna P-H3-Image | D4 | WATCH | seen again 2026-11-11 |
| 2026-11-05 | Custom-engine forest: CLOD virtual geometry… | D4 | WATCH |  |
| 2026-11-05 | meshoptimizer voxel generation for distant… | D4 | WATCH | seen again 2026-11-14 |
| 2026-11-06 | InstancedMesh2 + bone animation textures | D4 | WATCH |  |
| 2026-11-06 | Retrocrunch | D4 | WATCH |  |
| 2026-11-06 | Lens Optics | D4 | WATCH |  |
| 2026-11-06 | Godot 4 noise sky shader | D4 | WATCH |  |
| 2026-11-07 | Blender NodeMode | D4 | WATCH | seen again 2026-12-02 |
| 2026-11-07 | Fuobe | D4 | WATCH |  |
| 2026-11-07 | Godot raymarched jet-exhaust shader | D4 | WATCH |  |
| 2026-11-08 | Spark-H3 sparse attention for MiniMax H3 | D4 | WATCH |  |
| 2026-11-08 | Spectrum forecast caching for MiniMax H3 | D4 | WATCH |  |
| 2026-11-08 | TemporalWindow / SpatialTiles for MiniMax H3 | D4 | WATCH |  |
| 2026-11-08 | lightx2v Ref2VA turbo LoRAs for MiniMax H3 | D4 | WATCH |  |
| 2026-11-08 | Runtime procedural rig + skin generation in… | D4 | WATCH | seen again 2026-11-09 |
| 2026-11-08 | SimpleGrassTextured Godot grass base | D4 | WATCH |  |
| 2026-11-08 | gennai777 Godot VFX packs | D4 | WATCH |  |
| 2026-11-08 | Krea 2 image model | D4 | WATCH | seen again 2026-11-12 |
| 2026-11-08 | Fizgig local character-LoRA training | D4 | WATCH |  |
| 2026-11-09 | cosmo_tree_gen | D5 | WATCH | seen again 2026-11-19 |
| 2026-11-09 | ComfyUI Readable Node | D5 | WATCH |  |
| 2026-11-09 | Project Prales | D5 | WATCH |  |
| 2026-11-09 | Floaters | D5 | WATCH |  |
| 2026-11-09 | Warp Studio / Warp Puppet | D5 | WATCH |  |
| 2026-11-10 | VQField | D5 | WATCH |  |
| 2026-11-10 | PeerJS P2P co-op | D5 | WATCH |  |
| 2026-11-10 | Rapier physics | D5 | WATCH | seen again 2026-12-08; seen again 2026-12-11 |
| 2026-11-10 | Suno game-music direction | D5 | WATCH |  |
| 2026-11-10 | ElevenLabs SFX | D5 | WATCH |  |
| 2026-11-10 | Blockly to GLSL block editor | D5 | WATCH |  |
| 2026-11-10 | Three.js procedural aquarium | D5 | WATCH |  |
| 2026-11-10 | numpy plus VSCO 2 synthesized trailer score | D5 | WATCH |  |
| 2026-11-10 | Fable 5.2 steering | D5 | WATCH | seen again 2026-11-22; seen again 2026-12-11 |
| 2026-11-11 | RelayVSR | D5 | WATCH | seen again 2026-11-25; seen again 2026-12-05 |
| 2026-11-11 | MiniMax H3 Image | D5 | WATCH | seen again 2026-11-23; seen again 2026-11-27 |
| 2026-11-11 | patch.gg asset toolbox | D5 | WATCH |  |
| 2026-11-11 | HézFX muscle simulation tool | D5 | WATCH |  |
| 2026-11-11 | Epsilon symbolic math library for .NET +… | D5 | WATCH |  |
| 2026-11-11 | Claybound clay look | D5 | WATCH |  |
| 2026-11-11 | Godot transparent click-through diorama… | D5 | WATCH |  |
| 2026-11-12 | Fluid Forge | D5 | WATCH |  |
| 2026-11-12 | MiniMax H3 Singularity V2 | D5 | WATCH |  |
| 2026-11-12 | MiniMax H3 Add Guide long-form continuity | D5 | WATCH |  |
| 2026-11-12 | MiniMax H3 4-step anime recipe | D5 | WATCH |  |
| 2026-11-12 | H3 Image Pose Studio workflow | D5 | WATCH |  |
| 2026-11-12 | Procedural PNW forest stack | D5 | WATCH |  |
| 2026-11-12 | Vulkan Atencio particle neighbour search | D5 | WATCH |  |
| 2026-11-12 | Real-ESRGAN anime upscale | D5 | WATCH |  |
| 2026-11-13 | SPA Materials Baker V3.1 | D5 | WATCH |  |
| 2026-11-13 | Xogot Modeler | D5 | WATCH |  |
| 2026-11-13 | alterproduct.com soft-body sewing tool | D5 | WATCH | seen again 2026-12-02 |
| 2026-11-13 | PXLD DAWN | D5 | WATCH |  |
| 2026-11-13 | Niagara explosion render to sprite sheets… | D5 | WATCH |  |
| 2026-11-13 | Blender 5.3 Compositor and Effects tab | D5 | WATCH |  |
| 2026-11-14 | GrassPro | D5 | WATCH |  |
| 2026-11-14 | Godot cheap ground fog | D5 | WATCH |  |
| 2026-11-14 | Fibric | D5 | WATCH |  |
| 2026-11-14 | MiniMax H3 Fun-Controlnet-Union-2.0 | D5 | WATCH |  |
| 2026-11-14 | Godot Item Box shader + free eBook | D5 | WATCH |  |
| 2026-11-14 | Claude Code Opus 5.5 + Tripo P2 +… | D5 | WATCH |  |
| 2026-11-15 | bismith.dev | D5 | WATCH |  |
| 2026-11-15 | TumbleRig | D5 | WATCH |  |
| 2026-11-15 | Google Photorealistic 3D Tiles | D5 | WATCH |  |
| 2026-11-15 | Unreal Engine 5.9 WASM / WebGPU browser… | D5 | WATCH |  |
| 2026-11-15 | Domain-warped Voronoi province borders | D5 | WATCH |  |
| 2026-11-15 | Custom Vulkan atmosphere scattering | D5 | WATCH |  |
| 2026-11-15 | Meadow toolkit | D5 | WATCH |  |
| 2026-11-15 | KTT terrains + Megascans cliffs | D5 | WATCH |  |
| 2026-11-15 | Houdini Solaris lighting/scene assembly +… | D5 | WATCH |  |
| 2026-11-15 | SPOM | D5 | WATCH |  |
| 2026-11-15 | Flow-field NPC crowd navigation | D5 | WATCH |  |
| 2026-11-15 | Meshy AI 6 | D5 | WATCH | seen again 2026-11-20; seen again 2026-12-05 |
| 2026-11-16 | My Magic Asset Workshop | D5 | WATCH |  |
| 2026-11-16 | Density-map galaxy generation | D5 | WATCH |  |
| 2026-11-16 | Blender 5.3 light dispersion setting | D5 | WATCH |  |
| 2026-11-17 | surface3d | D6 | WATCH |  |
| 2026-11-17 | OpenTwin | D6 | WATCH |  |
| 2026-11-17 | Qwen-Image-2.1 | D6 | WATCH | seen again 2026-12-04; seen again 2026-12-09 |
| 2026-11-17 | Morphing bas-relief channel-baked lighting | D6 | WATCH |  |
| 2026-11-17 | Godot frame-budget perf recipe | D6 | WATCH |  |
| 2026-11-17 | Rust + raw WebGL2 tree simulator HDR stack | D6 | WATCH |  |
| 2026-11-18 | ZONOS3-Mini local voice cloning | D6 | WATCH |  |
| 2026-11-18 | FIBO 2 image model | D6 | WATCH |  |
| 2026-11-18 | Lightcraft Jetset | D6 | WATCH |  |
| 2026-11-18 | OSM → Blender Python → R3F low-poly map… | D6 | WATCH |  |
| 2026-11-18 | Mapillary → SAM 3.1 → Claude Haiku… | D6 | WATCH |  |
| 2026-11-18 | MiniMax H3 V2V temporal-window +… | D6 | WATCH |  |
| 2026-11-19 | karles22 | D6 | WATCH |  |
| 2026-11-19 | FaceRefine Plus v0.2.0 | D6 | WATCH |  |
| 2026-11-19 | Fumaris GPU Smoke | D6 | WATCH |  |
| 2026-11-19 | IGN LiDAR HD | D6 | WATCH |  |
| 2026-11-19 | Claude Fable 5.2 as Blender-Python 3D… | D6 | WATCH | seen again 2026-11-22; seen again 2026-12-11 |
| 2026-11-19 | Deterministic culture-driven world generator | D6 | WATCH |  |
| 2026-11-19 | SketchBlend | D6 | WATCH |  |
| 2026-11-20 | Botaniq Tree and Grass Library | D6 | WATCH |  |
| 2026-11-20 | Granola playtest-to-agent loop | D6 | WATCH |  |
| 2026-11-20 | Headless-Chrome self-playtest harness | D6 | WATCH |  |
| 2026-11-20 | Nubis3-style volumetric cloud painting in… | D6 | WATCH |  |
| 2026-11-20 | MiniMax H3-Image GGUF low-VRAM local run | D6 | WATCH | seen again 2026-11-27 |
| 2026-11-20 | Poly Haven base textures in scripted… | D6 | WATCH |  |
| 2026-11-21 | Meltbelt playtest-list loop | D6 | WATCH |  |
| 2026-11-21 | Adventure Time face rig plugin for Godot | D6 | WATCH |  |
| 2026-11-21 | Stylized Character Shader for Godot 4 | D6 | WATCH |  |
| 2026-11-21 | gitbonsai | D6 | WATCH |  |
| 2026-11-21 | MOSS-Image int8 + Ultimate SD Upscale… | D6 | WATCH |  |
| 2026-11-21 | Nano Banana Pro PBR texture-map conversion | D6 | WATCH |  |
| 2026-11-21 | MaterialWorks 2.0 texturing plugin for… | D6 | WATCH |  |
| 2026-11-21 | Blender glitch render: Store Named… | D6 | WATCH |  |
| 2026-11-21 | Claude AI as CC0 texture scout | D6 | WATCH |  |
| 2026-11-22 | Enso Engine | D6 | WATCH | seen again 2026-11-24 |
| 2026-11-22 | Unity per-frame dynamic mesh generation | D6 | WATCH |  |
| 2026-11-22 | Godot post-process outline shader | D6 | WATCH | seen again 2026-12-09 |
| 2026-11-22 | AusBoss ComfyUI H3 Image Generate + Edit… | D6 | WATCH |  |
| 2026-11-22 | three.js walkable shrine: instanced koi +… | D6 | WATCH |  |
| 2026-11-22 | Fable iPhone-photo room reconstruction | D6 | WATCH |  |
| 2026-11-22 | Blender corrective-bones rigging without… | D6 | WATCH |  |
| 2026-11-23 | Godot geometry-wrapping fake-tension rappel… | D6 | WATCH |  |
| 2026-11-23 | Super Rope Godot plugin v1.2.0 | D6 | WATCH |  |
| 2026-11-23 | Godot biome-reactive procedural weather | D6 | WATCH |  |
| 2026-11-23 | Unity planet database + Burst CPU mesh… | D6 | WATCH |  |
| 2026-11-23 | Claude Code agent-office visualisation | D6 | WATCH |  |
| 2026-11-23 | Open-source Substance Painter alternatives | D6 | WATCH |  |
| 2026-11-24 | Author-built Godot stylized grass system | D6 | WATCH |  |
| 2026-11-24 | Wipeable frost windscreen shader | D6 | WATCH |  |
| 2026-11-24 | Niagara-like Godot particle plugin | D6 | WATCH |  |
| 2026-11-24 | Foldvalley paper-card hinge animation | D6 | WATCH |  |
| 2026-11-24 | Godot multi-ray brush tire | D6 | WATCH |  |
| 2026-11-24 | Godot 3.6 leaf physics | D6 | WATCH |  |
| 2026-11-24 | Cupid3D for ComfyUI | D6 | WATCH | seen again 2026-11-25 |
| 2026-11-25 | Pixaroma seamless-pattern nodes | D6 | WATCH |  |
| 2026-11-25 | Krea 2 as seamless-pattern model | D6 | WATCH |  |
| 2026-11-25 | Z-Image Turbo as seamless-pattern/material… | D6 | WATCH |  |
| 2026-11-25 | MiniMax H3 HyperFlow 6GB workflow | D6 | WATCH | seen again 2026-11-30; seen again 2026-12-05 |
| 2026-11-25 | MOSS-Image Turbo LoRA | D6 | WATCH |  |
| 2026-11-25 | SAM 3.1 + RMBG 3.0 / BiRefNet / Lucida edge… | D6 | WATCH |  |
| 2026-11-25 | Unity rounded-box SDF UI shader with… | D6 | WATCH |  |
| 2026-11-25 | Per-blast stable-fluids smoke grid | D6 | WATCH |  |
| 2026-11-25 | DJV Studio | D6 | WATCH |  |
| 2026-11-25 | Astra 6.2 for Three.js scene building +… | D6 | WATCH |  |
| 2026-11-26 | Leveldot | D7 | WATCH |  |
| 2026-11-26 | Bevy/WGSL aurora curtain raymarch | D7 | WATCH |  |
| 2026-11-26 | Procedural race circuit generator v2 | D7 | WATCH |  |
| 2026-11-26 | H3MD Expression Studio | D7 | WATCH |  |
| 2026-11-26 | ToyXYZ RGBMocap | D7 | WATCH |  |
| 2026-11-26 | Kukkiri / Kiyo LTX mosaic-restoration LoRA | D7 | WATCH |  |
| 2026-11-26 | Godot engine-level octree + two-viewport… | D7 | WATCH |  |
| 2026-11-26 | Blender Geometry Nodes data-visualization… | D7 | WATCH |  |
| 2026-11-27 | PSX-style water shader | D7 | WATCH |  |
| 2026-11-27 | Trochoidal-wave procedural ocean | D7 | WATCH |  |
| 2026-11-27 | Story-driven procedural houses | D7 | WATCH |  |
| 2026-11-27 | Unity URP procedural planet near-surface… | D7 | WATCH |  |
| 2026-11-27 | FFDec | D7 | WATCH |  |
| 2026-11-28 | Flesh Dynamics | D7 | WATCH |  |
| 2026-11-28 | Godot 4.8 RC1 Trail3D + FogVolume… | D7 | WATCH |  |
| 2026-11-28 | Quaternius Universal Base Characters +… | D7 | WATCH | seen again 2026-12-05 |
| 2026-11-28 | Marvelous Designer cloth-detail stage in a… | D7 | WATCH |  |
| 2026-11-28 | Marmoset Toolbag baking in a ZBrush-to-game… | D7 | WATCH |  |
| 2026-11-28 | BH Tree Gen | D7 | WATCH |  |
| 2026-11-28 | Yedp-Face3D | D7 | WATCH |  |
| 2026-11-28 | Pre-cut destruction with Jolt physics sleep | D7 | WATCH |  |
| 2026-11-29 | Indian Truck rigged vehicle asset pack | D7 | WATCH |  |
| 2026-11-29 | TerraGen unified planet renderer | D7 | WATCH |  |
| 2026-11-29 | ParseGen recursive-descent room generation | D7 | WATCH |  |
| 2026-11-29 | Blender Batch Renamer naming cleanup | D7 | WATCH |  |
| 2026-11-29 | Hand-painted miniature texture projection… | D7 | WATCH |  |
| 2026-11-29 | Sound to Samples phoneme lip-sync | D7 | WATCH |  |
| 2026-11-29 | Animation-driven functional calculator | D7 | WATCH |  |
| 2026-11-29 | Unnamed mesh combiner pre-release breakage | D7 | WATCH |  |
| 2026-11-30 | Soran't | D7 | WATCH |  |
| 2026-11-30 | Paint a plate 1.12 | D7 | WATCH | seen again 2026-12-01 |
| 2026-11-30 | PI-H3 LoRA adapter for MiniMax H3 | D7 | WATCH | seen again 2026-12-05 |
| 2026-11-30 | Godot ray-marched SDF planets | D7 | WATCH |  |
| 2026-11-30 | Fable-Kawaii-3D-ThreeJS dataset | D7 | WATCH |  |
| 2026-11-30 | MiniMax Music 3 | D7 | WATCH |  |
| 2026-11-30 | SAM 3.1 tracking for character swaps | D7 | WATCH |  |
| 2026-11-30 | SeedVR2 upscale in ComfyUI Finish step | D7 | WATCH | seen again 2026-12-01 |
| 2026-11-30 | Vibe-coded custom ComfyUI frontend | D7 | WATCH |  |
| 2026-11-30 | Geometry Nodes 3D pie-chart data… | D7 | WATCH |  |
| 2026-12-01 | ThreeNative | D7 | WATCH |  |
| 2026-12-01 | Per-pixel vector-field parallax alternative | D7 | WATCH |  |
| 2026-12-01 | Infinite grid shader | D7 | WATCH |  |
| 2026-12-01 | Fractal kaleidoscope GLSL shader | D7 | WATCH |  |
| 2026-12-01 | Mage Escape 3D-to-2D character pipeline | D7 | WATCH |  |
| 2026-12-01 | MiniMax H3 i2v template workflow | D7 | WATCH |  |
| 2026-12-02 | Terrain3D water-path add-on | D7 | WATCH |  |
| 2026-12-02 | Brennglas | D7 | WATCH |  |
| 2026-12-02 | ComfyUI 4-workflow film/ad pre-production… | D7 | WATCH |  |
| 2026-12-02 | GoldSrc Character Controller | D7 | WATCH |  |
| 2026-12-02 | Alter Product ChatGPT plugin / MCP + Alter… | D7 | WATCH |  |
| 2026-12-02 | Isobloom Blender-to-Godot N64 platformer… | D7 | WATCH |  |
| 2026-12-03 | Uverse / Rust wgpu WGSL procedural wildlands | D7 | WATCH |  |
| 2026-12-03 | OpenFOAM compressible-flow to Blender… | D7 | WATCH |  |
| 2026-12-03 | miniMassif browser simulation world builder | D7 | WATCH |  |
| 2026-12-03 | Borrowed Matter single-photo collection… | D7 | WATCH |  |
| 2026-12-03 | Godot GDExtension deterministic flow-field… | D7 | WATCH |  |
| 2026-12-04 | Godot ebru marbling shader, ping-pong… | D7 | WATCH |  |
| 2026-12-04 | Planet forest meshlet/voxel LOD with VSM… | D7 | WATCH |  |
| 2026-12-04 | H3 Ripple edit-propagation video editor | D7 | WATCH |  |
| 2026-12-04 | Godot runic 3D pixel-art VFX, 3x3 grid +… | D7 | WATCH |  |
| 2026-12-04 | CD shader for Blender EEVEE | D7 | WATCH |  |
| 2026-12-04 | Massyf procedural rock tool, geology-layer… | D7 | WATCH |  |
| 2026-12-05 | H3 Continuity Studio v2.2 | D8 | WATCH |  |
| 2026-12-05 | Godot MultiMesh GPU-posed crowd +… | D8 | WATCH |  |
| 2026-12-05 | Unity Addressables demo-trim + per-build… | D8 | WATCH |  |
| 2026-12-05 | Mixamo animations fitted to a Meshy body… | D8 | WATCH |  |
| 2026-12-05 | Single-file 3D pose composer for ComfyUI… | D8 | WATCH |  |
| 2026-12-05 | HyperFlash ComfyUI long-video workflow | D8 | WATCH |  |
| 2026-12-05 | Gaussian-splat city renderer, CC0 scans to… | D8 | WATCH |  |
| 2026-12-05 | Godot open-world forest faking: LOD tiers +… | D8 | WATCH |  |
| 2026-12-06 | Unlimited-SVG | D8 | WATCH |  |
| 2026-12-06 | Potrace Image-to-SVG Converter web UI | D8 | WATCH |  |
| 2026-12-06 | Pixellab.ai | D8 | WATCH |  |
| 2026-12-06 | KeyBox | D8 | WATCH |  |
| 2026-12-06 | Godot raymarched pixel fire shader | D8 | WATCH |  |
| 2026-12-06 | Rideloom three.js elevation-tile terrain… | D8 | WATCH |  |
| 2026-12-06 | PhysX5 Godot module + volumetric sky… | D8 | WATCH |  |
| 2026-12-06 | TrenchBroom + Blockbench + Godot FPS level… | D8 | WATCH |  |
| 2026-12-07 | GameAssetStudio | D8 | WATCH |  |
| 2026-12-07 | Gaussian Splat Lite | D8 | WATCH |  |
| 2026-12-07 | Filmworkbench | D8 | WATCH |  |
| 2026-12-07 | H3MD Character Sheet Designer | D8 | WATCH |  |
| 2026-12-07 | Hash-rebuilt procedural forest planet | D8 | WATCH |  |
| 2026-12-07 | Sum-of-sines offline water + fixed… | D8 | WATCH |  |
| 2026-12-08 | Gaussian-splat proxy-mesh rigging | D8 | WATCH |  |
| 2026-12-08 | Wallrus live-wallpaper Three.js engine | D8 | WATCH |  |
| 2026-12-08 | Screen-space parallax via compositor AOV +… | D8 | WATCH |  |
| 2026-12-08 | Vines Generator | D8 | WATCH |  |
| 2026-12-08 | Urbanify city generator | D8 | WATCH |  |
| 2026-12-08 | Vibe-coded ComfyUI simplified custom nodes | D8 | WATCH |  |
| 2026-12-08 | NVIDIA RTX Video Super Resolution 2x ULTRA… | D8 | WATCH |  |
| 2026-12-09 | fov-maker agent skill | D8 | WATCH |  |
| 2026-12-09 | Houdini Solaris unused-material cleanup | D8 | WATCH |  |
| 2026-12-09 | Props Pixaroma node | D8 | WATCH |  |
| 2026-12-09 | Flux 2 Klein 4B/9B as Pixaroma edit models | D8 | WATCH |  |
| 2026-12-09 | Z-Image Turbo + depth ControlNet in Props… | D8 | WATCH |  |
| 2026-12-09 | MiniMax H3 character/environment showcase… | D8 | WATCH |  |
| 2026-12-09 | Remotion + React Three Fiber deterministic… | D8 | WATCH |  |
| 2026-12-09 | Unreal Engine Retarget Pose From Mesh | D8 | WATCH |  |
| 2026-12-10 | Vidu S3 real-time video interaction/editing… | D8 | WATCH |  |
| 2026-12-10 | openGate room capture for photogrammetry | D8 | WATCH |  |
| 2026-12-10 | Seed Hunter v3.5 | D8 | WATCH |  |
| 2026-12-10 | MiniMax H3 Style Transfer LoRA | D8 | WATCH |  |
| 2026-12-10 | WebGPU GPU-sculpted procedural reef | D8 | WATCH |  |
| 2026-12-10 | Rule-based seed-driven procedural music +… | D8 | WATCH |  |
| 2026-12-10 | River Scars hierarchical-branching… | D8 | WATCH |  |
| 2026-12-11 | Google Pillowfort AI game/world generation | D8 | WATCH | free window ended 2026-12-14 |
| 2026-12-11 | UE 5.8 custom Lumen-free 1:1 DXR path… | D8 | WATCH |  |
| 2026-12-11 | Live-data Earth globe | D8 | WATCH |  |
| 2026-12-11 | Authoritative-server browser multiplayer | D8 | WATCH |  |
| 2026-12-11 | Granular-synthesis engine sounds in… | D8 | WATCH |  |
| 2026-12-11 | Gerstner + FFT ocean on a clipmap heightmap | D8 | WATCH |  |
| 2026-12-11 | Procedural pixel-art leg-coordination… | D8 | WATCH |  |
| 2026-12-11 | Blender procedural crocodile leather… | D8 | WATCH |  |
| 2026-12-12 | Ultimate Voxel Worlds | D8 | WATCH |  |
| 2026-12-12 | Unnamed dials-based procedural texture… | D8 | WATCH |  |
| 2026-12-12 | Blender auto-keying quick-animation… | D8 | WATCH |  |
| 2026-12-12 | SDF surface-nets stop-motion clay in… | D8 | WATCH |  |
| 2026-12-12 | Village-scale drone + DSLR photogrammetry… | D8 | WATCH |  |

|2026-12-24|MeshWorks coplanar boolean (Blender Bros)|D9|WATCH|$97 list, $47 launch; mechanism undisclosed; seen again 2026-12-30|
|2026-12-24|Blender 5.3 Quad Sphere sculpt base|D9|WATCH|segments 12 head base|
|2026-12-24|AI tri-view clay reference sheet|D9|WATCH|front/side/3-4 matcap clay for sculpting|
|2026-12-24|Mask-border pivot neck posing|D9|WATCH|pose bust, face stays symmetric|
|2026-12-24|Shrinkwrap+Solidify+Subdiv modeled brows/lashes|D9|WATCH||
|2026-12-25|Stylized hair + ponytail sculpt stage (Ryan King Part 4)|D9|WATCH|DEPTH-LIMITED, captions pending, recheck; seen again 2026-12-26; seen again 2026-12-27|
|2026-12-26|Stylized head finish stage: lower poly, HDRI lighting, skin/eye materials, render, color variation (Ryan King Part 5)|D9|WATCH|DEPTH-LIMITED, captions unobtainable (429), recheck; seen again 2026-12-27; seen again 2026-12-28|
|2026-12-27|Color node plugged into SSS radius (Blender skin material)|D9|WATCH|Part 5 at 16:25, comment gem, creator-confirmed|
|2026-12-28|Ryan King 2027 Blender channel recommendations (proposed scout channels)|D9|WATCH|18 handles, 8 pipeline-relevant proposals, unverified, Ehsan's call|
|2026-12-28|P2Design rigging courses (Art Of Effective Rigging 2, Advanced Rigify)|D9|WATCH|adjacent to P1 rig gap, training not a stage|
|2026-12-29|3D Secrets 90s gamepad photo-scan + retopology course|D9|WATCH|photo scan, retopologize, buttons, lighting/materials/render; training, not a stage|
|2026-12-30|Soda-can real-world-scale sub-D prop modeling (Ryan King Part 1)|D9|WATCH|12.3x6.6 cm measured rig, 20-vert cylinder, parts 2-5 pending; seen again 2026-12-31|
|2026-12-31|Soda-can lighting/materials/UV + label-in-Blender stage (Ryan King Part 2)|D9|WATCH|HDRI+Track-To rig, Follow Active Quads, UV Smooth All, emission label file; seen again 2027-01-01|
|2027-01-01|Soda-can label finish + apply stage (Ryan King Part 3)|D9|WATCH|emission label geometry, 10-sample render-to-texture, UV flip/seam-in-gradient, clear coat|


## Detail Files

- D1: `tooling-watchlist-detail-2026-09-27-to-2026-10-05.md` — first seen 2026-09-27 to 2026-10-05 (65 entries); open with `muse.read` when Detail is D1.
- D2: `tooling-watchlist-detail-2026-10-06-to-2026-10-21.md` — first seen 2026-10-06 to 2026-10-21 (62 entries); open with `muse.read` when Detail is D2.
- D3: `tooling-watchlist-detail-2026-10-22-to-2026-10-29.md` — first seen 2026-10-22 to 2026-10-29 (62 entries); open with `muse.read` when Detail is D3.
- D4: `tooling-watchlist-detail-2026-10-30-to-2026-11-08.md` — first seen 2026-10-30 to 2026-11-08 (61 entries); open with `muse.read` when Detail is D4.
- D5: `tooling-watchlist-detail-2026-11-09-to-2026-11-16.md` — first seen 2026-11-09 to 2026-11-16 (61 entries); open with `muse.read` when Detail is D5.
- D6: `tooling-watchlist-detail-2026-11-17-to-2026-11-25.md` — first seen 2026-11-17 to 2026-11-25 (65 entries); open with `muse.read` when Detail is D6.
- D7: `tooling-watchlist-detail-2026-11-26-to-2026-12-04.md` — first seen 2026-11-26 to 2026-12-04 (62 entries); open with `muse.read` when Detail is D7.
- D8: `tooling-watchlist-detail-2026-12-05-to-2026-12-12.md` — first seen 2026-12-05 to 2026-12-12 (57 entries); open with `muse.read` when Detail is D8.
- D9: `tooling-watchlist-detail-2026-12-24.md` — first seen 2026-12-24 onward (14 entries); open with `muse.read` when Detail is D9.
