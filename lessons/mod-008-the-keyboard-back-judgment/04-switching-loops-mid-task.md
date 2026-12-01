# 04 — Switching Loops Mid-Task

You picked a loop at the start. Twenty minutes in, the task looks different than you thought. The move most people don't practise — because it feels like admitting the first choice was wrong — is switching loops in the middle. This chapter is the three switches that matter, and the cues that trigger each.

## Why this matters

Loop choice at the start of a task is based on an estimate. Estimates are wrong often enough that treating the first choice as binding costs you real time. The engineers who ship most reliably at this level are not the ones who estimate best; they're the ones who notice their estimate was wrong and switch loops inside the same session.

The switch feels bad because it looks like wasted work. It isn't. The alternative — staying in the wrong loop out of commitment bias — is wasted work. Switching is the cheap move.

## Switch 1: Abandon the agent, take the keyboard

**When.** You briefed. You ran. The diff was 60% right. You corrected once. The correction was 70% right. You've entered the state mod-001 called "the quiet failure mode": each follow-up is a little more desperate, the diff is a little closer to right, and you're one more correction away from accepting something you don't trust.

**Trigger cues.**

- You've issued three corrections on the same point. (The mod-001 rule of thumb; it survives contact with this module.)
- The next correction you'd write is longer than the fix would be if you typed it.
- You're arguing with the agent about something that is not ambiguous — a convention, a semantics, a domain fact. The agent is wrong and more words won't fix it.
- You notice yourself defending the agent's partial progress ("well, this piece is fine…") instead of the task outcome.

**How to switch.**

1. **Stop.** Don't start one more correction. The decision isn't "re-brief vs. keep going"; it is "re-brief vs. type."
2. **Decide what you keep from the agent's work.** Often the structure is salvageable and the specific logic is wrong. Keep the structure, replace the logic. Sometimes nothing is salvageable — revert cleanly and start from the branch's base.
3. **Finish hands-on.** Commit when done, with a commit message that names honestly what you did: "finished <feature> by hand after three agent runs." That's a data point for your rubric (chapter 05), not an embarrassment.
4. **Write one sentence about what would have made the brief work.** Not to re-run now, but to feed into the brief / context / repo-rules habit (chapter 06). "The agent didn't know we use `httpx` repo-wide — add to CLAUDE.md" is a one-sentence fix that prevents the next instance of the same failure.

**Anti-pattern to avoid.** Switching to hands-on and then *also* throwing away the useful partial — e.g., the agent correctly scaffolded five files you didn't want to type by hand, but the logic in two of them was wrong. Rewriting the five files from scratch out of spite costs you more than surgically fixing the two.

## Switch 2: Stop typing, brief instead

**When.** You started hands-on. You're twenty minutes in. The task turned out to be larger than you estimated — more callsites, more subsystems, more decisions you now realise are mechanical rather than judgment calls. The remaining work is the kind of work the agent is actually good at (repetitive, bounded, shaped like code you already own), but you are halfway through doing it manually.

**Trigger cues.**

- You just realised the "two callsite" rename is actually twelve, and the twelve have identical structure.
- You keep catching yourself typing the same five lines in different files.
- The remaining work is mechanical enough that you could write a regex for it — which means you could write a brief for it.
- You're writing tests you could have asked the agent to generate once the production code was stable.

**How to switch.**

1. **Commit what you have.** Your in-progress work is now valuable context the agent will read. Don't throw it away by trying to brief around it; commit it, let the agent branch from a clean state.
2. **Write the brief against the remaining work.** Context section should point at the work you just did and say "mirror this pattern across the remaining sites." Done section should name the specific remaining files.
3. **Run and review as usual.** The brief is tighter than it would have been if you'd started with it, because you now have a prototype to point the agent at.
4. **Note what you learned.** You estimated the task shape wrong at the start. Why? If it's a general pattern (always underestimating fan-out, say), that's a rubric item for chapter 05.

**Anti-pattern to avoid.** Switching to the agent and then pasting your in-progress file into the chat window to "give it context." Commit the file; let the agent read it in the repo. Pasted context goes stale; committed context stays current with the task.

