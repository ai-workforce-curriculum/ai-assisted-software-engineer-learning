# 02 — The Task Cycle: Brief, Run, Review, Correct

Every delegated task runs through the same four steps. When a task goes wrong, it almost always went wrong at one of them. Name them so you can tell, in the moment, which step is the one failing.

## Why this matters

First-time agent users tend to collapse the four steps into one: "I told it what to do and it did (or didn't)." That collapse is why first tasks feel binary — either lucky or a waste. Separating the loop into four named steps lets you say *where* the task failed, which is the only path to making the next one go better.

## The loop

```
┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐
│  Brief   │ -> │   Run    │ -> │  Review  │ -> │ Correct  │
└──────────┘    └──────────┘    └──────────┘    └──────────┘
      ^                                                │
      └────────────────────────────────────────────────┘
```

1. **Brief.** You write what you want, with enough context that the agent can act. This is the step with the highest leverage; a strong brief is worth an hour of reviewing weak output. Chapter 03 is entirely about this step.
2. **Run.** The agent reads, edits, runs commands, and returns a change. You are mostly watching here — not helping. If you find yourself "helping" every few seconds, your brief was wrong, not the agent.
3. **Review.** You read the diff (not just the summary), run the tests yourself, and sanity-check the behaviour. This is non-optional. The model doesn't know what it doesn't know.
4. **Correct.** Either (a) issue a follow-up brief that names the specific thing to change, (b) take the keyboard back and finish by hand, or (c) revert and re-brief from scratch. There is no "ask it to try again and hope".

The first task in a new repo often goes around this loop two or three times. By the tenth task in the same repo, one pass is normal — because the brief has grown better and the context the agent reads from (CLAUDE.md, skills, repo rules — covered in mod-004) has grown richer.

## What the agent sees — and doesn't

Most first-task friction comes from mis-estimating what the agent has access to. It reads what's in its sandbox: your repository, usually some ambient tooling (a shell, a test runner, sometimes the open file in your editor), and whatever text you put in the brief.

It does **not** see:

- What you are reading on another screen.
- Yesterday's design conversation with a teammate.
- The architecture document in a wiki it cannot reach.
- The convention your team enforces in review but never wrote down.
- The deprecation planned for next quarter that you know about and haven't put in writing anywhere.

Your brief is the bridge. Every piece of context that lives in your head and not in the repo is a piece you have to carry across. The brief format in chapter 03 exists mostly because of this one gap.

### A quick sanity check

Before you run a task, ask: **"If a new hire read only the repo and my brief, would they produce roughly what I want?"** If no, the brief is under-specified, and no amount of agent capability will rescue it. Add the missing part — usually context, sometimes acceptance criteria.

## Picking a good first task

Not every task is a good first task. A workable first delegation has three qualities:

- **You could do it yourself.** If you can't verify the result, you can't hand the task off. Delegate from strength, not from avoidance — the review step depends on your being able to tell right from wrong on sight.
- **It touches a bounded surface.** One or two files, one subsystem, one layer. Cross-cutting work — a repo-wide rename, a migration that spans services, a security fix that touches auth, routing, and storage at once — belongs in the decomposition module (mod-005) later in this curriculum, not a first run.
- **The right answer is known in principle.** You know what success looks like before you start. Debugging an unknown cause with an agent on your first try is two unknowns at once; you will learn neither well.

If a candidate task fails any of these, split it until a sub-task passes all three, and delegate the sub-task. If no sub-task does, write this one yourself — and mark it as a candidate for later, once mod-005 has taught you how to decompose it.

### A separate trap: tasks that look small but aren't

"Add a feature flag" is sometimes three lines, sometimes a config change plus a service wiring plus a test plus a review gate — depending on the repo. Check the actual blast radius *before* you commit to delegating; a surprise fan-out in the middle of a first run is the wrong place to be learning. If you don't know the blast radius yet, do a five-minute hand-reconnaissance first: grep for the touchpoints, note the files, and only then decide whether to brief it.

## Running the task

The run step is the most passive part of the loop, and that is deliberate. Your work is in the briefing and the review; if you catch yourself steering the agent in real time ("no, don't edit that file", "try the other approach"), stop and ask what the brief should have said. Write it down for the next iteration rather than correcting mid-run — the next iteration is the only cheap place to fix it.

Two things you *should* do during the run, though:

- **Watch for destructive or clearly off-track actions** — the agent about to rewrite an unrelated file, delete something it shouldn't, or install a dependency the brief forbade. Interrupt only for these.
- **Note what surprised you.** The surprises are the raw material for the review. If the agent read a file you didn't expect it to read, or ignored one you did expect, that observation belongs in your write-up.

## Reviewing the diff

The review step is where this role compounds. Three non-negotiables on the first ten tasks in any new repo:

- **Read every changed line.** Not the agent's summary. The lines. Summaries are generated by the same system that generated the code and inherit its blind spots.
- **Run the tests yourself.** The agent's claim that it ran them is not the result; log output can be edited or misread. Re-run.
- **Verify the behaviour against the brief.** Open the Done section, read each bullet, and check it against the diff. Anything missing is a correction, not an acceptance.

Review discipline — including the specific defect patterns that are unique to AI-generated code — gets its own full module (mod-003) later. For a first task, the three non-negotiables above are enough.

## Correcting

The Correct step has four options, not two. Learn to recognise which one you're in:

- **Follow-up brief** when the diff is mostly right and the gap is narrow enough to describe in one or two sentences.
- **Revert and re-brief** when the agent took a shape of approach that's wrong at the root — different design, different library, different file set. One more correction will not fix this; a fresh run with a better brief will.
- **Take the keyboard back** when the remaining work is small and you know exactly what it is. Briefing takes longer than typing.
- **Decompose and retry later** when the task is bigger than one agent run should handle. Note it, split it, and come back after mod-005.

The quiet failure mode is picking "follow-up brief" four times in a row, each one a little more desperate, and ending with a diff that is close to right but you no longer trust. If you've issued three corrections on the same point, stop. One of the other three options is the correct answer.

## Summary

- The loop is four named steps: brief, run, review, correct. Failures sit at one step; you need to know which one.
- The agent sees the repo and your brief, nothing else from your head. Everything that matters and isn't in the repo must be in the brief.
- A good first task is one you could do yourself, one that touches a bounded surface, and one where you know the right answer in principle.
- Review is non-negotiable: every line, every test, every acceptance bullet. The reviewing muscle is the main thing this role compounds.
- Correction has four options, not two. Picking "one more follow-up" four times in a row is the quiet failure mode.
