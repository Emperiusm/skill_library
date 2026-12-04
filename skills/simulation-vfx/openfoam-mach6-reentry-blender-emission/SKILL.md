---
name: openfoam-mach6-reentry-blender-emission
description: "Visualize a Mach 6 capsule re-entry glow from real flow data: run a 2D axisymmetric compressible-flow simulation in OpenFOAM first, export temperature and density as 16-bit images, and drive emission strength and a colour ramp in Blender, with artistic colours and real shape and brightness. Trigger when a re-entry or hypersonic glow must come from simulation fields instead of a painted texture."
---

# OpenFOAM to Blender: Mach 6 Re-Entry Glow from Simulation Fields

## Purpose

This skill reconstructs the transfer pipeline from Loose_Alps_8808's "[OC] Capsule re-entry at Mach 6 [OpenFOAM + Blender]" (r/Simulated, 2026-12-02) so another agent can follow the same process: simulate first, then let the real temperature and density fields drive the glow, with only the colours chosen artistically. Every phase has three parts: **Do** (the action), **Check** (how the human verifies it), and **Why** (the principle). The core method is: the flow fields are the source, Blender is the display, and the one open dispute in the thread stays open.

## Source

Creator: Loose_Alps_8808.

Source: https://www.reddit.com/r/Simulated/comments/1yaz5vc/oc_capsule_reentry_at_mach_6_openfoam_blender/ (r/Simulated post 1yaz5vc, score 60, 1 comment, posted 2026-12-02 08:54 ET).

Evidence: full post text read firsthand (about 450 characters) plus the single retrieved comment, which disputes the glow's realism (Phase 3). The native Reddit clip was not frame-reviewed, and no workflow detail here depends on it. No OpenFOAM version, solver name, mesh size, or Blender version is stated.

## Tools used

Tools used: **OpenFOAM** (compressible flow simulation, Mach 6), **Blender** (emission material, colour ramp), **16-bit images** (temperature and density export). The capsule mesh is "a public-domain (CC0) museum 3D scan" (museum and scan not named).

## Phase 1: Run the compressible flow simulation first

**Do**
1. Run a compressible flow simulation in OpenFOAM at Mach 6, before any Blender work.
2. Run it as a 2D axisymmetric simulation. The author: "The simulation is 2D axisymmetric".

**Check**
- The simulation must produce temperature and density fields that can be exported as images. No solver, residual, or convergence check is stated.

**Why**
The glow is data, not paint: running the sim first is what makes the shape and brightness of the glow a property of the flow rather than of a texture. Axisymmetry is what makes a 3D-looking re-entry glow exportable as 2D images (Phase 2).

## Phase 2: Export temperature and density as 16-bit images, drive emission in Blender

**Do**
1. Export temperature and density as 16-bit images, with "x along the axis, r outward" (the axisymmetric coordinates).
2. In Blender, let temperature drive emission strength and a colour ramp.
3. Keep the division of labour the author states: "The colours are artistic, the shape and brightness are the real data."
4. Do not paint the glow: the author opens with "The glow is not a painted texture or a smoke sim. It comes from a compressible flow simulation (OpenFOAM, Mach 6) that I ran first."

**Check**
- The glow's shape and brightness must follow the exported fields, not a hand-painted texture. The colour ramp is the only artistic input, and it maps temperature to colour without changing the field's shape or brightness.

**Why**
16-bit export preserves the field's dynamic range through the transfer; an 8-bit export would quantize the temperature and density the glow is supposed to show. Separating artistic colour from real shape and brightness is what keeps the visualization honest while still letting it look like a re-entry glow.

## Phase 3: Record the realism dispute, do not resolve it

**Do**
1. Note the single commenter's objection, unattributed as fact: commenter HAL9001-96 states "you don't really get much glow at mach 6 though really if you look at reentry videos" and argues the air is mostly transparent with very little emissivity, so visible glow needs far higher speeds. The author does not reply in the retrieved comments.
2. Do not treat the dispute as resolved either way: the post gives no speed, altitude, or emissivity figure beyond "Mach 6", and no author rebuttal is retrieved.

