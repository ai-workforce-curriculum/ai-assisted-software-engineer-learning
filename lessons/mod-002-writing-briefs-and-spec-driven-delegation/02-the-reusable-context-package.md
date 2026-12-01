# 02 — The Reusable Context Package

Chapter 01 scaled the four-part brief up from a one-line fix to a multi-file feature. The next cost you'll notice is the one that doesn't scale with task size: you keep writing the same context paragraph into every brief. That paragraph belongs in a document the brief points *at*, not inside the brief itself.

## Why this matters

If you've written three briefs this week and all three said some version of "we use `httpx`, tests run with `pytest -q`, don't touch `migrations/`," you paid for that paragraph three times. You will also pay for it in next week's briefs and the week after. It is a fixed tax on every task, and the way you stop paying it is to write it down once in a place every brief can reference.

A reusable context package is that place. It is the repo's own onboarding doc — written for an agent, but useful to any new teammate — that captures the context the agent otherwise cannot see. A workable brief then shrinks: Goal, Constraints, Done, and a single pointer into the pack for the rest.

The payoff is compounding. The first brief after you write the pack is a little shorter. The tenth brief is dramatically shorter and more consistent, because every task now starts from the same shared baseline. Mod-001's four-part brief (../mod-001-a-first-task-with-a-coding-agent/03-the-four-part-brief.md) still applies; the Context section just gets much thinner.

## The three sections every pack needs

A context pack can be elaborate later. The minimum workable shape is three sections. Skip any of them and you'll find yourself writing it into briefs instead.

### 1. Architecture tour

One page. Not a diagram-and-caveats masterpiece — a page an agent (or a new hire) can read in sixty seconds and come out of with a working answer to "where would a feature like this live?"

What goes in it:

- Top-level directories and what each one is for, in one line each.
- The request/response path (for a service) or the data flow (for a pipeline, library, or tool). What comes in at the edge, where it gets validated, where the business logic lives, where it leaves.
- Module boundaries — what calls what, and crucially, what should *not* call what. "`domain/` must not import from `http/`" is the kind of rule a reviewer catches and a linter doesn't.
- The small handful of files that are load-bearing enough to name: entrypoints, the router, the main config, the shared base classes.

The test for a workable architecture tour: hand it to someone who has never seen the repo, name a plausible feature, and ask them to point at a directory. If they can, the tour is working.

### 2. Conventions

The rules your team enforces in code review that aren't in a linter. This is where most "the agent did it wrong" moments come from — the agent produced code that would have passed CI but wouldn't survive a human review, because the rule is a taste rule and taste isn't in the test suite.

What belongs here:

- **Naming** — module names, test file layout, how factories or fixtures are labelled, URL path style.
- **Preferred libraries** — "use `httpx` not `requests`", "use `pydantic` for validation, never hand-rolled", "`structlog` for logging, no `print`." These are one-line rules that otherwise become one-line corrections after every run.
- **Error-handling shape** — do functions raise, return a result type, or return `None`? What does an HTTP error response body look like? Are errors logged at the boundary or at the raise site?
- **Log format** — structured vs. plaintext, which fields are required, what level means what.
- **Files managed by tooling** — generated clients, lockfiles, migration files, vendored directories. "Do not hand-edit `clients/generated/`" is the kind of rule whose absence produces a diff that looks fine and silently gets overwritten on the next build.

Conventions is also where you write down the taste rules you'd otherwise explain in review every time: "small files are better than clever ones", "one public function per file in `handlers/`", "no new top-level directories without discussion." These are opinionated on purpose — the agent will adopt the house style if you write it down.

### 3. Test-runner contract

The exact commands, verbatim, that the agent should run — and the shape of a green result, so the agent can tell when it's done.

At minimum:

- **Run all tests.** The literal command.
- **Run a single test file.** Many agents default to the whole suite; give them the targeted command so they don't burn ten minutes on each loop.
- **Run a single test by name.** Useful for the inner correction loop.
- **Lint.** The command, and whether warnings fail the build.
- **Type-check**, if the repo has one.
- **Confirm the build**, if there's a build step distinct from tests.

