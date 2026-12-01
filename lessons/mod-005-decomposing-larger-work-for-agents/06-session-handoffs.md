# 06 — Session Handoffs: Checkpoints the Next Run Can Resume From

Between stages of a plan, the agent that comes back is not the agent that left. Its context window is empty. Its model may be a different version. The person at the keyboard may be you tomorrow, or a teammate next week, or a reviewer running the final deploy. If the state that mattered lived only in the previous session's working context, it is gone now. The fix is to **commit the state to the repo**, in a shape the next run can reload from. This chapter is how.

## Why this matters

A staged plan assumes the handoff is cheap. Make the handoff expensive — require the next session to re-derive context, re-discover decisions, re-grep for the right files — and you've put all the compounding error the plan was designed to prevent back into every stage. The whole point of the plan boundary is that each stage reloads from the repo, not from the previous run's token stream.

There is a second reason that gets underweighted: handoffs are also how you share the plan with other humans. The reviewer two days from now needs the same breadcrumbs the next agent run does. A good handoff artifact is one document that serves both.

## What "state" has to travel

Not everything the previous session knew. Only the things the next stage (or reviewer) cannot re-derive cheaply from the repo. Four categories matter:

- **Decisions.** Points where you (or the agent, with your approval) picked one of several plausible options. "We decided to use argon2id with t=3, m=65536, p=4 because benchmark X" is a decision. "We decided dual-read before dual-write because of ordering" is a decision. The code shows the decision; the reasoning does not.
- **Open questions.** Things that were deferred, not resolved. "What happens to users who haven't logged in since 2022?" is an open question that stage 3 has to answer before stage 4 runs.
- **Invariants.** The specific properties the previous stage promised to establish or preserve. "After stage 2, no new bcrypt hashes are written" is an invariant the next stage is allowed to rely on; if it isn't written down, stage 3 cannot cite it as a precondition.
- **Known gotchas.** Specific pitfalls encountered mid-run that any future run or reviewer should know about. "The `legacy_users` view has a trailing newline in `email`; trim before comparing" is the kind of thing that will surprise the next run if nobody wrote it down.

What does **not** travel: the step-by-step run log, the agent's intermediate hypothesis-and-revise loop, the files it read that turned out to be dead-ends. Those are noise. The handoff is the signal: what should the next run *know*, not what did the previous run *do*.

## Three handoff artifacts, worth writing

Not every plan needs all three. The complexity of the task determines how many.

### 1. The plan file itself (already covered in chapter 04)

The plan is the canonical handoff. Each stage has an invariant, a precondition, a Done artifact. The next stage reads the plan, sees that stage N-1 is marked done with its artifact present, and proceeds. For small staged tasks (three to five stages, each a few hours), the plan file is enough.

### 2. The checkpoint note

A short markdown note, committed in the same PR that completes a stage, saying:

- **What was done.** The invariant established, in one sentence.
- **What was learned.** Any decisions, deferred questions, or gotchas that emerged during the stage. Three to five bullets.
- **What's next.** The precondition for the next stage, confirmed satisfied. Any corrections to the plan.
- **How to re-enter.** The one command, branch, or doc path that drops a fresh reader into the right state.

One page. In a known location — `docs/plans/<slug>/checkpoints/stage-N.md`, or whatever your repo convention is. Committed alongside the stage's code.

A sample checkpoint from the password-hashing migration:

> # Checkpoint: stage 2 (writer-dual-writes)
>
> **Invariant established:** New passwords are stored as argon2id. Successful bcrypt logins trigger an on-the-fly rehash and update the user row.
>
> **Decisions made this stage:**
> - argon2id parameters: t=3, m=65536, p=4. Rationale: recommended by `argon2-cffi`'s 2024-vintage defaults; benchmark on staging with the smallest instance type showed p95 verify time of ~65ms, within the 150ms login-path budget.
> - Rehash-on-login is a synchronous write inside the login transaction, not a background job. A background job would add infrastructure; the synchronous write adds ~40ms to logins of unmigrated users, which is acceptable.
>
> **Open questions deferred:**
> - Users who have not logged in since the stage-2 deploy will never rehash. Stage 3's observation window should bound this population; if it is large at the end of the window, we need a separate backfill plan (not in the current plan file).
>
> **Gotchas:**
> - The old bcrypt hashes in `legacy_users` have a leading `b'...'` byte-string prefix from a Python 2 era. The verifier handles it; new hashes are plain strings. Don't "clean up" the legacy prefix without reading the verifier first.
>
> **Precondition for stage 3:** Stage 2 is merged to main, deployed to production, and has been live for at least 14 days with telemetry capturing bcrypt and argon2 verification counts.
>
> **How to re-enter:** PR #412 is the stage 2 PR. Dashboard `auth-hash-rollout` (grafana URL) shows the rehash ratio. Stage 3's observation note template is at `docs/migrations/auth-hashing/stage-3-template.md`.

The reviewer reads it. The next stage's agent reads it, usually by having its brief reference it ("cite the stage-2 checkpoint note before proposing changes"). You reading it in six weeks reads it too.

### 3. The session summary (for in-flight stages)

Shorter than a checkpoint, and intra-stage. When a single stage runs long enough to cross session boundaries — you had to pause for the day, or the agent's context filled — the session summary is a scratchpad of "where I was, what I was about to try, what I was blocked on." Not committed necessarily; often lives in a `WIP-summary.md` file at the top of the branch, or at the top of a draft PR.

Session summaries are sloppier than checkpoints, because they are for one person (future-you, tomorrow). They still need to say three things:

- **The last thing I did that I'm confident is correct.** Usually "all tests in `tests/auth/test_verify.py` pass as of commit X."
- **The next thing I was going to do.** Usually "wire the new verifier into the login path; blocked on deciding whether to log the rehash event."
- **What I need before I continue.** A decision, a doc, a teammate reply.

A session summary converts to a checkpoint note when the stage finishes. It is throwaway; the checkpoint is not.

## What makes a handoff artifact trustworthy

Written artifacts rot. A checkpoint from six weeks ago may reference files that have moved, dashboards that no longer exist, or decisions that have been superseded by a later change. Three habits keep them trustworthy:

- **Cite by commit, not by filename.** "PR #412" or "commit `abc1234`" is durable. "See `auth/hash.py`" is a reference that may not survive the next refactor. The code reorganises; the git history doesn't.
- **Cite the artifact, not the chat.** The agent session that produced the stage's diff is ephemeral, often lossy, and usually stored in a tool with its own retention policy. The commit, the PR, and the checkpoint note are the audit trail. If you find yourself writing "see the Claude session from Tuesday," stop and inline the relevant fact.
- **Decay-date your decisions.** For decisions that are time-bound — a dependency version pin, a parameter chosen for the current hardware, a convention from the current major version — write a decay date into the note: "re-evaluate argon2id parameters at 2027-06 or on hardware class change." Six weeks later you'll know whether to trust it; six months later, so will whoever reads the plan folder for the first time.

## Preparing for a *different* reader

Three readers may show up for the handoff, and each wants a slightly different thing from it.

- **Future-you.** Wants the fastest re-entry — the one command, the one doc, the one PR. Checkpoint's "how to re-enter" line is for this reader.
- **A teammate.** Wants the decisions and open questions. The gap between "code did X" and "we chose X because Y" is the whole value of the note to this reader.
- **A fresh agent run.** Wants the invariants and the gotchas. A good brief at stage N includes "read `checkpoints/stage-N-1.md` first and cite it when proposing changes"; that bakes the handoff into the next run's context.

Write once for all three readers. If any one of the three sections above is missing, the note is incomplete for that reader.

## The anti-patterns

- **The "I'll remember" handoff.** No note, just mental intent to resume where you left off. The one state you'll forget is the one that mattered.
- **The "chat log is the handoff" handoff.** The previous session's transcript, dumped into the next session. Useful as background; terrible as a load-bearing document. Agents and humans both scan transcripts for signal and miss it.
- **The "everything that happened" handoff.** A log of every file touched, every hypothesis considered, every revision. Future readers skim it, then skip it. The categories from "What state has to travel" are the filter; apply them ruthlessly.
- **The stale-but-committed note.** A six-month-old checkpoint still at the top of a folder, describing a system that no longer exists. Either refresh it or delete it. The mod-004 "stale rule is worse than missing rule" discipline applies here too — stale handoffs mislead next-you as effectively as stale CLAUDE.md rules mislead next agent.

## A workable rhythm

For a module-sized plan (three to seven stages), the rhythm looks like this:

- **Before stage 1:** commit the plan file.
- **During a stage:** if a session boundary interrupts you, write a quick WIP session summary at the top of the branch. Discard when the stage finishes.
- **At stage completion:** write and commit the checkpoint note in the same PR that delivers the stage's code. Have the stage reviewer check the note's "decisions" and "open questions" sections, not just the diff.
- **Before the next stage's agent run:** include the previous stage's checkpoint in the brief's Context package. One line: "Read `docs/plans/.../checkpoints/stage-N-1.md` before touching code."
- **At plan completion:** write a final summary note at `docs/plans/<slug>/summary.md` — the task-wide invariant achieved, the list of merged stages, any carry-forward work, and the final rollback shape. This is the artifact Project 101 and Project 103 both expect as a deliverable.

The rhythm scales down (one checkpoint for a two-stage plan) and up (one checkpoint per stage plus an executive summary for a twelve-stage plan). It does not change shape.

## What this chapter inherits from the rest of the module

The handoff artifact is where every prior chapter's discipline lands in durable form:

- **The signals from chapter 01** that the task was too big are usually surfaced by the first checkpoint's "open questions."
- **The horizon from chapter 02** is measured, over time, by looking at how many stages you've actually shipped and how large each one was. Checkpoints are the raw data.
- **The review-friendly cut from chapter 03** is validated by whether reviewers can sign off on each checkpoint-plus-diff without reading the whole plan. If they can't, the cut was wrong.
- **The plan from chapter 04** is the parent document; checkpoints are the children.
- **The re-plan moves from chapter 05** land in the plan's commit history and in the checkpoints' "decisions" sections.

A task done well by this module leaves behind: a plan file, one checkpoint per stage, a final summary, and the diffs themselves. Six months later, a new person can read those artifacts in order and reconstruct both what was built and why it was built that way. That reconstruction *is* the durable value of staged delegation. The diffs are shippable in a single run too, with enough luck; the audit trail is not.

## Summary

- Between stages, the agent's working context resets. State that matters must live in the repo, not in the previous session's tokens.
- Travel: decisions, open questions, invariants, known gotchas. Do not travel: the step-by-step run log, dead-end reads, the chat transcript.
- Three artifacts: the **plan file** (chapter 04), the **checkpoint note** (per stage, committed with the stage), and the **session summary** (intra-stage, throwaway).
- Cite by commit and artifact, not by chat or by current filename. Decay-date your decisions.
- Four readers (future-you, teammates, fresh agent runs, auditors) should each get what they need from the same note. Checkpoints without "decisions" or "open questions" are incomplete.
- A task done well by this module leaves a plan, per-stage checkpoints, a final summary, and diffs — in that order of durable value.
