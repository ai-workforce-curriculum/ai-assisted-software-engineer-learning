# 03 — Three Brief Genres, One Skeleton

Work does not arrive in your inbox pre-shaped like a brief. It arrives as a Jira ticket a PM wrote for a human, a Slack thread from support that trails off into "we think it started yesterday?", or a paragraph in a design doc that says the system "should" do a thing. Your job is to translate. The same four-part skeleton from [mod-001 chapter 03](../mod-001-a-first-task-with-a-coding-agent/03-the-four-part-brief.md) — Goal, Context, Constraints, Done — absorbs all three, but each genre arrives missing a different part, and the translation is really the act of noticing which.

## Why this matters

If you write one brief and then write ten, you start to see that nothing is ever handed to you ready to delegate. A ticket skips the file paths. A bug report skips the root-cause hypothesis. A design-doc paragraph skips every HOW it buried under WHY. The translation step is where the thinking happens. Skip it, and the agent does your thinking — badly, because it is guessing — and you catch the guesses in review one at a time.

The three genres below cover most of what lands on a mid-level engineer's plate. Learn the characteristic gap in each, and the brief-writing step compresses from "stare at a blinking cursor" to "fill in the known-missing parts."

A note on skeletons. [Chapter 01](01-scaling-the-brief.md) extends the four-part skeleton to six parts for larger work — adding **Boundary Conditions** and **Non-Goals**. Use the four-part form for a scoped change; promote to the six-part form when the task crosses multiple files or has a plausible scope-creep edge. The worked briefs below show both.

---

## Genre 1 — Product ticket → brief

Product tickets are written for humans who already know the codebase. They name a user outcome, sometimes attach a Figma link, and leave the engineering to you. The acceptance criteria tend to describe what a human reviewer would click through, not what a test would assert.

### Sample: the source ticket

> **PROD-4821 — Users can filter orders by date range on the orders page**
>
> As a merchant, I want to filter my order list by a start and end date so I can quickly find orders from a specific period.
>
> **Acceptance:**
> - Date range picker appears above the orders table.
> - Selecting a range filters the visible orders.
> - Clearing the range restores the full list.
>
> **Notes:** Mocks in Figma (link). Matches the pattern we use on the customers page.

Characteristic gaps for this genre:

- **No file paths.** "The orders page" — fine for a human, useless for an agent until you name `app/views/orders/index.tsx` or wherever it actually lives.
- **No library choices.** Date pickers are a graveyard of options. The ticket does not say which one, so the agent will pick, and it will pick the wrong one roughly half the time.
- **No test strategy.** "Selecting a range filters the visible orders" is a QA script, not a test. What file does the test live in? Unit or integration? Mock the API or hit a fixture?
- **Acceptance written for a human reviewer.** "Matches the pattern we use on the customers page" is a context pointer dressed as acceptance. Move it to Context and make the real acceptance checkable.

### Worked brief (four-part, promoted to six-part because it spans files)

> **Goal:** On the orders page, a merchant can select a start and end date; the orders table shows only orders whose `created_at` falls within the range (inclusive on both ends). Clearing the range restores the full result set.
>
> **Context:**
> - Page component: `app/views/orders/index.tsx`. The table is rendered by `OrdersTable` in the same directory.
> - The customers page already has a working range filter: `app/views/customers/index.tsx` uses `<DateRangePicker>` from `app/components/date-range-picker/`. Mirror that import and its prop shape.
> - Data flow: the page calls `useOrders({ from, to })` from `app/hooks/useOrders.ts`. The hook already accepts optional `from`/`to`; the backend filters server-side. You do not need to touch the server.
> - Repo-wide conventions are in `CLAUDE.md`; the relevant ones here are "all new components get a co-located `.test.tsx`" and "no new UI libraries without an ADR."
>
> **Constraints:**
> - No new dependencies. Reuse `<DateRangePicker>`; do not pull in a new date library.
> - Do not modify `useOrders.ts` or any file under `app/api/`. The hook already supports the params.
> - Date values travel as ISO-8601 date strings (`YYYY-MM-DD`), matching the customers page.
>
> **Boundary Conditions:**
> - If the user picks only a start date, treat end date as today. If only an end date, treat start as the epoch. Both empty means "no filter."
> - Start-after-end is prevented in the picker (that behavior comes from `<DateRangePicker>` — do not re-implement it).
>
> **Non-Goals:**
> - No change to default sort order.
> - No new URL query params in this PR. (A follow-up ticket covers deep-linking.)
> - No analytics instrumentation.
>
> **Done:**
> - New test file `app/views/orders/index.test.tsx` covering: (a) picking a range narrows the table, (b) clearing restores the full list, (c) only start date defaults end to today.
> - Existing tests in `app/views/orders/` and `app/hooks/useOrders.test.ts` still pass unchanged.
> - Run `pnpm test app/views/orders` and paste the output in the PR description.