Then — and this is the part most teams forget — write down what a green run *looks like*. Something like: "`pytest -q` finishes with `N passed` and no `FAILED` lines; warnings are fine. `mypy .` exits 0. `ruff check .` exits 0. If any of these isn't green, the task isn't done."

Without that shape, the agent has to guess what "the tests pass" means, and will sometimes declare victory on a run that had three skipped tests and a type error.

## Where the pack lives

Pick what your team's toolchain uses. The shape of the content is the same; the filename is a convention of the harness.

- `CLAUDE.md` for Claude Code.
- `.cursor/rules/` for Cursor.
- `.github/copilot-instructions.md` for GitHub Copilot.
- `AGENTS.md`, picked up by several tools.
- Or a plain `CONTEXT.md` that briefs reference by name.

If multiple agents touch the repo, keep one source of truth and symlink or include it from the others. Divergent context files produce divergent agent behaviour, which is a bug that is unusually hard to debug.

A separate note on scope: this chapter is about writing the pack once, so every brief gets shorter. Mod-004 (../mod-004-repository-level-context/) is the full treatment of in-repo context — `CLAUDE.md` nuances, custom skills, slash commands, hooks, and harness integration. Treat this chapter as the discipline and mod-004 as the toolkit.

## The bootstrap pass

The hardest version of this exercise is also the wrong one: trying to produce the perfect pack from a cold start. Don't. The pack gets good by being used, not by being planned.

A workable bootstrap, in one sitting:

