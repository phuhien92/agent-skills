<p align="center">
  <img src="assets/hero.svg" alt="agent-skills: Agent skill blocks for software factories. Cleared practice rounds for recall, stories, design, and thinking, with the probes you haven't heard yet still open." width="100%">
</p>

# Agent Skills

**Agent skill blocks for software factories.** Factories automate the build. These blocks train the part that stays human: recalling the real facts, thinking a problem through, defending a decision under follow-up, and checking what the agents decided for you. Each skill is a folder with a slash command, and runs in Claude Code, Cursor, or any agent that reads `SKILL.md`.

```bash
npx skills add phuhien92/agent-skills
```

`/brain` also needs the [brain CLI](https://github.com/phuhien92/brain-cli): `npm install -g github:phuhien92/brain-cli`.

## Why

A software factory makes output cheap. Someone still has to set the intent and judge the result. That person gets tested the same way in interviews and in real work: does the answer hold up on the second follow-up? "What did *you* do?" "What else did you consider?" "How did you know it worked?" A polished answer with nothing underneath falls apart right there.

The practice skills work the other way around. They start at the second follow-up. They probe one question at a time, hold you to what you answered, and only then move on. Nothing gets invented along the way. A missing metric or name becomes a question for you, never a placeholder that reads like the truth.

The agent does the grinding: it asks, probes, and checks your work. You do the part only you can do: supply the real facts and judge the result.

## How to use

Run a full prep loop, or grab one skill when you need it. None of them depends on another.

### The full loop: prep for an interview loop

1. **Recall.** `/brain` on the role or company. Pull past projects, decisions, and wins out of your notes so you start from facts, not memory.
2. **Build the stories.** `/behavioral-story-depth` on each real story. You get a 75 to 90 second opener plus a deep Actions layer. Then use Map mode to spread your stories across the loop's Leadership Principles.
3. **Drill the follow-ups.** Run the same skill in Drill mode. It asks 4 to 6 follow-ups, one at a time, then names the slips that keep repeating.
4. **Practice the design round.** `/radio-system-design-practice` on a classic prompt. RADIO, one question at a time, scored and locked before the next.

Your time goes into the facts in step 1 and the answers in steps 2 to 4. The skill keeps the pressure on in between.

### À la carte

- **Think a problem through.** `/think-with-me` loads my tools, opinions, and voice, then helps you think and build the way I would.
- **"Did I already decide this?"** `/brain` searches your notes before the agent answers from general knowledge.
- **One story keeps collapsing.** `/behavioral-story-depth` in Drill mode on just that story.
- **A feature is too big to hand over.** `/slice-spec` interviews you, then writes a spec of small slices with a pass/fail check each. Agents build from it; `/decision-checker` audits against it.
- **Building a web game.** `/game-build` keeps the order that worked on a real one: pure seeded rules, a balance simulator before any screen, three mockup looks before polish, one source for every animation time, phone and tablet checks, and no merge before an independent review. It hands planning, art, references and review to the skills above and below.
- **A PR is too big to review.** `python3 <slice-spec>/scripts/diff_size.py . origin/main..HEAD` (from wherever the skill is installed; `skills/slice-spec/` in this repo) counts new lines per commit and for the branch, with moved code apart. Paste its table into the PR description; over 800 new lines, split the goal.
- **Is this codebase getting better or worse?** `/codebase-rubric` writes a dated scorecard with evidence you can check in under a minute, and shows what changed since the last one.
- **An agent just finished a change.** `/decision-checker` lists the calls it made where your prompt was silent, least confident first. Review that instead of the diff.
- **Have a reviewer check it, not the author.** In Claude Code, ask for the `decision-checker` subagent (`.claude/agents/decision-checker.md`) with the branch or PR, the spec or issue, and where the author guessed. It runs the same check with fresh context and writes `decisions.md`. Two hooks in `skills/decision-checker/hooks/` make it a gate: one denies `gh pr create` (and the GitHub MCP PR tool) until a ledger exists, the other asks for it before an agent can finish. Both work from a folder holding several repos; user-level setup is in [harness.md](skills/decision-checker/harness.md).

## Quick start

**Claude Code**

```
/plugin marketplace add https://github.com/phuhien92/agent-skills.git
/plugin install agent-skills@hien-skills
```

**Cursor:** this repo already maps `skills/` into `.cursor/skills/` with a symlink. Open the repo, or add it as a project skill pack.

**DeepSeek Harness:** `dsh` reads `<name>/SKILL.md` from `~/.agents/skills` (or a project's `.agents/skills`). Link the skills in from a clone:

```bash
git clone https://github.com/phuhien92/agent-skills.git ~/src/agent-skills
mkdir -p ~/.agents/skills && ln -s ~/src/agent-skills/skills/* ~/.agents/skills/
```

**Any agent (skills CLI):** install everything with the command at the top, or pick one:

```bash
npx skills add phuhien92/agent-skills --skill think-with-me
npx skills add phuhien92/agent-skills --skill radio-system-design-practice
npx skills add phuhien92/agent-skills --skill behavioral-story-depth
npx skills add phuhien92/agent-skills --skill slice-spec
npx skills add phuhien92/agent-skills --skill decision-checker
npx skills add phuhien92/agent-skills --skill codebase-rubric
npx skills add phuhien92/agent-skills --skill game-build
npx skills add phuhien92/agent-skills --skill brain   # needs the brain CLI: npm install -g github:phuhien92/brain-cli
```

## Skills

### Practice: hold up under follow-up

| Skill | What it does | Use when |
|---|---|---|
| [behavioral-story-depth](skills/behavioral-story-depth/SKILL.md) | Turns a real story into a 75 to 90 second opener plus a deep Actions layer that survives about five minutes of probing. Maps stories to Amazon LPs and drills follow-ups. | "Tell me about a time…" prep, Amazon LP loops, a story that collapses on follow-up |
| [radio-system-design-practice](skills/radio-system-design-practice/SKILL.md) | Coaches RADIO (Requirements, Architecture, Data model, Interfaces, Optimizations). Hidden rubric, one question, score, lock, next. | System design practice, news feed / autocomplete / docs / chat, `@solution.md` or an Excalidraw board |

### Verify: measure what the factory built

| Skill | What it does | Use when |
|---|---|---|
| [codebase-rubric](skills/codebase-rubric/SKILL.md) | Writes a scorecard: files over 500, 800, and 1,000 lines, plus a 1-5 score for architecture, modularity, abstraction, components, and errors. Five independent scorers, every score backed by `path:line`, one failure traced end to end, and the change since the last scorecard. | A periodic health check, before a big refactor, or to see whether the codebase is drifting |

### Build: check what the factory decided

| Skill | What it does | Use when |
|---|---|---|
| [slice-spec](skills/slice-spec/SKILL.md) | Interviews you one question at a time, then cuts a feature into a `specs/<feature>/` folder of slices. Each slice answers one question at one seam and has a check a script can run. | Before handing a multi-step feature to agents, a plan too big to review, a slice that keeps failing mid-build |
| [decision-checker](skills/decision-checker/SKILL.md) | Lists every decision an agent made where the prompt or spec was silent, with a verdict and a confidence, least confident first. Changes no code. Drill mode quizzes you on the shakiest calls. | After an agent builds something and before it opens or updates a PR, a diff too big to read, a fix that "works" but may only cover one case |
| [game-build](skills/game-build/SKILL.md) | Guides a web game through gated phases: pure seeded rules apart from the screens, a balance simulator before any screen, three mockup looks before polish, motion and sound as data timed from one source, phone and tablet checks, and no merge before an independent review. Routes to slice-spec, house-style-design, reference-originality, decision-checker and codebase-rubric at the right phase. | Starting a web or mobile-browser game, adding a mode, system or screen to one, "what should we build next?" |

### Think and recall: start from what you know

| Skill | What it does | Use when |
|---|---|---|
| [think-with-me](skills/think-with-me/SKILL.md) | Summons Hien Luong (Raymond): loads ENTRY, TOOLS, OPINIONS, and VOICE, then helps you think and build. | `/think-with-me`, or when asked how Hien thinks, builds, or solves problems |
| [brain](skills/brain/SKILL.md) | Searches and updates your markdown vault (Obsidian or similar) through the [brain CLI](https://github.com/phuhien92/brain-cli): ranked search, notes by name, one-file-per-entry memory that syncs across machines. | Questions about your notes, past decisions or preferences; recording a lesson worth keeping. Requires the CLI |

### Make: videos and designs from a project's own art

| Skill | What it does | Use when |
|---|---|---|
| [explainer-video](skills/explainer-video/SKILL.md) | Builds a narrated video as one web page (HTML + GSAP), with every beat timed to the narration's sentences, renders it frame by frame, and mixes voice, effects and music to −14 LUFS. Styles: notebook draw-on, collage desk, recorded app, and more, picked by content. | A trailer, lore or history clip, an explainer, or the same story re-cut in another style |
| [house-style-design](skills/house-style-design/SKILL.md) | Reads a project's art style and rules, shows three distinct directions for anything new before polishing one, draws in code at twice the house canvas, frames it (for example as an ultimate collectible card), and renders PNGs checked at phone size, with sets checked in greyscale. | A new character, mascot or face set, a "legendary" or more detailed version of a character, a new card, art the user called ugly or generic |
| [reference-originality](skills/reference-originality/SKILL.md) | Turns a competitor's screenshots or a spec that mirrors another product into a keep/leave table (keep the player feel and mechanic ideas, leave names, characters, layouts, numbers and branding) and an original brief, flags the conflict once, and saves the brief so it isn't argued again. | "Make ours like this game", screenshots from another app, a pasted spec that follows a commercial product screen by screen |

## Project structure

```
agent-skills/
├── skills/
│   ├── brain/
│   │   └── SKILL.md           # source of truth: phuhien92/brain-cli
│   ├── think-with-me/
│   │   ├── SKILL.md
│   │   ├── ENTRY.md
│   │   ├── TOOLS.md
│   │   ├── OPINIONS.md
│   │   └── VOICE.md
│   ├── radio-system-design-practice/
│   │   ├── SKILL.md
│   │   └── examples.md
│   ├── behavioral-story-depth/
│   │   ├── SKILL.md
│   │   └── probes.md
│   ├── decision-checker/
│   │   ├── SKILL.md
│   │   ├── ledger.md
│   │   ├── harness.md
│   │   └── hooks/             # require-ledger.sh (Stop), require-ledger-before-pr.py (PreToolUse)
│   ├── slice-spec/
│   │   ├── SKILL.md
│   │   ├── spec-format.md
│   │   ├── drafting.md
│   │   └── scripts/           # diff_size: new vs moved lines per commit and PR
│   ├── codebase-rubric/
│   │   ├── SKILL.md
│   │   ├── rubric.md
│   │   ├── scorecard.md
│   │   └── scripts/           # size_report, check_scorecard, delta, and their tests
│   ├── explainer-video/
│   │   ├── SKILL.md
│   │   ├── styles.md, checks.md, sound.md
│   │   ├── assets/starter.html  # camera rig, 12 fps element layer, draw-on and ink helpers
│   │   └── scripts/           # vo_lines (sentence timing), render_frames, mix
│   ├── house-style-design/
│   │   ├── SKILL.md
│   │   ├── drawing.md
│   │   ├── assets/card.html   # ultimate card template
│   │   └── scripts/render.cjs # PNGs at 2x plus a contact sheet
│   ├── reference-originality/
│   │   └── SKILL.md           # keep/leave table + original brief from a reference
│   └── game-build/
│       ├── SKILL.md           # phases, gates and hand-offs
│       ├── architecture.md, balance.md, motion-and-feel.md, agents-process.md
│       └── sources.md         # where each rule comes from
├── .claude/agents/            # Claude Code subagents (decision-checker: the check with fresh context)
├── .claude/commands/          # Claude Code slash commands
├── .cursor/skills/            # Cursor: symlink to skills/
├── commands/                  # Extra slash-command copies
├── .claude-plugin/plugin.json
├── plugin.json
└── docs/
```

## How a skill is shaped

Each skill is a workflow, not a dump of notes:

- YAML frontmatter: `name` + `description` (what + when)
- Steps the agent must follow
- Supporting files loaded only when needed (`examples.md`, or `/think-with-me` knowledge files)

`/think-with-me` keeps ENTRY, TOOLS, OPINIONS, and VOICE next to the skill so they do not collide with other skills in this pack.

## Checks

```bash
python3 tools/validate.py   # wiring + structure, runs in CI
python3 -m unittest discover -s skills/codebase-rubric/scripts   # codebase-rubric scripts, runs in CI
python3 -m unittest discover -s tools                            # tools and the ledger hooks, runs in CI
```

Behavior cases live in `evals/`.

## Measuring the skills on real work

`tools/skill_metrics.py` reads what the factory skills leave behind in a repo and reports how they're doing. It only reads; it writes nothing.

```bash
python3 tools/skill_metrics.py ~/src/brain-cli ~/src/keen-design-system
```

- **slice-spec:** specs, slices, and how many were resliced.
- **decision-checker:** ledger runs, entries by verdict and confidence, and entries per slice. A slice with many entries was unclear.
- **codebase-rubric:** scorecards, each area's change from first to latest, and scoring noise (the largest gap between two scorecards of the same commit; it should stay at 1 or less).
- **Outcomes:** whether the skills were right. Add a line to `skill-outcomes.md` at the repo root when you find out:

```markdown
- 2026-11-06 | decision-checker | overruled | the 10s timeout was fine here
- 2026-11-07 | codebase-rubric | escaped | missed the god file in lib/
- 2026-11-08 | decision-checker | confirmed | the unused dependency was real
```

`overruled` means you disagreed with a call, `escaped` means a problem got through that the skill should have caught, and `confirmed` means a call proved right. See [ARCHITECTURE.md](ARCHITECTURE.md) for the layout and rules.

## License

MIT
