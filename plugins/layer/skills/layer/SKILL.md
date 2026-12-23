---
name: layer
description: "Use when generating or editing game and entertainment assets on Layer through MCP: images, video, 3D meshes, audio, sprites, textures, or marketing creative. Also when choosing a Layer base model, pricing a run in Creative Units before spending them, uploading reference files, polling a generation, applying a trained style, or recovering from MODEL_NOT_FOUND, INSUFFICIENT_BALANCE, RATE_LIMITED, or a silently degraded reference set."
license: MIT
---

# Layer

## Overview

Layer generates images, video, 3D meshes, and audio from one model-agnostic request shape. Work is
priced in Creative Units (CUs) and billed to a workspace. Every other skill in this set assumes the
loop below and teaches the craft on top of it: what to put in the prompt, which capability filter the
task actually needs, and what makes the output usable rather than merely produced.

Connecting a client, authentication, and the REST equivalent of all of this are covered by Layer's
published `layer-connect-mcp` and `layer-generate-assets` skills. The server is
`https://mcp.app.layer.ai/mcp` over streamable HTTP with OAuth. Call `get_instructions` once per
session before the first generation, and `get_model_run_guide` before the first model run.

Three ways to generate. A **model run** calls one model directly with full parameter control. A **preset**
does one plain job with the right settings filled in; see Presets below.
**Workflows** run a multi-step Blueprint pipeline a studio has already built; reach for one
when the user names it or when a repeatable pipeline exists for the task: `list_workflows`,
`estimate_workflow_price`, `run_workflow`, `get_workflow_run`. See `layer-workflows`.

## Quick reference

| Step   | Tool                                      | What matters                                                                                                                        |
| ------ | ----------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| Scope  | `list_workspaces`                         | Most tools need a `workspace_id`. With several, ask which. Unattended, take the most recently active.                               |
| Choose | `list_models`                             | Pass `filter.use_case`, take the first result that has every capability the job needs. The default `sort` is Layer's curated order. |
| Check  | `get_model`                               | Per-model contract, and the `prompt_guide` to read before writing a prompt. Some need a trigger word.                               |
| Upload | `request_file_upload_url` / `upload_file` | Before generating, never after.                                                                                                     |
| Price  | `estimate_model_run_price`                | Free. Returns price and resulting balance together.                                                                                 |
| Run    | `run_model`                               | Returns `inference_id` and `poll_interval_seconds`.                                                                                 |
| Poll   | `get_model_run`                           | At the returned interval. `get_render_run` returns none: every 10s. `get_training_run`: every 30s.                                  |

## Choosing a model

Never hard-code a `base_model_id`. The catalogue is workspace-gated and it churns, so an id that
works here fails elsewhere with `MODEL_NOT_FOUND`. Discover it every time.

`filter.use_case` is the primary filter and covers the task shapes: `text_to_image`, `image_editing`,
`inpainting`, `reframing`, `multi_angle`, `split_into_layers`, `upscaling`, `background_removal`,
`vectorization`, `text_to_video`, `image_to_video`, `video_editing`, `video_extend`, `text_to_3d`,
`image_to_3d`, `remesh`, `retexture`, `rig`, `animate`, `segment`, `text_to_speech`, `sound_effects`,
`music`. The schema of `list_models` has the full list, including skybox, dubbing, subtitles, text
editing and object removal.

Narrow with `filter.capabilities` only for something the task genuinely requires. It is an **object
of booleans, not a list of names**: `filter.capabilities: {tileability: true}`. Set only the ones you
need and omit the rest, because `false` is a filter too, not a default. The fields include
`tileability`, `inpainting`, `outpainting`, `negative_prompt`, `image_editing`, `generate_audio`,
`lipsync`, `music`, `instrumental`, `sound_effect`, `character_pose`, `structure`, `outline`, `square`,
`portrait_9_16`, `landscape_16_9`, and `multiple_aspect_ratios`. `loop` and `fixed_duration` match audio
models only, so on a video search they return nothing.
Bound spend with `filter.max_price`. A filter that returns nothing is too narrow, so loosen it rather
than inventing a model.

## Spending Creative Units

Estimate before every execute. The estimate costs nothing and reports the price, the resulting
balance, and which model the run would use including whether it was `auto_picked`. Give it the same
guidance files, mask and size as the run, since those change the price.