1. **Write from memory, 20–40 minutes.** Open a blank `CONTEXT.md` (or your tool's equivalent). Fill in the three sections from what you already know. Don't open the codebase to double-check names; if you can't remember a directory off the top of your head, that itself is a signal — write a placeholder and move on. The goal is a *v0.1* in one sitting, not a finished document.
2. **Hand it to the agent with a small real task.** Not a contrived one. A ticket you were going to brief anyway. In the brief, reference the pack: "Read `CONTEXT.md` first; the test-runner contract is authoritative." Then run the task and watch what the agent still gets wrong.
3. **Edit every time a brief has to include context that "should have been in the pack."** This is the iteration rule. If you wrote "use `httpx` not `requests`" into a brief because the pack didn't say it, that line belongs in the pack, not in the brief. Edit the pack right then — not later, not in a backlog — and shorten the brief in the next task.

Three to five tasks of this loop and the pack stabilises. It is never "finished"; it is just working.

## The maintenance loop

Context packs rot. Code moves, a convention changes, a new preferred library replaces an old one, a directory gets renamed. If the pack says `app/routes/` and the routes now live in `src/api/`, every subsequent task starts from a wrong map.

The maintenance signal to watch for: *"I had to add this to a brief this week, and I remember adding something like it last month."* That is not a one-off brief line. That is a pack update you should have made last month and didn't. Edit the pack.

Two low-cost habits keep rot manageable:

- **Treat pack edits as part of the task.** When a task changes a convention or introduces one, the PR touches the pack in the same commit. If the review would notice the convention change, the review should notice the missing pack edit.
- **Re-read the pack every N tasks.** N is a taste call — ten is a reasonable default for an active repo. Read it the way a new hire would. Anything that reads as stale gets fixed on the spot.

The pack doesn't need an owner meeting. It needs edits in small commits, every time the gap shows up.

## A worked excerpt

Here is an abbreviated `CONTEXT.md` for a plausible Python web-service repo. Vendor-agnostic — swap the names for your stack. The point is the shape.

```markdown
# CONTEXT.md

Read this before starting any task in this repo. Briefs will reference
sections here rather than repeating them.

## Architecture tour

Top-level layout:

- `src/api/`      — HTTP layer (FastAPI routers, request/response models).
- `src/domain/`   — Business logic. Pure Python, no HTTP or DB imports.
- `src/storage/`  — DB access, SQL, migrations. Wraps the `domain/` types.
- `src/clients/`  — Outbound HTTP to third parties.
- `src/config/`   — Settings loader, environment parsing.
- `tests/`        — Mirrors `src/` one-for-one.

Request path: `src/api/<resource>.py` validates input with a pydantic
model, calls into `src/domain/<resource>.py` for logic, which calls
`src/storage/<resource>.py` for persistence. `domain/` must never import
from `api/` or `storage/` directly beyond the thin repository interfaces
in `src/domain/ports.py`.

Entrypoint: `src/api/main.py`. Settings: `src/config/settings.py`.

## Conventions

- Use `httpx` for all outbound HTTP. No `requests`, anywhere.
- Validate every inbound payload with pydantic. No hand-rolled validators.
- Errors in HTTP handlers return `{"error": "<message>", "field": "<name>"}`
  with the appropriate status. Domain-level errors raise typed exceptions
  from `src/domain/errors.py`; the API layer maps them to responses.
- Logging is `structlog`. No `print`. Log the request id on every line
  inside a request.
- Files under `src/clients/generated/` are produced by the codegen job.
  Do not hand-edit — changes there will be overwritten on the next build.
- One public function per handler file in `src/api/`. Private helpers
  live below or in a sibling `_helpers.py`.

## Test-runner contract

- Run all tests:        `pytest -q`
- Run a single file:    `pytest -q tests/path/to/test_file.py`
- Run a single test:    `pytest -q tests/path/to/test_file.py::test_name`
- Lint:                 `ruff check .`
- Type-check:           `mypy src/`
- Build check:          `python -m build --wheel`

A green run means: `pytest -q` ends with `N passed` and no `FAILED` or
`ERROR` lines (skips and xfails are acceptable); `ruff check .` exits 0;
`mypy src/` exits 0. Warnings are not failures. If any of these is not
green, the task is not done.
```

Thirty-ish lines of markdown. Every future brief in this repo gets to point at it instead of restating it. The architecture tour answers *where*; conventions answer *how*; the test-runner contract answers *done*.

## Pointing a brief at the pack

The brief doesn't duplicate the pack. It points at it. A few shapes that work:

- `See CONTEXT.md §Conventions for the httpx rule.`
- `Read CONTEXT.md before starting; the architecture tour is the authority on where this lives.`
- `Test-runner contract: see CONTEXT.md. Include the pytest output in your summary.`

What you *don't* do is paste the pack into the brief. Duplication defeats the point — now you have two sources of truth and whichever one you forget to update will silently drift. If a brief needs to override the pack for one task ("for this task only, add a `requests` dependency because we're integrating a library that requires it"), say so explicitly: *override*, not *restate*.

The brief shrinks. The Context section becomes one line pointing at the pack, plus whatever is unique to this task (in-scope files, prior art, task-specific gotchas). Goal, Constraints, and Done stay where they were. The thing you got rid of is the paragraph you were writing over and over.

## Summary

- A reusable context package is a document (or small set of them) every brief *points at* rather than duplicates. Writing the same context paragraph into every brief is a tax you don't have to pay.
- Minimum three sections: **architecture tour** (where things live), **conventions** (the taste rules that aren't in a linter), **test-runner contract** (the exact commands and what green looks like).
- Bootstrap in one sitting from memory, then iterate: every time a brief has to include context that "should have been in the pack," edit the pack right then.
- Packs rot. The maintenance signal is repetition — if a brief line feels familiar, update the pack, don't rewrite the line.
- Store it where your toolchain reads it (`CLAUDE.md`, `.cursor/rules/`, `.github/copilot-instructions.md`, `AGENTS.md`, or a plain `CONTEXT.md`). One source of truth; mod-004 covers harness integration in full.
- A brief that references the pack is shorter, more consistent, and reviewable in one pass — which is the whole point of writing briefs in the first place.
