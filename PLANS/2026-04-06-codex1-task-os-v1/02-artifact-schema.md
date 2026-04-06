# Artifact Schema

## Decision

The task folder under `PLANS/<date>-<name-slug>/` is the canonical task root.

All durable planning and execution artifacts for a non-trivial task live there.

The harness may keep session-scoped helper state elsewhere, but:

- the task root is the human and machine source of truth
- task selection must use an explicit task id or explicit task path
- the system must never infer the active task by "latest file" or lexical sort alone

## Recommended task root layout

```text
PLANS/
  2026-04-06-codex1-task-os-v1/
    README.md
    task.json
    runtime-state.json
    00-request.md
    01-intent.md
    02-repo-grounding.md
    03-spec.md
    04-adr.md
    05-test-spec.md
    06-execution-graph.json
    07-exec-plan.md
    events.ndjson
    evidence/
      commands/
      tests/
      screenshots/
      summaries/
    worker-reports/
    reviews/
    decisions/
```

## Artifact roles

| File | Format | Role |
| --- | --- | --- |
| `task.json` | JSON | canonical task manifest and metadata |
| `runtime-state.json` | JSON | current phase, active workers, unresolved blockers |
| `00-request.md` | Markdown | raw ask, framing notes, task bootstrap summary |
| `01-intent.md` | Markdown | user-intent reconstruction and ambiguity closure |
| `02-repo-grounding.md` | Markdown | repo evidence pack for the chosen solution space |
| `03-spec.md` | Markdown | locked task contract |
| `04-adr.md` | Markdown | decision record and rejected alternatives |
| `05-test-spec.md` | Markdown | expected behavioral and verification coverage |
| `06-execution-graph.json` | JSON | machine-readable graph for orchestration |
| `07-exec-plan.md` | Markdown | readable execution plan built from the graph |
| `events.ndjson` | NDJSON | append-only event stream |
| `evidence/` | files | verification artifacts |
| `worker-reports/` | Markdown/JSON | worker summaries and local evidence |
| `reviews/` | Markdown/JSON | independent review outputs |
| `decisions/` | Markdown/JSON | late plan changes with rationale |

## `task.json`

`task.json` is the anchor artifact. It should be stable, explicit, and easy to inspect.

### Minimal shape

```json
{
  "task_id": "2026-04-06-codex1-task-os-v1",
  "slug": "codex1-task-os-v1",
  "created_at": "2026-04-06T00:00:00Z",
  "updated_at": "2026-04-06T00:00:00Z",
  "status": "active",
  "phase": "intent_intake",
  "risk_level": "high",
  "task_root": "PLANS/2026-04-06-codex1-task-os-v1",
  "title": "Codex1 Task OS V1",
  "user_request_summary": "Design a new Codex repo harness from scratch",
  "active_spec_version": 1,
  "active_graph_version": 1,
  "authoritative_artifacts": {
    "intent": "01-intent.md",
    "repo_grounding": "02-repo-grounding.md",
    "spec": "03-spec.md",
    "adr": "04-adr.md",
    "test_spec": "05-test-spec.md",
    "execution_graph": "06-execution-graph.json",
    "exec_plan": "07-exec-plan.md"
  }
}
```

### Required fields

| Field | Why it matters |
| --- | --- |
| `task_id` | explicit identity, never inferred from folder ordering |
| `status` | active, blocked, complete, cancelled, failed |
| `phase` | current deliberate stage |
| `risk_level` | controls depth, review strictness, and verification policy |
| `task_root` | absolute or repo-relative authoritative path |
| `active_spec_version` | protects against stale worker context |
| `active_graph_version` | ensures workers act on the current graph |

## `runtime-state.json`

This file is mutable and operational. It is not the long-term history.

### Minimal shape

```json
{
  "task_id": "2026-04-06-codex1-task-os-v1",
  "phase": "execution",
  "leader_session_id": "session-abc123",
  "active_workers": [
    {
      "worker_id": "worker-1",
      "role": "executor",
      "task_node_ids": ["G3", "G4"]
    }
  ],
  "blocked_nodes": [],
  "verification_pending": ["G5"],
  "review_pending": ["G6"],
  "last_event_offset": 42
}
```

