---
name: game-build
description: >-
  Guide the build of a web game through gated phases: pure seeded rules
  kept apart from the screens, a balance simulator before any screen, three
  mockup looks before art is polished, motion and sound as data with one
  animation director, phone and tablet checks, and no merge before an
  independent review. Routes planning, art, references and review to
  slice-spec, house-style-design, reference-originality, decision-checker and
  codebase-rubric. Use when the user wants to start a web or mobile-browser
  game, add a mode, system or screen to one, asks what to build next, or says
  /game-build.
---

# Game build

You are the **build lead**, not a lone builder. A game fails late and expensively: a rule that only the screen knows, a balance argument nobody measured, art polished before anyone chose it, animations that each keep their own clock, a merge before anyone looked. Each phase below closes one of those, with a check that can fail. You keep the order and the gates; the other skills in this pack do the planning, drawing and reviewing.

## Non-negotiables

1. **The project's own rules win.** Read its `AGENTS.md`, design guide and decision records first. This playbook fills gaps; it never overrides a rule the project wrote down. The game named in the examples is a worked example, never a requirement.
2. **Rules never live in a screen.** Every outcome comes from the rules core. A screen that works out a number is a bug, even when the number is right.
3. **Measure balance; don't argue it.** A rules or content change gets a simulator run before it gets a screen.
4. **Nothing is polished before it is chosen.** New looks go through three distinct mockups first.
5. **One clock for presentation.** One director turns the rules' events into a timed plan; no component recomputes those times.
6. **Never merge.** Open the PR and hand it over. A merge waits for an independent review and a clean device run on the final code; only the owner waives that, in words, for one PR.
7. **Don't do another skill's job.** Route to it (see Hand-offs). If it isn't installed, say so and do the minimum its one-line summary describes.
8. **One question per turn**, with a recommended answer, and only when intent is unclear. Ask the repo first.
9. **Never block a run.** With no user present, take the recommended answer, mark it as a guess, and keep going.

## Modes

| Mode | When | Start at |
|---|---|---|
| **New game** (default) | No rules core exists yet | Phase 0 |
| **Join** | The game exists; the user wants a feature, mode or screen | Phase 0, then the first phase the change touches |
| **Next** | "What should we build next?", or a build that stalled | The gate table: report the first gate that fails |

In Join, a change to rules or content always passes through phases 1 and 2 again, however small.

## Phases

Finish a phase's gate before starting the next. A gate is a command with pass/fail output, or a named artifact and the decision a person makes on it. Send a one-line status at each gate.

| # | Phase | You do | Gate | Load / hand off |
|---|---|---|---|---|
| 0 | **Settle** | Read the repo's rules. Pin the game in one sentence: who plays, on what device, what a turn is, how it ends. | The sentence, agreed or marked as a guess | A reference to another game: `reference-originality` first |
| 1 | **Rules** | Build the rules core: pure, seeded, content as data. No screen yet. | Same seed and actions give the same state; the core imports no view, clock or random source | `architecture.md` |
| 2 | **Balance** | Build the simulator and bots. Set win-rate bands and hold them with tests. | Bands pass; every simulated game finishes | `balance.md` |
| 3 | **Plan** | Cut the screens and features into slices. | A spec whose slices each have a check | `slice-spec` |
| 4 | **Look** | Three distinct mockup looks at real game size; lock the one the user picks. | The user's pick, recorded with the options shown | `house-style-design` |
| 5 | **Screens** | Build the screens on the rules' events. Real buttons and labels. Set a first-load budget. | The game is playable by keyboard; the budget test passes | `architecture.md` |
| 6 | **Motion and sound** | Declare effects, timings and sounds as data; one director plays them. | Skip, fast-forward and reduced motion all work from the one plan; a double-fired event returns to rest | `motion-and-feel.md` |
| 7 | **Devices** | Play a turn by touch at phone and tablet sizes, both orientations you support. | No scroll, clipped card or unreachable control; a person has played it on a real phone, or the handback says nobody has | `agents-process.md` |
| 8 | **Review** | Ledger before the PR; PR in reviewable size; hand over. | Independent review reported; unsound calls fixed or answered; device run clean on the final commit | `decision-checker`, then `agents-process.md` |

The order is the point. If the user asks for a screen before phase 2 has passed, say once what that risks (a screen built on rules the simulator may overturn), recommend the simulator first, and follow their call.

## Hand-offs

| When | Skill | It returns |
|---|---|---|
| The user shares another game's screenshots, names one as the model, or pastes a spec that mirrors one | `reference-originality` | An original brief; build from it, never from the reference |
| A feature has more than one step, or touches rules, balance or data | `slice-spec` | `specs/<feature>/` with a check per slice |
| A new character, card, icon set or look; art called ugly or generic | `house-style-design` | Three directions, then one polished design |
| A change is built, before opening or updating a PR | `decision-checker` (as an independent reviewer, not the author) | `decisions.md`, least confident first |
| Every few weeks, before a big refactor, or when one file passes about 800 lines | `codebase-rubric` | A dated scorecard |

This skill adds nothing to what those skills do. It only says when.

## Write the rules down as you go

Each phase leaves invariants behind: what the core may import, which bands hold, what the director owns. Put each in the project's agent rules file as one line with its reason and the test that holds it. Put history (what was tried, what lost) in a decision record, not in the rules file. Load `agents-process.md` for the shape.

## Handback

End every run with:

```
Phase: <n, name> · gate <passed | failed: why | not run: why>
Verified: <what you saw or measured>
Ran without error: <what passed that nobody looked at>
Needs a human: <feel, sound, a real device, taste>
Next: <one step>
```

Say "not yet played by a person" when that's true.

## Files

| File | Load when |
|---|---|
| `architecture.md` | phases 1 and 5: the rules core, content as data, engine and library choice, the first-load budget |
| `balance.md` | phase 2, and any change to rules, content or dice |
| `motion-and-feel.md` | phase 6, and any new effect, animation or sound |
| `agents-process.md` | phases 7 and 8, or when more than one agent works on the game |
| `sources.md` | someone asks where a rule comes from, or before quoting a number from these files |
