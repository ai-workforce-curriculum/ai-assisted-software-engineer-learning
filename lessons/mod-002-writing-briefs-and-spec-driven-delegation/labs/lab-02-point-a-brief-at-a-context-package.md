# Lab 02 — Point a Brief at a Context Package

> **Module:** mod-002-writing-briefs-and-spec-driven-delegation · **Duration:** ~30 minutes · **Format:** guided walkthrough with provided artifacts

## Objective

Take a bloated brief that re-states repo-wide context, and shrink it by pointing at a small provided `CONTEXT.md` instead. You will not build a pack for a real repo in this lab — that's [Exercise 03](../exercises/exercise-03-exercise-03-build-a-context-package.md)'s job. You will practise the *pointer discipline* from [chapter 02](../02-the-reusable-context-package.md): any repo-wide fact belongs in the pack, and the brief references the pack by section instead of re-stating.

The failure this lab is designed to catch is the one every engineer hits the first time they adopt a pack: they write the pack, feel good, and then keep pasting the pack's contents into every brief out of habit. That defeats the entire point — two sources of truth that will drift apart within two weeks.

This lab is distinct from the module's exercises:

- [Exercise 03](../exercises/exercise-03-exercise-03-build-a-context-package.md) builds a pack from memory against a repo the learner actually works in and validates it by running two real briefs. This lab uses provided artifacts so the only move is converting re-statement into reference.
- [Lab 01](lab-01-scale-a-brief-from-four-to-six-parts.md) scales a brief's *shape*. This lab shrinks a brief's *content* against an external pack.

## Prerequisites

- Chapter 02 read, especially §"Pointing a brief at the pack" and the "worked excerpt" of `CONTEXT.md`.
- A scratch directory to save files into. No real codebase required.

## Starting artifacts

Create three files in your scratch directory with the contents below. Do not edit them yet.

### `CONTEXT.md`

```markdown
# CONTEXT.md

Read this before starting any task in this repo. Briefs reference sections here rather than repeating them.

## Architecture tour

- `src/api/`      — HTTP layer (FastAPI routers, request/response models).
- `src/domain/`   — Business logic. Pure Python, no HTTP or DB imports.
- `src/storage/`  — DB access, SQL, migrations. Wraps `domain/` types.
- `src/clients/`  — Outbound HTTP to third parties.
- `tests/`        — Mirrors `src/` one-for-one.

Request path: `src/api/<resource>.py` validates with a pydantic model, calls into
`src/domain/<resource>.py` for logic, which calls `src/storage/<resource>.py` for
persistence. `domain/` must never import from `api/` or `storage/` directly beyond
the thin repository interfaces in `src/domain/ports.py`.

Entrypoint: `src/api/main.py`. Settings: `src/config/settings.py`.

## Conventions

- Use `httpx` for all outbound HTTP. No `requests`, anywhere.
- Validate every inbound payload with pydantic. No hand-rolled validators.
- Errors in HTTP handlers return `{"error": "<message>", "field": "<name>"}` with
  the appropriate status. Domain-level errors raise typed exceptions from
  `src/domain/errors.py`; the API layer maps them to responses.
- Logging is `structlog`. No `print`. Log the request id on every line inside a
  request.
- Files under `src/clients/generated/` are produced by the codegen job; do not
  hand-edit.
- One public function per handler file in `src/api/`.

## Test-runner contract

- Run all tests:        `pytest -q`
- Run a single file:    `pytest -q tests/path/to/test_file.py`
- Run a single test:    `pytest -q tests/path/to/test_file.py::test_name`
- Lint:                 `ruff check .`
- Type-check:           `mypy src/`

A green run means: `pytest -q` ends with `N passed` and no `FAILED` or `ERROR`
lines; `ruff check .` exits 0; `mypy src/` exits 0. Warnings are not failures.
```

### `lab-02-before.md` (the bloated brief)

