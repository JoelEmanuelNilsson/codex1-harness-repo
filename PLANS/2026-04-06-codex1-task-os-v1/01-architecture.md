# V1 Architecture

## Decision

Build Codex1 as a **task operating system for repo work**, not as a loose collection of prompts or one-off skills.

The harness should transform an ambiguous repo request into:

1. a task root
2. a locked task contract
3. a compiled execution graph
4. independent evidence of completion

The center of gravity is the task folder:

`PLANS/<date>-<name-slug>/`

Every major system decision should preserve one invariant:

**a fresh Codex session should be able to resume the task correctly from the task folder alone**

## Why this is the right starting point

The strongest ideas from the systems reviewed converge on the same pattern:

- the plan must be restartable from a file
- execution should not begin until intent and proof-of-done are clear
- parallel work must be packetized with explicit ownership and dependencies
- verification cannot be left to the same lane that implemented the change

The cleanest version of that pattern is:

- task-local artifacts
- structured state
- human-readable markdown
- machine-readable graph and evidence

What we should avoid:

- workspace-global "planning complete" state
- selecting the active plan by filename sort or latest timestamp
- regex-parsing execution commands back out of prose
- runtime-specific assumptions baked into the core task model

## Design principles

1. **Task-root first**
Every non-trivial job gets a task folder under `PLANS/`. The task root is the durable source of truth.

2. **Two-layer contract**
Every important artifact should have:
- a readable markdown form for humans and Codex context
- a structured JSON form for orchestration and gates

3. **Evidence before execution**
Planning quality depends on actual repo grounding. The harness should inspect the codebase before it asks the user product questions that the repo can answer.

4. **Spec lock before fanout**
No meaningful implementation delegation should happen until the task has explicit:
- user-visible outcome
- scope and anti-goals
- requirements
- invariants
- proof of done
- test strategy

5. **Execution graph, not checklist**
The harness should compile the locked spec into a dependency graph with write scopes, not a generic todo list.

6. **Independent verification**
Implementation, verification, and review are separate concerns. A worker does not approve its own output.

7. **Codex-native first**
Use native Codex subagents by default. Support a durable worker backend later, but keep it as an adapter, not the architectural center.

8. **Per-task state, not workspace-global state**
The system may keep session-scoped convenience pointers, but all authoritative state belongs to a task id and task root.

9. **Repair loop, not restart loop**
When verification fails, reopen the affected graph nodes, patch the task contract if needed, and continue. Do not discard the entire run.

10. **Observable by design**
Decisions, evidence, phase changes, and unresolved questions must be inspectable without replaying chat history.

## System overview

```mermaid
flowchart TD
    A["User request"] --> B["Task Bootstrap"]
    B --> C["Intent Intake"]
    C --> D["Repo Grounding"]
    D --> E["Spec Lock"]
    E --> F["Plan Compiler"]
    F --> G["Execution Graph"]
    G --> H["Orchestrator"]

    H --> I["Codex Native Workers"]
    H --> J["Optional Durable Worker Backend"]

    I --> K["Implementation Lanes"]
    J --> K

    H --> L["Verification Lane"]
    H --> M["Review Lane"]

    K --> N["Evidence Store"]
    L --> N
    M --> N

    N --> O["Completion Engine"]
    O --> P["Done"]
    O --> Q["Repair / Replan"]
    Q --> F
```

## The deliberate stage model

### 0. Task Bootstrap

Purpose:
- create a task id
- create the task root
- capture the raw ask
- initialize structured task state

Input:
- user request

Output:
- `task.json`
- `00-request.md`

Gate:
- task id and task root exist before any further work

### 1. Intent Intake

Purpose:
- reconstruct the user's real desired outcome
- capture taste, anti-goals, and failure conditions
- separate product ambiguity from technical ambiguity

This should combine the best parts of:
- deep interview / ambiguity collapse
- PM-style boundary setting
- explicit proof-of-done shaping

Output:
- `01-intent.md`
- `intent.json`

Gate:
- product-critical ambiguity is either resolved or written down as an explicit assumption

### 2. Repo Grounding

Purpose:
- gather evidence from the repo before committing to the spec

This stage should produce:
- file and subsystem candidates
- existing patterns to follow
- tests already protecting the area
- contract surfaces
- CI and deploy surfaces
- blast-radius risks
- recent related changes or prior art

