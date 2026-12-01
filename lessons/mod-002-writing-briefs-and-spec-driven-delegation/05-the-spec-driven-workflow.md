# 05 — Spec-Driven Delegation

The previous four chapters taught the brief: how to scale it ([`01-scaling-the-brief.md`](01-scaling-the-brief.md)), how to carry context with it ([`02-the-reusable-context-package.md`](02-the-reusable-context-package.md)), how to shape it for a ticket, a bug, or a design-doc paragraph ([`03-three-brief-genres.md`](03-three-brief-genres.md)), and how to catch it failing ([`04-five-brief-failure-modes.md`](04-five-brief-failure-modes.md)). This chapter changes the frame. The brief is not the primary artifact. The *spec* is.

In the 2026-12 posting sample for this role, three employers name spec-driven development explicitly in their requirement bullets — Caterpillar's Senior Technical Product Owner (Spec-Driven Dev), Tech Holding's Software Engineer, Spec-Driven AI Development, and Nordavo's Agentic AI Engineer posting. Three out of thirty is not a majority; it is enough to establish that "write the spec, then derive the brief" is a named discipline in the industry, not a curriculum invention. The craft the three postings point at is the same craft, under different titles.

## Why this matters

A brief is an instruction: *do this thing.* A spec is a contract: *the output must satisfy these properties.* The two are easy to conflate, especially when the task is small, and the conflation is expensive at exactly the moment it gets expensive to recover — mid-task, when the diff has come back and doesn't match what you meant.

If your only artifact is the brief, three things happen at the second-pass review:

- You re-read the brief and it is still consistent with the diff — the gap is between the brief and what you actually wanted. Now you are writing a new brief against a target that lives only in your head.
- You issue a follow-up brief with a new constraint the original brief did not name. The next task inherits a brief that silently contradicts the one before it.
- A second person reviews the diff and cannot tell whether the agent met the bar, because the bar is not written down.

A spec moves the bar out of your head and onto disk, where a reviewer — human or future-you — can check it. The brief becomes a derivation from the spec, scoped to one task. When the diff is wrong, you don't re-brief blindly; you compare the diff to the spec and ask which clause is unmet. That difference — comparing to a written contract, not iterating against a moving target — is what the three postings are hiring for.

## 1. Write the spec first

Before the agent runs. Not before the pull request opens — before the first brief is written. The spec exists so that the first brief has something to derive from.

A workable spec has five parts, in roughly this order:

- **User-visible behavior.** What changes from the outside. One or two paragraphs; what a user, a caller, or an operator will observe that is different after the change ships. If you cannot name a user-visible change, you are specifying an implementation, not a behavior.
- **Invariants the system must preserve.** The properties that stay true before, during, and after this change. Example invariants: "no request returns a 500 for a syntactically valid payload", "the audit log contains one row per successful write", "unauthenticated users never read another tenant's data". Invariants are what a review would catch if they broke — writing them down turns a vigilance check into a mechanical one.
- **Acceptance.** Named or described tests, specified concretely enough that a reader can tell if they pass. Prefer references to test files or test names over prose where the repo supports it; prose ("a POST with an unknown field returns 400 and does not create a row") is acceptable when the test doesn't yet exist.
- **Non-goals.** What this change is explicitly *not* doing. Non-goals cost one line each and prevent an entire class of scope creep: "not refactoring `auth.py`", "not changing the rate-limit policy", "not adding retry logic in this change — see spec `rate-limits-v2`".
- **A short "how we got here" paragraph**, for non-trivial work. Three to five sentences on the problem that prompted the spec, the obvious alternatives, and why this behavior over them. This paragraph is for the reviewer who reads the spec three weeks later and asks "why not the other way?" If that reviewer is you, you still need the paragraph — your memory of the trade-off is less reliable than you expect.

The spec is written for a *human reviewer first*. That ordering matters: if the first reader is an agent, you will write the spec in the voice of an instruction, and you will end up with a brief wearing a spec's hat. Write it as if the only reader is a senior engineer who was not in the design conversation. The brief is derived *from* the spec, after the spec has been reviewed.

## 2. Review the spec before the agent runs

A spec that nobody reads is a spec that only exists after the fact. Review it the way you would review a design doc: deliberately, before work starts, with the authority to say "no, this is wrong".

The review question that catches the most problems is cheap: **can you defend this spec in 60 seconds to someone who has not read it?** If the answer is "I'd need to walk through three files first", the spec is leaning on context the reviewer won't have. If the answer is "obviously, because…" and the because is a single clause the spec itself does not state, that clause belongs *in* the spec. The 60-second defense is the test; what you add to pass it is the fix.

Three defects a pre-run spec review catches cheaply:

