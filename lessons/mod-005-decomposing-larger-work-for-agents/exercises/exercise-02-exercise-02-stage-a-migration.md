# Exercise 02: Stage a Migration

**Role:** AI-Assisted Software Engineer · **Time:** ~3 hours · **Output:** a committed plan file plus two merged stages, each with a checkpoint note

## Goal

Pick a real migration — a change in the shape of a persistent thing (schema, protocol, dependency, config format) — and take it from plan to two merged stages with checkpoint notes, executing the expand / migrate / contract discipline against an agent. This exercise is where chapters [03](../03-review-friendly-cuts.md) (invariant cuts), [04](../04-staged-plans.md) (staged plans), and [06](../06-session-handoffs.md) (handoff artifacts) come together on a real diff.

Exercise 01 was planning-only. This one puts the plan into production for its first two stages.

## Pick a migration

A workable candidate has these properties:

- **Preserves an invariant.** The migration is "change the shape from A to B without breaking X," where X is a specific thing you can name — users don't get locked out, API consumers don't break, existing data isn't lost. If you cannot name the invariant in one sentence, pick a different migration or sharpen this one until you can.
- **Multiple reviewable stages exist.** The migration has a defensible expand / migrate / contract (or dual-read / dual-write / cutover) shape. Three to five stages, not one, not twelve.
- **You can actually run and deploy stage 2.** The repo and environment let you merge and (at minimum) run integration tests. If you cannot ship two stages, this exercise degrades to a planning exercise, which is already Exercise 01.

Good candidate shapes:

- A **schema migration** that adds or renames a column, with existing rows to handle (schema → dual-read → backfill → cutover).
- A **protocol migration** that changes a wire format between a client and a server (server accepts both → client emits new → server rejects old).
- A **dependency migration** — switching a library (e.g., HTTP client, test framework, auth library) where you cannot flip-cut without a dual-support window.
- A **config migration** where the config shape changes and old-format files are still in production.

Avoid:

- "Add a new column." That is a feature, not a migration — there is no prior state to preserve.
- One-command flips (e.g., switching a feature flag). No invariant is at risk in a flip.
- Migrations whose existing data is trivial enough to ignore (empty table, dev-only). The whole point is preserving an invariant across a real transition.

If you are stuck picking, the password-hashing migration from chapter 04's worked example maps cleanly onto most backends, and makes a useful shadow-run against a toy user table.

## Requirements

Your deliverable is three committed artifacts in the same repo:

### Artifact 1 — The plan file

Same shape as Exercise 01's plan file. Committed before any code runs. Must contain:

- Goal (one sentence).
- Task-wide acceptance.
- The invariant being preserved (one sentence, explicit).
- The stage list — at least three stages, each with chapter 04's five fields (name, invariant, precondition, brief, Done artifact).
- Rollback shape per stage, with any irreversibility called out.
- Reviewer notes.

The stage cut must be **by invariant** (chapter 03, cut 3). Each stage establishes, preserves, or removes exactly one invariant. If a stage touches more than one invariant, split it.

### Artifact 2 — Stage 1, merged, with a checkpoint note

