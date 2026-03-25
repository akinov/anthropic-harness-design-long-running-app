# project.json Schema

The `.dev/project.json` file tracks the state of the development session, enabling resumption after
interruptions. The orchestrator reads this file at startup to determine where to resume.

## Schema

```json
{
  "version": 1,
  "request": "The original user request text",
  "specVersion": 1,
  "devServer": {
    "command": "npm run dev",
    "port": 3000,
    "readyPattern": "Local:.*http://localhost"
  },
  "currentPhase": "planning",
  "currentSprint": 1,
  "totalSprints": 0,
  "sprints": [],
  "completedAt": null,
  "createdAt": "2025-01-01T00:00:00.000Z",
  "updatedAt": "2025-01-01T00:00:00.000Z"
}
```

## Field Descriptions

| Field | Type | Description |
|-------|------|-------------|
| `version` | number | Schema version. Always `1`. |
| `request` | string | The original user request passed via `$ARGUMENTS`. |
| `specVersion` | number | Current spec version number. Incremented when planner produces a new spec. |
| `devServer` | object \| null | Dev server configuration. Detected from `package.json` or set by user. |
| `devServer.command` | string | Command to start the dev server (e.g., `"npm run dev"`). |
| `devServer.port` | number | Port the dev server listens on (e.g., `3000`, `5173`). |
| `devServer.readyPattern` | string | Regex pattern in server output indicating it's ready. |
| `currentPhase` | string | One of: `"planning"`, `"generating"`, `"evaluating"`, `"complete"`. |
| `currentSprint` | number | The sprint currently being worked on (1-indexed). |
| `totalSprints` | number | Total number of sprints in the spec. Set after planning completes. |
| `sprints` | array | Array of sprint status objects (see below). |
| `completedAt` | string \| null | ISO timestamp when all sprints completed. Null if in progress. |
| `createdAt` | string | ISO timestamp of project creation. |
| `updatedAt` | string | ISO timestamp of last state update. |

## Sprint Object

```json
{
  "number": 1,
  "goal": "Brief sprint goal from the spec",
  "status": "pending",
  "attempts": 0,
  "maxAttempts": 3,
  "score": null,
  "scores": {
    "designQuality": null,
    "originality": null,
    "craft": null,
    "functionality": null
  },
  "bugReports": [],
  "contractPath": ".dev/contracts/sprint-1.md",
  "reportPath": ".dev/reports/sprint-1-eval.md",
  "startedAt": null,
  "completedAt": null
}
```

| Field | Type | Description |
|-------|------|-------------|
| `number` | number | Sprint number (1-indexed). |
| `goal` | string | Brief sprint goal extracted from the spec. |
| `status` | string | One of: `"pending"`, `"in-progress"`, `"passed"`, `"failed"`. |
| `attempts` | number | Number of generate→evaluate cycles attempted for this sprint. |
| `maxAttempts` | number | Maximum retries before asking user for intervention. Default: `3`. |
| `score` | number \| null | Total score from last evaluation (0-20). |
| `scores` | object | Per-axis scores from last evaluation. |
| `bugReports` | array | Paths to bug report files from failed evaluations. |
| `contractPath` | string | Path to this sprint's contract file. |
| `reportPath` | string | Path to this sprint's evaluation report. |
| `startedAt` | string \| null | ISO timestamp when sprint work began. |
| `completedAt` | string \| null | ISO timestamp when sprint passed. |

## Phase Transitions

```
planning ──▶ generating ──▶ evaluating ──▶ generating (retry)
                                │                │
                                ▼                ▼
                           complete     (next sprint → generating)
```

- `planning` → `generating`: After planner produces a spec and sprints are populated
- `generating` → `evaluating`: After generator completes implementation
- `evaluating` → `generating`: If evaluation fails and retries remain
- `evaluating` → `generating` (next sprint): If evaluation passes
- `evaluating` → `complete`: If all sprints pass
