# 04 — Staged Plans: A Sequence of Briefs, Not One Long Brief

Chapter 03 gave you cuts. This chapter gives you the artifact the cuts produce: a **staged plan** — an ordered list of briefs where each stage is one agent run, and the next stage depends only on the state the previous stage *committed to the repo*. The plan is a design document for a sequence of delegations, and its shape is what makes the whole task reviewable.

## Why this matters

Mod-002 taught you to write one strong brief. A staged plan is not a longer brief; it is *n* strong briefs, held together by an explicit contract between stages. If that contract is written down — in the plan file, in the repo — the agent in stage 4 doesn't need to remember stage 1's decisions, because stage 1's decisions are *in the repo* for stage 4 to read. If the contract lives only in your head, you've recreated the long-run problem chapter 02 warned about, with extra steps.

The other reason this matters: a staged plan is the review surface for the *decomposition*, as distinct from the review surface for any one stage. A teammate who's never seen the task can read the plan and tell you whether the stages are the right stages, before any code has been written. Catching a bad decomposition at plan review is an hour saved; catching it at stage-four review is a weekend lost.

## The anatomy of a staged plan

A workable plan has these parts. Keep it in the repo — a plain markdown file under `docs/plans/<slug>.md` or equivalent, versioned alongside the code it will produce.

### 1. Goal (one sentence)

The same shape as a mod-001 goal: an outcome, not an instruction. This is the destination; the stages are the route.

### 2. The one-stage-only test for the whole task

A single bullet stating what "task finished" looks like, independently of the stage list. Usually one or two user-visible or system-visible properties. This is the acceptance bar that the final stage must satisfy. Writing it before the stage list keeps you honest — you can only plan backwards from a destination you've already named.

### 3. The stage list

For each stage, five fields:

- **Stage name** — one short phrase: `schema-add-column`, `dual-read-hashes`, `migrate-templates`. Name after the invariant established, not after the files touched. (The exercise in `exercises/exercise-01-exercise-01-split-a-repo-wide-rename.md` has you do this for a real repo-wide rename.)
- **Invariant established / preserved / removed** — the one thing the stage changes about the system's shape. One sentence.
- **Precondition** — the exact state the repo must be in before the stage starts. Usually "stage N-1 is merged." Sometimes additional: "and the migration from stage N-1 has run in staging." Explicit, falsifiable.
- **Brief** — the mod-002 six-part brief (Goal, Context package, Constraints, Acceptance criteria, Boundary conditions, Non-goals) for this stage. Written now, not when the stage starts. The whole point of the plan is that stage-4's brief exists before stage-1 runs.
- **Done artifact** — the specific, committed thing that proves this stage finished. A test command that now passes. A row in a migration log. A new file in a known location. Something the *next* stage's brief can reference by name.

The Done artifact is load-bearing. It is the thing that commits state to the repo so the next stage can reload it from there. Vague Done artifacts ("auth is migrated") create the same problem as vague Done sections in a single brief: no shared bar, no clean handoff. Chapter 06 is the full treatment of handoff artifacts; this chapter asks only that each stage name one.

### 4. Dependency graph (if more than linear)

If the stages are strictly sequential, say so in one line. If some stages can run in parallel, draw the dependency graph:

```
stage-1 -> stage-2 -> stage-3
                    \-> stage-4 -> stage-5
```

Most plans are linear. Branching plans are mod-006 territory (concurrent agents); a staged plan that branches is signalling that the *next* module's techniques are coming into play. If you're staging and you need branching, keep the plan but mark the parallel stages as "mod-006 execution" and come back to them after that module.

### 5. Rollback shape

One sentence per stage: if this stage has shipped and a later stage needs to be abandoned, what does "undo" look like for this stage? For many stages the answer is "revert the commit"; for migrations, infrastructure, or external integrations, it's often more. Writing this at plan time is how you catch irreversibility *before* you've invested four stages in a trajectory that cannot be undone.

## A worked example: the password-hashing migration

