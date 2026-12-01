# 03 — Fix in the Diff Now, or Fix in the Brief Next Cycle

Every defect the review pass finds has two places it can be fixed: in *this* diff, by sending the agent back with a correction, or in the *next* brief, by moving the constraint one layer up — into the brief template, the context package, or the repo-level rules. Picking the wrong layer is the single most expensive habit in a review practice.

## Why this matters

The default is "fix it in the diff" because the diff is the thing in front of you. The failure mode this creates is familiar: the same correction gets issued on every task, the briefs get longer by one line a week, and the "clean this up" message becomes a tax that the whole team pays on every round. The fix is cheap at diff-time and expensive over a quarter.

The opposite default — "fix it in the brief, not in the diff" — has its own failure mode. A one-off defect that will never recur gets a new line in the context pack that pollutes every future task with a rule that was relevant once. Over time the pack bloats, the agent spends tokens re-reading irrelevant rules, and the signal-to-noise ratio collapses.

The skill is the routing decision: for each defect the review surfaces, which layer owns the fix? This chapter names the three layers, the three rules that assign a defect to one, and the two escape hatches for cases that straddle them.

## Three layers a correction can live in

1. **The diff.** You send the agent back with a specific hunk-level correction. "In `app/routes/auth.py:42`, replace `if password is None` with `if not password`. Re-run `pytest tests/test_signup.py::test_rejects_empty_password`." Diff-layer fixes close a specific instance of a defect in a specific task.
2. **The brief.** You add a Constraint, Context line, or acceptance clause to *the next brief you write* — and all subsequent briefs — so the defect can't recur without the brief contradicting itself. "Add a standing Constraint: do not modify existing tests; if an existing test needs to change, stop and describe why in the summary." Brief-layer fixes close the shape of a defect across future tasks.
3. **The repo.** You add a lint rule, a pre-commit hook, a CI check, a repo-level instruction file (`CLAUDE.md`, `AGENTS.md`, `.cursor/rules/`), or a context-pack entry so the correction holds without being written in any individual brief. "Add a `ruff` rule forbidding `requests` imports; the repo standardises on `httpx`." Repo-layer fixes close the defect for *any* author — human or agent — touching the codebase.

The three layers are not interchangeable. A per-diff correction routed into a repo-level rule produces lint noise on unrelated code. A repo-level rule routed into a per-diff correction has to be re-issued on every task, forever. The point of naming the layers is to force the routing decision rather than default to the layer that is closest to the current review.

## The three routing rules

For each defect the review pass surfaces, run three questions, in order. The first "yes" assigns the layer.

### Rule 1 — Is this defect specific to this task's facts?

If the defect only makes sense in the context of this one task — the wrong file was imported, the test asserted on a specific hardcoded value, a particular edge case wasn't handled — the fix lives in the diff. There is nothing to generalise; the next task will touch a different file and the correction won't apply.

**Diff-layer examples:**

- The agent wrote `from app.auth import verify_token` but the function is `check_token`. (A hallucinated API — but specific to this symbol.)
- The test uses `"test@example.com"` where the fixture provides `"user@test.local"`.
- An error message string typo.

**What to write back:** a hunk-level correction with the specific line, the specific file, and the specific test that proves the fix. No commentary about "in the future."

### Rule 2 — Is this defect a *pattern* that will recur across tasks?

If the defect is an instance of one of the five patterns from chapter 02 and the brief does not already forbid the pattern, the fix lives in the brief — specifically, in a Constraint or standing rule that your *next* brief carries from the start. The current diff still needs a correction (that is Rule 1), but the brief layer gets a new line so the next task can't repeat the pattern.

**Brief-layer examples:**

