# 01 — Scaling the Brief: From One-Line Fix to Multi-File Feature

Mod-001 chapter 03 gave you the four-part skeleton — Goal, Context, Constraints, Done — and showed it on a single-endpoint task. That shape is the floor. It is also the shape you stop trusting the first time you try to hand an agent a multi-file feature and get back a diff that is technically correct, touches four files it shouldn't have, and ignores two edge cases you would have caught in review. The skeleton didn't fail. You outgrew it. This chapter adds the two sections that make the brief scale, and renames two of the originals so the structure holds up under load.

## Why this matters

A one-line fix forgives a loose brief. A multi-file feature does not. Every piece of ambiguity in a four-line brief gets multiplied by the number of files, services, and seams the agent has to touch. Scope creep, missed edge cases, and "well, I assumed…" all cost more in a 200-line diff than in a 20-line diff, because the review takes longer and the revert is uglier.

The fix is not a longer brief. It is a brief with more *sections*, each doing a specific job. The shape stays identical whether the task is a one-line fix or a cross-cutting feature; what changes is the density under each heading. That uniformity is what makes the skeleton trainable — your reviewers, your teammates, and the agent all learn to read briefs the same way.

## The six-part brief, when you need it

For anything bigger than a trivial fix, use this full skeleton:

1. **Goal** — one sentence; the outcome, not the instructions. (Unchanged from mod-001.)
2. **Context package** — the files, conventions, prior art, and domain notes the agent can't see on its own. When Context outgrows a paragraph, call it a *context package*. Chapter 02 is the full treatment.
3. **Constraints** — falsifiable rules the output must obey. (Unchanged from mod-001.)
4. **Acceptance criteria** — the bar you'll accept the diff against. When Done is more than one bullet, call it *acceptance criteria*.
5. **Boundary conditions** — edge cases, failure modes, inputs the system should refuse, and states the diff must not be able to produce.
6. **Non-goals** — things that look adjacent to the goal but are explicitly out of scope for *this* task.

Goal, Context package, Constraints, Acceptance criteria, Boundary conditions, Non-goals. Six headings. The first four scale directly from mod-001; the last two are new, and both earn their keep in review.

The two renames — Context → Context package, Done → Acceptance criteria — are not cosmetic. They signal to the reader (and to you, writing it) that a paragraph won't cover it anymore. If you find yourself writing a one-line Context package, collapse it back to Context. The skeleton flexes.

## Boundary conditions pay for themselves

Constraints say *what the diff must not violate*. Boundary conditions say *what the running code must handle*. The distinction matters:

- **Constraint:** "Don't add a new dependency."
- **Boundary condition:** "An empty request body should return a 400, not a 500."

Both belong in the brief. They answer different questions in review. Constraints get checked against the *diff*; boundary conditions get checked against the *behavior*.

Boundary conditions are the section that turns a two-pass review into a one-pass review on larger tasks. Without them, you read the diff, think "wait, what happens if the input list is empty?", go back to the agent, wait for a second pass, and re-review. With them, the agent writes the empty-list branch the first time and ships a test for it. The time cost of writing three boundary bullets is a fraction of the time cost of one round-trip.

A useful prompt when drafting this section: *what inputs would a malicious or careless caller send?* Then: *what states must this code never leave the system in?* Partial writes, orphaned rows, double-charged users, half-sent emails — the states you'd notice were wrong in a postmortem but not necessarily in a diff.

## Non-goals are load-bearing

A brief without non-goals is a brief with an implicit "everything adjacent is fair game." Mod-001 chapter 04 lists unbounded scope as one of the first-task failure modes, and it stays a failure mode forever; it just gets more expensive as the task grows. Non-goals are the first line of defense against scope creep.

A non-goal is any work that:

- Would be reasonable to do *eventually* but should not happen in this diff.
- Looks like it belongs in this task from a distance but doesn't actually belong.
- The agent might add out of helpfulness — refactors, drive-by fixes, "while I was in there" cleanups.

Examples:

- "Don't refactor the existing retry logic in `client.py`; use it as-is even if it looks awkward."
- "Don't add admin UI for toggling this feature; a config flag is sufficient for now."
- "Don't backfill historical rows; only new writes need to conform to the new shape."

Non-goals are often the single highest-leverage lines in the brief. They do not describe work. They describe *the absence of work*, which is the thing a reviewer cannot easily add after the fact.

## Three brief sizes, same shape

