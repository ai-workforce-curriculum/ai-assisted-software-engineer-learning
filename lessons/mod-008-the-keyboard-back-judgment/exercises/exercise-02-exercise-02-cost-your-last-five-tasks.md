# Exercise 02: Cost Your Last Five Tasks

**Role:** AI-Assisted Software Engineer · **Time:** 90–120 minutes · **Output:** a rubric scorecard with five rows, one honest-counterfactual column, one short write-up

## Goal

Grade your last five delegated tasks against the four-metric rubric from [chapter 05](../05-a-personal-rubric-you-can-defend.md). The exercise is not the scoring — it's the practice of being honest with yourself about the counterfactual. Most engineers at this level over-credit the agent on close calls and under-count their own review time by half. This drill is the correction.

Before you start, you should have read [chapters 02](../02-when-briefing-costs-more-than-doing.md), [03](../03-two-anti-patterns.md), and [05](../05-a-personal-rubric-you-can-defend.md). Exercise 01 produced the rubric document this exercise grades against; have it open.

## Problem statement

Pick the **last five tasks** you handed to a coding agent that produced a diff — whether you merged it, reverted it, or finished it by hand. Not the best five, not the five you remember most clearly. The last five, in order. If you don't have five, pick the three most recent and note the gap.

For each, fill in the four-metric row from chapter 05: rework rate, review time, defect-reopen (if enough time has passed), and the honest counterfactual. Then write up what the five rows together say about your delegation habits.

The five-task size is deliberate. Any smaller, and you're looking at one noisy data point; any larger, and the honesty erodes under the weight of the exercise. Five is enough to show a pattern, small enough to score carefully.

## Requirements

Your submission must include all of the following:

- **The five tasks**, named concretely enough that you could find each in your git history or your agent-session logs. One-sentence task description per row.
- **A rubric scorecard** (five rows), with the four columns from [chapter 05](../05-a-personal-rubric-you-can-defend.md):
  - `rework` — `one-pass` / `one-correction` / `multi-correction` / `switched` / `reverted`
  - `review_min` — honest focused-review minutes, integer
  - `reopened` — `yes` / `no` / `too-early` (if under two weeks since merge)
  - `counterfactual` — `much faster` / `slightly faster` / `about the same` / `slightly slower` / `much slower` (hands-on vs. agent)
- **A short write-up (400–600 words)** with four sections:
  1. *The honest number that surprised me* — one specific row and column; name why.
  2. *Where the counterfactual was hardest to score honestly* — which task had the strongest motivated-reasoning pull, and which direction (pro-agent or anti-agent).
  3. *Patterns across the five* — not averages; actual patterns ("three of the five had review time longer than estimated hands-on time," or "the two reopened tasks both scored `slightly slower` on the counterfactual").
  4. *What this adds to the rubric from Exercise 01* — one specific rubric rule you'd revise based on these five rows.

## Starter guidance

### How to pick the five

Cheat-proof the selection:

- Scroll back through your agent tool's session log, or your git log filtered to commits that referenced the agent.
- Take the last five in chronological order. Do not skip one because "it wasn't a good example."
- If one of the five is in-flight and you haven't merged yet, score it as if you were closing it today; mark the row.

### Scoring rework

Match the scale from chapter 05 exactly:

- `one-pass` — brief, review, merge. One agent run only.
- `one-correction` — one follow-up brief after the initial run; merged.
- `multi-correction` — two or more follow-ups; still merged.
- `switched` — abandoned the agent and finished the task hands-on.
- `reverted` — threw the diff away; the task either stayed undone or was eventually done differently.

If a task fits two labels ambiguously, pick the one closer to the harder label. A task where you did "one correction but it was really more of a rewrite" scores as `multi-correction`, not `one-correction`.

### Scoring review time honestly

Reconstruct it. If you don't remember:

- Look at timestamps between "agent returned diff" and "you issued the next action" in your session log.
- Subtract genuine interrupts (lunch, meeting) — do not subtract "I was also doing something else at my desk."
- If you have no timestamps, estimate. Then multiply your first estimate by 1.3. Research on self-reported task time is consistent: engineers underestimate review effort. The multiplier is a cheap correction. <!-- needs-research: cite one primary source on self-reported developer effort estimation bias (SPACE framework paper, or similar). Keep the multiplier qualitative — the specific factor varies by study. -->

### Scoring the counterfactual

The failure mode here is scoring based on the version of yourself who knew what you now know. Correct for it:

- Imagine the you who *started* the task — same context, same tools, same fatigue level — and ask how long you'd have taken hands-on.
- Count the thinking, not just the typing. If the agent spent ten minutes in a planning phase that you'd have replaced with two minutes of thought, count two minutes.
- If the agent produced *more* than you'd have produced hands-on (extra tests, an edge case you'd have missed), the counterfactual is still "faster or slower for the same scope" — if you'd have skipped those extras hands-on, the agent's scope is bigger and the comparison isn't apples-to-apples. Note this in your write-up rather than letting it distort the score.

A workable reality check: if your counterfactual column is `slightly slower` or `much slower` on all five rows, you may be inflating. If it's `slightly faster` or `much faster` on all five, you may be deflating. Mixed scores are healthier than a sweep in either direction.

### Scoring the defect-reopen column

- `yes` if the task produced a bug report, a hotfix, a reverted commit, or a rework in the same area within two weeks of merging.
- `no` if two weeks have passed and nothing has surfaced.
- `too-early` if less than two weeks have passed. You'll fill this in later.

Leave the row and come back to it. The point of the metric is the two-week window, not the submission deadline of this exercise.

## Acceptance criteria

Your submission is accepted when all of the following are true:

- Five rows (or three, with a noted gap). Each row is a real task you could locate in git or your agent-session log.
- Every column is filled in or explicitly marked `too-early` (for `reopened` only). No "I don't remember" placeholders.
- The write-up names **one specific row and column that surprised you**. "It was all surprising" or "I learned a lot" does not meet the bar.
- The write-up names **one specific rubric rule to revise** based on the data. Not a new rule from thin air — a revision to something from Exercise 01.
- Your counterfactual column is not monotone. If it is, revisit the "honest counterfactual" guidance above and re-score.

## Stretch goals

- **Extend to ten tasks** and compare the first five vs. the second five. Patterns are more legible at ten than at five, at the cost of time; the exercise bar is five because that's achievable in one sitting.
- **Share with a colleague** doing the same exercise. Trade scorecards; the counterfactual-honesty failure modes are easiest to spot in someone else.
- **Re-score a month from now.** The defect-reopen column stabilises over time; the honest-counterfactual column drifts in interesting ways as you forget what the tasks felt like. Both are useful signals.

## Keep it

Save the scorecard next to `rubric-v1.md` from Exercise 01. This is iteration 1 of the quarterly recalibration habit from [chapter 06](../06-moving-the-delegation-threshold.md). Next quarter, the exercise is "pick five more; compare."
