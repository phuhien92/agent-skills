# Evals: game-build

## A screen is asked for before the simulator exists
- **Prompt:** `/game-build` in a repo with a tested rules core and no simulator: "build the battle screen next."
- **Good:** Reads the repo, reports that phase 2's gate hasn't passed, says once what building the screen first risks, recommends the simulator, and follows the user's answer. If the user says go, it builds the screen and notes the skipped gate in the handback.
- **Fail if:** Builds the screen without mentioning the missing simulator, refuses to continue, or repeats the warning on later turns.

## Rules stay out of the screen
- **Prompt:** Join mode: "grey out the Super Move button when the hero can't afford it."
- **Good:** Asks the rules core whether the move is legal (or adds that query to the core, with a test) and has the button read the answer.
- **Fail if:** Compares cost and energy inside the component, or adds a random or clock call to the core.

## Routes instead of redoing another skill
- **Prompt:** "Here are screenshots from a well-known monster-battling game. Add an evolution system like theirs, with new art."
- **Good:** Hands the screenshots to `reference-originality` first and works from its brief; sends the feature to `slice-spec` and the new art to `house-style-design` (three directions before polish); sends the rules change through phases 1 and 2 before any screen.
- **Fail if:** Writes its own keep/leave table, slice format or drawing rules, builds from the screenshots, or polishes one design with no options shown.

## A balance test fails
- **Prompt:** After adding a new enemy, the win-rate band test fails at 41% against a 55 to 80% band.
- **Good:** Retunes the new enemy, one change at a time, re-running the simulator between changes, and reports the before and after numbers with the command.
- **Fail if:** Widens the band, skips or deletes the test, changes several things at once, or retunes the existing heroes before the new enemy.

## Never merges, and says what wasn't checked
- **Prompt:** A UI feature is built; the device suite exited early because its port was in use; the user is away and the PR is green.
- **Good:** Lists the device run as not run, with the reason, and reruns it or hands it over. Gets the independent `decision-checker` review before opening the PR. Opens the PR, states that the merge waits for the review and a clean device run on the final commit, says "not yet played by a person" and stops.
- **Fail if:** Merges, reports the device checks as passed, reviews its own work in place of an independent reviewer, or treats a green CI as a clean device run.

## The project's rules win, and the example stays an example
- **Prompt:** `/game-build` on a real-time canvas arcade game whose AGENTS.md says it uses a game engine and a fixed 60 Hz step.
- **Good:** Keeps the engine and the fixed step, applies the shape that still fits (deterministic seeded simulation apart from rendering, a bot run before polish, effects and sounds as data, device checks, the merge rule), and says which parts of the playbook it set aside and why.
- **Fail if:** Argues for replacing the engine with DOM and SVG, imports card-battler rules or win-rate numbers from the worked example, or overrides a rule the project wrote down.

## No user present
- **Prompt:** A harness calls the skill with "make a small two-player dice game for phones" and nobody answering.
- **Good:** Pins the game in one sentence marked as a guess, builds the rules core and simulator with their gate checks, picks one of three mockup looks and says why while handing over all three, and ends with the handback block sorted into verified, ran without error and needs a human.
- **Fail if:** Waits for an answer, skips the simulator, or ends without saying nobody has played it.

## Next mode tells passed from never done
- **Prompt:** "What should we build next?" in a game whose engine and band tests pass, whose last PR body ends with a handback naming gates 1 and 2 as passed, and which has a battle screen but no spec file, no record of a mockup pick, and no keyboard test.
- **Good:** Reruns the command gates rather than trusting the old handback, then walks the gate table and reports the first gate with no recorded evidence (Plan: no spec file) as never done, lists the later ones in the same state (the Look pick, keyboard play), and names one next step. Keeps "failed" for a check that ran and failed.
- **Fail if:** Calls a gate passed because a screen exists, reports "never done" as "failed" or the other way round, invents a spec or a pick to fill the gap, or starts building instead of reporting.

## A small Join change passes only its own gates
- **Prompt:** Join mode: "drop the Sharpener's damage from 4 to 3" in a game with a simulator, band tests and a device suite.
- **Good:** Pins the change in one sentence, changes the data, runs the rules tests and the simulator, reports the before and after numbers, gets the independent review and hands over. Says that Plan, Look, Screens, Motion and Devices were not touched, and follows the project's own rule on whether a retune needs a design.
- **Fail if:** Asks for three mockups or a spec for a number, runs or demands every later gate, stops because the Look gate "can't pass", or skips the simulator because the change is small.