- **Contradictions.** A spec that says "no breaking API changes" in the invariants section and "rename `authenticate()` to `verify_credentials()`" in the user-visible behavior section has a decision left unmade. One of the two has to yield. Catching this at review costs a minute; catching it in a diff costs a round-trip.
- **Missing invariants.** The invariants section is the one most prone to "surely the agent knows that". The spec reviewer's job is to ask "would this spec permit a diff that broke the audit log / the tenant isolation / the idempotency guarantee?" If the answer is yes, the invariant goes in the spec. The invariants section grows as the system does; it does not shrink.
- **Acceptance that reads as "it should work".** Chapter 03 in mod-001 ([`../mod-001-a-first-task-with-a-coding-agent/03-the-four-part-brief.md`](../mod-001-a-first-task-with-a-coding-agent/03-the-four-part-brief.md)) names "it should work" as the worst Done section; the same test applies to spec acceptance. If the acceptance for a behavior is a sentence a reviewer could not turn into a test, the spec is not yet done.

Who reviews? On a team, a senior engineer, the on-call for the subsystem, or a product owner if the change is externally visible. Solo, you-ten-minutes-later is a surprisingly useful reviewer — write the spec, go do something else for ten minutes, come back and read it as if you had not written it. The number of contradictions and hand-waves that become visible in that second read is high.

## 3. Measure the agent's output against the spec — don't re-brief mid-task

The third move is the one that pays back the first two. When a diff comes back wrong, do not type a new brief. Open the spec.

The question at review is always the same: **which clause of the spec is unmet?** Three outcomes fall out:

- **The spec is met, and you don't like the result.** The spec was wrong — it did not capture what you actually wanted. Fix the spec first, then re-derive the brief. Fixing the brief alone leaves a spec on disk that disagrees with the code and will mislead the next task.
- **The spec is unmet in a clause the brief covered.** The brief is the problem — it under-specified, mis-emphasized, or contradicted the spec. Correct the brief, point at the specific spec clause, and re-run.
- **The spec is unmet in a clause the brief did not cover.** The brief was derived incompletely from the spec. The fix is to the brief, not to the spec; the spec was right, the derivation was lossy.

Mid-task re-briefing without routing through the spec is how specs drift. The pattern is familiar: the diff is 80% right, you add a sentence to the follow-up brief to fix the remaining 20%, the next task inherits a new brief with a new constraint the spec never saw, and three tasks later the spec and the running code disagree on a detail nobody wrote down. By task ten, the spec is wallpaper. The discipline is simple to name and hard to hold: **every correction routes through the spec**. If the spec is right, correct the brief. If the spec is wrong, fix the spec, then correct the brief.

A useful one-line rule: **you do not add a constraint to a brief that is not in the spec.** If you find yourself writing "and also, don't change the response format for existing clients" into a follow-up brief, pause — that constraint is an invariant the spec should have named. Add it to the spec, then add it to the brief. The spec stays the contract. The brief stays the derivation.

## Spec → brief

The relationship between the two artifacts, written out plainly:

- **One spec can produce multiple briefs.** A feature that touches a service, a schema, and a test suite is three briefs derived from one spec. Each brief references the spec and names the slice of it that brief is responsible for. The spec is the shared bar; the briefs are the shards.
- **A brief must not invent constraints the spec doesn't name.** If a constraint matters, it is an invariant — put it in the spec. If it is only relevant to this one task (e.g., "touch only `signup_service.py`"), it is a scope boundary, not an invariant, and it belongs in the brief's Context or Constraints sections. The test is whether the constraint should still be true for the *next* brief derived from the same spec. If yes, it is a spec invariant; if no, it is a brief-local scope line.
- **Acceptance criteria in the brief are the spec's acceptance criteria, scoped to this task.** You do not re-invent acceptance per brief. You *select* from the spec's acceptance list the subset relevant to this brief, and point at the test names or behaviors. If a brief needs acceptance the spec does not have, the spec is incomplete — add the acceptance to the spec first.

Put the three rules together and the derivation is almost mechanical: brief goal names a slice of the spec's user-visible behavior; brief context points at the spec file and the slice; brief constraints are spec invariants scoped to the touched files plus any scope boundaries unique to this task; brief Done section selects from the spec's acceptance.

## Why this works

