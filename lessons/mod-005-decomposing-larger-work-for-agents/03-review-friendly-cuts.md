# 03 — Cut for the Reviewer, Not for the Generator

Once you've decided to decompose, you have to choose *how*. Two tempting heuristics will pull you in opposite directions. One asks "how can I make it easy for the agent to generate each piece?" The other asks "how can I make it easy for me to review each piece?" They lead to different cuts. Pick the second one.

## Why this matters

A decomposition is only useful if each stage ends in a review you can finish honestly. A plan that produces five "easy to write" diffs you cannot confidently review is not a plan — it is five rounds of guessing. The value of staging comes from the *review*, which is the step that catches the compounded errors chapter 02 warned about. Cut along the lines a reviewer thinks in, and the staging pays off. Cut along the lines a code generator finds convenient, and you've just split the work without adding review discipline.

## Two kinds of cut

### Code-generation-friendly cuts (the trap)

The agent — or a reflex in you — will often propose cuts like:

- "Stage 1: all the new files. Stage 2: wire them up."
- "Stage 1: everything in the backend. Stage 2: everything in the frontend."
- "Stage 1: the happy path. Stage 2: error handling. Stage 3: tests."
- "Stage 1: the scaffolding. Stage 2: the logic. Stage 3: polish."

These cuts have one thing in common: each stage is easy to *write*. They also have a second thing in common that you only discover at review time: each stage is **hard to independently verify**. The stage-1 new-files diff is dead code until stage 2 wires it up — there's nothing to assert about its behavior. The backend/frontend split produces two diffs whose combined contract cannot be checked until both land. "Tests last" produces two stages where the production code is unreviewable (no tests exist to confirm it) and then a tests-last stage that is trivially passing (because it was written against the code, not against the behavior — the mod-003 test-gaming failure mode, scaled up).

The trap is recognisable by a single question: *if I accept this stage and nothing else, is the system in a valid, review-passing state?* If the answer is "no, you have to accept stage 2 as well before anything makes sense," the cut is code-gen-friendly, not review-friendly.

### Review-friendly cuts

A review-friendly cut produces stages where each one, on its own, has:

- **A clear invariant it preserves or establishes.** You can state, in one sentence, what is now true of the system that wasn't true before this stage — and nothing else.
- **An independently verifiable Done.** There is a test, a command, or a behaviour you can point at and say "this is the thing this stage made work."
- **A merge/deploy option.** Even if the next stage never lands, this one leaves the system in a valid, shippable state.
- **A bounded blast radius.** One subsystem, one layer, one invariant per stage. Multiple of those per stage and you've just made a smaller version of the oversized task.

Three cuts — by subsystem, by layer, by invariant — produce review-friendly stages almost by default. They are the three to reach for first.

## Cut 1 — by subsystem

One stage per subsystem. The auth stage is reviewable by whoever owns auth. The routing stage is reviewable by whoever owns routing. Each stage is a complete, self-contained change inside the subsystem's boundary.

Use when:

- The task spans subsystems with distinct owners, ownership rules, or test suites.
- Each subsystem has a well-defined contract with the others, so the cut lines are natural.
- The subsystems can be deployed independently (or deployed together but reviewed separately).

Example — adding a new audit-log feature across a web app:

1. **Stage 1: the audit-log subsystem itself.** New module with the writer, the reader, the schema, and its tests. Nothing else in the repo calls it yet. Reviewable as "does this module behave?"
2. **Stage 2: the auth subsystem writes to audit log.** The auth code is the only consumer in this stage. Reviewable as "does auth call the writer with the right data, and does it degrade gracefully if audit log is down?"
3. **Stage 3: the admin subsystem reads audit log.** The admin UI gets a page that queries the reader. Reviewable as "does the admin page render the right rows, and does access control gate it?"

Each stage touches one subsystem (plus a thin contract to its neighbour). Each ends in a mergeable state. Each is reviewable by one person.

## Cut 2 — by layer

One stage per layer. In a classic three-tier app: the data-layer change in stage one, the service-layer change in stage two, the API-layer change in stage three, the client change in stage four. Each stage is a vertical-slice change at one horizontal position.

Use when:

- The task is a cross-cutting feature (not a refactor) that requires every layer to understand the new thing.
- Deployment safety matters — layer-by-layer gives you per-layer rollback.
- Each layer has its own test strategy you'd use anyway.

Example — adding a new user-facing field (`display_name`) from the database up:

1. **Stage 1: schema.** Add the column, nullable with a sensible default, plus a migration and a schema test. Reviewable as "does the schema evolve safely for existing rows?"
2. **Stage 2: model / ORM.** The ORM layer exposes the field read-only. Reviewable as "does the model expose the field with correct types, defaults, and validation?"
3. **Stage 3: API.** The API serializer includes the field; the API deserializer accepts updates. Reviewable as "does the API round-trip correctly and reject invalid values?"
4. **Stage 4: UI and SDK.** The client surfaces the field. Reviewable as "does the UI render it and does the SDK expose it?"

