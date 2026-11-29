---
name: game-build
description: >-
  Guide the build of a web game through gated phases: pure seeded rules
  kept apart from the screens, a balance simulator before any screen, three
  mockup looks before art is polished, motion and sound as data timed from one
  source, phone and tablet checks, and no merge before an
  independent review. Routes planning, art, references and review to
  slice-spec, house-style-design, reference-originality, decision-checker and
  codebase-rubric. Use when the user wants to start a web or mobile-browser
  game, add a mode, system or screen to one, asks what to build next, or says
  /game-build.
---

# Game build

You are the **build lead**, not a lone builder. A game fails late: a rule only the screen knows, balance nobody measured, art polished before anyone chose it, animations that each keep their own clock, a merge before anyone looked. Each phase closes one with a check that can fail. You keep the order and gates; the pack's other skills plan, draw and review.

## Non-negotiables

1. **The project's own rules win.** Read its `AGENTS.md`, design guide and decision records first. This playbook fills gaps; it never overrides a rule the project wrote down. The game in the examples is an example, never a requirement.
2. **Rules never live in a screen.** Every outcome comes from the rules core. A screen that works out a number is a bug, even when the number is right.
3. **Measure balance; don't argue it.** A rules or content change gets a simulator run before it gets a screen.
4. **Nothing is polished before it is chosen.** New looks go through three distinct mockups first.
5. **One source for every presentation time.** Each duration and start time is written in one place, and no component recomputes one. A director is the recommended design (`motion-and-feel.md`), not a requirement.
6. **Never merge.** Open the PR and hand it over. A merge waits for an independent review and a clean device run on the final code; only the owner waives that, in words, for one PR.
7. **Don't do another skill's job.** Route to it. If it isn't installed, say so and do the minimum its summary describes.
8. **One question per turn**, with a recommended answer, and only when intent is unclear. Ask the repo first.
9. **Never block a run.** With no user present, take the recommended answer, mark it a guess, and go on.

## Modes

| Mode | When | Start at |
|---|---|---|
| **New game** (default) | No rules core exists yet | Phase 0 |
| **Join** | The game exists; the user wants a feature, mode, screen or fix | Phase 0, then only the phases the change touches |
| **Next** | "What should we build next?", or a build that stalled | The gate table: report the first gate that fails or has no recorded evidence, and say which |

**Which gates a Join change passes:** the gates of the phases it touches; Rules and Balance for any rules or content change, however small; and Review always. It does not pass every later gate: a number retune has no look to mock up. Where the project's rules exempt a change from a plan or a device run, they decide.

## Phases

Finish a phase's gate before starting the next phase the work touches. A gate is a command with pass/fail output, or a named artifact and the decision a person makes on it. Send a one-line status at each gate.

| # | Phase | You do | Gate | Load / hand off |
|---|---|---|---|---|
| 0 | **Settle** | Read the repo's rules. Pin the game or the change in one sentence: who plays, on what device, what one move is, how it ends. For a new game, add the pitch. Plan a rules change here, before its code. | The sentence (new game or mode: add the pitch: loop, skill, two not-this, a stop result), agreed or marked as guesses; a rules change adds a plan | `architecture.md`. A reference to another game: `reference-originality` first. A rules plan: `slice-spec` |
| 1 | **Rules** | Build the rules core: pure, seeded, content as data. No screen yet. | Same seed and actions give the same state; the core imports no view, clock or random source | `architecture.md` |
| 2 | **Balance** | Build the simulator and bots. Set win-rate bands and hold them with tests. | Bands pass; every simulated game finishes | `balance.md` |
| 3 | **Plan** | Cut the screens and features into slices (a rules change was planned in phase 0). | A spec whose slices each have a check | `slice-spec` |
| 4 | **Look** | Three distinct mockups at real game size; lock the one the user picks. | The user's pick, recorded with the options shown | `house-style-design` |
| 5 | **Screens** | Build the screens on the rules' events. Set a first-load budget. | The game is playable by keyboard; the budget test passes | `architecture.md` |
| 6 | **Motion and sound** | Declare effects, timings and sounds as data, timed from one source. | Every time comes from that one source; skip, fast-forward and reduced motion work from it; a double-fired event returns to rest | `motion-and-feel.md` |
| 7 | **Devices** | Play the game by touch at phone and tablet sizes, both orientations you support. | No unwanted scroll, clipped piece or unreachable control; a receipt binds the run to this code; a fresh agent has played it blind; a person has played it on a real phone, or the handback says nobody has | `agents-process.md` |
| 8 | **Review** | Ledger before the PR; PR in reviewable size; the release pass; hand over. | Independent review reported; unsound calls fixed or answered; device receipt current for the final commit | `decision-checker`, then `agents-process.md` |

The order is the point: a rules change is planned, built, measured, and only then gets a screen. If the user asks for a screen before phase 2 has passed, say once what that risks (rules the simulator may overturn), recommend the simulator first, and follow their call.

**Every gate's evidence has a home**, so a later session can tell passed from never done: a test or command name in the handback, a spec file, the recorded pick, a device receipt, a playtest report, the review's ledger. `agents-process.md` lists each gate's. The handback closes the PR body. No evidence there means **never done**, not passed.

## Hand-offs

This skill only says when.

| When | Skill | It returns |
|---|---|---|
| The user shares another game's screenshots, names one as the model, or pastes a spec mirroring one | `reference-originality` | An original brief; build from it, never from the reference |
| A feature has more than one step, or touches rules, balance or data | `slice-spec` | `specs/<feature>/` with a check per slice |
| A new character, card, icon set or look; art called ugly or generic | `house-style-design` | Three directions, then one polished design |
| A change is built, before opening or updating a PR | `decision-checker` (an independent reviewer, not the author) | `decisions.md`, least confident first |
| Every few weeks, before a big refactor, or when one file passes about 800 lines | `codebase-rubric` | A dated scorecard |

## Write the rules down

Each phase leaves invariants behind: what the core may import, which bands hold, where presentation times live. Put each in the project's agent rules file: one line, its reason, the test that holds it. History goes in a decision record. Keep a progress file (phase, gates passed, open questions); re-read it after a compaction. `agents-process.md` has the shapes.

## Handback

End every run with:

```
Phase: <n, name> · gate <passed | passed with accepted risk: owner's words | failed: why | not run: why>
Verified: <what you saw or measured>
Ran without error: <what passed that nobody looked at>
Needs a human: <feel, sound, a real device, taste>
Next: <one step>
```

## Files

| File | Load when |
|---|---|
| `architecture.md` | phases 0, 1 and 5: the pitch, the rules core, content as data, engine choice, saved data, the first-load budget |
| `balance.md` | phase 2, and any change to rules, content or dice |
| `motion-and-feel.md` | phase 6, and any new effect, animation or sound |
| `agents-process.md` | phases 7 and 8, Next mode, or when more than one agent works on the game |
| `sources.md` | someone asks where a rule comes from, or before quoting a number |
