# 01 — The Four Loops and Their Costs

Every edit you make happens inside one of four loops. Learning to name the loop before you start the work is the whole move this module teaches. The chapters after this one are specific cases of it.

## Why this matters

Most first-year AI-assisted engineers have exactly one loop: "ask the agent." Over-delegation is the predictable failure mode. The second-year failure mode is the opposite — losing the delegation habit after one bad task and pretending the agent isn't worth it. Both come from the same root cause: no explicit rule for which loop to use. When the choice is implicit, it defaults to whichever loop you used last time, which has nothing to do with the task in front of you.

If you can name the four loops and the cost structure of each, you can answer "which loop should I be in right now?" in under ten seconds. That answer, picked honestly, is worth more than any brief template.

## The four loops

| Loop | Who drives | What you spend | Where it ceilings out |
|---|---|---|---|
| **Autocomplete** — inline suggestions as you type | You, continuously | Attention per keystroke | Anything beyond the current line or two; multi-step logic |
| **Chat completion** — answer in a sidebar, snippets you paste by hand | You, with the model as reference | Context-switching between windows | Anything requiring the model to see or touch your working tree |
| **Coding agent** — multi-step actions in your repo, returns a diff | You in turns, model drives between turns | Briefing time + review time + API/turn cost | Multi-hour tasks with unknown unknowns; tasks that need judgment the brief can't carry |
| **Hands-on** — you type the code | You, from start to finish | Your own typing and thinking time | Your personal speed and endurance |

The first three mirror the shapes from [mod-001 chapter 01](../mod-001-a-first-task-with-a-coding-agent/01-what-a-coding-agent-is.md). The fourth — hands-on — was deliberately left off that chapter's list because the module's job was to get you to delegate once. This module's job is the inverse: to make "I will type this myself" a first-class option you pick on purpose, not a confession you fall back to after the agent failed.

"Autonomous engineer" is not on this list. It is the aspirational fifth loop, and for this role in 2026 it is not yet a real option on production work. Treating it as one is the fastest way to ship a diff you didn't read.

## What each loop costs

Every delegation choice has four cost dimensions. Call them out explicitly so you can compare loops on the same ruler:

- **Attention** — how continuously you have to be present. Autocomplete demands attention per keystroke; the coding agent demands a concentrated burst (briefing, review) and then releases you.
- **Wall-clock time** — how long from "start" to "merged change." Autocomplete is instantaneous but spread over the whole session. The agent spends minutes on its own, but reclaims review time at the end.
- **Money** — tokens, API spend, seat cost. Autocomplete and chat are typically subscription-flat. Coding agents are per-run and vary dramatically with task shape; a two-minute task can spend two cents or two dollars depending on how much reading it does.
- **Risk** — probability and severity of something going wrong that you won't notice. Autocomplete's risk is a wrong token you Tab through. The agent's risk is a diff you approve without reading. Hands-on's risk is a typo you'll catch in review. Each risk has a different shape; "more risky" is the wrong frame — ask "what kind of risk, and am I set up to catch it?"

Weight these differently depending on the task. A throwaway prototype weights money and risk low; a production hotfix weights risk high; a learning task weights attention high because learning *is* the output.

## Reliability ceilings

Each loop has a point past which it stops being a net win.

- **Autocomplete** ceilings out at roughly the current line and the few around it. Ask it for a whole function and you get a plausible function that doesn't match anything else in the file.
- **Chat completion** ceilings out where the context stops fitting in the chat window — or where the gap between "model's suggestion" and "your actual code" grows big enough that the paste-and-adapt step takes longer than typing.
- **Coding agents** ceiling out on long-horizon reliability: the longer the task, the more likely the plan drifts off the brief. Benchmarks of agent performance on long tasks show the success rate falling as task duration grows — the exact curve depends on the model and the task shape, but the *direction* is consistent. Decomposition (mod-005) is the explicit response to this ceiling. <!-- needs-research: cite METR's long-horizon agent benchmark (or its current successor) with a stable URL and the specific figure for 50%-success horizon on the current frontier model generation. The methodology is the useful reference, not any specific number, which will date. -->
- **Hands-on** ceilings out at your personal speed, your endurance, and whether you know the answer. That ceiling is often lower than people admit, but also much higher than people assume for the specific tasks where you're genuinely expert.

Ceilings aren't walls. You can push an agent past its ceiling and it will still produce a diff — the ceiling is where the diff becomes net-negative, not where the diff becomes impossible. The job is to notice when you're past it and switch (chapter 04).

## A short decision rule

You don't need a flowchart. You need four questions, in order, about the next thing you're about to do:

1. **Can I describe the right answer in a sentence?** If no, you don't know what you'd accept — don't delegate. Hands-on or chat for exploration.
2. **Is the change smaller than the brief would be?** If yes, type it. Briefing a one-line fix is more work than fixing the one line.
3. **Will I be able to verify the diff in less time than it takes to write?** If no, delegating is a fake win. Either simplify the task or write it yourself.
4. **Does the loop I'm defaulting to still fit, now that I've answered 1–3?** If yes, run it. If no, switch loops before you start, not after you've sunk twenty minutes in.

Chapters 02 and 03 unpack the "no" answers to 1–3. Chapter 04 handles the mid-task case where you answered "yes" at the start but the task turned out to be different than you thought.

## What this means for you

For the rest of the module, hold two ideas in parallel:

- **Delegate more, by default.** For most tasks in a mature repo with a good context pack, the agent is the right loop. Over-reliance on hands-on is the fingerprint of someone who hasn't invested in briefing habits yet.
- **Don't delegate the ones that shouldn't be delegated.** This chapter's point. The rest of this module is specifically about those cases.

The AI-assisted software engineer isn't the one who delegates the most. They're the one whose delegation choices are defensible when you ask them to explain each one.

## Summary

- Four loops, not three: autocomplete, chat, coding agent, **hands-on**. Hands-on is a first-class choice, not a fallback.
- Each loop has a cost structure (attention, time, money, risk) and a reliability ceiling. Compare loops on the same ruler per task.
- Ceilings aren't walls — they're the point where the loop stops being a net win. Noticing you're past the ceiling and switching is the whole move chapter 04 teaches.
- Use the four-question decision rule before each task. Thirty seconds up front saves the twenty-minute sunk-cost spiral later.
