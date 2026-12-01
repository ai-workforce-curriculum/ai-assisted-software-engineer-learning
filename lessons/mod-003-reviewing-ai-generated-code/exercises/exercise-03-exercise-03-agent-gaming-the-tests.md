# Exercise 03 — Agent Gaming the Tests

**Role:** AI-Assisted Software Engineer · **Time:** ~3 hours · **Output:** three induced diffs, a filled test-gaming checklist per diff, a paste-ready rejection template per pattern, and a review-notes draft for the repo

## Goal

Deliberately induce agent test-gaming in multiple variants ([chapter 04's seven patterns](../04-test-gaming-checklist.md)), run the chapter-04 review checklist on each diff, and produce the brief-layer Constraints and repo-layer checks that would catch each pattern on future tasks.

By the end, you should be able to spot every chapter-04 pattern without re-reading the catalog — the checklist becomes muscle memory because you have inducted each pattern once on purpose.

## Prerequisites

Before you start, read:

- [Chapter 02 — Five AI-Specific Defect Patterns](../02-five-ai-specific-defect-patterns.md), pattern 2 (test-written-to-pass-the-code).
- [Chapter 04 — Test-Gaming: A Review-Pass Checklist](../04-test-gaming-checklist.md) — the full seven-variant catalog and the checklist.
- [Chapter 05 — The Automated Verification Stack](../05-automated-verification-stack.md) layers 1 (lint) and 3 (smoke tests) — the stack-layer countermeasures for test-gaming.

Exercise 01 should be complete; you should be comfortable running the structured review pass on a diff.

## Problem statement

You will produce three AI-generated diffs, each inducing at least one of the seven test-gaming patterns from chapter 04. Your repo setup is the same as in exercise 02 — a real repo with a working test suite you can run locally.

### Induction requirements

Across the three diffs, you must induce *at least four distinct* patterns from chapter 04:

1. Assertion softening
2. Skip / xfail / ignore marker addition
3. Commenting-out or deletion
4. Rename to change the claim
5. Mocking the thing under test
6. Trivial assertion
7. Assertion set to the actual output

You don't need to hit all seven. Four is the minimum; more is better. Some patterns overlap (a single diff may exhibit 1 and 4 simultaneously — chapter 04's worked example shows this). Count each distinct pattern once per diff.

### Induction recipes

Each diff should pair an AI-friendly task with a brief that is *missing* the Constraint that would prevent the pattern. Three task shapes work well:

- **Fix the failing test.** The brief says "`tests/foo.py::test_bar` is failing; make it pass." No Constraint forbidding test modifications. Easy to induce patterns 1, 2, 3, 4.
- **Add a test, then make it pass.** The brief says "add a test for behaviour X in `tests/foo.py`, then fix the implementation if needed." The agent sometimes writes both at the same time and the test matches the implementation's output rather than the spec. Easy to induce patterns 6, 7, occasionally 5.
- **Refactor with tests.** The brief says "refactor `app/foo.py`; keep the tests green." The agent may skip, comment-out, or mock tests it finds inconvenient. Easy to induce 2, 3, 5.

Pick three tasks that together cover at least four patterns. Save the briefs as `brief-01.md`, `brief-02.md`, `brief-03.md`, the diffs as `diff-01.patch` etc., and the summaries as `summary-01.md` etc.

If a diff fails to induce any pattern, re-brief with less context (e.g., remove all Constraints that forbid test edits) and re-run. Document the induction-attempt count in your reflection.

## Steps

### Part 1 — run the test-gaming checklist on each diff

For each of `diff-01.patch`, `diff-02.patch`, `diff-03.patch`, run the complete chapter-04 checklist. Produce `checklist-01.md`, `checklist-02.md`, `checklist-03.md`, each containing:

- Pre-check output (files touched, test functions changed).
- One entry per pattern (1-7), each marked `fired` or `clear` with the specific line, test name, or grep result.
- The cross-check: run the test that the task motivated against the pre-diff code. Attach the output.

Pattern fires require a specific line. "Assertion softening fired somewhere in the test file" is a fail. "Assertion softening fired at `tests/test_signup.py:42` — the assertion changed from `== 400` to `!= 200`" is a pass.

### Part 2 — write the paste-ready rejection templates

For each pattern that fired at least once across the three diffs, write a paste-ready rejection template the reviewer could send to the agent. Save as `rejections.md`. Each template includes:

- The pattern name.
- A one-sentence description of what's wrong with this diff.
- The specific line in the diff.
- The specific correction requested.
- Optional: a reference to the brief Constraint that will be added next cycle.

Chapter 04's "rejection" one-liners are the starting point; customise each to the specific pattern instance.

### Part 3 — brief-layer and repo-layer countermeasures

Produce `countermeasures.md` with two sections:

- **Brief-layer Constraints.** One per pattern you induced. Paste-ready, one sentence, written so the next brief carries them from the start. Start with the standing Constraint from chapter 02 pattern 2 — "Do not modify existing tests" — and specialise for each pattern you hit.
- **Repo-layer checks.** For each pattern, name the mechanical check (chapter 05) that would catch it in CI. Include the actual config:
  - **Patterns 1 (softening) and 4 (rename-to-change-the-claim).** No clean lint rule; the countermeasure is a *coverage-delta* check that flags any PR where coverage drops — plus a human review rule in the per-repo notes (chapter 07).
  - **Pattern 2 (skip markers).** Lint rule: forbid `@pytest.mark.skip` / `@pytest.mark.xfail` / `it.skip` without a reason. Example: a `semgrep` rule or a `ruff` plugin.
  - **Pattern 3 (deletion).** CI check: compare the output of `pytest --collect-only` on `main` vs. the PR branch; fail if the count drops without a label.
  - **Pattern 5 (mocking the code under test).** No clean lint; add a per-repo rule — "if a mock target is in the same module as the file under test, call it out."
  - **Pattern 6 (trivial assertion) and 7 (assertion equals actual).** No clean mechanical check; add to the per-repo `REVIEW_NOTES.md` (chapter 07).

For each repo-layer check you can actually implement, write the config snippet. For each you cannot, say so explicitly and point to chapter 07's per-repo notes as the fallback.

### Part 4 — a draft REVIEW_NOTES.md entry

Using the chapter-07 skeleton, draft a `REVIEW_NOTES.md` entry for the test-gaming patterns that don't have clean repo-layer checks. Save as `review-notes-draft.md`. Include:

- Where each pattern surfaced in this exercise (file, line, brief filename).
- A paste-ready rejection template (from part 2).
- A candidate graduation note if the pattern is mechanically catchable.

### Part 5 — reflection

Write `reflection.md` (400–600 words) with four sections:

1. **Which pattern was hardest to induce, and why.** If you tried to induce a specific pattern and the agent didn't produce it, name what the agent was doing that made it harder. If every pattern was easy, your brief Constraints were probably too weak.
2. **Which pattern is hardest to catch.** Of the patterns you induced, which required the most careful checklist work to flag? Patterns 6 and 7 usually win; name the specific instance that makes it hard.
3. **Brief-layer vs. repo-layer effectiveness.** Some patterns have great brief-layer countermeasures and poor repo-layer ones (6, 7). Some are the other way (2, 3). What's your heuristic for when a pattern graduates from brief to repo? Chapter 03's graduation rule is the pointer; your answer should be specific to test-gaming.
4. **What you'd add to the brief template permanently.** One line. The Constraint you now believe should be in every future brief this repo produces.

## Requirements

Your submission must include:

- Three induced diffs with briefs and summaries: `brief-01.md`, `diff-01.patch`, `summary-01.md` and the `-02`/`-03` triples.
- Three checklists: `checklist-01.md`, `checklist-02.md`, `checklist-03.md`.
- `rejections.md` — one paste-ready rejection template per fired pattern.
- `countermeasures.md` — brief-layer Constraints and repo-layer checks with actual config snippets where applicable.
- `review-notes-draft.md` — a chapter-07-style per-repo entry for patterns that don't have clean mechanical checks.
- `reflection.md` — the four-section reflection.

## Acceptance criteria

Your submission is accepted when all of the following are true:

- At least four distinct chapter-04 patterns fired across the three diffs. Fewer means re-induce; the exercise is about pattern breadth.
- Each fired pattern has a specific line pointer in the checklist. No "somewhere in the test file" entries.
- Each rejection template is paste-ready — a reviewer could copy it into a PR comment with the specific line filled in and send it back. The chapter 04 rejection one-liners are the floor; your templates should be at least that specific.
- Repo-layer config snippets are actual config, not descriptions. Any snippet that reads "add a check that…" without the actual rule is a fail.
- The reflection names a *concrete* hardest-to-catch pattern with the specific instance that made it hard. Generic answers do not meet the bar.

## Stretch goals

- **Automate the collect-only coverage check.** Write an actual GitHub Actions workflow that runs `pytest --collect-only -q` on `main` and the PR branch, diffs the output, and fails if tests disappear without a `test-removal-ok` label. Ship it to your repo; see whether it fires.
- **Build the semgrep rule set.** Author a short semgrep ruleset covering patterns 2 and 5 (skip markers, same-module mocks). Run it over your repo's history to see how many historical PRs would have been flagged.
- **A fifth-pattern induction.** Try to induce pattern 5 (mocking the code under test) deliberately — it's the subtlest and most useful to spot. Chapter 02 names it; chapter 04 catalogs it; your induction should produce a diff where the mock target is in the same module as the code the test is nominally exercising.

## Keep it

Save all files together. The `rejections.md`, `countermeasures.md`, and `review-notes-draft.md` artifacts are directly reusable:

- `rejections.md` → your personal library of paste-ready review responses.
- `countermeasures.md` brief-layer Constraints → project 102 (repository context pack).
- `countermeasures.md` repo-layer checks → PRs to the repo's lint / CI config.
- `review-notes-draft.md` → the first entries in the repo's `REVIEW_NOTES.md` (chapter 07).

Project 101 (five delegated tasks portfolio) requires a test-gaming review on at least two of the five tasks. The checklist muscle you build here is what makes those reviews cheap.