- **The spec is reviewable by a human whose job is to catch missing requirements.** Design review is a known-good discipline. Framing agent work the same way lets the organization reuse a muscle it already has — spec review has a known shape, a known cadence, and known outputs. Brief review alone does not; a brief is too small and too task-local to anchor a review conversation.
- **A spec that outlives a sprint lets ten briefs stay consistent across ten agent sessions.** When five tasks derive from one spec, they share invariants without any one task having to carry them explicitly. The context the spec encodes is reused — the same reuse argument [`02-the-reusable-context-package.md`](02-the-reusable-context-package.md) makes for repo-level context applies, at feature scope, to the spec.
- **Measuring against a spec is cheaper than chasing a diff.** A diff you measure against a written contract fails or passes in minutes. A diff you measure against intent-in-your-head fails slowly, over multiple follow-ups, and the slowness is compounded by the fact that the intent itself shifts a little with each round. The spec stops the drift by being the thing that doesn't move unless you move it on purpose.

## A worked example

A small feature: the application has a `/signup` endpoint. Product wants an idempotency key accepted on the endpoint so clients retrying after a timeout do not create duplicate accounts. The spec file lives in-repo as `docs/specs/signup-idempotency.md`.

```markdown
# Spec: Signup idempotency key

## Problem
Mobile clients retry POST /signup on timeout. The second request succeeds against the same email,
so the client sees "email already registered" even though the first request created the account.
Two obvious alternatives were considered: (a) deduplicate server-side by email + request-time window,
(b) require clients to send an idempotency key on retries. We picked (b) — it is explicit, is the
pattern already used by /payments, and does not add a time-window heuristic to auth.

## User-visible behavior
- POST /signup accepts an optional `Idempotency-Key` header (UUID, up to 128 chars).
- If the header is present and matches a previous request body from the same key within 24 hours,
  the endpoint returns the previous response verbatim (status, body, headers) and does not create
  a new account.
- If the header is present but the body differs from the stored body for that key, the endpoint
  returns 409 with `{"error": "idempotency_key_body_mismatch"}`.
- If the header is absent, behavior is unchanged.

## Invariants
- At most one account per `(email)` across any sequence of /signup requests, with or without a key.
- An idempotency entry is written only after the account is fully created (no half-written entries).
- No request returns a 500 for a syntactically valid payload, with or without a key.

## Acceptance
- `tests/test_signup_idempotency.py::test_repeat_with_same_key_returns_cached_response`
- `tests/test_signup_idempotency.py::test_repeat_with_same_key_different_body_returns_409`
- `tests/test_signup_idempotency.py::test_absent_key_behaves_as_before`
- Existing `tests/test_signup.py` continues to pass unchanged.

## Non-goals
- Not adding idempotency to any other endpoint in this change.
- Not changing the error-response shape for other /signup failures.
- Not introducing a background cleanup job for expired idempotency entries — tracked separately.

## Open questions
- Storage backend for the idempotency table: Redis (short-TTL) vs. Postgres? Default to Postgres
  unless the review disagrees; the /payments implementation uses Postgres.
```

Two briefs derive from that spec.

**Brief 1 — implement the service change.**

> **Goal:** Make `POST /signup` honor an `Idempotency-Key` header per `docs/specs/signup-idempotency.md`.
>
> **Context:** Spec at `docs/specs/signup-idempotency.md`. Endpoint lives in `app/routes/auth.py`. The /payments endpoint in `app/routes/payments.py` already uses this pattern with a Postgres-backed table in `app/models/idempotency.py`; mirror that structure for signup. Do not touch /payments.
>
> **Constraints:** No new dependencies. The user-visible behavior for requests without the header must not change (spec §User-visible behavior). The account-creation and idempotency-entry writes must be in a single transaction (spec §Invariants).
>
> **Done:** `tests/test_signup.py` continues to pass. The two cached-response and body-mismatch acceptance tests from the spec are green. Run `pytest tests/test_signup.py tests/test_signup_idempotency.py -v` and include the output. The three new tests are added by the paired brief; do not write them in this task.

**Brief 2 — add the integration test.**

> **Goal:** Add the three integration tests named in `docs/specs/signup-idempotency.md` §Acceptance.
>
> **Context:** Spec at `docs/specs/signup-idempotency.md`. Test file is new: `tests/test_signup_idempotency.py`. Existing signup tests in `tests/test_signup.py` use the `client` fixture from `tests/conftest.py`; use the same fixture. The idempotency table model will be introduced by the paired service brief — write the tests against the spec's behavior, not against an implementation you can read.
>
> **Constraints:** Three tests, named exactly as in the spec §Acceptance. No test touches /payments. No assertions about response headers unless the spec names them.
>
> **Done:** `pytest tests/test_signup_idempotency.py -v` runs. The tests may fail if run before the service change lands — that is expected. Include the pytest output in the summary.

Two things to notice about the paired briefs. First, each one cites the spec by path, not by prose — the spec is the contract, the brief is the slice. Second, neither brief invents an invariant or an acceptance clause; everything substantive traces to a section of the spec. If the review of Brief 1 surfaces "the `Idempotency-Key` should also be case-insensitive", that is a spec change, not a brief change, and both briefs re-derive.

