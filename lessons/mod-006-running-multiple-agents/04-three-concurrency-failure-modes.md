# 04 — Three Concurrency Failure Modes

Three failures eat most of the value of running concurrent agents. Each has a specific symptom, a specific cause, and a specific fix that lives in the coordination contract (chapter 02), not in the agent. Learn to name which one is happening on your own runs — the honest post-mortem is the main compounding asset here, the same way it is for first-task failure modes in mod-001.

## Why this matters

If you can't name the failure mode, you'll do one of two bad things: blame the model (so the fix routes to retries that do not help) or blame "concurrency" in general (so you give up on parallel work, including the cases where it was actually working). Named failure modes route the fix to the exact piece of the contract that was missing, so the next run is better.

## 1. Silent merge conflicts

**Symptoms.** Both branches merge cleanly — no textual conflict — and CI is green on `main`. Days later something breaks that nobody touched in isolation: a config key that both agents added differently, a migration that both agents numbered independently, a package version one agent bumped and the other downgraded. The git log doesn't show a conflict, because at the text level there wasn't one.

**Why it happens.** "Conflict" in Git is a *textual* notion: two branches edited the same lines. Concurrency failures are *semantic*: two branches edited the same system property without editing the same lines. A dependency pin bumped in `package.json` by one branch and a new dependency added to it by the other merges without a hiccup and produces a tree that has never been tested. A new config key added by one branch and a schema check added by the other merge fine, but the running system now rejects its own config.

The usual common ancestors of this failure:

- Dependency manifests edited by both branches.
- Schema / contract files (OpenAPI, GraphQL, Proto, SQL migrations) where both branches added siblings.
- Generated code — both branches regenerated a client from a schema and got different line orderings.
- Database migrations with timestamp-colliding filenames.
- Feature flag defaults flipped by one branch; new call site added by the other.
- Barrel / `index.ts` / `__init__.py` files re-exporting things both branches added.

**Diagnostic cues.**

- The merge was conflict-free *and* at least one of the files above appeared in both diffs' file lists.
- CI on each branch was green; CI on `main` after the second merge is red (or worse — green but misbehaving at runtime).
- A test that passed on both branches now fails only on `main`.

**The fix.** Three layers, used together:

- **The forbidden-file list in the coordination contract (chapter 02).** Dependency manifests, schema files, migrations, and barrel/index files are *shared by default*. Both agents' briefs list them as "do not touch." Changes to them happen in a serializing step owned by one hand after the parallel block.
- **A post-merge integration run.** After the last branch lands in `main`, re-run the full test suite from a fresh checkout. Per-branch green CI is not sufficient.
- **The hard rule for the three riskiest cases.** New migrations: one branch at a time. Dependency changes: one branch at a time. Schema / contract files: one branch at a time. If both agents need to change the same one of these, you have a serialised task, not a parallel one. Serialise it.

## 2. Duplicated review burden

**Symptoms.** You planned the parallel run on the theory that "two diffs in parallel is faster than two diffs in series." Both diffs land on your desk. You spend a full hour on the first (because you're tired from writing two briefs instead of one), and another full hour on the second (because by then you're tireder still). The elapsed-to-merge-both time is longer than it would have been to do them one after the other with a break in between.

**Why it happens.** Review is a serial cognitive operation, and it is a *fatiguing* one — the fifth hunk of a diff gets less attention than the first. Running two agents in parallel doesn't buy you parallel review; it buys you back-to-back reviews, which are worse than spaced ones. You have fooled yourself about where the throughput savings came from.

Two sub-variants:

- **Bandwidth over-commitment.** You habitually keep three to five agents in flight, and the review queue ages faster than you can clear it. Agents idle waiting for your feedback; the "parallel" wall clock stretches to serial-with-overhead.
- **Shallow review under pressure.** When the queue is long, you review each diff less carefully. The defect rate goes up, which means more follow-up loops, which means a longer end-to-end time *and* a worse diff at the end. See mod-001 chapter 04 failure mode 1 for the shape — concurrency makes that failure more likely, not less.

**Diagnostic cues.**

- Your reviews are getting shorter over the course of a single parallel run. (Compare the length and specificity of your review notes on diff 1 vs. diff 3.)
- You are "skimming" a diff and telling yourself it is fine. You'd have read every line if it were the only one in the queue.
- A defect caught in the first review would have been caught in the second, if the second had received the same attention as the first.
- End-to-end merge time is measurably worse than your last comparable sequential sprint (see chapter 05 on measuring this).

**The fix.**

