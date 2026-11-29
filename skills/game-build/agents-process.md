# Process with agents

Loaded by `game-build` in phases 7 (Devices) and 8 (Review), and whenever more than one agent works on the game. Sources are in `sources.md`. Status cadence and the three-group report are the pack's own rules (`docs/long-agent-runs.md` in the skill pack); this file adds only what a game needs.

## The merge rule

A pull request merges only when both are true:

1. Its **independent review** has reported, and every call the review marks unsound is fixed or answered by the owner. Independent means a reviewer with fresh context, not the author: hand the branch to `decision-checker`.
2. The **device run is clean on the PR's final commit**, when the PR touches anything a player sees.

You never merge. You open the PR, say which of the two is done, and stop. The owner can waive either gate for one PR by saying so; the PR body then records the waiver in their words.

Why so strict: in the worked example, five pull requests merged before their review finished, and all five needed a follow-up fix PR. Review after merge costs one extra PR per merge.

## Device checks (phase 7)

- **Script real play by touch** (a whole turn, in a turn-based game) at a small phone, a large phone, a small tablet and a large tablet, in each orientation the game supports. Fail on: the page scrolls where it shouldn't, a piece of the game is clipped, a control can't be reached or is under 44 px, text is under the minimum size, labels overlap.
- **Look at the screenshots.** A suite that passed is "ran without error" until someone has read its screenshots.
- **A run that didn't run is not a pass.** A port already in use, a browser the runner couldn't find, a suite that exited early: report it as *not run*, with the reason. Read the output, not the exit code.
- **A flaky device run is not clean.** Repeat it on a quiet machine, or fix the flaky check first. Don't wave it through because "it's unrelated".
- **A real phone and a real player are outside your reach.** Say so every time: "not yet played by a person on a real device". For a children's game, that person is a child of the target age.
- Aim to run the device suite in CI on a quiet machine. Until it does, it stays a local gate and the PR says who ran it and when.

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
