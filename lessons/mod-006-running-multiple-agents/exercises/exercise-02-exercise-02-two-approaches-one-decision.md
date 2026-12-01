# Exercise 02: Two Approaches, One Decision

**Role:** AI-Assisted Software Engineer · **Time:** ~3 hours · **Output:** two briefs, two diffs, one decision document, one kept-and-one-discarded branch

## Goal

Run two agents on the *same* goal with two *deliberately different* implementation approaches. Compare the outputs side by side, make a decision, keep one, and discard the other — on purpose.

This exercise practises the "prototyping multiple approaches" case from [chapter 01](../01-when-parallel-beats-sequential.md#3-prototyping-multiple-approaches). The scarce resource it teaches you to budget is **decision discipline**: writing the criteria before you see the outputs, so the choice is not rationalised after the fact. It is also the first time in this track you will spend tokens on work you intentionally throw away. That is the correct outcome; practise being okay with it.

## Prerequisites

- You have completed Exercise 01 of this module (parallel runs on independent subsystems).
- You have read [chapter 01](../01-when-parallel-beats-sequential.md) (the four parallel cases) and [chapter 02](../02-the-coordination-contract.md) (contracts), and know that a prototyping run still needs a contract — just a simpler one.
- You have identified a real task in a real repo where a design decision is genuinely open: at least two defensible implementations exist, you don't yet know which one fits, and the choice is not obviously constrained by existing patterns.

If every task you can think of has an obvious best approach, this exercise is not the right one today. Pick a task where you actually don't know.

## Problem statement

Pick one task where the design is open. Workable shapes:

- Store a user-settable preference. Approach A: add a column to `users`. Approach B: a separate `user_prefs` table.
- Retry transient API failures. Approach A: wrap the call site in a decorator. Approach B: add a middleware layer that retries all calls.
- Add a "recent items" feature. Approach A: compute from the audit log on request. Approach B: maintain a dedicated table.
- Rate-limit an endpoint. Approach A: in-process memory. Approach B: Redis-backed counter.

The task must satisfy three things:

- You could reasonably implement either approach by hand in an hour or two.
- You would not clearly prefer one of them without looking at the diff.
- Either approach, if accepted, passes the task's acceptance criteria.

Write **two briefs**, one per approach, same `Goal` line and same `Done` line, intentionally different in `Context` and `Constraints` to steer each agent to its approach. Do *not* let the agent decide which approach to take — the point is to constrain the design and compare the outputs.

## Requirements

Your submission is a bundle of six artifacts:

1. **A decision document, written before running either brief.** Must include: the shared goal, the two candidate approaches, and a weighted decision rubric — the criteria you will use to pick. Minimum three criteria, each with a one-sentence why and a way to check it. Example criteria: "passes the acceptance test," "touches ≤ N files," "fits the existing pattern in `app/foo/`," "adds no new dependency," "simplest diff to revert." The rubric must be weighted or ordered so there is no ambiguity which criterion wins a tie.
2. **A brief coordination contract** (chapter 02). Two branches, two agents, two scopes. Even though both touch the same feature surface, the branches diverge immediately and should not share any file. Name a forbidden list (the tests you are *not* planning to change, migrations if relevant, etc.).
3. **The two briefs**, each following mod-001 chapter 03's four-part shape. Same `Goal`, same `Done`, intentionally different `Context` and `Constraints` encoding the approach.
4. **The two diffs**, each on its own branch, with all tests from the brief's `Done` section passing.
5. **A decision writeup** (300–500 words):
   - Score each diff against each rubric criterion with a one-line reason.
   - Name the winning approach and why.
   - Name any criterion you added or re-weighted *after* seeing the diffs. Did you? Note it honestly.
   - Note what you learned about the problem from running both.
6. **A "discarded" artifact.** Keep the losing diff on its branch in the repo, un-merged, with a `DISCARDED.md` note at the branch tip summarising why. Do not delete the branch. The record that the comparison happened is part of the learning.

## Starter guidance

### Framing the two briefs so they're actually different

Change the `Context` and the `Constraints`, not the `Goal`. The two briefs should be able to read, side by side, like one brief with the "approach" slot plugged in with different values:

```
Goal (identical in both briefs):
  Let authenticated users save and reload a "default dashboard view" per
  account so that returning to /dashboard restores their last layout.

Context (brief A — column approach):
  Add fields to the users table. Prior art: the existing user settings are
  stored as scalar columns in app/models/user.py, mirror that pattern.

Context (brief B — separate table approach):
  Add a dashboard_views table keyed by user_id. Prior art: how session_notes
  is stored in app/models/session_note.py.
```

The rest of each brief — `Constraints` and `Done` — adjusts naturally from the `Context`.

### Writing the rubric *before* the diff arrives

The rubric is the whole exercise. If you write it after seeing the diffs, you will choose the diff first and the rubric second, and learn nothing about decision-making. Write it when the briefs are written and not a minute later.

Resist the urge to add an "elegance" or "feels right" criterion. Only include criteria you can verify from the diff and the tests.

### What to do if the agents converge

If both diffs end up looking the same — same file structure, same approach — your briefs did not actually diverge. Rewrite the `Context` lines to be more directive and run again. The compare-side-by-side payoff requires actual divergence.

### What to do if one diff is clearly broken

If one diff is broken (tests fail, obvious bug), do *not* fix it and then compare. Record the breakage as its own scoring outcome and judge against the rubric. A broken diff is the cheapest kind of signal the approach was wrong; losing on "passes the acceptance test" counts.

## Acceptance criteria

Your submission is accepted when all of the following are true:

- The decision document was saved with a timestamp *before* either brief ran. (If your version control or filesystem metadata can't prove this, state it in writing and keep yourself honest.)
- The two briefs have the identical `Goal` and `Done`, and intentionally different `Context`/`Constraints` encoding the approach.
- Both diffs exist on separate branches. The winning diff is merged to `main`; the losing diff is retained with a `DISCARDED.md` note at the tip.
- The decision writeup scores each approach against each rubric criterion with a one-line reason per cell, and declares a winner.
- The writeup names whether you added or re-weighted any criterion after seeing the diffs. If the answer is "yes, I added one," that is fine — it has to be *named*.

## Stretch goals

Pick at most one.

- **Three approaches, not two.** Add a third brief ("hybrid of A and B," or "no new persistence at all — stateless compute from existing data"). Three-way comparisons stress the rubric harder; most rubric weaknesses only surface when there's a tiebreaker.
- **Independent review.** Hand the two diffs to a colleague and ask them to score them against your rubric *before* seeing your writeup. Compare answers. Disagreements point at rubric ambiguity worth fixing for next time.
- **Compose with a background agent.** Launch one of the two approaches as a background / async run (chapter 03). Start a ledger. Observe whether the asymmetry of surfaces (foreground + background) biases your decision toward the foreground diff, which is the one you saw being born.

## Keep it

Save the decision document, both briefs, both diffs, the decision writeup, and the `DISCARDED.md` notes together. In Project 103 (the multi-workstream sprint) you will use this exact shape — plan multiple approaches, pick one, keep the record of why — on a feature that is bigger than one task. The rubric you write here is the first draft of the rubric you will carry forward.
