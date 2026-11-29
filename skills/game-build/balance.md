# Balance

Loaded by `game-build` in phase 2, and again for any change to rules, content or dice. Sources are in `sources.md`.

## Build the simulator before any screen

A simulator is a script that plays whole games through the rules core with no screen and prints win rates. It is cheap because the core is pure and seeded (phase 1), and it is the first consumer of the core: if it is awkward to write, the core's API is wrong, and you found out before a screen depended on it.

1. **Bots at several skill levels.** At least three: a *smart* one that plays to win, a *careful* one that avoids risk, and a *reckless* one that always pushes. Each is a pure function from state to action. They are plain code, not a language model.
2. **Seeded runs.** A run is a list of seeds, so the same command gives the same numbers on any machine.
3. **Report by part, not only overall.** Win rate per bot, per level and per card or unit, plus how long games last. A card far from the overall rate is the one to retune.
4. **A fast sample mode.** A few hundred games in seconds for the inner loop; the full run before a PR.

## Bands, held by tests

Ask the user for the target once, with a recommendation (for a co-op game against the rules, smart play winning about 55 to 80% is a sane start; a duel between two players should sit near 50%). Then write tests that hold it:

- Smart play wins inside the band.
- Smart play beats careful and reckless play by a clear margin, so skill matters.
- Every simulated game finishes. A game that can't end is a rules bug (two things that heal each other for ever), and the test names the seed.
- Each harder level or mode has its own band.

**When a band test fails, fix the balance. Never loosen the test** without the owner saying so; a band is their decision, not a tuning knob.

## Tuning

- One change at a time, then run. Two changes at once hide which one moved the number.
- Record the before and after numbers in the PR and in the project's balance table.
- Retune the new thing (the card, the twist, the boss) before touching the baseline everyone already plays.
- A mechanic argued about in chat goes to the simulator first. It will overturn confident opinions, including yours.

## What bots can't tell you

- **Language models make poor balance bots.** One measured report had model players doing worse than random play. Use a model for what it is good at: a *confused first-time reader* of card text and tips. Give it only the words a new player sees and ask what it thinks each card does; every wrong guess is unclear text.
- **Real players don't play like bots.** They misread, forget and play for fun. If the game reports results (privately, with no personal data), tune from those before changing rules on a bot's say-so.
- **Feel is not a number.** A 60% win rate can still feel unfair. That goes under "needs a human" in the handback.

## Gate checks

- The band tests pass on the full run.
- The no-stuck-game test passes.
- The simulator's numbers are in the PR, with the command that produced them.

## Worked example

In Doodle Defenders the simulator overturned a "one card a turn" rule for battle items before any screen existed; letting enemies act mid-round took heroes from about 55% to 22%, and a follow-up rule brought them back to about 48%, all measured, none argued. A test plays 1,200 games and fails if one doesn't finish. Those numbers are that game's; yours come from your simulator.
