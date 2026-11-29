# Motion, feel and sound

Loaded by `game-build` in phase 6, and for any new effect, animation or sound. Sources are in `sources.md`.

## One source for every time

**The rule is the property, not the design:** every duration and start time is written in one place, and no component recomputes one. Sound fires from the same event as the motion. The smallest form that meets it is one timing table plus one function that decides each effect's tier; phase 6 passes on that.

## The recommended design: one director

The director is where that table grows to, and it is a recommendation, not a gate. The rules core emits events. One pure function, the director, turns a list of events into a **plan**: cues with absolute start and end times, each naming its target, its effect and its sound.

```
plan(events, settings) -> [{ at, until, target, effect, tier, sound }]
```

With a director, everything that touches time reads that plan and nothing else:

- **Skip** jumps to the plan's end. **Fast-forward** scales it. **Replay** runs it again.
- **Sound** fires from the same cue as the motion, so they can't drift apart.
- **Reduced motion** is a setting passed to `plan`, which returns the still version: same information, no travel.
- **Tests** check the plan as data: no cue ends after the plan, nothing overlaps that shouldn't, the reduced-motion plan has no movement.

The trap is the same duration written in three components. The moment two places compute "when does the hit land", skip and sound sync break in ways no test sees. If the game already has that, moving the times into one table is the first step, before any new effect.

## Effects as data

- **Loudness tiers.** Each effect has a tier (small, medium, large) decided from the event's own kind, in one table. A scratch and a finishing blow never look the same, and nobody picks a size by taste per component.
- **Timings in one table**, so a "quick effects" setting halves every duration in one place.
- **The toolkit**, in the order a hit plays: wind-up (a short pull back), smear (a stretched in-between), impact frame (one flat, high-contrast frame), hit-stop (a few frames of freeze on contact), cut-in (a banner or portrait for the biggest moments). Use the top of the list often and the bottom rarely.
- **Shake adds up and decays.** Keep a "trauma" value from 0 to 1 per target; a hit adds to it, time drains it, and the offset is trauma squared times seeded noise. Don't restart a fixed keyframe animation on every hit. Shake the thing that was hit, not the screen.

## Rules every animation follows

- It ends still, in the resting state. A page full of loops is noise, and a loop hides a stuck state.
- It has a reduced-motion path that keeps the information.
- Names and numbers stay above every moving layer and stay readable throughout.
- It never takes a tap or blocks the next decision longer than it must.
- Nothing flashes.

**Double-fire check:** fire the same event twice 30 ms apart and assert that everything returns to rest: no element left offset, scaled, faded or mid-class. This catches most "the card is stuck tilted" bugs.

## Performance on phones

- Animate only `transform` and `opacity`. Move a whole SVG as one element; never animate its insides every frame.
- No SVG blur, turbulence or morphology filters where iOS Safari will run them. Cache finished art as bitmaps when it is drawn many times.
- Set `will-change` only while an effect plays, then remove it.
- Never re-render the view library on every animation frame. Hand elements to the browser's animation engine and get out of the way.

## Sound and music as data

- Synthesise sounds from parameter arrays rather than shipping audio files: small, tweakable in a diff, and original by construction.
- Each event kind maps to a sound in one function, next to the tier table.
- Vary the busy sounds (a tap, a small hit) slightly in pitch so they don't grate. Leave the meaningful ones (your turn, a win, danger) identical every time, because players learn them.
- Music sits well under the effects. What plays is decided by a pure function of game state, like everything else.
- Sound obeys one master switch, and nothing plays before the first tap.

## What you can't check

How a hit feels, whether the music is pleasant on a phone speaker, whether the timing is funny. Render what you can (a strip of frames, a plan printed as a timeline, a loudness number) and put the rest under "needs a human".

## Worked example

Doodle Defenders decides each effect's loudness from the event's kind in one function, halves every effect's time from one table for a "quick effects" setting, shakes the card and never the screen, and synthesises every sound and tune with Web Audio. It keeps one timing table and one tier function rather than a director, which meets the rule; a director is the recommended next step there, not a failing gate.
