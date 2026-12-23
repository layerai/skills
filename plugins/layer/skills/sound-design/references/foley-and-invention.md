# Foley and invention: sounds nobody can record

## The central move

Foley's actual method is **material substitution**: the object recorded is almost never the object
depicted. Thunder is a sheet of aluminum waved. Fire is cellophane crinkled. Breaking bone is
celery snapped, and a crushed skull is walnuts. Hooves are coconut shells. A creature's ears opening
is lettuce leaves and celery stalks twisted together. An armored trooper running is roller skates,
a motorcycle helmet and a leather jacket bounced in the arms.

For a generative model this stops being trivia and becomes the **prompt vocabulary for everything
that does not exist**. The model has heard celery snap ten thousand times. It has never heard a
skull break, a dragon's wing, a mana surge, or a hull breach. Ask for the fiction and it returns
either a library cliché or an averaged mush; ask for the materials and it returns the sound the
fiction needed.

So: **name a real material, a real mechanism, and a real space.** Never the fiction.

| Wanted                  | Prompt this instead                                                           |
| ----------------------- | ----------------------------------------------------------------------------- |
| Breaking bone           | wet fibrous stalks snapping in sequence, close-miked, dry                     |
| A dragon's wing beat    | heavy canvas sail snapping taut, a low leathery whump, a dust-laden gust tail |
| A lava golem's footstep | grinding stone slabs, a wet crackle sweetener, a dusty settling tail          |
| A force field           | a struck steel cable ringing, pitched down, with a slow tremolo               |
| A spaceship hull groan  | a rope bridge under load, creaking timber, a vast metallic room               |
| A magic portal          | struck glass and a bowed metal bowl, close and shimmering                     |
| A zombie vocalization   | a hoarse exhale through a cardboard tube, wet gravel underneath               |
| A mech servo            | a camera lens focus motor, a ratchet click, pitched down                      |
| Slime movement          | wet cloth wrung out, a cornstarch squelch, close and intimate                 |
| An energy weapon        | a taut wire plucked and reversed, a hiss of compressed air, bright and dry    |

Build the recipe with the four layers from `layer-anatomy.md`: pick a material for the body, a
mechanism for the attack, a space for the tail, and one specific object for the sweetener. Every
component is something the model has heard.

## The one-violated-property rule

The most reliable way to get a novel, evocative, _unheard_ sound out of a text model: **take a sound
that exists, give it one property it has no business having, and describe the result.** Bells that
reveal a choir inside them. A thunderstorm in 6/8 time. An orchestra tuning that becomes a techno
beat. Struck glass that rises instead of decaying. A whisper with the reverb of a cathedral and the
proximity of a mouth at your ear.

Two rules about this:

- **One violation, not two.** A single impossible property against an otherwise coherent physical
  description is legible and strange; two at once returns noise, because the model no longer has a
  real event to anchor to.
- **Describe the result, not the process.** "A bell whose decay swells into a hidden choir" works.
  "A bell processed through spectral morphing" does not: the model has no processing chain, only a
  description of an outcome.

This is the answer whenever a brief asks for something unusual, otherworldly, signature, or
"not like a stock sound effect."

## Which studio transformations survive a text prompt

The discipline's transformation toolkit, triaged honestly by what is actually reachable. Describable
means the words move the result; executable means an audio editor can do it to the finished clip.

| Technique                        | What it buys                                                            | Reachable how                                                                                                                                                |
| -------------------------------- | ----------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Pitch down / slow**            | size, weight, menace; reveals detail inside fast material               | describable ("pitched down an octave, slowed, heavy"), and executable where the editor shifts pitch, not only speed                                          |
| **Pitch up / speed**             | shrinks, energizes, turns things comic or insectile                     | describable, and executable the same way                                                                                                                     |
| **Reverse**                      | turns a decay into a swell: every riser and every suction effect        | describable ("reversed cymbal swell", "a sucking inhale")                                                                                                    |
| **Reverse reverb**               | an ethereal pre-echo arriving _before_ the event; dread and premonition | describable by name                                                                                                                                          |
| **Doppler**                      | motion past a listener, pitch falling as it passes                      | describable ("passing close with a falling Doppler pitch")                                                                                                   |
| **Worldizing**                   | makes a clean sound genuinely belong to a place                         | describable as the space ("as if played through a small speaker in a concrete stairwell")                                                                    |
| **Shepard / Risset glissando**   | the endlessly rising illusion, tension with no ceiling                  | describable by name; strong for dread and for a charging mechanic                                                                                            |
| **Granular / resynthesis**       | a short source becomes an evolving drone or pad                         | partly describable ("granular", "stuttering grains", "a single struck note stretched into a bed"); the real control needs DSP that generation does not offer |
| **Formant / spectral treatment** | makes an object seem to _speak_, or turns a voice alien                 | partly describable ("formant-shifted", "vowel-like", "talking")                                                                                              |
| **Layer detuning**               | thickness and unease from two copies slightly apart                     | describable ("two detuned copies, slightly out of tune with each other")                                                                                     |

Where a technique is only partly describable, do not promise it. Describe the outcome, check what
came back, and say what the clip actually is.

## Ambience is a different job

An ambience is a **place**, not an event, so the space is the subject rather than the decoration:
room size, distance, reflections, the noise floor, and the stereo field. Build it as a continuous
bed plus sparse, irregular incidents: a drone with three or four events scattered across it reads
as a living place, where a dense loop reads as a sound effect stuck on repeat.

The failure mode is that a model given an atmospheric brief writes **music**. Lead with the
functional category ("environmental ambience, flooded cavern") and rule out the melody explicitly;
without the exclusion the model fills the space with a pad and a pulse.
