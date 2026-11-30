---
name: blender-batch-renamer-naming-cleanup
description: "Clean up Blender names with the built-in Batch Renamer exactly as Ryan King Art demonstrates: press Ctrl+F2, pick Selected or All scope and the data type (objects, collections, materials), then apply find and replace (mind the case-sensitivity trap), set name as new name, prefix, or suffix, strip spaces, digits, or punctuation from the start or end, and change case, chaining operations with the plus button into one naming rule. Trigger when a Blender file's object, collection, or material names need batch cleanup before export or import validation."
---

# Blender Batch Renamer Naming Cleanup (Ctrl+F2)

## Purpose

This skill reconstructs the exact workflow Ryan King Art demonstrates for Blender's built-in Batch Renamer, with every operation shown on a named example. Every phase has three parts: **Do** (the action), **Check** (how the human verifies it), and **Why** (the principle). The core method is: open the Batch Renamer, pick the scope and the data type, apply one renaming operation at a time, and chain operations with the plus button when one pass is not enough.

## Source

Creator: Ryan King Art. Video: "How to Use Blender's Batch Renamer" — https://www.youtube.com/watch?v=gwOmE5nUrtk (uploaded 2026-11-29, 443 seconds). Evidence: full ASR English captions, 233 segments, retrieved via the video summarizer (metadata only, no media download). Scout audit 2026-11-29, audit 8, FULL. No Blender version is stated in the captions.

## Tools used

Blender, Batch Renamer (built-in, opened with Ctrl+F2). No Blender version is stated. All operation names, examples, and outcomes below are quoted or paraphrased from the captions; no operation is invented.
## AAA studio practice

**Blender Studio, naming conventions.** Blender Studio publishes its file-naming guidelines as production practice: no caps, no gaps (lowercase, no whitespaces), underscores allowed as spacing, dashes to separate items, hierarchy retained from wide to narrow context, and dot notation for a different representation or variant of an asset. Main asset files follow `{type}-{asset name}-{task}.blend` (for example `char-gabby-rigging.blend`), versions appear only on renders and exports, and the main asset files "should rarely be touched by hand" because they are meant to be written by the asset pipeline. The transferable discipline is that the convention is written down, machine-readable, and enforced by the pipeline, not remembered per artist: the Batch Renamer in this skill is the manual end of that same discipline, and a convention that lives only in one artist's head will drift the first time a file is handed on. Source: https://studio.blender.org/tools/naming-conventions/introduction

**Blender Studio, in-file datablock naming.** The Blender Studio pipeline docs go further inside the file: separators keep a consistent meaning (`-` separates prefixes from each other and from the rest of the name, `.` separates symmetry sides and asset variants, `_` separates parts of the base name), and every datablock across the whole production must carry a unique namespace identifier, the asset name or a shortened version of it, which "should be enforced by add-ons wherever possible", because the Library Override system relies on linked hierarchies coexisting in one namespace without collisions. The transferable discipline for this skill is the namespace check: after a batch rename, every object, collection, and material in the file should still carry the asset identifier, and a rename that strips it (for example a Set Name pass that replaces the whole name) has broken the file's identity even if every name looks clean in the Outliner. Note, labeled inference: the Studio docs describe file names and datablock names in a film pipeline, not the Batch Renamer's find-and-replace UI; applying the namespace rule to Batch Renamer output is the auditor's transfer, not a Studio statement about this tool. Source: https://projects.blender.org/studio/blender-studio-pipeline/pulls/149.diff

**Studio naming add-ons, validation as a gate.** The Blender Extensions listing for NoDot Names describes the add-on form of the same discipline: presets for Unreal (`SM_`, `M_`, `T_`), Unity, and a Studio Pipeline convention, live renaming that converts Blender's default `.001` duplicates into a configured convention, and a Project Validator that scans datablocks for naming violations (prefix, case, separator, object/data mismatch). The transferable discipline is validate-before-export: a rename is not finished when the Outliner looks right, it is finished when a validator pass over the same scope reports zero violations, because the violations a human eye misses (a case mismatch, a missing prefix, an object/data name mismatch) are exactly the ones that break an importer downstream. Source: https://extensions.blender.org/add-ons/nodot-names/

