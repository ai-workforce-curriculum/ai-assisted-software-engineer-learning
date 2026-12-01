# Exercise 04: Acceptance Criteria Under Pressure

**Role:** AI-Assisted Software Engineer · **Time:** ~2 hours · **Output:** one spec, one brief, a run log, a short retrospective

## Goal

Under a time constraint, write a one-page spec plus a derived brief for a realistic task, review the spec, then run the brief and measure the agent's output against the spec — not by re-briefing mid-task. This exercise practises the three moves from [chapter 05](../05-the-spec-driven-workflow.md) as a single drill: write the spec first, review the spec before the agent runs, measure the agent against the spec rather than against your in-the-moment opinion of the diff.

The failure this exercise is designed to catch is the one every spec-driven team eventually hits: under pressure, you write a brief, skip the spec, and then "fix it in the next prompt" until you've drifted somewhere nobody signed off on. The timeboxes are deliberately tight. If the spec is weak, you will feel it when the agent exposes it. That is the point.

## Prerequisites

- [Chapter 05: The spec-driven workflow](../05-the-spec-driven-workflow.md) — the primary reference for the three moves this exercise drills.
- [Chapter 01: Scaling the brief](../01-scaling-the-brief.md) — support, for choosing a task that warrants a spec rather than a one-line brief.
- [Chapter 04: Five brief-failure modes](../04-five-brief-failure-modes.md) — support, for recognising which layer (spec vs. brief vs. agent) a defect actually lives in.

## Problem statement

Pick a **real, moderately-sized task** that you could plausibly ship this week. It must have all three of the following:

- Touches **2–4 files** (not one, not a whole subsystem).
- Has at least **one invariant** that must hold after the change (e.g., "no row is ever double-charged", "the API response shape stays backward-compatible", "the sort is stable").
- Has at least **one edge case** that the obvious implementation would miss (empty input, boundary value, concurrent write, timezone, trailing slash, whatever).

If nothing on your plate fits, reuse one of the multi-file briefs you produced in [Exercise 01 of mod-001](../../mod-001-a-first-task-with-a-coding-agent/exercises/exercise-01-run-a-first-task.md) and extend it until it meets the three bullets above. Do not invent a toy task — the point of this drill is that the spec has to defend itself against a real codebase.

## Steps