### A variant: switch to chat, not coding-agent

Sometimes mid-task hands-on reveals that your real block is a *knowledge* gap — you've been writing the same loop five ways because you don't remember the idiomatic one. The right switch isn't to the coding agent; it's to chat ("show me the three common ways to do X in <library>; which is most idiomatic now?"). Resolve the knowledge gap, then continue hands-on. The agent-as-reference is a legitimate loop; it is not the same as the agent-as-executor.

## Switch 3: Escalate to a teammate, not the model

**When.** The task has a domain, organisational, or historical component that the model fundamentally cannot know. The answer lives in a person's head or in a conversation that isn't written down. Delegating harder isn't going to produce it.

**Trigger cues.**

- You're trying to decide "should the system behave this way because <business reason>" and no part of that question is written in the repo.
- You've asked the agent the same question three different ways and gotten three different plausible answers — a signal that the answer isn't in the training data or the context.
- Your brief has sentences that start with "assuming that…" and the assumption is load-bearing.
- You're about to make a decision whose stakeholder is a specific person on the team, and that person is reachable.

**How to switch.**

1. **Write the question for the person, not the model.** A good question to a teammate is shorter than a brief: the one specific thing you need to know, enough context for them to answer, and what you'll do with the answer.
2. **Capture the answer in writing.** Reply in a thread you can link to, or add the ruling to CLAUDE.md / the design doc / wherever it belongs. The next agent task in this area should not need the same escalation.
3. **Resume delegation.** With the human answer captured, you can now write a brief that embeds the decision. Often the agent can take the task the rest of the way from there.

**Anti-pattern to avoid.** Treating escalation as a confession of weakness. If your team expects you to produce decisions on domain questions you don't own, that is a team-process bug, not an engineering skill issue. Asking is cheap; guessing wrong costs everyone.

### A sibling escalation: to a design review

Some switches aren't to a single person; they're to a design discussion that should happen before more code gets written. If you catch yourself about to brief the agent on a change that touches a stable interface others depend on, stop and escalate to design first. "More agent runs" is not a substitute for "agree on the interface." Mod-005 (decomposition) touches this too; the mid-task version is noticing *during the task* that the shape of the task was wrong.

## The meta-pattern: what you don't switch

Not every mid-task friction is a loop-switch cue. Some frictions resolve with more attention in the current loop:

- **A single wrong file edit** is not a reason to abandon the agent; it is a reason to correct once.
- **A rough first draft** is not a reason to switch to hands-on; drafts are rough by design.
- **Needing to read something** in the middle of hands-on is not a reason to switch to chat if you'd read faster than the chat round-trip.

The switch cues above are specifically patterns that *persist* after one attempt to resolve them in the current loop. One correction isn't the quiet failure mode; three are. One unknown isn't a shape-2 task; a brief full of "assumes" is.

## A mid-task checklist

When you notice friction, stop for thirty seconds and ask:

1. **What is the current loop costing me per minute right now?** Not the loop's cost in principle — its cost *on this task, in this moment*.
2. **What's the fastest path to a merged change from here?** Honestly. Not the one that preserves the most of my work so far.
3. **Am I committed to this loop because the task fits it, or because I started it?** The second answer is a cue to switch.
4. **If I were watching a colleague do this, would I tell them to switch?** This is the most useful question in the list. You will give better advice to a hypothetical colleague than you give to yourself under sunk-cost pressure.

## Summary

- Three mid-task switches: **abandon the agent and type**, **stop typing and brief**, **escalate to a teammate**. Each has specific trigger cues; none are failures.
- Switching feels like admitting the first choice was wrong. It isn't — it's updating on new information. The engineers who ship best at this level update often and cheaply.
- Not every friction is a switch cue. One correction isn't three; one unknown isn't a brief full of "assumes." Switches are patterns that persist after one attempt to resolve inside the current loop.
- The useful mid-task question is: *what would I tell a colleague doing this?* You will advise them better than you advise yourself under sunk-cost pressure.