Here is the same skeleton at three scales. The density changes; the shape does not.

### One-line fix

> **Goal:** The timestamp in the admin footer should read in the viewer's timezone, not UTC.
>
> **Context package:** `web/templates/admin/_footer.html`. We render timestamps through the `fmt_dt` helper in `web/utils/time.py`; it already takes a `tz` kwarg.
>
> **Constraints:** No new dependencies. Don't touch other templates.
>
> **Acceptance criteria:** Viewing `/admin` from a non-UTC browser shows the local time. Existing snapshot test `tests/web/test_admin.py::test_footer_renders` still passes.
>
> **Boundary conditions:** If the viewer's timezone can't be determined, fall back to UTC (don't crash, don't show the server's timezone).
>
> **Non-goals:** Don't change the timestamp format. Don't add a user preference for timezone.

Six headings, twelve lines. For a task this small, Boundary conditions and Non-goals read as almost insulting in their obviousness — which is exactly why they're worth writing down. The "fallback to UTC" line prevents a crash. The "don't add a user preference" line prevents a half-day of yak-shaving.

### Single-file feature

> **Goal:** Add a `POST /api/exports` endpoint that enqueues a CSV export of the caller's own orders and returns a job ID.
>
> **Context package:** The route goes in `api/routes/exports.py` (new file). We enqueue background work via `jobs.enqueue(job_name, payload)` — see `api/routes/reports.py` for the pattern. Auth is handled by the `@require_user` decorator in `api/auth.py`; apply it. Job workers live under `workers/`; you are *not* writing the worker in this task.
>
> **Constraints:** No new dependencies. The route handler stays under 60 lines. Response shape must match the existing `{"job_id": "...", "status": "queued"}` from `reports.py`.
>
> **Acceptance criteria:**
> - `POST /api/exports` with a valid session returns 202 and a job ID.
> - A new test file `tests/api/test_exports.py` covers the happy path and the auth-failure path.
> - `pytest tests/api/test_exports.py -v` passes; include the output in your summary.
>
> **Boundary conditions:**
> - Unauthenticated requests return 401, not 500.
> - Requests with a body are ignored (the export is always "my orders"); don't 400 on unexpected body fields, just drop them.
> - Two rapid requests from the same user should both succeed and return distinct job IDs — no dedup logic in this task.
>
> **Non-goals:** Don't implement the worker. Don't add a `GET /api/exports/{id}` status endpoint (separate ticket). Don't add rate-limiting (handled at the gateway).

Same six headings. More to say under each.

### Multi-file feature

See the worked example below.

Read the three side by side. The shape is identical. The density scales with the blast radius of the change, which is exactly what you want: the brief grows where the risk grows, not uniformly.

## Worked example: a rate-limit middleware across the HTTP API

The task: add a per-user rate limit to the HTTP API. This is a plausible multi-file feature — it touches a middleware module, a route or two for opt-out, a config file, a migration for persistent counters, and a test file. The exact framework doesn't matter; assume a Python web app using a Flask-like framework with middleware support. The shape of this brief would be identical in Express, Rails, or Go.

> **Goal:** Enforce a per-user rate limit of 60 requests per minute across the HTTP API, returning 429 with a `Retry-After` header when exceeded, so that a single misbehaving client cannot degrade service for everyone else.
>
> **Context package:**
> - Middleware lives under `api/middleware/`. Registration happens in `api/app.py` via `app.register_middleware(...)`. Follow the existing shape of `api/middleware/request_id.py`.
> - Identify the caller via the `user_id` attached to the request by `api/middleware/auth.py`. Unauthenticated requests are identified by the source IP (there is already an `request.client_ip` property).
> - Use Redis for the counter store. The app already has a configured client at `api/clients/redis.py`; do not instantiate a new one.
> - Config values go in `config/defaults.yaml` under a new `rate_limit:` section. The config loader in `api/config.py` picks these up automatically — don't modify the loader.
> - One migration is needed: a Redis key-prefix is reserved via `migrations/redis/` (see `migrations/redis/0004_cache_prefix.py` for the pattern). You are *reserving a prefix*, not creating tables.
> - Tests go in `tests/api/middleware/test_rate_limit.py` (new file). Use the fake Redis fixture `fake_redis` from `tests/conftest.py`.
>
> **Constraints:**
> - No new runtime dependencies. If you need a token-bucket implementation, write it; do not pull one in.
> - The middleware adds no more than 2 ms of overhead on a cache hit. (Rough target; measured via the existing `tests/perf/` smoke, not a strict gate.)
> - Public response shapes for existing endpoints must not change on the success path.
> - `429` responses must include `Retry-After` (seconds) and a JSON body `{"error": "rate_limited", "retry_after": <seconds>}`.
> - The limit value is configurable via `rate_limit.per_minute`; the default is 60.
>
> **Acceptance criteria:**
> - A new middleware `api/middleware/rate_limit.py` is registered in `api/app.py` after auth and before routing.
> - `tests/api/middleware/test_rate_limit.py` covers: under-limit passes, over-limit returns 429 with `Retry-After`, per-user isolation (user A hitting the limit does not affect user B), and unauthenticated requests are limited by IP.
> - `pytest tests/api/middleware/test_rate_limit.py -v` passes; include output in the summary.
> - The full test suite (`pytest`) still passes.
>
> **Boundary conditions:**
> - If Redis is unreachable, the middleware *fails open* — requests pass through, and a warning is logged. The API must not go down because the rate-limit store is down.
> - Clock skew between app nodes must not cause spurious 429s; use a fixed window pinned to Redis's own time, not local wall-clock.
> - A user hitting the limit on request 61 and retrying at second 59 should still get 429; the window does not reset on failed requests.
> - The counter key must expire (TTL ≈ window + small buffer); the diff must not produce keys that live forever.
>
> **Non-goals:**
> - No admin UI for viewing or resetting a user's counter.
> - No per-endpoint custom limits — one global limit this task. The config schema should leave room for per-route overrides later, but don't implement them.
> - No burst/leaky-bucket semantics; a fixed window is sufficient for this iteration.
> - No metrics export beyond the existing request logger. A Prometheus counter for `rate_limit_exceeded_total` is a reasonable follow-up, not this task.
> - Do not change `api/middleware/auth.py` or `api/clients/redis.py`.

Count the lines spent on each section. Goal is still one sentence. Context package is the longest section, because this task touches the most surface area — exactly what chapter 02 will dig into. Constraints and Acceptance criteria are concrete and falsifiable. Boundary conditions are the section a less-careful author would skip, and they are the section that will save the review: "fails open on Redis outage" alone prevents an incident. Non-goals are doing the quiet work of keeping the diff from ballooning into "while I was in there, I also added a metrics counter and a per-route override and an admin page."

If you strip any one of the six sections from this brief, you can predict the failure mode. Strip Boundary conditions and you'll get a middleware that takes down the API when Redis blips. Strip Non-goals and you'll get a 600-line diff with a half-built admin page. The brief is doing specific jobs; each heading is load-bearing.

## When to collapse back to four parts

Not every task needs six headings. If Boundary conditions and Non-goals would each be a single trivial bullet — or empty — collapse back to the four-part brief from mod-001. The test is not "how many lines," it is "is there anything real to say under this heading." An empty heading is worse than no heading; it trains the reader to skim.

Rule of thumb:

- **Four parts** — one file, one function, one obvious happy path, no meaningful edge cases.
- **Six parts** — anything that touches multiple files, has non-trivial failure modes, or is adjacent to work you explicitly want the agent to leave alone.

If you're unsure, write the six-part version. It is cheaper to delete an empty section than to recover from a missing one.

## Summary

- The mod-001 four-part skeleton — Goal, Context, Constraints, Done — is the floor, not the ceiling. For multi-file work, add Boundary conditions and Non-goals, and rename Context to **Context package** and Done to **Acceptance criteria**.
- **Boundary conditions** describe what the running code must handle: edge cases, failure modes, inputs to refuse, states the system must never reach. They turn a two-pass review into a one-pass review.
- **Non-goals** are the first line of defense against scope creep — see mod-001 chapter 04 on unbounded scope. They describe the absence of work, which a reviewer cannot easily add after the fact.
- The shape is identical across brief sizes; density scales with blast radius. A one-line fix and a multi-file feature use the same six headings — the latter just has more to say under each.
- Collapse back to four parts when Boundary conditions and Non-goals would be empty. An empty heading trains readers to skim; a missing one costs a review round-trip.
- Chapter 02 unpacks the **context package** in depth; chapter 03 shows the six-part shape applied to three brief genres (ticket, bug report, design doc); chapter 04 is the failure-mode catalog; chapter 05 is the spec-driven workflow that turns these briefs into a repeatable delegation loop.
