# Decisions So Far

This file is the current orientation memo for Codex1.

It explains, in plain language, what has been decided so far, why those decisions were made, and how the pieces fit together.

A new contributor should be able to read this file and understand the design direction without needing the original chat.

This file is not the final architecture spec. It is the shared mental model we are building from.

## Why this project exists

The motivation for Codex1 is not just "make Codex nicer to use."

The real problem is harder:

- there is a large application
- the application will go through a very large refactor
- the refactor will be complex, cross-cutting, and risky
- the biggest requirement is that the planning quality must be extremely high

The plan must not be shallow.
It must not be vague.
It must not be only a list of coding tasks.

Instead, it must be strong enough that Codex can use it to:

- understand exactly what the user is trying to achieve
- understand what cannot break
- explore the repository deeply
- compare architectural options
- choose a strong path
- execute that path
- detect when reality disagrees
- autonomously replan
- continue moving toward the same locked desired outcome

The project exists to make Codex capable of that level of work.

## The central insight

The thing that must be locked is **not the first plan**.

The thing that must be locked is the **Outcome Lock**.

That means the sacred, stable layer is the user's intended end-state, not the first draft of how to get there.

Once that became clear, several other design decisions became much easier.

## The most important decision: Outcome Lock

Codex1 is centered on an **Outcome Lock**.

Outcome Lock means Codex must lock the user's true intent before it does serious planning or execution.

At a minimum, the Outcome Lock must capture:

- what the user wants
- what must be true at the end
- what must not break
- what tradeoffs are unacceptable
- how success is measured

This is the part the system is not allowed to silently drift away from.

If Codex later discovers:

- a better architecture
- a better migration strategy
- a better task breakdown
- a better testing strategy
- a better rollout sequence

then that is fine.

Those things are allowed to change.

But Codex is not allowed to silently stop aiming at the user's real intended outcome.

### Why this matters

In large refactors, early plans are often wrong in the details.

That is normal.

What matters is that the system:

1. starts from the right desired end-state
2. keeps that end-state stable
3. updates the plan when new evidence arrives

This is much better than pretending the first plan will be perfect and frozen forever.

## One-shot means user-level one-shot

We explicitly do **not** mean:

"the first plan draft must be perfect and never change."

We **do** mean:

"once the desired outcome has been clarified enough and locked, Codex should be able to do the rest autonomously unless the locked outcome itself must change."

This is a very important distinction.

### What user-level one-shot means

The phrase "once" here does **not** mean:

- one message
- one prompt
- one reply
- one round-trip

It means:

- there is one clarification phase
- that clarification phase can take as many turns as needed
- Codex and the user can discuss the work until the outcome is actually clear enough to lock
- only after that lock is reached does the one-shot autonomy promise begin

So the sequence is:

1. clarify until the outcome is clear enough
2. lock the outcome
3. let Codex autonomously plan, execute, verify, diagnose, and replan around that locked outcome

During the clarification phase, the user and Codex may go back and forth many times.

What must become clear enough before the lock is considered valid is:

- the goal
- the success bar
- the protected surfaces
- the unacceptable tradeoffs

More explicitly, the locked outcome should be clear on:

- what the user wants
- what must be true at the end
- what must not break
- what tradeoffs are unacceptable
- how success is measured

After those are clarified enough and locked, Codex should be able to:

- plan
- research
- explore
- compare options
- execute
- verify
- diagnose failures
- replan
- continue

without repeatedly asking the user for permission.

So "one-shot" should be understood as:

**one clarified and locked outcome, not one user message**

### What internal many-shot means

Inside the system, Codex may go through many loops:

- planning loop
- adversarial review loop
- execution loop
- verification loop
- diagnosis loop
- replanning loop

That is acceptable and expected.

The one-shot promise is about minimizing **user** interruption after the Outcome Lock is sufficiently clarified, not eliminating internal iteration and not pretending the clarification phase must fit into a single user message.

## The first plan is not sacred

This is one of the biggest decisions so far.

The current plan is **mutable**.

That means Codex must be able to:

- discover new repo facts
- update its understanding of system boundaries
- find hidden coupling
- revise architecture decisions
- revise sequencing
- revise implementation units
- revise the task graph
- revise migration strategy
- revise verification strategy

as long as those changes remain faithful to the Outcome Lock.

### Why this matters

Large brownfield systems always surprise you.

