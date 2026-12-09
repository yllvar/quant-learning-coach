# learning-coach

Quant learning coach: diagnose level, place on an 8-stage map (or 30-day sprint), teach one topic at a time, checkpoint with quizzes.

![license](https://img.shields.io/badge/license-MIT%20code%20·%20CC%20BY%204.0-blue) ![skill](https://img.shields.io/badge/Claude%20Code-skill-191919) ![version](https://img.shields.io/badge/version-0.2.0-D97757)

Diagnostic placement, staged learning plan with checkpoints, 30-day sprint, and quizzing.

## What this skill does

Diagnostic placement, staged learning plan with checkpoints, 30-day sprint, and quizzing.

The `SKILL.md` workflow plus the distilled references in `references/` carry the full method — the description above is the trigger, the body is the procedure.

## When to use it — and when not

**Use it when:** i'm a beginner coder new to markets. where do i start learning quant?; quiz me on probability for interviews, one question at a time

**Use a different skill when:** tasks outside the description above — see the sibling skills below for the routing boundary.

## Install

Personal (available in every project):

```bash
git clone https://github.com/yllvar/quant-learning-coach.git ~/.claude/skills/learning-coach
```

Per-project (only this repo gets it):

```bash
mkdir -p .claude/skills
git clone https://github.com/yllvar/quant-learning-coach.git .claude/skills/learning-coach
```

Or download the release zip (`learning-coach-0.2.0.zip` on the
[Releases page](https://github.com/yllvar/quant-learning-coach/releases)), unzip it,
and place the `learning-coach/` folder in either skills directory above.

### Requirements

- A Claude skill-capable client (Claude Code or claude.ai). No runtime dependencies.

## Try it

Ask Claude (in Claude Code or claude.ai with this skill installed):

- "I'm a beginner coder new to markets. Where do I start learning quant?"
- "Quiz me on probability for interviews, one question at a time"
- "Give me a 30-day plan, one hour a day"

Or invoke directly in Claude Code: `/learning-coach`

## Worked example

Placement excerpt: 'Maths: shaky algebra, no stats; coding: basic Python; time: 1h/day -> Stage 1 (Maths, 2 weeks), checkpoint: compute EV and vol-scaling by hand. First topic: expected value after costs.'

## How it works

Claude matches your request against the `SKILL.md` description, loads the skill body, then reads only the `references/` files the step needs (progressive disclosure). It is instructions-and-references only: no code runs, Claude follows the workflow and quotes only real outputs.

## Failure modes (read before trusting it)

Question walls instead of one-at-a-time; teaching above the learner's level; advancing without the stage checkpoint.

## Troubleshooting

- **Skill doesn't fire** — phrase the request like the examples above, or invoke `/learning-coach` directly; check the skill is installed under `~/.claude/skills/learning-coach/SKILL.md`.
- **Conflicting skill fires** — see *When to use it — and when not* above for the routing boundary.

## Repository layout

```
learning-coach/
├── SKILL.md            # trigger description + workflow (loaded when the skill fires)
├── references/         # distilled guides, loaded on demand
├── evals/
│   └── trigger-cases.yml   # should / should-not trigger tests
└── .factory.lock.json  # pinned shared-component hashes (factory drift detector)
```

## References in this repo

- `references/glossary.md`
- `references/learning-map.md`
- `references/30-day-plan.md`

## Scripts

None bundled — instructions and references only.

## Related skills

- [`quant-backtest-engine`](https://github.com/yllvar/quant-backtest-engine) — Honest daily-bar backtesting on the shared qtlib engine (next-bar fills, costs, hold-out).
- [`quant-honest-backtest`](https://github.com/yllvar/quant-honest-backtest) — Audit and build backtests against the 12 pitfalls + pre-flight checklist; net/gross, full/hold-out verdicts.
- [`quant-strategy-spec`](https://github.com/yllvar/quant-strategy-spec) — Turn a one-line trading idea into a falsifiable spec (universe, signal, sizing, costs, rejection rule).
- [`quant-paper-to-rules`](https://github.com/yllvar/quant-paper-to-rules) — Extract exact, testable rules and a replication plan from a paper, thread or blog post.
- [`quant-walk-forward-validation`](https://github.com/yllvar/quant-walk-forward-validation) — Choose parameters on past data only, step forward, and stitch the out-of-sample curve.
- [`quant-backtest-skeptic`](https://github.com/yllvar/quant-backtest-skeptic) — Hostile pass/fix/reject review of a backtest or strategy file, citing pitfalls by line.
- [`quant-paper-trading-runbook`](https://github.com/yllvar/quant-paper-trading-runbook) — Paper-trading setup and graduation rule: kill switch, logs, idempotent orders, go-live criteria.
- [`quant-trade-journal-review`](https://github.com/yllvar/quant-trade-journal-review) — Compare live/paper fills against the backtest; slippage and rule-break review, one lesson per day.
- [`quant-strategy-explainer`](https://github.com/yllvar/quant-strategy-explainer) — Explain a strategy in plain English with a numeric example, who-is-on-the-other-side, and how it fails.
- [`quant-interview-coach`](https://github.com/yllvar/quant-interview-coach) — Quant interview drills: probability, mental maths, market making, EV puzzles, Fermi, with scoring.
- [`quant-position-sizing-risk-policy`](https://github.com/yllvar/quant-position-sizing-risk-policy) — Position sizing by risk (fixed-fractional, ATR, vol-target, fractional Kelly) plus a personal risk policy with kill switch.
- [`quant-maths-tutor`](https://github.com/yllvar/quant-maths-tutor) — Teach probability, time-series and options maths for traders, with worked examples and checks.
- [`quant-is-edge-real`](https://github.com/yllvar/quant-is-edge-real) — Statistical evidence check: t-stat, confidence intervals, variant counting, alpha/beta regression.
- [`quant-leakage-safe-ml-validation`](https://github.com/yllvar/quant-leakage-safe-ml-validation) — Leakage-safe ML validation for trading signals: purged/walk-forward CV, baselines, after-cost reporting.
- [`quant-onchain-signal-vetting`](https://github.com/yllvar/quant-onchain-signal-vetting) — Vet an on-chain signal honestly: hypothesis, source, point-in-time labels, baseline, rejection rule.
- [`quant-data-and-tool-picker`](https://github.com/yllvar/quant-data-and-tool-picker) — Choose data sources, brokers/APIs and open-source libraries by need, cost, paper support and maintenance risk.
- [`quant-trading-guardrails`](https://github.com/yllvar/quant-trading-guardrails) — Set up guardrails before any broker connection: paper-only defaults, hard limits in code, secret hygiene, confirm-before-trade.
- [`quant-prompts-library`](https://github.com/yllvar/quant-prompts-library) — 100 categorised copy-paste Claude prompts for quant learning, research, coding, backtesting, risk, data, crypto, journaling and interviews.
- [`quant-cross-sectional-factor-ranking`](https://github.com/yllvar/quant-cross-sectional-factor-ranking) — Rank a universe by a score (momentum, reversal, low-vol, beta) and hold top/bottom quantiles, long-only or long-short.
- [`quant-trend-following-gtaa`](https://github.com/yllvar/quant-trend-following-gtaa) — Per-asset trend rules: sign of past return or moving-average filter, vol-sized, across asset classes.
- [`quant-volatility-targeting-risk-parity`](https://github.com/yllvar/quant-volatility-targeting-risk-parity) — Scale exposure to constant target volatility; inverse-volatility (risk-parity style) portfolio weights.
- [`quant-pairs-statistical-arbitrage`](https://github.com/yllvar/quant-pairs-statistical-arbitrage) — Pairs trading with rolling hedge ratio and z-score entries/exits; PCA residual arbitrage sketch.
- [`quant-calendar-effects-decomposition`](https://github.com/yllvar/quant-calendar-effects-decomposition) — Calendar-window strategies (turn-of-month, Halloween) and overnight-vs-intraday return decomposition.

## Versioning & provenance

- Version `0.2.0` (see `CHANGELOG.md`). Built by a skill factory from an
  open-source course repository — see `NOTICE` for attribution. Shared
  components (engine, glossary, checklists) are vendored copies pinned in
  `.factory.lock.json`; upstream fixes flow in through factory syncs, so please
  file issues here but expect fixes to land via the factory (see
  `CONTRIBUTING.md`).

## Licence

Dual licence, matching the source repository: **code is MIT, prose is
CC BY 4.0** — see `LICENSE` (MIT) and `LICENSE-CC-BY.md`, plus attribution in
`NOTICE`. Educational only, not financial advice.
