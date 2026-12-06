---
name: unity-addressables-demo-trim-texture-budget
description: "Shrink a Unity demo build from 3.9 GB to 896 MB with Addressables exclusion groups for unreachable content and per-build texture importer overrides (normal 512, metallic/smoothness 256, base colour 1024, 2048 whitelist for screen-filling surfaces), applied by a build script and restored afterwards with a JSON dump plus finally-block restore. Trigger when a demo ships content the demo cannot reach. PARTIAL: post text and one comment only; no Unity version or script code stated."
---

# Unity Demo Trim: Addressables Exclusion + Per-Build Texture Budgets

## Purpose

This skill shrinks a Unity demo build the way Fun_Tomorrow_5283 did it: exclude what the demo cannot reach, shrink what it can, and let a build script do the shrinking so the full game still builds at full resolution. Every phase has three parts: **Do** (the action), **Check** (how the human verifies it), and **Why** (the principle). The core method is: exclude by reachability, spend resolution where the screen is, and let the build script own the shrink.

**Depth status: PARTIAL.** Built from the author's full post text (exact staged sizes and texture sizes) and the one retrieved comment (of 2 reported). No Unity or Addressables versions and no script code are stated. Verify the script pattern against your own project before running it unattended.

## Source

- Post: "Our demo build went from 3.9 GB to 896 MB. Almost all of it was Addressables groups and build-time texture sizes" by Fun_Tomorrow_5283 — https://www.reddit.com/r/unity/comments/1ycrljw/ (r/unity post 1ycrljw, score 25, posted 2026-12-04 10:53 ET).
- Scout audit 2026-12-05.

## Tools used

Unity; Addressables groups; a build script that applies texture importer overrides before the demo build and restores them afterwards. No Unity or Addressables versions are stated. UI atlases were not touched.

## Phase 1: Exclude unreachable tier prefabs (3.9 GB to 2.68 GB)

**Do**
1. "The demo stops at upgrade tier 4, so every tier prefab above that moved to a separate Addressables group that the demo build leaves out."

**Check**
- The demo still contains everything it can reach: tier 4 and below stay in. No verification step is stated beyond the build shipping.

**Why**
A demo that stops at tier 4 has no business shipping tier 5+ prefabs. An excluded Addressables group is a shipping decision, not a deletion: the full game keeps the assets, the demo build leaves the group out.

## Phase 2: Exclude whole unreachable upgrade lines (2.68 GB to 2.28 GB)

**Do**
1. "Whole upgrade lines that can't be reached inside the demo went into the same excluded group."

**Check**
- The line, not just the prefab, is unreachable: whole lines go, not individual prefabs. No list of lines is given.

**Why**
Excluding by line makes the cut complete: a reachable line with one missing prefab would break the demo, and a leftover unreachable prefab is dead weight.

## Phase 3: Shrink the cast and the maps (2.28 GB to 1.05 GB)

**Do**
1. "The demo ships a smaller cast, so the other character prefabs got their own excluded group."
2. "In the same pass normal maps went to 512 and metallic/smoothness maps to 256."

**Check**
- The shipped cast is the demo's cast only. No cast list is given.
- Normal maps at 512, metallic/smoothness at 256. No before-sizes are stated.

**Why**
Character prefabs are the heaviest single items after the tier content, and normal/metallic maps are the heaviest maps per pixel of visible return at demo scale. This is the largest single cut (1.23 GB).

## Phase 4: Shrink base colour, keep a 2048 whitelist (1.05 GB to 896 MB)

**Do**
1. "Base colour maps on the tier models went to 1024."
2. "A short whitelist stays at 2048 (ground, walls, gate, the mill platform) because those fill the screen."

**Check**
- Whitelisted surfaces are the ones that fill the screen: ground, walls, gate, mill platform. No other surface is whitelisted.

**Why**
Resolution is spent where the screen is: a surface that fills the screen earns 2048, a tier model seen at a distance does not. A whitelist, not a blanket cap, keeps the demo from looking uniformly soft.

## Phase 5: Apply and restore overrides by build script, safely

**Do**
1. "The texture sizes are importer overrides that a build script applies right before the demo build and puts back afterwards, so the full game still builds at full resolution. UI atlases weren't touched."
2. Apply the commenter's fix for the fragility the author names ("if the build dies halfway you're left cleaning up by hand"): "dump the original importer settings to a json file before touching anything, then run the restore inside a finally block so normal failures still clean up. if unity actually crashes mid-build, a quick menu item that reads that json back saves you from fixing it by hand." (Federal-Row2373)

**Check**
- The full game still builds at full resolution after the demo build: restore-after-build is the mechanism.
- Both failure kinds are covered: `finally` for normal failures, a menu item re-reading the JSON for a hard crash. Neither the script nor the JSON format is shown; write both for your project.

**Why**
Per-build budgets only work if the full-resolution source of truth survives the demo build. A script that rewrites and restores is one unguarded failure away from corrupting the project's importer settings, so dump-first, restore-in-`finally`, recover-by-menu-item is the discipline that makes the recipe safe to run unattended.

## Production practice