If the planning system assumes the first plan cannot change, then it becomes brittle and dishonest.

A stronger system says:

- the plan is allowed to evolve
- the outcome is not allowed to drift

That is the correct balance.

## A plan is a folder

We have decided that a plan is **not** a single file.

A plan is a **self-contained folder**.

The folder lives under:

`PLANS/<date>-<name-slug>/`

### Why a folder is better than a file

A large, serious planning effort needs multiple kinds of artifacts:

- request framing
- intent reconstruction
- repo grounding
- architecture comparison
- ADRs
- test specifications
- risk and migration notes
- execution planning
- review outputs
- evidence
- later execution and verification state

Trying to cram all of that into one markdown file produces a mess.

A folder is a much better unit because it lets the planning system hold all relevant intelligence for one job in one place.

### What "self-contained" means

Self-contained means:

a fresh Codex session should be able to enter the repo, open the plan folder, and understand the job well enough to continue correctly without replaying the original conversation.

That does not necessarily mean every byte of runtime state must live there immediately.

It does mean the plan folder is the durable home of the important intelligence for the task.

In plain terms:

- if the original orchestrator disappears
- if another Codex session takes over
- if the work pauses for days

the plan folder should still let the next session recover and proceed correctly.

## The system should be an orchestrator

Codex1 should not be a passive document generator.

It should be an **orchestrator**.

That means it should actively coordinate other agents to gather knowledge, challenge assumptions, and improve the plan.

### What the orchestrator does

The orchestrator is responsible for:

- keeping the Outcome Lock stable
- deciding what needs to be explored next
- assigning exploration work to sub-agents
- synthesizing results
- identifying gaps
- launching deeper analysis where needed
- deciding when the plan is strong enough to move forward
- deciding when a discovery requires replanning

The orchestrator is the main reasoning authority.

### What sub-agents do

Sub-agents do bounded, high-compute work such as:

- exploring parts of the codebase
- mapping dependencies
- finding tests
- comparing patterns
- analyzing performance constraints
- proposing architectural alternatives
- critiquing the current best path

Sub-agents gather truth and pressure-test ideas.
The orchestrator integrates and decides.

## Planning should be compute-heavy

We have explicitly decided that planning should spend substantial compute on hard problems.

This is not a "be cheap at all costs" system.

For large refactors and high-risk implementation work, it is worth spending real compute on planning because:

- mistakes are cheaper in planning than in implementation
- hidden coupling is expensive to discover late
- weak plans create rework and regressions
- poor architecture choices are hard to unwind later

### What "compute-heavy planning" means

It means using lots of intelligent analysis during planning, including:

- many explorer sub-agents
- many repo-grounding passes
- multiple architecture option passes
- adversarial critique
- risk exploration
- migration strategy analysis
- verification design analysis

The goal is to accumulate as much high-value intelligence as possible before asking the code-writing agents to move.

## Explorer sub-agents are first-class

Explorer-style sub-agents are not a side feature.

They are a major part of the planning system.

### What explorer sub-agents are for

Their job is to answer factual and structural questions such as:

- what are the relevant files and systems?
- what are the entry points?
- what contracts exist already?
- what tests already protect the current behavior?
- what is weakly tested or dangerous?
- where is the hidden coupling?
- what is the real blast radius of a change?
- what patterns already exist in the repo?
- what prior art is relevant?

### Why explorers matter so much

Without explorers, planning becomes too guessy.

The orchestrator ends up writing plans from partial repo understanding.

That is unacceptable for very large refactors.

For Codex1, repo exploration should be one of the strongest parts of the system.

## Repo grounding is a major priority

Repo grounding is one of the highest-value planning capabilities.

Before Codex can produce a truly strong plan, it must understand the reality of the codebase.

That means repo grounding should probably discover at least:

- codebase topology
- subsystem boundaries
- contracts and interfaces
- tests and test gaps
- data and persistence surfaces
- CI and deployment surfaces
- env var and configuration surfaces
- performance-sensitive paths
- reliability-sensitive paths
- migration-sensitive surfaces
- observability surfaces
- recent related changes or prior art

### Why repo grounding comes early

If Codex does not understand the repo, then:

- architecture comparison is weaker
- risk analysis is weaker
- migration thinking is weaker
- implementation units are weaker
- verification design is weaker

So repo grounding is not just one stage among many.
It is one of the things that determines the quality of everything that follows.

