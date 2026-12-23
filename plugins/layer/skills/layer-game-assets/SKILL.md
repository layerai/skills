---
name: layer-game-assets
description: "Use when producing in-game characters and props with Layer: heroes, NPCs, enemies, bosses, mascots, creatures, items and props. Also when a cast must stay on-model across many images, when a set of sprites must share one canvas size and ground line, or when a character must be split into parts for a skeletal rig. Keywords: character art, NPC, enemy, mascot, cast, on-model, consistency, prop, item, sprite set, Spine, rigging."
license: MIT
---

# Layer Game Assets

## Overview

Game art differs from illustration in one way that governs everything: it has to sit in a system. A
character shares a cast, a prop shares a set. A beautiful asset that does not match its neighbours is
a defect.

Generation mechanics are in the `layer` skill and prompt craft is in `layer-image`. This skill covers
characters, casts, props, and rig-ready parts. Backgrounds and parallax are in `layer-environments`,
buttons, panels and icons in `layer-game-ui`, isometric and hex tiles in `layer-tilesets`, pixel art
in `layer-pixel-art`, and tiling surfaces in `layer-textures`.

If a sibling skill named here is missing from your available skills, ask the user to install it
(`npx skills add layerai/skills --skill <name>`); unattended, proceed from tool schemas and flag the
gap.

## Quick reference

| Need                              | How                                                                                 |
| --------------------------------- | ----------------------------------------------------------------------------------- |
| A cast that holds its design      | Approved anchor attached as `reference_image`, model filtered for `image_editing`   |
| A cast that grows for months      | Train a reference set (`layer-reference-sets`)                                      |
| Isolated sprite or prop           | `remove_background: true`, with the prompt worded for the model (see Props)         |
| A set sharing one size and ground | `output_fit: {canvas: "FIXED", trim: true, width, height, anchor: "BOTTOM_CENTER"}` |
| Another angle of an approved one  | `camera` on a `multi_angle` model (`layer-image-editing`)                           |
| Parts for Spine                   | Neutral, limbs-apart pose, then `split_into_layers` (`layer-image-editing`)         |

## Characters and casts

A character prompt must name the **role** before the look. An enemy grunt, a shopkeeper, and a raid
boss are read differently by players, and silhouette carries that read before any detail does. State
silhouette explicitly: bulk, stance, and the one shape that identifies them at a glance.

Then pin the production terms a prompt cannot leave to chance: full body or portrait, view (front,
three-quarter, side), background treatment, and whether the pose is neutral for reference or dynamic
for key art.

A cast is the hard part. Writing the same adjectives twice does not produce the same character, and
seeds do not carry across prompts. Two things work:

1. **Anchor image.** Approve one hero image, then drive every sibling with it attached as
   `reference_image`, filtering for `image_editing`, which is the capability for art that must
   reproduce a provided subject. `style_reference` transfers a look only and will not keep the
   character, which is the usual reason an anchored cast still drifts.
2. **Trained style.** For a cast that will grow over weeks, train a reference set on approved art and
   apply it to every run. See `layer-reference-sets`.

The first is right for a handful of assets this week. The second is right for a live game.

Either way, write the set as a **baseline and a delta**. Look at the approved image, list what must not
change (proportions, camera, light, named parts, colours), keep that text identical in every run, and
vary only the last clause. Do not attach a `pose`, `depth` or `canny` map taken from the approved image
when the pose is the thing changing: it holds the old one.

For a cast that shares scenes, approve one lineup at a single scale, beside a door or a counter, and
attach it whenever two or more appear. Separate anchors carry identity, not relative height.

## Turnarounds and reference views

Make every view from the approved hero, never from the previous view, so errors do not stack. Use a
`multi_angle` model with `camera` (`layer-image-editing`) and one shared `output_fit`, then compare head
and ground lines across the views. Add a close-up of the face or signature detail.

Give later runs the separate views. The assembled sheet, made with `compose_image`, is for people: a
model handed a grid may copy the grid. Check each view for an extra hand or a stray prop before reusing
it, since every run that references it inherits the mistake.

## Props and sprite sets

