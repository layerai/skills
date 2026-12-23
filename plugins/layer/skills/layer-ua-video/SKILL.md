---
name: layer-ua-video
description: "Use when making a mobile game ad video that shows the game being played with Layer: gameplay-style UA video, fail ads, choice or puzzle hooks, near-miss teasers, or an ad cut from real gameplay capture, with a HUD, tapping hand and end card. Also when generated gameplay breaks the game's rules, counters or boards warp, or an ad opens slowly. Keywords: gameplay ad, UA video, fail ad, puzzle ad, playable-style video, hook, HUD, end card, TikTok, Reels, screen capture."
license: MIT
---

# Layer UA Video

## Overview

A gameplay ad asks the viewer to read a rule, a goal and a mistake within seconds. Video models are good
at spectacle and bad at rules: they walk characters through walls, let liquid flow past a closed gate and
change the count on a board. So divide the work. Models make the world and its big moments, the timeline
draws everything exact, and real capture shows any move the viewer could check.

The test matrix, statics and placements are in `layer-ua-creatives`. Motion prompting is `layer-video`,
the cut and sound are `layer-video-timeline`, and moving type is `layer-motion-graphics`. The loop and
spend gate are in the `layer` skill.

If a sibling skill named here is missing from your available skills, ask the user to install it
(`npx skills add layerai/skills --skill <name>`); unattended, proceed from tool schemas and flag the
gap.

## Quick reference

| Element                                | Make it with                                                   |
| -------------------------------------- | -------------------------------------------------------------- |
| World, characters, big payoff          | `image_to_video` from an approved still                        |
| One move with a clear before and after | Two stills as `first_frame` and `last_frame`                   |
| Match, merge, sort or any exact board  | Real capture from the game                                     |
| HUD, counters, gate values, labels     | Timeline `text`, `solid` and `image` items over a clean plate  |
| Tapping hand, icon, logo               | Timeline `image` items: a transparent PNG, with `animation_in` |
| Emphasis on a detail                   | `zooms` on the clip                                            |
| End card                               | Timeline items over art from the game                          |

## Start from the real game

Ask for gameplay capture first and upload it with `request_file_upload_url`. Go through it for near
fails, big combos and level clears, and build the beats from those. If you cannot watch the file, ask the
user for the timestamps.

- Keep the capture's own HUD, or crop it out. Never draw a second score, timer or move counter over it.
  A short hook line is not a HUD, as long as it covers nothing the viewer needs.
- A fail in the ad must be one the game can produce. Do not stage a loss or a feature it does not have.
- Check that a 16:9 to 9:16 crop still holds the action. When it does not, ask for a portrait capture.

With no capture, tell the user the ad will show an impression of the game, and ask them to confirm the
mechanic on screen is one players will find.

## One move per take

Give each generated take a single move with a visible result. Make the start still, then edit the end
state from it with an `image_editing` model ("same board, the gate is open, the water has reached the
seed"), so both share one layout. Pass them as `first_frame` and `last_frame`, and prompt only what
happens between them.

The hand is one small `text_to_image` still with `remove_background: true`, reused in every ad. When
`native_transparency` is true in the model's `get_model` capabilities, prompt it isolated with nothing behind
it and no shadow. Otherwise prompt it on a flat colour the hand does not use, with no shadow.

Prompt the plate clean: "no text, no interface, no numbers, no hand". Leave quiet areas where the HUD will
go. Then draw the HUD on the timeline as consecutive `text` items, one per value. A counter should change
in a few visible steps, each on the frame of the event that caused it.

Check sampled frames of every take against the rule it shows (`layer-video`). A take that breaks the rule
is unusable however good it looks: shorten the move or use capture.

## Shape by length

Frame one shows the premise and the stakes, already moving, with sound from the start. No logo intro and
no slow establishing shot. A rough split to adjust with the user:

| Length | Setup and mistake | Payoff | End card |
| ------ | ----------------- | ------ | -------- |
| 6 s    | none              | 4.5 s  | 1.5 s    |
| 15 s   | 5 s               | 6 s    | 4 s      |
| 30 s   | two rounds, 18 s  | 7 s    | 5 s      |

In a fail ad the payoff is the fail itself, and the end card answers it with "can you do better?". In a
rescue ad it is the save. Ask which one the user wants.

Where viewers can skip, put the game's name and what it offers before the skip point. Ask for that
network's current number.

## The end card

Build it from the game's world: the results screen, the next harder level, or the hero holding the label.
Use the real icon and name as `image` and `text` items. Cut straight to it, fully opaque, since a fade
through black reads as the end of the ad. Keep one thing moving to the last frame, such as
`animation_loop: {type: "heartbeat"}` on the label.

A video cannot be pressed. Write the call to action as a label rather than a fake button or play icon,
and read the network's current policy before drawing anything that looks pressable.

## Worked example

"A 15-second vertical ad for our pin-pull puzzle: the hero nearly drowns, then the player saves him."

1. The user has no capture but confirms the mechanic: pulling a pin releases water or lava. Approved hero
   art has a `file_id`.
2. `list_models` with `filter.use_case: "text_to_image"` and `filter.capabilities: {image_editing: true}`.
   One 9:16 still of the board, hero art as `reference_image`, clean of interface.
3. Two edits of that still: wrong pin pulled with water at his chest, right pin pulled with the water
   drained and the hero safe.
4. `list_models` with `filter.use_case: "image_to_video"` and
   `filter.guidance_file_types: ["first_frame", "last_frame"]`; `get_model` for its lengths. Two takes:
   start to wrong pin, start to right pin.
5. Price it before running: the still, the edits, two takes, and later the render with
   `estimate_video_timeline_price`. Above 20 CUs, show the total and wait for an explicit yes.
6. Execute, poll at `poll_interval_seconds`, and sample frames. Reject any take where water crosses a
   closed pin.
7. Timeline at 1080x1920: a 5 s near miss that opens with the water already rising, a 6 s rescue, a 4 s
   end card. The hand, a "LEVEL 7" label and the card are timeline items inside the safe area
   (`layer-video-timeline`).
8. `render_video_timeline`, poll `get_render_run`, then check a frame inside each overlay's window and tell
   the user which parts you could not watch or hear.

## Common mistakes

- Generating a match or merge board and hoping the pieces obey the rules.
- Letting the video model draw numbers, buttons or the hand.
- Two moves in one take, so neither one reads.
- A second HUD over captured gameplay.
- A staged fail the game cannot produce.
- A logo intro, or a first frame with no stakes.
- An end card that sits still, or fades in through black.
