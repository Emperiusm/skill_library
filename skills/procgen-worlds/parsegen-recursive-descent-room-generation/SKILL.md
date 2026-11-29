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
