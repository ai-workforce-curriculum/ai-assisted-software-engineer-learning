# Module 005: Decomposing Larger Work into Agent-Sized Tasks

> **Role:** AI-Assisted Software Engineer · **Level:** L20 · **Estimated effort:** ~14 hours (reading + exercises)

Mod-001 through mod-004 taught you to brief, run, and review a single task — and to push stable context into the repo so the brief can stay short. This module is about the tasks that will not fit in a single brief, no matter how well you write it. You learn to see those tasks up front, to cut them into stages a reviewer can actually sign off on, to replan when the agent surfaces work mid-run, and to leave handoff artifacts that the next session (or teammate, or future-you) can resume from.

## Learning objectives

By the end of this module you will be able to:

- Diagnose when a task is too big for a single agent run — unbounded blast radius, unknown unknowns, cross-subsystem dependencies, multi-session memory requirement — and triage before you write the brief.
- Split cross-cutting work along review-friendly cuts (one subsystem per stage, one layer per stage, one invariant per stage) — not along code-generation-friendly cuts.
- Draft a staged plan: a sequence of briefs where each stage is independently reviewable and the next stage depends only on the state the previous stage committed to the repo.
- Handle fan-out: when a sub-task surfaces new sub-tasks mid-run, stop, note, revert, re-plan, re-brief — don't let the agent descend.
- Reason about the METR long-horizon-task reliability ceiling: at today's reliability levels, staged delegation beats one-shot delegation for any task longer than the current agent's horizon.
- Preserve state across sessions: handoffs, checkpoints, session summaries that the next agent run (or you, tomorrow) can reload from the repo instead of from the previous session's context.

## Chapters

Read in order. Each takes 10–20 minutes.

1. [**01 — When a Task Is Too Big for a Single Agent Run**](01-when-a-task-is-too-big.md) — four signals (blast radius, unknown unknowns, cross-subsystem, multi-session memory), a four-question triage test, and two cautionary cases.
2. [**02 — The METR Reliability Ceiling**](02-the-metr-reliability-ceiling.md) — the measured shape of autonomous-task reliability vs. task length, the 50% time horizon, and why staged delegation is the durable move as models improve.
3. [**03 — Cut for the Reviewer, Not for the Generator**](03-review-friendly-cuts.md) — review-friendly cuts (by subsystem, by layer, by invariant), four anti-patterns, and the one-stage-only diagnostic test.
4. [**04 — Staged Plans: A Sequence of Briefs**](04-staged-plans.md) — the five fields each stage must have, a worked password-hashing migration, the stage boundary as replan point, and why the plan is the first commit.
5. [**05 — Handling Fan-Out: Re-Plan, Don't Let the Agent Descend**](05-handling-fan-out.md) — the two shapes of fan-out (real sub-task vs. drive-by cleanup), the five-step re-plan move, and the three self-deceptions that let discipline die.
6. [**06 — Session Handoffs: Checkpoints the Next Run Can Resume From**](06-session-handoffs.md) — what state has to travel, three handoff artifacts (plan, checkpoint, session summary), and a workable rhythm from plan-commit through final summary.

## Exercises

Do them in order. Each exercise lands one artifact in a real repo plus a write-up, and the artifacts stack: the plan from Exercise 01 is a reference for Exercise 02's checkpoint shape; the fan-out moves in Exercise 03 use both.

- [**Exercise 01 — Split a Repo-Wide Rename**](exercises/exercise-01-exercise-01-split-a-repo-wide-rename.md) — pick a repo-wide rename that would be reckless in one run, cut it into stages by caller surface, and write the plan file. ~3 hours. Output: a committed plan file, no code yet.
- [**Exercise 02 — Stage a Migration**](exercises/exercise-02-exercise-02-stage-a-migration.md) — take a migration (schema, protocol, or dependency), stage it by invariant with expand / migrate / contract, and run the first two stages end-to-end with checkpoints. ~3 hours. Output: plan file plus two merged stages with checkpoint notes.
- [**Exercise 03 — Fan-Out Replan Drill**](exercises/exercise-03-exercise-03-fan-out-replan.md) — run a planned stage on a real repo, deliberately or opportunistically catch a fan-out moment, execute the five-step re-plan move, and keep the audit trail. ~2 hours. Output: a plan diff showing the replan, before-and-after briefs, and a short write-up.

## Resources

- [`resources.md`](resources.md) — the METR long-horizon paper, pointers to expand / contract migration patterns, trunk-based-development references for small-PR discipline, and links back to the briefing (mod-002), review (mod-003), and context (mod-004) modules this one builds on.

## Before you move on

- Your plan file and checkpoints from Exercises 01 and 02 are portfolio artifacts for Project 101 (`../../projects/project-101-five-delegated-tasks-portfolio/`) and Project 103 (`../../projects/project-103-multi-workstream-sprint-with-review-gates/`). Commit them to the repo you'll carry forward through the module ladder.
- Reread chapter 02 once a quarter. The horizon moves; the shape of the curve does not. The staging muscle needs to recalibrate as models improve, not to atrophy.
- Return to [`CURRICULUM.md`](../../CURRICULUM.md) for the next module (mod-006 — Running Multiple Agents), which is how staged plans with parallel branches actually execute.
