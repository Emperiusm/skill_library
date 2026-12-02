---
name: threenative-vibe-code-threejs-engine
description: "Vibe-code 3D games on ThreeNative (free, MIT): write normal Three.js against an owned C++ engine (WebAssembly/WebGPU in the browser, native desktop and Android), start from 27 validated genre starter kits, fetch assets through licence-enforcing MCPs, and let the agent play its own game with fail-closed CLI playtests before saying done. Trigger when an agent-driven 3D game must stay in plain text the agent already knows, with no editor, no binary scenes, and a verifiable done state. FULL on post-text evidence; the Reddit clip was not frame-reviewed."
---

# ThreeNative: Vibe-Code 3D Games on Three.js on Steroids

## Purpose

This skill reconstructs the exact workflow the developer discloses, step by step, so another agent can follow the same process. Every phase has three parts: **Do** (the action), **Check** (how the human verifies it), and **Why** (the principle). The project's core method is: keep the Three.js API the agent already knows, and add the engine, the asset pipeline, and the playtest loop around it, so the agent never starts from a blank project and never declares a game done without playing it.

## Source

- Post: "ThreeNative (free, MIT): Vibe-code 3D games on Three.js on steroids - C++ WASM/Rust engine, native desktop and Android, built-in MCPs and playtests" by joaopaulo-canada (the author), https://www.reddit.com/r/threejs/comments/1y9gz0g/threenative_free_mit_vibecode_3d_games_on_threejs/ (score 66, 4 comments, 3 retrieved). Video: https://v.redd.it/1fuvdhdius4i1. Scout audit 2026-12-01, audit 1.
- Repo: https://github.com/ThreeNativeHQ/threenative-engine. Docs: https://threenative.com. Demo game Midway, Battle of the Pacific: play at https://midway.threenative.com/, source at https://github.com/ThreeNativeHQ/threenative-sandbox/tree/main/midway-open-pacific. Asset MCP: https://github.com/ThreeNativeHQ/threenative-asset-mcp. Store: https://store.threenative.com. Studio (paid hosted builder): https://studio.threenative.com/.

## Tools used

ThreeNative (free, MIT; owned C++ engine; WebAssembly on WebGPU in the browser; native desktop on Windows, macOS, Linux; Android), Three.js API, TypeScript, Rapier physics, React HUD (or Native HUD), Vite hot reload, Chrome DevTools MCP, asset MCP, reverse-engineer MCP, `pnpm create threenative`. No engine version number is stated; do not claim one. The 3D never renders inside a WebView.

## AAA studio practice

No AAA studio uses ThreeNative, and none is claimed. The practices below are AAA analogues for the two mechanisms this skill depends on: validated starting scaffolds, and fail-closed automated playtesting. They are labelled as analogues, not as ThreeNative practice.

- **Automated gameplay testing from the start, with a framework anyone can use.** Rare built Sea of Thieves with automated testing for gameplay from the start. The GDC 2019 talk by senior gameplay engineer Robert Masella explains why that choice fit the game, shows the framework Rare built so team members could create automated tests quickly and easily, the different test types built, and what level of test coverage was appropriate, with best practices for making tests work reliably and efficiently. Source: https://www.gdcvault.com/play/1026042/Automated-Testing-of-Gameplay-Features
- **Flaky tests get retried once, then quarantined, not trusted.** A summary of the same Rare talk reports the suite reached about 23,000 tests (over 100,000 counting asset audits), that a failed test was run again straight away and only turned the build red on a second failure, and that a repeatedly failing test went into quarantine: it still ran but no longer turned the build red, its owner was told, and it was deleted if not fixed within a few weeks. Applied here: a kit playtest that fails twice is quarantined and reported, never silently skipped and never counted as passing. Source: https://nick-vas.github.io/hyperdot/docs/gdc/sea-of-thieves-automated-testing.html
- **Client bots that play the real build and report.** Ubisoft Reflections tested The Division with "Client Bots": AI that takes control of the player, mimicking human input while reporting issues such as missions that cannot be completed and performance statistics. Reported applications include automated mission playthrough and report generation, follow bots that help QC and level designers test multiplayer missions solo, streets wandering for performance data gathering, a general purpose platform for bespoke testing, and a tool to assist bug reproduction. ThreeNative CLI playtests are the same shape at solo scale: real keys on the real build, with game state, HUD, screenshots, and frame time as the report. Source: https://80.lv/articles/gdc-using-ai-controlled-players-to-test-the-division
- **Shared, reusable systems instead of per-game reinvention.** The author's kit argument matches the AAA shared-engine pattern in kind: Massive's Snowdrop became available to all Ubisoft studios, and Ubisoft roles for Snowdrop describe turning project-specific solutions into reusable systems that benefit multiple teams and future productions. No kit-count or reuse figure from Ubisoft is claimed here; the transferable rule is that a validated scaffold is a maintained shared asset, not a one-off template. Source: https://www.ubisoft.com/en-us/company/careers/search/744000160844036-senior-node-system-programmer-snowdrop-
- **Licence enforcement gap, stated plainly.** No AAA source was found for licence enforcement inside an asset-fetching MCP. The skill's per-file `.license.json` plus `CREDITS.md` rule stands on the author's own account only, and the automation below checks the paper trail mechanically without claiming a studio precedent.