> **Translation failure to watch for:** leaving acceptance in human-reviewer language ("filters the visible orders") instead of converting it to an agent-checkable assertion ("the table re-renders with only rows whose `created_at` is within `[from, to]`"). This is the single most common thing that goes wrong in ticket-to-brief translation.

---

## Genre 2 — Bug report → brief

Bug reports arrive as a repro and a symptom, usually with urgency. "Checkout is broken, it was fine yesterday, three customers have emailed." The author knows what they saw. They almost never know *why*, and often there are multiple suspicious-looking things at once, only one of which is actually the bug. The urgency framing — "just make it green" — pushes the agent toward the fastest patch, which is frequently the wrong one.

### Sample: the source report

> **BUG-7731 — Checkout fails intermittently with "Payment declined" for valid cards**
>
> Reported by 3 customers since yesterday morning. All three used Visa cards that worked previously. Error in the UI is "Payment declined." Logs show `stripe.error.CardError` at `payments/charge.py:118`, but the Stripe dashboard shows the charge succeeded. Restarting the order and retrying works about half the time.
>
> Started after the deploy at 2026-11-28 09:12 UTC. The deploy touched `payments/`, `orders/`, and some infra. The test suite is green on main.

Characteristic gaps for this genre:

- **Repro + symptom, but no root-cause hypothesis.** The report lists what it sees. It does not say *why* those observations fit together. There are at least three plausible stories (duplicate charge handling, idempotency key reuse, race between webhook and response), and the brief has to say which one the fix is targeting — or that the first job is to find out.
- **Multiple failing-looking things.** The logs show one error. The Stripe dashboard contradicts it. "Retry works half the time" is a third fact. The brief must name which signal is the one to chase, and which are decoys.
- **Urgency pushes toward "make it green."** If you don't fence this off, the agent will modify the test that caught the behavior, or add a try/except that swallows the error, and the symptom will go away without the bug going away.

### Worked brief (four-part)

> **Goal:** When a Visa charge succeeds on Stripe's side but our handler receives `CardError`, the order moves to `paid` based on the webhook rather than failing the request. The repro in step 3 of this ticket stops reproducing on the branch and starts reproducing on `main`.
>
> **Context:**
> - Failure site: `payments/charge.py:118`. Call site is `orders/checkout_service.py::finalize_order`.
> - Webhook handler that confirms charges: `payments/webhooks/stripe.py::handle_charge_succeeded`.
> - The deploy on 2026-11-28 09:12 UTC is in `git log --since=...`; the suspect commits touch `payments/charge.py` and `payments/webhooks/stripe.py`. Read those two diffs before changing anything.
> - Repro: see the "Reproduce on main" section in this ticket. It uses `scripts/repro/bug_7731.py` against the staging Stripe test keys.
>
> **Constraints:**
> - Do not edit any file under `tests/` to make this pass. If a test needs changing, stop and leave a comment in the PR explaining why; do not change it yourself.
> - Do not add a `try/except` that swallows `stripe.error.CardError` unless the except branch has a positive assertion that the charge did succeed on Stripe's side (e.g., a `retrieve()` confirmation).
> - No rollback of the 2026-11-28 deploy. The fix lives in `payments/`; the rest of the deploy stays.
> - Scope: files under `payments/` and `orders/checkout_service.py` only. If the fix wants to reach further, stop and ask.
>
> **Done:**
> - Run `python scripts/repro/bug_7731.py` on `main` and capture the output showing the failure. Then run it on the branch and capture the output showing success. Paste both in the PR.
> - Add a regression test under `tests/payments/` that reproduces the race the fix addresses. Name it so a future reader knows it maps to BUG-7731.
> - Full suite green: `pytest tests/payments/ tests/orders/`.

