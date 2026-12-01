# 03 — Two Anti-Patterns: Two Unknowns and the Sunk-Cost Rework Trap

Two failure modes eat more delegation value than any other at this level. They're not failures of the model; they're failures of judgment that look reasonable in the moment. Named, they become easy to catch. Unnamed, they repeat until the quarter ends and the retro struggles to explain what went wrong.

## Why this matters

The three failure modes in [mod-001 chapter 04](../mod-001-a-first-task-with-a-coding-agent/04-first-task-failure-modes.md) — not reading the diff, letting the agent fix the test, lost scope creep — are failures of **execution** inside a well-chosen delegation. The two anti-patterns in this chapter are failures of **choice**: you delegated a task you shouldn't have, or you accepted an outcome you shouldn't have. Execution failures show up in a single diff; choice failures show up as a pattern across a quarter.

The 2026-12 industry sample of AI-assisted software engineering postings flags both patterns by name. This chapter unpacks them.

## Anti-pattern 1: Delegating the thing you don't understand

**The pattern.** You hit a bug you can't reproduce, or an API you've never used, or a subsystem you inherited last week and haven't read. You write a brief anyway, because writing the brief is doing *something* and doing something feels better than sitting with the unknown. The agent produces a diff. You don't have the context to evaluate it — so you run the tests, they pass, and you merge.

**Why it's seductive.**

- Writing a brief *feels* like making progress. Reading unfamiliar code feels like being lost.
- The agent's confidence is cheaper to buy than your own. A plausible diff looks like understanding; sitting with "I don't know" looks like not working.
- The green test is a false ceiling. Tests only check the invariants that were written down; the ones in your head, un-codified, don't fire.

**Why it hurts.**

- You added two unknowns at once: *does this change solve the problem* and *does this problem need the shape of solution the agent picked*. Either one alone is manageable; both together are a gamble.
- You didn't learn the thing you now owe the team knowledge about. The next engineer to touch this area finds a change nobody can explain. "The agent wrote it" is not a defense.
- When the fix is later shown to be wrong, you cannot distinguish "the agent was confused" from "I never understood the problem." Both are true; only one is your responsibility, and the one that is yours is the one you didn't address.

**Diagnostic cues.**

- You can't answer "what was the root cause?" in one sentence.
- You asked the agent to *figure out* what's broken, not to implement a known fix.
- The brief uses hedged language: "investigate," "handle correctly," "look into whether."
- You accepted the diff before you could explain, from memory, why the old code was wrong.

**The fix.** Separate the two unknowns.

1. **Resolve the knowledge gap first.** Read the code. Reproduce the bug. Talk to the person who wrote the system. Use chat as a reference, not a coding agent — ask "explain this code," not "fix this code."
2. **Write the one-sentence root cause.** If you can't, you don't have an answer yet; keep investigating.
3. **Only then delegate the implementation.** With one unknown instead of two, the agent is doing what it's good at: executing a plan you already own.

If step 1 reveals that this isn't your area and someone else owns the knowledge, step 4 is **escalate to a teammate**, not to the agent. The failure mode is not "I should have tried harder with the agent"; it is "I should have asked a person." That's a legitimate loop choice (chapter 04), not a cop-out.

### A worked example

- **Anti-pattern version.** Bug report: "sometimes the invoice total is wrong." Brief: "Investigate the invoice calculation in `billing/invoices.py` and fix any bugs you find." Agent returns a diff that adds rounding. Tests pass. You merge. Next week the same bug reports keep arriving, because the issue was a race condition in the aggregation job, not a rounding error.
- **Separated version.** You spend thirty minutes reproducing the bug with a specific invoice. The error is off by $0.03 on invoices with promotional discounts. You find that the discount is applied twice when a scheduled recalculation runs during invoice generation. Now the brief is: "In `billing/invoices.py`, make the discount application idempotent; the scheduled recalculation in `jobs/recalc.py` currently causes double-application on in-flight invoices." The agent writes exactly that fix. You review it against the root cause you already named. The bug is actually gone.

The first version has two unknowns. The second has one.

## Anti-pattern 2: Accepting the diff because reviewing it is tedious

