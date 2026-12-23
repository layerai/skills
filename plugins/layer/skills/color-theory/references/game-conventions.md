# Game Color Conventions

Color codes players already speak, and the readability physics of game-scale assets. These are conventions anchored in player expectations across the medium; deviate only as a deliberate, named design decision, because a deviation is a retraining cost paid by every player.

## Readability at size

Game assets are judged at their in-game scale, not at generation resolution.

- **Value separation beats hue separation at small sizes.** At sprite and icon scale, hue distinctions collapse before value distinctions do. Two elements that must stay distinguishable at 32px need different value bands, not just different hues.
- **The two-value read.** Any sprite, icon, or HUD element should survive reduction to two values (light shape on dark ground or the reverse). If its silhouette-plus-interior doesn't read in two values, no palette will fix it at size.
- **Saturation crowds small elements.** Full saturation over a small area vibrates against neighbors and muddies edges; small elements read cleaner slightly desaturated with a strong value edge.
- **Count the palette at target size.** A 32px sprite carries 3–6 meaningful colors; more disappear into noise. (Pixel-art palette-lock discipline is the extreme of this rule.)

## Player-facing color codes

These ladders are effectively standardized across the medium; players read them without a legend.

- **Rarity ladder:** gray/white (common) → green (uncommon) → blue (rare) → purple (epic) → orange/gold (legendary), with red or exotic hues above when a tier exists. Each step must be distinct on **both** hue and value, and the ladder must survive a colorblind check (green vs orange steps are the risk pair). Projects may restyle the exact hues to fit their palette, but reordering the ladder fights player instinct. **Premium/quality signaling within a tier** runs on saturation and luster, not new hues: higher tiers get purer, brighter color and metallic (gold) accents; lower tiers the muted version of the same scheme, never identical color treatment across tiers the player must tell apart.
- **Alignment and faction ethos:** protagonists and friendlies wear bright, approachable, warm-leaning schemes; antagonists wear dark bases with aggressive accents (blacks and deep violets with blood-red or acid highlights). A faction's colors carry its ethos at a glance (pale/gold for noble orders, black/crimson for menace, rust/scrap tones for raiders), and once assigned, a faction's colors never appear on another faction's assets.
- **State colors:** red = damage/danger/enemy, green = heal/confirm/friendly, yellow/orange = caution/resource/loot, blue = mana/shield/information, purple = arcane/corruption/special. Inversions (a game where green harms) are legitimate only as a taught, consistent system.
- **Elemental conventions:** fire = red-orange, ice/water = blue-cyan, nature/poison = green (poison shifts toward yellow-green or violet to separate from nature), lightning = yellow or cyan-white, arcane/void = purple-magenta, holy = gold-white, shadow = desaturated violet-black. Sets of ability icons or effects read fastest when they honor these anchors and differentiate within them.
- **Team/faction separation:** factions need hue separation AND value-or-shape separation (colorblind rule below). Classic-safe pairs: blue vs orange, blue vs red. Avoid red vs green as the only distinction.

## Colorblind safety

Roughly 1 in 12 male players has some color vision deficiency, most commonly red-green.

- **Never encode gameplay information in hue alone.** Pair every hue code with a second channel: value, shape, icon, pattern, or position. The rarity ladder holds up for red-green deficiency only where neighboring tiers differ in lightness, so check green against orange in particular.
- **Risk pairs:** red/green (the big one), green/brown, blue/purple, green/gray at low saturation. Safe workhorse pair: blue/orange: different hue family for every common deficiency AND naturally value-separated.
- **The grayscale test is a good colorblind floor, not a full check:** information that survives grayscale survives most deficiencies, but red-green color vision deficiency of the protan type darkens reds, so a red that reads mid-gray in the test can vanish on black. Check red-on-dark in a simulator.

## Actors vs environment

The player's eye must find gameplay-relevant elements instantly against arbitrary backgrounds.

- **Reserve an accent for gameplay.** Grounds and environments take the muted, analogous end of the project palette; actors, interactables, and pickups take the saturated accents and the strongest value contrast. The reserved accent never appears in the environment; that reservation is what makes it work.
- **Temperature split is the cheapest separation:** warm actors on cool grounds (or the deliberate inverse) pop even at matched values, useful when value contrast is spent on depth.
- **Depth staging by palette:** background layers step down in saturation and contrast as they recede (atmospheric perspective); the gameplay layer holds the crispest edges and fullest saturation. A parallax stack reads as one world when each layer's palette is the previous one, pushed further toward the ground's neutral.

## Mood palettes and the color story

- **Saturation is the genre dial.** Horror and tension drain the world: desaturated grays and murky darks with one reserved visceral accent; adventure and whimsy saturate it: rich, vibrant, optimistic; futuristic settings run neon accent families on dark grounds; casual/broad-audience games sit bright and candy-clean. Committing the register IS committing the tone.
- **A color story is the palette over time.** Map narrative beats to palette shifts: the safe opening reads warm and inviting, escalation drains or heats the world, the climax owns the most extreme palette state. The arc is felt, not announced.
- **Symbolic colors are taught, then reused.** A color bound to a story element (the corruption's violet, the guide's gold) is introduced once, kept exclusive, and repeated at every appearance; consistency is what converts a color into vocabulary players read instinctively.
- **Hierarchy survives the weather.** Time-of-day, weather, and story grading may shift the whole palette, but the _contrast relationships_ (what is brightest, what is most saturated, what the reserved accent marks) must hold in every grade, or the player's learned reads break exactly when the scene gets dramatic.

## Set and roster discipline

- **One saturation register per set.** A roster, an icon kit, a biome family: members share the register and differentiate by hue and value inside it (see `theory-core.md` § _Saturation control_).
- **Distinct character palettes, shared system:** each roster member owns a 2–4 color identity distinct at thumbnail from every other member, while sharing the register and detail language. Character design itself is separate work; this file owns the _separation_ reasoning: check the roster pairwise at silhouette scale, in grayscale, and against the shared environments.
- **A cosmetic line owns a palette rule, and its color variants stay inside it.** A near-monochrome line with one fully saturated accent keeps that shape on every member; variants of one cosmetic vary within the line's theme. A cosmetic may change its character's own palette; the overlay rule below is about world and live-ops events, not cosmetics. A cosmetic never takes another faction's reserved colors or changes a team or rarity code, and companions are checked side by side, since a loud signature color on one lead can be toned down so the pair reads as a cast.
- **Seasonal/live-ops overlays shift accents, never the base.** A Halloween event recolors accents and lighting; the base palette and rarity/state codes stay locked, or the event breaks the player's learned reads (the brand version of this rule is in `brand-identity.md`).
