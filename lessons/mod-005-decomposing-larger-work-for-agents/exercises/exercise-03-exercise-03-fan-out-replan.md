# Exercise 03: Fan-Out Replan Drill

**Role:** AI-Assisted Software Engineer · **Time:** ~2 hours · **Output:** a plan diff, before-and-after briefs, and a short write-up

## Goal

Run a planned stage on a real repo, catch a **fan-out moment** — the agent mid-run surfacing a sub-task the plan did not know about — and execute the five-step re-plan move from [chapter 05](../05-handling-fan-out.md) cleanly. The point is the discipline, not the diff. You are proving you can see the "oh and also" and route it into a plan edit instead of letting it eat the current stage.

This exercise is the companion to Exercises 01 and 02:

- Exercise 01 built the habit of drawing a plan before touching code.
- Exercise 02 built the habit of staging a migration with checkpoints.
- Exercise 03 builds the habit of defending the plan when real work tries to invalidate it.

## Problem statement

You will set up the fan-out, catch it, and respond. The sequence is:

1. Pick a **plan with at least three stages** where you have *not* yet run stage 1. Options:
    - Reuse the plan from Exercise 01 (the rename) if its perimeter section marked any entries with `?`.
    - Use the plan from Exercise 02 (the migration) if you stopped after stage 2 and stage 3 has a defensible fan-out risk.
    - Author a short new plan (one afternoon, three stages) around any repo-wide change where you suspect — honestly — that the perimeter is not fully drawn.
2. Run the next unstarted stage against an agent.
3. **Watch for fan-out.** When it happens, execute the five-step move. If it does not happen in the first run, re-run the stage with a *deliberately narrower* Context package (omit one file you know is in scope) to induce a shape-A moment. The point is the practice; the fan-out need not be organic if you did not naturally catch one.
4. Produce the deliverables below.

You are not aiming to merge the stage in this exercise. The deliverable is the *replan* — a plan diff, a stopped run, and a brief that is rewritten to match the new shape. If the stage ultimately merges after the replan, that is a bonus.

## Requirements

Your deliverable is four artifacts in the same repo:

### Artifact 1 — The plan diff

Commit a change to the plan file (`docs/plans/<slug>.md` or equivalent) with the following shape:

- A `### Stage N re-plan note (YYYY-MM-DD)` section inserted at the stage where the fan-out surfaced. Three to five lines on what was surfaced (shape A), how big it looks, and which files/subsystems it touches.
- Updated or inserted stages so the plan again covers the whole task. Each new stage has chapter 04's five fields. Renumber only if your repo convention requires it; otherwise prefer `3a` / `3b` to preserve the git-log readability of the original numbering.
- Any corrected rollback shapes.

The commit message must reference the replan explicitly: something like "Replan: added stages 3a/3b after fan-out in …". Future-you reading `git log docs/plans/` must be able to see when and why the plan changed.

### Artifact 2 — The before brief and the after brief

Two markdown files under `docs/plans/<slug>/replan/` (create the directory):

- `stage-N-before.md` — the brief you sent to the agent that triggered the fan-out. Exactly as you sent it.
- `stage-N-after.md` — the brief you would send next, now that the plan has changed. Narrowed scope, explicit non-goals that would have prevented the descent, updated acceptance criteria.

Side-by-side they are the proof that the plan change produced a tighter brief.

### Artifact 3 — The run log excerpt

A short captured excerpt (a few lines, redacted if necessary) from the agent session showing the fan-out moment — the point where the agent said "I also need to …" or "while I was here I also …". This is the raw evidence that the fan-out was real. If your tool records transcripts, drop the relevant lines into `docs/plans/<slug>/replan/run-log-excerpt.md`. If it doesn't, paraphrase the exchange tightly, flagged as a paraphrase.

### Artifact 4 — The write-up

A 300–500 word write-up at `docs/plans/<slug>/replan/retrospective.md` with four sections:

