---
name: layer-sprite-animation
description: "Use when animating a hand-painted, vector-style or HD 2D game character with Layer: idle, walk, run, attack, hit or death cycles, 4-direction or 8-direction sprites for a top-down or isometric game, or a character sprite sheet from a single approved design. Also when frames drift off-model, feet slide, or directions do not match. Keywords: sprite animation, animation cycle, walk cycle, idle, attack, 8-direction, 4-direction, turnaround, sprite sheet, flipbook, top-down, isometric."
license: MIT
---

# Layer Sprite Animation

## Overview

A sprite set is one character seen from several directions, doing several things, frame by frame,
and every frame has to be the same character standing on the same spot. Drawing frames one at a time
cannot hold that for HD art: there is too much detail to keep on-model. The reliable route is to
let the model hold identity twice, once across directions with a camera move and once across time
with a video clip, and only then cut frames.

Pixel art is different: its cycles are short and drawn as one sheet, in `layer-pixel-art`. Rigged
skeletal animation (Spine) splits a character into parts instead, in `layer-game-assets`. Generation
mechanics and the spend gate are in the `layer` skill; motion prompting is in `layer-video`.

`pack_sprite_sheet` and `split_sprite_sheet` are named outright below because they are Layer's
deterministic sheet utilities, tools rather than models, with no alternative to discover.

If a sibling skill named here is missing from your available skills, ask the user to install it
(`npx skills add layerai/skills --skill <name>`); unattended, proceed from tool schemas and flag the
gap.

## Quick reference

| Step                    | Tool or input                                                                         |
| ----------------------- | ------------------------------------------------------------------------------------- |
| One approved design     | `text_to_image`, neutral standing pose, isolated, at the game's camera pitch          |
| Directions              | `multi_angle` use case, approved design as source, `camera.yaw_degrees`               |
| Directions share a size | `output_fit`: `FIXED` canvas, `trim: true`, `anchor: "BOTTOM_CENTER"`, every run      |
| A cycle per direction   | `image_to_video`, the direction still as `first_frame` (and `last_frame` for an idle) |
| Frames                  | The clip's `file_id` in an image slot at `video_frame_seconds`, `batch_size: 1`       |
| The sheet               | `pack_sprite_sheet`, one row per direction                                            |
| An existing sheet       | `split_sprite_sheet` with the grid it was made on, `trim_transparent` off             |

## Directions from one design

Generate and approve one design first, drawn at the game's camera: side view for a platformer,
three-quarter top-down for an RPG. Then make every other direction from it by moving the camera, not
by re-describing the character.

`run_model` takes a structured `camera` on models whose `get_model` capabilities report
`camera_transform`; filter `list_models` with `filter.use_case: "multi_angle"` to find them.
Attach the approved design as the slot the model supports (`init_image` or `reference_image`) and set
`yaw_degrees`: 90 is a side view with the character facing the left of the
frame, 180 the back, 270 a side view facing the right. Eight directions step by 45. For a
top-down game keep one `pitch_degrees` on every direction, so the set shares a camera.

Generate every direction from the **original** front view, never from the previous direction, so
errors do not stack. Symmetric characters often need only five of eight directions, since engines
commonly mirror the left-facing ones; ask whether the game does before paying for all eight. Mirroring
moves the sword to the other hand and flips eyepatches, scars and lettering, so an asymmetric character
needs both sides generated. Name the files by where the character faces, not by
the angle.

Set `remove_background: true` and the same `output_fit` on every direction run: `canvas: "FIXED"`,
`trim: true` and `anchor: "BOTTOM_CENTER"`. The trim is what makes the feet land on one point; without it
the anchor lines up the whole picture, empty margin included. Leave `scale` unset, so nothing is resized
and the character keeps one height as it turns, and never make the canvas smaller than the generated
image, because whatever passes the edge is cut off. Run the approved front
view through the same model once with `camera` omitted (which keeps its view) and the same
`output_fit`, so the front shares the canvas too.

Leave headroom before animating. Whatever leaves the video frame is gone, so a raised sword or a jump
needs space: figure at about 60 percent of a square canvas, feet near 80 percent of the way down, the
same in every direction. For a 1024 px generation, a 1536 px canvas with `padding: 256` comes close to that. Then lay
the still over a flat plate with `compose_image`, so the clip has a plain background to key. For the plate,
`render_text` a single full stop with `color` and `background_color` set to the same colour, one the
character does not wear. If the figure still changes height between directions, rerun the odd one.

