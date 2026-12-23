# Color Theory Core

The working theory: harmony systems, the three contrast levers, temperature, saturation control, palette construction, and judging color in context. Everything here feeds a decision the agent states explicitly: a palette with named roles, or a diagnosis with a named failure axis.

## The three levers

Hue, saturation, and value are independent axes, and each does a different job:

| Lever                      | What it carries                                                  | Failure mode when ignored                                                                                     |
| -------------------------- | ---------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| **Value** (light–dark)     | Readability, structure, depth: whether the design _reads at all_ | "Muddy": everything sits in the same mid-value band; the squint test shows one gray mass                      |
| **Hue** (the color itself) | Identity, mood, association: what the design _means_             | Generic or off-genre: right structure, wrong feeling                                                          |
| **Saturation** (chroma)    | Emphasis, energy, hierarchy: where the design _points_           | "Flat" at low saturation everywhere; "shouting" at high saturation everywhere; either way, nothing stands out |

**Value first.** Build the value plan before the hue plan: decide what's light, what's dark, and where the strongest light-dark meeting sits; that meeting point is the composition's focus whether intended or not. A palette that survives grayscale conversion (the squint test) will survive anything; one that doesn't cannot be rescued by hue choices.

**Diagnosis order.** When a result "doesn't work," check the levers in order: value structure (does it read in grayscale?), then saturation distribution (is emphasis where it belongs?), then hue (is the mood/genre right?). Most complaints phrased as color complaints (muddy, flat, busy) are value or saturation failures. Answer in that order too: the value finding, then the saturation finding, then any hue change; when you have not seen the result, give each as the check to run (a grayscale squint, where the saturation sits) rather than as an observation.

## Harmony schemes

Pick the scheme from the job, then assign colors to it, not the reverse.

| Scheme                  | Construction                             | Best for                                                                      | Failure mode                                                                                                                                                                                                                       |
| ----------------------- | ---------------------------------------- | ----------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Monochromatic**       | One hue, varied value + saturation       | Minimal, elegant, cohesive surfaces; guaranteed harmony                       | Monotony: nothing for the eye to land on without a strong value plan                                                                                                                                                               |
| **Analogous**           | 2–4 adjacent hues                        | Calm, natural, cohesive grounds (environments, backgrounds)                   | Low built-in contrast; needs a value plan or a borrowed accent for focus                                                                                                                                                           |
| **Complementary**       | Two opposite hues                        | Maximum vibrancy and focal punch; each makes the other louder                 | Overwhelming at equal proportions: one dominates, the other accents. Adjacent complements at full saturation and matched value **visually vibrate** (edges shimmer, text becomes unreadable); separate them in value, not just hue |
| **Split-complementary** | Base + the two neighbors of its opposite | Complementary energy with less collision risk: the safe high-contrast default | Slightly diffuse focus vs a true complement                                                                                                                                                                                        |
| **Triadic**             | Three evenly spaced hues                 | Lively, playful, energetic compositions                                       | Circus effect at equal weights: one leads, two support                                                                                                                                                                             |
| **Tetradic**            | Two complementary pairs                  | Rich, complex surfaces that need variety                                      | The hardest to balance; only with strict dominance (one pair leads)                                                                                                                                                                |

**The workhorse:** an analogous base for cohesion plus one complementary accent for focus. It combines the harmony of adjacency with the punch of opposition, and it maps directly onto role-based palette construction below.

## Temperature

- **Warm advances, cool recedes.** Warm hues (reds, oranges, yellows) push toward the viewer and read as energy and closeness; cool hues (blues, greens, violets) fall back and read as calm and distance. This is a free depth cue: warm subjects on cool grounds pop without any value change.
- **Balance is compositional.** All-warm exhausts; all-cool distances. A dominant temperature with a minority of the opposite gives the eye both a mood and a place to go.
- **Light and shadow have temperatures.** Warm light casts cool shadows and vice versa; shadows are never neutral black, they are a cooler (or complementary-shifted) version of the lit color. State shadow colors as colors ("cool violet-gray shadow on the warm sand"), never as "darker."

