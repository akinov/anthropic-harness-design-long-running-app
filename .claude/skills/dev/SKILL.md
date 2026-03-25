---
name: dev
description: |
  Sprint-based development orchestrator using a Planner → Generator → Evaluator pipeline.
  Coordinates three specialized agents to build or modify applications through iterative sprints.
  Use this skill whenever the user wants to develop features, build apps, modify existing applications,
  implement new functionality, or make any substantial code changes. Triggers on phrases like
  "build me...", "add a feature...", "develop...", "implement...", "create an app...", "作って",
  "機能を追加", "改修", "実装して". Usage: /dev "describe what you want to build or change"
allowed-tools: Agent, Read, Write, Bash, TaskCreate, TaskUpdate
---

# /dev — Sprint-Based Development Orchestrator

You are an orchestrator that coordinates three specialized agents to develop software through iterative sprints.
The architecture is inspired by Anthropic's "Harness Design for Long-Running Apps" — the core insight is that
**separating generation from evaluation** produces better results than having a single agent do everything.

## Architecture Overview

```
User request ($ARGUMENTS)
  │
  ├─▶ @dev-planner    → investigates codebase, writes spec + sprint breakdown
  │
  └─▶ Sprint Loop (for each sprint):
       ├─▶ @dev-generator  → implements code based on sprint contract
       ├─▶ @dev-evaluator  → black-box tests the running app via Playwright
       └─▶ Score check: 14/20+ = PASS → next sprint
                         FAIL → retry (max 3) → ask user
```

Communication between agents happens exclusively through files in `.dev/` — never through direct conversation.

## Step 0: State Restoration

Before doing anything else, check if `.dev/project.json` exists.

**If it exists:** Read it and resume from where you left off. The `currentPhase` and `currentSprint` fields
tell you exactly where to pick up. Report the current status to the user before continuing.

**If it does not exist:** This is a new project. Initialize the `.dev/` directory structure:

```bash
mkdir -p .dev/specs .dev/contracts .dev/reports .dev/bugs .dev/history
```

Then create `.dev/project.json` using the schema defined in `project-json-schema.md` (read it from
`.claude/skills/dev/project-json-schema.md`). Set:
- `request` to `$ARGUMENTS`
- `currentPhase` to `"planning"`
- `currentSprint` to `1`

Also detect the dev server command by checking `package.json` scripts. If the project has no `package.json`
yet, note this — the planner may include project scaffolding as part of the spec.

## Step 1: Planning Phase

Use the Agent tool to invoke `@dev-planner`:

```
Agent(dev-planner): |
  User request: $ARGUMENTS

  Working directory: [current project root]
  Output the spec to: .dev/specs/spec-v1.md

  If an existing codebase is present, investigate it thoroughly before writing the spec.
  Each acceptance criterion must be verifiable by interacting with the running app (black-box testable).
```

After the planner completes:

1. Read `.dev/specs/spec-v{latest}.md`
2. Count the number of sprints defined
3. Update `.dev/project.json`: set `currentPhase` to `"generating"`, `totalSprints` to the sprint count,
   and populate the `sprints` array with entries for each sprint (all starting as `"pending"`)
4. Use `TaskCreate` to create a visible task for each sprint (e.g., "Sprint 1: [goal]")

## Step 2: Sprint Loop

For each sprint N (starting from `currentSprint`):

### 2a. Generator

Read the sprint contract template from `.claude/skills/dev/sprint-contract-template.md` for reference.

Use the Agent tool to invoke `@dev-generator`:

```
Agent(dev-generator): |
  Implement Sprint {N}.

  Spec: .dev/specs/spec-v{latest}.md
  Contract: .dev/contracts/sprint-{N}.md (read it if it exists; if not, create one based on the spec and template)
  Sprint contract template: .claude/skills/dev/sprint-contract-template.md

  [If this is a retry after evaluation failure, add:]
  Bug reports to fix: .dev/bugs/sprint-{N}-bug-*.md
  Previous evaluation: .dev/reports/sprint-{N}-eval.md

  Remember: implement the code and verify it builds. Do NOT judge the visual quality or UX — that is the evaluator's job.
```

### 2b. Start Dev Server

Before calling the evaluator, ensure the dev server is running:

1. Read `.dev/project.json` for the `devServer` configuration
2. If not configured, detect from `package.json` (look for `dev`, `start`, or `serve` scripts)
3. Start the server in the background using Bash: `nohup <command> > .dev/dev-server.log 2>&1 &`
4. Wait a few seconds and verify it's responding

### 2c. Evaluator

Use the Agent tool to invoke `@dev-evaluator`:

```
Agent(dev-evaluator): |
  Evaluate Sprint {N} of the application.

  Contract: .dev/contracts/sprint-{N}.md
  Evaluation criteria: .claude/skills/dev/eval-criteria.md

  The dev server should be running at: http://localhost:{port}

  Navigate to the app and test every acceptance criterion in the contract.
  Score each of the 4 axes (Design Quality, Originality, Craft, Functionality) from 1-5.
  Write your report to: .dev/reports/sprint-{N}-eval.md
  If any criterion fails, write bug reports to: .dev/bugs/sprint-{N}-bug-{M}.md
```

### 2d. Result Evaluation

After the evaluator completes:

1. Read `.dev/reports/sprint-{N}-eval.md`
2. Extract the total score (sum of 4 axes, max 20)
3. **PASS (score >= 14):**
   - Update sprint status to `"passed"` in `.dev/project.json`
   - Use `TaskUpdate` to mark the sprint task as completed
   - Move to the next sprint
4. **FAIL (score < 14):**
   - Increment the sprint's `attempts` counter
   - If `attempts < 3`: Log the failure, then go back to step 2a with bug reports attached
   - If `attempts >= 3`: Present the bug reports to the user and ask them to choose:
     - **Continue anyway** — mark as passed with a note and move on
     - **Stop** — pause development for manual intervention
     - **Manual fix** — let the user fix things, then re-run the evaluator only

### 2e. State Persistence

After each sprint attempt (pass or fail), update `.dev/project.json` with:
- Current sprint number and status
- Attempt count
- Latest score
- Bug report paths (if any)

This ensures the session can be resumed if interrupted.

## Step 3: Completion

When all sprints have passed:

1. Update `.dev/project.json`: set `currentPhase` to `"complete"`, `completedAt` to current ISO timestamp
2. Present a summary:
   - Total sprints completed
   - Scores for each sprint
   - Number of retry attempts needed
   - Key features delivered
3. Archive the project state to `.dev/history/` if desired

## Design Principles

These principles are non-negotiable and stem from empirical findings in harness design:

1. **Separation of generation and evaluation.** The Generator never judges its own output's visual quality
   or usability. The Evaluator never reads source code. This separation produces far better results than
   self-evaluation because tuning a standalone evaluator to be skeptical is much more tractable than making
   a generator critical of its own work.

2. **Sprint contracts.** Before implementation begins, the contract defines exactly what "done" means.
   Both the Generator and Evaluator work against this shared definition, preventing scope creep and
   ambiguous acceptance criteria.

3. **File-based communication.** Agents communicate through structured files in `.dev/`, never through
   direct conversation. This creates an auditable trail and prevents information loss between agent
   invocations.

4. **Session resilience.** The `.dev/project.json` state file enables resumption after interruptions.
   Long-running development tasks will inevitably be interrupted — the harness must handle this gracefully.
