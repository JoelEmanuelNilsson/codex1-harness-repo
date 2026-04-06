# Open Questions

These are the questions worth keeping open after the first architecture pass.

## 1. How much of the deliberate planning flow should be automatic?

Recommendation:
- automate repo-grounding aggressively
- keep product-intent clarification selective
- require explicit spec lock before graph compilation

Risk if we get this wrong:
- too much automation creates fake certainty
- too much interaction slows Codex down and breaks momentum

## 2. Should every task root contain both markdown and JSON for every stage?

Recommendation:
- yes for core stages in v1
- markdown for human review
- JSON for orchestration

Risk if we get this wrong:
- markdown-only forces fragile parsing
- JSON-only becomes hard for humans to inspect and edit

## 3. Where should ephemeral runtime state live?

Recommendation:
- authoritative state in the task root
- session-scoped helper state under `.codex1/sessions/`

Risk if we get this wrong:
- state becomes split-brain
- workers act on stale task identity

## 4. How strict should the spec lock gate be?

Recommendation:
- strict for medium and large tasks
- lighter for truly small bounded changes

Risk if we get this wrong:
- too loose recreates the exact failure modes this harness is meant to solve
- too strict makes the harness too heavy for normal coding work

## 5. How should review be modeled in v1?

Recommendation:
- keep it as an independent lane with structured findings
- do not attempt a huge generalized review platform on day one

Risk if we get this wrong:
- review becomes ceremony
- or worse, gets skipped as an afterthought

## 6. What should count as the authoritative "active task" pointer?

Recommendation:
- explicit path or task id supplied by the user or current session state
- never infer from latest folder or lexical ordering

Risk if we get this wrong:
- wrong-plan execution
- stale-artifact reuse
- hard-to-debug follow-up behavior

## 7. When should we use high-risk consensus loops?

Recommendation:
- only for:
  - auth/security
  - migrations
  - destructive changes
  - public contract changes
  - high ambiguity / high blast radius

Risk if we get this wrong:
- consensus becomes expensive theater on routine work

## 8. When should a durable backend exist at all?

Recommendation:
- after the native task model, spec lock, graph compiler, and evidence model are stable

Risk if we get this wrong:
- we optimize the transport before stabilizing the contract
