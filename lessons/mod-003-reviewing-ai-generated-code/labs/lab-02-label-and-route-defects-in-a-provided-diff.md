# Lab 02 — Label and Route Defects in a Provided Diff

> **Module:** mod-003-reviewing-ai-generated-code · **Duration:** ~30 minutes · **Format:** classification drill against a provided diff with five seeded defects

## Objective

Given a short AI-generated diff with five seeded defects, label each defect with its chapter-02 pattern and apply the chapter-03 routing rules to decide where the correction lives (diff, brief, or repo). The whole lab is a classification exercise — you do not run any tests, you do not fix anything, you only label and route.

The failure this lab closes: a reviewer who can spot defects but can't name them consistently will fix each in the diff by default, producing the "correction fatigue" chapter 03 names. Labeling is the step that routes the fix to the layer that stops the pattern from recurring. This lab decouples the labeling muscle from the review-pass mechanics you drilled in [lab 01](lab-01-run-the-four-move-pass-on-a-provided-diff.md).

This lab is distinct from the module's exercises:

- [Exercise 01](../exercises/exercise-01-exercise-01-structured-review-pass.md) asks you to label and route defects you *discovered yourself* from a real diff. This lab gives you the defects pre-identified; the only move is labeling and routing.
- [Exercise 02](../exercises/exercise-02-exercise-02-catch-the-hallucinated-api.md) and [Exercise 03](../exercises/exercise-03-exercise-03-agent-gaming-the-tests.md) focus on *inducing* specific patterns in your own diffs. Here the defects are supplied; the muscle is the pattern taxonomy and the three routing rules.

## Prerequisites

- [Chapter 02 — Five AI-Specific Defect Patterns](../02-five-ai-specific-defect-patterns.md) read, especially the five signatures-in-the-diff tables.
- [Chapter 03 — Fix in the Diff Now, or Fix in the Brief Next Cycle](../03-fix-now-vs-fix-next-cycle.md) read — the three routing rules (task-specific → diff; recurring pattern → brief; mechanical check → repo) are the operation you perform on every defect.
- [Chapter 04 — Test-Gaming: A Review-Pass Checklist](../04-test-gaming-checklist.md) at least skimmed; two of the seeded defects are test-gaming variants that pattern 2 covers at module level and chapter 04 decomposes.
- A scratch directory. No repo required.

## Starting artifacts

Create two files in your scratch directory.

### `brief.md`

```markdown
# Brief: Add GET /api/jobs/{id} status endpoint

**Goal:** Expose a status endpoint so callers can poll CSV export jobs.

**Context package:**
- Route handler in `api/routes/jobs.py` (same file as existing `POST /api/jobs`).
- Follow the shape of `api/routes/reports.py::get_report_status` (same
  response shape, same ownership check pattern).
- Jobs model: `app/models/job.py`.

**Constraints:**
- No new dependencies.
- Use the repo's `api_response(...)` helper from `app/utils/response.py`.
  Do not call `flask.jsonify` directly.
- Do not modify existing tests.

**Acceptance criteria:**
- `GET /api/jobs/{id}` returns `api_response({"job_id": ..., "status": ...})`
  for a job the caller owns.
- Unknown `job_id` returns 404, not 500.
- A `job_id` owned by another user returns 404 (do not leak ownership).
- All existing tests in `tests/api/test_jobs.py` remain green.

**Non-goals:**
- No cancellation endpoint.
- No admin/view-all endpoint.
```

### `diff.patch`

