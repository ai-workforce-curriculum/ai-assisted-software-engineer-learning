# Exercise 03: Background Agent Triage

**Role:** AI-Assisted Software Engineer · **Time:** ~2 hours (plus wall-clock while agents run) · **Output:** a running-agent ledger, three to five async submissions, a triage writeup

## Goal

Launch three to five background / asynchronous agents on separate small tasks, keep a running ledger of what's where, and triage the results in the order *you* chose rather than the order they arrived. Measure what you notice about background work that you did not notice in Exercise 01's foreground parallel run.

This exercise practises [chapter 03](../03-background-and-async-agents.md) (background surfaces and the ledger), [chapter 02](../02-the-coordination-contract.md) (contracts that span more surfaces), and [chapter 05](../05-measuring-throughput-honestly.md) (measuring across surfaces where the agent's clock is not the user's).

If your environment does not have a true background-capable agent product available (e.g., you only have access to a foreground-only tool), you can emulate the exercise using multiple foreground sessions that you start and then walk away from — the ledger discipline is the point, and transfers. Note the emulation in your writeup.

## Prerequisites

- You have completed Exercises 01 and 02 of this module.
- You have read [chapter 03](../03-background-and-async-agents.md) in full. Particular attention to the ledger and the "review without the run" subsections.
- You have access to at least one background / async agent surface: Cursor Background Agents, Claude Code background sessions, GitHub Copilot coding-agent async tasks (issue/PR-assigned), or an equivalent your team uses.
- You have a repository with three to five small, independent, real tasks you can brief. If you don't, fall back to any public repo you can branch on — even opening PRs against your own fork of an open-source project is a workable setup.

## Problem statement

Pick **three to five** small, real tasks in the same repository. Each task must:

- Be small enough that you'd estimate 15–30 minutes of foreground agent runtime if you did it yourself.
- Touch files that no other task in this batch will touch. (Use the forbidden-file list from chapter 02 to encode this in every brief.)
- Have a shared target branch — all tasks are against `main` (or whatever your default is), from independent feature branches.

Representative shapes: add a missing test case, rename an internal helper, update a `README` section, fix a lint warning, add a small CLI flag. Avoid anything design-ambiguous; async + ambiguous is a recipe for throwaway work.

Launch all of them asynchronously, as close together as practical — stagger by a minute or two to keep your ledger manageable, not more. Then step away.

## Requirements

Your submission is a bundle of six artifacts:

1. **A coordination contract** (chapter 02) covering the whole batch. Agents, branches, scopes, forbidden list, merge order. The forbidden list must include any file a plausible second task could have overlapped with (`package.json`, shared config, etc.).
2. **A running-agent ledger** (chapter 03). One row per task. Create every row *before* launching the agent. Columns: id, started, agent/surface, branch, scope summary, expected back, state. Update the state column as each agent reports — do not delete rows.
3. **The briefs**, one per task, each referencing the forbidden list from the contract verbatim.
4. **A triage order document** written *before* the first result arrives. State the ordering rule (chapter 02: blast radius first, then expiry, then size). Rank the N tasks under that rule as you expect to review them. Record the rank, not the time.
5. **The per-agent outcomes.** For each task: merged / needs-rework / discarded, with a one-line reason. If any were discarded, note why (silent conflict, out-of-scope diff, too late to matter, etc.).
6. **A triage writeup (300–500 words)** answering:
   - *Did any agents arrive in a different order than you expected?* Which?
   - *Did you review in the ledger-ordered order or in the arrival order?* If the arrival order won out, why?
   - *How many agents did you forget about?* Count honestly — "I had to be prompted by a notification" counts as "almost forgot."
   - *What's the one change to the ledger template you'd make for next time?* Something specific, not "pay more attention."
   - *What's the one change to the brief template that would reduce the review burden on background diffs?* Chapter 03's "review without the run" is a hint; be specific about which review signal you want encoded in the brief as a constraint.

## Starter guidance

### Choosing a surface

If your team has already standardised on one surface (Copilot coding agent for everyone, or Cursor Background Agents, or Claude Code background sessions), use that. If you have a choice, prefer the one where you will actually *see* the deliverable — a PR in a repo you watch, a notification you already receive. The surface that is least likely to get you in trouble is the one you are most likely to notice.

### Writing the ledger row before launch

Treat "write the row" as part of launching. If you can't write the row, you can't launch — the brief is not clear enough yet, or the scope is not well-named, or the expected-back window is unknown. The row is the forcing function.

A one-screen row shape (reproduced from chapter 03):

```
id | started           | agent / surface         | branch              | scope summary            | expected back  | state
A1 | 2026-12-02 10:14  | Copilot coding agent    | copilot/issue-500   | fix flaky login test     | <2h            | running
```

Three columns do the real work: `scope summary` (so you can tell the diffs apart when they arrive), `expected back` (so you know when to start wondering), and `state` (so you can see at a glance what's still owed).

### Review without the run

For each diff that arrives:

- Read the brief and the diff side by side. Ask, per hunk: *does this hunk satisfy the brief, or is it adjacent?*
- Run the test suite in your own checkout (`git fetch && git checkout <branch>` or equivalent), not the harness log. Record the result in the ledger before deciding to merge.
- Check each diff's file list against the contract's forbidden list. If a forbidden file was touched, the diff is either "needs-rework" or "discard" — never merge a forbidden-file violation.

### If an agent goes silent

If an agent's expected-back window elapses without a result, don't assume it's still working — find out. Open the agent's surface, check the state, and either resume, cancel, or re-brief. The ledger entry is unresolved either way; mark it `abandoned` with a reason rather than leaving it dangling.

### Don't interleave with foreground work

For the duration of this exercise, keep your foreground agent sessions closed. Interleaving a foreground run with three background ones is an honest experiment of its own, but it muddles the triage measurement. Save it for after.

## Acceptance criteria

Your submission is accepted when all of the following are true:

- The coordination contract exists, covers every task, and is referenced by every brief.
- The ledger has one row per task, each row was created *before* the corresponding agent launched (visible in the `started` timestamp), and every row has a terminal state (`merged`, `needs-rework`, `discarded`, `abandoned`) by the end of the exercise.
- The triage-order document was saved *before* the first diff arrived and records a specific ordering rule plus the ranked list.
- Each per-agent outcome has a one-line reason. "Merged" with no reason does not meet the bar.
- The writeup names a specific change to the ledger template *and* a specific change to the brief template. Each change must be a concrete line or column, not a generality.

## Stretch goals

Pick at most one.

- **Add a merge-order risk score.** Extend the ledger with a "shared-file risk" column (1–3, written at launch time). After triage, count how well your pre-run risk score predicted which diffs needed rework. The exercise in calibration is the win.
- **Compose with foreground.** Keep one foreground agent in flight at the same time as the batch of background agents. Observe how your attention shifts, which diffs you let slide, and whether the foreground agent benefited or suffered from the context switching.
- **Repeat without a ledger.** On a later day, run the same number of background agents without a ledger. Compare how many agents you forgot. Expect to be honest about the result; the ledger is cheap and the forgetting is real.

## Keep it

Save the contract, the ledger, the briefs, the triage document, the diffs, and the writeup together. In Project 103 you will run a sprint where half the work is background-delivered and half foreground — the ledger template you refine here will be the backbone of that sprint's record. The forgetting pattern, especially, is personal — reread your own writeup before Project 103 starts.