**Agent automation (agent-written checks, no creator values invented).** Write `naming-manifest.json` beside the .blend file before renaming, recording the chosen convention (separator, case rule, prefix per data type, namespace identifier) and the ordered chain of Batch Renamer operations exactly as the author chains them with the plus button. Then run these gates, all scriptable headlessly with `blender --background <file>.blend --python check_names.py`: (1) case-sensitivity preflight, run the find string against a copy of the file with the case button on and off and record both match counts, so a zero-match rename is diagnosed before the real pass, never after; (2) before/after diff gate, dump the full old-name to new-name map for the chosen scope and data type to JSON, and require a human-readable diff review before the rename is applied to the working file; (3) namespace gate, every renamed datablock must still contain the recorded namespace identifier, and any Set Name pass that drops it fails; (4) uniqueness gate, the count of automatic `.001`-style suffixes after the rename is recorded, and a suffix count that grows between runs is flagged as a collision the rename created rather than cleaned. No convention value from Blender Studio is imposed on the author's examples: the Studio rules are lowercase file names, while the author's demonstrations use spaces and title case, so the manifest records the project's own convention and the gates check against that record, not against the Studio's.

## Phase 1: Open the Batch Renamer and pick the scope

**Do**
1. Press Ctrl+F2 to open Blender's Batch Renamer. "To activate Blender's batch renamer, you want to press Control F2" (captions, verbatim).
2. Pick the scope: "Selected" or "All". "If you change it to all, it's going to rename all of the objects in the scene. If you change it to selected, it's only going to affect the selected objects" (captions, verbatim).
3. In the demonstration, the author sets the scope to All.

**Check**
- The Outliner shows which objects the rename will touch. The author opens the Outliner "so you can see all the objects' names" (captions, verbatim) before renaming.

**Why**
Scope first, operation second: the scope decides the blast radius, and the Outliner is the check that the scope is what you think it is.

## Phase 2: Pick the data type to rename

**Do**
1. As well as objects, "you can also rename other types of data. So, for example, you could rename collections of objects, and that'll rename the collections. You could rename the materials and many other things in the Blender file" (captions, verbatim).
2. In the demonstration, the author leaves the data type set to Objects.

**Check**
- The data-type setting matches the thing being renamed: objects, collections, materials, or another data type. No other data type is demonstrated.

**Why**
The renamer is a data renamer, not only an object renamer: the same four operations apply to collections and materials, so one tool covers the naming cleanup for the whole file.

## Phase 3: Find and replace, with the case-sensitivity trap

**Do**
1. Pick the Find and Replace type. In Find, type the text to find; in Replace, type the replacement. Demonstration: find "cube", replace with "square", click OK: "all the cube objects, they were renamed to square. So, square and then .001, 2, 3, and so on" (captions, verbatim).
2. Note the case-sensitive button: with it on, "it's only going to rename it if it has a capital letter" (captions, verbatim).
3. Demonstration of the trap: find "object", replace with "3D model", case sensitivity on, search text lowercase "o": "you can see it didn't actually rename all these objects" (captions, verbatim). Redo with case sensitivity off, or with a capital "O", and the rename lands: "renamed all the objects to 3D model" (captions, verbatim).

**Check**
- After OK, the Outliner shows the new names with Blender's automatic numeric suffixes (.001, .002, and so on) where names would otherwise collide: "there can't be any objects with the same exact name" (captions, verbatim).
- If nothing renamed, check the case-sensitivity button and the case of the search text before assuming the tool failed.

**Why**
Case sensitivity is the silent failure mode of find-and-replace: the operation runs, renames nothing, and reports no error. The author's two-pass demonstration is the diagnosis procedure for exactly that failure.

## Phase 4: Set name (new name, prefix, or suffix)

