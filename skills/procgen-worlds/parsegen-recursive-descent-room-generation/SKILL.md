---
name: parsegen-recursive-descent-room-generation
description: "Generate procedural rooms with ParseGen the way dev-rygy builds The Labyrinth: pre-place Blueprint 1x1 cells that mark where rooms will go, using Delaunay Triangulation, pathfinding, and Drunkard's Walk patterns defined by the developer, then fit room shapes onto those patterns with a second pass modeled after recursive descent parsing, so any desired room shape can be generated at little efficiency cost. Trigger when a procedural generator must produce arbitrary room shapes from developer-defined placement patterns."
---

# ParseGen Recursive-Descent Room Generation (The Labyrinth)

## Purpose

This skill reconstructs the exact workflow dev-rygy describes for The Labyrinth, a procedural generator worked on for over 2 years. Every phase has three parts: **Do** (the action), **Check** (how the human verifies it), and **Why** (the principle). The core method is: pre-place blueprint cells that mark where rooms will go, then fit room shapes onto those patterns with a compiler-style parser, so any desired room shape can be generated at little efficiency cost.

## Source

Creator: dev-rygy. Post: "My procedural generator now generates rooms using parsing" — https://www.reddit.com/r/proceduralgeneration/comments/1y76o5v/my_procedural_generator_now_generates_rooms_using/ (score 67, 1 comment, retrieved, non-technical). Video: https://v.redd.it/zdkc8txak84i1. Blog: https://ryancarpenterpf.dev/blog/parse-gen-blog/ (linked in the post; not opened in the scout run, so no claim here depends on it). Scout audit 2026-11-29, audit 5, PARTIAL.

## Tools used

Unity (per the planned Asset Store release; no Unity version stated), Delaunay Triangulation, pathfinding, Drunkard's Walk, a recursive-descent-style parser (ParseGen). Do not invent a grammar, code, shape examples, or efficiency measurements: none is given.
## AAA studio practice

**GDC 2015, The Power and Peril of PCG (Gillian Smith and Julian Togelius, AI Summit).** The GDC talk treats grammars as a first-class PCG family alongside constructive methods, search, and constraint satisfaction, and uses Spelunky and Diablo 3 as its worked constructive examples: Spelunky builds levels from designer-made room templates placed under neighbourhood constraints so edges align and entrances connect, guaranteeing a traversable level, while Diablo 3 is presented as the extreme constructive case, "pages of lookup tables" building the entire dungeon at runtime, highly customized and hard to debug. The talk's practical advice, carried through the slides, is to choose the PCG approach by what guarantees it gives, to use PCG to help designers rather than replace them, and to invest in debugging and visualization strategies, because a generator whose failures cannot be seen cannot be fixed. The transferable discipline for ParseGen is the guarantee-first framing: the parser grammar should be judged by the guarantees it can state (every room reachable, every shape in the catalogue generatable, every blueprint pattern fittable), and the debugging view (the blueprint grid plus the fitted shapes, side by side) is part of the tool, not an afterthought. Source: https://archive.org/download/GDC2015Togelius/GDC2015-Smith-Togelius.pdf

**Guerrilla Games, Horizon Zero Dawn (GDC 2017, GPU-Based Run-Time Procedural Placement).** Jaap van Muijden's GDC 2017 talk describes a GPU-based procedural placement system that dynamically creates the world around the player, assembling fully-fledged environments (not only rocks and trees, but sounds, effects, wildlife, and gameplay elements) from a graph editor where artists define the procedural placement rules, with GPU algorithms creating a dense world on the fly. The demonstrations Guerrilla chose to show were artist control, not automation for its own sake: painting in a tree line, redirecting roads, moving mountains, and changing a desert into a tropical swamp were all shown as edits to the same rule graph, with hand-authored assets preserved inside the generated world. The transferable discipline for ParseGen is the same two-layer split this skill already has: the developer defines the placement patterns (Guerrilla's rule graph, ParseGen's Blueprints), the generator fills them, and an artist or designer edit to a pattern must regenerate the world without destroying hand-authored work. Source: https://80.lv/articles/the-procedural-nature-of-the-horizon-zero-dawn?amp=1