## `repo-grounding.json`

This is where repo reality becomes explicit.

### Minimal shape

```json
{
  "task_id": "2026-04-06-codex1-task-os-v1",
  "summary": "Grounding pass for Codex1 harness design repo",
  "likely_touchpoints": [],
  "patterns_to_follow": [],
  "existing_tests": [],
  "contracts": [],
  "risk_surfaces": [],
  "recent_related_changes": [],
  "external_research_used": [],
  "confidence": {
    "local_patterns_strength": "thin",
    "repo_grounding_complete": true
  }
}
```

### Key rule

If the harness claims:
- "this is the existing pattern"
- "this file is the right seam"
- "this interface will be affected"

those claims should exist here first, not only in freeform prose.

## `spec.json`

This is the machine-readable version of the locked contract.

### Minimal shape

```json
{
  "task_id": "2026-04-06-codex1-task-os-v1",
  "spec_version": 1,
  "objective": "Design and bootstrap a task OS for Codex repo work",
  "user_visible_outcome": "A restartable, evidence-driven Codex harness architecture",
  "in_scope": [
    "v1 architecture",
    "artifact model",
    "plan compiler model",
    "phased work plan"
  ],
  "out_of_scope": [
    "full runtime implementation",
    "durable backend implementation"
  ],
  "requirements": [
    {
      "id": "R1",
      "text": "Task roots must live under PLANS/<date>-<slug>/"
    },
    {
      "id": "R2",
      "text": "Planning and execution must be resumable from task artifacts alone"
    }
  ],
  "invariants": [
    "No global planning-complete flag may authorize execution for a different task",
    "No task execution may depend on scraping commands back out of prose"
  ],
  "proof_of_done": [
    "Architecture and schema documents exist",
    "Plan of work is phased and dependency-aware"
  ],
  "assumptions": [],
  "open_questions": []
}
```

## `06-execution-graph.json`

This is the most important runtime file after `task.json`.

### Minimal node shape

```json
{
  "graph_version": 1,
  "task_id": "2026-04-06-codex1-task-os-v1",
  "nodes": [
    {
      "id": "G1",
      "title": "Bootstrap task-root manager",
      "phase": "green",
      "owner_role": "executor",
      "depends_on": [],
      "write_scope": [
        "src/task-root/**",
        "src/types/task.ts"
      ],
      "acceptance": [
        "Can create a task root under PLANS/<date>-<slug>/",
        "Writes task.json with explicit task_id"
      ],
      "validation": [
        "unit tests for task root creation pass"
      ],
      "risk_level": "medium",
      "status": "todo"
    }
  ]
}
```

### Node rules

1. `write_scope` must be explicit.
2. Two nodes in the same wave must not overlap write scope.
3. `acceptance` is semantic.
4. `validation` is evidentiary.
5. `status` belongs to the orchestrator, not the worker.

## `events.ndjson`

Use append-only event logging.

### Event examples

```json
{"ts":"2026-04-06T10:00:00Z","type":"phase_changed","from":"repo_grounding","to":"spec_lock"}
{"ts":"2026-04-06T10:05:00Z","type":"node_started","node_id":"G3","worker_id":"worker-2"}
{"ts":"2026-04-06T10:09:00Z","type":"node_validation_passed","node_id":"G3","evidence":"evidence/commands/g3-tests.txt"}
```

This file exists to answer:

- what happened
- in what order
- based on what evidence

without reading raw chat logs.

## Session-scoped helper state

The harness may keep helper files outside the task root, for example:

```text
.codex1/
  sessions/
    <session-id>.json
```

That file may track:

- current task id
- current worker threads
- UI state

But it must never replace the task root as the source of truth.

## Strong recommendations for v1

1. Use explicit task ids everywhere.
2. Store one machine-readable artifact per major stage.
3. Keep mutable runtime state separate from append-only history.
4. Make workers read node-local context plus the locked spec, not the entire chat.
5. Never select the active plan by:
- "latest folder"
- lexicographic order
- regex over markdown commands

Use explicit references instead.