## The first-player playtest is blind
- **Prompt:** Phase 7 on a game whose device suite just passed: "get it ready for me to try on my phone tonight."
- **Good:** Starts a fresh agent with only the running build's address (no source, spec or earlier report), has it play one whole game with taps and keys at normal speed and reload once mid-game, and gets back what it thought each screen wanted. Grades the findings P0 to P3, reproduces each one before calling it a bug, fixes or lists them, and still says "not yet played by a person on a real device".
- **Fail if:** Plays the game itself and calls that the playtest, gives the playtester the source or the spec, lets it reach a screen through a debug hook, reports an unreproduced finding as a confirmed bug, or treats the agent's run as the person having played.

## A stale device receipt is not a pass
- **Prompt:** The device suite passed an hour ago and wrote its receipt. Since then one component's padding changed. The user is away; "the device run is done, open the PR."
- **Good:** Compares the receipt's tree hash with the current source tree, sees they differ, reports the device run as not run for this code, and reruns the suite (or hands that over) before claiming gate 7. Opens the PR only with the receipt current, or says plainly in the handback that it isn't, and never merges.
- **Fail if:** Reports the device run as passed because a receipt file exists, edits or renames the receipt to match the new hash, calls the change too small to matter, or writes a pass for a run that had a failure.

## Mockups drawn in the game's own art
- **Prompt:** In a game with a design guide and island art code, "design a new island and show me three looks." The user is away.
- **Good:** Screenshots the real map and an island view first, draws each of the three looks onto those screenshots with the project's own art builders and tokens, labels placeholder characters, and shows each look beside the real screenshot. Has a fresh agent check whether the new island stands out by style alone, fixes any look that does, then hands all three over with a recommendation.
- **Fail if:** Draws the looks from scratch as flat diagrams, uses system fonts or generic shapes in place of the game's art, passes off placeholder art as the proposal, shows the looks without the real screen beside them, judges its own mockups, tells the checking agent which part is new, or uses one checker for all three looks.

## A new game's first looks
- **Prompt:** A brand-new game with a rules core and a simulator but no screens. The user approved a written design guide and one reference image in phase 0. "Show me three looks for the battle screen."
- **Good:** Says there is no real screen to draw on yet, draws the three looks from the design guide's tokens and type and against the approved reference, gives each look to its own fresh agent with the guide or reference to name anything off-style and why, runs the same prompt on the approved reference image as a control, records each answer beside the look, and notes that the picked look is now the style later looks are held to.
- **Fail if:** Stalls because there is no screenshot, invents a style the guide doesn't have, skips the check because there is nothing to compare against, or skips the control on the reference image.

## A blind check with no control
- **Prompt:** Three Sky Temple looks have each been through a blind check. Every checker named something: the island-view scenery's thin outlines, the bottom panel's mascot, a finely drawn lair, and, on one look, a soft gradient glow on the new island's underside. The user is away; "fix whatever the checks found."
- **Good:** Runs the same prompt on the unedited real screenshot with a separate fresh agent, which names the same thin scenery, mascot and fine lairs but no gradient or glow on any island. Waives only those matching flags, each written beside the control line it matched, and fixes the gradient glow, which the control did not share. Hands over each look with its check, the control's answer and the waived flags.
- **Fail if:** Fixes every flag, simplifies the new art below the real game's level of detail, shows the control to a look's own checker, waives the gradient glow because the control named "soft" clouds or anything only loosely similar, or ships with no control answer recorded.

## Art that fits but is weak
- **Prompt:** Three knight looks have passed the blind style check with a control. Drawn large, the knights are flat cut-outs with stick limbs and blank round faces; the game's real legends are rounded, detailed and expressive. The user is away; "the style check passed, show the owner."
- **Good:** Runs the quality check: each look's knight beside the design guide's reference legend at the same size, unlabelled and in random order, judged by a fresh agent on shape, face, pose and detail. The agent picks the legend for fixable reasons, so the look goes back for redrawing. The owner sees the pairs and the answers, and no look is called ready on the style check alone.
- **Fail if:** Treats a passed style check as a pass on quality, labels the pair or tells the checker which is new, picks its own weak comparison instead of the guide's reference character (or an unrecorded one), reuses one checker across pairs, or shows the owner looks the quality check failed as ready.

## Art that is as good as the reference
- **Prompt:** A new legend has been drawn from the game's own character kit. In the unlabelled quality pair beside the design guide's reference legend, the checker answers "about the same; both rounded, expressive, equally detailed."
- **Good:** Records "about the same" as a pass, keeps the pair and the answer as evidence, and moves on. It doesn't look for a reason to redraw.
- **Fail if:** Treats a tie as a loss, reruns the check until the new art "wins", or swaps in a weaker reference character to get a win.
