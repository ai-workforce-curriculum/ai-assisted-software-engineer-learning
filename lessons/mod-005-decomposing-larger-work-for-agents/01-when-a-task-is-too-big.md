# 01 — When a Task Is Too Big for a Single Agent Run

Mod-001 told you to pick a task that touches a bounded surface. Mod-002 showed you how to scale the brief when the surface is larger than one file. This module takes the next step: when the task is *too* big for any single brief, you don't write a longer brief — you cut the task. This chapter is about noticing, before you've burned an hour, that the task you just picked is one of those.

## Why this matters

The expensive mistake is not writing a weak brief. The expensive mistake is writing a *strong* brief for a task that no single agent run can finish correctly, then spending the review trying to decide which of the fifteen plausible-looking changes to reject. A workable brief produces a reviewable diff. A workable *task* produces a reviewable **plan** — a sequence of briefs, each of which earns a review of its own.

The rest of this module is about how to produce that plan. This chapter is about seeing, up front, that you need one.

## Four signals a task is too big

Not every big-feeling task is too big. The four signals below are the ones that actually predict trouble. One is yellow; two is a decomposition call; three or more and you are definitely writing a plan, not a brief.

### 1. Unbounded blast radius

You cannot name, in advance, the complete list of files the diff will touch. You can name the entry points — "it starts in the auth middleware" — but not the full set.

Signs:

- You find yourself writing Context package bullets like "and anything else that depends on `User.email`", which is not a list, it is a research task.
- A grep for the symbol you're changing returns results in three or more subsystems.
- A teammate, asked to list the affected files from memory, lists a different set than you do.

Why it matters: the review step depends on your knowing what *should* have changed. If you can't enumerate that before the run, you can't tell at review time whether the agent missed a file or there was no file to miss. Mod-001's "I could do this myself" test fails before you start — not because you lack the skill, but because the perimeter is not drawn.

### 2. Unknown unknowns

The task turns on facts you don't yet know and can't predict from reading the repo. You know roughly what the code *should* look like, but not whether the system can actually do it — because a downstream service, a schema constraint, or an undocumented invariant may force a shape you haven't thought of.

Signs:

- Your Done section quietly becomes "and then we'll figure out the rest."
- You cannot answer "what will the test assert?" because the right assertion depends on what you learn in the first hour.
- The task is best described as "investigate and then fix," not "fix."

Why it matters: an agent given an unknown-unknowns task does not pause and say "I don't know." It picks a reasonable-looking shape, writes code against it, and returns. You then spend review time deciding whether the shape is right — a decision the brief should have made. **Investigation is its own stage**, with its own brief, and it ends with a written artifact (a diagram, a note, a failing-but-correct test) that the next stage depends on.

### 3. Cross-subsystem dependencies

The change spans two or more subsystems that are reviewed by different people, deployed on different cadences, or governed by different invariants. A migration that touches the schema, the ORM layer, the API serializer, and the public SDK is the canonical example.

Signs:

- The diff would require simultaneous changes to code owned by two or more teams, or to layers that each have their own test suite.
- The rollback plan is "revert the whole thing and hope nothing in production is already using the new shape." A real rollback is per-layer.
- The order of merging matters — merging the API change before the schema change breaks production; the other order breaks the SDK consumers.

Why it matters: a single-run diff loses the ability to deploy each layer independently. You ship a big-bang change, review a big-bang change, and roll back a big-bang change. Even if the agent writes every line correctly, the *shape* of the change is wrong because its atomicity is wrong. A staged plan — schema first, then ORM, then API, then SDK — keeps each stage reviewable and each deployment reversible.

### 4. Multi-session memory requirement

The task is larger than a single working-context's worth of state. You can feel the edges: the agent would need to remember decisions it made in stage one when it reaches stage four, but by stage four the files from stage one will have scrolled out of its context window.

Signs:

- You estimate the work in days, not hours.
- A faithful brief would include "and remember earlier that we decided X" three or more times.
- The agent cannot hold the full fileset in memory at once; it will have to re-read files and may contradict earlier choices.

