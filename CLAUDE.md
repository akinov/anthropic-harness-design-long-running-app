# Development Harness

This project contains a Planner → Generator → Evaluator development harness powered by Claude Code.

## Usage

```
/dev "describe what you want to build or change"
```

Examples:
- `/dev "Todoアプリを作って"`
- `/dev "検索機能を追加"`
- `/dev "ダッシュボードのレイアウトを改善"`

## How It Works

The `/dev` skill orchestrates three specialized agents:

1. **@dev-planner** — Investigates the codebase, writes a product spec, breaks work into sprints
2. **@dev-generator** — Implements code based on sprint contracts
3. **@dev-evaluator** — Tests the running app via Playwright, scores it on a 4-axis rubric

Each sprint goes through a generate → evaluate cycle. Passing score is 14/20. Failed sprints are
retried up to 3 times with bug reports from the evaluator guiding fixes.

## `.dev/` Directory

This directory is auto-generated and managed by the harness. Do not manually edit these files:

- `project.json` — Session state for resumption
- `specs/` — Product specifications from the planner
- `contracts/` — Sprint contracts defining "done"
- `reports/` — Evaluation reports with scores
- `bugs/` — Bug reports from failed evaluations

## Portable

To use this harness in another project, copy the `.claude/` directory (agents + skills) and this CLAUDE.md.