Anything the engine composites needs a clean edge. Set `remove_background: true` on the run and pass it
to the estimate too. Never write "transparent background" in the prompt: it is not a setting, and can
come back as a painted checkerboard. The setting stays on for every model; what to write in the prompt
depends on `native_transparency` in the model's `get_model` capabilities:

- **True:** the setting asks the model for its own alpha and no removal run follows, so a background
  colour you name can stay in the image. Write "isolated, nothing behind it, no scenery, no shadow" and
  name no colour.
- **Otherwise:** Layer chains background removal onto every output as its own billed run. Write "isolated
  on a flat solid magenta background, no scenery, no shadow, no gradient", or another colour the asset
  does not use, so the cut is clean.

If a colour did come back behind the asset, run a `background_removal` model on that file rather than
rerolling it.

Check the cutout over a strong colour and over dark, not on the thumbnail: stack it on a plain fill with
`compose_image`, which spends no Creative Units. Look for pale fringes, and for glass, smoke or soft
shadow that turned solid or vanished.

A set must also share a size. Set `output_fit` with `canvas: "FIXED"`, `trim: true`, a `width` and
`height` no smaller than the generated image, and `anchor: "BOTTOM_CENTER"`. The trim drops the empty
margin, so every sprite's feet stand on the same point and the engine needs no per-asset offsets. By
default nothing is resized and anything past the canvas is cut off, so to deliver smaller, scale the whole
set down by one factor afterwards. `scale: "FIT_AND_PAD"` instead fills the canvas with each asset, which
suits icons but makes a dagger as tall as a spear. For each asset cropped to its own bounds, use
`trim: true` with no `canvas`.

Hold a prop set together by naming its shared grammar in every prompt: view angle, outline weight,
palette, material finish, and scale against a reference object ("a sword about as long as the hero
is tall").

## Rig-ready characters

A character destined for Spine or a skeletal rig needs its parts separable. Generate the character
in a neutral, limbs-apart pose so no part occludes another, on a flat background, then separate the
parts with `layer-image-editing` using `split_into_layers`.

Occlusion is the thing to get right up front: a crossed arm or a cloak covering the torso means the
hidden geometry does not exist in any layer, and no amount of splitting recovers it. Say
"arms clear of the body, legs apart, cape swept behind and clear of the torso" in the prompt.

## Worked example

"Three shopkeeper NPCs matching our approved hero, delivered as sprites at one size."

1. The approved hero already has a `file_id` from its original run.
2. `list_models` with `filter.use_case: "text_to_image"` and
   `filter.capabilities: {image_editing: true}` (an object of booleans, not a list of names). Take
   the first result, and read `native_transparency` from `get_model`.
3. One run per NPC. Each attaches the hero as `reference_image`, sets `remove_background: true` and
   `output_fit: {canvas: "FIXED", trim: true, width: 1024, height: 1024, anchor: "BOTTOM_CENTER"}`, and puts role
   and silhouette first: "Village blacksmith shopkeeper NPC, broad and short, heavy leather apron,
   arms folded. Full body, three-quarter front view, neutral standing pose, same rendering, line
   weight and palette as the reference. Isolated, nothing behind the figure, no scenery, no
   shadow." Unless `native_transparency` is true, replace "nothing behind the figure" with "on a flat solid
   magenta background", or another colour no NPC wears.
4. The three runs differ only in prompt, so one `estimate_model_run_price` times three prices the job.
   Above 20 CUs, show the total and wait for an explicit yes.
5. Execute, poll at `poll_interval_seconds`, and review the three side by side at in-game scale
   against the hero, not one at a time at full size.

## Common mistakes

- Rewriting the same description and expecting the same character.
- Using `style_reference` to hold a character; it carries the look, not the design.
- Prompting for a transparent background instead of setting `remove_background`.
- Naming a background colour on a model with `native_transparency`, which can leave it in the image.
- Delivering a sprite set at mixed canvas sizes and ground lines.
- Generating a rig-ready character in a pose where limbs occlude the torso.
- Leaving background treatment unstated on an asset that will be composited.
- Judging a cast member alone instead of beside the anchor.
- Passing an assembled character sheet as a reference instead of its separate views.
- Rewording the shared part of the prompt from one set member to the next.
