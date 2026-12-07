# Lab 02 — Critique a Staged Plan: Apply the One-Stage-Only Test

> **Module:** mod-005-decomposing-larger-work-for-agents · **Duration:** ~45 minutes · **Format:** guided critique drill with worked expectations

## Objective

Take a supplied four-stage plan — the kind an agent would happily generate from a one-paragraph prompt — and critique it stage by stage using chapter 03's **one-stage-only test** and its four anti-patterns. For each stage, decide whether it would pass review on its own, name the specific anti-pattern (if any) that it fires, and produce a corrected cut.

This lab isolates the **cut quality** move: the thing that happens between "I've decided to decompose" and "I have a plan I can actually run." Exercise 01 has you cut a real rename in a real repo; this lab is where you learn to look at a plan someone else wrote — including a plan an agent wrote for you — and tell a reviewer-friendly cut from a code-generation-friendly one, without needing to know the repo.

The failure this lab closes is the one that costs the most review time: a plan that *looks* staged (four stage headings, five bullet points per stage, a confident tone) but whose stages are not actually independently reviewable. Those plans get approved at plan review, shipped stage by stage, and discover at stage 3 that stage 1 was dead code and stage 2 broke the test suite silently. The critique skill is what catches the collapse before stage 1 runs.

This lab is distinct from the module's exercises:

- [Exercise 01](../exercises/exercise-01-exercise-01-split-a-repo-wide-rename.md) and [Exercise 02](../exercises/exercise-02-exercise-02-stage-a-migration.md) have you *write* plans for real tasks. This lab has you *critique* a supplied plan — no real repo involved, no new plan produced, just the reviewer-side pass that chapter 03's one-stage-only test is designed to carry out.
- [Lab 01](lab-01-triage-candidate-tasks.md) was about deciding *whether* to plan. This one is about deciding whether a plan is cut correctly.

## Prerequisites

- [Chapter 03 — Cut for the Reviewer, Not for the Generator](../03-review-friendly-cuts.md) read, especially §"Code-generation-friendly cuts (the trap)", §"Review-friendly cuts", the three cuts, §"Four anti-patterns", and §"A diagnostic: the one-stage-only test".
- [Chapter 04 — Staged Plans](../04-staged-plans.md) skimmed for the five-field stage shape — you will reference it when you write the correction.
- A scratch directory for your critique.

## Starting artifacts

Create `lab-02-plan.md` in your scratch directory and paste the plan below exactly as written. Do **not** fix it as you read. Create a second file `lab-02-critique.md` for your notes.

```markdown
# Plan: add tenant-scoped audit logging

**Goal:** Add an append-only audit log of security-relevant events
(logins, permission changes, billing changes) scoped per tenant,
surfaced to tenant admins through a new admin page.

**Task-wide acceptance:** Every security-relevant event writes exactly
one row to the audit log; tenant admins can list and filter their own
tenant's events; nothing in the audit code path blocks the primary
action if the audit write itself fails.

## Stage 1 — scaffolding

Add the new `audit/` package with the `AuditEvent` model, the
`AuditWriter` interface (writer stub), the `AuditReader` query
builder stub, and the admin-page React component skeleton. No wiring
to any existing code yet. New files only.

**Done:** files exist, `tsc` passes, `pytest` passes.

## Stage 2 — backend

Wire the audit writer into every security-relevant code path:
`auth/login.py`, `auth/password_reset.py`, `permissions/grant.py`,
`permissions/revoke.py`, `billing/subscribe.py`, `billing/cancel.py`.
Implement the `AuditReader` query. Add the `/api/tenants/:id/audit`
endpoint.

**Done:** the six call sites emit events; the endpoint returns rows.

## Stage 3 — frontend

Flesh out the admin page component. Call the new endpoint. Add
filtering by event type and by date range. Add pagination.

**Done:** the page renders real events and the filters work.

## Stage 4 — tests and polish

Add unit tests for the writer, reader, and endpoint. Add a Playwright
test for the admin page. Fix any lint warnings introduced by stages
1–3. Update the architecture doc.

**Done:** all tests green; `pnpm lint` clean; `docs/architecture.md`
updated.
```

Read the whole plan once end to end before you begin. You should feel the pull to "this looks reasonable"; chapter 03's whole point is that reasonable-looking plans fail the one-stage-only test with surprising frequency.

## Steps

### Step 1 — Apply the one-stage-only test to every stage (10 min)

Chapter 03 §"A diagnostic: the one-stage-only test" phrases the test this way:

