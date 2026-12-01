# 06 — Moving the Delegation Threshold

The rubric in chapter 05 tells you where the threshold is. This chapter is about moving it. Every lesson from the previous five chapters becomes cheaper the next time if you route it back into the brief, the context pack, or the repo rules. The threshold moves one habit at a time; a task that wasn't worth delegating last month becomes worth delegating this month because the cost of delegating it dropped.

## Why this matters

The delegation threshold is not fixed. It depends on how much you've invested in the layers *around* each task:

- A better brief template cuts briefing time per task.
- A fuller CLAUDE.md cuts context-explaining per task.
- A sharper skill or slash command cuts the multi-step prelude to each task.
- A learned decomposition pattern cuts the "too big to delegate" population.
- A tighter review checklist cuts review time per diff.

Every one of those cuts something off the cost side of the cost-benefit calculation. A task that was a net loss when the brief took ten minutes to write becomes a net win when the brief takes two. If you only measure the threshold without investing in the layers that move it, your sense of what to delegate ossifies — and the answer a year from now is the same as the answer today, even though the tooling and your taste have both moved.

## The feedback loop

Each delegated task produces at least one cheap lesson. The habit is capturing it in the right layer:

| Lesson surface | Capture layer | Example |
|---|---|---|
| "The agent didn't know X convention" | CLAUDE.md / repo rules | "Use `httpx`, not `requests`, repo-wide." |
| "The agent got the task wrong because the brief was ambiguous on Y" | Brief template | A Context section that always lists in-scope and out-of-scope files. |
| "The agent needed five identical steps to do one thing" | Skill / slash command | A `/add-endpoint` slash command that scaffolds a route, a schema, and a test. |
| "The task was too big for one run" | Decomposition pattern | A reusable plan shape (mod-005) for cross-service changes. |
| "I missed a defect pattern in review" | Review checklist | An item mapping to the specific failure mode (mod-003). |

The important move is routing a lesson to the layer where it stops repeating. A lesson captured only in your head will teach you the same thing on the next three tasks.

## Which layer, when?

Not every lesson belongs everywhere. A useful default:

- **If it happened once and the fix is easy, don't capture it anywhere yet.** One incident is noise. Wait for the second.
- **If it happened twice, write a one-line Constraint in your next brief template.** You now have a pattern; the brief is the cheapest place to encode it.
- **If it would apply to any task in this repo, promote it to CLAUDE.md / repo rules.** Repo-level context survives across tasks and across sessions; per-brief Constraints die with the brief.
- **If it's a multi-step action you keep asking for verbatim, promote it to a skill or slash command.** One-shot invocation is cheaper than five-line brief fragments.
- **If it's a defect you keep missing in review, add it to your review checklist.** Not a hope you'll remember; a line item that fires every time.

The anti-pattern is capturing everything at the CLAUDE.md layer "just in case." A CLAUDE.md with a hundred rules nobody reads is worse than a CLAUDE.md with ten rules the agent follows. Prune as aggressively as you add.

## A quarterly recalibration

Once per quarter — or at the end of each capstone project in this track — do a short recalibration against your rubric:

1. **Re-read the last month of rubric rows.** Not the aggregated numbers; the task-by-task record. Patterns are easier to spot in the specific than the statistical.
2. **Pick three recurring frictions.** Not the big ones — the small, boring ones that showed up five times. Those are the ones where capturing a lesson pays back the most.
3. **For each, pick a layer.** Brief template? CLAUDE.md? Skill? Review checklist? Use the table above as a guide.
4. **Make the change.** Edit the artefact. Commit if it's code; file it if it's notes.
5. **Mark the rubric with the date of the change.** Next quarter's calibration will tell you whether the change moved the metric.

The recalibration isn't a project. It's an hour, once a quarter, that compounds across years.

## Reinforcing the "when not to delegate" side

Moving the threshold is usually about making delegation cheaper. But sometimes the right move is to formalise "don't delegate this." A repo might have a small set of tasks where the knowledge is tacit, the verification is expensive, or the safety requirements don't permit a model-generated change. Captured explicitly, that list becomes a default. You stop briefing tasks that shouldn't have been briefed in the first place.

A workable shape for the "do not delegate" list:

- **Which tasks.** Specific, by directory or by shape: "Changes to `/migrations/`," "Any task where the only acceptance criterion is a production metric."
- **Why.** The specific failure mode or risk that makes delegation net-negative here.
- **What to do instead.** Hands-on, teammate escalation, paired review — the loop that fits.

Put it near your CLAUDE.md, not in it. CLAUDE.md is instructions for the agent; the no-delegate list is instructions for you.

## Carrying it across repos

Your context pack is repo-local. Your judgment is you-local — it travels. The lessons that move most cleanly between repos are:

- **Brief-template refinements.** A Context section shape that works in one Python repo usually works in another.
- **Review-checklist items that map to failure modes.** The failure modes are universal; the specific syntax of a test-skip annotation isn't.
- **Decomposition patterns.** "This task shape is three sub-tasks" is portable.
- **Loop-decision rules.** The three task shapes from chapter 02 don't change across repos; the cutoff for shape 1 (how many callsites make a rename "not mechanical") barely changes.

The thing that doesn't carry well: specific CLAUDE.md content. Each repo earns its own context, and copy-pasting from the last repo is a shortcut that produces rules the current repo doesn't actually follow.

## A longer time horizon

The learning in this track ends with mod-008. The practice it points at keeps running for the rest of your career. Three signals that the practice is working six months out:

- Your rubric has a trend line, not just a point. You can say "my rework rate on CRUD tasks dropped from X to Y after I added the schema-mirroring slash command."
- Your CLAUDE.md on any live repo is shorter than it was two months ago — because the useful rules got stable enough to internalise, and the useless ones got pruned.
- The tasks you genuinely type by hand are the ones you *decided* to type by hand, not the ones you fell back to after a failed agent run.

Those three are approximately what the role looks like when it's working.

## Summary

- The delegation threshold is not fixed. It moves as you invest in the layers around each task: brief templates, CLAUDE.md, skills, slash commands, review checklists, decomposition patterns.
- The habit is capturing each cheap lesson in the layer where it stops repeating. Head-only capture teaches the same lesson on the next three tasks.
- Default routing: once-off → don't capture; twice → brief Constraint; always → repo rules; multi-step repeat → skill/slash command; missed in review → checklist item.
- Quarterly recalibration — an hour against your rubric — is how the threshold-moving habit stays alive after this module ends.
- Delegation and non-delegation are both decisions worth formalising. A short, repo-local "do not delegate" list stops you re-litigating the same no-delegate task every month.
