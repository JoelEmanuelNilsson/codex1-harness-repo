# Codex1 Harness Repo

This repository is the design and build space for a new Codex-native task harness.

The working thesis is simple:

- Codex should operate against an explicit task root, not vague chat state.
- Every non-trivial task should become a durable, restartable plan folder under `PLANS/`.
- Planning, execution, verification, and review should all read and write against the same task contract.

The first architecture package lives here:

- `PLANS/2026-04-06-codex1-task-os-v1/`

That folder is the current source of truth for:

- v1 architecture
- task folder schema
- phased plan of work
- open design questions
