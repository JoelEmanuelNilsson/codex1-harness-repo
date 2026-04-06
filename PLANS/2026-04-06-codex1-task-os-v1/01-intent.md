# Intent

## What is actually being decided

The decision is not "which prompt should Codex use."

The real decision is:

**what should the core operating model be for a Codex-native harness that plans, executes, verifies, and resumes complex repo work correctly**

## Desired outcome

The harness should let Codex:

- start from an ambiguous repo request
- gather the right repo evidence
- lock the task contract before implementation
- compile that contract into safe parallel work
- verify independently
- resume later from task artifacts alone

## What the user values most

- correctness over speed theater
- explicitness over prompt magic
- task-local state over hidden global state
- one-shot execution quality
- strong planning without losing implementation momentum

## Anti-goals

- do not build another prompt bundle with weak runtime state
- do not depend on "latest plan" heuristics
- do not let implementation start from fuzzy scope
- do not couple the architecture to one durable runtime too early

## Success criteria

This planning pass succeeds if it leaves behind:

- a clear architecture
- a concrete artifact model
- an implementation sequence that can be executed deliberately
- enough specificity that future work can begin without reopening the core design question
