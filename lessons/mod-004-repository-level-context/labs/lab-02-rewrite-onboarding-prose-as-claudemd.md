# Lab 02 — Rewrite Onboarding Prose as a Dense CLAUDE.md

> **Module:** mod-004-repository-level-context · **Duration:** ~45 minutes · **Format:** guided rewrite with a supplied wall of onboarding prose

## Objective

Take a supplied page of human-shaped onboarding prose for a fictional repo and rewrite it into a dense, agent-shaped `CLAUDE.md` organised under the six section headings from [chapter 02](../02-authoring-a-living-claudemd.md). The content is supplied; the move is the shape change — pruning history, naming paths, making every line actionable in an agent turn.

The failure this lab closes is the most common `CLAUDE.md` failure chapter 02 names: pasting onboarding prose and calling it done. On a real repo you are tempted to keep every sentence because someone wrote it for a reason. On a supplied fictional repo you have no attachment to the prose — you can see what is signal and what is noise, and the rewrite lands as a clean mechanical pass.

This lab is distinct from the module's exercises:

- [Exercise 01](../exercises/exercise-01-exercise-01-write-a-claudemd.md) asks you to author a real `CLAUDE.md` for a repo you actually contribute to and A/B-test it against a real brief. This lab supplies both the raw material and the answer shape so the only move is the prose → operating-manual conversion.

## Prerequisites

- [Chapter 02 — Authoring a Living CLAUDE.md](../02-authoring-a-living-claudemd.md) read end to end, especially §"What belongs in the file" (the six sections) and §"The anti-pattern" (onboarding-prose failure).
- Chapter 01 skimmed so you remember the "same sentence true for the next task" test.
- A scratch directory for two files. No real repo required.

## Starting artifact

Create `lab-02-source.md` in your scratch directory and paste the following. Do not edit it.

```markdown
# Welcome to the Widgets Service!

The Widgets service was originally built by Priya and Marco in late 2023 as a
weekend prototype — back then it lived in a single `main.py` and talked to a
sqlite file. Over the course of 2024 it grew into the system of record for
product catalog data across the company and the team doubled in size. Chen
joined the team in early 2025 and led the migration to Postgres. Today the
service handles about forty requests per second at peak and is critical path
for the checkout flow.

Architecturally the service is three layers. The HTTP layer lives in
`app/api/` — one file per route group (`widgets.py`, `inventory.py`,
`healthz.py`). The domain layer, which holds all the business logic, is in
`app/domain/` and is strictly no-I/O — if you find yourself importing `httpx`
or a DB driver into `app/domain/` something has gone wrong. The storage layer
is `app/store/` and that is the only place SQL lives. We tried to do an ORM
in Q2 2024 and backed it out six weeks later; it did not save us time and
made migrations harder, so please do not reintroduce one even if it feels
natural.

We also have a generated client under `app/generated/`. The generator is
`scripts/regen-client.sh` and the output is committed. Do not hand-edit the
generated files — any change you make will be stomped on the next regen.
Same goes for the vendored fork of `fastapi-pagination` under `vendor/` —
we patched one bug there and are tracking upstream; do not touch unless the
upstream PR lands.

On naming: we use `snake_case` everywhere except in the JSON wire format,
which is `camelCase` to match the upstream Rails service the frontend used
to talk to. Pydantic's alias generator handles the translation at the API
boundary. Errors propagate as exceptions through the domain layer and are
caught at the API boundary where they are translated into the standard
error envelope `{"error": "<message>", "code": "<slug>"}`. Please do not
catch-and-swallow in the domain layer — we have had two outages caused by
exactly that and it is on the list for the next code review training.

Our tests are pytest. The fast path is `pytest tests/unit -x --ff` — that
runs the unit suite in parallel and stops on first failure, which is what
you want on every change. The full path, which you should run before a PR
is marked ready for review, is `pytest tests/` — that includes the
integration suite against a Postgres container which `make test-db` will
bring up for you. We have a flaky integration test in
`tests/integration/test_inventory_sync.py::test_reconcile_against_erp` which
is marked `@pytest.mark.flaky`; a rewrite is tracked in INGEST-412 but has
been bumped twice.

Secrets live in `.env.local` (gitignored) locally and in AWS Secrets Manager
in staging and prod. The SSM path format is documented on the team wiki
under "Widgets / secrets layout". Please do not log secrets, obviously, and
please do not paste values from `.env.local` into commit messages or chat
when debugging.

A few other things worth knowing. We prefer small, pure functions — files
over 400 lines should probably be split, and if you are adding a function
and it needs more than four arguments, it probably wants to be a dataclass.
We use tabs, not spaces (I know, I know, Marco won that fight in 2024). We
do not use the Options pattern — if you need to configure a thing, pass a
struct. Anything that touches billing or PII has to go through a review
with security — ping #sec-review in Slack.

The oncall rotation is on PagerDuty; Chen can add you. The runbook for
common incidents is in `runbooks/` in this repo. If you page yourself in a
panic at 2am and you need the quickstart, it is in `runbooks/README.md`.

Welcome aboard! Any questions, ping me (Priya) or any of the senior folks.
```

