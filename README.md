# learning-coach — Claude skill

Diagnostic placement, staged learning plan with checkpoints, 30-day sprint, and quizzing.

A Claude Agent Skill: `SKILL.md` instructions plus bundled references
(and, for code skills, runnable Python). Built by the skill factory from the
cleaned course repo; see `NOTICE` for source attribution and licences.

## Install

```bash
git clone https://github.com/<github-owner>/quant-learning-coach.git ~/.claude/skills/learning-coach
```

Or copy this directory into a project's `.claude/skills/learning-coach/`.

## Use

Ask Claude for the task in `SKILL.md`'s description (e.g. "Diagnostic placement, staged learning plan with checkpoints, 30-day sprint, and quizzing."), or
invoke it directly as `/learning-coach` in Claude Code.

## Layout

- `SKILL.md` — trigger description + workflow (read when the skill fires)
- `references/` — detailed material, loaded on demand
- `scripts/` — runnable code (code skills only); `--synthetic` runs offline
- `assets/` — templates (when present)
- `evals/` — trigger and task test cases

## Licence

Code: MIT. Prose: CC BY 4.0. See `LICENSE.md` and `NOTICE`.
Educational only, not financial advice.
