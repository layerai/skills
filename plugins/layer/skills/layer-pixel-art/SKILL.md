---
name: layer-pixel-art
description: "Use when making pixel art with Layer: sprites, retro game characters, pixel icons, pixel tiles, or a sprite sheet and walk cycle. Also when generated pixel art comes back blurry, anti-aliased, or at the wrong grid size, and when packing separate frames into a sheet or cutting an existing sheet into frames. Keywords: pixel art, sprite, sprite sheet, spritesheet, 16-bit, 32x32, walk cycle, animation frames, palette, dithering, pack, split."
license: MIT
---

# Layer Pixel Art

## Overview

Pixel art is the generation task most likely to come back subtly wrong: a picture _of_ pixel art,
soft-edged and anti-aliased at an arbitrary grid, rather than pixel art. Getting it right is mostly
about excluding the defaults.

Layer ships two deterministic sprite-sheet utilities alongside generation. `pack_sprite_sheet`
assembles separate frame images into one uniform-cell sheet on a transparent background, and
`split_sprite_sheet` cuts a sheet into its cells in reading order. These are named directly rather
than discovered because they are first-party tools rather than models, with no competing
alternative in the catalogue.

Generation mechanics are in the `layer` skill. If a sibling skill named here is missing from your
available skills, ask the user to install it (`npx skills add layerai/skills --skill <name>`);
unattended, proceed from tool schemas and flag the gap.

## Name the grid and the palette

Both, every time, as numbers.

- **Grid**: "32x32 sprite", "16x16 tile". A model given no grid produces something pixel-ish at no
  particular resolution, which cannot be cleaned up afterwards.
- **Palette**: a count and a family. "Limited 16-colour palette, muted earth tones" constrains the
  output in a way "retro colours" does not.
- **Era**, when the user has one in mind: 8-bit NES-era flat colour, 16-bit SNES-era with shading
  ramps, or modern high-resolution pixel art. These look nothing alike.

## Exclude the defaults, in the prompt

The defects are predictable, so name them as exclusions: no anti-aliasing, no blur, no gradients, no
soft shadows, hard-edged pixels only, one pixel per cell. Where the model declares `negative_prompt`,
put them there instead.

Also state the background, since pixel art does not survive a sloppy cut. Set `remove_background: true` on
the run and read `native_transparency` in the model's `get_model` capabilities:

- **True:** the setting asks the model for its own alpha and nothing is removed afterwards, so a colour
  you name can stay in the sprite. Write "isolated, nothing behind it, no shadow".
- **Otherwise:** write "isolated on a flat magenta background, no shadow", or another colour the sprite
  does not use.

## Sprite sheets and walk cycles

Ask for the whole cycle as **one sheet in one generation**. Frames painted together share one pixel
grid, one palette, one scale and one ground line. Frames generated apart each get their own, and the
sprite shimmers and bobs when it plays.

1. Generate and approve **one** sprite first: the idle or standing pose, in the cycle's view.
2. Generate the sheet with the approved sprite attached as `reference_image`. Put these in the prompt:
   - **The grid**: "exactly 4 equal cells, 2 columns by 2 rows, no divider lines". Pick a canvas the cells
     divide evenly, and cells the pixel grid divides evenly: 1024 px in 2 columns is 512 px a cell, so
     a 32x32 sprite is drawn in 16 px blocks.
   - **Every pose, in order**, described by its limbs: "cell 1: near leg forward on its heel, far leg
     back". "Walking" is not a pose. In a side view say near and far leg, not left and right.
   - **The ground and the scale, as numbers**: "the standing foot rests on row 30 of 32, counted from the
     top, and the head is 9 rows tall, in every cell". Take the head height from the approved sprite. "Same size and position" gives the model nothing to measure.
     A pose in the air gets a foot row of its own.
   - **Room for the longest reach**, so a sword or a stride never crosses into the next cell.
3. `split_sprite_sheet` with the same `columns` and `rows`. Add `gif_fps` for a looping preview, and
   `gif_animation_per_row`, which more than one row requires: `true` when each row is its own action,
   `false` when the grid is one cycle. It costs no Creative Units.
4. Watch the loop. When the feet slide, the size pulses or two cells show the same pose, reroll the sheet
   with that instruction made firmer.

Start with four frames: contact and passing for one leg, then contact and passing for the other. All four on
one leg is only half a walk, and the legs jump when it loops. Eight frames add the down and up poses for
each leg; go there only if the motion needs it.