**Do**
1. Pick the Set Name type. It has three methods: "You can create a completely new name or you can just add something at the very beginning, which is the prefix, or you can just add something at the very end, which is the suffix" (captions, verbatim).
2. New name demonstration: type "my 3D model", click OK: every object becomes "my 3D model" plus automatic numeric suffixes, then undo with Ctrl+Z.
3. Prefix demonstration: add "my 3D model " (with a trailing space) as a prefix: "you can see it says my 3D model at the beginning of every single object. So my 3D model Suzanne, my 3D model square, and so on" (captions, verbatim). Undo.
4. Suffix demonstration: add " blender" (with a leading space) as a suffix: "at the very end, there is a space and then blender at the end of every single model" (captions, verbatim). Undo.

**Check**
- New name: every object shares the base name with a unique numeric suffix. Prefix: the prefix appears at the start of every name, with the space preserved. Suffix: the suffix appears at the end of every name, with the space preserved. The author undoes each demonstration with Ctrl+Z before the next, so each check is on a clean state.

**Why**
Prefix and suffix preserve the existing name while adding a marker; a new name discards it. The trailing and leading spaces in the demonstrations are load-bearing: without them, the marker runs into the old name.

## Phase 5: Strip characters (spaces, digits, punctuation, from start or end)

**Do**
1. Pick the Strip Characters type. It removes a chosen character class "from the starting or the ending" (captions, verbatim). Classes: "spaces, digits, which are numbers, or punctuation, which are different like random characters" (captions, verbatim).
2. Spaces from the start: add extra spaces to names, strip spaces from the start, click OK: "those extra spaces were removed" (captions, verbatim).
3. Spaces from the end, then digits from the end: add random numbers to the ends of names, strip digits from the end: "it got rid of the digits. However, you can see it still added the .001 002 and so on because all the objects have to have separate names" (captions, verbatim).
4. Punctuation from the end: add slashes, an at symbol, and a hashtag to names, strip punctuation from the end: "it cleaned it up and got rid of them" (captions, verbatim).

**Check**
- The named character class is gone from the named end, and only from that end. The automatic numeric suffixes remain, because Blender still requires unique names.

**Why**
Strip is the cleanup operation: it removes the junk characters that accumulate in imported or generated names, from exactly one end, without touching the meaningful part of the name.

## Phase 6: Change case, then chain operations with the plus button

**Do**
1. Pick the Change Case type: "you can make everything uppercase or lowercase" (captions, verbatim). Demonstration: uppercase, then lowercase, then title case ("the very starting word is always going to be a capital letter", captions, verbatim).
2. Chain operations: press Ctrl+F2 again, "click on the plus here and you can add multiple operations" (captions, verbatim).
3. Chained demonstration, three operations at once: (a) strip digits from the start, (b) strip punctuation from the end, (c) change case to lowercase. Click OK: "it made everything lowercase. It also got rid of those numbers at the starting and then also those weird characters at the end" (captions, verbatim).

**Check**
- Each operation's effect is visible in the final names: digits gone from the start, punctuation gone from the end, all lowercase. The chain runs in the order listed.

**Why**
Chaining turns four small operations into one naming rule: strip the junk from both ends, then normalize the case, in a single pass. A naming convention that needs three separate renames will drift; a chained rule can be reapplied identically.

## Failure modes

- Renaming All when Selected was meant, because the scope was not checked in the Outliner first.
- A find-and-replace that renames nothing, caused by the case-sensitivity button plus a mismatched search-text case, misread as a tool failure.
- A prefix or suffix without its leading or trailing space, so the marker runs into the old name.
- Running three separate renames for one naming rule, instead of chaining them into one reapplyable rule.

## The human method, distilled

1. Scope first (Selected or All), data type second, operation third; check the scope in the Outliner before committing.
2. When a find-and-replace renames nothing, check case sensitivity and the case of the search text before anything else.
3. Undo between demonstrations, so each operation is judged on a clean state.
4. Chain the operations into one rule (strip, strip, case) instead of running three separate renames.

**Depth status:** FULL. The ASR captions cover the whole video (233 segments), every operation is demonstrated with a named example, and the case-sensitivity trap plus the chained-operation demonstration are both shown with their outcomes. The only unknown is the Blender version, which the captions do not state. No media download was needed: the captions are the transcript.
