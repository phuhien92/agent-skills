# Sources

Loaded by `game-build` when someone asks where a rule comes from, or before quoting a number from these files. Research gathered on 2026-11-29. Numbers are as reported by that research, not re-measured by this skill: re-measure before you rely on one.

The research listed lessons and links separately, so each "Used for" below is this skill's reading of which source backs which rule. Licence notes matter here. Take ideas from every source; take code only where the licence allows and the project's own rules agree.

## Architecture: pure seeded rules, an event list, one presentation queue

| Source | Used for | Note |
|---|---|---|
| [boardgame.io](https://github.com/boardgameio/boardgame.io) | Moves as pure functions of state, randomness held in state, replay from a log | MIT |
| [Pokémon Showdown client](https://github.com/smogon/pokemon-showdown-client) | A battle log played through one step queue that can seek to any turn | AGPL: ideas only |
| [OpenDuelyst](https://github.com/open-duelyst/duelyst) | The game layer stepping one queue of actions and showing the next step | Reported as CC0; this skill takes ideas only |

## Motion, feel and performance

| Source | Used for |
|---|---|
| [Motion: performance](https://motion.dev/docs/performance) | Which properties animate off the main thread; the Web Animations API |
| [web.dev: compositor-only properties](https://web.dev/articles/stick-to-compositor-only-properties-and-manage-layer-count) | Animate transform and opacity; manage layers and `will-change` |
| Talks: [1](https://www.youtube.com/watch?v=Fy0aCDmgnxg), [2](https://www.youtube.com/watch?v=AJdEqssNZ-U), [3](https://www.youtube.com/watch?v=tu-Qe66AvtY) | Game feel: layered feedback, hit-stop and screenshake, and shake as decaying "trauma" squared times noise. Titles were not re-checked when this file was written |
| [ZzFX](https://github.com/KilledByAPixel/ZzFX) | Sounds as parameter arrays, synthesised at play time |

Engine sizes quoted in `architecture.md` (gzip: Phaser 352 KB, PixiJS 255 KB, Excalibur 183 KB, LittleJS 180 KB, KAPLAY 69 KB) are from the same research pass; versions change, so measure the one you would ship.

## Balance and playtesting

| Source | Used for |
|---|---|
| [AI playtesting: when your game tests itself](https://bennycheung.github.io/ai-playtesting-when-your-game-tests-itself) | Seeded bot playtests; the report of language-model players doing 39% worse than random, which is one report, not a law |

## Building with agents

| Source | Used for |
|---|---|
| [Building a C compiler with parallel agents](https://www.anthropic.com/engineering/building-c-compiler) | Task locks, quiet test output, a fast sample mode, evidence an agent can read |
| [Claude-Code-Game-Studios](https://github.com/Donchitos/Claude-Code-Game-Studios) | Design and decision record before code; staged reviews |
| [godogen](https://github.com/htdt/godogen) | Trimming guidance as tools improve (it cut an 828-line reference) |
| [awesome-gamedev-agent-skills](https://github.com/gamedev-skills/awesome-gamedev-agent-skills) | A survey of what other game skills cover |
| op7418/guizang-game-skill | The verified / ran without error / needs a human sort, already adopted pack-wide. AGPL-3.0; no text copied |

## The worked example

Doodle Defenders (the owner's co-op card battler): its agent rules file for how invariants are written, and its 30-day retrospective (358 commits, 66 merged PRs) for what worked and what didn't. From that retrospective:

- Worked: rules apart from screens; balance measured; rules written down; independent review; mockups first; privacy by not collecting.
- Didn't: review after merge (five PRs, five follow-up fixes); device checks that weren't trusted; twelve agents in parallel; no real device or child in the loop; documents growing heavy.
- Changed: no merge before review and a clean device run; at most four agents in parallel.

Its rules are its own. This skill carries the shape of them, never the rules themselves.

## Not from a source

US Copyright Office guidance on AI-generated work is the reason `agents-process.md` says to record human direction. This file doesn't interpret it; the owner checks what applies.