No named AAA studio publishes a demo-trimming case study, and none is claimed here. The practice below comes from Unity's own optimization guidance, a production mobile case study, and the texel-density discipline that governs what the per-build caps are actually buying.

- **Unity, Tales from the optimization trenches: Saving memory with Addressables.** Unity Professional Services' guidance on the Addressable Asset System: weak references prevent unnecessary assets from loading, Asset References instead of direct references keep objects out of memory until instantiated, and bundle organization (smaller bundles) is what stops a released asset's textures from lingering in memory. The method is staged and measured with the Memory Profiler at each step. (https://unity.com/blog/technology/tales-from-the-optimization-trenches-saving-memory-with-addressables)
  The direct parallel to this skill: the demo's excluded groups are the build-time version of the same rule. Unity's guidance is about runtime memory; the skill applies the same partitioning to install size. The discipline to carry over is staging: measure after each exclusion, the way the skill's staged sizes (3.9 GB, 2.68 GB, 2.28 GB, 1.05 GB, 896 MB) already do.
- **Production case study: 200 MB to 80 MB by lifecycle partitioning.** A commercial 2D mobile game cut its initial store download from over 200 MB to 80 MB not by compressing harder but by partitioning Addressables groups by usage lifecycle: assets ship only when the player reaches them. The key correction: migrating everything into Addressables with default configuration shrinks nothing and may grow the binary slightly; Addressables reduces initial build size only by shifting when an asset is delivered. (https://toanlb.dev/en/posts/why-addressables-reduces-initial-build-size-mobile/)
  The lesson for this skill: exclusion by reachability is the same principle with a sharper edge. The demo never reaches tier 5+, so those groups are not deferred, they are excluded from the demo build entirely. The audit question to carry over is whether any excluded group is actually reachable by a side path (a debug menu, a save import, a DLC hook); if it is, exclusion breaks the demo.
- **Texel density is the budget, not resolution.** A texture budget is a texel-density target (pixels per metre), not a resolution: a 1024 map on a one-metre crate is 1024 px/m, the same map on a ten-metre wall is 102 px/m and reads blurry next to the crate. Common production targets run 512-1024 px/m for third-person and 1024-2048 px/m for first-person, and consistency across the scene matters more than absolute resolution. A full PBR set costs about 4 MB at 1K, 16 MB at 2K, and 64 MB at 4K (BC7 compressed). (https://www.moddb.com/company/sunstrike-studios/tutorials/texel-density-how-to-write-a-texture-budget-an-artist-can-actually-hit ; https://www.strayspark.studio/blog/texture-resolution-guide-games-512-1k-2k-4k)
  The direct parallel: the skill's caps (normal 512, metallic/smoothness 256, base colour 1024, 2048 whitelist) are resolutions without a stated density. The upgrade is to record the density each cap buys at the demo's camera distances: a 1024 base colour on a tier model seen at 10 metres is a different density from the same 1024 on a wall that fills the screen, which is exactly why the whitelist exists.

### Agent-executable upgrades

1. **Build-size ledger.** Keep `demo-build-ledger.json`: one entry per build with the staged sizes after each cut (excluded groups, texture caps, whitelist), the demo's reachable content list, and the final size. The ledger is what proves the 3.9 GB to 896 MB path is reproducible, not a one-off.
2. **Reachability audit script.** Before every demo build, list every Addressables group against the demo's reachable content (tiers, upgrade lines, cast) and fail the build if an excluded group contains anything reachable or an included group contains nothing reachable. Exclusion by line only works if the reachability list is exact.
3. **Texture-budget manifest.** Keep `demo-texture-budget.json`: per-map-type caps (normal 512, metallic/smoothness 256, base colour 1024), the 2048 whitelist with the screen-coverage reason per surface, and the texel density each cap buys at the demo's camera distances. A whitelist entry without a screen-coverage reason fails the audit.
4. **Restore verification.** After every demo build, verify the importer settings match the pre-build JSON dump (hash compare) and log the result. The finally-block restore and the crash-recovery menu item are the safety net; the hash compare is the proof the net held.
5. **Crash-recovery drill.** Once per release cycle, simulate a build failure mid-way (kill the build process) and run the menu-item recovery from the JSON dump. A recovery path that has never been run is not a recovery path.

## The human method, distilled

1. **Exclude by reachability, not by size.** If the demo cannot reach it, it does not ship, whatever it weighs.
2. **Spend resolution where the screen is.** 2048 for what fills the screen, 1024/512/256 for the rest, by whitelist.
3. **The build script owns the shrink.** Overrides go on before the build and come off after, so the full game is never downgraded.
4. **Dump first, restore in `finally`.** A build that dies halfway must not leave the project dirty.

## Failure modes

- **Build dies halfway, settings left dirty.** The author's stated flaw. Fix: JSON dump first, restore in `finally`, menu-item recovery for hard crashes.
- **A reachable line loses a prefab.** Excluding by prefab instead of by line breaks the demo. Exclude whole unreachable lines.
- **Uniform softness.** A blanket cap with no whitelist downgrades the surfaces that fill the screen. Keep the whitelist short and screen-coverage-based.