- The agent modified an existing test to make it pass. The current diff gets a hunk-level revert of the test change; the brief template gets a standing Constraint forbidding test modifications (see chapter 04 for the full test-gaming defence).
- The agent added `pandas` because the brief didn't say not to. The current diff gets the dep reverted; the brief template gets "No new dependencies without explicit approval" as a standing rule.
- The agent chose the wrong HTTP library because the brief didn't name one. The current diff gets `httpx` substituted for `requests`; the brief template gets "Use `httpx` for all outbound HTTP" in the Context package.

**What to write back:** the current-diff correction *plus* the brief-template delta. The brief-layer edit is saved into the brief template or context package you reuse — not just the chat for this task.

### Rule 3 — Is this defect something a mechanical check could catch?

If the defect can be caught by a linter, a type checker, a static analyser, a pre-commit hook, a CI check, or a repo-level instruction the agent reads on every run, the fix lives in the repo. The brief-layer rule from Rule 2 can then be *deleted* in favour of the mechanical check, because the check holds without being written down in every brief.

**Repo-layer examples:**

- "No `requests` imports" becomes a `ruff` rule: `TID252` or an equivalent import-ban. Every PR, agent or human, gets a lint failure if it reintroduces the dep.
- "No modifications to `tests/`" without explicit approval becomes a CI check that fails the PR if `tests/` is modified and the PR body doesn't opt in with a specific label.
- "Use `app/schemas/` pydantic models" becomes a repo-level instruction in `CLAUDE.md` / `AGENTS.md` that every session reads.

**What to write back:** the current-diff correction *plus* the repo-level change — the lint config PR, the hook, or the repo-instruction edit. The brief-layer line can then be removed (it is still true but no longer needs to be written; the mechanical check enforces it).

See chapter 05 for the full automated verification stack and the test for when a check belongs in CI vs. in a pre-commit vs. in the agent's own self-check.

## A worked routing example

The review pass surfaces three defects in the same diff:

1. **Defect A.** `app/routes/auth.py:42` uses `if password is None` where the brief's acceptance requires rejecting empty strings too.
2. **Defect B.** The agent added `email-validator` as a new dep without mentioning it. The repo has `app/schemas/email.py` already.
3. **Defect C.** The agent modified `tests/test_signup.py::test_rejects_empty_password` by softening the assertion from `== 400` to `!= 200`.

Run the three rules on each:

- **Defect A.** Specific to this task's facts (the specific line, the specific null-check). *Rule 1 — diff layer.* Write back: "Replace `if password is None` with `if not password` at `app/routes/auth.py:42`. Re-run `pytest tests/test_signup.py::test_rejects_empty_password`."
- **Defect B.** This is pattern 3 (silently-introduced dependency) from chapter 02. Also an instance of pattern 4 (architectural drift — the repo has an email helper). *Rule 2 — brief layer* (standing Constraint: "No new dependencies; the repo has pydantic email validation in `app/schemas/email.py`"). *Also Rule 3 — repo layer* (add `email-validator` to the ruff import-ban list, since the rule generalises to "use `app/schemas/email.py`"). The diff gets the dep reverted *and* the repo gets the import-ban extended.
- **Defect C.** This is pattern 2 (test-gaming). *Rule 2 — brief layer* (standing Constraint: "Do not modify existing tests. If a test needs to change, stop and describe why in the summary.") *Also Rule 3 — repo layer* (a CI check that flags any diff that modifies `tests/` unless the PR body opts in with a `test-modification-ok` label). The diff gets the test assertion restored; the brief template gets the Constraint; the repo gets the CI check.

The outcome of the review is not just a reply to the agent. It is:

- One hunk-level correction for the current diff.
- Two additions to the brief template (deps, test modification).
- Two repo-level changes (import-ban, CI check).

Six artifacts, three layers. The current diff closes one instance of three defects; the brief and repo layers close the *class* of each so the next task starts further ahead.

## When to graduate a fix from one layer to another

The routing is not static. A fix often lives at one layer for a while and graduates up when the pattern recurs.