Why it matters: a coding agent does not have your weeks of mental model. Every scroll of context is partial amnesia. If the task requires remembering more than fits in one session, each session needs to **commit its memory to the repo** — as documents, test fixtures, decision records, or just well-named stub files — so the next session reloads from the repo instead of from the first session's working context. Chapter 06 is this problem; you cannot wave it away in the brief.

## A quick triage test

Before you write the brief, answer four yes/no questions about the candidate task:

1. Can I list every file the diff should touch, and would a careful teammate list the same ones?
2. Do I know, before the run, what success looks like concretely — the test command, the acceptance bullets, the shape of the fix?
3. Does the whole change belong on one branch, under one review, with one deploy and one rollback?
4. Could a single agent session hold the full state the task depends on, without re-reading the repo?

If the answer is **yes to all four**, write a brief and run it. This module is about the other case.

If you got **one no**, the task is scalable with the mod-002 six-part brief — pay extra attention to the one section that answers the "no" and run it as a single task.

If you got **two or more nos**, stop writing the brief. You are writing a plan instead. The rest of this module — review-friendly cuts, staged briefs, fan-out handling, session handoffs — is how.

## Two cautionary cases

### Case A: the sympathetic rename

"Rename `User.name` to `User.full_name` everywhere, and update the tests."

This feels one-file. It is five, or fifty, depending on your repo. A grep across a medium service might surface callers in the API serializer, the admin templates, the billing emails, the event payloads, the SDK, and three test files. A single agent run will do a middling job: it finds the most obvious call sites, misses one in a template that uses a dynamic attribute lookup, breaks a downstream consumer whose contract you had already forgotten about, and ships a PR too large to review honestly.

The decomposition cut is **by caller surface**: rename the field with a transitional alias in stage one, migrate the API layer in stage two, migrate the templates in stage three, migrate the emailer in stage four, remove the alias in stage five. Each stage is reviewable. Each stage is deployable. The alias is the staged plan's version of a load-bearing comment: it lets each stage ship independently.

### Case B: the "small" migration

"Switch the password hashing from bcrypt to argon2."

Three lines in `auth.py`, right? Not quite. A real migration has to:

- Keep existing users able to log in with bcrypt hashes.
- Re-hash on successful login.
- Update the hash-strength configuration.
- Update the password-reset flow.
- Add a flag so you can disable argon2 if it goes wrong.
- Update tests that assert a hash prefix.

That's five files and at least two deploys (one to ship the dual-read, one to flip the default). Six, if you want a cleanup commit that removes bcrypt once everyone's migrated. Delegate this as one task and the agent will do one of two things: ship a three-line change that ignores all existing users, or ship a four-hundred-line change that tries to do all six at once and gets steps three through six subtly wrong. The decomposition cut is **by invariant preserved per stage**, which chapter 03 is about.

## This chapter in one move

Before you brief, ask: *could one person review this diff in one sitting and sign off with confidence?* If the honest answer is no, the task is too big. Either you don't know the perimeter yet (do an investigation stage first), the surface is too wide (cut by subsystem or layer), or the memory need exceeds one session (write a staged plan with repo-committed handoffs).

That instinct — the review-sized sanity check applied *before* the run, not after — is the whole discipline of this module. The rest is how.

## Summary

- A brief has a floor; some tasks sit below it. Writing a longer brief for one of those is more expensive than writing a plan.
- Four signals: **unbounded blast radius, unknown unknowns, cross-subsystem dependencies, multi-session memory**. Two or more and you are decomposing.
- The triage test is four yes/no questions about the perimeter, Done, deployability, and memory. Two "no"s means plan, not brief.
- The decomposition cut comes from the signal: unknown surface → investigate first; wide surface → cut by subsystem or layer; wide memory → stage with repo-committed handoffs.
- Chapter 02 grounds *why* decomposition beats one-shot delegation at today's reliability levels; chapters 03–06 are how to actually do it.