**Hello Games, No Man's Sky (GDC 2017 and production reporting).** Sean Murray's GDC 2017 account of No Man's Sky describes a universe generated from mathematical rules rather than stored: a compact numerical input passed through the same deterministic rules reproduces the identical planet for any player, and the generation stack combines noise functions for terrain with L-systems, a grammar-based method, for plant life. Production reporting on the same pipeline describes the tooling that made it usable: artists built prototypes in the team's own engine toolset and clicked "view variants" to generate hundreds of variants of a tree, all reasonably consistent within a style, so the rules were tuned by looking at outputs, not by reading code. The transferable discipline for ParseGen is variant review as the tuning loop: generate the full catalogue of room shapes from one blueprint set, view them as a contact sheet, and tune the grammar where a shape is missing or wrong, rather than tuning one room at a time. The "18 quintillion planets" scale figure is the game's stated addressable space, cited as scale context, not as a claim about ParseGen. Sources: https://kotaku.com/how-a-seemingly-impossible-game-is-possible-1592820595 and https://scihub101.com/gaming/how-procedural-generation-creates-infinite-game-worlds

**Agent automation (agent-written checks, no creator values invented).** Write `parsegen-manifest.json` beside the generator, recording the grammar as data, not as prose: each production rule with its name, its expansion, and its probability weight if the grammar uses one (recorded as found in the code, or "unweighted" if none is stated), plus the blueprint pattern set used for testing. Then run these gates: (1) determinism gate, generate the same blueprint pattern twice from the same seed and require byte-identical room output (hash the generated room data, not the screenshots); (2) connectivity gate, run the skill's own pathfinding over every generated layout and require every room reachable from the entrance, failing the layout, not the test, when a room is isolated; (3) catalogue-coverage gate, generate from a fixed test blueprint set and record which desired room shapes appear and which never appear, so the "any room shape desired" claim becomes a measured coverage list instead of an assertion; (4) efficiency log, record generation time and room count per run in a growing log file, with no pass threshold claimed, because the author's "little cost to efficiency" is unmeasured in the source and stays unmeasured until this log exists. No grammar, code, shape example, or efficiency measurement is invented: the author's blog was not opened in the scout run, and the manifest records only what the code, when obtained, actually contains.

## Phase 1: Pre-place Blueprints with three generation techniques

**Do**
1. Pre-place Blueprints: "1x1 cells that occupy space and mark where rooms will go" (post text, verbatim).
2. Define Blueprint patterns as a developer, "using multiple techniques such as Delaunay Triangulation, pathfinding, and Drunkard's Walk" (post text, verbatim). No technique is assigned to a specific pattern in the post, and no assignment is assumed here.

**Check**
- The blueprint cells mark room positions before any room shape exists. No blueprint image or pattern example is given in the retrieved text.

**Why**
Separating "where rooms go" (Blueprints) from "what shape rooms are" (ParseGen) is the two-pass design: placement decisions are made once, and shape fitting works against a fixed pattern instead of deciding placement and shape together.

## Phase 2: Fit room shapes with ParseGen, a recursive-descent-style parser

**Do**
1. Run the second pass, ParseGen, which "fits room shapes onto blueprint patterns using a parser modeled after recursive descent, an algorithm common in compilers" (post text, verbatim).
2. Claim the capability plainly: "Essentially the algorithm can generate any room shape desired with little cost to efficiency" (post text, verbatim). No efficiency measurement, grammar, or shape example is given.

**Check**
- Room shapes fit the blueprint patterns in the clip. No shape catalogue or timing number is stated.

**Why**
Borrowing recursive descent from compilers is the design bet: a parser that consumes a pattern and emits a shape can express any room shape the grammar allows, instead of hard-coding a fixed set of room templates. The "little cost to efficiency" claim is the author's, unmeasured in the retrieved text.

## Phase 3: Plan the release (Asset Store plus free GitHub version)

**Do**
1. "I plan to release this tool as an asset on Unity's Asset Store in Q1 of 2027, along with a free version on GitHub" (post text, verbatim).
2. "The Asset Store version will get ongoing updates and support" (post text, verbatim). The free version's scope is not stated.

**Check**
- Release status at the time of posting: planned, not released. Do not treat ParseGen as obtainable.

**Why**
The dual release (paid with support, free on GitHub) is the distribution plan, stated before release. It is recorded as a plan, not as availability.

## Failure modes

- Deciding placement and shape in one pass, so shape fitting has no fixed pattern to work against.
- Hard-coding a fixed set of room templates instead of expressing shapes through the parser.
- Treating ParseGen as released and obtainable before its planned Q1 2027 release.

## The human method, distilled

1. Split generation into two passes: mark where rooms go, then fit shapes onto the marks.
2. Borrow the parser from compilers instead of inventing a room-shape language from scratch.
3. State the capability claim (any shape, little efficiency cost) in the open, where it can be tested.

**Depth status:** PARTIAL. The two-pass design, the three placement techniques, the parser model, and the release plan are stated by the author. No grammar, code, shape examples, or efficiency measurement is given, and the blog was not opened. What would reach FULL: the blog's grammar and worked examples, or the code.