**Frame by frame is the fallback**, for changing one bad frame or when one sheet cannot hold the frames
at the size they need. Edit every frame from the **approved sprite**, never from the frame before it, since
chained edits drift. Name only the pose change, and keep the same `width`, `height` and `batch_size: 1`.
Then `pack_sprite_sheet` assembles them. It centres each frame in its cell and does not line up the
ground, so check the feet across the row.

When a trained pixel style is in play, attach it as `reference_sets` and omit `base_model_id`
entirely, so the server picks a model that can apply it.

## Down to the real size

The model draws a 32x32 sprite as large blocks on a big canvas. Keep that full-size file until last.
`output_fit` and `compose_image` resize smoothly and blur the blocks together, so do not use them to
reach 32x32. Do the final reduction with nearest-neighbour scaling in the user's own image tool or
engine, by the exact block size.

Going the other way, `split_sprite_sheet` cuts a user's existing sheet into individual frames, which
is the way to edit one frame of a sheet without touching the others. Leave `trim_transparent` off for
animation frames: a cycle stays registered only while every frame keeps its full cell.

High-resolution, non-pixel animation (painted or vector characters, directional cycles, Spine parts)
is `layer-sprite-animation`.

## Tiles

A pixel tile that repeats seamlessly is a tiling problem before it is a pixel problem: set
`tileability: true` with `tile_texture: "PIXEL"`, which joins the edges at no cost and snaps the
result to its own grid and palette. Read `layer-textures` for scale and visible repetition, and
`layer-tilesets` for isometric or hex tiles that snap to a map grid. Everything on this page about
grid, palette, and hard edges still applies.

## Worked example

"A 32x32 walk cycle for our knight sprite."

1. `list_models` with `filter.use_case: "text_to_image"` and `filter.capabilities: {image_editing: true}`,
   so the model also takes a reference. Take the first result and read
   `native_transparency` from `get_model`. The standing sprite's prompt is: "32x32
   pixel art sprite of an armoured knight, side view facing right, standing, limited 16-colour palette,
   16-bit era shading, hard-edged pixels, no anti-aliasing, no blur, no gradients, isolated,
   nothing behind it, no shadow". Unless `native_transparency` is true, "on a flat magenta background"
   replaces "nothing behind it" here and in the sheet's prompt. Set `remove_background: true`, 1024 x 1024.
2. Before running anything, `estimate_model_run_price` for the sprite and for the sheet in step 3, both with
   `remove_background: true`. The sheet's price is provisional until the sprite exists. Present the total,
   and above 20 CUs wait for an explicit yes. Then run the sprite and approve one.
3. Estimate the sheet again with the approved sprite as `reference_image`, then run it at 1024 x 1024 with
   `remove_background: true` and the same look wording, plus: "Walk cycle, exactly 4 equal cells, 2
   columns by 2 rows, no divider lines. Cell 1: near leg forward on its heel, far leg back. Cell 2:
   weight on the straight near leg, far leg bent and swinging past it. Cell 3: far leg forward on its heel,
   near leg back. Cell 4: weight on the straight far leg, near leg bent and swinging past it. Standing
   foot on row 30 of 32 from the top and head 9 rows tall in every cell." Use `batch_size: 2`, to have a choice.
4. `split_sprite_sheet` with `columns: 2`, `rows: 2`, `gif_fps: 8`, `gif_animation_per_row: false`.
5. Watch the GIF for sliding feet, a changing palette or missing armour. Reroll the sheet if it moved.
6. Hand over the four frames and the sheet at full size, with the 16 px block size stated for the
   nearest-neighbour reduction to 32x32.

## Common mistakes

- Omitting the grid size, then trying to downsample a soft image into pixels.
- Asking for a sheet with no cell count, poses, ground row or scale.
- Shrinking to the final size with `output_fit` or `compose_image`, which blurs the pixels.
- Forgetting the anti-aliasing and blur exclusions, which are the defaults being excluded.
- Generating frames one at a time when one sheet would hold them, so grid and scale drift.
- Generating an eight-frame cycle before a four-frame one works.
- Asking for a transparent background, which often comes back as a painted checkerboard, instead of
  setting `remove_background`.
- Naming a background colour on a model with `native_transparency`, which can leave it in the sprite.
- Packing a sheet by hand when `pack_sprite_sheet` produces uniform cells deterministically.
