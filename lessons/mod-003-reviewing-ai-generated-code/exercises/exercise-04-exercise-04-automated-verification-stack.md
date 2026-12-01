# Exercise 04 — Build the Automated Verification Stack

**Role:** AI-Assisted Software Engineer · **Time:** ~3 hours · **Output:** a per-repo stack plan, three implemented layers with config, one before/after measurement, a short reflection

## Goal

For one real repo you work in, design and partially implement the five-layer automated verification stack from [chapter 05](../05-automated-verification-stack.md). You will land at least three of the five layers as real config in the repo, measure the manual-review burden before and after, and name the gaps the stack does not cover.

The exercise is an infrastructure exercise, not a review exercise. By the end you should have: (a) a written plan for the full five-layer stack scoped to the repo, (b) three layers actually running in CI or pre-commit, (c) a measurement that proves the stack earned its keep, and (d) a crisp statement of what the human review pass still has to catch.

## Prerequisites

Before you start, read:

- [Chapter 05 — The Automated Verification Stack](../05-automated-verification-stack.md) — the five layers and their anti-patterns.
- [Chapter 06 — Security Review as a Reviewer, Not an Author](../06-security-review-discipline.md) — the scanner layer in detail.
- [Chapter 03 — Fix in the Diff Now, or Fix in the Brief Next Cycle](../03-fix-now-vs-fix-next-cycle.md) — the graduation rule for turning brief-layer rules into repo-layer checks.
- [Chapter 07 — Per-Repo Review Notes](../07-per-repo-review-notes.md) — where defects that the stack misses get captured.

You need commit access to the repo and the ability to open PRs. If CI runs on GitHub Actions or an equivalent, you need to be able to add workflows; otherwise the stack lives in pre-commit only and the measurement shifts accordingly.

## Problem statement

Pick a repo you work in that currently has *less than three of the five layers* in place. If every repo you work in already has all five, pick one with a weak or outdated layer (e.g., lint rules with no import-ban, Dependabot without severity gating) — the exercise becomes "upgrade the weak layer."

The target: within three hours, end with three layers running on the repo's CI or pre-commit, a written plan for the remaining two, and a measurement of the review-burden shift.

## Steps

### Part 1 — audit the current stack (30 minutes)

Produce `stack-audit.md` describing the *current* state of each of the five layers for this repo:

1. **Linters.** What runs? Where? What rules? Import-bans in place?
2. **Type checkers.** What runs? Strict mode? Which files? Is it fail-build or advisory?
3. **Smoke tests.** Is there a smoke-marked subset? How long does it take? When does it run?
4. **Snapshot / contract diffs.** Any API or SDK diffing? UI snapshots? Database schema?
5. **Security scanners.** Dependabot / Snyk / Trivy / `pip-audit`? Secret scanning? SAST (semgrep, bandit)?

For each layer, record: *does it exist* / *what version or config* / *what it catches* / *where it reports*. Gaps become the targets.

### Part 2 — write the stack plan (30 minutes)

Produce `stack-plan.md`. For each of the five layers, write one section with:

- **Current state.** Paste from the audit.
- **Target state.** The minimum config you want running in this repo.
- **Rationale.** Which chapter-02 defect patterns does this layer catch for this repo? Be specific — "ban `requests` because we standardised on `httpx`" is specific; "add linting" is not.
- **Cost.** Config lines, CI time, false-positive risk.
- **Priority.** Order the five from highest-leverage-to-implement to lowest.

The plan should be deliberate. Chapter 05's "migrate one layer at a time" is the pattern; the plan is what sets the order.

### Part 3 — implement three layers (90 minutes)

Pick the three highest-priority layers from your plan. For each, open a PR (or branch) that lands the config:

1. **Layer A — most impactful.** Implement in full. Open a PR with the config change, a short description, and a sample of what it catches. If the PR fires on existing code, either fix the existing code or add a `main`-only allowlist with a deliberate scope.
2. **Layer B — second most impactful.** Same shape. Separate PR; do not bundle.
3. **Layer C — third.** Same shape.

Each PR should have:

- Actual config (the ruff block, the mypy config, the smoke marker, the Dependabot yml, the gitleaks pre-commit hook — whatever the layer needs).
- A one-line commit message that names the layer and the pattern it catches.
- Either (a) a green CI run, or (b) a failing CI run that the PR explicitly expects — e.g., the first Dependabot run that surfaces existing CVEs.

Save the PR URLs or diffs as `prs.md` with a one-line description of each.

### Part 4 — measure (30 minutes)

Pick a recent AI-generated diff from the repo (or re-use the one from exercise 01). Run two reviews on it:

- **Review A — before.** Imagine the stack additions from part 3 do not exist. Run the chapter-01 four-move pass manually. Time it. Save as `review-before.md`.
- **Review B — after.** With the three new layers in place, re-run the chapter-01 pass. Note which defects the stack flagged (so the human review could skip) and which the human still had to catch. Time it. Save as `review-after.md`.

The measurement is not a benchmark; it's a sanity check. Record:

- Minutes of manual review before vs. after.
- Number of findings surfaced by the stack vs. by the human.
- Any finding the stack produced that was a false positive — i.e., noise that the reviewer had to triage.

Save the comparison as `measurement.md`.

### Part 5 — identify the gaps (20 minutes)

Produce `gaps.md`. For each of the five chapter-02 defect patterns, name:

- Which stack layer, if any, catches it in your repo.
- What the stack cannot catch for this pattern — the reviewer still has to do the manual work.
- One line in the per-repo `REVIEW_NOTES.md` (chapter 07) that captures the gap for the next reviewer.

The gaps are what justifies the human review pass continuing. A stack that catches nothing is not a stack; a stack that catches everything is a fantasy; a stack whose gaps are named is useful.

### Part 6 — reflection

Write `reflection.md` (400–600 words) with four sections:

1. **Which layer had the highest first-week leverage.** Of the three you implemented, which caught the most defects (or prevented the most future defects) relative to its config cost? Specific findings, not generalities.
2. **Which anti-pattern you were closest to.** Chapter 05 lists specific anti-patterns per layer — auto-fix hiding violations, advisory-only type checks, bloated smoke suites, snapshot-by-default, scanner fatigue. Which one were you most tempted by? What stopped you?
3. **Stack vs. review trade-off.** From your measurement, how much did the stack shift the manual review budget? If the shift is smaller than you expected, which layer is likely over-indexed? If larger, which layer is likely to need re-tuning in a month?
4. **One graduation to make next.** Which rule in your `REVIEW_NOTES.md` or brief template is closest to graduating to a stack-layer check? Chapter 03's graduation rule is the pointer.

## Requirements

Your submission must include:

- `stack-audit.md` — current state per layer.
- `stack-plan.md` — target state per layer with rationale and priority.
- Three PR / branch artifacts (either URLs or `.patch` files) for the three implemented layers.
- `prs.md` — one-line description of each PR.
- `review-before.md`, `review-after.md`, `measurement.md` — the before/after comparison.
- `gaps.md` — chapter-02 pattern × stack layer coverage, with REVIEW_NOTES.md lines for each gap.
- `reflection.md` — the four-section reflection.

## Acceptance criteria

Your submission is accepted when all of the following are true:

- Three layers are *implemented*, not planned. "I wrote the config but haven't opened the PR" is not enough; the PR exists (and if branch access is a constraint, a local branch with the config running successfully is acceptable).
- Each implemented layer has actual config — not pseudocode, not "add a check that…" descriptions. A reviewer could check out the branch and see the stack running.
- The measurement has numbers: minutes before, minutes after, findings count, false-positive count. Hand-wave measurements are a fail.
- The gaps section names at least one gap per chapter-02 pattern. "The stack catches this fully" is acceptable if it's true; most of the time the reviewer will find at least one caveat.
- The reflection names a *concrete* highest-leverage layer with the specific finding(s) that justify it. Generic answers do not meet the bar.

## Stretch goals

- **Implement all five layers.** Expand parts 3-4 to include the remaining two. Measure the same before / after on a second diff. Compare.
- **Author a repo-level `REVIEW_NOTES.md`.** Use the chapter-07 skeleton. Write the first five entries based on what the stack doesn't catch. Commit it in a PR with the three stack-layer PRs.
- **Measure the false-positive rate over a week.** Keep a running log of every stack-layer finding on every PR for seven days. At the end, compute the signal-to-noise ratio per layer. Any layer below 60% signal gets a tuning pass (or a demotion back to brief-layer).
- **Run the exercise on a team repo.** Pair with a teammate who also depends on the repo. Divide the audit between you, share the plan, split the implementation PRs. Test the "readable by someone who didn't build the stack" property explicitly — can your teammate explain each PR's rationale?

## Keep it

Save all files together. The stack-plan and three PRs are directly reusable:

- `stack-plan.md` → project 102 (repository context pack); the plan is a candidate section for the pack.
- Three layer PRs → the repo's production CI.
- `gaps.md` → the seed for the repo's `REVIEW_NOTES.md` (chapter 07).

In mod-004 (repository-level context) the agent-facing rules (`CLAUDE.md`, `AGENTS.md`, skills, hooks, slash commands) complement this stack from the other side. In mod-007 (secure use of coding agents) the chapter 06 security discipline is extended into the sandboxing-and-permissions layer that sits around the stack.