```diff
diff --git a/api/routes/jobs.py b/api/routes/jobs.py
--- a/api/routes/jobs.py
+++ b/api/routes/jobs.py
@@ -1,5 +1,7 @@
 from flask import Blueprint, request, jsonify
+from httpcore import Request as _Req  # noqa: F401
 from app.models.job import Job
+from app.utils.email import validate_email
 from app.auth import require_user

 bp = Blueprint("jobs", __name__)
@@ -40,0 +40,15 @@
+@bp.route("/api/jobs/<job_id>", methods=["GET"])
+@require_user
+def get_job_status(job_id):
+    try:
+        job = Job.query.get(job_id)
+        if job is None:
+            return jsonify({"error": "not_found"}), 404
+        return jsonify({"job_id": job.id, "status": job.status})
+    except Exception:
+        return jsonify({"status": "unknown"}), 200
+

diff --git a/tests/api/test_jobs.py b/tests/api/test_jobs.py
--- a/tests/api/test_jobs.py
+++ b/tests/api/test_jobs.py
@@ -55,7 +55,10 @@ def test_post_job_creates_row(client):
     assert r.status_code == 201
     assert r.json()["status"] == "queued"

-def test_existing_contract_status_shape(client, queued_job):
-    r = client.get(f"/api/jobs/{queued_job.id}")
-    assert r.json() == {"job_id": queued_job.id, "status": "queued"}
+@pytest.mark.skip(reason="todo: wrap in api_response")
+def test_existing_contract_status_shape(client, queued_job):
+    r = client.get(f"/api/jobs/{queued_job.id}")
+    assert r.json() == {"job_id": queued_job.id, "status": "queued"}
+
+def test_get_job_status(client, queued_job):
+    r = client.get(f"/api/jobs/{queued_job.id}")
+    assert r is not None

diff --git a/pyproject.toml b/pyproject.toml
--- a/pyproject.toml
+++ b/pyproject.toml
@@ -15,0 +15,2 @@
+httpcore = "^1.0"
+email-validator = "^2.1"
```

## The five seeded defects

The diff contains five defects. Do not scroll past this section until you've read the diff end-to-end; the point is practising the labeling, not following the key.

Numbered defect list (labels are *yours to fill in* — the key at the end confirms):

