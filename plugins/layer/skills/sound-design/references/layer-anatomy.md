# Layer anatomy: building one sound

Every designed effect in the discipline decomposes into four functional layers. They are not
stylistic choices; they are the parts a listener uses to identify what happened, how big it was,
where it was, and what it was made of. A brief that names only the event ("a sword hit") leaves all
four to the model's average.

| Layer         | What it carries                                                   | Gets it wrong by                                                         |
| ------------- | ----------------------------------------------------------------- | ------------------------------------------------------------------------ |
| **Attack**    | The transient. The ear timestamps the event by this alone.        | Being soft, late, or smeared, reads as input lag                         |
| **Body**      | Weight, size, material, the sound's actual character              | Being thin, or being the only thing present                              |
| **Tail**      | Decay, and the space the event happened in                        | Ringing on past the moment, or being absent so the sound feels pasted on |
| **Sweetener** | The one detail that makes it this sound rather than a generic one | Being loud enough to compete with the body                               |

Worked decompositions:

| Sound            | Attack             | Body               | Tail              | Sweetener                       |
| ---------------- | ------------------ | ------------------ | ----------------- | ------------------------------- |
| Gunshot          | firing-pin click   | blast and low boom | room slap         | shell casing, mechanical action |
| Sword hit        | blade contact snap | metal ring         | sustained shimmer | leather creak, a breath         |
| Coin pickup      | a tick             | tonal chime        | short bloom       | a tiny high sparkle             |
| Heavy landing    | boot scuff         | sub thud           | dust settling     | armor rattle                    |
| Door forced open | latch crack        | wood groan         | room reflection   | hinge squeal                    |

## Working order

Body first, as the anchor: it decides how big the thing is. Then the sub underneath for weight,
then detail on top **at a lower level so it flavors rather than dominates**, and the tail extending
past the others so the sound finishes rather than stops. Getting the order wrong is how a sound ends
up busy and still not heavy: detail was added where weight was missing.

Diagnosis shortcuts:

- **"Doesn't feel heavy"** → the body has no sub layer under it. Adding volume raises everything,
  including the detail that is already too loud; adding a low layer is the fix.
- **"Feels cheap / plasticky"** → no sweetener, so it is the generic version of itself.
- **"Feels pasted on / disembodied"** → no tail, so it did not happen anywhere.
- **"Feels laggy"** → the attack is soft or preceded by silence; it is not a mixing problem at all.
- **"Too busy"** → two layers are competing for the same job; one of them is the sweetener and
  belongs quieter.

## Two ways to get the layers

### One prompt, layers named inside it

The only option for direct generation, and the right default for a single sound. Name each layer as
its own clause rather than piling up adjectives:

> base layer: a low-frequency sub thud with no high content; mid layer: splintering dry wood;
> top layer: a short bright snap at the onset; tail: a small room reflection dying in 300 ms

The model reads this as a description of one composite event, which is what you want. Keep the
layers to three or four; past that they blur back into an average.

### Separate clips, combined afterwards

When the available tools can edit audio, generate the layers as **separate clips** and combine them.
This is how the craft actually works, and it is the only path with real control over the
body-to-detail ratio:

- **Trim** the leading silence off each layer so the composite starts on its transient
- **Size** a layer by slowing it and lowering its pitch, which adds weight and reveals detail in fast
  material; the reverse shrinks it. The classic way to make something feel enormous is a real sound
  played slower, not a bigger sound. Many speed controls keep the pitch where it was, which stretches
  the sound without making it bigger, so check which kind you have
- **Balance** each layer's level before the mix, which is where the "flavors rather than dominates"
  rule gets enforced rather than hoped for
- **Mix** the layers into one clip

Reach for this when the user has already rejected a single-prompt take on weight or balance, when
the sound is a composite of genuinely different materials, or when the same body needs several
different sweeteners across a pack. For one short one-shot, one prompt is better: assembling a UI
click from parts is cost with no return.

The same applies to a **sequence** rather than a stack: a run of distinct events ("footsteps down a
hallway, then a door opens") comes out mixed into mush from one prompt. Generate the events
separately and place them.

## Sizing the window to the sound

The clip length is the parameter; what happens inside it is the prompt. A two-second request for a
click returns the click plus a second and a half of invented tail for someone else to trim, so state
the length the sound actually occupies and then shape the inside of it ("hard click at onset, silent
by 300 ms"). Ambience inverts this: long enough that the repeat is not the first thing anyone
notices, and looped rather than trimmed.

Generated clips routinely arrive with a few milliseconds of leading silence or a soft ramp before
the onset. On a hit, a jump, or a tap that delay is audible as lag. Trimming removes it;
where the clip cannot be edited, ask for the onset at the first sample in the prompt and say plainly when
the delivered clip still has a ramp in front of it rather than implying a tightness that is not
there.
