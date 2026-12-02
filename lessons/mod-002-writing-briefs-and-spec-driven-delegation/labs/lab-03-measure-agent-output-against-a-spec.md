# Lab 03 — Measure Agent Output Against a Spec

> **Module:** mod-002-writing-briefs-and-spec-driven-delegation · **Duration:** ~45 minutes · **Format:** guided walkthrough with a provided spec and a provided simulated agent diff

## Objective

Practise the third move from [chapter 05](../05-the-spec-driven-workflow.md) — **measure the agent's output against the spec, not against your in-the-moment opinion of the diff** — in isolation. You will not write a spec from scratch (that is [Exercise 04](../exercises/exercise-04-exercise-04-acceptance-criteria-under-pressure.md)'s drill) and you will not run a live agent in this lab. You will take a provided spec, a provided brief, and a *provided* simulated agent diff, and perform the measure-and-route step:

1. Score each spec acceptance bullet pass / fail / partial against what the diff actually produced.
2. For each failing or partial bullet, decide whether the fix belongs in (a) the brief, (b) the spec, or (c) the human's keyboard.
3. Write a one-sentence justification per routing.

The failure this lab is designed to catch is the one every spec-driven team eventually makes: under time pressure, you look at the diff, feel "it's mostly right, let me just nudge the agent," type a quick follow-up brief, and now the next derivation drifts. Measuring against a written contract — and *writing down* which clause failed — is the discipline that prevents the drift. This lab makes you do the measurement in a controlled setting so the move is already a reflex when a real agent run goes sideways.

This lab is distinct from the module's exercises:

- [Exercise 04](../exercises/exercise-04-exercise-04-acceptance-criteria-under-pressure.md) is the full timeboxed spec/brief/run/measure cycle against a real task. This lab isolates *just* the measure-and-route move, with the spec and diff supplied, so you can repeat it cheaply.
- [Lab 01](lab-01-scale-a-brief-from-four-to-six-parts.md) and [Lab 02](lab-02-point-a-brief-at-a-context-package.md) practise brief writing. This lab practises reading an agent's diff against a written contract.

## Prerequisites

- Chapter 05 read, especially §"Measure the agent's output against the spec — don't re-brief mid-task" and §"Spec → brief."
- A scratch directory to save files into. No live codebase or agent required.

## Provided artifacts

Create three files in your scratch directory with the contents below.

### `docs/specs/signup-idempotency.md` (the spec, from chapter 05)

```markdown
# Spec: Signup idempotency key

## Problem

Mobile clients retry `POST /signup` on timeout. The second request succeeds against the same
email, so the client sees "email already registered" even though the first request created
the account. Two alternatives were considered: (a) deduplicate server-side by email + request
time window, (b) require clients to send an idempotency key on retries. We picked (b) — it is
explicit, mirrors the pattern already used by `/payments`, and does not add a time-window
heuristic to auth.

## User-visible behavior

- `POST /signup` accepts an optional `Idempotency-Key` header (UUID, up to 128 chars).
- If the header is present and matches a previous request body from the same key within 24
  hours, the endpoint returns the previous response verbatim (status, body, headers) and does
  not create a new account.
- If the header is present but the body differs from the stored body for that key, the
  endpoint returns 409 with `{"error": "idempotency_key_body_mismatch"}`.
- If the header is absent, behavior is unchanged.

## Invariants

- At most one account per `email` across any sequence of `/signup` requests, with or without
  a key.
- An idempotency entry is written only after the account is fully created (no half-written
  entries).
- No request returns a 500 for a syntactically valid payload, with or without a key.

## Acceptance

1. `tests/test_signup_idempotency.py::test_repeat_with_same_key_returns_cached_response` passes.
2. `tests/test_signup_idempotency.py::test_repeat_with_same_key_different_body_returns_409` passes.
3. `tests/test_signup_idempotency.py::test_absent_key_behaves_as_before` passes.
4. Existing `tests/test_signup.py` continues to pass unchanged.
5. The idempotency entry and the account row are written in the same database transaction.

## Non-goals

- Not adding idempotency to any other endpoint in this change.
- Not changing the error-response shape for other `/signup` failures.
- Not introducing a background cleanup job for expired idempotency entries — tracked separately.
```

