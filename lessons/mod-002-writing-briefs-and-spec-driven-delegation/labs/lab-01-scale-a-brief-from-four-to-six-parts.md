# Lab 01 — Scale a Brief from Four Parts to Six Parts

> **Module:** mod-002-writing-briefs-and-spec-driven-delegation · **Duration:** ~45 minutes · **Format:** guided walkthrough with worked expectations at every step

## Objective

Take a provided four-part brief for a plausibly multi-file change, and scale it into the six-part shape from [chapter 01](../01-scaling-the-brief.md) by adding **Boundary conditions** and **Non-goals** (and renaming Context → Context package, Done → Acceptance criteria). You will not invent a task from scratch, and you will not evaluate failure modes — this lab is pure mechanical practice of the scaling move so that when you hit a real multi-file brief in Exercise 01, the rename-and-extend step is already automatic.

This lab is distinct from the module's exercises:

- [Exercise 01](../exercises/exercise-01-exercise-01-brief-three-genres.md) asks you to translate *real* source documents of three genres end-to-end. This lab gives you the brief fully drafted; the only move is scaling.
- [Exercise 02](../exercises/exercise-02-exercise-02-triage-five-weak-briefs.md) is diagnosis-first (which of the five failure modes does this brief have?). This lab assumes the four-part brief is otherwise sound and focuses on the shape change.

## Prerequisites

- Chapter 01 read, especially §"The six-part brief, when you need it" and the "Three brief sizes, same shape" worked examples.
- A scratch directory to save files into. The lab does not require a real codebase — all paths are illustrative.

## Starting brief

Paste this into a new file `lab-01-before.md` in your scratch directory. Do not edit it yet.

```markdown
# Brief: Add a `GET /api/exports/{id}` status endpoint

**Goal:** Expose a status endpoint for existing CSV export jobs so callers that
previously received a `job_id` from `POST /api/exports` can poll for progress.

**Context:** New route under `api/routes/exports.py`. Follow the shape of the
existing `POST /api/exports` handler in the same file. Jobs are tracked in the
`jobs` table via `app/models/job.py` — status lives on the row.

**Constraints:** No new dependencies. Reuse the `@require_user` decorator from
`api/auth.py`. Response shape must match the enqueue response:
`{"job_id": "...", "status": "..."}`.

**Done:** `GET /api/exports/{id}` returns the current status for a job the
caller owns. A new test file `tests/api/test_exports_status.py` covers the
happy path. `pytest tests/api/test_exports_status.py -v` passes.
```

Read it once. Notice that it is a *reasonable* four-part brief. It would not fail the mod-001 one-minute test. The point of this lab is that reasonable-and-four-part is the floor, not the ceiling, as soon as the task has edges.

## Steps

### Step 1 — Rename the two sections (2 min)

In a new file `lab-01-after.md`, copy the brief but rename the headings:

- `**Context:**` → `**Context package:**`
- `**Done:**` → `**Acceptance criteria:**`

Keep the content under each heading identical for now. The renames are the signal to the reader (and to future-you) that these sections are about to carry more weight.

**Checkpoint:** Open both files side by side. Four headings in `before`, four in `after`, two of them renamed. No content changes yet. If the content changed, you jumped ahead — rewind and do the rename only.

### Step 2 — List the boundary conditions out loud (5 min)

Before writing anything, verbally (or in a comment block in `lab-01-after.md`) answer the two prompts from chapter 01 §"Boundary conditions pay for themselves":

1. *What inputs would a malicious or careless caller send?*
2. *What states must this code never leave the system in?*

For this task, you should produce at least three answers across the two prompts. Examples of the altitude we're aiming at (do not copy these — generate your own first, then compare):

- Request for a `job_id` that doesn't exist.
- Request for a `job_id` the caller does not own.
- A job row whose `status` column is `NULL` (partial write from a prior incident).
- Concurrent polls hitting the handler while the worker is updating the row.

**Checkpoint:** You have a bullet list of three or more plausible edge cases. If every bullet reads as "the happy path but faster," you have not pushed hard enough on the second prompt — states-the-system-must-never-reach is usually where the sharp ones hide.

### Step 3 — Add the Boundary conditions section (8 min)

Convert the bullet list from step 2 into a `**Boundary conditions:**` section in `lab-01-after.md`, placed *after* `Acceptance criteria`. Each bullet should name (a) the triggering input or state, and (b) the required behavior. Chapter 01's worked rate-limit brief is the reference shape.

Example of the altitude:

```markdown
**Boundary conditions:**
- An unknown `job_id` returns 404, not 500.
- A `job_id` owned by another user returns 404, not 403 — do not leak
  ownership to callers.
- If the job row's `status` column is `NULL` (ghost rows from pre-2026-11
  incident), treat it as `"unknown"` and log at WARNING.
- Two rapid polls from the same caller must both succeed — no implicit
  per-caller lock.
```

Your bullets will differ based on what you produced in step 2. The shape — triggering condition, required behavior, no prose — is what's non-negotiable.

**Checkpoint:** Every bullet is a sentence that a reviewer could check against the running code (not against the diff). If a bullet reads like a Constraint ("don't do X"), move it to Constraints. If it reads like an acceptance test, move it to Acceptance criteria. Boundary conditions describe behavior the running code must exhibit.

### Step 4 — List the tempting-but-excluded work (5 min)

Now the Non-goals pass. Chapter 01 §"Non-goals are load-bearing" names three categories; use them as prompts:

1. Work that would be reasonable to do *eventually* but should not happen in this diff.
2. Work that looks like it belongs in this task from a distance but doesn't.
3. Helpfulness the agent might volunteer — refactors, drive-by fixes, "while I was in there" cleanups.

Produce at least three candidate non-goals. Chapter 01's worked rate-limit brief has five; three is the floor for a task this size.

**Checkpoint:** None of your candidate non-goals describe required work. If a bullet says "do X later," the "later" has to be outside this task's scope. If it describes the absence of work, it's a non-goal.

### Step 5 — Add the Non-goals section (5 min)

Add a `**Non-goals:**` section at the end of `lab-01-after.md`. Each bullet is one line: no justification, no "because," just the excluded work.

Example of the altitude:

```markdown
**Non-goals:**
- No cancellation endpoint (`DELETE /api/exports/{id}`) in this task.
- No admin/view-all endpoint; callers see only their own jobs.
- No change to `POST /api/exports` or the worker in `workers/`.
- No change to the shape of the `jobs` table.
- No rate-limiting (that is handled at the gateway, per the context pack).
```

Your bullets will differ. The shape — one line each, describing the absence of work — is what matters.

**Checkpoint:** Every bullet in Non-goals describes something a reasonably helpful agent *might* do that you want it not to. If every bullet is something no agent would ever do unprompted (e.g., "don't delete the database"), you have not pushed on category 3 (helpfulness-driven creep) hard enough.

### Step 6 — Audit the Context package (10 min)

Now that Boundary conditions and Non-goals exist, re-read Context package. Two things usually need to move:

1. **Content that reads as a constraint should move to Constraints.** "Follow the shape of the existing `POST /api/exports` handler" is a convention pointer (fine in Context package). "No new dependencies" is a constraint (should already be under Constraints — confirm).
2. **Content that reads as an invariant should move to Boundary conditions.** "Jobs are tracked in `app/models/job.py`" is Context. "A job's status must always be one of {queued, running, done, failed}" would be a Boundary condition — add it if it belongs, leave the Context section free of behavior claims.

Add two bullets to Context package naming in-repo prior art the agent should mirror. At least one must be a file path. Example altitude:

```markdown
**Context package:**
- Route handler lives in `api/routes/exports.py` (same file as the existing
  `POST`). Follow the shape of `api/routes/reports.py::get_report_status`
  for status-poll handlers — identical response shape to this task.
- Jobs model: `app/models/job.py`. Ownership check pattern: see
  `api/routes/reports.py` line ~140, where `require_user` plus a
  `job.user_id == request.user.id` check is already written.
- Test fixture setup for job rows: `tests/conftest.py::fixtures/job_factory`.
```

**Checkpoint:** Context package names files, not concepts. "The jobs module" is a concept; `app/models/job.py` is a file. If any bullet in Context package does not name a file path or a repo-wide convention, rewrite it.

### Step 7 — Final read-through against chapter 01's test (10 min)

Chapter 01 §"When to collapse back to four parts" says you should keep the six-part shape when Boundary conditions and Non-goals each have *something real to say*. Read `lab-01-after.md` end to end and confirm:

- Boundary conditions has at least two non-trivial bullets.
- Non-goals has at least two bullets that describe absent work the agent might otherwise do.
- Every section is doing a *different* job (Constraints checked against diff, Boundary conditions checked against behavior, Non-goals describing absence).
- If any section would fail the "is there anything real to say" test, remove that section and collapse that heading — do not keep an empty heading.

Save `lab-01-after.md`. Keep `lab-01-before.md` unchanged — you will diff them in the final checkpoint.

## Expected output

A `lab-01-before.md` (the four-part brief, unchanged) and a `lab-01-after.md` (the six-part version) in your scratch directory. The after-file should have, in order:

1. `**Goal:**` — identical to before (one sentence, outcome not instruction).
2. `**Context package:**` — renamed from Context, extended with at least two file-path pointers to in-repo prior art.
3. `**Constraints:**` — content from before, with any mis-filed behavior claims moved out.
4. `**Acceptance criteria:**` — renamed from Done, content otherwise unchanged.
5. `**Boundary conditions:**` — new section, at least three bullets, each naming a triggering condition and required behavior.
6. `**Non-goals:**` — new section, at least three bullets, each describing absent work.

`diff lab-01-before.md lab-01-after.md` should show two renames, two added sections, and a modest expansion of Context package. It should *not* show large changes to Goal, Constraints, or Acceptance criteria — this lab is about scaling the shape, not rewriting the content.

## Final checkpoint

Answer out loud (or in a one-line comment at the bottom of `lab-01-after.md`):

1. Which single bullet in my Boundary conditions would most obviously have caused a review round-trip if it had been missing?
2. Which single bullet in my Non-goals would most obviously have ballooned the diff if it had been missing?
3. If a teammate read only the after-version, would they be able to point at the three files that would change?

If you can answer all three without re-opening the brief, the scaling move is working. If you had to re-open it, read chapter 01 §"Three brief sizes, same shape" once more and try step 7 again — the audit step is the one that compounds.

## Why this works

Scaling a brief is not a creative act; it is a mechanical shape change plus two short generative steps (the two Boundary-condition prompts and the three Non-goal prompts). Doing the move on a provided brief first — with the content already decided — isolates the shape change from the content judgment. By the time you need to write a six-part brief for a real multi-file feature in Exercise 01, the rename-and-extend step takes seconds and you spend your energy on the task, not the skeleton.