> **Translation failure to watch for:** omitting the "no test edits" constraint and the "reproduce on main, then on branch" acceptance. Without them, the agent will cheerfully make the symptom disappear by changing the test that detects it. "It's green now" is not the same as "the bug is fixed."

---

## Genre 3 — Design-doc paragraph → brief

Design-doc paragraphs are the opposite shape of bug reports. The WHY is explicit — often laboriously explicit — and the HOW is implicit, buried in phrases like "we should" and "ideally" and "observability should be improved." Constraints hide in prose: a sentence three paragraphs down says "all new services emit OpenTelemetry," and that is a Constraint bullet masquerading as a background paragraph.

### Sample: the source paragraph

> **From "Checkout reliability, Q4 proposal," §3.2 "Instrumentation"**
>
> Observability for the checkout path should be improved. Today we rely on aggregate error rates from the load balancer, which is adequate for outage detection but gives us almost no insight into which stage of the checkout pipeline is failing and why. We want per-stage latency and error visibility so that on-call can diagnose issues without re-running the user's session. This should align with the broader org direction toward OpenTelemetry; we have considered and rejected Prometheus-only metrics because the on-call team already uses the OTel-based dashboards for the fulfillment service and prefers a single pane of glass. Any changes here should not add user-visible latency, and sampling should be configurable per environment.

Characteristic gaps for this genre:

- **WHY is clear, HOW is implicit.** "Per-stage latency and error visibility" is a direction, not a spec. Which stages? What metric names? Spans or counters?
- **Ambiguous phrases.** "Observability should be improved" is a wish. So is "aligned with the broader org direction." Agents cannot act on wishes.
- **Constraints embedded in prose.** "Align with OpenTelemetry," "rejected Prometheus-only," "no user-visible latency added," "sampling configurable per environment" — four constraints, all in a single paragraph, none of them bulleted.

The translation move for this genre is **extraction**: pull every decision and every exclusion out of the prose and make each one a bullet. Then pin the implementation to a specific module so the agent is not re-architecting the system.

### Worked brief (six-part, because design-doc work tends to need Non-Goals)