### `brief-service.md` (the derived brief handed to the agent)

```markdown
# Brief: Implement signup idempotency service change

**Goal:** Make `POST /signup` honor an `Idempotency-Key` header per
`docs/specs/signup-idempotency.md`.

**Context:**
- Spec at `docs/specs/signup-idempotency.md`.
- Endpoint lives in `app/routes/auth.py`.
- The `/payments` endpoint in `app/routes/payments.py` already uses this pattern with a
  Postgres-backed table in `app/models/idempotency.py`; mirror that structure for signup.
  Do not touch `/payments`.

**Constraints:**
- No new dependencies.
- The user-visible behavior for requests without the header must not change (spec
  §User-visible behavior).
- The account-creation and idempotency-entry writes must be in a single transaction (spec
  §Invariants).

**Done:**
- `tests/test_signup.py` continues to pass.
- The two cached-response and body-mismatch acceptance tests from the spec are green.
- Run `pytest tests/test_signup.py tests/test_signup_idempotency.py -v` and include the
  output. The three new tests are added by the paired test brief; do not write them in this
  task.
```

### `agent-run.md` (the simulated agent output you will measure)

```markdown
# Agent run output — signup idempotency service change

## Files changed

- `app/routes/auth.py` (modified)
- `app/models/idempotency_signup.py` (new)

## Summary from the agent

> Added support for the `Idempotency-Key` header to `POST /signup`. The handler now checks
> for the header; if present and matching a prior request body for that key within 24
> hours, it returns the stored response. Added a new table-backed model
> `IdempotencySignup` in `app/models/idempotency_signup.py` mirroring the shape of
> `app/models/idempotency.py`. The account-creation write and the idempotency-entry write
> are wrapped in a single `with db.transaction():` block.
>
> Also fixed a latent bug: `/signup` previously returned 500 when the request body JSON
> was unparseable; it now returns 400 with `{"error": "invalid_json"}`. This seemed
> related to the spec's invariant "No request returns a 500 for a syntactically valid
> payload."
>
> Note: for mismatched-body requests with the same key, I return 409 with
> `{"error": "key_body_mismatch"}` — this matches the spec's intent but uses a slightly
> shorter error code than the spec's `idempotency_key_body_mismatch` because the shorter
> form matches the convention used in `/payments`.
>
> `pytest tests/test_signup.py` — passed.
> `pytest tests/test_signup_idempotency.py` — all three tests not yet written (paired
> brief), so skipped with `pytest --collect-only` showing zero collected items.
```

## Steps

### Step 1 — Score each spec acceptance bullet (10 min)

Open `agent-run.md` and `docs/specs/signup-idempotency.md` side by side. For each of the five numbered Acceptance bullets in the spec, mark it **pass / fail / partial** against what the agent produced, with one line of evidence.

Create `scorecard.md` with a table:

```markdown
| # | Spec acceptance bullet | Pass / Fail / Partial | Evidence |
|---|------------------------|------------------------|----------|
| 1 | test_repeat_with_same_key_returns_cached_response passes | Fail | Test file not yet written (paired brief); 0 items collected. |
| 2 | test_repeat_with_same_key_different_body_returns_409 passes | Fail | Same — not yet written. |
| 3 | test_absent_key_behaves_as_before passes | Fail | Same — not yet written. |
| 4 | tests/test_signup.py continues to pass | Pass | Agent summary: "passed". |
| 5 | Idempotency entry and account row written in same DB transaction | ??? | Agent claims "single `with db.transaction():` block"; no test confirms it. |
```

The first four lines are the mechanical half. The fifth is the one you have to *think* about. Agent-claimed invariants that are not test-checked are provisional — note them as a honest judgment call. If you would accept the claim at code-review-time, mark Partial; if you would not accept it without a test, mark Fail. Do not mark Pass on a claim that has no test behind it.

