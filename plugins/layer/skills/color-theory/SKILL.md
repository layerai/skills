---
name: color-theory
description: "Use when a color decision has to be made or diagnosed, not just applied: picking a palette for a game, character, ad or brand, rarity ladders and faction colors, separating a hero from the background, colorblind safety, or colors that feel muddy, flat, clashing or too busy, or need to pop. Skip when a locked palette is supplied to apply verbatim, or the ask is only how to word color in a prompt. Keywords: palette, color scheme, harmony, contrast, saturation, accent, brand color."
license: MIT
---

# Color Theory

Color reasoning for anyone directing or producing visual assets. This skill owns the _thinking_: which colors, in what proportions, and why. How a color decision becomes prompt text (hex binding, palette-locked generation, painting light as appearance) is prompt craft; what a brand mark or character _is_ belongs to its own design work. Load this skill alongside either one when the color call itself is the hard part.

## Core principles (always apply)

1. **Color is relational.** The same color reads lighter, darker, warmer, or cooler depending on what sits next to it; no swatch judgment survives contact with the deliverable. Evaluate every palette against the actual ground it will live on (the UI it sits in, the biome behind the character, the store shelf around the icon), never in isolation.
2. **Three levers, not one.** Hue, saturation, and value are independent contrast axes. Value carries readability and structure; hue carries identity and mood; saturation carries emphasis. When something "doesn't read," check value first; most muddy or flat results are value failures wearing a hue disguise. Then saturation: when it is spent everywhere, nothing leads. When diagnosing, name each lever's finding, value then saturation, before suggesting any hue; without the image in front of you, name what to check rather than what you saw.
3. **Contrast placement is attention.** The eye goes to the strongest contrast on any axis. Put it exactly where the design wants the viewer to look, and nowhere else: a composition where everything contrasts has no focal point.
4. **Scheme first, colors second.** Commit a harmony system deliberately (an analogous base with one complementary accent is the workhorse), then assign roles and proportions (dominant, secondary, accent) rather than picking colors one at a time.
5. **Fewer colors, more harmony.** A limited palette forces coherence; every added hue is a coherence cost that must buy something. When a palette feels chaotic, remove colors before adjusting them.
6. **Associations are real but situated.** Color psychology and cultural readings genuinely steer perception, and they vary by culture, genre, and context. Commit a reading, name the assumption, and check it against the target market rather than treating any chart as universal.

## When to read which reference

Load the reference that matches the decision, alongside these principles:

- **Harmony schemes, the three levers, temperature, saturation control, palette-construction workflow, judging color in context** → [theory-core.md](references/theory-core.md)
- **Game-facing conventions**: readability at sprite/icon scale, rarity and state color codes, faction/roster separation, actor-vs-environment separation, colorblind safety → [game-conventions.md](references/game-conventions.md)
- **Brand and identity color**: signature-color choice, brand palette roles and ratios, consistency across touchpoints, personality and cultural mappings, character-color-as-IP → [brand-identity.md](references/brand-identity.md)

Layered asks load multiple references: a mascot brand palette that must also read at icon size wants `brand-identity.md` + `game-conventions.md`.

## Worked routings

| Ask                                                                        | Reference(s)                             | The color call                                                                      |
| -------------------------------------------------------------------------- | ---------------------------------------- | ----------------------------------------------------------------------------------- |
| _"Pick a palette for our desert-ruins biome that keeps the hero readable"_ | `theory-core.md` + `game-conventions.md` | Muted analogous ground, hero holds the reserved accent + strongest value contrast   |
| _"Our rarity colors feel off: epic and rare look the same"_                | `game-conventions.md`                    | Rarity ladder legibility: hue-distinct AND value-distinct steps, colorblind-checked |
| _"What should our studio's signature color be?"_                           | `brand-identity.md`                      | Ownability vs category convention; commit a personality reading with cultural check |
| _"The end card's button gets lost"_                                        | `theory-core.md`                         | Focus control: the CTA takes the composition's single strongest contrast            |
| _"Give the villain a palette that reads as the hero's opposite"_           | `theory-core.md`                         | Complementary or temperature opposition on the same saturation register             |
| _"Why does everything look muddy?"_                                        | `theory-core.md`                         | Value-structure diagnosis before hue surgery; check saturation flattening           |

## Boundaries

- **Prompt mechanics** (hex binding, palette-locked generation, transparency mattes, painting light as appearance) are prompt craft: state the color _decision_ here, then express it with whatever prompting guidance applies to the model in use.
- **Brand asset design** (logo construction, lockups, motif catalogs) is its own work; this skill supplies the color reasoning inside it.
- **Character design** (silhouette, costume, identity) is its own work; this skill supplies the palette relationships it applies.
