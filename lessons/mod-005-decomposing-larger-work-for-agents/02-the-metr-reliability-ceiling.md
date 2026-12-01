# 02 — The METR Reliability Ceiling: Why Short Tasks Succeed and Long Ones Don't

Chapter 01 told you *when* to decompose. This chapter tells you *why* the pressure to decompose does not go away as models get better. It gets softer; it does not disappear. The reason is not opinion — it's a measurable property of frontier agents, named by METR as the *time horizon of autonomous task completion*. Understanding the shape of that curve is what lets you pick the right stage size without re-deriving it on every task.

## Why this matters

If you believe reliability is binary — the model is either "good enough" to do the task or it isn't — then decomposition feels like busywork for weak models and pointless for strong ones. Both reads are wrong. Reliability drops smoothly with task duration. There is no single threshold where the agent "can" or "can't" do the work; there is a curve, and the slope matters more than any single point on it. Staged delegation is how you stay on the flat part of that curve.

## What METR measured

[METR](https://metr.org/) — Model Evaluation and Threat Research — ran a benchmark they call HCAST (and its successors), scoring frontier LLM agents against tasks of varying length, where "length" is operationalized as **how long the task takes a skilled human to complete**. They then plotted the agent's success rate against human-time-to-complete, and reported two key quantities:

- **The 50% time horizon** — the task length at which the agent succeeds 50% of the time. For short tasks (minutes), success is near-ceiling. For long tasks (hours, days), success is near-floor. The 50% horizon is where the curve crosses the middle.
- **The doubling trend** — across the 2019–2024 window they studied, the 50% horizon roughly doubled every seven months. Newer models can hold together longer autonomous runs than older ones, at a predictable rate.

The paper is "[Measuring AI Ability to Complete Long Tasks](https://metr.org/blog/2025-03-19-measuring-ai-ability-to-complete-long-tasks/)" (Kwa et al., 2025), and it is the single most useful piece of outside reading for this module. Read it; the shape of the curve is worth seeing with your own eyes.

<!-- needs-research: refresh the cited METR 50% horizon value with the most recent public measurement at the time of a reader's cohort; the exact number changes quarterly, but the shape of the argument does not. -->

## The shape of the curve (not a point)

The headline number — "the 50% horizon is roughly N minutes" — is less important than what the curve *looks like*. Three properties are the ones to carry forward:

- **Reliability decays smoothly with task length.** It does not step down from 100% to 0% at a threshold. A task at half the horizon succeeds ~80% of the time; a task at double the horizon succeeds ~20%. The agent is not failing because of a hard inability; it is failing because the probability of at least one wrong step accumulates over the run.
- **The curve moves. The shape does not.** Successor models shift the whole curve right — longer horizons — but the decay is still smooth and still accumulating. "Wait for a better model" does not make the shape go away; it moves the point where you have to start decomposing.
- **The decay is roughly log-linear in length.** Doubling the task doesn't halve your odds — it compounds something closer to a per-step error rate. A one-hour task is not twice as hard as a half-hour task; it is substantially harder.

## Why longer tasks compound errors

The intuition is simple once stated. Every step an autonomous agent takes has some non-zero probability of being subtly wrong. A step can be:

- A read that pulls in a stale or wrong file.
- A write that embeds a plausible-but-false assumption about an API shape.
- A test that silently weakens an assertion.
- A tool call that succeeds in the harness but will not succeed in production.

In a short task, there are few steps, so the probability of any step being wrong is low. In a long task, there are many steps, and *any* of them being wrong is sometimes enough to derail the whole run. Worse, errors are not independent: one wrong assumption compounds into every downstream step. A test whose assertion silently weakened in step three will not catch the production bug in step eleven. The model can be very good at any one step and still unreliable on a sequence.

This is the same observation that makes long-running human incident response hard, and the fix in both domains is the same: break the run into short, checkpointed stages where the state between stages is verifiable.

## The practical consequence

For any task meaningfully longer than the current agent's reliable horizon, **staged delegation beats one-shot delegation** — not because staging is magic, but because each stage sits on the flat part of the curve and the sequence is held together by *you*, between stages, not by the agent inside a single long run.

This gives a working heuristic:

- **If the task fits inside the agent's reliable horizon**, write one brief and run it. One-shot is cheaper than staging.
- **If it sits in the decay region** — plausible at 50/50, risky above that — stage it into pieces that each fit the reliable horizon. The arithmetic is kind to you: three reliable stages compose into a reliable sequence; one unreliable long run doesn't.
- **If it's an order of magnitude past the horizon**, you are not decomposing a task; you are planning a project. Chapter 04's staged-plan shape scales up to multi-week work; past that, you are in the territory of Project 103 (`../../projects/project-103-multi-workstream-sprint-with-review-gates/`), which is the full multi-workstream version.

How do you estimate "the agent's reliable horizon" without doing a benchmark? Two useful proxies, neither perfect:

- **How long would this take me, uninterrupted, and could I hold the state in my head?** If the honest answer is "all afternoon, and I'd have to take notes," it's past the horizon. The agent's horizon is shorter than a skilled human's, not longer.
- **How many distinct files, each with their own invariants, does the task touch?** More than three or four and the compounding step-error rate catches up fast.

Neither proxy is a benchmark. Both are quick, and the cost of over-staging a borderline task is small (one extra review cycle); the cost of one-shotting a task past the horizon is large (a partial, hard-to-review diff you can't tell is wrong).

## "But the model will be better next quarter"

It will. The horizon is moving. Two things are still true next quarter, and the quarter after that.

- **The curve still exists.** It will be shifted right. The slope will be similar. You will still have tasks past the horizon; they will just be longer tasks.
- **The staging skill is the durable skill.** Learning to write one brief gets you the floor. Learning to stage a plan is the skill that keeps working when models improve, because the ambition of the tasks you take on grows with the horizon. A senior engineer in a world of weak agents stages 5-minute increments; in a world of strong agents she stages 2-hour increments. Same move, different granularity.

The failure mode to avoid: deciding, because the horizon doubled, that staging is no longer needed and running a 16-hour task in one shot. The 16-hour task's reliability curve is the same shape as the 1-hour task's was, two doublings ago.

## A note on measurement vs. claim

You will read vendor claims that a given model can do "multi-hour" or "day-long" autonomous tasks. These claims are marketing-friendly; they are usually describing capability on *selected demo tasks*, not the measured success rate at that length on an unseen benchmark. METR's benchmark, and others like it (SWE-Bench Verified, Terminal-Bench, HCAST), are the measurement; vendor demos are the ceiling. **Plan against the measurement, not the ceiling.** When you plan against the demo ceiling, you take on tasks past the real horizon and spend the review time learning the gap.

<!-- needs-research: add one citation for a second long-horizon benchmark (SWE-Bench Verified or Terminal-Bench) once a stable canonical URL is available, so the chapter is not single-sourced to METR. -->

## What this changes about how you plan

Three concrete moves land in the rest of the module:

- **Stage size follows the horizon.** Each stage of a plan should be sized so it comfortably fits inside the reliable horizon — not stretched to fit, not padded to fill. Chapter 04 is how.
- **State lives in the repo between stages, not in the agent's context.** Because errors compound across steps *inside* a run, the way to cap them is to commit state to the repo *between* runs. Chapter 06 is how.
- **"The agent descended into fan-out" is a horizon failure.** When the agent, mid-run, surfaces work it didn't know about at briefing time, continuing the run is the long-task gamble. Chapter 05 names the move: stop, re-plan, come back.

## Summary

- Agent reliability drops smoothly with task duration — not binary, not stepped. METR's 50% time horizon is the measurable point where the curve crosses the middle.
- The curve shifts right with better models; the shape does not go away. Staged delegation is the durable move.
- Decomposition is not a workaround for weak models — it is the correct response to a compounding per-step error rate that no model avoids entirely.
- Stage each piece of work to fit inside the reliable horizon. Commit state between stages. Treat fan-out mid-run as a signal to re-plan, not to push through.
- Read the METR paper (`resources.md`) once; carry the shape of the curve with you after.
