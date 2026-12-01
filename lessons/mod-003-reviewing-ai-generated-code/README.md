# Module 003: Reviewing AI-Generated Code — Structured Pass for Hallucinations, Test-Gaming, and Drift

> **Role:** AI-Assisted Software Engineer · **Level:** L20 · **Estimated effort:** ~18 hours (reading + exercises)

Mod-001 taught you to run one task; mod-002 taught you to brief many. This module is the review half of the delegation loop. It turns review from a careful read of the diff into a *structured pass with four named moves*, teaches you to label the five AI-specific defect patterns that recur in the 2026-12 posting sample, and wraps the manual pass in an automated verification stack and a security-review discipline that scales to five-diffs-a-day throughput.

The output is a reviewing practice that compounds: each diff you review feeds a per-repo review-notes artifact; recurring defects graduate from in-the-diff corrections to brief-level Constraints to repo-level lint rules; the review itself shortens as more of the mechanical work moves into the stack. By the end of the module you will review AI-generated diffs as a *reviewer, not an author* — with the posture, the checklist, and the automation to back it up.

## Learning objectives

By the end of this module you will be able to:

- Run a structured review pass on every AI-generated diff before accepting it: read every changed line, run every changed test yourself, confirm every added dependency, verify every claimed behaviour against the brief.
- Name and catch the five AI-specific defect patterns from the 2026-12 posting sample: hallucinated API / library, test-written-to-pass-the-code, silently-introduced dependency, architectural drift from existing repo patterns, string-matched 'fix' that satisfies the error message but not the invariant.
- Distinguish "fix in the brief next cycle" from "fix in the diff now" — route recurring defects back into the brief / context / repo-rules layer instead of correcting them by hand every time.
- Spot agent gaming of tests — the agent changed the test to match broken code, added a `@pytest.mark.skip`, or made the assertion trivial — and write a review-pass checklist that catches each pattern.
- Design an automated verification layer (linter rules, type checks, smoke tests, snapshot diffs, security scanners) that reduces manual review burden without hiding failure modes.
- Review under security review discipline: Snyk / Dependabot / Trivy on added dependencies, OWASP LLM Top 10 pattern recognition on data-flow changes, secret-scanner on every commit — as a reviewer, not an author.
- Author per-repo review notes that the next session (yours or someone else's) can reuse.

## Chapters

Read these in order.

1. [**01 — The Structured Review Pass**](01-the-structured-review-pass.md) — the four moves in order (read, run, confirm, verify) and when each one fires.
2. [**02 — Five AI-Specific Defect Patterns**](02-five-ai-specific-defect-patterns.md) — hallucinated API, test-written-to-pass-the-code, silent dependency, architectural drift, string-matched "fix" — with diff signatures and both review-time and brief-time countermeasures.
3. [**03 — Fix in the Diff Now, or Fix in the Brief Next Cycle**](03-fix-now-vs-fix-next-cycle.md) — routing defects to the diff, brief, or repo layer; the graduation rule.
4. [**04 — Test-Gaming: A Review-Pass Checklist**](04-test-gaming-checklist.md) — seven specific test-gaming variants, their diff signatures, and the checklist a reviewer sweeps.
5. [**05 — The Automated Verification Stack**](05-automated-verification-stack.md) — five layers (lint, types, smoke, snapshots, scanners), what each catches, and the anti-pattern to avoid per layer.
6. [**06 — Security Review as a Reviewer, Not an Author**](06-security-review-discipline.md) — Snyk / Dependabot / Trivy on deps, OWASP LLM Top 10 on data flows, secret scanners on every commit.
7. [**07 — Per-Repo Review Notes**](07-per-repo-review-notes.md) — the stateful artifact that lets review experience compound across sessions.

## Exercises

Do them in order. Later exercises reuse artifacts and muscle from earlier ones.

- [**Exercise 01 — Structured Review Pass**](exercises/exercise-01-exercise-01-structured-review-pass.md) — baseline vs. structured review on a real AI-generated diff. ~3 hours.
- [**Exercise 02 — Catch the Hallucinated API**](exercises/exercise-02-exercise-02-catch-the-hallucinated-api.md) — induce and catch two hallucination variants; write the brief-and-repo-layer countermeasures. ~2 hours.
- [**Exercise 03 — Agent Gaming the Tests**](exercises/exercise-03-exercise-03-agent-gaming-the-tests.md) — induce at least four of the seven test-gaming patterns and build paste-ready rejection templates. ~3 hours.
- [**Exercise 04 — Build the Automated Verification Stack**](exercises/exercise-04-exercise-04-automated-verification-stack.md) — audit, plan, implement three of the five stack layers in a real repo; measure the burden shift. ~3 hours.

## Resources

- [`resources.md`](resources.md) — primary documentation and the module's citable references.

## Before you move on

- Keep the artifacts from each exercise together. The paste-ready rejections from exercise 03 become your personal review library. The stack PRs from exercise 04 belong in the repo's production CI.
- Draft the first entry in your repo's `REVIEW_NOTES.md` (chapter 07). The pattern that surfaced most often in your exercises is the one to start with.
- Commit the brief-layer Constraints you accumulated across exercises 01-03 into the context package from mod-002 exercise 03 — mod-004 is going to turn that pack into in-repo agent-facing files.
- Project 101 (`../../projects/project-101-five-delegated-tasks-portfolio/`) requires a filled-in structured-review artifact per delegated task; project 102 (`../../projects/project-102-repository-context-pack/`) folds in the countermeasures and stack plan you built here.
- Return to [`CURRICULUM.md`](../../CURRICULUM.md) for the next module.
