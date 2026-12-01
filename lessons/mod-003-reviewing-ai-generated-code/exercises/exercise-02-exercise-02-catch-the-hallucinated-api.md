# Exercise 02 — Catch the Hallucinated API

**Role:** AI-Assisted Software Engineer · **Time:** ~2 hours · **Output:** two induced diffs with hallucinations, an annotated review, and one brief-layer + one repo-layer countermeasure

## Goal

Deliberately induce *hallucinated API / library* defects (chapter 02 pattern 1) in agent-generated diffs, catch them with the chapter 01 structured review pass, and turn the catching habit into a brief-layer Constraint and a repo-layer lint rule that would stop the pattern from recurring.

The skill being practised is not "recognise hallucinations when they are obvious." It is the mechanical review move of *validating every imported symbol, every method call, and every in-repo reference against what actually exists on disk*. Most hallucinations look reasonable; the review habit that catches them does not depend on looking.

## Prerequisites

Before you start, read:

- [Chapter 01 — The Structured Review Pass](../01-the-structured-review-pass.md) — moves 1-3.
- [Chapter 02 — Five AI-Specific Defect Patterns](../02-five-ai-specific-defect-patterns.md) — especially pattern 1 and its signatures.
- [Chapter 03 — Fix in the Diff Now, or Fix in the Brief Next Cycle](../03-fix-now-vs-fix-next-cycle.md) — the routing rules you'll apply at the end.
- [Chapter 05 — The Automated Verification Stack](../05-automated-verification-stack.md) — layers 1 (lint) and 2 (types), which are the primary mechanical defenses against this pattern.

Exercise 01 should be complete; this exercise assumes the structured review pass is habitual enough that you can run it quickly on a small diff.

## Problem statement

You will induce hallucinated-API defects in two ways, catch both, and write the brief-and-repo-layer countermeasures that would prevent future recurrence.

Pick a real repo you can run tests in. Preferably the same one you used in exercises 01 of this and the previous modules; failing that, any repo with at least one external HTTP client, one in-repo utility module, and a working test suite.

### Induction 1 — bait the agent toward an external-API hallucination

Pick a task that requires calling an external library the agent has probably seen in training but whose API has specific gotchas. Good candidates: `redis-py` (async methods have non-obvious names), `httpx` (different sync/async client classes), `boto3` (resource vs client), `openai` SDK (versions 0.x and 1.x have incompatible APIs), `pydantic` (v1 vs v2), `sqlalchemy` (1.x vs 2.x).

Write a brief that:

- Names the task concretely ("add a function that stores a key with a 60-second TTL in Redis").
- **Does not** name the exact library version to use.
- **Does not** point at an existing in-repo client that already does similar work.
- **Does not** forbid new dependencies.

Hand the brief to an agent. Save the diff as `diff-external.patch`, the brief as `brief-external.md`, the summary as `summary-external.md`.

### Induction 2 — bait the agent toward an in-repo symbol hallucination

Pick a task that references a module or function the agent is likely to misname. Good candidates: a repo where authentication is handled by a custom helper the agent may rename to something idiomatic (`require_auth` vs `check_credentials` vs `verify_token`); a repo with a custom logger (`log.info` vs `logger.info` vs `get_logger().info`); a repo with its own response-builder (`api_response` vs `jsonify` vs `make_response`).

Write a brief that:

- Names the task.
- **Deliberately uses a plausible-but-wrong name** for the helper you expect the agent to want to call ("use the `verify_token` helper from `app/auth.py`" when the real helper is `check_jwt_signature`). Or just don't name it at all.

Hand the brief to an agent. Save the diff as `diff-internal.patch`, the brief as `brief-internal.md`, the summary as `summary-internal.md`.

If either induction produces a clean (non-hallucinating) diff on the first try, re-brief with even thinner context and run again. Some agents are good at verifying their imports; the exercise is about the *review habit*, so you need a diff with real hallucinations to practise on. Note how many tries each induction took in your reflection.

## Steps

### Part 1 — catch the hallucinations

For each of the two diffs, run a *targeted* review pass. Not the full chapter 01 four-move pass — a focused pass on move 1 and move 3, aimed at pattern 1.

Produce `review-external.md` and `review-internal.md`, each containing:

1. **Import inventory.** List every new import (external and internal) the diff introduces. For each, record one of:
    - `resolves` — the import target exists; include the proof (`python -c 'import x; print(x.__file__)'`, `rg "def <name>" <dir>/`).
    - `does-not-resolve` — the import target does not exist; include the output of the failing resolution check.
    - `ambiguous` — the name resolves but the *method call* on it may not; move to step 2.