- **Cap the parallel degree.** The default is **two.** Move to three only when the diffs are small *and* genuinely independent *and* you have a free review block scheduled. Do not casually hold five in flight.
- **Schedule the review block, don't let it arrive.** Before you launch the agents, block the hour the review will land in. If you cannot block it, do not launch the second agent — you do not yet have the review bandwidth.
- **Review in the ordered order, not the arrival order.** Chapter 02's review-queue ordering exists so that the review you do first is the review that most needs to be first, not the diff that happened to arrive first.
- **Stop running when fatigue shows.** If you catch yourself skimming, pause, write down where you were, and resume after a real break. A tired review is a defect-generation step.

## 3. Cost blow-up from overlapping scopes

**Symptoms.** Two agents on "similar" tasks each spend the first ten minutes reading the same twenty files to orient themselves, each regenerate the same test fixtures, each try the same wrong approach, each pay for roughly the same model turns twice. The elapsed time is fine; the token / dollar cost is close to double what the serial version would have been. On a weekly rollup you notice concurrent sprints cost markedly more and ship about the same.

**Why it happens.** Agents are stateless across sessions. Two of them, given overlapping scopes, will each do the whole discovery phase from scratch. The discovery is where a lot of the cost lives — reading the repo, finding the right files, running the test suite once to see what's there. Paying for that twice buys you nothing.

A second cause: "parallel for the sake of parallel." A task that is one task has been artificially split into two. Agent A's work and agent B's work overlap by design, and the overlap is the cost.

**Diagnostic cues.**

- The two agents' session logs show them reading largely the same files in the first N minutes.
- Both agents' briefs end up quoting the same context block verbatim.
- One of the diffs is a strict subset of what the other agent also produced.
- Per-sprint token / cost telemetry (if your harness exposes it) shows a disproportionate jump without a matching output jump.

**The fix.**

- **Partition the scopes narrowly at the briefing stage.** Chapter 02's file-ownership partition is also a *discovery-ownership* partition. If agent A's scope is `src/pricing/**`, agent A has no reason to read `src/billing/**`; forbid it, in the brief, and the exploratory reads stop.
- **Pre-digest shared context once.** If both agents need to know "how routing works in this app," write a one-page context note once and include it in both briefs. You are paying the model to re-read that context *twice* if you don't.
- **Collapse artificially-split tasks.** If the two briefs look like each other, they should probably be one brief handed to one agent. Two agents are for cases where the work is genuinely two things.
- **Watch the telemetry.** Harnesses that show per-session token or dollar cost give you the cheapest reality check: a parallel sprint should cost ~2× a serial one and ship ~2× the work. If the cost is higher or the output lower, fix one of these causes before the next run.

## How these three interact

The three failure modes compound rather than separate.

- A shared-file conflict (failure 1) that nobody notices until review arrives extends the review burden (failure 2). The defect from the first failure is caught late, if at all, because the second failure made you skim.
- An over-wide scope (failure 3) is where the shared-file edit (failure 1) tends to come from. Narrowing scopes narrows both costs.
- Chapter 02's contract, taken seriously, prevents all three. Not taken seriously, all three show up in the same sprint.

If you hit any of them, do not shrug. Write the clause of the contract that would have prevented it, add it to your default template, and run the next sprint against the new template. The template is the only durable memory this role has.

## Spotting these on your own runs

At the end of a parallel sprint, write one of three sentences per failure mode:

- `Hit it, here's how:` — name the file, the hour, or the diff where it happened.
- `Nearly hit it, caught it because:` — name the clause of the contract, the item in the ledger, or the review habit that caught it.
- `Did not hit it this time because:` — name the specific guard that made it impossible.

Nonspecific answers are the tell that you did not actually audit. "I think the merge was clean" is not a clause; "I checked `package.json` on both branches and neither touched it" is. If you cannot be specific, the next sprint will teach the same lesson again.

## Summary

- Three failure modes: **silent merge conflicts, duplicated review burden, cost blow-up from overlapping scopes.**
- Silent merge conflicts live in shared files that merged textually but not semantically. The fix is the forbidden-file list plus a post-merge integration run.
- Duplicated review burden is the honest accounting of your own serial reviewing. The fix is a cap on parallel degree, a scheduled review block, and the discipline to stop when tired.
- Cost blow-up is two agents doing the same discovery twice. The fix is narrow scope partitions and a shared pre-digested context note.
- The three compound. Prevent them in the contract, not after the fact.
- End every parallel sprint with a three-sentence self-audit; the specificity of the answer is the measure of whether you actually looked.
