# Brand & Identity Color

Color as identity: the signature color, the brand palette system, and the discipline that makes both compound over time. The _design_ of brand assets (marks, lockups, motif systems) is separate work; this file owns the color reasoning that work applies.

## Why the signature color is a strategic asset

Color is the fastest identity carrier a brand has: people often recognize a familiar brand from its color before they can read the name. (The often-repeated "color raises recognition by 80%" is usually quoted without a source; do not cite it.) The strongest brands become near-synonymous with a color, which is the goal state: the color alone, at a distance, on a shelf or a store page, retrieves the brand.

Two consequences:

- **Ownability beats preference.** The signature color's job is to be retrievable and defensible in the brand's actual competitive context (the store page, the genre shelf, the ad feed) not to be anyone's favorite. Judge candidates against the neighbors: color is relational on shelves too (`theory-core.md` § _Color is relational_).
- **Category convention is a deliberate choice, not a default.** Every category has a color gravity (trust-blue in fintech, energetic reds in food, green in wellness). Conforming buys instant category recognition at the cost of differentiation; breaking convention buys distinctiveness at the cost of a longer teach. Name which trade is being made.

## Choosing: personality → color, with cultural checks

Map the brand's personality claims to hue families as a starting hypothesis, not a law:

| Personality claim                  | Hue gravity                                          | Watch-outs                                                                      |
| ---------------------------------- | ---------------------------------------------------- | ------------------------------------------------------------------------------- |
| Trustworthy, stable, competent     | Blues                                                | The most crowded lane: differentiation must come from the exact blue + pairings |
| Energetic, bold, appetite-driven   | Reds, oranges                                        | Reads as danger/alarm in gameplay contexts; see the collision rule below        |
| Fresh, natural, healthy            | Greens                                               | Cultural splits (luck vs envy); gameplay "confirm/heal" associations            |
| Playful, optimistic, accessible    | Yellows, bright multi-color                          | Cheap-toy risk at high saturation without strong neutrals                       |
| Premium, sophisticated             | Blacks, deep neutrals + one metallic or jewel accent | Flat darkness without material cues reads generic, not premium                  |
| Imaginative, mystical, distinctive | Purples, magentas                                    | Strong genre gravity (arcane/fantasy): an asset in games, a costume elsewhere   |

**Cultural check is mandatory, not optional.** The same hue flips meaning across markets: red is danger/passion in Western reads and celebration/luck in East Asian ones; white flips between purity and mourning; market-level preferences differ on brightness and saturation. For a global or market-specific audience, name the target market and check the palette's reading there before committing.

## The brand palette system

A brand is a palette with roles, not a single color:

- **Primary (signature):** one color, used with discipline; scarcity is what builds the association.
- **Secondary (2–3):** support and range, chosen in a deliberate harmony relationship to the primary (`theory-core.md` § _Harmony schemes_), doing layout work without competing.
- **Neutrals:** the actual majority of every surface, tinted toward the brand hue rather than pure gray, so even the "empty" areas carry identity.
- **Functional accent(s):** confirmation, warning, error states, chosen to coexist with the signature without stealing it.

Role ratios follow the dominant/secondary/accent logic (`theory-core.md` § _Palette construction_): the signature usually works as the _accent-scale_ identity moment on neutral-dominant surfaces, not as wall-to-wall paint.

Working count and binding rules:

- **Two to four colors total** carries most brands: one or two main, the rest accents. Colors beyond that exist only for named situations (a campaign, an event) and retire with them.
- **Bind colors to actions and topics.** Give recurring functions their fixed color (the CTA color, the alert color, a recurring content franchise's color) so repetition teaches the audience what each color _does_, not just whose it is.
- **The register is also brand.** Even where content hues vary, holding one value/saturation register (bright, muted, pastel) across everything keeps a varied surface reading as one brand.
- **Trends inform, identity decides.** Seasonal trend colors are market context worth knowing; adopt one only when it serves the brand's emotional claim, and only in the retire-with-the-campaign tier.
- **Media shift the numbers.** The same color needs per-medium canonical values (screen vs print vs video) tuned to land as the same perceived color: one perceived identity, several defined values.

**The game-brand collision rule.** In games, brand color and gameplay color codes share screens. A signature red collides with damage/danger reads; a signature green with heal/confirm. Resolve the collision explicitly: shift the signature's exact hue/value away from the gameplay code, or reserve the gameplay code's saturation band so both can coexist; never let the player's learned reads and the brand fight.

## Consistency is the mechanism

The recognition payoff comes entirely from repetition under discipline:

- **Same values everywhere.** One canonical definition of each palette color, applied across every touchpoint: icon, store page, UI, marketing, merch. Drift reads as counterfeit.
- **Perceptual anchoring.** The same defined color _reads_ differently on different grounds (`theory-core.md` § _Color is relational_): dark UI vs white store page vs video thumbnail. Keep the color's perceived identity stable by controlling its immediate neighbors (a consistent outline, backing shape, or companion neutral), not by re-tuning the color per surface.
- **Live-ops and seasonal skins shift accents, never the base.** Event theming recolors the accent layer and lighting over a locked base palette; the signature and the palette roles survive every event. (The gameplay-code twin of this rule is in `game-conventions.md`.)

## Character color as IP

For game brands, characters ARE brand assets:

- **A mascot's palette is a brand palette**: same ownability logic, same consistency discipline, same canonical color definitions. The mascot's 2–4 color identity should be readable at app-icon scale and distinct within its genre shelf.
- **A roster is a brand system:** one shared register and detail language (the brand voice), distinct per-character palettes (the product line). Character-design mechanics are separate; the brand lens adds: the _hero_ character's palette usually carries the brand's signature, and the roster's combined palette should reconstruct the brand palette when seen as a lineup.
- **Recurring symbolic colors compound like brand colors**: a story element's exclusive color (see `game-conventions.md` § _Mood palettes and the color story_) is in-world brand equity; protect its exclusivity the same way.