1. **The fan-out shape** — A or B, per chapter 05. One paragraph naming the specific sub-task surfaced and whether it was a real missed scope (shape A) or a drive-by (shape B). If shape B, explain why you concluded it was shape B and what strengthened non-goals address it. If shape A, justify the new stage.
2. **The five-step move, honestly** — For each of the five steps (stop, note, revert, re-plan, re-brief) write one sentence: did you do it, how long did it take, did you nearly skip it? "Stop" is the most commonly skipped; be honest.
3. **The three self-deceptions** — From chapter 05's list ("I'll just let it finish this one," "I'll update the plan after," "It's a small enough side-trip"). For each one: did you catch yourself thinking it? If yes, what pulled you back? If no, why not? Specific sentences only; "I didn't do that" is not an answer.
4. **What the plan now says that it should have said before** — one or two concrete lines you would add to the plan's `perimeter` or `Non-goals` section to make this fan-out visible at plan time rather than at run time. If you cannot name a specific improvement, the exercise did not produce a lesson and you should re-run with a different stage.

## Starter guidance

### How to recognise a fan-out moment live

Watch for these cues in the agent's output stream:

- The agent reads a file your Context package did not list, then starts editing it.
- The agent proposes "I should also …" in a planning turn.
- The agent silently extends the scope without announcing — the diff touches files the brief did not name.
- An acceptance-criteria bullet is "already satisfied" without the agent having run the test (the agent assumed a precondition that wasn't there).

Any of those is a stop signal. A single occurrence is enough; do not wait for a second.

### What "stop" looks like in practice

The exact mechanic depends on your agent:

- **CLI agents (Claude Code, Codex CLI, Aider):** cancel the current turn with Ctrl-C or your tool's equivalent; do not re-prompt the agent to continue.
- **IDE agents (Cursor):** click stop; do not send a follow-up prompt.
- **Hosted / PR-posting agents (Copilot coding agent):** mark the task as stopped in the UI; close the draft PR without merging.

Discipline, not mechanics, is the point. Interrupting an agent you were almost ready to approve is the thing that takes real training.

### What "revert the drifted work" looks like

- **If no commit has been made:** discard the working-tree edits that were outside the planned scope (`git restore` or your IDE's revert).
- **If a draft commit exists:** either `git reset` back to the last clean commit on your branch, or (safer) use a fresh branch from main and cherry-pick only the on-plan changes. Do not force-push over a branch a reviewer is already on.
- **If a PR is already open:** amend by removing the out-of-scope files and force-pushing *your own* branch (confirm the reviewer knows), or close the PR and open a new one from a clean branch.

### The hardest move

The hardest move in chapter 05 is not "stop." It is *throwing away* a diff that looks like progress. The agent did real work; the files it changed may even be the files you were going to change next stage. Keeping the drifted diff "because it's work already done" collapses the plan back into one long run. Revert it. The re-planned stage will produce the same files, under a brief that was reviewed, in a sequence that is auditable. That difference is the whole point.

## Acceptance criteria

Your submission is accepted when all of the following are true:

- The plan file has a committed replan with a date-stamped note and new or revised stages. The commit message explains the replan.
- Before and after briefs are committed side by side. The after brief is visibly narrower and has a non-goals line that would have prevented the descent.
- The run-log excerpt (or paraphrased excerpt, flagged as such) is present.
- The write-up names the shape (A or B), walks through the five-step move honestly including any near-skips, and answers the three self-deception prompts with specific sentences.
- The retrospective ends with a concrete plan improvement — a sentence that could be pasted into the plan's perimeter or Non-goals section. Not "more detail."
- You did *not* ship the drifted diff. The repo history shows the drift was reverted; the only committed code either matches the pre-drift state or matches the re-planned stage.

## Stretch goals

- **Run the re-planned stage.** Execute the narrower after brief, verify it produces a reviewable diff inside the stage's horizon, and merge it. Add a stage-N checkpoint note (chapter 06 shape). This upgrades the exercise into a full chapter-05 + chapter-06 cycle.
- **Compare horizons.** Estimate how long the fanned-out one-shot would have taken if you had let it finish, versus the time the two re-planned stages take. Record the comparison in the retrospective.
- **Promote the lesson to a repo rule.** If the fan-out revealed a pattern that will recur (e.g., "generated clients need a regen step"), draft a one-line addition to the repo's `CLAUDE.md` or Cursor rules (mod-004) so future plans in this repo inherit the perimeter. Do not commit the rule yet; stash it in the retrospective as a "next session's rule change."

## Keep it

Save the plan diff, both briefs, the excerpt, and the write-up together. The replan artifact is portfolio material for Project 101 and a worked example you will re-read on the next real plan that fans out. The honest write-up is the part that compounds — mod-001 chapter 04's self-audit discipline applies here: specifics only, not "I did the move."