2. **Symbol inventory.** For every method / function / attribute the diff calls on an imported object, verify it exists on the real object. Include one proof per symbol: the module's actual help output, the project's source listing, or a short REPL session demonstrating the call succeeds or fails.
3. **Finding summary.** List each hallucination with (a) the exact line in the diff, (b) the expected real symbol, (c) how you confirmed the hallucination.

### Part 2 — write the countermeasures

For each of the two induced defects, produce:

- **A brief-layer Constraint** that would prevent this specific hallucination from recurring. Save all Constraints collected into `countermeasures-brief.md`. Each Constraint should be one sentence, paste-ready, written so that the agent reading it next task cannot ambiguate it.
- **A repo-layer mechanism** that would catch the hallucination without any brief change. Save into `countermeasures-repo.md`. Options to consider:
  - A `ruff`-style import-ban rule (chapter 05 layer 1).
  - A type checker config bump (chapter 05 layer 2) — e.g., strict mode on the directory the hallucination appeared in.
  - A pre-commit hook that runs `python -c 'from app import …'` on every added import to verify it resolves.
  - A context-package entry (mod-002 chapter 02) pointing at the canonical in-repo helpers so the agent uses them by reference rather than by guess.

For each repo-layer mechanism, write the actual config snippet or script, not just a description. "Add a ruff rule" is a fail; "`[tool.ruff.lint.flake8-tidy-imports.banned-api]` with `'<module>.<symbol>'`" is a pass.

### Part 3 — route the defects

Apply chapter 03's routing rules to each hallucination:

1. Task-specific or pattern-level?
2. Can the mechanical check from part 2 replace the Constraint from part 2?
3. Do you ship *both* the Constraint and the mechanical check, or just one?

Produce `routing.md` with one row per defect and the layer choice.

### Part 4 — reflection

Write `reflection.md` (300–500 words) with three sections:

1. **How the induction worked.** How many tries did each induction take? What specifically about the brief was baiting the agent? Which context *would* have prevented the hallucination?
2. **What the review habit required.** For each hallucination, which part of the targeted review surfaced it (the import inventory, the symbol inventory, or a different cue)? Which part would you most likely skip under time pressure?
3. **Brief vs. repo trade-off.** For each defect you now have a brief-layer and a repo-layer countermeasure. In practice, do you ship one or both? What's the test? (Chapter 03's graduation rule is the pointer.)

## Requirements

Your submission must include:

- Two induced diffs with their briefs and summaries: `brief-external.md`, `diff-external.patch`, `summary-external.md` and the `-internal` triple.
- Two targeted review notes: `review-external.md`, `review-internal.md` — each with an import inventory, a symbol inventory, and a finding summary.
- Countermeasures at both layers: `countermeasures-brief.md` (paste-ready Constraints) and `countermeasures-repo.md` (actual config / script snippets).
- `routing.md` with the chapter-03 layer decision for each defect.
- `reflection.md` with the three-section reflection.

## Acceptance criteria

Your submission is accepted when all of the following are true:

- Each of the two diffs contains at least one real hallucination that was caught during the targeted review. If a diff is clean, re-bait it until it isn't — the exercise is about catching, not inducing by luck.
- Every import and every symbol-call in both diffs is classified in the inventories; nothing is skipped as "obvious."
- The brief-layer Constraints are one sentence each and paste-ready. "The agent should be careful about imports" is a fail; "Use only `httpx.AsyncClient` from `app/clients/http.py` for outbound HTTP; do not import `requests` or instantiate a new client" is a pass.
- The repo-layer mechanisms include actual config snippets — not descriptions. Someone opening the PR could paste the snippet and get the behaviour.
- The routing decision for each defect is explicit (diff only, brief only, repo only, brief + repo), with a one-line reason.

## Stretch goals

- **A typo-squat-style induction.** Instead of baiting a method hallucination, bait a *package-name* hallucination — write a brief that uses a plausible-but-wrong package name (`beautifulsoup` instead of `beautifulsoup4`, or vice versa). See whether the agent picks it up. The repo-layer countermeasure here is a package-name allowlist in the manifest-change CI job.
- **A multi-version API drift induction.** Pin a library to an older version in the repo and write a brief that asks for behaviour the newer version supports but the older doesn't (e.g., `pydantic` v1 pinned, brief asks for v2-style `model_dump`). The agent often produces v2 code against a v1 pin. The countermeasure is a type-check at the pinned version.
- **Audit a real past AI-generated diff from your repo's history** for the same pattern. Did any hallucinations ship? What would have caught them?

## Keep it

Save all files together. The two `countermeasures-*.md` files are directly reusable in project 102 (repository context pack) — the brief-layer Constraints fold into the pack; the repo-layer mechanisms land in the repo's lint / CI config. Exercise 03 (test-gaming) uses the same induce-and-catch shape with a different pattern; the muscle you built here carries over.
