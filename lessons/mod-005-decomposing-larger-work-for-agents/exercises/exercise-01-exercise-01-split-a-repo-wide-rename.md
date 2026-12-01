# Exercise 01: Split a Repo-Wide Rename

**Role:** AI-Assisted Software Engineer · **Time:** ~3 hours · **Output:** a committed plan file, no code yet

## Goal

Take a real, repo-wide rename — the kind that a single-shot agent run would quietly get middling-right and ship as an unreviewable 400-line diff — and turn it into a staged plan a reviewer could sign off on stage by stage. You are not writing code in this exercise. You are proving you can see the shape of the task *before* you delegate any of it.

Before you start, you should have read chapters [01](../01-when-a-task-is-too-big.md), [03](../03-review-friendly-cuts.md), and [04](../04-staged-plans.md). You will cite the five-field stage shape from chapter 04 directly; if you haven't internalised it, the plan will collapse back into a wish list.

## Pick a rename

A workable candidate has these properties:

- **Live symbol.** A name that is referenced by more than one subsystem — a field on a public type, a function that wraps a widely-used helper, a config key read from multiple callers. Not a private local with two call sites.
- **Non-trivial surface.** A `grep` for the symbol returns call sites across at least three directories and at least two file types (code *and* tests, usually also templates / configs / fixtures / generated clients).
- **Known-safe outcome.** You know what the renamed system should look like. This is not a redesign — it is a rename with a known destination.
- **Reversible in isolation.** You can work in a branch, abandon it, and leave main untouched. This exercise is a planning exercise; the plan may never ship.

Good candidate shapes (pick one from your own repo, adapted):

- Renaming a field on a `User` / `Account` / `Project` type exposed via API and ORM.
- Renaming a configuration key read by both the app and its deploy manifests.
- Renaming an internal library module that is imported across half-a-dozen services in a monorepo.
- Renaming a long-lived environment variable.

Avoid, this time:

- One-file renames. There is no decomposition to practise.
- Renames tangled with a redesign ("while we're at it, change the semantics"). Mod-002's non-goals discipline is what untangles those; this exercise assumes they are already untangled.
- Renames in a repo you cannot run tests in. The plan must name real test commands.

If you are stuck picking, use the `User.name → User.full_name` shape from the chapter-01 "sympathetic rename" case against any backend repo you have write access to.

## Requirements

Your deliverable is a single markdown file, committed to the repo under `docs/plans/<slug>.md` (or your repo's equivalent location). Create the `docs/plans/` directory if it doesn't exist. The file must contain, in order:

### 1. Goal

One sentence. Outcome, not instruction. (Mod-001 chapter 03 shape.)

### 2. Task-wide acceptance

What "the rename is finished" means independently of any stage. Usually one or two bullets:

- The old name is no longer referenced in the codebase except in ways explicitly listed as kept-for-compatibility.
- A named test command passes end-to-end.

### 3. The perimeter

A real list, derived from a real `grep` (or tree-sitter search, or IDE symbol search), of every call site you believe the rename needs to touch. Include file paths and, where it clarifies, line numbers. Mark entries you are uncertain about with a `?` suffix — chapter 01's "unknown unknowns" are real, and the whole point of this section is to make them visible before you cut.

This section is the one that most people skip. Do not skip it. A plan whose perimeter was not drawn is a plan that will discover its perimeter mid-run (chapter 05's shape A), which is the failure this exercise is designed to prevent.

### 4. The stage list

At least three stages, probably four to six. Each stage has the five fields from chapter 04:

- **Stage name** — one short phrase. Name after the invariant, not the files.
- **Invariant established / preserved / removed** — one sentence.
- **Precondition** — the exact prior state the stage requires.
- **Brief** — the full six-part mod-002 brief (Goal, Context package, Constraints, Acceptance criteria, Boundary conditions, Non-goals). Written now, before any stage runs.
- **Done artifact** — the specific, committed thing that proves the stage finished. A test command. A `grep` that returns the expected shape. A new file in a known location.

For renames specifically, the canonical cut is **by caller surface**, with a transitional alias in stage 1:

1. Add the new name as an alias of the old name (both resolve).
2. Migrate call sites, one subsystem per stage, from old to new.
3. Remove the alias.

Adapt the cut to your repo's actual subsystem boundaries. "The API layer" and "the templates" are two subsystems; "the auth module" and "everything else" is not two subsystems.

### 5. Rollback shape

One line per stage. For most stages the answer is "revert the commit"; call out any stage that is not cleanly revertible and explain why.

### 6. Reviewer notes

A short section at the end: who would review each stage, and what one question the reviewer should ask that the stage's Done artifact answers. If you cannot name the reviewer *or* the question, the cut is not yet right.

## Starter guidance

- **Draw the perimeter first.** Run the grep. Copy the output in. This is the single hardest step and the one that uncovers most unknown-unknowns. If the grep is enormous (hundreds of hits), narrow the scope of the rename or pick a smaller candidate — a plan over an un-surveyed perimeter is wish-casting.
- **The alias is load-bearing.** Chapter 03's "by invariant" cut applies to a rename as well as to a migration. Stage 1's invariant is usually "both names resolve"; the final stage's invariant removed is "the old name no longer resolves." Everything in between is review-sized caller migration.
- **Name after the invariant, not the files.** `migrate-api-callers` is a better name than `edit-serializers`. Six months from now you will read the plan and need to remember what each stage *established*, not which files it touched.
- **Non-goals matter even in plans.** Each stage's brief should include a Non-goals line that explicitly forbids editing call sites outside the stage's listed files. Without it, chapter 05's shape B (drive-by cleanup) will shred your stage boundaries.
- **The plan is a diff.** Commit the plan file as its own PR. Have a teammate (or future-you, 24 hours later) review the plan before you run stage 1. A bad decomposition caught at plan review is cheap; caught at stage three it is a weekend.

## Acceptance criteria

Your submission is accepted when all of the following are true:

- The plan file is committed at `docs/plans/<slug>.md` (or the repo's equivalent location).
- The perimeter section cites a real `grep` (or equivalent) output, with at least three subsystems represented and with any uncertain entries marked.
- There are at least three stages, each with all five of chapter 04's fields filled in. The briefs are the full mod-002 six-part shape, not stubs.
- Every stage passes the one-stage-only test from chapter 03: accepting this stage and shipping nothing else leaves the system in a valid, deployable state.
- Rollback is specified per stage; any irreversibility is called out.
- Reviewer notes name the reviewer and the question for each stage.
- The plan does not touch any code. This exercise is plan-only.

## Stretch goals

Pick one or more if you have time; each exercises a specific muscle.

- **Plan-review pass.** Hand the plan to a teammate who has not seen the task. Ask them: "which stage would you refuse to review, and why?" Record their answer at the bottom of the plan file as a `reviewer-feedback` appendix. If their answer invalidates a cut, revise the plan.
- **Run stage 1 only.** Execute stage 1, write the checkpoint note (chapter 06), and commit. Stop. Do not run stages 2+. This proves the plan's handoff artifact works and gives you an artifact for Exercise 02.
- **Horizon sanity check.** Estimate, from chapter 02's heuristics, how long each stage would take an agent vs. how long it would take you. Mark any stage whose estimate exceeds the agent's reliable horizon as "needs further splitting" and revise.

## Keep it

Save the plan file in the repo. You will reference its structure in Exercise 02 (which asks you to produce the same shape for a migration) and Exercise 03 (which asks you to re-plan when a stage surfaces fan-out). Project 101 and Project 103 both expect at least one staged-plan artifact in the portfolio; this is a candidate.