- **Diff → brief.** When the same correction appears on three consecutive reviews, graduate it to the brief layer. "Correction fatigue" — the sense that you are writing the same sentence over and over — is the signal. Three is a rule of thumb, not a rule.
- **Brief → repo.** When the brief-layer rule has been stable for a month and the correction is mechanical (grep for a symbol, diff a manifest, assert on a file shape), graduate it to the repo layer. The test is whether a linter, a type checker, or a hook can enforce it without false positives. If yes, the mechanical check is cheaper than the brief line.
- **Repo → delete.** When a repo-layer rule has had zero violations for a quarter, consider whether it is still earning its keep. Rules that never fire become background noise, and background noise is where the real violations hide.

The graduation direction is almost always diff → brief → repo, not the reverse. Repo rules that are too strict do get demoted to brief lines (when they produced too many false positives), but this is the exception, not the pattern.

## The two escape hatches

Two defect shapes don't fit cleanly into the three rules. Name them explicitly so the routing decision isn't paralysed.

### Escape hatch 1 — "Fix in the spec, not in the brief"

Mod-002 chapter 05 named the discipline: every correction routes through the spec. If a defect reveals that the *spec* itself was underspecified — an invariant you never wrote down, an acceptance clause that didn't exist — the fix lives in the spec, and all briefs derived from it re-derive. This is Rule 2 one level up: the brief is downstream of the spec, and a spec-layer correction updates every brief without rewriting any.

Signs you are here:

- The defect is a *behaviour* the diff got wrong, not a *convention* the diff violated.
- Two unrelated tasks derived from the same spec surface the same gap.
- The brief did what the spec said, and the spec was wrong.

Fix the spec, re-derive the brief, and re-run. Do not patch the brief in place while the spec says something different — the next brief inherits the drift.

### Escape hatch 2 — "This defect is acceptable this time; log it"

Not every defect gets fixed. Some are decisions you deliberately accept (a pragmatic shortcut, a scope boundary, a known-and-tracked trade-off). The failure mode here is the silent accept — approve without noting, and the next reviewer cannot tell whether the defect was missed or deliberately allowed.

The fix is a persistent log entry: in the PR description, in a repo-level `REVIEW_NOTES.md`, or in whatever per-repo notes artifact you maintain (see chapter 07). "Accepted the untested-edge-case this task; follow-up ticket LIN-4142." The accept is still deliberate; the next reviewer can see why.

## A short routing checklist

For every defect the review pass surfaces, ask in order:

- [ ] **Task-specific?** If yes, correct the diff. Stop.
- [ ] **Pattern that will recur?** If yes, correct the diff *and* add a line to the brief template or context pack.
- [ ] **Mechanical check possible?** If yes, add the lint rule / hook / CI check *and* delete the brief-layer line it replaces.
- [ ] **Spec underspecified?** If yes, fix the spec first, re-derive the brief, re-run.
- [ ] **Deliberately accepting?** If yes, log the accept in the per-repo review notes.

The checklist is three lines of reading. The alternative — fixing every defect in the diff by default — adds one line per task to a brief that nobody re-reads and produces a review practice that scales linearly with team size and task count. The routing decision is what keeps review cost sub-linear.

## Summary

- Every defect the review pass finds has three layers it could be fixed at: **the diff, the brief, and the repo**. The routing decision is the single most expensive habit in review practice; getting it wrong produces either correction fatigue or lint noise.
- The three rules: **task-specific defects fix in the diff; recurring patterns fix in the brief; mechanical checks fix in the repo**. First "yes" assigns the layer.
- Fixes graduate upward over time — a correction that appears on three reviews moves from diff to brief; a stable brief-layer rule that a linter could enforce moves from brief to repo.
- Two escape hatches: spec-layer fixes (chapter 05 in mod-002) and deliberate-accept entries in a per-repo review log (chapter 07 of this module).
- The routing checklist is three lines per defect. That three lines is what keeps review cost from scaling linearly with team size and task count.