> If I accept this stage and never ship the next one, is the system in a valid, review-passing, deployable state?

For each of stages 1–4, answer **yes** or **no**, then write one sentence naming the specific thing that makes it yes or no. Do not propose a fix yet. Keep the step mechanical.

**Checkpoint:** You should have at least two "no" answers. If every stage passes, reread §"Code-generation-friendly cuts (the trap)" — the plan is specifically constructed to trip the one-stage-only test in at least three places. If every stage fails, you may be applying the test too harshly — "the system is in a valid state" tolerates feature-absent as long as behaviour is unchanged.

### Step 2 — Name the anti-pattern on each failing stage (10 min)

Chapter 03 §"Four anti-patterns" names four shapes:

- **Horizontal-first** (test-first-separately) — tests in one stage, code in another, each individually trivial.
- **Scaffolding-and-polish** — the skeleton in stage 1 is dead code until stage 2 does the real work.
- **Monolithic rewrite in two halves** — a big change split along "first half, then second half," where neither half is independently meaningful.
- **Parallel-first** — all stages fan out in parallel and are merged later; only valid as a mod-006 pattern when stages are truly independent.

For every "no" stage from step 1, name the specific anti-pattern (or `none` if the stage fails for a different reason the four names don't fit — be explicit). If a stage fires more than one anti-pattern, name both.

**Checkpoint:** At least one stage should fire **scaffolding-and-polish** and at least one should fire **horizontal-first**. If neither of those names feels right, the chapter-03 taxonomy is not yet loaded; reread §"Four anti-patterns" before moving on.

### Step 3 — Pick a different cut, by name (10 min)

Chapter 03 §"How to pick which cut" gives a selector:

- Work spans **owners** → **by subsystem**.
- Work spans **deploy / rollback boundaries** → **by layer**.
- Work is a **migration or refactor** → **by invariant**.

The task in this plan is a cross-cutting new feature (audit log) across the auth, permissions, billing, and admin-frontend subsystems. Two cuts are defensible: **by subsystem** (chapter 03 cut 1, worked through for almost this scenario) and **by layer** (cut 2, since the writer-reader-UI axis also forms a clean layer stack). Pick one and name it at the top of your critique. Record one sentence on why that cut makes more sense than the other.

**Checkpoint:** If you picked something other than subsystem or layer, defend it in a sentence. "By invariant" is wrong here (this is not a migration); "mix of cuts" is a smell (chapter 03 warns against multi-cut stages).

### Step 4 — Write the corrected stage list (10 min)

Draft a new three-to-five-stage list using the cut you picked. For each stage, write only the first two of chapter 04's five fields:

- **Stage name** — one short phrase. Name after the invariant established, not after the files touched.
- **Invariant established / preserved / removed** — one sentence.

You are not writing the full briefs; that is Exercise 01's work. The point is to show that the cut produces stages that pass the one-stage-only test, named by what they *do*, not by which half of the stack they live in.

**Checkpoint:** Apply the one-stage-only test to your own stage list. If any of your new stages fails it, re-cut before the next step. The audit log's canonical cut is three stages: writer first (as its own subsystem, the admin page calls nothing), then auth+permissions+billing call sites wired to the writer (one stage each or one stage grouping all three, depending on review appetite), then the admin page wired to the reader. Tests live inside the stage that introduces the behaviour being tested.

### Step 5 — Compare against the worked critique (5 min)

Open the "Worked critique" section below only after step 4. Compare stage by stage.

For any disagreement, decide — before changing your critique — whether yours is a defensible call. Stages 1 and 4 of the original plan are the two canonical anti-patterns and should match closely; stages 2 and 3 are the ones with the most defensible reader-latitude.

## Worked critique

Do not read this until you have finished step 4.

### Stage 1 — scaffolding

**One-stage-only:** **No.** The stage ships files that are dead code. Nothing exercises the writer, nothing serves the endpoint, nothing renders the component. A reviewer has no behaviour to check.

**Anti-pattern:** **Scaffolding-and-polish.** Chapter 03's §"Four anti-patterns" names this exactly: "The skeleton has no behavior to review and is dead code until stage 2. Fold the skeleton into the stage that makes it do something."

### Stage 2 — backend

**One-stage-only:** **Marginal.** The stage ships the writer, wires six call sites, implements the reader, and adds the endpoint. In isolation the system does log events and serve them — that is technically shippable — but the stage's own blast radius is too wide: six call sites across three subsystems (auth, permissions, billing), each owned by different reviewers, folded into one diff. The one-stage-only test passes; chapter 03 cut 1's "one subsystem per stage" principle fails.

**Anti-pattern:** Not one of the four by name, but the "wide-surface stage" shape that chapter 03 §"Review-friendly cuts" warns against ("one subsystem, one layer, one invariant per stage"). Split by subsystem.

### Stage 3 — frontend

**One-stage-only:** **Yes, conditionally.** If stage 2 shipped, the admin page is a straightforward frontend addition, independently reviewable by the frontend owner. The condition is why this is the healthiest stage in the original plan.

**Anti-pattern:** None.

### Stage 4 — tests and polish

**One-stage-only:** **No.** Chapter 03 §"Four anti-patterns" names the first anti-pattern exactly: "I'll do the tests in stage one and the code in stage two." The reverse — code in stages 1–3, tests in stage 4 — is the same shape, and worse: the preceding stages shipped untested, so the tests in stage 4 were written against the code, not against the behaviour (the mod-003 test-gaming failure mode, scaled up).

**Anti-pattern:** **Horizontal-first.** Also "scope creep as a stage" — grouping lint fixes and a doc update with test addition is a smell; neither belongs in a "polish" stage when the stages they polish are already supposed to be complete.

### A reasonable corrected cut (by subsystem)

1. **`audit-writer-and-reader`** — The audit subsystem itself exists as a working unit with its own tests. Invariant established: *an append-only audit log can be written to and queried, in isolation*. No existing code calls it yet.
2. **`auth-emits-audit-events`** — Login and password-reset emit audit events to the writer. Invariant established: *auth events are recorded for every tenant*.
3. **`permissions-emits-audit-events`** — Grant and revoke emit audit events. Invariant established: *permission changes are recorded for every tenant*.
4. **`billing-emits-audit-events`** — Subscribe and cancel emit audit events. Invariant established: *billing changes are recorded for every tenant*.
5. **`admin-reads-audit-events`** — Admin page lists and filters audit events via the new endpoint. Invariant established: *tenant admins can observe their own audit log*.

Each stage is one subsystem's addition. Each stage ships with the tests for the behaviour it introduces, not a separate "tests" stage. Each stage is reviewable by the subsystem owner. Each stage is independently deployable: if stage 3 never ships, auth is still logging, which is still useful. The one-stage-only test passes for every stage. Stages 2–4 could run in a different order (or partially in parallel in a mod-006 world) because they share only the writer contract, which stage 1 established.

An alternate reasonable cut is **by layer**: writer (stage 1), readers and endpoint (stage 2), callers across the three subsystems (stage 3 — or three stages if you'd rather), admin UI (stage 4). The layer cut is tidier for deploy safety; the subsystem cut is tidier for review ownership. Either is defensible. What is not defensible is the original plan's cut.

## Expected output

A `lab-02-critique.md` file with:

- A table or short section covering stages 1–4 of the original plan, each with its one-stage-only verdict (yes/no), its named anti-pattern (if any), and one sentence of justification.
- A named cut (by subsystem or by layer) for the rewrite, with one sentence on why.
- A corrected stage list with three to five entries, each with a stage name and a one-sentence invariant.

Keep the whole file under one page. The critique's compactness is the point — you are proving the one-stage-only test can be applied quickly, not writing an essay.

## Final checkpoint

Answer at the bottom of `lab-02-critique.md`:

1. If you were asked to review only the original plan (no rewriting), what single revision request would do the most to unblock stage 1? ("Delete stage 1; fold its contents into the stages that use them" is the shape of a good answer.)
2. In your own past delegations, have you written a plan whose stage 1 was "scaffolding" or whose last stage was "tests and polish"? If yes, which one of the chapter-03 cuts would have produced a better shape?

If you can answer both without reopening the chapter, the one-stage-only reflex is wiring. If you had to reopen, reread chapter 03 §"A diagnostic: the one-stage-only test" and redo step 1 against the original plan — that is the step everything else in this lab turns on.

## Why this works

Agents generate plans eagerly and produce exactly the plan in `lab-02-plan.md` — scaffolding first, feature next, frontend after, tests last — more often than not. Each stage looks clean in isolation; the problem is the sequence. The one-stage-only test is the single diagnostic that catches the whole class in under a minute. Practising it on a supplied, deliberately-flawed plan builds the "reviewer eye" chapter 03 is trying to train, before you are attached to a plan you wrote yourself and have to be honest about redoing. The habit lands in Exercises 01 and 02 as "I apply the one-stage-only test to my own plan before I commit it," which is cheaper by two orders of magnitude than discovering the failure at stage three review.
