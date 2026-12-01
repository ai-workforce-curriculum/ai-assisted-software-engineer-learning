# Module 006: Running Multiple Agents on Concurrent Workstreams

> **Role:** AI-Assisted Software Engineer · **Level:** L20 · **Estimated effort:** ~12 hours (reading + exercises)

Running two agents is not twice as fast as running one. This module teaches when it is faster, when it is slower, and the coordination discipline that separates the two. You will finish knowing — not guessing — whether the parallel sprint you just ran beat the serial baseline it was supposed to.

Prior modules have been about the single-agent loop. By mod-005 you can decompose larger work into agent-sized tasks. This module is the first time you put two of those tasks in flight at the same time *on purpose*.

## Learning objectives

By the end of this module you will be able to:

- Identify when parallel agent sessions beat sequential ones: **independent subsystems, independent-review branches, prototyping multiple approaches, embarrassingly-parallel refactors** — and name the cases where parallel loses.
- Design the coordination contract between concurrent agents: **branch strategy, file-ownership partitioning, merge choreography, review-queue ordering** — written down before the first agent launches.
- Operate background / asynchronous agents (Cursor Background Agents, Claude Code background sessions, Copilot coding agent async tasks) without losing track of what's running where.
- Name and prevent the three concurrency failure modes — **silent merge conflicts, duplicated review burden, cost blow-up from overlapping scopes** — using clauses of the contract, not after-the-fact heroics.
- Measure your concurrent-agent throughput honestly, with a wall-clock-to-clean-merge metric against a serial baseline, and know when to drop back to sequential.

## Chapters

Read these in order. Each takes 15–25 minutes.

1. [**01 — When Parallel Beats Sequential**](01-when-parallel-beats-sequential.md) — the four cases where parallel wins, the signs it loses, and the one-sentence test before you spawn the second agent.
2. [**02 — The Coordination Contract**](02-the-coordination-contract.md) — branches, file ownership, merge order, review queue. The 5–15 line document that prevents most of chapter 04's failures.
3. [**03 — Background and Async Agents**](03-background-and-async-agents.md) — Cursor Background Agents, Claude Code background sessions, Copilot async tasks; the running-agent ledger that stops you from losing track.
4. [**04 — Three Concurrency Failure Modes**](04-three-concurrency-failure-modes.md) — silent merge conflicts, duplicated review burden, cost blow-up from overlapping scopes. Symptoms, causes, fixes.
5. [**05 — Measuring Throughput Honestly**](05-measuring-throughput-honestly.md) — the wall-clock metric, the baseline you need, when to stop parallelising.

## Exercises

Do them in order. Each builds on the artifacts and discipline of the one before.

- [**Exercise 01 — Partition by Subsystem**](exercises/exercise-01-exercise-01-partition-by-subsystem.md) — two independent subsystems, one coordination contract, two parallel agents, honest measurement vs. your serial baseline. ~2 hours.
- [**Exercise 02 — Two Approaches, One Decision**](exercises/exercise-02-exercise-02-two-approaches-one-decision.md) — the same goal with two different implementations, a decision rubric written *before* the diffs arrive, one accepted and one deliberately discarded. ~3 hours.
- [**Exercise 03 — Background Agent Triage**](exercises/exercise-03-exercise-03-background-agent-triage.md) — three to five background agents, a running ledger, triage in the order *you* chose rather than arrival order. ~2 hours plus wall-clock.

## Resources

- [`resources.md`](resources.md) — primary documentation for each background-agent surface, Git worktrees, and the other modules in this track that compose with concurrency work.

## Before you move on

- Have a written coordination contract on disk from Exercise 01 and a running-agent ledger from Exercise 03. These two artifacts are the backbone of Project 103 (`projects/project-103-multi-workstream-sprint-with-review-gates/`).
- Keep at least three sprint logs if you can — concurrency gains only become visible across multiple sprints, and the sprint log is where mod-008's keyboard-back judgment finds its evidence.
- Return to [`CURRICULUM.md`](../../CURRICULUM.md) for mod-007 (secure use of coding agents), which composes with this module every time you let an agent make a change you did not watch happen.