## The system must support autonomous replanning

Autonomous replanning is a core requirement.

If execution reveals:

- poor results
- weak assumptions
- missing constraints
- hidden coupling
- unacceptable regressions
- failed performance goals
- flawed migration assumptions

then Codex should be able to step back and replan without immediately asking the user.

### Example

Suppose the locked outcome is:

"improve sandbox start times by 95% without breaking reliability or existing guarantees."

Codex may:

1. create a plan
2. execute an initial optimization approach
3. measure the results
4. discover the result is not good enough
5. launch sub-agents to diagnose root causes
6. search for novel or less obvious paths
7. revise the plan
8. revise the architecture direction
9. continue execution

That is not a failure of the system.

That is the system working correctly.

### When Codex should come back to the user

Codex should come back to the user only when:

- the Outcome Lock must change
- a protected constraint must be violated to proceed
- a tradeoff the user said was unacceptable now appears required
- authority is missing for some destructive or business-level decision

Everything else should be handled autonomously inside the planning and replanning loops.

## Planning first, runtime later

We have also decided that runtime and execution infrastructure, while important, are **not** the first focus.

Execution graph, task authority, worker runtime, and durable orchestration do matter.

But right now they are secondary to:

- Outcome Lock quality
- repo grounding quality
- planning quality
- replanning quality

### Why runtime is not first

Because a powerful runtime sitting on top of weak planning still produces weak results.

For the current use case, the primary leverage comes from:

- making the planning system much smarter
- making repo grounding much deeper
- making the system better at revising plans when reality changes

Once that is strong, execution infrastructure becomes more valuable.

## Current mental model

At the moment, the simplest accurate mental model is:

```text
Outcome Lock
  -> Planning Orchestrator
    -> Explorer and analysis swarms
      -> evolving plan folder
        -> execution package
          -> execution and verification
            -> diagnosis and replanning when needed
```

In other words:

- the Outcome Lock is stable
- the plan folder evolves
- execution packages are derived from the current plan folder
- new discoveries flow back into the plan folder

## What is currently considered sacred vs mutable

### Sacred

These should remain stable unless Codex explicitly re-engages the user:

- desired end-state
- what must be true at the end
- what must not break
- unacceptable tradeoffs
- how success is measured

### Mutable

These are allowed to change as better information arrives:

- repo understanding
- architecture choice
- migration strategy
- verification strategy
- current plan structure
- execution sequencing
- task graph
- work packet boundaries

This distinction is one of the most important foundations in the whole design.

## Terminology we are converging on

These definitions are not necessarily final, but they reflect the current direction.

### Outcome Lock

The explicit record of the user's intended result and non-negotiable constraints.

### Plan Folder

The self-contained folder for one planning/execution effort under `PLANS/<date>-<slug>/`.

### Planning Intelligence

The total gathered understanding inside the folder:

- repo grounding
- decisions
- options
- risks
- critiques
- verification design

### Execution Package

The currently compiled execution-facing view derived from the plan folder.

This may later include the task graph, execution waves, worker packets, and verification packets.

### Replan

Any change to the current plan or execution package that preserves the same Outcome Lock.

## The practical consequence of all this

If someone asks:

"What are we building first?"

the answer is:

**we are building a planning orchestrator centered on Outcome Lock and a self-contained plan folder, with very heavy repo grounding and lots of explorer sub-agents**

If someone asks:

"What is the system optimizing for?"

the answer is:

**the best possible execution-ready plan for a locked outcome, plus the ability to autonomously revise that plan when reality disagrees**

If someone asks:

"Why not just lock one big perfect plan file?"

the answer is:

**because the real world changes the plan, but it should not change the user's intended outcome**

## Short summary

The decisions so far can be summarized like this:

1. The main product is the planning system.
2. The center is an Outcome Lock, not a frozen first plan.
3. One-shot means the user locks the outcome once; Codex can iterate internally many times.
4. A plan is a self-contained folder, not a file.
5. The system should be an orchestrator that drives sub-agents.
6. Planning should use lots of compute.
7. Explorer sub-agents and repo grounding are first-class.
8. Autonomous replanning is a required capability.
9. Runtime matters, but later.

## What this file is for

This file should continue to evolve as decisions become clearer.

Its purpose is to preserve shared understanding.

If future design work starts contradicting the spirit of this file, that contradiction should be discussed explicitly rather than drifting in unnoticed.
