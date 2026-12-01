# 03 — The Four-Part Brief: Goal, Context, Constraints, Done

The brief is the single highest-leverage artifact you produce in this role. Every other move in the loop — the run, the review, the correction — is cheaper or more expensive depending on how the brief was written. This chapter is the minimum workable shape.

## Why this matters

A weak brief doesn't just produce a weak diff. It produces a weak diff *and* a longer review *and* at least one round of correction, each of which costs you more than the brief would have. A workable brief gets you a reviewable diff in a single pass. The time you spend writing the extra lines is time you *didn't* spend arguing with the output.

The format: **Goal, Context, Constraints, Done.** Order matters less than presence of all four. Depth matters more than order.

## Goal

One sentence. What should be different about the code *after* the task is finished? Written as an outcome, not an instruction.

- Weak: `Edit auth.py and add a function.`
- Workable: `Add password reset so a user can request a reset link by email and use it to set a new password.`

Why outcome, not instruction: an outcome gives the agent room to pick the right implementation. An instruction locks it into yours, which is only better if you were already right. If you had to tell the agent exactly how to do the thing, you already did the task; the agent is just typing it.

A test: if your Goal line names a *function*, you've probably written an instruction. If it names a *user-visible change* or a *system property*, you've written a goal.

## Context

The things the agent can't see on its own that it needs to see. These are usually the same things a new hire would have to ask about on day one:

- **Which files are in scope** — and, just as usefully, which are out of scope. Out-of-scope files save the review from checking a diff that shouldn't exist.
- **Conventions that aren't obvious from the code** — naming rules, lint quirks, the test runner, the preferred libraries. "Use `httpx`, not `requests`, repo-wide" is a one-sentence rule that prevents a dependency correction.
- **Prior art** — "we solved a similar thing in `billing/emails.py`, mirror that pattern." Pointing at an in-repo precedent is faster than describing it.
- **What the system actually does**, if a reader couldn't infer it from the directory names. Short domain glossaries belong here, not in the Goal.

A coding agent working in a repo for the first time knows what it can grep for. It doesn't know your team's taste. Context is where you write your taste down for this task. (The long-lived version of that write-down — a `CLAUDE.md` or Cursor Rules file — is the subject of mod-004.)

## Constraints

The rules the output must obey, written as hard limits rather than hopes:

- `Don't add a new dependency.`
- `Keep this under 100 lines in the touched file.`
- `The public API of UserService must not change.`
- `All new code must have a test; no test-free edits.`
- `No changes under migrations/ — that directory is managed separately.`

Constraints are what you'd notice were wrong in review if they were violated. Writing them up front turns a two-pass review into a one-pass review.

Two anti-patterns to avoid:

- **Hope constraints.** `Please keep the code clean.` The agent cannot tell when it has failed to keep the code clean. A constraint that isn't falsifiable is a wish.
- **Contradictory constraints.** `Don't change the public API.` + `Rename the method to be clearer.` One of these has to yield; decide which, and say so.

## Done

How the agent *and you* will know the task is finished:

- **Which tests should pass** that don't pass today — by file, by name, or by behaviour.
- **The exact command the agent should run to verify** (and show you the output of).
- **What the diff should and shouldn't touch** — e.g., "no changes under `migrations/`", "keep `auth.py` under 500 lines".

The best Done section includes a test command the agent runs itself. The second-best describes the behaviour in enough detail that you could write one. The worst — "it should work" — is not a Done section; it is a hope.

A useful mental model: Done is the acceptance criteria for your own review. If you can't write Done, you don't yet know what you'd accept, which means you aren't ready to delegate.

## A worked example

Here is a task someone in this role could reasonably hand off on day one. The task: add input validation to a small Flask endpoint that currently crashes on malformed JSON.

### Weak brief (what first-timers usually write)

> Fix the signup endpoint to handle bad input better.

This loses time in every direction. What counts as bad input? What does "better" mean? Which file? Should it log, 400, raise? The agent will guess, and it will guess *something* — but you'll spend the review figuring out whether its guess matches yours.

### Workable brief (the four parts)

> **Goal:** The `POST /signup` endpoint should return a 400 with a structured error when the request body is missing a required field or has the wrong type, instead of crashing with a 500.
>
> **Context:** The endpoint is in `app/routes/auth.py`. Required fields are `email` (string), `password` (string, min length 8), and `display_name` (string). Validation elsewhere in the repo uses the `pydantic` models in `app/schemas/`; follow that pattern — don't hand-roll a validator.
>
> **Constraints:**
> - No new dependencies.
> - Don't change the response shape for successful requests.
> - Error responses should be `{"error": "<human message>", "field": "<field_name>"}`, matching `app/routes/login.py`.
>
> **Done:**
> - The existing test file `tests/test_signup.py` still passes.
> - Add at least three new test cases there: missing field, wrong type, short password.
> - Run `pytest tests/test_signup.py -v` and include the output in your summary.

Read both briefs side by side. The weak one is shorter. The workable one gets you a reviewable diff in one pass.

### Why each section pays off

- **Goal** fixes the ambiguity: 400 with structured error, not "better".
- **Context** fixes the dependency and the pattern: pydantic, per-schema file, mirror `login.py`.
- **Constraints** forbid regressions the reviewer would otherwise have to catch by hand.
- **Done** gives both the agent and the reviewer a shared bar: the three new test cases.

Stripping any one of these four sections regresses the diff. The exercise in `exercises/exercise-02-rewrite-a-weak-brief.md` has you prove that to yourself, which is the only way the lesson sticks.

## The one-minute brief test

Before you run a task, read your own brief and ask these questions in order:

1. **Goal:** Does it name an outcome, not an instruction? One sentence?
2. **Context:** If a new hire read only this, would they know which files, which patterns, which libraries?
3. **Constraints:** Can every constraint be checked mechanically — is each one *falsifiable*?
4. **Done:** Is there a command the agent can run to show it's done? Or a behaviour I could write a test for?

If any answer is "no" or "I'm not sure", edit before running. Thirty seconds of edit saves ten minutes of correction.

## Summary

- A workable brief has four parts: **Goal, Context, Constraints, Done.** All four, every time.
- Goal is an outcome, not an instruction. Context is the taste you'd otherwise explain in review. Constraints are falsifiable rules, not hopes. Done is the acceptance criteria you'd accept in a single pass.
- Weak brief + long review + one correction costs more than a workable brief + one-pass review. Front-load the thinking into the brief; the hours come back.
- The exercises in this module practise diagnosing weak briefs and rewriting them. Do them with a real task, not a hypothetical.