```markdown
# Brief: Add POST /api/webhooks/stripe signature-verification handler

**Goal:** Reject Stripe webhook deliveries whose `Stripe-Signature` header does
not match the shared secret, before any business logic runs.

**Context:** This is a FastAPI service. The `src/` directory contains `api/`,
`domain/`, `storage/`, `clients/`, and a `tests/` tree that mirrors `src/`
one-for-one. HTTP handlers live in `src/api/` (one file per resource) and
business logic lives in `src/domain/` — `domain/` must never import from `api/`
or `storage/` directly. We use `httpx` for outbound HTTP (do not reach for
`requests`), pydantic for inbound validation, and `structlog` for logging —
every log line inside a request must carry the request id. Error responses from
HTTP handlers use the shape `{"error": "<message>", "field": "<name>"}`.
Domain-level errors raise typed exceptions from `src/domain/errors.py` and the
API layer maps them to responses. Never hand-edit generated client code under
`src/clients/generated/`. Handler files in `src/api/` must have exactly one
public function. The new file is `src/api/webhooks_stripe.py`.

**Constraints:** No new dependencies. Signature verification uses the standard
library `hmac` module (do not pull in `python-stripe`). The Stripe webhook
secret comes from `settings.stripe_webhook_secret` (already defined in
`src/config/settings.py`). Invalid signature returns 400 with the standard
error shape.

**Done:** Add `src/api/webhooks_stripe.py` with the handler. Add
`tests/api/test_webhooks_stripe.py` covering valid-signature and
invalid-signature paths. Run the tests with `pytest -q tests/api/test_webhooks_stripe.py`
and include the output in the summary. Also run `ruff check .` and `mypy src/`
to confirm the full lint/type-check baseline is clean (both must exit 0; a green
run has `N passed` and no FAILED or ERROR lines from pytest).
```

### `lab-02-after.md` (empty file — you will fill it in)

Create an empty file; you will build the shrunken brief here.

## Steps

### Step 1 — Highlight the duplication (5 min)

Open `lab-02-before.md` and `CONTEXT.md` side by side. For every sentence or clause in the brief, ask: *is this fact already in `CONTEXT.md`?* Highlight (with comment lines, strikethrough, or a copy with marker annotations) every duplicated clause.

You should find at least five duplications. Candidates to look for:

- The architecture tour fragment in Context (`src/` layout, request path, module boundaries).
- Convention statements (`httpx` not `requests`, pydantic validation, logging shape, error-response shape, generated-client rule, one-public-function-per-handler rule).
- Test-runner contract (`pytest -q`, `ruff check .`, `mypy src/`, the shape of a green run).

**Checkpoint:** If you highlighted fewer than five duplications, read the before-brief and the context pack again — there are more. The brief re-states roughly fifteen separate facts that live in the pack.

### Step 2 — Write the Goal and task-specific Context (5 min)

Start `lab-02-after.md` with the Goal (unchanged from before) and a new Context section. The Context section should contain *only* information unique to this task:

- The new file path (`src/api/webhooks_stripe.py`).
- The specific prior art the agent should mirror (any existing webhook handler in `src/api/` — assume `src/api/webhooks_github.py` exists as a precedent).
- The specific secret key the handler reads (`settings.stripe_webhook_secret`).
- The pointer into the pack: `See CONTEXT.md before starting; architecture tour, conventions, and test-runner contract are authoritative.`

That's it. No convention re-statement. No test-runner commands. No "we use httpx not requests."

Target length for Context: 4–6 lines.

**Checkpoint:** Diff your Context section against the before-brief's Context paragraph. The after-version is roughly a third of the length. If it is longer than that, you are still re-stating pack contents.

### Step 3 — Write the Constraints section (5 min)

The Constraints section should contain only *task-specific* rules — things that would not apply to the *next* brief in this repo. In the before-brief, the Constraints section mixes genuinely task-specific rules ("use `hmac` not `python-stripe`", "secret comes from `settings.stripe_webhook_secret`", "invalid signature returns 400 with the standard error shape") with repo-wide ones ("No new dependencies" — this is actually repo-wide, but is often restated in briefs for emphasis).

Decide, for each constraint line, whether it is:

- **Task-specific:** keep it in the brief.
- **Repo-wide and already in the pack:** delete it; the pack carries it.
- **Repo-wide but *not* in the pack:** you have found a pack gap. Note it in a comment at the bottom of `lab-02-after.md` as `<!-- pack-gap: ... -->`. (This lab will not make you edit the pack — the discipline of noticing the gap is the practice.)

Target length for Constraints: 3–4 lines.

**Checkpoint:** None of your kept constraints repeat a sentence that appears in `CONTEXT.md`. If "use `httpx` not `requests`" appears in your Constraints, delete it — it's in `CONTEXT.md §Conventions`.

### Step 4 — Write the Done section (5 min)

The before-brief's Done section mixes task-specific done-criteria ("add `src/api/webhooks_stripe.py`", "cover valid and invalid signature paths", "run `pytest -q tests/api/test_webhooks_stripe.py`") with the repo-wide green-run definition (a `N passed` line, `ruff check .` exit 0, `mypy src/` exit 0, no FAILED or ERROR lines).