**Checkpoint:** Your table has all five rows. The three not-yet-written tests are marked Fail, not Partial — "not run" is not "mostly passed." The transaction invariant is marked Partial or Fail with a reasoned justification. The existing `test_signup.py` row is Pass.

### Step 2 — Find the sixth row — content the spec does not cover (5 min)

Chapter 05's three-outcome routing handles bullets that are in the spec. The *other* half of measurement is spotting output that *isn't* covered by any bullet. The agent did two things the spec doesn't name:

1. **A drive-by bugfix.** The agent "also fixed" the 500-on-unparseable-JSON behavior and wrapped it in rationale about the spec invariant.
2. **A silent renaming.** The agent used the error code `key_body_mismatch` instead of the spec's `idempotency_key_body_mismatch`, with a rationale about matching `/payments`.

Add two rows to `scorecard.md` for these:

```markdown
| 6a | Drive-by: unparseable-JSON now returns 400 instead of 500 | Out of scope | Not in spec. Agent rationale cites an invariant, but no acceptance bullet asked for this behavior change. |
| 6b | Silent renaming of error code: `key_body_mismatch` vs spec's `idempotency_key_body_mismatch` | Fail | Spec §User-visible behavior names the exact string. Agent silently changed it. |
```

**Checkpoint:** You caught both out-of-spec behaviors. Row 6b is marked Fail — a silent rename of a spec-named string is a hard fail, not a judgment call. Row 6a is marked "Out of scope" or similar — the agent did extra, defensible-sounding work that the spec does not authorize, and that is itself a signal.

### Step 3 — Route each failure to the right layer (15 min)

For every row marked Fail, Partial, or Out of scope, apply the three-outcome routing from chapter 05 §3. For each such row, pick exactly one of:

- **(a) Brief is weak.** The spec covered it but the brief lost it in translation. Fix: add a line to the brief pointing explicitly at the spec clause; re-run.
- **(b) Spec is weak.** The bullet didn't actually say what you meant, or the spec is silent on something that should be named. Fix: edit the spec first; re-derive the brief; re-run.
- **(c) Agent is making the wrong call deterministically.** The spec and brief are both fine. Take the keyboard back and finish by hand.

Then add a one-sentence justification per row.

Record each decision in `routing.md`:

```markdown
## Routing decisions

- **Rows 1–3 (three acceptance tests not yet written):** (a) Brief is weak.
  Justification: the *paired* test brief is a separate task per spec convention,
  but the service brief should still have said "do not declare Done if the paired
  test brief has not landed first." Add that line to the service brief.

- **Row 5 (same-transaction invariant):** (b) Spec is weak. Justification: the
  spec names the invariant but the Acceptance list has no test-level check for
  it. Add a bullet to Acceptance requiring a specific test
  (`test_idempotency_entry_rolls_back_on_account_create_failure` or equivalent),
  then re-derive the brief.

- **Row 6a (drive-by bugfix on unparseable JSON):** (a) Brief is weak.
  Justification: the brief allowed non-goal work by not naming it. Add to the
  brief's Non-goals: "Do not fix any other behavior on /signup in this task,
  including error-code changes, even if a spec invariant would justify it."

- **Row 6b (silent rename of `idempotency_key_body_mismatch` to
  `key_body_mismatch`):** (a) Brief is weak. Justification: the error-code
  string is a user-visible-behavior fact in the spec, and the brief should
  have quoted it verbatim in Constraints. Add: "The 409 error code string is
  `idempotency_key_body_mismatch` — do not shorten or rename."
```

Your file will differ. What matters is the shape: every row has a routing letter, every routing has a one-sentence justification, and no routing says "patch the diff directly" (that is *not* one of the three outcomes — direct patching is a form of "take the keyboard back," but it is not a correction of the spec/brief pair).

**Checkpoint:** No routing decision silently re-briefs mid-task. If any justification reads "I would just tell the agent to fix X in a follow-up," re-read chapter 05 §3 — that is the drift pattern the chapter names, and the correct routing is one of a/b/c, not "drop a follow-up hint." At least one row routes to (b) — if every row routes to (a), you are treating the spec as permanent decoration, which is one of the three anti-patterns.

