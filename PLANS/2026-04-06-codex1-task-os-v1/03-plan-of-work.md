# Plan of Work

## Objective

Build v1 of Codex1 as a task operating system for repo work, centered on task roots under:

`PLANS/<date>-<name-slug>/`

V1 should be intentionally narrow:

- task-root lifecycle
- deliberate planning flow
- locked spec artifacts
- execution graph compilation
- Codex-native orchestration
- independent verification and review

It should not attempt to ship every advanced runtime idea on day one.

## Sequencing strategy

Build the harness in layers that reduce ambiguity early and defer operational complexity until the core task contract is stable.

The order should be:

1. task identity and artifact model
2. planning and locking flow
3. compilation into executable graph
4. native orchestration
5. verification and repair loops
6. optional durable execution backend

## Work graph

```mermaid
flowchart TB
    P0["P0: Repo Bootstrap"] --> P1["P1: Task Root + Manifest"]
    P1 --> P2["P2: Intent Intake Engine"]
    P1 --> P3["P3: Repo Grounding Engine"]
    P2 --> P4["P4: Spec Lock Engine"]
    P3 --> P4
    P4 --> P5["P5: Plan Compiler"]
    P5 --> P6["P6: Native Orchestrator"]
    P6 --> P7["P7: Verification Lane"]
    P6 --> P8["P8: Review Lane"]
    P7 --> P9["P9: Repair Loop"]
    P8 --> P9
    P9 --> P10["P10: Durable Backend Adapter"]
```

## Phases

### P0. Repo bootstrap

Goal:
- create the repository shape and the first planning package

Deliverables:
- repo initialized
- top-level README
- first task root under `PLANS/`

Validation:
- files exist and are committed later as the seed contract

### P1. Task root and manifest engine

Goal:
- implement explicit task creation and selection

Scope:
- create task id generation
- create `PLANS/<date>-<slug>/`
- write `task.json`
- write `00-request.md`
- session-scoped helper pointer that references task id explicitly

Acceptance:
- any new non-trivial task can be bootstrapped without ambiguity
- no task selection relies on latest-folder heuristics

Validation:
- unit tests for task root creation
- unit tests for task id selection and explicit resolution

### P2. Intent intake engine

Goal:
- turn raw asks into explicit intent artifacts

Scope:
- ambiguity classification
- missing-information ledger
- product vs technical ambiguity split
- request-normalization and task framing

Acceptance:
- the harness can explain what is being built, why, what is out of scope, and what would make the result feel wrong

Validation:
- golden tests for request classification
- artifact snapshot tests for generated intake outputs

### P3. Repo grounding engine

Goal:
- produce explicit repo evidence before spec lock

Scope:
- file discovery
- pattern and seam detection
- test surface discovery
- blast-radius and contract surface analysis
- optional external-docs adapter

Acceptance:
- major technical claims in the spec can point back to grounding artifacts

Validation:
- tests for pattern discovery and seam extraction
- fixture repos for thin-pattern and strong-pattern cases

### P4. Spec lock engine

Goal:
- generate the locked task contract

Scope:
- requirements trace
- scope and anti-goals
- invariants
- proof of done
- ADR
- test spec

Acceptance:
- a fresh Codex session can read the task root and understand what success means without replaying chat

Validation:
- snapshot tests for spec generation
- consistency checks between `spec.json`, ADR, and test spec

### P5. Plan compiler

Goal:
- compile the locked contract into an execution graph

Scope:
- node generation
- dependency generation
- write-scope conflict detection
- phase assignment
- parallel wave planning

Acceptance:
- the graph is bounded, dependency-safe, and verifiable

Validation:
- graph integrity tests
- overlapping write-scope rejection tests
- wave-compilation tests

### P6. Native orchestrator

Goal:
- execute the graph using Codex-native subagents first

Scope:
- ready-node computation
- worker packet generation
- node lifecycle tracking
- worker report ingestion
- authoritative task-state updates

Acceptance:
- the orchestrator can complete a multi-node graph with bounded worker context and correct dependency handling

Validation:
- integration tests with simulated worker outputs
- failure and retry tests

### P7. Verification lane

Goal:
- make completion evidence independent of implementation claims

Scope:
- command evidence
- acceptance checks
- unchanged-invariant checks
- task closure gate

Acceptance:
- nodes cannot close without evidence matching both acceptance and validation

Validation:
- tests for false-positive completion rejection
- evidence-merging tests

### P8. Review lane

Goal:
- add independent critique before full task completion

Scope:
- review packet generation
- finding capture
- severity thresholds
- task reopen rules

Acceptance:
- implementation cannot self-approve critical changes

Validation:
- tests for review gating
- tests for reopening affected nodes

### P9. Repair loop

Goal:
- reopen only what failed and keep the rest of the task graph stable

Scope:
- node reopening
- graph patching
- evidence invalidation rules
- plan delta logging

Acceptance:
- failures trigger targeted repair, not full-run amnesia

Validation:
- regression tests for node reopening and downstream invalidation

### P10. Durable backend adapter

Goal:
- support long-running or durable worker execution without changing the task contract

Scope:
- runtime adapter only
- same task root
- same graph
- same evidence contract

Acceptance:
- durable execution is an implementation detail, not a different planning model

Validation:
- adapter conformance tests against the same orchestration contract used by native mode

## V1 non-goals

- fully general multi-user coordination
- background cloud orchestration
- automated PR creation and deploy workflows
- long-term learning/memory systems
- custom language-server infrastructure

## Recommended success bar for v1

V1 is successful when the harness can:

1. create a task root for a non-trivial repo request
2. produce intent, grounding, spec, and test-spec artifacts
3. compile them into a safe execution graph
4. run that graph with Codex-native workers
5. close the task only with independent evidence and review
6. resume after interruption from the task folder alone

## Phase exit criteria

| Phase | Exit criteria |
| --- | --- |
| P1 | task creation and explicit task selection are stable |
| P2 | intake artifacts are deterministic enough for spec generation |
| P3 | repo grounding outputs are evidence-rich and testable |
| P4 | locked spec can be generated and read independently |
| P5 | graph compilation is dependency-safe and conflict-aware |
| P6 | native orchestration works on representative multi-node tasks |
| P7 | false completion is hard |
| P8 | critical review findings reopen work cleanly |
| P9 | repair loop is targeted and observable |
| P10 | durable mode matches native task semantics |
