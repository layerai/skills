# Pack design: a set of effects rather than one

A pack is not a list of good sounds. It is a **mix that has not been mixed yet**, and it will be
played back with several of its members firing at once, under music, possibly under speech. Most
packs that fail do so at this level while every individual clip is fine.

## The spectral budget

Generative audio models center almost everything in the same presence region, because that is where
library sound effects live and where the ear is most sensitive. Generate ten effects without a plan
and you get ten sounds competing for one band: individually crisp, collectively mud.

Assign each event class a range **before generating**, and put it in the prompts:

| Band      | Belongs to                                        | Prompt language                                    |
| --------- | ------------------------------------------------- | -------------------------------------------------- |
| Sub / low | impacts, landings, explosions, heavy doors        | "sub-heavy, low-frequency rumble, no high content" |
| Low-mid   | bodies, movement, footsteps, machinery            | "warm, woody, mid-weighted"                        |
| Presence  | **reserved**: the one thing that must cut through | "bright, forward, a clear ring around 2–3 kHz"     |
| High      | sparkle, UI ticks, cloth, detail                  | "airy, delicate, high and thin, no body"           |

Two rules follow:

- **The presence band is a budget with one holder.** It goes to the sound the player must never miss:
  the hit confirmation, the match, the reward. If every effect is "bright and punchy", nothing is.
- **Carve around anything that has to stay legible.** Where there is speech or a voiced tutorial,
  the effects around it get their mid content described away ("hollow, with the body scooped out")
  rather than turned down later.

When the diagnosis is "it all turns to mush in combat", this is the file, and the fix is a
re-generation with bands assigned, not a volume pass.

## Valence: pitch direction is meaning

Close to universal, and cheap to get right:

| Read                                        | Shape                                  | Use                                   |
| ------------------------------------------- | -------------------------------------- | ------------------------------------- |
| Reward, confirmation, acquisition, level-up | rising, consonant, bright              | pickups, matches, purchases, unlocks  |
| Neutral acknowledgement                     | flat, short, dry                       | navigation, selection, toggles        |
| Penalty, failure, warning                   | falling, low, dissonant, or buzzing    | damage, invalid input, timeouts, loss |
| Escalating pressure                         | rising and repeating, each step higher | combos, timers, a charging threat     |

A rising consonant figure for acquisition is convention strong enough that violating it reads as a
bug. The combo case is the one worth designing deliberately: pitching each successive hit up a step
turns a repeated event into a rewarding sequence, and it is the single cheapest piece of feel in any
scoring game.

Decide valence in the brief. It is not recoverable by editing afterwards.

## Variant families: same event, not different events

A game that plays one clip on every footstep sounds broken by the third step. The event wants a
family of three to five takes. Batch them as
several takes of one prompt, and keep separate events in separate calls. The craft
question is what makes a family a family:

- **Variants differ in performance, not in kind.** Same material, same space, same register, same
  length: a slightly different strike. Three footsteps that differ in _surface_ are not a family:
  they are three events, and cycling them sounds like the ground is changing.
- **Keep the transient consistent.** The attack is the event's identity. Variation lives in the
  body and the sweetener; a family whose members have different onsets reads as different actions.
- **Three is enough for anything the player triggers occasionally; five for a core verb**, the
  thing that fires every second of play.
- **Say what the family is when handing it over,** so whoever wires it cycles the clips instead of
  picking the best one. A pool played back at random with small pitch and level jitter is what turns
  four clips into apparent endless variety; a pool nobody was told about becomes one clip.

## Coherence across the pack

A pack should sound like it came from one world:

- **One space.** Pick the room once: all positional effects close and dry, ambience carrying the
  place, rather than letting each clip arrive with its own reverb.
- **One register.** Whether the pack is literal foley or stylized game feedback is a
  pack-level decision, not a per-sound one. A stylized pack with one literal recording
  in it makes the literal one sound broken.
- **One weight class.** If the impacts are enormous, the UI cannot be dainty, and vice versa.
- **Walk the loop, not the library.** One clip per event the player actually feels: the core verb's
  feedback, the payoff, the failure beat, and the session's ends. Two clips for one event is the
  usual excess; a clip for an event nobody notices is the other.

## Finishing the pack

A generated clip is a candidate, not a deliverable: loudness varies wildly from one generation to
the next, and a clip that starts with a few milliseconds of silence reads as input lag on a hit.
Generating directly there is nothing to be done about either: the clip arrives as the model made
it, and saying so is better than implying a tightness that is not there. **In a workflow, two nodes
finish the job** (a trim, and a volume pass carrying three separate controls), and a
pack bound for a game is worth authoring as a graph for exactly this reason:

| Node                     | Ports that matter                     | What it fixes                                                                       |
| ------------------------ | ------------------------------------- | ----------------------------------------------------------------------------------- |
| `audio.trim.v1`          | the cut bounds                        | leading silence before the transient, and a tail past the last bar                  |
| `audio.adjust_volume.v1` | `normalize`                           | EBU R128 loudness normalization, which is what makes a pack consistent clip to clip |
| `audio.adjust_volume.v1` | `fade_in_seconds`, `fade_out_seconds` | the click at a hard cut on a non-zero sample                                        |
| `audio.adjust_volume.v1` | `volume_db` (−60 to +40)              | the balance between layers, and a bed sitting under its effects                     |

Three things to get right:

- **Normalize the whole pack, not one clip.** Consistency is the point; one normalized effect among
  nine raw ones is worse than none, because it becomes the odd one out.
- **Fades are short.** A handful of milliseconds in and a little more out is enough to kill a click
  without softening the transient; a long fade-in destroys the attack, which is the event.
- **`fade_out_seconds` needs the clip's duration metadata and is skipped silently without it.**
  Check the result rather than assuming the fade applied.

The node's normalization targets the R128 figure, which is the console and broadcast convention;
mobile mixes sit hotter and the target is not adjustable here. Say what the graph did rather than
promising a platform's number, and leave the final say to whoever mixes the game: the relative
consistency is the part that is actually worth having.