## Cycles from a clip

Animate each approved direction with `image_to_video`, passing it as `first_frame`. Whether to pin the
same still as `last_frame` depends on the action:

- **Idle:** pin it. The character returns to rest anyway.
- **Walk and run:** leave it off first. Pinned at both ends, a short clip tends to start from standing
  and stop again, which wastes the strides you need. Pin it only if the character drifts or turns.
- **Attack, hit, death:** `first_frame` only.

The prompt has three jobs: the action, **in place**, and a still camera. "Walks in place, a full
stride cycle, body does not travel across the frame. Locked-off camera, plain flat background."
A character that walks out of frame cannot become a cycle.

Say which way the character faces and that it never turns. Away-facing runs tend to slide into profile:
write "runs away from the viewer" and name what stays visible, such as the backpack. For a front-facing
run, add that the character never comes closer. Check frames across the whole clip, not only the first.

Keep projectiles, breath and slash trails out of the character clip. Inside it they get cut off or force
every cell of the sheet wider, so make them separate effects (`layer-vfx`) for the engine to spawn.

## Frames out of the clip

Any image slot accepts a video and takes one frame of it: `{file_id, type, video_frame_seconds}` (or
`video_frame`: `first`, `middle`, `last`). Find one stride first: two moments with the same foot forward
in the same pose, skipping the opening frame. A clip of a few seconds holds several strides, so frames
spread over all of it do not form a cycle. Then take six to eight evenly spaced frames inside that
stride, leaving out the end point, which repeats the start. For an attack, sample from where it leaves
the rest pose to where it returns, not the still tail. If you cannot see the clip, ask the user for the
two timestamps. Run each frame through `background_removal` at `batch_size: 1`, since the default is four.

Frames from one locked-camera clip are already registered to each other. Pack them as they are:
`pack_sprite_sheet` centres each frame in one cell size without rescaling, so a registered cycle
stays registered. Do not refit or trim cycle frames one by one: anchoring each frame's bottom
erases a jump and makes a walk's bob vanish. When cutting an existing sheet with
`split_sprite_sheet`, leave `trim_transparent` off for the same reason.

State a playback rate with the sheet, or it gets played at the wrong speed. Useful starting points: idle
4 to 6 fps, walk 8 to 10, run 10 to 12, attack 8 to 12 played once.

## Worked example

"An 8-frame walk for our knight in four directions, for a top-down RPG."

1. The approved three-quarter front view has a `file_id`.
2. `list_models` with `filter.use_case: "multi_angle"`; `get_model` on the first result to
   confirm `camera_transform` and which slot it takes. Three runs at `yaw_degrees` 90, 180, 270,
   one shared `pitch_degrees`, `remove_background: true`, and the same `output_fit: {canvas: "FIXED",
width: 1536, height: 1536, padding: 256, trim: true, anchor: "BOTTOM_CENTER"}` on 1024 px images, `batch_size: 1`. A
   fourth run without `camera` puts the front on the same canvas. Approve all four, then compose each over
   one plate.
3. `list_models` with `filter.use_case: "image_to_video"`; `get_model` on the first result for its
   lengths. Four clips, each direction as `first_frame`, prompted to walk in place.
4. Find one stride in each clip, then thirty-two frame runs (eight per stride) on a
   `background_removal` model.
5. Before the first run in step 2, price all of it: four direction runs, four clips, thirty-two frame runs,
   each kind estimated as the run it will be. This will clear 20 CUs; ask and wait for an explicit
   yes.
6. Execute in that order, polling at `poll_interval_seconds`. Review each direction's frames
   together and redo any clip whose character drifted.
7. `pack_sprite_sheet` with all thirty-two `file_id` values in direction order, `columns: 8`.

## Common mistakes

- Drawing frames one at a time for HD art, so the character drifts.
- Generating each direction from the previous one instead of the original.
- Different camera pitch per direction.
- Leaving `output_fit` or its `trim` off, so the feet land at a different height in every direction.
- A `FIXED` canvas smaller than the generated image, which crops the character.
- A walk that travels across the frame instead of in place.
- Sampling frames across the whole clip instead of inside one stride.
- Mirroring a character whose weapon, scar or lettering sits on one side.
- Trimming or bottom-anchoring cycle frames individually, which erases the bob and jumps.
- Leaving `batch_size` at four on per-frame runs.
- Paying for eight directions when the engine mirrors three of them.