**Agent automation (this skill only)**

1. Write a `playtest-manifest.json` before any agent edit: kit name, kit playtest list, input script per test, expected game state, HUD, and frame-time bound, and screenshot paths. A run is fail-closed: any test with no recorded result is a failure, and "done" requires every listed test to pass or be quarantined with an owner and a date.
2. Kit regression gate: run the kit's playtests before the agent's changes and again after, and diff the two result files. A previously passing test that now fails blocks the change. A new failure is retried once, then quarantined in the manifest with the failure log attached, following the Rare practice above. Quarantined tests are listed in every report until fixed or deleted.
3. Client-bot soak: add one scripted wander/input bot run per kit that presses real keys, walks the playable area, and logs game state, screenshots, and frame time to a timestamped report. The report must name any mission or mechanic that cannot be completed, in the Ubisoft Client Bot pattern, rather than only recording that the build launched.
4. Licence audit gate: script a check that every fetched asset file has a `.license.json` beside it and a credit entry in `CREDITS.md`, and that no fetched licence is NC, ND, or editorial, or unreadable. A missing paper trail or a refused licence fails the run before the asset is used. Reading the licence before shipping stays a human step, per the author.
5. Kit-update log: when a kit is updated, record the kit version or commit, the playtests re-run, and any quarantined tests carried over, so a kit change never silently resets the pass/fail history.

## Phase 1: Start from a kit, not a blank project

**Do**
1. Ask Claude or Codex to run `pnpm create threenative my-game`, or point the agent at the repo. The author: "It will know what to do."
2. Let the agent look for a relevant pre-built scaffold first: 27 genre kits (kart racer, platformer, FPS, stealth, survival horror, and more) start with mechanics, physics, HUD, and passing playtests in place. If no kit fits, it starts from a minimal boilerplate.

**Check**
- The kit's core mechanics were already built and validated through playtesting by "a more powerful agent" before this agent touches them. The check is that the scaffold arrives with passing playtests, not with a blank scene.
- Tokens saved by not reinventing the game loop are the author's stated measure: the agent spends them on polish, custom mechanics, and playtesting instead.

**Why**
Without kits, in the author's words, "every new session the agent rewrites the game loop, guesses the physics glue and breaks the HUD." A validated scaffold removes the 70 percent of a game that, in the author's words, "barely change" between games.

## Phase 2: Write normal Three.js against a real engine

**Do**
1. Write normal Three.js: `ctx.scene` is a real `THREE.Scene`, so most Three.js code and tutorials the agent knows still work.
2. Use `defineGame` to wire the game loop, input, Rapier physics (`CharacterBody3D`, `RigidBody3D`), and a React HUD out of the box. In native games, use a Native HUD without a webview, or still use the React HUD wrapped in a webview for that section only.
3. Rely on built-in LOD, world streaming, and asset streaming. The engine merges and instances meshes for the developer.
4. If a feature is missing, write vanilla Three.js.

**Check**
- The demo game Midway is playable in the browser at the link above. The author warns performance may vary by hardware, "like any other game".
- Vite hot reload is wired into every new project and keeps game state and the current scene, with no C++ compile, domain reload, or asset reimport between an edit and the result.

**Why**
Three.js, in the author's framing, "is a rendering library, not a game engine": the developer rebuilds LOD, streaming, and the loop for every game, the game stays in a browser tab, and frame rates fall once the scene gets heavy. Keeping the API and adding the engine keeps the agent's training data useful while removing the rebuild.

## Phase 3: Get assets through the MCP, with licences enforced

**Do**
1. Ask the agent to use the ThreeNative asset MCP for fetching assets like models or textures (author comment), and the reverse-engineer MCP to fetch game-mechanics ideas as reference. The author states the reverse-engineer MCP "doesn't copy, it's just a reference".
2. Let the asset MCP search and download from Poly Haven, Sketchfab, Fab (free and owned assets), and other sources. It downscales oversized textures, simplifies heavy meshes behind a before/after render check, and converts some Unreal and Unity packs the developer owns to GLB. The author states conversion works for 90 percent or more of cases, with some older Unreal versions having issues, and marks it work in progress.
3. Accept the MCP's licence refusals: it blocks non-commercial (NC), no-derivatives (ND), and editorial licences by default unless the agent passes an explicit override, and refuses any listing whose licence it cannot read. Fab's Standard License allows any engine or tool, not only Unreal; only legacy "UE-Only" content (old Marketplace packs, Megascans from the Unreal plan) is locked to Unreal, and the MCP refuses it.
4. Keep the paper trail the MCP writes: when it runs from the game folder, each file gets a `.license.json` next to it, and the credit goes into the game's `CREDITS.md`. There is no licence prompt; the agent makes the call within these rules. The author still advises reading the licences before shipping, because Sketchfab licences vary per model. The MCP is experimental.

