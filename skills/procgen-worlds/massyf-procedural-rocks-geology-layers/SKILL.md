---
name: massyf-procedural-rocks-geology-layers
description: "Generate procedural rocks with Massyf: define the rock's geology as layers once, let the same layer definitions drive shape, splitting, and weathering so a cliff reads its own history, remesh before fine-noise detailing, and close the base with the Remesh node's Open Bottom toggle on steep slopes. Trigger when rocks must be geologically readable instead of shaped silhouettes, or hollow asset-pack rocks must not show their insides on a slope."
---

# Massyf Procedural Rocks: Geology Layers First, Remesh Before Detailing

## Purpose

This skill reconstructs the Massyf workflow from Renderville's "I made a tool for creating procedural rocks. What do you think?" (r/proceduralgeneration, 2026-12-03) so another agent can use the same ideas: define the rock's geology as layers first, then let the same layer definitions drive shape, splitting, and weathering, so a cliff reads its own history. Every phase has three parts: **Do** (the action), **Check** (how the human verifies it), and **Why** (the principle). The core method is: layers are the single source of truth; shape, split, and weathering all read the same definitions.

## Source

Creator: Renderville, author of Massyf. Free early-access version for Windows; download at massyf.com.

Source: https://www.reddit.com/r/proceduralgeneration/comments/1ybponv/i_made_a_tool_for_creating_procedural_rocks_what/ (r/proceduralgeneration post 1ybponv, score 257, 36 comments reported, 25 retrieved, posted 2026-12-03 04:20 ET).

Evidence: all 25 retrieved comments, most of them the author's answers. The post itself has no body text; all technique is in the comments. The native Reddit clip was not frame-reviewed, and no workflow detail here depends on it. The Massyf download page was not opened (no live browser in the scout loop); no claim depends on it. Two commenter questions (are details mesh or normal; is there geometry edge detection for wear) went to an author reply that was removed, so no answer to either question is claimed here.

## Tools used

Tools used: **Massyf** (procedural rock tool, free early-access Windows build). Nodes named: a **Remesh** node, with an **Open Bottom** toggle; layering nodes that share rock-layer definitions; fine-noise detailing after the Remesh node. No other node names and no parameter values are stated.

## Phase 1: Define the rock as layers, then shape it with nodes

**Do**
1. Shape the cliff with nodes, and define how the rock is layered. The author: "You can shape the cliff with nodes, but you can also define how the rock is layered. Several nodes use those same layers."
2. Give a cliff a softer layer between two harder ones as the working example: "For example, you can give a cliff a softer layer between two harder ones."
3. Let the layers drive the breaks: "The rock is more likely to split along that boundary, and the softer layer can weather back and leave a ledge." The author repeats the same example in a second comment: "the rock is more likely to split along the edge of a softer layer, and weathering can wear that layer back until the harder rock above it sticks out as a ledge."

**Check**
- The check is geological readability: "You can look at a cliff and read some of its history from the shape alone." The author states this as the point of the tool: "That geologist example gets at what I find interesting too."
- The SpeedTree comparison is the commenters' framing, endorsed by the author: "I like the 'SpeedTree for rocks' comparison." No rock-type coverage claim is made: "Covering every rock type and all the ways it can wear down would be a huge project, but that's exactly the kind of detail I like working on."

**Why**
Layers are the single source of truth: shape, split, and weathering all read the same definitions, so a ledge is not painted on, it is what a soft layer between hard layers does. A rock tool that only shapes silhouettes cannot produce that reading; a tool that starts from geology can.

## Phase 2: Remesh before detailing, and close the base when the slope demands it

**Do**
1. Place the Remesh node before the final detailing: "It is placed before the final detailing with fine noise to close the mesh" (from the author's answer on open bottoms, quoted in full in the Check below).
2. Turn off Open Bottom for a steep slope: "For a steep slope, you can turn off 'Open Bottom' in the Remesh node". That gives the rock "a flat base, so even if the downhill side sticks out, you won't see inside."
3. Sink the rock into the slope as far as needed: "The base doesn't automatically follow the terrain or another mesh, but you can sink the rock into the slope as far as you need."

**Check**
- The question that prompted this phase, from a commenter: "are these closed all round so you can sink them into the terrain, or can the base conform to a terrain or another mesh? We've had hollow asset pack rocks where you could look right inside on a steep slope."
- The author's full answer: "Yes, you can leave the bottom open or close it. For a steep slope, you can turn off 'Open Bottom' in the Remesh node (It is placed before the final detailing with fine noise to close the mesh). That gives the rock a flat base, so even if the downhill side sticks out, you won't see inside. The base doesn't automatically follow the terrain or another mesh, but you can sink the rock into the slope as far as you need."
- The limit is stated plainly: no terrain conforming. Sinking is the workaround, and it is the author's, not an inference.

**Why**
Order matters: remesh before fine-noise detailing, so the detailing works on a closed, even mesh instead of fighting the raw shape. And a flat base is a contract with the terrain: the rock will not show its hollow inside, but it will not hug the ground either, so placement is the user's job.

## Phase 3: Ship the early-access build, and leave the open questions open

**Do**
1. Release the free early-access version for Windows: "Yep! The free early access version is already out for Windows. You can download it here." Asked whether the author plans to release it, that is the answer; no price, license, or other platform is stated.
2. Leave two commenter questions unanswered in the retrieved evidence. A commenter asks: "1. are the details mesh or normal 2. do you have geometry edge detection for wear", then reports "i saw your response idk why mod removed your comment" and re-asks. The removed reply is not in the retrieved comments, so no answer to either question is claimed in this skill.
3. Note the other plug without following it: a commenter links their own smaller-scale rock tool (studiograylake.com/rocklab, not opened). No comparison is claimed.

**Check**
- The release check is the download link itself, stated by the author. Whether the build runs, and what it contains beyond the nodes named here, is not verified in this run.
- The unanswered questions are the depth limit of this skill, stated rather than filled: mesh-vs-normal detailing and edge detection for wear are unknown from the retrieved evidence.

**Why**
An early-access tool post is a working demo plus a conversation: the geology-layer idea and the Remesh order are shared, the two hardest implementation questions are asked and, in the retrieved evidence, unanswered. Claiming answers would invent the tool's internals.

## The human method, distilled

1. **Geology first.** Layers defined once, used by shape, split, and weathering nodes alike.
2. **Remesh, then detail.** Remesh node before fine-noise detailing; Open Bottom off for a flat base on steep slopes.
3. **Sink, don't conform.** The base does not follow terrain; sink the rock into the slope.
4. **Say what is unanswered.** Mesh-vs-normal and edge detection were asked; the author's reply was removed, and no answer is claimed.

**Depth status:** PARTIAL. All 25 retrieved comments, with named nodes, the layer example, the Remesh order, and the base behavior. No other node names, no parameter values, 11 of 36 comments unretrieved, and the clip was not frame-reviewed. What would reach FULL: the full node list with parameters, the mesh-vs-normal and edge-detection answers, and the early-access build itself.
