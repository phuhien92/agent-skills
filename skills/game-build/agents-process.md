# Process with agents

Loaded by `game-build` in phases 4 (Look), 7 (Devices) and 8 (Review), and whenever more than one agent works on the game. Sources are in `sources.md`. Status cadence and the three-group report are the pack's own rules (`docs/long-agent-runs.md` in the skill pack); this file adds only what a game needs.

## The merge rule

A pull request merges only when both are true:

1. Its **independent review** has reported, and every call the review marks unsound is fixed or answered by the owner. Independent means a reviewer with fresh context, not the author: hand the branch to `decision-checker`.
2. The **device run is clean on the PR's final commit**, when the PR touches anything a player sees, and a **receipt** says so.

**The receipt binds the run to the code.** When the device suite finishes it writes a small file: the hash of the source tree a player's build is made from, each viewport's result, how many screenshots it took, and when. Name the file after the hash. Change one source file and the hash changes, so the old receipt no longer matches and the run reads as *not run*. A missing receipt reads the same way. A run with any failure writes the failures, never a pass. A check that compares the receipt with the tree can then run anywhere, including CI, without the browsers. Be plain about its limit: it stops a stale or forgotten run, not a forged file. Running the suite itself in CI is the stronger fix.

You never merge. You open the PR, say which of the two is done, and stop. The owner can waive either gate for one PR by saying so; the PR body then records the waiver in their words.

Why so strict: in the worked example, five pull requests merged before their review finished, and all five needed a follow-up fix PR. Review after merge costs one extra PR per merge.

## Mockups in the game's own art (phase 4)

A mockup is judged against the game it joins, so it starts from the game. (Why: flat diagrams drawn from scratch once passed this gate, and the owner called them ugly.)

