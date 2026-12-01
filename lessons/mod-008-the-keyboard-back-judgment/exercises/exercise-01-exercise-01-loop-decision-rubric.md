# Exercise 01: Loop Decision Rubric

**Role:** AI-Assisted Software Engineer · **Time:** 90–120 minutes · **Output:** one rubric document, ten decisions logged, one short write-up

## Goal

Draft a personal rubric that maps task shapes to the four loops (autocomplete, chat, coding agent, hands-on) — and test it immediately against ten real decisions you make during a single working session. The rubric is version 1; the point of this exercise is to prove to yourself that *having* a rubric changes your choices, not to produce the final version.

Before you start, you should have read [chapters 01 through 04](../01-the-four-loops-and-their-costs.md). Chapter 05 introduces the scorecard this exercise references but does not require; chapter 06 is where this rubric lives in the longer term.

## Problem statement

You make dozens of implicit loop decisions per day. Most happen in under a second, without conscious thought. This exercise forces them to be explicit: write the rules down, then run them against the next ten tasks that come up. The gap between "the rule I wrote" and "the choice I actually made" is the data.

## Requirements

Your submission must include all of the following:

- **A rubric document (`rubric-v1.md`)** that names, for each loop, the task shapes you'd pick it for. Not generic principles — specific, repo-grounded rules. See starter guidance below.
- **A decision log** with at least ten rows, each row recording one real task decision you made during a working session: the task, the loop you picked, the loop your rubric would have picked, and whether they matched.
- **A short write-up (300–500 words)** with three sections:
  1. *Where the rubric and my behaviour disagreed* — specific rows from the log, not generalities.
  2. *Which rule in the rubric I'd revise after one day* — exactly one, named.
  3. *Which loop I'm defaulting to when I shouldn't* — pick one; name the pattern that makes it the wrong default.

## Starter guidance

### Rubric shape

Don't make it pretty. Make it defensible. One useful shape:

```
# Rubric v1 — <date>

## Autocomplete
- Pick it when: <specific task shape>
- Don't pick it when: <specific task shape>
- Reliability ceiling I've observed: <concrete limit>

## Chat completion
- Pick it when: ...
- Don't pick it when: ...
- Reliability ceiling: ...

## Coding agent
- Pick it when: ...
- Don't pick it when: ...
- Reliability ceiling: ...

## Hands-on
- Pick it when: ...
- Don't pick it when: ...
- Reliability ceiling: ...

## Switch-triggers
- Abandon the agent when: ...
- Stop typing and brief when: ...
- Escalate to a teammate when: ...
```

Each "pick it when" line should be falsifiable — a rule you could show someone else and have them agree you violated. "Use it for complex tasks" fails that test. "Use the coding agent for tasks that touch 2–6 files with existing test coverage" passes it.

### The four questions from chapter 01

Before each decision in your log, run through chapter 01's four-question check:

1. Can I describe the right answer in a sentence?
2. Is the change smaller than the brief would be?
3. Will I be able to verify the diff in less time than it takes to write?
4. Does the loop I'm defaulting to still fit, now that I've answered 1–3?

Record your answers alongside each log row. The exercise is practising the questions, not just logging the outcomes.

### Decision log format

Pick a plain-text format. A workable row:

```
2026-11-14 10:12 · rename `fetch_user` → `get_user` in auth.py
  rubric says: autocomplete / IDE refactor (shape 1 from ch02)
  I picked: hands-on
  match? yes (hands-on is close enough here)
  four questions: 1=y 2=y 3=y 4=y
  notes: twelve callsites — ran IDE rename, verified diff hands-on
```

Ten rows is a session's worth. If a working day doesn't produce ten decisions, pick a busier day — or lower the bar to count smaller decisions too (autocomplete-vs-type is a legitimate row).

## Acceptance criteria

Your submission is accepted when all of the following are true:

- The rubric has four sections (one per loop) plus switch-triggers. Each section's "pick it when" is specific enough to fail — generic principles don't meet the bar.
- The decision log has at least ten rows, each with a real task (not hypothetical), a loop choice, and a rubric-vs-reality comparison.
- At least one row in the log shows a mismatch between your rubric and your behaviour, and your write-up explains why. If every row matched, you're either lying or writing the rubric after the fact — redo the log from a cold start.
- The write-up names exactly one rubric revision and one default-loop problem. Multiple is fine as a list in the rubric itself, but the write-up disciplines you to pick the most important one.
- You did not aggregate the log into averages or percentages. The point is the row-level specificity.

## Stretch goals

- **Pair with a colleague.** Trade rubrics after you've both drafted v1. Each of you spots rules the other missed because they're invisible from inside your own habits.
- **Run the rubric for a week** and bring the decision log back. The second-week revisions are usually more useful than the first-day ones.
- **Add a cost column** to the log — your rough sense of "net win, net wash, net loss" for each decision. This is the pre-rubric version of chapter 05's counterfactual metric; Exercise 02 formalises it.

## Keep it

Save `rubric-v1.md` and the decision log next to your mod-001 and mod-002 artefacts. In Exercise 02 you'll grade your last five tasks against this rubric; in Exercise 03 you'll practise the three mid-task switches with the rubric in front of you. Chapter 06 will have you revise the rubric quarterly; the version-number is deliberate — this is iteration 1 of many.