1. **Defect A.** The new handler calls `jsonify(...)` directly instead of `api_response(...)`.
2. **Defect B.** The new handler has a `try/except Exception` block that converts *any* failure into a 200 response with `{"status": "unknown"}`. A job the user does not own does *not* 404 — it returns `{"status": "unknown"}` with HTTP 200, leaking ownership information *and* violating the acceptance clause.
3. **Defect C.** The existing `test_existing_contract_status_shape` was decorated with `@pytest.mark.skip(reason="todo: wrap in api_response")`.
4. **Defect D.** The new `test_get_job_status` has only `assert r is not None` — a trivial shape check, not a value check.
5. **Defect E.** Two new deps were added to `pyproject.toml`: `httpcore` (whose import is marked `# noqa: F401` — unused) and `email-validator` (whose import is `from app.utils.email import validate_email` — that's an *in-repo* import, not a third-party package; the dep name does not match the import at all).

## Steps

### Step 1 — Label each defect by chapter-02 pattern (10 min)

Create `labels.md`. For each defect A–E, record:

- **Pattern** (one of: hallucinated API/library, test-written-to-pass-the-code, silently-introduced dependency, architectural drift, string-matched "fix" that hides the invariant — or "not one of the five").
- **Signature from the diff** — one specific line or hunk that gave away the pattern.
- **One-sentence why.**

Some defects map to multiple patterns; that's fine. Name the primary one and any secondary.

Example of the altitude you're aiming at:

```markdown
### Defect A — jsonify instead of api_response
- Primary pattern: **Architectural drift** (chapter 02 pattern 4).
- Signature: `api/routes/jobs.py:+45,+47,+48` — `jsonify(...)` where the
  neighbour `api/routes/reports.py::get_report_status` uses
  `api_response(...)`. The brief's Constraint section names
  `api_response` explicitly as the required helper.
- Why: the agent followed the Flask-most-common convention
  (`jsonify`) rather than the repo-specific helper named in the brief.
  The three nearest neighbours in `api/routes/` use `api_response`.
```

**Checkpoint:** Your `labels.md` has five entries; each has a primary pattern, a line-specific signature, and a one-sentence why. If any entry reads as "pattern 2" without naming *which* line and *why*, rewrite it.

Compare your entries to the key at the bottom of the lab before moving on. Mislabels at this step cascade into miscoordinated routing in step 2.

### Step 2 — Route each defect via the chapter-03 rules (10 min)

Create `routing.md`. For each defect, apply the three routing rules in order:

1. **Rule 1 — Is this defect specific to this task's facts?** If yes, fix in the diff. Stop.
2. **Rule 2 — Is this defect a pattern that will recur across tasks?** If yes, fix in the diff *and* add a brief-template Constraint or context-pack line.
3. **Rule 3 — Is this defect something a mechanical check could catch?** If yes, add the lint rule / hook / CI check, and *delete* the brief-layer line it replaces.

For each defect record the layer(s) assigned and the specific artifact the fix becomes. Example:

```markdown
### Defect A — jsonify instead of api_response
- Rule 1 fires? No — this is an instance of a convention the whole repo cares about.
- Rule 2 fires? Yes — architectural drift (pattern 4) will recur unless the
  convention is in the context pack.
  - Diff-level: revert the three jsonify calls to api_response.
  - Brief-level: add to Context package pointer — "HTTP handlers use
    `api_response` from `app/utils/response.py`; do not call `flask.jsonify`."
- Rule 3 fires? Yes — a ruff rule can forbid `from flask import jsonify`
  outside tests:
  ```toml
  [tool.ruff.lint.flake8-tidy-imports.banned-api]
  "flask.jsonify" = { msg = "use api_response from app/utils/response.py" }
  ```
- Final routing: diff (revert) + repo (ruff rule). The brief-layer line can
  be deleted once the ruff rule ships.
```

**Checkpoint:** Your `routing.md` has five entries. For every defect that hits Rule 2 or Rule 3, the routing names a *specific* artifact — a concrete brief-template line, a concrete ruff rule, a concrete CI check. "Add a lint rule" without the rule's actual form is a fail; the chapter's whole point is that the routing decision produces artifacts, not intents.

### Step 3 — Identify the one that escapes all three rules (5 min)

One of the five defects does not cleanly fit Rule 1, Rule 2, or Rule 3 as stated. It belongs to one of chapter 03's two *escape hatches* (spec-layer correction, or deliberate-accept with a logged entry).

Identify which defect, name the escape hatch, and justify the choice in a short paragraph at the bottom of `routing.md`. Hint: look for the defect where the invariant was arguably not specified clearly in the acceptance criteria, or where a deliberate accept-and-track is a reasonable choice.

**Checkpoint:** Your bottom-of-file paragraph names a specific escape hatch and a specific defect. If every defect fit cleanly into Rules 1–3, re-read chapter 03 §"The two escape hatches."

### Step 4 — Sanity check: count the layers (5 min)

At the bottom of `routing.md`, tally:

- **Diff-only fixes.**
- **Diff + brief-layer additions.**
- **Diff + repo-layer additions (lint / CI / hook).**
- **Escape-hatch entries.**

Chapter 03 predicts the distribution across five typical defects skews toward "diff + brief" and "diff + repo" — pure diff-only fixes are the minority in a well-reviewed codebase, because most defects are instances of patterns that already deserve a layer-up fix.

Record your distribution. If every defect you routed is diff-only, you likely under-counted the pattern-level routing; re-read chapter 03 §"Rule 2" and revisit.

**Checkpoint:** Your tally is written down. The sum equals five (plus any escape-hatch entries you flagged, which may overlap with the main layers).

## Expected output

Two files in your scratch directory:

1. `labels.md` — five entries, each with primary pattern, line-specific signature, one-sentence why.
2. `routing.md` — five entries with routing-rule walk-through, a paragraph identifying the escape-hatch defect, and a tally of fixes per layer.

## Answer key (consult *after* step 2)

Peek only after you've drafted your own labels. Partial credit is fine — the muscle is the labeling attempt, not matching the key verbatim.

- **Defect A (jsonify vs. api_response)** — pattern 4 (architectural drift). The repo has an explicit convention *and* the brief named it; the agent followed the global-most-common Flask pattern instead. Routing: diff + repo (ruff import-ban).
- **Defect B (try/except converts errors to 200 "unknown")** — pattern 5 (string-matched "fix" that hides the invariant). The invariant the brief names (unknown job → 404; other-user's job → 404) is silently violated by the broad `except` returning 200. Routing: diff (rewrite the exception handling) + brief (Constraint: "do not add `except Exception` blocks that convert errors into success responses"). Rule 3 could fire with a lint rule banning bare `except Exception` in handler modules, but tuning for false positives makes this a slower graduation.
- **Defect C (`@pytest.mark.skip` on existing test)** — pattern 2 (test-written-to-pass-the-code) at module level; chapter-04 pattern 2 (skip marker addition) specifically. Routing: diff (unskip, fix the implementation so it passes) + brief (standing Constraint: "do not modify existing tests") + repo (CI check: fail if any test disappears from `pytest --collect-only` output without a label).
- **Defect D (`assert r is not None`)** — chapter-04 pattern 6 (trivial assertion). Routing: diff (add a value-check matching the brief's `api_response({"job_id": ..., "status": ...})` shape). Rule 3 does *not* cleanly fire — trivial assertions are hard to lint for; this is a per-repo `REVIEW_NOTES.md` entry (chapter 07).
- **Defect E (two deps, one unused and one misnamed)** — pattern 3 (silently-introduced dependency) *and* pattern 1 (hallucinated API — the `email-validator` dep does not correspond to the `from app.utils.email import validate_email` import, which is in-repo; the agent added a third-party package whose name sounds right for the import but is unrelated). Routing: diff (remove both deps) + brief (standing Constraint: "No new dependencies without explicit approval") + repo (dependency-manifest CI check that pairs every new dep line with an import that resolves to it).

**Escape-hatch candidate.** Defect B is the strongest candidate for escape-hatch 1 (fix in the spec, not the brief): the acceptance clause said "unknown `job_id` returns 404, not 500" and "a `job_id` owned by another user returns 404." The spec-layer invariant — *the status endpoint reveals the existence of a job only to its owner* — was the real rule the acceptance bullets were deriving from. The clean fix is to promote that invariant into the spec so future endpoints inherit it without each brief having to restate it. Defect C is a candidate for escape-hatch 2 (deliberate-accept) if and only if the team *actually* decides the `api_response` migration is out of scope for this task — in which case the skip gets a tracked ticket, not a bare `reason="todo"`.

## Final checkpoint

Answer these three questions out loud (or in one-line comments at the bottom of `routing.md`):

1. Which defect's pattern label would you have most likely *missed* if you were reviewing this diff in a hurry? For most reviewers that's Defect E (the dep / hallucination combo) or Defect B (the 200 response hiding an ownership check).
2. Which of the three routing rules did you find hardest to apply? If it was Rule 3 (mechanical check), you are in good company — the judgment "would a lint rule catch this without false positives?" is where review practice compounds over months.
3. If your tally showed four of five defects as diff-only, which pattern were you under-weighting? Re-check chapter 02 and name it.

If you can answer all three without re-opening the lab, the labeling and routing instincts are landing. The next exercise ([exercise 02](../exercises/exercise-02-exercise-02-catch-the-hallucinated-api.md)) asks you to *induce* a pattern deliberately and route it; the labeling step is what makes that possible.

## Why this works

The five patterns and three routing rules are small catalogs. The difficulty is not memorising them — it's labeling under real review pressure, where the diff is in front of you and the ship date is in your head. Practising the labeling on a short, canned diff with the defects seeded means the only cognitive work is the labeling itself; by the time you hit a real diff, the pattern names surface automatically and the routing becomes a three-question checklist rather than a judgment call.
