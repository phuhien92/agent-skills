# Architecture

Loaded by `game-build` in phases 1 (Rules) and 5 (Screens). Where a rule here comes from is in `sources.md`.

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

## Screens (phase 5)

- In a game drawn with DOM and SVG, every piece, move and choice a player can pick is a real `<button>` whose label says the numbers out loud. Any game is fully playable by keyboard, or its rules file says why not.
- Meaning never rides on colour alone: a meter shows its count in text.
- Names and numbers sit above every moving layer.
- Lay out for the smallest phone first; give tablets and landscape their own layout rather than a stretched phone. Decide whether the page may scroll, and what happens when the game can't fit (a "turn your phone" screen beats a broken one).
- Tap targets are at least 44 px. Nothing important depends on hover.

## Worked example

Doodle Defenders, a co-op card battler: the engine and dice files import no React, DOM, audio or analytics and never call `Math.random` or `Date`; effects resolve by kind; card text is generated from card data; the leaderboard stores a seed and moves and replays them; online rooms store the seed plus accepted actions. Its retrospective credits the simulator, the leaderboard and online play to that one decision. Take the shape, not its rules.
