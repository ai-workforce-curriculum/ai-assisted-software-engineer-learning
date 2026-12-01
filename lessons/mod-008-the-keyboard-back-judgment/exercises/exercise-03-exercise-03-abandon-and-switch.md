# Exercise 03: Abandon and Switch

**Role:** AI-Assisted Software Engineer · **Time:** 90–120 minutes · **Output:** three switch events with artefacts, one short write-up

## Goal

Deliberately practise the three mid-task switches from [chapter 04](../04-switching-loops-mid-task.md): **abandon the agent and type**, **stop typing and brief**, **escalate to a teammate**. One of each, on real work, inside this session. The exercise is uncomfortable because switching feels like admitting you were wrong at the start. That discomfort is the skill — if the switch were painless you wouldn't need to practise it.

Before you start, you should have read [chapters 04](../04-switching-loops-mid-task.md) and completed Exercise 01 (your rubric document should be open in front of you).

## Problem statement

Pick a working session with three real tasks ahead of you. Any three. They don't need to be contrived — in fact, contrived tasks make the exercise useless. Use real work from your current sprint, your backlog, or an open-source repo you contribute to.

For each task:

1. Choose a loop at the start, based on your rubric.
2. Run the loop normally until a switch cue fires (see below).
3. **Perform the switch** — don't power through, don't rationalise around it. Perform it cleanly and record what happened.
4. Finish the task in the switched loop.

The three switches don't need to happen in a fixed order; they happen when they happen. If a session doesn't naturally produce all three, you're allowed to **engineer** one by picking a task known to trigger it (see "How to engineer each switch" below). Note which switches were natural and which were engineered in your write-up.

## Requirements

Your submission must include all of the following:

- **Three switch events**, one per switch type (`abandon-to-hands-on`, `hands-on-to-brief`, `escalate-to-teammate`). Each event records:
  - The task (one sentence)
  - The loop you started in
  - The switch cue that fired (quote from chapter 04, or your own equivalent)
  - The moment of the switch (a timestamp and one sentence on what you did)
  - The loop you ended in, and how the task resolved
  - Any artefact produced: the final diff, the human reply in a thread, the commit messages — linked or pasted
- **A short write-up (400–600 words)** with four sections:
  1. *The switch that was hardest to perform* — which type, and the specific cognitive resistance you noticed (sunk cost, pride, time pressure, something else).
  2. *A switch I didn't make but should have* — if you caught one post-hoc, name it. If not, write "none this session," and why you're confident.
  3. *The cue I'd add to my rubric* — chapter 04 lists cues; you probably noticed one it doesn't list. Name it and the case it covers.
  4. *How this changes my loop-selection defaults* — one specific default you'd revise, based on what the switches cost you this session.

## Starter guidance

### How to engineer each switch, if a session doesn't produce it naturally

**Engineer an abandon-to-hands-on:**

- Pick a task you have strong taste about — a specific error-handling pattern, a specific logging convention — and brief it without specifying the taste.
- Run the agent. The output will probably miss the convention.
- Correct once. The correction will probably not fully stick.
- At the second miss, abandon and type. This is the chapter-04 "three corrections on the same point" cue, deliberately set up to fire.

**Engineer a hands-on-to-brief:**

- Pick a task with mechanical fan-out — rename a function used in a dozen files, update a type signature across a module, add logging to every handler in a route tree.
- Start hands-on, in the first file.
- At the moment you realise the remaining work is identical to what you just did, commit your in-progress file and brief the agent against the remaining files.

**Engineer an escalate-to-teammate:**

- Pick a task that touches a decision only another person on your team actually owns — a product-side rule, a historical reason a module is shaped the way it is, a security policy, a deprecation timeline.
- Try to answer the question from the repo and from the agent.
- When the agent produces three different plausible answers, escalate to the person who owns the decision.
- Capture the answer in writing and resume (optionally) with the agent.

### What "performing the switch cleanly" looks like

- You commit, you don't lose, the work you're about to switch away from. In-progress hands-on becomes committed context; a half-correct agent diff becomes a stash or an abandoned branch you can point at later.
- You write the switch down *as it's happening*, not after. One sentence is enough: `12:48 — switching to hands-on; agent misses the httpx convention twice; keyboard-back, 15min fix.`
- You don't re-litigate the start-of-task loop decision. The exercise is noticing the cue and acting, not defending the original choice.

### Common anti-patterns to avoid during this exercise

- **Performative switching.** Picking tasks you already planned to switch loops on, and calling it the exercise. Use the rubric to pick the *start-of-task* loop honestly, then let the switch happen (or not).
- **Pre-committing to switch.** "I'm going to switch to hands-on once the agent misses twice." The switch is supposed to be a response to a cue, not a plan.
- **Hiding the escalate.** Asking a teammate "quickly" in DMs and not writing down the answer. The chapter 04 anti-pattern is about preserving the answer in a form future-you (and future agents) can read.
- **Scoring your own switches as failures.** Chapter 04 is explicit: switching is not a failure. If your write-up describes the switches as mistakes, re-read [chapter 04's intro](../04-switching-loops-mid-task.md#why-this-matters) and re-write.

## Acceptance criteria

Your submission is accepted when all of the following are true:

- Three switch events, one per type. Each has the six fields listed in Requirements. No placeholders.
- At least one switch was *natural* (not engineered). If all three were engineered, the exercise didn't test the harder skill — pick another working session and let a real switch happen.
- The write-up names a specific cognitive resistance (sunk cost, time pressure, etc.) you noticed during one of the switches. Generalities like "it felt hard" don't meet the bar.
- The write-up proposes one specific addition to your rubric from Exercise 01 — a new cue line, a new switch-trigger, or a revised default.
- The artefacts for each switch (diff, commit, thread, note) are reachable from the submission — pasted inline or linked.

## Stretch goals

- **Pair with a colleague** for a session and swap switch-stories at the end. The useful comparison is not whether you both made the same switches, but whether you noticed different cognitive resistances at the moment of switching.
- **Record the time at each switch**, including the time you first noticed the cue and the time you actually acted on it. The gap between "noticed" and "acted" is where the chapter 04 skill compounds; shortening it is the long-term practice.
- **Return to one of the escalated tasks a week later.** Did capturing the human answer in writing actually prevent a repeat? If not, the capture layer was wrong (chapter 06 has the routing rules).

## Keep it

Store the three switch events alongside your Exercise 01 rubric and Exercise 02 scorecard. Together they are the mod-008 artefact set: the rubric, the honest scoring, the practised switches. [Chapter 06](../06-moving-the-delegation-threshold.md) tells you what to do with them over the next quarter — this exercise is where the rubric starts to get real, not where it stops.