**Check**
- Every fetched file has a `.license.json` beside it and a credit in `CREDITS.md`. A refused licence is a refusal, not a prompt: the asset does not arrive.
- Mesh simplification is checked by a before/after render check. No deviation metric or threshold for that check is stated.

**Why**
The author states the ecosystem problem plainly: "The gamedev asset ecosystem was not made for the web." Free assets on Fab use an Unreal-specific format until this MCP converts them. Licence enforcement inside the tool, plus a paper trail per file, is the author's answer to an agent that would otherwise fetch first and ask later.

## Phase 4: Let the agent play its own game before it says done

**Do**
1. Start from the playable kit: "The agent starts from a playable kit, gets assets through an MCP, and must play its own game before it can say 'done.'"
2. Run the playtests from the command line, with no editor window to click. The agent presses real keys on the real build, then checks game state, HUD, screenshots, and frame time.
3. Treat a failed playtest as a failed run: "The playtests fail closed, so 'done' means it played the thing."

**Check**
- The agent's evidence is the real build, not a description of it: real keys, real game state, screenshots, and frame time. The author contrasts this with editors that must be open and clicked.
- The developer gets the same view through the Chrome DevTools MCP: screenshots, console errors, and traces of the real frame.

**Why**
A CLI-based, text-first project is the whole bet: no editor to install, scenes and prefabs are not binary files an agent cannot read or diff, and the agent works in TypeScript and the Three.js API, which the author says are "all over its training data", unlike Unity YAML full of GUIDs or Unreal binary `.uasset` files. The playtest loop is what makes that bet verifiable instead of merely convenient.

## Phase 5: Know when to stay on Godot, Unity, or Unreal

**Do**
1. Stay on Godot, Unity, or Unreal if the game ships to consoles or iOS, needs AAA visuals today, the team works in a visual editor, or the game depends on raw GLSL shaders or a big asset-store plugin.
2. Note the hard limits the author states: raw GLSL (`ShaderMaterial`, `onBeforeCompile`) and three's postprocessing addons are not supported on the C++ engine. Use TSL node materials, or set `engine: "threejs"` to run stock Three.js on the web. No React Three Fiber yet.
3. Note the money comparison the author states: MIT with no royalties and no revenue cap; Unreal takes up to 5 percent of gross revenue past $1M per game; Unity Personal stops at $200K a year in revenue and funding; Godot is MIT too, so that point is a tie with Godot. ThreeNative is in beta: "bugs will happen."

**Check**
- The decision is checked against the ship target and the shader dependency, not against enthusiasm for the new engine. A game that needs consoles, iOS, AAA visuals today, a visual editor, raw GLSL, or a big asset-store plugin fails the ThreeNative check by the author's own criteria.

**Why**
The author is explicit that the established engines "are great engines, and for some games you should stay there." Stating the stay-criteria in the same post as the pitch is what makes the pitch checkable: it names the games this engine is not for.

## Failure modes

- **Blank-project reinvention.** Starting without a kit rewrites the game loop, guesses the physics glue, and breaks the HUD every session. Fix: start from the relevant kit, or the minimal boilerplate only if no kit fits.
- **Licence fetched first, asked later.** An agent fetching assets without licence rules imports NC, ND, or editorial content. Fix: use the asset MCP's refusals and per-file `.license.json` plus `CREDITS.md` paper trail; still read licences before shipping.
- **"Done" without playing.** A description of a working game is not a working game. Fix: fail-closed CLI playtests on the real build; "done" means it played the thing.
- **Wrong engine for the ship target.** Consoles, iOS, AAA visuals today, raw GLSL, or a big asset-store plugin are the author's own stay-criteria. Fix: stay on Godot, Unity, or Unreal for those games.

## The human method, distilled

1. **Never start from blank.** A validated kit, with passing playtests, beats a fresh project every time; the agent's tokens go to polish, not to the game loop.
2. **Keep the API the agent knows; add the engine around it.** Training data is an asset. Do not throw it away for a proprietary editor format.
3. **Enforce licences in the tool, and leave a paper trail per file.** A refusal plus a `.license.json` and a `CREDITS.md` entry beats a prompt the agent can talk itself past.
4. **"Done" means it played the thing.** Real keys on the real build, fail closed. A description of a working game is not a working game.
5. **State the stay-criteria with the pitch.** Consoles, iOS, AAA visuals today, visual editors, raw GLSL, and big asset-store plugins are the author's own reasons to stay put.

**Depth status:** FULL on the post-text evidence. The full post text, the repo and demo links it contains, and the author's comments state the exact tools, commands, numbers (27 kits, 90 percent conversion, revenue caps), and limits. No transcript exists for the native Reddit clip and none is claimed. What would add detail: the repo's own docs and the playtest harness implementation, neither of which was opened in this run. No claim in this skill depends on the clip.