Split them:

- Keep the task-specific done-criteria in the brief.
- Replace the repo-wide green-run definition with the pointer: `Test-runner contract and definition of green: see CONTEXT.md §Test-runner contract. Include the pytest output in the summary.`

Target length for Done: 4–5 lines.

**Checkpoint:** Your Done section does not define what a green run looks like. If it says "no FAILED or ERROR lines" or "ruff exits 0," delete that content — it's in the pack.

### Step 5 — Final audit against chapter 02's rule (5 min)

Chapter 02 §"Pointing a brief at the pack" says: *the brief doesn't duplicate the pack. It points at it.* Read `lab-02-after.md` end to end and confirm, mentally, that if you *deleted* `CONTEXT.md`, the brief would no longer be executable — because load-bearing context now lives only in the pack.

Then confirm the inverse: if `CONTEXT.md` were somehow visible to the agent but the brief's reference to it were deleted, the agent would not know the pack existed and would guess at conventions. The *pointer* is the load-bearing link; it is not optional.

**Checkpoint:** The after-brief contains at least one explicit `See CONTEXT.md §<section>` reference. It contains no sentence that duplicates a sentence in `CONTEXT.md`. Any pack-gap comments at the bottom name real things the pack should carry but doesn't.

## Expected output

A `lab-02-after.md` in your scratch directory with roughly this shape:

```markdown
# Brief: Add POST /api/webhooks/stripe signature-verification handler

**Goal:** <unchanged from before>

**Context:**
- New file: `src/api/webhooks_stripe.py`.
- Mirror the shape of `src/api/webhooks_github.py` (existing precedent for a
  webhook handler in this repo).
- The shared secret lives at `settings.stripe_webhook_secret` in
  `src/config/settings.py`.
- Read `CONTEXT.md` before starting; architecture tour, conventions, and
  test-runner contract are authoritative.

**Constraints:**
- Use the standard library `hmac` module for signature verification. Do not
  pull in `python-stripe`.
- Invalid signatures return 400. (Error response shape: see CONTEXT.md §Conventions.)

**Done:**
- Handler lives in `src/api/webhooks_stripe.py`.
- `tests/api/test_webhooks_stripe.py` covers both the valid-signature and
  invalid-signature paths.
- Run `pytest -q tests/api/test_webhooks_stripe.py` and paste the output in the
  summary. Definition of green: see CONTEXT.md §Test-runner contract.

<!-- pack-gap: (any you found) -->
```

The exact wording will differ. What matters is the shape:

- Context: 4–6 lines, at least one `CONTEXT.md` pointer, no convention re-statement.
- Constraints: 3–4 lines, task-specific only.
- Done: 4–5 lines, task-specific done-criteria plus a pointer for the green-run definition.
- Any pack-gaps noted as comments at the bottom.

Line-count comparison with the before-brief:

```
wc -l lab-02-before.md lab-02-after.md
```

Before: ~25 lines of brief body. After: ~15 lines of brief body. Roughly a third shorter, and the removed third was the noise that would have appeared in *every* brief for this repo.

## Final checkpoint

Answer these three questions out loud (or in one-line comments at the bottom of `lab-02-after.md`):

1. If my teammate wrote a *different* brief against this same `CONTEXT.md` tomorrow (say, for `POST /api/webhooks/twilio`), which of my Context or Constraints lines would they have to copy-paste? If the answer is more than one, I am still over-stating the brief.
2. Which pack-gap (if any) did I notice while shrinking this brief? Is the gap worth closing in the pack right now?
3. If I accidentally pointed at a `CONTEXT.md` section that doesn't exist (typo in the section name), how would the agent surface that? If the answer is "it wouldn't — it would silently proceed with its guess," what one line could I add to the brief to catch the typo?

If you can answer all three, the pointer discipline is landing. Save `lab-02-after.md` next to `CONTEXT.md` and `lab-02-before.md`. You will use the *shape* of this shrunk brief (not the content) as the baseline for Exercise 03, where you'll do the same move against a real repo.

## Why this works

Chapter 02's claim is that the payoff from a context pack compounds. The first brief is a little shorter; the tenth is dramatically shorter and more consistent. The only way to earn that payoff is to never re-state the pack in a brief — because the moment you do, you have two sources of truth and one will silently drift. This lab makes you feel the before/after on a single brief so that when you write the next ten, the instinct to re-state has already been replaced by the instinct to point.