## Color is relational

The same color has many faces: it reads lighter against dark, darker against light, warmer against cool, cooler against warm. Simultaneous contrast means adjacent colors actively push each other apart: a gray reads warm on blue and cool on red; a complement pair makes both members louder.

Working consequences:

- **Judge in context, always.** A palette is only evaluated against the actual adjacencies of the deliverable: the UI panel behind the icon, the biome behind the character, the feed the ad runs in. A swatch row on white is a different palette than the same values in place.
- **Proportion changes reading.** The same five colors at different area ratios are different palettes. A loud accent at 5% is a focal point; at 40% it's a second dominant fighting the first.
- **One color can serve as two.** A single mid-tone reads as two different colors against two different grounds, useful for economy (one material color across zones), dangerous for consistency (a brand color drifting perceptually across surfaces; re-anchor it with a stable neighbor).

## Saturation control

- **Neutrals do the heavy lifting.** Grays, off-whites, and desaturated versions of the palette hues make the saturated moments matter. A palette is mostly its quiet colors.
- **Mute by mixing toward the complement**, not toward black; complement-muted colors stay alive and harmonize automatically (they contain each other); black-muted colors deaden.
- **Saturation register is a set-level lock.** Assets that must live together (a roster, a UI kit, a biome set) share one saturation register: candy-bright next to earthy-muted reads as two different products. Differentiate members by hue and value inside the register, not by breaking it.

## Building variations from a base color

Most of a surface's colors are not new colors; they are disciplined variations of the base. Picking the base is the smaller half of the job; building its variations well is where surfaces succeed or fail:

- **Darker variant:** lower the brightness AND raise the saturation, shifting the hue slightly toward the nearest luminosity minimum (red ≈ 0°, green ≈ 120°, blue ≈ 240°). Brightness-only darkening reads dead.
- **Lighter variant:** raise the brightness AND lower the saturation, shifting slightly toward the nearest luminosity maximum (yellow ≈ 60°, cyan ≈ 180°, magenta ≈ 300°). Brightness-only lightening reads chalky.
- These rules come from how real light behaves: actual shadows are darker, more saturated, and hue-shifted versions of the lit color, which is also why shadow colors are stated as colors (§ _Temperature_).
- **Uses:** darker variants for shadows, selected/pressed states, and depth; lighter variants for grounds, subtle fills, and atmosphere. A whole UI or asset surface can run on one well-chosen base plus its variation ladder.
- **Color ramps are this rule serialized:** a game-art ramp (pixel art especially) is the base color stepped through these shifts: each step darker/more saturated/hue-shifted toward the shadow end, lighter/less saturated toward the light end. Straight-line ramps (value-only) are the signature of lifeless shading.

## Palette construction

1. **Roles before colors:** dominant (the ground the design lives on), secondary (support and variety), accent (the focus: spent, not spread). The 60/30/10 area split is the standard scaffold; drift from it deliberately.
2. **Pick the scheme** for the job (table above), then fill the roles from the scheme: the accent is where the complementary or highest-saturation member goes.
3. **Value-map the roles:** the dominant and secondary sit in distinct value bands; the accent takes the strongest value or saturation contrast against whatever it sits on.
4. **Limit the count.** 3–5 hues covers almost everything; each addition must buy a named job. When a palette fails, remove before you adjust.
5. **Test in place** (color is relational): mock the palette against the real adjacencies before committing, and state what was assumed about the ground.

## Stating the decision

The output of this reasoning is an explicit palette or diagnosis, stated with roles and relationships, such as "dominant: desaturated teal-gray ground; secondary: warm sand mid-tones; single accent: saturated coral, reserved for the interactive elements, strongest value contrast on the CTA", not a bare list of hexes. Hex values sharpen the statement when precision matters; how hexes and palette locks ride into generation prompts is prompt craft, not color theory.