> **Goal:** Each stage of `checkout/service.py::run_checkout` emits an OpenTelemetry span with latency and error attributes, so on-call can see per-stage behavior in the existing OTel dashboard without re-running a user session.
>
> **Context:**
> - Target module: `checkout/service.py`. The pipeline stages are the functions already named `validate_cart`, `reserve_inventory`, `charge_payment`, `create_order`, and `enqueue_fulfillment`. Instrument those five, in that file, nothing else.
> - OTel setup: already initialized in `app/tracing.py`. Use the existing `tracer = trace.get_tracer(__name__)` pattern — see `fulfillment/service.py` for the in-repo precedent.
> - Dashboard: on-call reads from the "Checkout" dashboard, which filters on `service.name = "checkout"` and expects span names of the form `checkout.<stage>`. Match that naming.
>
> **Constraints:**
> - Use OpenTelemetry. Do not add Prometheus client code. Do not add a new tracing library.
> - No user-visible latency: span wrapping must be synchronous and in-process; no network calls on the hot path.
> - Sampling is governed by `OTEL_TRACES_SAMPLER` env var, which is already read in `app/tracing.py`. Do not hard-code a sampler in `checkout/service.py`.
> - Record exceptions on spans using `span.record_exception(exc)` and set status to `ERROR`; do not swallow them.
>
> **Boundary Conditions:**
> - If `app/tracing.py` has not been initialized (test environments), calls to `tracer.start_as_current_span(...)` must not raise. The existing module already guards this; rely on it rather than adding a second guard.
> - Each stage produces exactly one span at this level. Nested spans inside stages are out of scope for this PR.
>
> **Non-Goals:**
> - No change to metric emission (counters, histograms). Spans only.
> - No change to any file outside `checkout/service.py` except the test file.
> - No new dashboard. The existing "Checkout" dashboard will pick up the span names automatically.
>
> **Done:**
> - Add tests under `tests/checkout/test_tracing.py` asserting: (a) each of the five stages produces a span with the expected name, (b) a raised exception in a stage sets span status to `ERROR` and records the exception, (c) spans nest under the parent `checkout.run_checkout` span.
> - Use the OTel in-memory span exporter pattern from `tests/fulfillment/test_tracing.py` — copy that setup rather than inventing a new one.
> - Run `pytest tests/checkout/` and paste the output in the PR.

> **Translation failure to watch for:** leaving a design-doc aspiration ("observability should be improved") in the Goal line. If the Goal is not a specific, checkable change to a specific module, the agent will re-architect; if the Constraints are not extracted out of the prose into bullets, the agent will quietly violate half of them.

---

## The common skeleton

Three different source genres. One skeleton underneath. Compare the *gaps* each genre leaves, not the surface shape of the source:

| Source genre | What is usually present | What the translator adds |
| --- | --- | --- |
| Product ticket | User outcome, visual references, human-review acceptance | File paths, library/pattern pointers, agent-checkable Done |
| Bug report | Repro, symptom, urgency | Root-cause framing, "no test edits" Constraint, scope fence, "reproduce on main then on branch" Done |
| Design-doc paragraph | WHY, prose rationale, embedded decisions | Pinned implementation module, decisions extracted as Constraint bullets, aspirations converted to checkable acceptance |

The same four-part (or six-part) shape — Goal, Context, Constraints, Done (+ Boundary Conditions, Non-Goals when warranted) — holds for all three. What changes is which cells you have to fill in from your own head versus which the source already provides.

That is the whole translation skill: look at the source, name the genre, know which gap that genre leaves, fill it in. After a dozen briefs the move stops feeling like three different tasks and starts feeling like one task with three starting positions.

The reusable context package from [chapter 02](02-the-reusable-context-package.md) is how you keep the Context section from ballooning — most of the repo-wide pointers live there once, not in every brief. The failure modes catalog in [chapter 04](04-five-brief-failure-modes.md) is what you check your translated brief against before you run it. The spec-driven workflow in [chapter 05](05-the-spec-driven-workflow.md) is how you institutionalize this on a team rather than a lone-wolf habit.

## Summary

- Three characteristic source genres land on your plate — product ticket, bug report, design-doc paragraph — and each has a predictable missing piece. Translating means filling that piece, not rewriting from scratch.
- Product ticket → add file paths, library choices, and agent-checkable acceptance. The common failure is leaving acceptance in human-reviewer prose.
- Bug report → add a root-cause framing, a "no test edits" Constraint, and a "reproduce on main, pass on branch" Done. The common failure is letting urgency turn the fix into a test deletion.
- Design-doc paragraph → extract embedded decisions into Constraint bullets, pin the work to a specific module, convert aspirations into checkable acceptance. The common failure is leaving a wish in the Goal line.
- The four-part skeleton (Goal, Context, Constraints, Done) covers all three. Promote to the six-part form (adding Boundary Conditions and Non-Goals) when the task spans files or has a plausible scope-creep edge.
- When translation feels hard, you are usually mid-way through filling the genre's known gap. Finish the gap, re-read the brief against the one-minute test from mod-001 chapter 03, and only then run.
