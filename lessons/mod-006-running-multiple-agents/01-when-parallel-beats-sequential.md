# 01 — When Parallel Beats Sequential

Running two agents is not twice as fast as running one. Sometimes it's faster; sometimes it is slower, more expensive, and produces worse diffs. This chapter names the four cases where the parallel version actually wins and the shape of the cases where it does not.

## Why this matters

The appeal of concurrent agents is obvious — the agents run in parallel, so "of course" the work goes faster. But agents are not the bottleneck in this role; *you* are. Every parallel run adds coordination before the fact and merges + review after. If the serial wait you saved is smaller than the overhead you added, you spent money and attention for a slower cycle.

Learn to see which case you're in *before* you spawn the second session. That is the skill this chapter teaches.

## The default is sequential

Start sequential. One agent, one brief, one review loop. Add a second agent only when you can name — out loud, before you start — which of the four cases below applies and why your coordination overhead will be smaller than the serial wait you save.

This is the opposite of the autoscaling instinct. Agents are cheap; your eyes and your judgment are not. Sequential delegation respects the scarce resource.

## The four cases where parallel wins

### 1. Independent subsystems

Two agents work on two different parts of the system that share no production files and no runtime coupling. Think: one agent on an email-templating module, another on an unrelated reporting endpoint; the two trees never touch.

**Why it works.** The merge is trivial — the file sets are disjoint. Review is still two reviews, but each is scoped, and you can time-slice between them.

**What makes it break.** "Independent" that turns out to share a config file, a dependency pin, or an OpenAPI schema. If either agent will touch a `package.json`, a shared `settings.py`, a generated client, or the test-runner config, the subsystems are not independent for the purpose of this run. Treat those files as forbidden territory in the brief (chapter 02), or go sequential.

### 2. Independent-review branches

Two unrelated small changes to the *same* codebase — a lint fix in one service and a bug fix in another, say — that touch different files and that you would review in two separate PRs anyway. One agent per branch, two PRs, two reviews.

**Why it works.** You were going to review them in separate passes regardless. Running them in parallel costs only the briefing overhead.

**What makes it break.** The two "unrelated" changes actually share a utility file, a test fixture, or a feature flag. See the silent-merge-conflict failure mode in chapter 04.

### 3. Prototyping multiple approaches

Same goal, intentionally different implementations, so you can see the trade-offs side by side before choosing. "Try approach A: a new column on the users table. Try approach B: a separate `user_prefs` table." You accept only one; you throw the other away.

**Why it works.** You are buying comparison, not throughput. The second agent's cost is the price of a decision you would otherwise make by argument-from-authority or by guessing.

**What makes it break.** You keep both. The output of this case is a decision, not two merged diffs. If you cannot say ahead of time how you will pick between them, the exercise is theatre — write the decision criteria first, then run the approaches. Exercise 02 practises this discipline.

### 4. Embarrassingly-parallel refactors

The same mechanical change applied to N independent files or modules — rename a helper across 20 unrelated call sites; port 15 React class components to hooks; add a copyright header to every file in a directory. Each file is its own task; no file's change affects any other's.

**Why it works.** The work is literally independent at the file level. Partition by file list, give each agent a non-overlapping slice, and the merge is a concatenation of trees.

**What makes it break.** The rename hits a shared index file (a `mod.rs`, an `__init__.py`, a barrel `index.ts`) that every slice has to edit. Carve the shared file out and give it to one agent at the end, as a serializing step; do not let N agents race on it. Ownership of the shared file is a coordination-contract problem (chapter 02).

## When parallel loses

If none of the four above fit, go sequential. The specific signs that the second agent is about to cost you more than it saves:

- **Shared critical files.** The two scopes both have to edit a `settings.py`, a `schema.graphql`, an `openapi.yaml`, a `docker-compose.yml`, or a database migration. Shared config is the number-one source of silent conflicts (chapter 04).
- **Design-ambiguous tasks.** Two agents, given the same ambiguous spec, will reliably diverge on the design. Reconciling the two diffs costs more than running one, taking the decision, and briefing the next.
- **The review of one informs the brief of the other.** If you planned to read agent A's diff before briefing agent B — because B's scope depends on A's design choice — that dependency has to be serialised. Running them concurrently either forces you to brief B blind or forces you to throw away one of the diffs.
- **You are already the bottleneck.** If your review queue is backed up and the next agent would just sit in the queue longer, spawning it doesn't speed anything up — it just costs tokens and makes the queue longer.

## A diagnostic: the one-sentence test

Before spawning a second agent, say — out loud, to yourself — the sentence:

> *The second agent is worth running because \_\_\_ , and it will not conflict with the first because \_\_\_ .*

If you cannot finish the first blank with one of the four cases above, you are spawning on reflex and should not spawn.

If you cannot finish the second blank with a specific file-level scope statement — a path, a service name, a module boundary — you are about to hit chapter 04's first failure mode. Write the coordination contract (chapter 02) first.

## The hidden cost: your attention is serial

Even when the agents run in parallel, your review is serial. You cannot read two diffs at once, and if you try, you will do both reviews worse. Concurrency gains show up in *elapsed-to-first-merge* only if your review cadence can keep up with the agents' finishing cadence.

A useful back-of-envelope rule: **one reviewer sustainably supervises two to three concurrent agents on well-scoped tasks.** Beyond that, the review queue backs up, agents sit idle waiting for feedback, and the "two is twice as fast" fiction becomes "two is fifty percent slower." Chapter 05 shows how to measure this on your own work rather than taking the rule as gospel.

## Summary

- The default is sequential. Add parallel sessions only when you can name the case.
- The four cases where parallel wins: **independent subsystems**, **independent-review branches**, **prototyping multiple approaches**, **embarrassingly-parallel refactors.**
- The signs it loses: shared critical files, design ambiguity, serialised-review dependencies, saturated reviewer bandwidth.
- Before spawning the second agent, finish the one-sentence test: why is this one of the four cases, and what prevents them from colliding?
- Your review is always serial. Concurrency wins only when the agents' parallelism isn't blocked by your sequential eyeballs.
