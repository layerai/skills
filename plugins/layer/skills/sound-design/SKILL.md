---
name: sound-design
description: "Use when a sound effect or ambience has to be designed or diagnosed rather than named: an impact that needs more weight, a creature, weapon or portal that does not exist, something unusual, a whole SFX pack, or effects that arrive thin, generic, laggy or muddy together. Skip when the user names a sound to generate verbatim, or asks only about model choice and parameters. Keywords: SFX, foley, layers, transient, variants, footsteps, UI sounds, ambience, sound pack."
license: MIT
---

# Sound design

Craft for anyone designing an effect rather than requesting one. This skill owns the _thinking_:
what the sound is made of, what physical event to describe, and how a set of effects sits together.
How that becomes prompt text, and which parameter carries it, belongs to audio prompting guidance; load
this skill alongside it when the design itself is the hard part.

## Core principles (always apply)

1. **A designed sound is four layers, not one sound.** Attack (the transient the ear timestamps the
   event by), body (weight and character), tail (decay and the space it happened in), sweetener (the
   one detail that makes it specific rather than generic). A brief naming only the event gets the
   model's average of all four. Name them separately and the result is yours.
2. **Describe the physical recipe, not the fiction.** This is the whole of foley. A model has heard
   celery snap ten thousand times and has never once heard a skull break or a dragon's wing. Ask for
   the fiction and you get a library cliché; ask for wet fibrous stalks snapping close-miked and you
   get the sound the fiction needed. Everything impossible decomposes into materials that are not.
3. **The transient is the event; everything else is character.** It is also the first thing a model
   smears. A soft or delayed onset reads as input lag under gameplay no matter how good the body is,
   so state it: "a hard click with no pre-ring" is checkable in a way "punchy" is not.
4. **One violated property is what makes a sound novel.** Take something real, give it a single
   property it has no business having, and describe the result. A whole invented palette comes from
   one such move per sound; two at once returns noise.
5. **A pack is a mix, not a list.** Individually good effects sum to mud because the models center
   almost everything in the same presence band. Assign each event class a frequency range before
   generating, and reserve the band that has to cut through for the sound that has to cut through.
6. **Pitch direction carries meaning.** Rising and consonant reads as reward, confirmation,
   acquisition; falling, low, or dissonant reads as penalty, failure, warning. This is close to
   universal, and it is decided in the brief rather than discovered afterwards.

## When to read which reference

Load the reference that matches the decision, alongside these principles:

- **Building one sound**: the four layers, working order, how to get them in a single prompt versus
  as separate clips combined in a graph, transient language → [layer-anatomy.md](references/layer-anatomy.md)
- **A sound nobody can record**, or a brief asking for something novel, strange, or evocative:
  material substitution, the recipe method, the one-violated-property rule, and which studio
  transformations survive a text prompt → [foley-and-invention.md](references/foley-and-invention.md)
- **Choosing words the models actually know**: the production and effect terminology they were
  trained on, and what each term buys → [sfx-lexicon.md](references/sfx-lexicon.md)
- **A set of effects rather than one**: spectral budget by event class, valence by pitch, what makes
  a variant family sound like one event, pack coherence → [pack-design.md](references/pack-design.md)

Layered asks load more than one: a creature vocalization for a pack of enemies wants
`foley-and-invention.md` + `pack-design.md`.

## Worked routings

| Ask                                        | Reference(s)                          | The design call                                                                                          |
| ------------------------------------------ | ------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| _"The impact doesn't feel heavy enough"_   | `layer-anatomy.md`                    | Missing sub body, not missing volume: add a low layer under the existing hit rather than re-rolling      |
| _"A sound for our lava golem's footstep"_  | `foley-and-invention.md`              | Recipe it: stone grind + a wet crackle sweetener + a dust-laden tail; never prompt the golem             |
| _"Something unusual for the portal"_       | `foley-and-invention.md`              | One violated property on a real source: a struck glass that keeps rising instead of decaying             |
| _"The UI clicks feel cheap"_               | `layer-anatomy.md` + `sfx-lexicon.md` | Transient discipline first (hard onset, no pre-ring), then a tonal body with the valence the state wants |
| _"Our whole pack turns to mush in combat"_ | `pack-design.md`                      | Spectral budget: impacts to sub/low, the hit confirmation keeps the presence band alone                  |
| _"The footsteps sound robotic"_            | `pack-design.md`                      | A variant family of one event, not one clip, and variants differ in performance, not in kind             |
| _"An ambience for the flooded cavern"_     | `layer-anatomy.md` + `sfx-lexicon.md` | Ambience is a bed, so the space is the subject: drone plus sparse events, no melody, no rhythm           |

## Boundaries

- **Model choice, parameters, and prompt wording** (which model, `duration_seconds`, the `loop`
  parameter, containers, batch sizing, and the sentence that goes in the prompt field) belong to
  audio prompting guidance. State the design decision here and let that guidance express it.
- **Music, including stings and UI motifs with pitch content beyond a single figure**, is
  music direction, not sound design.
- **Delivery finishing is a workflow graph, not a generation parameter.** Trimming to the onset,
  fades, level and loudness normalization are real nodes and are covered in
  [pack-design.md](references/pack-design.md); generating directly, none of them are available and the clip
  arrives as the model made it. Sample rate and channel count are neither: no surface sets them.
