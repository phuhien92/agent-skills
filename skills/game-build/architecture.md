# Architecture

Loaded by `game-build` in phases 0 (Settle), 1 (Rules) and 5 (Screens). Where a rule here comes from is in `sources.md`.

## The pitch (phase 0)

For a new game, or a new mode of one, the one-sentence pin is not enough to build on. Write four more things, short, and get them agreed or mark them as guesses:

- **The loop**, in this shape: "the player does X to get Y while Z threatens; success gives A, failure costs B." If a clause is hard to fill, the game has a hole there.
- **What a better player does differently.** If the answer is "nothing", there is no skill in it yet, and the simulator's smart bot will have nothing to be smart about.
- **Two things the game is not.** They settle later arguments about scope.
- **The result that would make you stop**: the simulator number or playtest finding that says this idea doesn't work.

Each clause is a claim, so it gets a proof later: as the build goes on, write beside each one the test or simulator number that shows it holds. A clause with nothing beside it at phase 8 goes under "needs a human".

## The rules core (phase 1)

One function changes the game: `reduce(state, action)` returns the next state. Everything else follows from keeping it pure.

- **Pure.** The core imports no view library, no DOM, no audio, no analytics, no clock and no random source. A test greps its imports.
- **Seeded.** Randomness is state. The deal comes from a seed; a die is a value in state advanced by a function. `newGame(seed)` always deals the same game.
- **Events out.** `reduce` also records what happened as a list of events on the state (hit, heal, knocked out, round ended). The screen reads that list to animate and play sounds. It never works out an outcome itself.
- **Content is data.** Units, levels, enemies and effects (cards, in a card game) are declared in data files. An effect resolves by its `kind`, never by an item's id or a level's number. New content that needs new behaviour adds a new kind anything could use.
- **Text comes from the data.** Rules text a player reads (a card's, an effect's) is generated from the same data the core runs, so the words can't drift from the rule.
- **Previews run the core.** A button that shows "this will deal 4" runs the real code on a copy of the state. It doesn't redo the sum.

Why it pays: an exact replay gives you the simulator (phase 2), a leaderboard that replays moves instead of trusting a score, online play where every screen replays the same action list, and bug reports that are one seed and a move list.

**Gate checks**

- Same seed and the same actions give a deeply equal state, across many seeds.
- The core's import graph has no view, clock or random source.
- Every action that is accepted changes the state; an illegal one is refused, not ignored silently.

**Traps**

- A "small" rule in a component (a disabled button that decides legality by itself). Ask the core.
- `Math.random` or `Date.now` inside the core, even for something cosmetic. Cosmetic randomness gets its own seeded stream so it never shifts a die roll.
- A mode added as a fork of the core. A mode is a value in state; the old mode's tests keep passing unchanged.

## Engine and library choice (phase 5)

Decide once, write the decision down, and hold it with a budget test.

- **A card, board or puzzle game drawn with DOM and SVG needs no canvas or WebGL engine.** An engine costs bundle size and it costs the real buttons and labels that keyboard and screen-reader play rely on. Reported gzip sizes (see `sources.md`): Phaser 352 KB, PixiJS 255 KB, Excalibur 183 KB, LittleJS 180 KB, KAPLAY 69 KB. Pick an engine when the game needs what one gives: many moving sprites, physics, a camera, a tile map.
- **One animation library at most.** Check its licence before adopting it: free to use is not the same as open source, and a runtime for authored animation files can cost more than the whole game.
- **The Web Animations API costs nothing** and runs transform and opacity off the main thread. `finish()` is skip and `playbackRate` is fast-forward, which is most of what skip and fast-forward need (`motion-and-feel.md`).
- **Set a first-load budget and hold it with a test.** The first load carries only the game. Every other page or large piece is lazy-loaded behind a placeholder.

## Saved data (phase 5)

Decide this before the first release, because after it every mistake is in a player's browser.

- **Every save carries a version number**, from the first one written.
- **A migration is a pure function** from one version to the next. Each step has its own test, and an old save reaches the present by running the steps in a row.
- **A save newer than the code is refused**, not half-read: an old tab must not damage what a newer build wrote.
- **Two tests hold the round trip.** One saves, reloads in the middle of a game and compares the state with what it was. The other loads a damaged save and expects a clean start, not a crash.
- **Once players have saves, a change to the shape of the state ships with its migration**, in the same PR.

## Words and numbers (phase 5)

Every string a player reads comes from data, not from a component, and every number and date is formatted through `Intl`. A second language then stays a data change, and a decimal comma never turns one number into another.

## Screens (phase 5)

- In a game drawn with DOM and SVG, every piece, move and choice a player can pick is a real `<button>` whose label says the numbers out loud. Any game is fully playable by keyboard, or its rules file says why not.
- Meaning never rides on colour alone: a meter shows its count in text.
- Names and numbers sit above every moving layer.
- Lay out for the smallest phone first; give tablets and landscape their own layout rather than a stretched phone. Decide whether the page may scroll, and what happens when the game can't fit (a "turn your phone" screen beats a broken one).
- Tap targets are at least 44 px. Nothing important depends on hover.

## Worked example

Doodle Defenders, a co-op card battler: the engine and dice files import no React, DOM, audio or analytics and never call `Math.random` or `Date`; effects resolve by kind; card text is generated from card data; the leaderboard stores a seed and moves and replays them; online rooms store the seed plus accepted actions. Its retrospective credits the simulator, the leaderboard and online play to that one decision. Take the shape, not its rules.
