# 02 — When Briefing Costs More Than Doing

Three task shapes exist where a workable brief takes longer to write than the code takes to type. On those tasks, delegation is a tax, not a leverage move. This chapter names them so you can spot them in under a minute.

## Why this matters

The over-delegation habit has a signature: every task starts with "let me write a brief," regardless of task shape. For most tasks that habit compounds — your briefs get sharper, your context pack grows, the next task is cheaper to delegate than the last. For three task shapes it does the opposite — you pay briefing cost, review cost, and correction cost on a task you could have finished before the first prompt completed.

If you can name these three shapes on sight, you keep the compounding habit on the right tasks and skip the trap on the wrong ones.

## 1. Very small mechanical edits

**The shape.** Rename a local variable. Add a missing import. Flip a boolean default. Reorder two lines. The whole change is three keystrokes an IDE would help you make in one click.

**Why it's a net loss.**

- The brief to describe the edit is longer than the edit.
- The diff is one or two lines; reading it carefully still takes thirty seconds of wall-clock plus the context-switch to another window.
- The agent's run-time, even if fast, adds latency to a task that was going to be instant.
- Every small-mechanical task you delegate trains the habit of "brief first" on a case where the habit doesn't pay — which is how people end up briefing a one-character fix.

**Diagnostic cues.**

- You can describe the fix in the imperative and it fits in one sentence ending in a filename and a line number.
- You already have the file open.
- Your IDE offers the refactor from a keyboard shortcut.
- The change is purely structural — no decision about *what* the code should mean, only about *where* it sits.

**The fix.** Type it. One second of hands-on beats one minute of agent-run, and the agent won't catch a typo in a rename any better than you will.

### The exception: fan-out renames

A single-callsite rename is a mechanical edit. A 300-callsite rename is not — the agent (or a scripted `sed`, or your IDE's rename refactor) is the right tool, because at 300 callsites the dominant cost is not describing the change, it's touching every file consistently. The threshold is roughly "more sites than you can hold in your head at once." Below that, type it. Above it, delegate or script it.

## 2. Tasks where you don't know the right answer

**The shape.** You're debugging an outage and you don't know what's broken yet. You're picking between three library options and haven't decided. You've been asked to design an interface and the first draft is still forming in your head.

**Why it's a net loss.**

- The brief has to describe what "right" looks like. If you don't know yet, your brief is a wish, and the agent will satisfy the wish rather than finding the answer.
- The agent is capable of producing a confident-looking diff for a task with no known answer. That is not the same as producing the right answer.
- Reviewing the diff doesn't help, because you don't have an answer to compare it against. You end up accepting the agent's answer *because it exists*, which is the sunk-cost rework trap (chapter 03).
- You lose the learning opportunity. Debugging and design are how you build the taste you later encode in briefs. Delegating the thing you were supposed to learn is the trade that eats your career over years, not quarters.

**Diagnostic cues.**

- Someone asks you "what should the answer be?" and you say "I don't know yet."
- You can't write a Done section for the brief because you can't describe the acceptance test.
- You're in a debugging session and the stack trace points somewhere you've never looked.
- You're evaluating three options and haven't eliminated any.

**The fix.** Think first. If the thinking is *coding* — spike a solution hands-on, read the stack trace, try one of the three options — do that in whatever loop fits (chat for a reference question, hands-on for a spike, teammate for a domain question). Delegate when you know the answer; use the agent as an executor, not a diviner.

There is a legitimate exception: you can ask the agent to *help you think* in chat mode (not coding-agent mode) by producing options, pros/cons, a comparison. That's a chat task, not a coding-agent task. The distinction is whether you're asking for *text to reason about* or *a diff to accept*. The first is fine; the second is the trap.

## 3. Tasks where verifying takes longer than writing

**The shape.** The code change is twenty lines. The review would require reading two thousand lines of surrounding context, running the system under three load patterns, and checking the interaction with a scheduled job that runs once a week. By the time you've verified the agent's twenty lines, you could have written them twice.

**Why it's a net loss.**

- The review is where your signature goes. If it takes longer than typing, the agent hasn't saved time; it has shifted time from writing to reading.
- Hidden invariants — things that would need to be true for the change to be safe — don't show up in the diff. They live in your head, in docs, in that one Slack thread from last quarter. The agent won't surface them unless the brief listed them, and if you had a brief that listed them you were most of the way to typing the fix.
- "Looks right" and "is right" diverge most on this task shape. The diff is cheap to produce *and* cheap to approve. That combination is a recipe for shipping a bug.

**Diagnostic cues.**

- You can write the change in your head faster than you can describe it.
- The code change is small, but the system touched is large.
- Reviewing requires running the system, not just reading it — manual testing, log inspection, metric comparison.
- Most of what makes the change correct is context not in any file the agent will read.

**The fix.** Type it yourself. Keep the agent in reserve for the *next* task in the same area, after the context pack (mod-004) has grown to carry some of that hidden knowledge. The one-line fix you type today becomes the pattern the agent can mimic tomorrow — but only once you've written down what made it right.

### A sharper test

For any candidate task, estimate two numbers honestly:

1. **Brief + review time** if you delegate.
2. **Hands-on time** if you type it.

If (2) is less than (1), you have a shape-3 task. The honest estimate is what matters — "briefing takes five minutes" is a lie if your real brief takes fifteen. Use your own recent history as the ruler, not the aspirational five-minute brief you *wish* you wrote. Exercise 02 of this module is exactly this calibration drill.

## Spotting the three shapes together

A workable self-check before any delegation:

- **Shape 1 (mechanical):** Can I describe the whole change in one imperative sentence ending in a filename?
- **Shape 2 (unknown):** Can I write a Done section with testable criteria?
- **Shape 3 (unverifiable):** Can I verify the diff in less time than I could write it?

Any "no" is a signal to switch loops. Not necessarily to hands-on — shape 2 might route to chat for exploration, or to a teammate for a domain question. Chapter 04 is the full set of mid-task switches.

## What this doesn't mean

This chapter is not a case against delegation. Three task shapes don't belong to the agent. Most tasks do — especially in a repo where your context pack is mature. The point is to pay attention on the three shapes and stop pretending every task is the same.

If you catch yourself writing a brief and the brief is longer than the diff would be, close the brief and type the diff. That instinct, trained, is the whole chapter.

## Summary

- Three task shapes make briefing a tax, not a leverage move: **very small mechanical edits**, **tasks where you don't know the right answer**, **tasks where verifying takes longer than writing**.
- Each has specific diagnostic cues you can apply in under a minute. Use them before you write the brief, not after you've spent fifteen minutes on it.
- The exception for mechanical edits is scale: a rename across 300 files is not a mechanical edit, it's a fan-out task and belongs to the agent (or a script).
- The honest version of the "brief vs. type" estimate is the one that counts. Exercise 02 of this module is designed to calibrate it on your real history.