- **Start from a screenshot of the real screen** at real size, reached the way a player or a self-test flag reaches it, and draw the new part onto it. A blank canvas invites a look the game doesn't have.
- **Draw with the project's own art code and tokens.** Call the real builders where they exist, and take colours, line weight, borders, shadows, type and texture from the design guide. The project's fonts and tokens win over any template's. Never stand in system fonts, generic shapes or stock icons.
- **A new game has no screens yet.** Its first looks are judged against its design guide, or the reference the user approved in phase 0. Once a look is picked, it is the style later looks are held to.
- **The blind check: a part that looks off-style fails.** Give each look to its own fresh agent, shown on its own and not told what was added; one checker for all three stops being blind by the second. Ask which part looks out of place and why. If it names a part for its style (line, colour, type, finish), not its content, that flag counts unless the control below waives it. In a new game the checker gets the design guide or approved reference and names anything off it. Never let the agent that drew it judge it.
- **Run a control, or the check fails good art.** Asked to name what looks off, a checker finds something on any screen, the real game included. So give the same prompt to one more fresh agent with the unedited real screenshot of that screen, never to a look's own checker (seeing both would give the new part away). Only a flag on what was added can fail a look. It is waived only when the control names the same concrete property (say, hairline outlines) on the same kind of existing element (say, background scenery); a loose overlap goes to the owner, never waived. Write each waived flag beside the control line it matched. Before failing a look on a flag the control missed, run one more control. In a new game, the control is the approved reference image given the guide-based prompt; with no reference image, say there is no control and let the owner judge the flags. Fixing a flag the control shares makes the new part stand out the other way.
- **Check quality too, or the gate passes weak art.** A style check asks whether new art fits, not whether it is good: flat, crude art can match the line weight and palette. For each new character, give its own fresh agent (never a style checker, never one that judged another pair) two pictures at the same size, unlabelled and in random order: the new character and the project's reference character of its kind. The design guide names one per kind; with none named, take the most detailed character of that kind and record the pick, which the owner can overrule. In a new game the reference is the approved reference image; with none, say so and let the owner judge. Ask which is more finished, on shape, face, pose and detail, or whether they are about the same. "About the same" passes. Any loss means the look isn't ready unless the owner rules its reason unfixable; the owner sees every loss, narrow ones included. A look that adds no character records quality as not applicable. (Why: knights that passed the style check were stick figures beside the game's legends, and the owner called them ugly.)
- **Placeholders are labelled.** Rough characters or copy are marked as such on the mockup, never passed off as the proposed art.

Then show the owner each look beside the real screenshot, with the blind check's answer, the control's, the waived flags, and the quality pair with its answer. Layout diagrams are fine for thinking, but they are not the three looks the gate asks for.

## Device checks (phase 7)

- **Script real play by touch** (a whole turn, in a turn-based game) at a small phone, a large phone, a small tablet and a large tablet, in each orientation the game supports. Fail on: the page scrolls where it shouldn't, a piece of the game is clipped, a control can't be reached or is under 44 px, text is under the minimum size, labels overlap.
- **Look at the screenshots.** A suite that passed is "ran without error" until someone has read its screenshots.
- **A run that didn't run is not a pass.** A port already in use, a browser the runner couldn't find, a suite that exited early: report it as *not run*, with the reason. Read the output, not the exit code.
- **A flaky device run is not clean.** Repeat it on a quiet machine, or fix the flaky check first. Don't wave it through because "it's unrelated".
- **A real phone and a real player are outside your reach.** Say so every time: "not yet played by a person on a real device". For a children's game, that person is a child of the target age.
- Aim to run the device suite in CI on a quiet machine. Until it does, it stays a local gate and the PR says who ran it and when.
- **The script plays like a player.** It sends only what a player can send (taps, keys, a reload) and never calls a debug hook or sets state to reach a screen. A state reached by a hook is a state no player may ever reach.
- **Headless traps.** Give the page focus and a visible state, or a hidden headless tab pauses the game's clock and the run times out for no real reason. Don't wait for the network to go idle: a game that polls or holds a socket never does. Wait for the thing on screen.
- **No capture is a fail.** A suite that could not take its screenshots has not shown anything.

## First-player playtest (phase 7)

Before a person plays, let something play that knows nothing. Start a fresh agent and give it the running build's address and no more: no source, no spec, no design, no earlier report. Ask it to:

1. Play one whole game at a player's speed, with taps and keys only.
2. Reload the page once in the middle of the game, and carry on.
3. Write down, screen by screen, what it thought the screen wanted it to do, and where it guessed.

Grade what it reports: **P0** it could not finish a game; **P1** it finished but lost progress or met a broken state; **P2** it was confused about a rule or a control; **P3** wording. Every finding is a lead until you reproduce it yourself; then it is a bug with a seed or a set of steps. A blind agent is a stand-in for a first-time reader, not for a person: it does not feel, tire or get bored, so it never replaces the player in the gate.

## Release pass (phase 8)

Five lines, read out before the hand-over:

1. A production build, from a clean checkout, loads and plays one game.
2. An old save from the last release loads in this build (see `architecture.md`, Saved data).
3. No debug hook, test flag or key is in the production bundle; a test holds it.
4. The first-load budget still holds on the built files.
5. The handback says what changed for players, in one sentence they would understand.

## Where each gate's evidence lives

So that a later session, or Next mode, can tell passed from never done:

| Gate | Evidence |
|---|---|
| 0 Settle | The sentence and the pitch in the spec file or the PR body; a rules plan as a spec file |
| 1 Rules, 2 Balance | The test or command name, in the handback; simulator numbers with their command |
| 3 Plan | The spec file |
| 4 Look | The options shown and the pick, in the spec or design record, each mockup beside the real screenshot it was drawn on (a new game: beside its design guide or approved reference), each blind check's answer, the control's, each waived flag beside the control line it matched, and the quality pair with its answer |
| 5 Screens | The budget test's name; keyboard play as a named test, or else a "Needs a human" line |
| 6 Motion and sound | A named test, or else a "Needs a human" line |
| 7 Devices | The receipt file for this code, and the first-player playtest report |
| 8 Review | The review's ledger, linked from the PR body; the handback closing the PR body |

A gate the owner let through with a known problem is written `passed with accepted risk: <the owner's words>`, never plain `passed`.

## The progress file

On a build longer than one session, keep one short file: the current phase, each gate passed with its evidence, open questions, and the next step. Update it at every gate. Re-read it first after a context compaction or in a new session; it is the build's memory, and the handback is written from it.

## Parallel work

- **At most about four agents at once.** More than that fills the disk, collides on shared numbering and burns the usage limit without finishing sooner.
- **Reserve what agents would otherwise race for:** decision-record numbers, migration numbers, a shared file under heavy edit. Hand out blocks, or one lock per task.
- **One worktree per agent, one shared dependency install** where the package manager allows it.
- **PRs of reviewable size.** A big feature ships as staged PRs, each leaving the main branch working (`slice-spec` sizes them).

## Evidence that agents can read

- After each feature, diff a seeded run against the last one. An unexpected difference in a game nobody meant to change is a finding.
- Keep test output short: failures first, a summary line, no walls of passing dots. A fast sample mode for the inner loop, the full run before the PR.
- Checks print what to fix, not only that something failed.

## The rules file

A game collects rules fast. Keep the agent rules file to **invariants and traps**:

```
N. **<The rule, as one sentence that can be broken.>** <What it means in this code, with file names.>
   <Why: what went wrong, or would, without it.> <The test that holds it.>
```

- "If code and this file disagree, raise it; don't quietly pick one." A rule changes in the file first, with its reason, then in code.
- History goes in decision records (context, decision, alternatives, consequences), not in the rules file. When the file passes a few hundred lines, move stories out and keep the rules.
- Design first: the decision record and the mockup come before the code.
- Delete guidance that newer tools no longer need. A reference kept "just in case" is read on every run.

## Games for children

If players under 13 are expected, decide these before the first screen, with the owner:

- Collect no personal data; keep progress on the device. Nothing to protect is the strongest protection.
- No free-text names or chat. Names come from a fixed list.
- No timers that pressure, no streaks, no "come back tomorrow", nothing locked behind a purchase.
- Analytics, if any, count events and never people.

This is a design habit, not legal advice. The owner checks what the law requires where the game ships.

## Record the human's direction

Keep the options shown, the pick and the edits (the three mockups, which one, what changed). It is the project's memory of why it looks this way, and it is the evidence of human authorship. Whether that matters legally is the owner's call.