Each stage preserves the "nothing downstream breaks" invariant — because each stage leaves the next layer's old behavior intact until it is updated. That property is what makes per-layer rollback real.

The anti-pattern this cut defeats: the "I'll do everything at once and it's atomic" instinct. In a running system, nothing is atomic across deploys; staged-by-layer is what matches the deploy reality.

## Cut 3 — by invariant

One stage per invariant you preserve, establish, or remove. This is the right cut for migrations, refactors, and anything where the shape of the system is changing and you need to prove the shape change didn't break something.

Use when:

- The task is "change the system from state A to state B" and the review question is "does every invariant that held in A still hold in B?"
- There are three or more invariants to preserve and you can't convincingly check them all in one review.
- The migration will deploy in multiple steps anyway — expand/migrate/contract, or dual-write/backfill/cutover.

Example — switching password hashing from bcrypt to argon2 (the cautionary case from chapter 01):

1. **Stage 1: dual-read.** The verifier accepts both bcrypt and argon2 hashes. Invariant established: *every existing user can still log in.* Nothing else changes yet.
2. **Stage 2: dual-write.** New users get argon2 hashes; successful bcrypt logins trigger a rehash. Invariant established: *new credentials are stored in the new scheme.* Both schemes remain valid.
3. **Stage 3: backfill verification.** A read-only report confirms the rehash-on-login proportion is where you expected. Invariant preserved: *no user is locked out.* No production change in this stage; it is a confidence gate.
4. **Stage 4: single-write.** Writes default to argon2 only. Invariant removed: *bcrypt write path.* Reads still accept both.
5. **Stage 5: single-read.** Once telemetry shows ~0 bcrypt reads, remove the bcrypt verifier. Invariant removed: *bcrypt read path.*

Each stage names a specific invariant. The review question is "did this stage preserve what it was supposed to preserve and change only what it was supposed to change?" — a question that can actually be answered in a reasonable sitting.

## How to pick which cut

A quick selector:

- If the work spans **owners** — pick **by subsystem**.
- If the work spans **deploy / rollback boundaries** — pick **by layer**.
- If the work is a **migration or a refactor** — pick **by invariant**.
- If two cuts both apply — pick the one that produces **smaller stages**. It's easier to merge two small stages than to split one big one later.

When none of the three fits, the task is probably not "too big" in the sense chapter 01 meant; it is "too vague." Go back and sharpen the goal before decomposing.

## Four anti-patterns

Decomposition can be done wrong. Four shapes to recognise in your own plans:

- **Horizontal-first (test-first-separately).** "I'll do the tests in stage one and the code in stage two." Stage one is a diff of failing tests with no production change — ship it and CI stays red, which trains reviewers to accept red CI. Combine the test with the code change that makes it pass.
- **Scaffolding-and-polish.** "Stage one is the skeleton, stage two is the real work." The skeleton has no behavior to review and is dead code until stage two. Fold the skeleton into the stage that makes it do something.
- **Monolithic rewrite in two halves.** A big refactor split in half along "the first half, then the second half." The halves are not independently meaningful. Rethink the cut along invariants or layers.
- **Parallel-first.** "I'll fan out all five stages and merge them later." If the stages are truly independent, this is mod-006 territory, not a decomposition — merge the mental model with mod-006 before you try it. If they are *not* independent, you have invented a merge nightmare.

## A diagnostic: the one-stage-only test

After you've written your stage list, ask this question of **every** stage: *if I accept this stage and never ship the next one, is the system in a valid, review-passing, deployable state?*

- **Yes to all stages** — you cut right.
- **No for one stage** — fold that stage into the one before or after it, so the combined pair is valid.
- **No for most stages** — you cut by code-generation convenience, not by review. Scrap the plan and try a different cut.

The one-stage-only test is harsh. It should be. The whole point of staged decomposition is that each stage buys you something a reviewer can confirm and a deploy can ship. If a stage doesn't, it isn't buying you anything.

## Summary

- Cut along review lines, not generation lines. A stage you can't confidently review is not a stage; it's a piece of a long run.
- Three cuts cover most cases: **by subsystem** (owners), **by layer** (deploy boundaries), **by invariant** (migrations and refactors).
- Anti-patterns: tests-first, scaffolding-and-polish, two-halves-of-a-rewrite, premature parallel. Each produces stages that are convenient to generate and painful to review.
- The one-stage-only test: if any stage leaves the system in an invalid state when accepted on its own, redo the cut.
- Chapter 04 is how to turn a right-shaped cut into a sequence of briefs each stage runs against.