**Check**
- The check that would settle it (real re-entry footage at comparable conditions, or the simulation's emissivity assumptions) is not in the evidence. Record the objection and the absence of a reply, nothing more.

**Why**
A simulation-driven glow is only as real as the simulation's physics, and the one technical comment in the thread questions exactly that. Recording the objection with its author, and the missing reply, keeps the workflow from overstating a 450-character post into a validated result.

## Production practice (not AAA game-studio practice)

No AAA game-studio source was found for OpenFOAM re-entry visualization; the practices below are CFD and scientific-visualization practice, labeled as such, and they strengthen verification without making the glow physically validated.

- **Visualize fields in ParaView first, with a fixed custom range, and hunt for unphysical overshoots.** OpenFOAM and ParaView post-processing practice (ICFD seminar): ParaView is the main post-processing tool, fields are viewed on a slice with a fixed colour scale, and a temperature maximum exceeding the inlet temperature with no heat source is exposed by switching to cell-centre values without interpolation and manually fixing the colour scale range to [850, 950] K with Rescale to Custom Data Range; the overshoot concentrates where gradients are steepest and is traced to an unbounded discretization scheme. Source: https://imfd-stroemungsmechanik.github.io/introduction-into-cfd/6_exhaust_gas_recirculation/3_postprocessing.html . Applied here: before any Blender export, inspect temperature and density in ParaView with a recorded fixed range and a bounds check; an exported glow built on an overshooting field inherits the overshoot.
- **Radiative heating claims need a radiation model coupled to the flow solver, validated against flight data.** NASA's Project FIRE II analysis (NTRS): the 11.4 km/s ballistic re-entry flight experiment provides radiative and total heating measurements, and CFD work that matched surface heat transfer coupled a Navier-Stokes solver (GIANTS) with a radiation code (NOVAR). Source: https://ntrs.nasa.gov/citations/20010082960 . Applied here, labeled as inference: a temperature field alone does not establish emissivity or visible glow. The manifest must record whether any radiation or emissivity model was used; if none is stated, the result stays a visualization, and the Phase 3 dispute stays open. No velocity comparison with Mach 6 is claimed, because the post gives no velocity or altitude.

### Agent automation

Write `field-manifest.json` before export: solver name (unknown in the evidence, field must say `unknown` until stated), Mach number (6, as stated), geometry (2D axisymmetric), export format (16-bit images, x along axis, r outward), field minima and maxima per exported image, fixed display range used for the ParaView check, bounds verdict (no unphysical overshoot, or overshoot recorded with location), radiation/emissivity model (`none stated` until stated), colour-ramp file and hash, and realism-dispute status (`open`). Gates:
- Bounds gate: field max/min recorded from the exported images; any value outside the physical bounds of the case fails the export until explained.
- Bit-depth gate: reject 8-bit exports; only 16-bit images pass, per Phase 2.
- Accuracy gate: the words "physically accurate" or equivalent are blocked in any caption or report while the radiation/emissivity field is `none stated` or the dispute is `open`. The gate is a text check on the deliverable, labeled as agent design.
- Provenance gate: solver, mesh, and boundary conditions stay `unknown` in the manifest until stated; the skill must not present the transfer pipeline as a runnable CFD case.

## Failure modes

- **No solver or mesh detail.** No OpenFOAM solver name, mesh size, or boundary condition is stated. This skill records the transfer pipeline, not a runnable CFD case.
- **No Blender node graph.** The temperature-to-emission and colour-ramp wiring is stated in words, not shown as nodes. Do not reconstruct a node graph and present it as the author's.
- **Realism disputed, unanswered.** One comment questions whether Mach 6 produces visible glow at all; no reply exists in the evidence. Use the pipeline for visualization, and verify the physics separately before presenting the result as physically accurate.

## The human method, distilled

1. **Simulate first, shade second.** The flow fields are the source; Blender is the display.
2. **Export in 16-bit, in axisymmetric coordinates.** x along the axis, r outward, full dynamic range.
3. **Artistic colours, real shape and brightness.** The ramp is the artist's; the field is the simulation's.
4. **Leave a realism objection open when it is unanswered.** One comment, no reply, no settlement claimed.

**Depth status:** PARTIAL. Full post text plus the single comment. No solver, mesh, or Blender node detail, and the clip was not frame-reviewed. What would reach FULL: the OpenFOAM case setup and the Blender material node graph showing the temperature-to-emission and colour-ramp wiring. No existing OpenFOAM skill in the library; this is new.
