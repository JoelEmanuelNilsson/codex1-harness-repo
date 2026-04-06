# Codex1 Task OS V1

This folder is the first deliberate planning package for `codex1-harness-repo`.

It defines the recommended high-level architecture for building an insanely powerful Codex repo harness from scratch.

## Contents

- `01-architecture.md`
- `02-artifact-schema.md`
- `03-plan-of-work.md`
- `04-open-questions.md`

## Core decision

The plan-of-work folder is the task root.

For any non-trivial job, Codex creates:

`PLANS/<date>-<name-slug>/`

Inside that folder, the harness stores the durable task contract, grounding evidence, locked spec, compiled execution graph, verification evidence, and completion history.

That task root becomes the unit of:

- planning
- execution
- delegation
- verification
- resumption
- auditability