**Above 20 CUs, ask the user and wait for an explicit yes.** This is the rule these skills
share, not a limit the server enforces, so nothing will stop a run you forgot to ask about. Follow a
stricter budget when the user states one. Present the run as a short table: what it generates, which workspace pays, price against balance.

One estimate prices one run, but the gate covers the job. When a task is a planned sequence of runs,
say four directions or a six-icon set, estimate each different kind of run and present the **total** for
the sequence before starting. Where a later run needs a file that does not exist yet, price it with a
similar one and say the figure is provisional. With nothing similar
to price, call that stage unpriced and ask again before it. A total above 20 CUs needs the yes, so the user agrees to the spend once rather than being asked four times or,
worse, not at all because each run sat under the threshold.

Some workspaces carry `allow_negative_balance`. That means the run will not be blocked. It does not
mean the run is free, and it is never headroom to skip the confirmation.

## Worked example

A user wants four options for one hand-painted isometric tavern sprite.

1. `list_workspaces`, take the workspace id.
2. `list_models` with `filter.use_case: "text_to_image"`. Take the first result.
3. `get_model` on it, to see whether it wants a trigger word and which aspect ratios it accepts.
4. `estimate_model_run_price` with that `base_model_id`, the prompt, and `batch_size: 4`. It returns
   7 CUs against a balance of 900, so it is under the gate and no confirmation is needed.
5. `run_model` with the same arguments plus a `session_name`, so the four options group together
   in the Layer app.
6. `get_model_run` with the returned `inference_id` every `poll_interval_seconds` until `COMPLETE`,
   then present the asset URLs.

`batch_size` runs 1 to 16 and defaults to 4. It produces variations of one prompt. Four different
buildings are four prompts, so they are four runs, not one run with a batch of four.

## Presets

When the request is one plain job, such as upscale, remove a background, reframe, inpaint, relight,
split into layers, or make a skybox, 9-slice panel or SVG, look for a preset before configuring a model run:

1. `list_presets`, filtered by `modality`, for the key, such as `image.upscale`.
2. `get_preset` with that `inference_tool_key` for its fields.
3. `run_preset` with those fields in `input`. Beside `input`, not inside it, go `inference_tool_key`, the
   file to edit as `source_file_id`, a mask as `mask_file_id`, and `batch_size`, which defaults to 1 here.
4. `get_model_run`, as for any run.

No tool estimates a preset. Price it with `estimate_model_run_price` on the `base_model_id` that
`get_preset` returned, with the same settings, source file and batch size, and keep to the same spend gate.

## Files

`request_file_upload_url` for local bytes: it returns a signed URL for the two-step resumable upload
and a `file_id`. `upload_file` only when the file already sits at a public http(s) URL. Pass
`file_id` values as `guidance_files: [{file_id, type}]` with the right type: `init_image`, `reference_image`, `pose`,
`depth`, `canny`, `lineart`, `scribble`, `face`, `first_frame`, `last_frame`, `init_video`,
`reference_video`, `init_audio`, `reference_audio`, `init_mesh`, `texture_image`. `get_model` lists the
types a model takes.

Uploads over MCP take JPEG, PNG, WebP, MP3, WAV, MP4, MOV, WebM and common mesh formats. A font, SVG or PSD
is refused: have the user add it in the Layer app, or export the art as PNG.

Output assets from a completed run already carry a `file_id`. Feed it straight into the next run.
Re-uploading a generated asset is always a mistake.
For a file the user says is already in Layer, `list_projects` finds a project by
name, `get_project` lists its files and `get_model_run`
returns a past run's. Otherwise ask the user for it, since no tool searches files by name.

## Trained styles

`list_reference_sets` returns the workspace's trained styles. Pass them as
`reference_sets: [{set_id, weight}]`, up to 25, weight 0 to 2 defaulting to 1.0. With reference sets
and no `base_model_id` the server picks a model that can apply them, which is usually what you want:
the curated ranking is task fit, not reference-set fit. See `layer-reference-sets`.

Degradation is quiet. `reference_sets_degraded` and `reference_sets_warning` come back on the
estimate, the execute, and the poll, and a degraded run still succeeds and still costs CUs. When a
set did not apply, say which and why. Never report a degraded set as applied.

