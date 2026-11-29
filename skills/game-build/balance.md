# Balance

Loaded by `game-build` in phase 2, and again for any change to rules, content or dice. Sources are in `sources.md`.

## Build the simulator before any screen

A simulator is a script that plays whole games through the rules core with no screen and prints win rates. It is cheap because the core is pure and seeded (phase 1), and it is the first consumer of the core: if it is awkward to write, the core's API is wrong, and you found out before a screen depended on it.

1. **Bots at several skill levels.** At least three: a *smart* one that plays to win, a *careful* one that avoids risk, and a *reckless* one that always pushes. Each is a pure function from state to action. They are plain code, not a language model.
2. **Seeded runs.** A run is a list of seeds, so the same command gives the same numbers on any machine.
3. **Report by part, not only overall.** Win rate per bot, per level and per card or unit, plus how long games last. A card far from the overall rate is the one to retune.
4. **A fast sample mode.** A few hundred games in seconds for the inner loop; the full run before a PR.
5. **Invariants, checked after every action.** Write down what must be true in every state of every game: each piece is in exactly one place, no meter is below zero, what leaves one pile arrives in another. The simulator checks the list after each action it plays. The first one that breaks stops the run and writes out the seed and the actions so far; because the core is seeded, that file replays the bug exactly.

## Bands, held by tests

Ask the user for the target once, with a recommendation (for a co-op game against the rules, smart play winning about 55 to 80% is a sane start; a duel between two players should sit near 50%). Then write tests that hold it:

- Smart play wins inside the band.
- Smart play beats careful and reckless play by a clear margin, so skill matters.
- Every simulated game finishes. A game that can't end is a rules bug (two things that heal each other for ever), and the test names the seed.
- Each harder level or mode has its own band.
- **A floor under the band.** Add two more bots: one that does nothing it isn't forced to, and one that picks at random. If random play gets most of the way to smart play, the game is mostly luck. Report the gap.
- **More than one way to be smart.** Give two bots equal skill and different plans. If one always finishes ahead of the other, one strategy dominates and the choice between them is not a real one. Report that too.

**When a band test fails, fix the balance. Never loosen the test** without the owner saying so; a band is their decision, not a tuning knob.

## Tuning

- One change at a time, then run. Two changes at once hide which one moved the number.
- Record the before and after numbers in the PR and in the project's balance table.
- Retune the new thing (the card, the twist, the boss) before touching the baseline everyone already plays.
- A mechanic argued about in chat goes to the simulator first. It will overturn confident opinions, including yours.

## Pacing and progression

Win rate says who wins, not what the game is like to sit through. From the same runs, also report:

- How many turns (or minutes of play) until a new player's first win, and until their first loss.
- Where the game has a currency: the longest stretch in which nothing is affordable, and the largest jump in cost from one purchase to the next.

Give each a band, agreed with the owner like the win-rate bands, and hold it with a test. A wait or a jump outside its band is retuned like any other number.

## What bots can't tell you

- **Language models make poor balance bots.** One measured report had model players doing worse than random play. Use a model for what it is good at: a *confused first-time reader* of card text and tips. Give it only the words a new player sees and ask what it thinks each card does; every wrong guess is unclear text.
- **Real players don't play like bots.** They misread, forget and play for fun. If the game reports results (privately, with no personal data), tune from those before changing rules on a bot's say-so.
- **Feel is not a number.** A 60% win rate can still feel unfair. That goes under "needs a human" in the handback.

## Gate checks

- The band tests pass on the full run.
- The no-stuck-game test passes, and no invariant broke on the full run.
- The simulator's numbers are in the PR, with the command that produced them.

## Worked example

In Doodle Defenders the simulator overturned a "one card a turn" rule for battle items before any screen existed; letting enemies act mid-round took heroes from about 55% to 22%, and a follow-up rule brought them back to about 48%, all measured, none argued. A test plays 1,200 games and fails if one doesn't finish. Those numbers are that game's; yours come from your simulator.