Read it once. Notice the shape: it is a *good* onboarding document for a new human colleague. It has history, rationale, people, culture, and the quick-start path. It is also, per chapter 02 §"The anti-pattern", exactly the wrong shape to paste into `CLAUDE.md`.

## Steps

### Step 1 — Mark what is signal and what is noise (10 min)

In `lab-02-source.md`, go through the prose and mark each sentence with one of three tags (strike-through in your editor, or copy into a worksheet — whichever is faster):

- **KEEP** — standing fact the agent would need to produce a correct diff on turn one.
- **CUT** — history, people, team culture, or quickstart material that is useful for humans and inert for an agent.
- **MOVE** — information that belongs in the file but needs to be *rewritten* to be useful (a convention embedded in prose, a path mentioned in passing, an error pattern described in a paragraph).

Chapter 02 §"How to author one" offers the test: *"If the agent could ask one question before starting, what would it ask?"* Sentences that answer a question like that are KEEP or MOVE. Sentences about who joined when, who won which fight, or who to ping are CUT.

**Checkpoint:** You should have CUT the "Welcome to the Widgets service!" opening, the Priya/Marco/Chen history, the oncall rotation, the Slack channel names, the farewell. You should have KEPT or MOVED everything about layer separation, the ORM non-goal, the generated code and vendored fork, the naming convention, the error envelope, the test commands, and the secrets rule. If you kept the welcome paragraph or the 2am runbook pointer, you are still writing for a human.

### Step 2 — Draft the six section skeleton (5 min)

Create `lab-02-claudemd.md` with the six section headings from chapter 02 §"What belongs in the file" and nothing else:

```markdown
# CLAUDE.md

## Architecture

## Conventions

## Test commands

## Security

## Non-goals

## Taste calls
```

Leave each section empty for now. The skeleton being visible forces you to route each KEEP/MOVE line from step 1 to exactly one section instead of writing a free-form paragraph that ignores the headings.

**Checkpoint:** Six headings, zero content, in that order. If you reordered the headings or renamed one, put them back — the ordering is part of the shape this lab is drilling.

### Step 3 — Fill Architecture with paths, not stories (8 min)

Take the KEEP and MOVE items that describe where code lives and rewrite them as a dense directory map. Chapter 02 §"Architecture tour" says three sentences per directory is often enough, and the agent is reading this to know which folder to open — not to understand your design journey.

Example of the altitude you are aiming for (do not copy — generate your own first, then compare):

```markdown
## Architecture
- `app/api/` — HTTP handlers; one file per route group (widgets, inventory, healthz).
- `app/domain/` — business logic; no I/O here. Do not import `httpx` or any DB driver.
- `app/store/` — all SQL lives here. No ORM; raw queries only.
- `app/generated/` — generator output. Regenerate with `scripts/regen-client.sh`; never hand-edit.
- `vendor/` — vendored fork of `fastapi-pagination` (one local patch). Do not edit.
```

Notice what is not in there: the fact that the service started in `main.py` in 2023, that Chen led the Postgres migration, that it does forty req/s. All of that is correct, all of that is interesting, and none of it helps the agent decide where to put a new handler.

**Checkpoint:** Every bullet names a *path*. If a bullet does not contain a path or a filename, it belongs in a different section — move it. If a bullet contains a date, a name, or a traffic metric, cut those words; they are not actionable in an agent turn.

### Step 4 — Fill Conventions from the embedded prose (7 min)

Extract the review-enforced rules from the source prose and list them as one-line bullets under Conventions. Chapter 02 §"Conventions the team enforces in review" is explicit that the signal is *things the team has corrected in review more than once* — in this source, the naming/casing rule, the error-envelope shape, and the no-catch-in-domain rule all fit.

Example of the altitude:

```markdown
## Conventions
- Naming: `snake_case` in code; `camelCase` on the JSON wire format via pydantic's alias generator.
- Errors: raise through the domain layer; translate to `{"error": "<message>", "code": "<slug>"}` at the API boundary. Do not catch-and-swallow in the domain layer.
```

