# The lexicon these models were trained on

Sound-effect models are trained on libraries whose files were named and tagged by sound
professionals, so the discipline's own terminology is a **more precise instrument than plain
description**. "A short chime" is a guess; "a bright one-shot UI confirmation with a bell-like body"
lands. This file is that vocabulary.

## Category words that carry a whole shape

| Term         | What the model returns                                   | Reach for it when                           |
| ------------ | -------------------------------------------------------- | ------------------------------------------- |
| **Impact**   | a collision, anything from a tap to a catastrophic crash | anything hitting anything                   |
| **Whoosh**   | movement through air, no collision                       | swings, dashes, passes, transitions         |
| **Ambience** | a continuous background environment                      | a place rather than an event                |
| **Drone**    | a continuous textured tone with no rhythm                | unease, machinery, a held atmosphere        |
| **Braam**    | the big brassy cinematic hit                             | a reveal, a title card, a catastrophe       |
| **Glitch**   | digital malfunction, stutter, sci-fi transition          | corruption, hacking, teleport, error states |
| **Riser**    | rising intensity that arrives somewhere                  | a charge-up, an incoming event, a build     |
| **One-shot** | a single non-repeating event                             | almost every player-triggered sound         |
| **Loop**     | seam-free repetition                                     | ambience, engines, held states              |
| **Foley**    | a performed, recorded, physical-object read              | anything that must be believable            |

**Production framing words are effective tokens, not filler.** "High-quality, professionally
recorded footsteps on grass, sound effects foley" reliably beats "person walking on grass": the
framing tells the model which corner of its training data to answer from. Reach for "close-miked",
"studio-recorded", "field recording", "clean", "dry" the same way.

## Transient and envelope vocabulary

This is the most checkable language available, because these words describe measurable shape:

- **Attack**: "hard", "sharp", "instant", "no pre-ring", "soft", "slow ramp over 200 ms"
- **Sustain**: "no sustain", "steady hum", "wavering", "held"
- **Decay**: "fast exponential decay", "abrupt cut", "long ring-out", "dying in 300 ms"
- **Overall shape**: "one-shot", "stutter", "pulsing", "swelling", "sucking"

## Texture and character

- **Material reads**: wooden, metallic, glassy, ceramic, fleshy, papery, rubbery, gritty, wet, dry
- **Quality reads**: hollow, dense, brittle, warm, thin, fat, nasal, woody, buzzy
- **Distress**: overdriven, "like a speaker pushed past its limit", crushed, saturated, clipped
- **Tonal content**: "a subtle ring at 2 kHz", "no high content", "sub-heavy", "bright and airy"

Naming a frequency is legitimate and it works. It is also how the spectral budget in
`pack-design.md` gets enforced.

## Space

- **Distance**: close, intimate, at arm's length, mid-distance, far, distant
- **Reflection**: dry, bone-dry, unreverbed, a small room reflection, a long stone-hall tail
- **Character of the space**: cavernous, dead room, stairwell, tiled bathroom, forest clearing,
  inside a car
- **Field**: mono and centered, wide stereo, hard-panned, moving left to right

For a positional game sound, close and dry is almost always right: the engine adds the space, and a
clip that already carries a room cannot be placed anywhere else.

## Words that do nothing

These read as effort but carry no signal, and they crowd out words that do:

- **Pure affect with no sonic content**: epic, awesome, amazing, satisfying, juicy, perfect
- **Musical descriptors on non-musical effects**: "in the key of C" is meaningless for a footstep
- **Quality claims with no direction**: professional (on its own), high-end, AAA, polished
- **Named records, artists, studios, franchises, or commercial titles**: describe the mechanics and
  the expectation instead

"Satisfying" is the most common one and the most wasteful: what is meant is a hard transient, a
tonal body, and a rising figure, all three of which are sayable.

## Short musical material without a music model

A sound-effect model handles brief musical figures: a drum loop at a stated BPM, a short brass
stab in a named key, a two-note confirmation. This is the right home for a UI motif or a tiny
sting, and it avoids routing a half-second sound through a music model. Anything with an
arrangement, a development, or a repeat the player will sit inside belongs to a music model.