Output:
- `02-repo-grounding.md`
- `repo-grounding.json`

Gate:
- major technical claims in the spec must trace back to repo evidence

### 3. Spec Lock

Purpose:
- turn the request plus repo evidence into a deterministic execution contract

This stage should include:
- requirements trace
- scope / out of scope
- architecture invariants
- ADR
- test spec
- proof of done
- rollout / monitoring notes when relevant

Output:
- `03-spec.md`
- `spec.json`
- `04-adr.md`
- `05-test-spec.md`

Gate:
- a fresh agent can understand the intended outcome, what not to change, and how completion will be judged

### 4. Plan Compiler

Purpose:
- compile the locked spec into an execution graph

Each node should include:
- id
- dependency list
- owner role
- phase
- write scope
- acceptance
- validation
- risk class
- blocking surfaces

Output:
- `06-execution-graph.json`
- `07-exec-plan.md`

Gate:
- no overlapping write scopes within a single parallel wave
- every task is bounded and verifiable

### 5. Orchestrated Execution

Purpose:
- dispatch ready work safely
- keep the main thread as the authority for state and synthesis

Execution policy:
- main thread owns graph state
- workers own bounded slices
- verification lane runs independently
- review lane remains independent of implementation

Output:
- `events.ndjson`
- `runtime-state.json`
- `worker-reports/`

Gate:
- no task closes without evidence matching acceptance and validation

### 6. Verification and Review

Purpose:
- prove correctness beyond "tests passed"

Verification should check:
- explicit acceptance criteria
- expected test outcomes
- integration expectations
- unchanged invariants
- known risk surfaces

Output:
- `evidence/`
- `reviews/`
- `completion.json`

Gate:
- completion requires independent evidence, not only worker claims

## Module map

```mermaid
flowchart LR
    CLI["CLI / Command Router"] --> TM["Task Manager"]
    TM --> IE["Intent Engine"]
    TM --> RG["Repo Grounding Engine"]
    TM --> SL["Spec Lock Engine"]
    TM --> PC["Plan Compiler"]
    TM --> OR["Orchestrator"]
    TM --> VE["Verifier"]
    TM --> RE["Reviewer"]

    RG --> IDX["Repo Index / Search"]
    RG --> DOC["Docs / External Research Adapter"]
    OR --> NA["Native Subagent Adapter"]
    OR --> DW["Durable Worker Adapter"]
    VE --> EV["Evidence Store"]
    RE --> EV
    OR --> EV
```

### Module responsibilities

| Module | Responsibility |
| --- | --- |
| `Task Manager` | task ids, task roots, phase transitions, authoritative state |
| `Intent Engine` | user-intent capture, ambiguity ledger, assumptions |
| `Repo Grounding Engine` | file mapping, pattern discovery, blast-radius discovery |
| `Spec Lock Engine` | requirements, invariants, ADR, proof of done |
| `Plan Compiler` | execution graph compilation and parallel wave planning |
| `Orchestrator` | worker dispatch, dependency scheduling, task closure |
| `Verifier` | acceptance checks, command evidence, invariant checks |
| `Reviewer` | independent critique and risk review |
| `Evidence Store` | command output summaries, worker reports, review results |
| `Adapters` | Codex native workers first, optional durable backends later |

## Runtime modes

V1 should support three execution modes:

1. **Solo mode**
- one Codex thread
- task graph still exists
- no parallel fanout

2. **Native parallel mode**
- one leader thread
- multiple Codex subagents
- default mode for multi-lane work

3. **Durable mode**
- optional backend for long-running, interruptible, or higher-parallel work
- same task contract, different adapter

The core task model must be identical across all three.

## What must be true at completion

A task is complete only when:

- the user-visible outcome matches the locked spec
- every in-scope graph node is complete or intentionally cancelled
- verification evidence exists for required checks
- unchanged invariants were not violated
- review findings are resolved or explicitly deferred
- a future agent can read the task root and understand what happened

## Strong recommendation

For v1, build the harness around these explicit primitives:

- `TaskRoot`
- `TaskManifest`
- `IntentRecord`
- `RepoEvidencePack`
- `LockedSpec`
- `TestSpec`
- `ExecutionGraph`
- `RuntimeState`
- `EvidenceLedger`
- `CompletionVerdict`

Everything else should be a layer on top.