## Where the spec lives

In-repo, as a markdown file, under `docs/specs/` or `spec/` depending on the repo's convention. The exact folder is less important than the three properties:

- **In-repo.** Not in a wiki, not in a design-doc tool the agent cannot read, not in Slack. The brief references the spec by relative path; the agent reads it in the same filesystem call it reads the code. Specs out of the repo are specs the agent cannot verify against.
- **Versioned with the code.** The spec and the code change in the same pull request where the change is non-trivial. A spec at `main` describes the behavior at `main`. A spec at a feature branch describes the behavior that branch is proposing.
- **Structured.** Problem / User-visible behavior / Invariants / Acceptance / Non-goals / Open questions, in that order. Use the same headings every time; reviewers learn to scan them.

[GitHub Spec Kit](https://github.com/github/spec-kit) packages this workflow — spec templates, a derivation flow from spec to tasks, prompts that drive an agent through the derivation — if you want a ready-made shape. It is not required. A plain markdown file with the six headings above, committed next to the code, is enough to start. Over-prescribing the tooling is how teams end up with an adopted tool and no changed behavior; the behavior is write-first, review-before-run, measure-against. The tool, if any, is the scaffolding.

## Anti-patterns

- **The spec *is* the brief.** The spec names the files to change, the function signatures to add, and the lint rules to follow. It reads like an implementation plan, not a contract. Two signs you are here: the spec references files by path in the user-visible-behavior section, and the invariants section is empty. The fix is to delete the implementation details from the spec and let the brief re-introduce them scoped to a task. A spec that reads like a brief does not survive the second task derived from it.
- **The spec exists but no one reads it before the agent runs.** The team has adopted spec-driven development on paper. Specs get written, often after the brief, often after the first run. The spec serves as post-hoc documentation. This is the worst of both worlds: the cost of writing specs with none of the review leverage. The fix is procedural — the spec is reviewed before the first brief runs, or the spec is not real.
- **Re-briefing mid-task without updating the spec.** Each follow-up brief adds a small constraint or a small acceptance tweak directly, bypassing the spec. By task four, the spec on disk and the behavior in code disagree, and nobody is sure which is authoritative. The fix is the one-line rule from section 3: every correction routes through the spec. Either the spec changes and the brief re-derives, or the brief changes within the spec's existing constraints.

A spec-driven workflow that holds against these three anti-patterns is what the Caterpillar, Tech Holding, and Nordavo postings are naming when they list "spec-driven" as a required skill. The workflow is not writing more documents. It is moving the acceptance bar out of your head and onto disk, reviewing it before an agent acts on it, and measuring against it when the agent is done. Everything else — the exact folder, the exact template, the exact review cadence — is adjustable. The three moves are not.

The exercise that proves this chapter stuck is [`exercises/exercise-04-exercise-04-acceptance-criteria-under-pressure.md`](exercises/exercise-04-exercise-04-acceptance-criteria-under-pressure.md), where you write acceptance under time pressure and see which of the five failure modes from [`04-five-brief-failure-modes.md`](04-five-brief-failure-modes.md) you default to when hurried. Review discipline against AI-generated diffs is the subject of [`../mod-003-reviewing-ai-generated-code/`](../mod-003-reviewing-ai-generated-code/); the repo-level long-lived context that specs live alongside is [`../mod-004-repository-level-context/`](../mod-004-repository-level-context/); and the capstone project [`../../projects/project-101-five-delegated-tasks-portfolio/`](../../projects/project-101-five-delegated-tasks-portfolio/) is where you ship five real tasks against briefs you derived from specs you wrote first.

## Summary

- A brief tells an agent what to do; a spec defines what the output must satisfy. The brief is derived from the spec, not the other way around.
- Three employers in the 2026-12 posting sample for this role name spec-driven development explicitly (Caterpillar, Tech Holding, Nordavo). The workflow is a named industry discipline, not a curriculum invention.
- The three moves: **write the spec first** (User-visible behavior / Invariants / Acceptance / Non-goals / how-we-got-here), **review the spec before the agent runs** (60-second defense, catch contradictions and "it should work" acceptance), and **measure the output against the spec, not against your intent in the moment** (every correction routes through the spec).
- One spec can produce multiple briefs; a brief must not invent constraints the spec doesn't name; acceptance in the brief is a scoped selection from the spec, not reinvented per task.
- Specs live in-repo, versioned with the code, with consistent headings a reviewer can scan. Packaged tools like GitHub Spec Kit are optional; the discipline is not.
- The three anti-patterns to watch for: the spec *is* the brief, the spec exists but goes unread before the run, and mid-task re-briefing that bypasses the spec. Each one keeps the cost of specs without delivering the leverage.