## Routing

| The user wants                                              | Skill                      |
| ----------------------------------------------------------- | -------------------------- |
| A still image, or a prompt that is not landing              | `layer-image`              |
| To change an image they already have                        | `layer-image-editing`      |
| Video, or a shot that has to move a certain way             | `layer-video`              |
| A mesh, a rig, or an animation                              | `layer-3d`                 |
| Music, sound effects, or speech                             | `layer-audio`              |
| Characters, props, weapons, or inventory items              | `layer-game-assets`        |
| Backgrounds, parallax layers, or skyboxes                   | `layer-environments`       |
| Isometric or hex tiles that snap to a grid                  | `layer-tilesets`           |
| Buttons, panels, HUD art, or a UI icon set                  | `layer-game-ui`            |
| Pixel art, or a pixel sprite sheet or walk cycle            | `layer-pixel-art`          |
| A painted or HD character animated into sprites             | `layer-sprite-animation`   |
| Explosions, magic, hits, or other effects                   | `layer-vfx`                |
| Exact words or a brand font on an image                     | `layer-typography`         |
| A texture that repeats without a seam                       | `layer-textures`           |
| A look held across a whole set, or a trained style          | `layer-reference-sets`     |
| A saved multi-step pipeline                                 | `layer-workflows`          |
| Clips cut into one finished video                           | `layer-video-timeline`     |
| Camera moves and shot language                              | `layer-video-direction`    |
| Several shots that must match                               | `layer-video-continuity`   |
| To repair a clip instead of rerolling it                    | `layer-video-fixes`        |
| A colour grade or effect across a cut                       | `layer-video-looks`        |
| A character that speaks                                     | `layer-talking-characters` |
| Animated logos, titles, or end cards                        | `layer-motion-graphics`    |
| One edit rendered as many variants                          | `layer-motion-templates`   |
| Static ad creative, or an ad test matrix                    | `layer-ua-creatives`       |
| A gameplay-style video ad                                   | `layer-ua-video`           |
| Store icons, capsules, and screenshots                      | `layer-store-assets`       |
| Art or video in other languages                             | `layer-localization`       |
| Upgrade tiers, seasonal reskins, or event art               | `layer-live-ops`           |
| A workflow from another tool rebuilt in Layer               | `layer-workflow-import`    |
| Colour choices, whatever the tool                           | `color-theory`             |
| To design a sound before generating it                      | `sound-design`             |
| A direction, a moodboard, or a storyboard before committing | `layer-art-direction`      |
| To judge a batch before delivering it                       | `layer-quality`            |

If a sibling skill named here is missing from your available skills, ask the user to install it
(`npx skills add layerai/skills --skill <name>`); unattended, proceed from tool schemas and flag the
gap.

## Common mistakes

- Asserting a `base_model_id` from memory instead of discovering it.
- Executing without an estimate, or spending over 20 CUs without an explicit yes.
- A fixed sleep instead of `poll_interval_seconds`.
- Treating `batch_size` as a way to get N different assets in one run.
- Reporting a degraded reference set as applied.
- Re-uploading an asset that already has a `file_id`.
- Reading `allow_negative_balance` as permission to skip the spend gate.

## Errors

`UNAUTHENTICATED` means the OAuth flow was never completed, so send the user to their MCP client
settings. `MODEL_NOT_FOUND` means re-discover with `list_models`, never guess again.
`INSUFFICIENT_BALANCE` means direct the user to the Layer app to buy credits. `RATE_LIMITED` means
too many runs at once: wait for one to finish, then retry; never cancel a user's run to make room
unless they agree. `TOOL_CALL_RATE_LIMITED` means too many tool calls per minute: nothing ran, so
retry shortly, one call at a time. `FEATURE_DISABLED` means the
workspace lacks the feature, so point at in-app support rather than speculating about how to enable
it.

A run that ends refused by a content filter says so in its error, with the next step to take. Follow
that hint rather than rewording at random: a refusal of ordinary game content is often one model's
filter, and another model may accept the same prompt. Where the prompt names a character, celebrity or
brand, describe it visually instead. If it still fails, stop and tell the user.

If `run_model` fails without any response, the run may still have started. Say that a retry could
charge twice before sending it again.
