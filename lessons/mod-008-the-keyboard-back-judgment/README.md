# Module 008: The Keyboard-Back Judgment — Choosing the Loop

> **Role:** AI-Assisted Software Engineer · **Level:** L20 · **Estimated effort:** ~10 hours (reading + exercises)

Earlier modules practised the four moves — brief, run, review, correct. This one is about the move before all four: deciding whether to delegate at all, which loop to use, and when to switch. The AI-assisted software engineer is defined less by how much they delegate than by how well they choose when not to.

Mod-001 previewed this with the three-signs test for taking the keyboard back ([mod-001, chapter 04](../mod-001-a-first-task-with-a-coding-agent/04-first-task-failure-modes.md#taking-the-keyboard-back-a-related-judgment)). This module turns that preview into a defensible rubric you can run in seconds, apply to real tasks, and carry back into your brief / context / repo-rules habits so the threshold keeps moving in your favour.

## Learning objectives

By the end of this module you will be able to:

- Articulate a decision rule for each step of a feature — **autocomplete, chat completion, coding agent, or hands-on** — grounded in the cost structure (attention, time, money, risk) and reliability ceiling of each loop.
- Identify the three tasks where briefing cost exceeds doing-it-yourself cost: very small mechanical edits, tasks where you don't know the right answer, and tasks where verifying the agent's output takes longer than writing the code.
- Spot the two anti-patterns this module names explicitly: **delegating the thing you don't understand** (two unknowns at once) and **accepting the diff because reviewing it is tedious** (the sunk-cost rework trap).
- Switch loops mid-task: when to abandon the agent and type, when to stop typing and brief, when to escalate to a teammate instead of the model.
- Build a personal rubric you can defend — rework rate, review time, defect-reopen rate, and the "would I have done it faster myself" honest answer.
- Carry judgment back into the brief / context / repo-rules layer so the delegation threshold moves and more tasks become worth delegating next month than this month.

## Chapters

Read in order. Each takes 10–20 minutes.

1. [**01 — The Four Loops and Their Costs**](01-the-four-loops-and-their-costs.md) — autocomplete, chat, coding agent, hands-on: what each costs you, what each is good for, where each ceilings out.
2. [**02 — When Briefing Costs More Than Doing**](02-when-briefing-costs-more-than-doing.md) — the three task shapes where delegation is a net loss, with diagnostic cues you can apply in under a minute.
3. [**03 — Two Anti-Patterns: Two Unknowns and the Sunk-Cost Rework Trap**](03-two-anti-patterns.md) — delegating what you don't understand, and accepting a shaky diff because reviewing again is tedious.
4. [**04 — Switching Loops Mid-Task**](04-switching-loops-mid-task.md) — abandon-and-type, stop-typing-and-brief, escalate-to-teammate: the three mid-task transitions and the cues that trigger each.
5. [**05 — A Personal Rubric You Can Defend**](05-a-personal-rubric-you-can-defend.md) — rework rate, review time, defect-reopen rate, honest counterfactual time — a lightweight scorecard that survives contact with real work.
6. [**06 — Moving the Delegation Threshold**](06-moving-the-delegation-threshold.md) — carrying the lessons back into the brief, the context pack, the repo rules, and the decomposition habit, so more tasks become worth delegating over time.

## Exercises

Do them in order. Each builds a piece of the rubric you'll carry forward.

- [**Exercise 01 — Loop Decision Rubric**](exercises/exercise-01-exercise-01-loop-decision-rubric.md) — draft and defend a personal rubric mapping task shapes to the four loops. ~2 hours.
- [**Exercise 02 — Cost Your Last Five Tasks**](exercises/exercise-02-exercise-02-cost-your-last-five-tasks.md) — audit five recent delegated tasks honestly against your rubric. ~2 hours.
- [**Exercise 03 — Abandon and Switch**](exercises/exercise-03-exercise-03-abandon-and-switch.md) — deliberately practise the three mid-task switches on live work. ~2 hours.

## Resources

- [`resources.md`](resources.md) — primary sources on agent-task reliability ceilings, long-horizon task performance, and the discipline of knowing when not to delegate.

## Before you move on

- Complete all three exercises and keep the written artefacts. Your rubric is a living document; the point is to have a version you can revise, not a version you can finish.
- Rejoin [`CURRICULUM.md`](../../CURRICULUM.md) — this is the last module in the track before the capstone projects. The rubric you build here is one of the inputs to [project-103](../../projects/project-103-multi-workstream-sprint-with-review-gates/) (sprint-scale concurrency gets expensive fast when the loop decision is wrong).