Run the stage 1 brief through an agent of your choice. Review the diff with chapter 04's Done-artifact check and mod-003's review discipline (or, for a first run, mod-001 chapter 04's three failure-mode check). Merge to main.

In the same PR, commit a checkpoint note under `docs/plans/<slug>/checkpoints/stage-1.md`. The note must have the four sections from chapter 06:

- **What was done** — the invariant, in one sentence.
- **What was learned** — decisions made, open questions deferred, gotchas encountered. Three to five bullets. At least one must be a real decision or gotcha, not a template placeholder. If stage 1 produced zero learnings, the stage was trivial and you should pick a harder migration.
- **What's next** — the precondition for stage 2, confirmed satisfied. Any corrections to the plan file (commit the plan correction in the same PR).
- **How to re-enter** — the PR number, the branch, the dashboard or log view a fresh reader would use, any WIP state.

### Artifact 3 — Stage 2, merged, with a checkpoint note

Same as stage 1, with one new requirement: **stage 2's brief must cite the stage-1 checkpoint note by path in its Context package**. A line like `Read docs/plans/<slug>/checkpoints/stage-1.md before touching code; cite the stage-1 invariant in your summary.` This is the handoff discipline from chapter 06 — stage 2 reloads from the repo, not from any prior agent session.

Commit the stage-2 checkpoint under `docs/plans/<slug>/checkpoints/stage-2.md` with the same four sections.

### Write-up

A short write-up (300–500 words) at the bottom of the plan file (or as `docs/plans/<slug>/retrospective.md`) with four sections:

1. **The invariant** — one paragraph. What property of the system you were preserving through the migration and why it would have been expensive to break.
2. **What stage 1's checkpoint changed about stage 2** — specifics. Which decision, question, or gotcha surfaced in stage 1 did the stage-2 brief have to account for? If the answer is "nothing," either stage 1 was too small or the checkpoint was written without discipline.
3. **What a one-shot delegation of this migration would have missed** — a specific, named failure mode. Not "it would have been bad." A sentence like "A one-shot delegation would have cut over writes before the verifier accepted the new format, locking out users who hadn't yet re-authenticated."
4. **What you'd tighten in the plan next time** — one concrete edit, not "more detail."

## Starter guidance

- **Write all three or more stage briefs before running stage 1.** The point of staging is that stage N's brief exists before stage N-1 runs. If you find yourself writing stage 2's brief *after* running stage 1, you have proven the stage 1 cut was wrong — you did not actually know what stage 2 needed.
- **Review the plan file separately from any stage's code.** The plan is its own review surface. Ideally a teammate reads the plan commit before any stage runs; failing that, let the plan sit for 24 hours and re-read it fresh before running stage 1.
- **Keep the stage briefs small.** Chapter 02's reliable-horizon test: each stage should comfortably fit one agent run with headroom. If a stage's brief has ten acceptance-criteria bullets, split the stage.
- **Checkpoint notes are not changelogs.** Resist the urge to list every file changed. The sections in chapter 06 are the filter: decisions, open questions, invariants, gotchas.
- **The handoff citation in stage 2 matters.** A brief that does not read its predecessor's checkpoint is a brief that is not practising the discipline this module exists to teach. Grade yourself honestly on this one.
- **Monitor fan-out.** If stage 1 surfaces work you did not plan for, this is the Exercise 03 moment. Note it on the plan, defer it to the appropriate stage, and continue — do not let the agent absorb it into stage 1.

## Acceptance criteria

Your submission is accepted when all of the following are true:

- The plan file is committed before stage 1 runs. Git history confirms the order.
- The stage cut is by invariant: each stage names one, in a single sentence.
- Two stages are merged to main, each in its own PR, each with its full mod-002 six-part brief visible in the PR description or in the plan file.
- Each merged stage has a checkpoint note under `docs/plans/<slug>/checkpoints/stage-N.md` with all four sections filled in with specific content (not placeholders).
- Stage 2's brief cites stage 1's checkpoint by path.
- The write-up names a specific failure a one-shot delegation would have produced, and a specific edit you'd make to the plan next time.
- The Done artifact for each stage is a real, re-runnable check (a test command and its output, a `grep` and its expected result, a schema-validation step). "It worked" is not a Done artifact.

## Stretch goals

Pick one or more if you have time.

- **Run all stages.** Carry the plan through contract and clean up the old path entirely. This gives you a complete end-to-end migration artifact for Project 101.
- **Deliberately break the handoff.** Run stage 2's brief *without* the citation line to stage 1's checkpoint. Compare the diff and the agent's summary to the citation-enabled version. Record the diff in the retrospective.
- **Measure horizon sanity.** For stage 1 and stage 2, record roughly how many turns the agent took and whether any single turn produced a defect you caught in review. If both stages ran in one or two turns, the stages were well-sized; if either stage took many turns and produced defects, note what size would have been reliable.

## Keep it

The plan plus checkpoints plus retrospective is one of the main portfolio artifacts of the module and feeds directly into Project 101 (`../../../projects/project-101-five-delegated-tasks-portfolio/`) and Project 103 (`../../../projects/project-103-multi-workstream-sprint-with-review-gates/`). Keep the repo accessible; you will reference these files from your portfolio README.