Chapter 01 flagged the "small migration" of bcrypt → argon2 as a cautionary case. Chapter 03 named the invariant cut. Here is the staged plan it produces, abbreviated. The full briefs under each stage would be fleshed out to the mod-002 six-part shape; the skeleton below is what the plan file looks like at the stage-list layer.

> **Goal:** Migrate stored password hashes from bcrypt to argon2id across all user accounts, without forcing any user to re-authenticate.
>
> **Task-wide acceptance:** After the full plan is merged and the deploy cycle completes, (a) all new users' passwords are stored as argon2id, (b) every existing user can still log in, and (c) bcrypt code paths are removed. No manual data migration is required.
>
> **Stages:**
>
> 1. **`verifier-accepts-both`**
>    - **Invariant established:** The password verifier accepts an argon2id hash as valid for login.
>    - **Precondition:** main branch is at HEAD; no pending auth work in flight.
>    - **Brief:** Extend `auth/verify.py` to call `argon2.verify` when the stored hash has the argon2id prefix. Keep the bcrypt path unchanged. Update `tests/auth/test_verify.py` with a fixture argon2id hash and a passing-login case. `Constraints`: no behavior change for existing bcrypt users; no new runtime dependency if `argon2-cffi` is already in `requirements.txt`, otherwise pin it exactly once in that file.
>    - **Done artifact:** `pytest tests/auth/test_verify.py -k argon2 -v` passes. The verifier function exports both code paths, confirmed by the new test.
>    - **Rollback:** revert the commit; no production change in behavior for existing users.
>
> 2. **`writer-dual-writes`**
>    - **Invariant established:** New passwords are stored as argon2id; successful bcrypt logins trigger a one-time rehash on login.
>    - **Precondition:** `verifier-accepts-both` is merged and deployed to production (dual-read is live before dual-write).
>    - **Brief:** In `auth/hash.py`, change the default hasher from bcrypt to argon2id. In `auth/login.py`, after a successful bcrypt verification, re-hash the password with argon2id and update the user row. Add tests covering (a) new signup → argon2id, (b) bcrypt login → rehash observed.
>    - **Done artifact:** A metric `auth.hash.rehash_on_login_total` exists (or logs, if the repo doesn't have metrics) and increments on a bcrypt-login rehash path, confirmed by an integration test.
>    - **Rollback:** revert the commit; already-rehashed users remain argon2id (which is fine — stage 1's verifier accepts both).
>
> 3. **`rollout-observation`**
>    - **Invariant preserved:** No user is locked out. Rehash ratio approaches 100% as users log in.
>    - **Precondition:** `writer-dual-writes` is merged and deployed; at least two weeks of login telemetry are available.
>    - **Brief:** No code changes. Write a short observation note in `docs/migrations/auth-hashing.md` with the measured rehash-on-login proportion, auth error rates during the window, and a go/no-go on proceeding to stage 4. Reviewed by the auth owner.
>    - **Done artifact:** The observation note is committed, signed off by the auth owner, and explicitly calls stage 4 safe or not-yet-safe.
>    - **Rollback:** not applicable — this is a confidence gate, not a code stage.
>
> 4. **`writer-single-writes`**
>    - **Invariant removed:** The bcrypt *write* path.
>    - **Precondition:** stage 3's observation note gives a go.
>    - **Brief:** Remove the bcrypt hasher from `auth/hash.py`. The verifier still accepts bcrypt. Delete the bcrypt-specific hash tests; keep the bcrypt-verify tests.
>    - **Done artifact:** `grep -r bcrypt.hash auth/` returns no matches; all tests pass.
>    - **Rollback:** revert the commit; bcrypt write path returns.
>
> 5. **`verifier-single-reads`**
>    - **Invariant removed:** The bcrypt *read* path.
>    - **Precondition:** at least one further observation window, confirming zero bcrypt verifications in production over the window.
>    - **Brief:** Remove bcrypt verification from `auth/verify.py`. Drop the bcrypt dependency from `requirements.txt`. Delete the bcrypt verify tests.
>    - **Done artifact:** `grep -r bcrypt auth/` returns no matches; the dependency manifest no longer lists bcrypt; all tests pass.
>    - **Rollback:** requires a point-in-time restore for any user who logged in during an outage window — this is the first stage with irreversibility, and that is deliberate: it is also the last stage.

Read that list. Five stages. Three code changes and two gates. Each stage has a specific invariant, an explicit precondition, a brief that fits a single agent run, a Done artifact a reviewer can check, and a rollback shape. The plan — not any individual brief — is the artifact that proves the migration is safe.

## What the stage boundary buys you

Four things live at the boundary between two stages, and each one buys you something you cannot buy inside a long run:

- **A code review.** A human (and your CI) reads the diff before the next stage begins. Defects stop compounding.
- **A deploy.** Each stage's state goes to production (or staging, depending on your deploy posture) and is observed. Issues surface against real traffic, not against your laptop.
- **A fresh context window.** The next stage's agent starts clean, with no accumulated token debt from the previous run. Instruction-following is near its ceiling.
- **An option to re-plan.** If the previous stage surfaced something you didn't know, you get to rewrite the remaining stages before running them. This is the move chapter 05 is about.

The last one is why staged delegation beats one-shot even when the one-shot *could* fit in the horizon. A one-shot has no cheap replan point; a staged plan has n-1 of them.

## Writing the brief for stage N when stage N-1 hasn't run yet

A common worry: "how can I write stage-4's brief if I don't know what stage-3 produced?" The answer is: you write the brief against the **committed contract**, not against the generated code. Stage 3's Done artifact says "a module at path X exports function Y with signature Z." Stage 4's brief references X, Y, and Z by name. If stage 3 ships a different signature, that is a *stage 3 failure* — stage 3 didn't meet its own Done — not a stage 4 ambiguity. The plan is the contract; the stages fulfill the contract.

That property is what makes the plan review valuable before any code is written. A teammate can look at the stage list and say "wait, stage 2 produces X, but stage 3 expects X' — those don't match." That mismatch is cheap to fix in a plan diff. It is expensive to fix across three merged stages.

## When the plan should change

Plans are not immutable. The explicit replan points are:

- **After the first stage runs** and you've learned something that invalidates a later stage's brief.
- **After a plan review** surfaces a cut that doesn't hold up.
- **After fan-out** (chapter 05): a stage surfaces a sub-task you didn't know about. You stop, re-plan the remaining stages, and continue.

Plan changes should be commits to the plan file, not quiet rewrites. The plan's history is part of the audit trail: future-you reading the repo should be able to see that stage 3 was re-written after stage 2 surfaced a new constraint, and why. A plan that silently mutated is almost as bad as no plan — the sequence of decisions is the second-most-valuable artifact in the module, after the diffs themselves.

## Two warnings

- **Plans that are too granular stop being useful.** If every stage is one-line, the plan is a to-do list and the discipline evaporates. Aim for stages that are each one agent run (as chapter 02 bounds it) and each produce a meaningful review artifact. Three to seven stages is the usual range for a well-cut plan; more than ten and you're probably looking at a project (mod-006 + Project 103), not a module-sized plan.
- **Plans that live only in chat die with the chat.** A plan written in the agent's chat window, not committed, is a plan nobody else can see and future-you can't read. Commit the plan file *before* running stage 1. The first commit of a staged task is the plan.

## Summary

- A staged plan is an ordered list of briefs, each one an agent run, each one depending only on the committed state the previous stage left in the repo.
- Each stage has five fields: name, invariant, precondition, brief, Done artifact. Rollback is one sentence per stage. The whole plan is reviewed before stage 1 runs.
- The stage boundary buys code review, deploy, a fresh context window, and the option to re-plan. Those are the compounding failures from chapter 02 that a one-shot cannot avoid.
- Write every stage's brief against the committed contract, not the generated code. Mismatches surface at plan review, not at stage-N review.
- Commit the plan to the repo. Plan changes are commits, not silent rewrites. The sequence of decisions is part of the deliverable.