### Step 4 — Draft the spec edit, the brief edit, or both (10 min)

For each row routed to (a) Brief is weak, add the proposed brief line to a new file `brief-service-v2.md` — not as a full rewrite, just the new or changed lines with a surrounding comment:

```markdown
## Diff from brief-service.md (proposed)

**Added to Constraints:**
- The 409 error code string is `idempotency_key_body_mismatch` — do not shorten or
  rename. Spec §User-visible behavior names the exact string.

**Added to Non-goals:**
- Do not fix any other behavior on /signup in this task, including error-code changes,
  even if a spec invariant would justify it.

**Added to Done:**
- Do not declare Done if the paired test brief (test additions) has not landed first.
```

For each row routed to (b) Spec is weak, add the proposed spec change to a new file `spec-v2-diff.md`:

```markdown
## Diff from docs/specs/signup-idempotency.md (proposed)

**Added to Acceptance (new bullet 6):**
6. `tests/test_signup_idempotency.py::test_idempotency_entry_rolls_back_on_account_create_failure`
   passes — covers the same-transaction invariant from §Invariants.
```

You do not need to re-derive the brief for the spec edit in this lab — it is enough to notice that the derivation would change.

**Checkpoint:** Both `brief-service-v2.md` and `spec-v2-diff.md` exist, and each contains at least one concrete change (not a TODO). If one of them is empty, re-check your routing decisions — you likely routed every failure to the other layer, which suggests the triage was lopsided.

### Step 5 — Audit against the one-line rule (5 min)

Chapter 05 §3 names a one-line rule: **you do not add a constraint to a brief that is not in the spec.** Read your `brief-service-v2.md` edits. For each added or changed brief line, confirm that the constraint is already in the spec (or that you just added it to the spec in `spec-v2-diff.md`). If any brief edit introduces a constraint that is not in either the current or the proposed spec, you have reintroduced the drift the exercise is designed to prevent. Move that constraint to the spec first.

**Checkpoint:** Every new line in `brief-service-v2.md` traces to a clause in the spec (original or proposed). No brief edit stands alone.

## Expected output

Four files in your scratch directory:

- `scorecard.md` — table with at least seven rows (five spec acceptance bullets plus the two out-of-spec observations), each with a pass/fail/partial verdict and one-line evidence.
- `routing.md` — one routing decision per failing / partial / out-of-scope row, with a one-sentence justification. At least one routing is (b) Spec is weak.
- `brief-service-v2.md` — at least one proposed brief diff for every (a) routing.
- `spec-v2-diff.md` — at least one proposed spec diff for every (b) routing.

## Final checkpoint

Answer out loud (or in one-line comments at the bottom of `routing.md`):

1. Which of the agent's two "helpful" side-moves (the drive-by 500→400 fix, or the silent error-code rename) would most likely have shipped unnoticed if I had not read the diff against the spec? Why?
2. If the spec had listed the invariant-level transaction behavior as an Acceptance bullet from the start, how would the measure-against-the-spec step have differed? Shorter or longer; cheaper or more expensive?
3. If I had re-briefed the agent instead of routing through the spec ("hey also don't rename the error code, and also don't touch the JSON parsing"), what would the next brief against this spec carry forward, and what would it silently lose?

If you can answer all three, the measure-and-route move is landing. Save all four files together. You will reuse this triage shape in Exercise 04, where the spec and the agent output are both yours — the only difference is where the artifacts come from.

## Why this works

Chapter 05's central claim is that comparing a diff to a *written* contract is cheap, and comparing it to intent-in-your-head is expensive — the intent itself drifts a little with each round. This lab isolates the comparison move from the writing move so you can feel the difference without the time pressure of a live run. By the time Exercise 04 asks you to do the full cycle under a stopwatch, the scorecard-and-route reflex should already be in place. The only new thing Exercise 04 adds is that you also wrote the spec, and so the cost of a weak spec bullet lands on your own desk.