1. **Timebox: 20 minutes. Write the spec.** Use this structure, in this order, one page maximum:
    - **Problem** — one paragraph. What is broken, missing, or needed, and for whom.
    - **User-visible behavior** — what changes that a user (human or calling service) can observe. Phrase as the new behaviour, not as the code change.
    - **Invariants** — properties that must remain true after the change. At least one. Phrase as "X is always true" or "Y never happens".
    - **Acceptance** — a numbered list of bullets, each one testable. Each bullet names a condition that can be checked pass/fail against the delivered change, not against the code diff.
    - **Non-goals** — what is explicitly out of scope for this task. Include at least one tempting-but-excluded item.
    - **Open questions** — anything you'd want answered before you shipped this, that you are choosing to proceed without. Writing "none" counts only if you've actually checked.
    
    Save the spec as `docs/specs/<slug>.md` (or wherever specs live in the repository — adapt the path to the repo's convention). Commit it. The commit matters: it is the artifact your future self and your reviewer will measure the run against.

2. **Timebox: 5 minutes. Spec review — cold.** Close the spec, do something else for a minute, reopen it, and read it as if someone else wrote it. For each acceptance bullet, ask: *could I defend this bullet in 60 seconds to a reviewer who is skeptical?* If not, fix it now. Keep notes — a two-line record is fine — of which bullet needed editing, and which bullet you let slide because you ran out of review time. The second note is the honest one; keep it.

3. **Timebox: 15 minutes. Derive the brief.** The brief is **not** a copy of the spec. It is the subset scoped to this specific task, written in the four- or six-part skeleton you already know (Goal / Context / Constraints / Done, plus Scope and Non-goals if you're using the six-part variant). Two things matter here:
    - Every acceptance line in the brief's Done section **points at** a specific acceptance clause in the spec. The brief's Done is a pointer, not a restatement.
    - If, while writing the brief, you find yourself wanting to add a constraint that the spec doesn't name — stop. Promote it back to the spec first, then put it in the brief. The spec is the source of truth; anything the brief invents on the fly is drift.

4. **Run the agent. No real-time coaching.** Hand the brief to the agent of your choice. Watch what it does. Do not edit the brief mid-run. Do not drop in-line hints like "actually, also handle X". If you feel the urge to coach, that is data — write it down for step 7 — but let the run complete.

5. **Measure against the spec.** Open the spec (not the brief) alongside the agent's output. For each numbered acceptance bullet in the spec, mark it **pass / fail / partial** against what the agent actually produced. A table is fine:
    
    | Spec acceptance bullet | Pass / Fail / Partial | Evidence (test output, grep, manual check) |
    
    Do not re-brief the agent yet. The honest table comes first.

6. **Correct at the right layer.** For each bullet marked fail or partial, decide where the correction actually belongs. Exactly one of:
    - **(a) The brief was weak.** The spec covered it, but the brief lost it in translation. Add a line to the brief that points more explicitly at the spec bullet; re-run.
    - **(b) The spec was weak.** The bullet didn't say what you meant. Edit the spec first; re-derive the brief from the edited spec; re-run.
    - **(c) The agent is making the wrong call deterministically.** The spec and brief are both fine. The agent will not get there. Take the keyboard back and finish by hand — and note this honestly; it's a legitimate outcome.
    
    Record which layer per failing bullet. This record is what the module is actually teaching. The code change is incidental.

7. **Retrospective (300–500 words).** Three sections, in this order:
    - **What the spec review caught that would have shipped.** Name the specific bullet(s) you edited in step 2 and what would have gone wrong if the agent had taken your first draft at face value.
    - **What the spec review MISSED that the agent exposed.** The bullets the agent failed or half-did that you thought were fine during review. This section is the one that teaches; write it even if it stings.
    - **One thing that will be different about your next spec.** One concrete change, not a generalisation. "I will write non-goals before invariants" is a change. "I'll be more thorough" is not.

## Requirements

Your submission must include:

- The committed spec file at `docs/specs/<slug>.md` (or the repo's equivalent path), one page, with every section populated.
- The derived brief, saved alongside the spec (e.g., as `docs/specs/<slug>-brief.md` or in the same commit).
- A run log containing the agent's output (diff, chat transcript, or both) plus the pass/fail/partial table from step 5.
- The corrections record from step 6 — layer (a / b / c) per failing bullet, with one sentence of reasoning.
- The 300–500-word retrospective from step 7.

## Acceptance criteria

Your submission is accepted when all of the following are true:

- **(a) The spec is one page**, committed, and each acceptance bullet is defensible in 60 seconds. If a bullet needs a paragraph of context to defend, it isn't an acceptance bullet yet — it's an open question. Move it.
- **(b) The brief is derived from the spec and adds no constraints the spec doesn't name.** If you caught yourself adding one during step 3 or step 6, you promoted it back to the spec first. The spec/brief pair should show that promotion in its edit history, not hide it.
- **(c) Corrections were routed to the right layer at least once through the spec.** Not every correction went straight to the brief. If every single failing bullet was fixed by patching the brief, you either picked a task too small for a spec or you're using the spec as decoration. Re-check step 6.
- **(d) The retrospective names a specific change for the next spec, not a generalisation.** "Add a timezone bullet to Invariants on anything date-related" is specific. "Write better specs" is not.

## Stretch goals

- **Second task, same spec.** Repeat the exercise on a second task using the *same* spec. This proves the spec can produce two briefs — which is the real test of whether it's at the right altitude. If you can't derive a second brief without rewriting the spec, the spec was task-shaped, not system-shaped.
- **Cold peer review.** Hand the spec to a teammate for a 10-minute cold review *before* you derive the brief. Log what their review caught that your own 5-minute review in step 2 missed. The delta between the two reviews is the most useful thing in this exercise — keep it.

## Keep it

The spec / brief / run-log triple is the portfolio artifact for this module. [Project 101](../../projects/project-101-five-delegated-tasks-portfolio/) expects several such triples across tasks, and the retrospectives stack — each one should be shorter and more specific than the last, because the generic lessons get absorbed into the spec template you carry forward. Save this triple in the same place you kept the mod-001 exercise outputs; you will refer back to it in mod-003 (reviewing AI-generated code against a spec) and mod-005 (decomposing larger work, where the spec becomes the parent that the decomposed briefs point to).