**The pattern.** You briefed a task. The agent came back with a diff that is 80% right and 20% off. You've already spent a round correcting it. You're tired. The remaining 20% would be another ten minutes of your attention — *or* you can tell yourself "it's fine, I'll fix it later" and merge.

You merge. You do not fix it later.

**Why it's seductive.**

- You feel the cost of the time already spent (the review, the one correction). You do not feel the cost of the bug that hasn't been found yet.
- A diff that is "mostly right" looks like a near-win, which is harder to abandon than a diff that was obviously wrong from the first line.
- The agent's framing favours completion. The proposed diff arrives with a summary; the summary doesn't say "this is 80% right"; it says "done."
- Your calendar favours merge-and-move-on. The next task is pressing. Rejecting the diff means explaining the delay.

**Why it hurts.**

- The 20% you accepted is a bug you'll eventually pay for — in production, in a code review someone else does, in the next task you delegate on top of this one and that inherits the broken assumption.
- The habit generalises. Once you've approved one shaky diff because reviewing again was tedious, you've lowered the bar for the next one. The bar drops slowly, and nobody notices until the fifth bad diff is in production.
- Your rubric decays. Chapter 05 will have you track "defect-reopen rate" explicitly. Sunk-cost acceptance is the main driver of that number.

**Diagnostic cues.**

- You're about to merge and you catch yourself thinking "it's fine" without being able to name what's fine about it.
- You have one specific line you'd be willing to defend in a code review and the rest you'd rather not discuss.
- You rejected an earlier round of the diff and the current one is better — but not better *enough*, and you know it.
- You're deciding under time pressure, not capability.

**The fix.** Three moves, in order:

1. **Name the remaining gap in one sentence.** If you can't name it, you haven't read the diff carefully enough to know whether it's OK. Go back and read.
2. **Decide the loop for closing the gap, not the loop for feeling done.** If the gap is small and known, take the keyboard and finish it hands-on (chapter 04). If it's larger, revert and re-brief with the gap called out as a Constraint. If the task was shape-3 all along (chapter 02, verifying takes longer than writing), abandon the agent run and type the whole thing.
3. **Only merge when the diff you'd defend in a code review is the diff you're merging.** The test is: if someone else had written this, would you ask them to change the 20% before you approved? If yes, that's what you owe this diff too.

### The compounding version

Each time you accept a shaky diff on this one task, you do two things: you ship a bug and you lower your own threshold. The second is worse. One shaky diff is a bug; a lower threshold is a pattern that produces a bug every week.

The honest counter-move is to treat the 20% gap as if the agent hadn't been involved at all. If someone handed you a diff from an unknown source that was 80% right, you would not merge it. The source of the diff should not change the bar.

## How these two anti-patterns fit with the four loops

- **Anti-pattern 1** is a *loop-selection* failure — you picked the coding-agent loop for a task that belonged in chat (explore), hands-on (learn), or human-escalation (ask).
- **Anti-pattern 2** is a *loop-exit* failure — you stayed in the coding-agent loop past the point where it was paying off. Chapter 04's three mid-task switches are the specific answer to this one.

Both show up in the honest post-mortem (chapter 05). If you track rework rate and defect-reopen rate, anti-pattern 1 shows up as high rework (several agent runs per task that successfully land anything), and anti-pattern 2 shows up as high defect-reopen (the "fixed" task re-opens within two weeks).

## Summary

- Two anti-patterns eat more delegation value than any other at this level: **delegating what you don't understand** (two unknowns at once) and **accepting a shaky diff because reviewing it is tedious** (sunk-cost rework).
- Both are failures of *choice*, not of execution. They don't show up in a single diff; they show up in a quarter's worth of diffs.
- Anti-pattern 1's fix is to separate the knowledge problem from the implementation problem — chat / hands-on / escalate first, delegate the implementation only when you own the root cause.
- Anti-pattern 2's fix is to reset the acceptance bar to what you'd require from an unknown-source diff. The source doesn't lower the bar.
- The rubric in chapter 05 makes both patterns visible over time. Chapter 04 handles the mid-task switch that prevents anti-pattern 2 from completing.
