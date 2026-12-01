# Exercise 01: Partition by Subsystem

**Role:** AI-Assisted Software Engineer · **Time:** ~2 hours · **Output:** a coordination contract, two diffs, a sprint log

## Goal

Run two agents in parallel on two genuinely-independent subsystems of the *same* repository. Produce a written coordination contract before you start, use it to steer both briefs, and measure the elapsed-time and review-burden honestly against a serial baseline you estimate up front.

This exercise practises chapters 01 (when parallel wins), 02 (the coordination contract), and 05 (measuring honestly). You will almost certainly brush against at least one failure mode from chapter 04; that is the point.

## Prerequisites

- You have completed Exercise 01 from mod-001 (one task end-to-end) so the brief / run / review / correct loop is a habit, not a lookup.
- You have read [chapter 01](../01-when-parallel-beats-sequential.md), [chapter 02](../02-the-coordination-contract.md), [chapter 04](../04-three-concurrency-failure-modes.md), and [chapter 05](../05-measuring-throughput-honestly.md).
- You have a working checkout of a repository you can run tests in, with two or more genuinely-independent subsystems. Plausible shapes:
  - A monorepo with two services under `services/<name>/`.
  - A web app with a backend module and a frontend module that share no production files.
  - A CLI with two unrelated commands under `cli/commands/<name>/`.
  - An open-source project of your choice where two directories don't share files.
- You have a coding agent that supports running two instances concurrently — Claude Code in two terminals, Cursor in two IDE windows, two Copilot coding-agent tasks, or equivalent.

If you cannot find two genuinely-independent subsystems, stop here — this exercise is not the right one for the repo yet. Either pick a different repo or do Exercise 02 first.

## Problem statement

Pick two small, real tasks — **one per subsystem** — that you could reasonably do in series in about an hour each. Workable shapes:

- Add input validation to one endpoint in subsystem A; fix a flaky test in subsystem B.
- Add a `--verbose` flag to one CLI command; refactor a helper in an unrelated command.
- Fix a bug in subsystem A's logging; add a missing test case to subsystem B.

The tasks must satisfy chapter 01's "independent subsystems" case: the two file sets do not intersect, no shared config file needs to be edited by both, no shared schema or dependency pin needs to change.

Deliberately do *not* pick tasks that cross service boundaries, require the same migration, or need the same new dependency — those are serial, not parallel, and will skew your measurement in a way the exercise is not set up to interpret.

## Requirements

Your submission is a bundle of six artifacts:

1. **The coordination contract.** A 5–15 line file (`CONTRACT.md` or similar) that names, for each agent: branch, worktree or clone path, files-in-scope, files-forbidden, expected scope summary. Also names the merge order, the review-queue order, and the integration test command to run after the second merge. Follow the template in [chapter 02](../02-the-coordination-contract.md#writing-the-contract-down).
2. **A serial baseline estimate.** One sentence: "If I did these two tasks in series, I estimate ~N hours total end-to-end." Written *before* you start, not after.
3. **The two briefs**, each following the four-part shape from mod-001 chapter 03. Each brief must include the files-forbidden list verbatim from the contract.
4. **The two diffs**, as committed on their respective branches, plus the `main` branch state after both are merged.
5. **A sprint log** (see template in [chapter 05](../05-measuring-throughput-honestly.md#a-simple-sprint-log)) with wall-clock elapsed time, briefing time, agent runtime, review time, rework count, and cost (if your harness exposes it). End the log with the three-sentence self-audit for the three chapter-04 failure modes.
6. **A short write-up (200–400 words)** that answers three questions:
   - *Did parallel beat serial?* Compare the sprint log's elapsed time to your baseline estimate.
   - *Where did the gain or the loss come from?* Point to specific minutes (review, merge, rework) and attribute them.
   - *What's the one line you'd add to the contract next time?* Something specific — a forbidden path, a merge-order change, a review-queue rule — not "be more careful."

## Starter guidance

### Setting up two agents on one checkout

Use git worktrees unless your agent requires separate clones. Example commands (adjust paths and branch names for your repo):

```bash
git fetch origin
git worktree add ../myrepo-subA -b feat/subA origin/main
git worktree add ../myrepo-subB -b feat/subB origin/main
```

Launch one agent in each worktree. The two trees see the same `.git` metadata; neither can clobber the other's checkout.

### Picking tasks that won't blow the measurement

Before writing briefs, do a five-minute hand-reconnaissance for each task: grep for the touchpoints, note the files, and confirm the two file sets don't intersect. If either task would need to touch `package.json`, `settings.py`, a schema file, or a shared barrel file, redraw the scope or pick a different task.

### Timing yourself

Use a simple timer (a stopwatch, a text file with timestamps, your IDE's time tracker). Mark:

- `t0` — started writing the contract.
- `t1` — launched both agents.
- `t2` — both agents reported done.
- `t3` — first review started.
- `t4` — second review complete.
- `t5` — both branches merged to `main`, integration test green.

The headline number is `t5 - t0`. The sprint-log components are the differences between the intermediate marks.

### Don't fix the measurement by hand

If one agent's diff is bad enough to need two or three follow-up briefs, count that in the rework. Do *not* take the keyboard back and quietly type out the fix without recording it; the whole point is to see honestly whether the parallel sprint actually beat the serial baseline.

## Acceptance criteria

Your submission is accepted when all of the following are true:

- The coordination contract exists as a saved file and names all four parts (branches, scopes, merge order, review order).
- The two briefs match the contract (specifically: the forbidden-file list in each brief is identical to the contract's shared-forbidden list).
- Both branches merged to `main` without a textual conflict *and* the post-merge integration test is green. (If this is not true, the exercise is not complete — fix the merge, document how, and record it in the sprint log under rework.)
- The sprint log is filled in with specific minute-level numbers, not rounded guesses, and includes the three-sentence chapter-04 self-audit.
- The write-up names a concrete, falsifiable line to add to the contract next time. "Be more careful about shared files" does not meet the bar; "Add `services/shared/config.py` to the forbidden list by default" does.

## Stretch goals

Pick at most one — the exercise is already meaty.

- **Three agents instead of two.** Add a third small task on a third subsystem and re-run. Observe whether the review queue backs up; most learners find that three is where single-reviewer throughput starts to crack. Keep the sprint log; compare to the two-agent run.
- **One agent foreground, one background.** Run agent A in your terminal and agent B via a background / async surface (chapter 03). Start a ledger (chapter 03) for the two. Note what you learned about losing or not-losing track.
- **Rerun the same two tasks serially the following day.** Compare the actual-serial time to the serial-baseline estimate you wrote before running. Learn how far off your estimate was — that is itself the most useful calibration.

## Keep it

Save the contract, both briefs, both diffs, the sprint log, and the write-up together. You will reread them in Exercise 03 (where background agents extend the same shape) and again in Project 103 (where the concurrency discipline composes with the full brief / review / repo-context cycle). The first coordination contract you write is almost always the one you learn the most from reviewing later — the clauses you forgot to write are the lessons.
