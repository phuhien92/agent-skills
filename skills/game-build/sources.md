# Sources

Loaded by `game-build` when someone asks where a rule comes from, or before quoting a number from these files. Research gathered on 2026-11-29. Numbers are as reported by that research, not re-measured by this skill: re-measure before you rely on one.

The research listed lessons and links separately, so each "Used for" below is this skill's reading of which source backs which rule. Licence notes matter here. Take ideas from every source; take code only where the licence allows and the project's own rules agree.

## Architecture: pure seeded rules, an event list, one source of presentation times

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

Engine sizes quoted in `architecture.md` (gzip: Phaser 352 KB, PixiJS 255 KB, Excalibur 183 KB, LittleJS 180 KB, KAPLAY 69 KB) are from the same research pass. **No link was kept for them and this pack did not measure them**: treat them as unsourced, and measure the one you would ship.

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
| op7418/guizang-game-skill (named by the research; no link kept) | The verified / ran without error / needs a human sort, already adopted pack-wide. AGPL-3.0; no text copied |

## A second research pass: other game-building skill packs

Read on 2026-11-29 for ideas only. No text was copied from any of them; every sentence in these files is this pack's own. Licences are as the research reported them and were not re-checked here: check one yourself before taking more than an idea.

| Source | Licence | Used for |
|---|---|---|
| [playtest-bot](https://github.com/Sparkah/playtest-bot) | MIT | A device run bound to the code it ran on (the receipt); pacing numbers from bot runs; a play script that sends only what a player can; headless traps (page focus, not waiting for network idle); no capture is a fail |
| [Claude-Code-Game-Studios](https://github.com/Donchitos/Claude-Code-Game-Studios) | MIT | Evidence tied to a build before a gate passes; a fuller pitch before any code |
| [novel-to-game](https://github.com/zenstory-ai/novel-to-game) | MIT | The blind first-player playtest by a fresh agent, and grading what it finds |
| [playtest-lab](https://github.com/miandbits/playtest-lab) | MIT | Invariants checked after every simulated action, with a replayable trace; idle and random bots as a floor; testing whether one strategy dominates |
| [awesome-gamedev-agent-skills](https://github.com/gamedev-skills/awesome-gamedev-agent-skills) | Apache-2.0 | Its card-game skill for state invariants; its save-systems skill for versioned saves and migrations |
| [godogen](https://github.com/htdt/godogen) | MIT | Save round-trip tests; headless capture traps |
| [threejs-game-skills](https://github.com/majidmanzarpour/threejs-game-skills) | MIT | The loop written as one sentence with its threat and its stakes; progression measures |

Which source backs which rule is, again, this skill's reading. The P0 to P3 grades, the five-line release pass, the progress file and "passed with accepted risk" are this pack's own shapes for those ideas: house rules, not findings. None of the eight additions has been used on a real game yet, the receipt included.

## The worked example

Doodle Defenders (the owner's co-op card battler): its agent rules file for how invariants are written, and its 30-day retrospective (358 commits, 66 merged PRs) for what worked and what didn't. From that retrospective:

- Worked: rules apart from screens; balance measured; rules written down; independent review; mockups first; privacy by not collecting.
- Didn't: review after merge (five PRs, five follow-up fixes); device checks that weren't trusted; twelve agents in parallel; no real device or child in the loop; documents growing heavy.
- Changed: no merge before review and a clean device run; at most four agents in parallel.

Its rules are its own. This skill carries the shape of them, never the rules themselves.

## No outside source: house rules and our own measurements

Nothing below has a link behind it. "House rule" means the owner's projects chose it and it worked there; it is a habit, not a finding. "Measured by us" means a number counted in the worked example on the date given, never re-measured for this skill.

| Item | Where it is stated | What it is |
|---|---|---|
| Tap targets of at least 44 px | `architecture.md`, `agents-process.md` | House rule, from the worked example's rules file |
| No SVG blur, turbulence or morphology filters where iOS Safari runs them | `motion-and-feel.md` | House rule, from trouble seen in the worked example. No measurement was kept, so test it on your own art |
| Fire an event twice 30 ms apart | `motion-and-feel.md` | House rule; the 30 ms is a convenient gap, not a measured threshold |
| The list for games for children | `agents-process.md` | House rule, from the worked example's rules file. Not legal advice |
| Call `codebase-rubric` when one file passes about 800 lines | `SKILL.md` | House rule |
| Smart play winning about 55 to 80% of a co-op game; a duel near 50% | `balance.md` | House rule: a starting recommendation, from the bands the worked example holds |
| At most about four agents at once | `agents-process.md` | House rule, set after the worked example's retrospective (twelve at once went badly) |
| Five PRs merged before review, five follow-up fixes; 358 commits, 66 merged PRs | `agents-process.md`, below | Measured by us on 2026-11-29, in the worked example's retrospective |
| 55% to 22% to about 48%; a test of 1,200 games | `balance.md` | Measured by us: the worked example's simulator and tests, as its rules file stated them on 2026-11-29 |
| A director built from one plan | `motion-and-feel.md` | A recommendation drawn from the three architecture sources above. No project of ours has built one, so it is unproven here and is not a gate |

## Not interpreted here

US Copyright Office guidance on AI-generated work is the reason `agents-process.md` says to record human direction. This file doesn't interpret it; the owner checks what applies.