**Checkpoint:** Each bullet is a sentence a reviewer could point at during a PR comment. If a bullet reads like background ("we handle errors well"), rewrite it as a rule ("do not catch in the domain layer"). If a bullet reads like justification ("because we had two outages"), cut the justification — the agent needs the rule, not the war story.

### Step 5 — Fill Test commands with exact invocations (3 min)

Chapter 02 §"Test commands" is unambiguous: *exact commands. Not "run the tests" — the literal invocation.* Two paths — fast and full — with the flags written in.

Example of the altitude:

```markdown
## Test commands
- Fast: `pytest tests/unit -x --ff`
- Full: `pytest tests/` (requires `make test-db` to bring up the Postgres container)
```

**Checkpoint:** Both commands are copy-pasteable. If a reader has to interpret a sentence to construct the command — "the fast suite with the usual flags" — the altitude is wrong.

### Step 6 — Fill Security, Non-goals, and Taste calls (7 min)

Three short sections. Chapter 02 §"Security boundaries", §"Non-goals", and §"Taste calls" each name the shape:

- Security — where secrets live (and that they are not to be touched), which files are off-limits.
- Non-goals — patterns the team has considered and rejected ("we do not use an ORM here").
- Taste calls — the small arbitrary decisions that aren't universal truths ("we use tabs"), flagged as taste.

Example of the altitude:

```markdown
## Security
- Secrets: `.env.local` (gitignored, local only); AWS Secrets Manager in staging/prod. Never log, never commit from.
- Do not edit: `app/generated/`, `vendor/`.

## Non-goals
- No ORM — removed in 2024; raw SQL in `app/store/` only.
- No new runtime dependencies without a team discussion.
- No catch-and-swallow in the domain layer.

## Taste calls
- Tabs, not spaces.
- Functions over four arguments want a dataclass.
- Files over 400 lines want splitting.
- Pass structs instead of the Options pattern.
```

**Checkpoint:** Non-goals are things an agent might reasonably volunteer (an ORM, a new dependency, a pattern elsewhere in the industry). Taste calls are flagged as taste — chapter 02 says the agent needs the rule, not the justification. If any of your taste bullets explains *why*, cut the why.

### Step 7 — Audit against the anti-pattern check (5 min)

Read `lab-02-claudemd.md` top to bottom and apply chapter 02 §"The anti-pattern" one more time:

- Is any line about *history*? (When something was built, who built it, how it evolved.) Delete it.
- Is any line about *people*? (Names, who to ping, who owns what in human terms.) Delete it.
- Is any line *prose that isn't actionable in an agent turn*? (A paragraph of context, a culture note, a motivation.) Delete it.

Count the lines. Chapter 02 says *"one page beats ten pages of aspirational prose"* and the worked skeleton is fifteen lines of real content. A reasonable target for this rewrite is 20–30 bullets across the six sections. If you are at 60 lines you are still carrying prose; if you are at 8 lines you have over-cut — walk back through the source and find the KEEP items you dropped.

## Expected output

Two files in your scratch directory:

- `lab-02-source.md` — the original prose, tagged with KEEP / CUT / MOVE markers, otherwise untouched.
- `lab-02-claudemd.md` — a dense, agent-shaped CLAUDE.md organised under the six headings, roughly 20–30 bullets of real content, no dates, no names, no welcome prose. Every line is either a path, a rule, an exact command, or a one-sentence security/non-goal/taste bullet.

`diff lab-02-source.md lab-02-claudemd.md` should look like two completely different documents. The information overlap is high; the shape overlap is near zero. That is the point.

## Final checkpoint

Answer at the bottom of `lab-02-claudemd.md` (or in a comment):

1. Which single line in your CLAUDE.md would most obviously have prevented a wrong first diff — an agent adding an ORM dependency, editing generated code, or using the wrong naming on the wire format?
2. Which sentence from the source prose was hardest to cut, and why does it not belong in CLAUDE.md even though it felt important?
3. If a teammate read only your CLAUDE.md with no access to the source prose, could they ship a correct first diff for "add a new `GET /api/widgets/{id}` endpoint"? If not, which section is missing a line?

If you can answer all three without reopening the source prose, the shape change has landed. If you had to reopen it, redo step 7 — the audit step is where the anti-pattern gets caught.

## Why this works

The hardest move in authoring a real `CLAUDE.md` is not writing the file — it is deciding what *not* to write. On a repo you work in, every sentence has an author, a history, and a defender; cutting feels disloyal. Practising the cut on a supplied fictional repo isolates the shape change from the loyalty tax. By the time you sit down to write a real `CLAUDE.md` in Exercise 01, you have already done the mechanical pass once, and the parts of your own repo's onboarding prose that need to be cut are easier to see.
