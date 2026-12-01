# Module 002: Writing Briefs — Spec-Driven Delegation

> **Role:** AI-Assisted Software Engineer · **Level:** L20 · **Estimated effort:** ~14 hours (reading + exercises)

This module is deliberate practice of the brief half of the task cycle. It builds on mod-001's four-part brief — scales it to multi-file features, factors out a reusable context package, translates three brief genres into the same skeleton, names and removes the five brief failure modes from the 2026-12 posting sample, and adopts spec-driven delegation as the default workflow. Mod-001 taught you to brief and run once. This module makes that habit scale. The next two modules build on the output: mod-003 trains the review half of the cycle against these same briefs, and mod-004 pushes the reusable context package into the repo itself.

## Learning objectives

By the end of this module you will be able to:

- Structure a task brief that scales from one-line fix to a multi-file feature: goal, context package, constraints, acceptance criteria, boundary conditions, non-goals.
- Build a reusable context package for a repo (architecture tour, conventions, test-runner contract) that short-circuits briefing overhead on every subsequent task.
- Translate a product ticket, a bug report, and a design-doc paragraph into an agent-ready brief — three distinct genres, same four-part skeleton.
- Recognise the five brief-failure modes from the 2026-12 posting sample (underspecified done-criteria, missing context, unbounded scope, ambiguous constraint priority, embedded contradictions) and rewrite briefs to remove them.
- Adopt a spec-driven workflow (as named by Caterpillar, Tech Holding, and Nordavo postings): write the spec first, review the spec before the agent runs, measure the agent's output against the spec rather than re-briefing mid-task.

## Chapters

Read these in order.

1. [**01 — Scaling the Brief: From One-Line Fix to Multi-File Feature**](01-scaling-the-brief.md) — how the mod-001 four-part skeleton extends with Boundary conditions and Non-goals as blast radius grows.
2. [**02 — The Reusable Context Package**](02-the-reusable-context-package.md) — the write-it-once document a brief points at instead of re-stating.
3. [**03 — Three Brief Genres, One Skeleton**](03-three-brief-genres.md) — translating a product ticket, a bug report, and a design-doc paragraph into agent-ready briefs.
4. [**04 — The Five Brief Failure Modes**](04-five-brief-failure-modes.md) — underspecified done-criteria, missing context, unbounded scope, ambiguous constraint priority, embedded contradictions — and how to rewrite them out.
5. [**05 — Spec-Driven Delegation**](05-the-spec-driven-workflow.md) — write the spec first, review it before the agent runs, measure the output against it.

## Exercises

Do them in order. Later exercises reuse artifacts from earlier ones.

- [**Exercise 01 — Brief Three Genres**](exercises/exercise-01-exercise-01-brief-three-genres.md) — three source documents (ticket, bug report, design-doc paragraph), three derived briefs, one reflection. ~2 hours.
- [**Exercise 02 — Triage Five Weak Briefs**](exercises/exercise-02-exercise-02-triage-five-weak-briefs.md) — diagnose and rewrite five concrete weak briefs, one per failure mode; keep the resulting cheat sheet. ~2 hours.
- [**Exercise 03 — Build a Context Package**](exercises/exercise-03-exercise-03-build-a-context-package.md) — bootstrap and maintain a reusable context package for a repo you actually use. ~3 hours.
- [**Exercise 04 — Acceptance Criteria Under Pressure**](exercises/exercise-04-exercise-04-acceptance-criteria-under-pressure.md) — a timeboxed spec/brief/run/measure drill that puts chapter 05's three moves into one sitting. ~2 hours.

## Resources

- [`resources.md`](resources.md) — primary documentation and the module's citable references.

## Before you move on

- Reread your three briefs from Exercise 01 next to the cheat sheet from Exercise 02. Any brief that fails your own cheat-sheet cue is a brief to rewrite before you ship work from it.
- Commit the context package from Exercise 03 into the repo where you'll be running tasks in mod-003 and mod-004. Both modules assume the pack exists.
- Save the spec/brief/run-log triple from Exercise 04. It's a portfolio artifact for Project 101 (`../../projects/project-101-five-delegated-tasks-portfolio/`).
- Return to [`CURRICULUM.md`](../../CURRICULUM.md) for the next module.
