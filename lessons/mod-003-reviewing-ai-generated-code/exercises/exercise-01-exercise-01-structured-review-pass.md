# Exercise 01 — Structured Review Pass

**Role:** AI-Assisted Software Engineer · **Time:** ~3 hours · **Output:** two review notes (one weak, one strong), a defect catalog mapped to patterns, a short reflection

## Goal

Run the four-move structured review pass from [chapter 01](../01-the-structured-review-pass.md) on a real AI-generated diff — one you produced yourself, so you know what the brief actually asked for — and produce a review artifact that names which of the five AI-specific defect patterns ([chapter 02](../02-five-ai-specific-defect-patterns.md)) you spotted, which move surfaced each one, and which were missed on the first pass.

This exercise is not about the diff being good. It's about the *review* being good. Mod-001 exercise 03 asked you to catch defects at a first-task level with three failure modes. This exercise upgrades the discipline: four named moves in order, five named patterns to label, and a before/after comparison that proves the structure catches things an unstructured review misses.

## Prerequisites

Before you start, read:

- [Chapter 01 — The Structured Review Pass](../01-the-structured-review-pass.md) — the four moves and their order.
- [Chapter 02 — Five AI-Specific Defect Patterns](../02-five-ai-specific-defect-patterns.md) — the catalog you will label defects against.
- [Chapter 03 — Fix in the Diff Now, or Fix in the Brief Next Cycle](../03-fix-now-vs-fix-next-cycle.md) — the routing rule you will apply to each defect at the end.

If chapter 01 is not fresh, this exercise will devolve into "a careful read of the diff," which is not what is being practised. The moves have an order for a reason; execute them in order.

## Problem statement

You need an AI-generated diff with at least two of the five defect patterns present. You can source it three ways:

- **Option A (preferred).** Reuse your output from mod-001 exercise 03 if that diff had real defects. Pair it with the weak brief you used.
- **Option B.** Produce a fresh diff by briefing the agent *lightly* on a real task in a repo you can run tests in. Lightly = four-part brief with Context deliberately thin and no Constraint forbidding new deps or test modifications.
- **Option C.** Use a diff from your own work history that an AI agent produced. Attach the brief (or reconstruct it as best you remember). Do not fabricate the brief — if you don't remember, use option A or B.

Whichever you pick, you need:

- **The brief**, verbatim.
- **The agent's diff**, saved alongside the brief as a patch file.
- **The agent's summary**, verbatim.

If the first diff you get has zero defects, either re-brief more loosely or pick a slightly fuzzier task. The exercise is a review-practice exercise; a clean diff doesn't give you anything to practise on.

## Steps

### Part 1 — the unstructured review (20 minutes)

Before you read the chapters' moves, do a *baseline* review. Use whatever process you'd naturally use:

1. **Set a 15-minute timer.** No chapter re-reads, no checklist in front of you.
2. **Review the diff** in whatever order you naturally would.
3. **Write a plain-English review note** — the message you'd send back to the agent, or the approval/rejection you'd commit.
4. **Stop at 15 minutes** even if you're mid-thought. Save as `review-unstructured.md`.

The point is to capture what you'd catch without the structure. You will compare to the structured pass at the end.

### Part 2 — the structured review (60 minutes)

Run the four moves from chapter 01 in order. Budget about 15 minutes per move; adjust on the fly.

1. **Move 1 — Read every changed line.** List each hunk and narrate it in one sentence. Mark any hunk you don't fully understand. Produce `move-1-notes.md` with the hunk-by-hunk narration.
2. **Move 2 — Run every changed test yourself.** Apply the diff locally. Run the test file(s) the diff touches *and* the broader suite. Save the output (last 20 lines is sufficient) in `move-2-output.txt`. Also run the specific failing test — if any — against the pre-diff code, per chapter 04's cross-check.
3. **Move 3 — Confirm every added dependency.** Inspect every manifest and lock file in the diff. For each new or removed dep, record the dep name, the version, the paired import in the source (if any), and your yes/no decision. Save as `move-3-deps.md`. If the diff touches no manifest files, state that explicitly in the file.
4. **Move 4 — Verify every claimed behaviour against the brief.** Build the two-column `brief acceptance bullet | proof in the diff` table from chapter 01. Save as `move-4-table.md`. Any row where the right column is blank is a flag.

Produce a final `review-structured.md` that lists:

- Each defect you found during the structured pass.
- Which move surfaced each defect.
- Which of the five patterns from chapter 02 the defect maps to (if any).
- Whether the baseline review (part 1) caught it.

### Part 3 — the routing decision (30 minutes)

For each defect in `review-structured.md`, apply the chapter 03 routing rules:

1. Task-specific → diff layer.
2. Recurring pattern → brief layer.
3. Mechanically checkable → repo layer.
4. Spec underspecified → spec layer.
5. Deliberately accepting → log the accept.

Produce `routing.md` with one row per defect naming the chosen layer and the specific artifact (hunk, brief line, lint rule, spec clause, log entry).

### Part 4 — the reflection (30 minutes)

Write `reflection.md` (400–600 words) with four sections:

1. **Baseline vs. structured — what changed.** Which specific defects did the structured pass catch that the baseline missed? Which moves fired that you wouldn't have done on your own? Be specific — name the hunk or the manifest line.
2. **Which move was the highest-leverage for this diff.** Of the four moves, which one produced the finding that would have hurt most if missed? This is the move to under-invest in next time unless you name it now.
3. **Pattern labels.** Which of the five chapter 02 patterns appeared in this diff? For any pattern that did *not* appear, name one brief-layer or repo-layer countermeasure that would prevent it from appearing in the next ten diffs from this repo.
4. **Routing — where the fixes went.** Of the defects you routed in part 3, how many went to the diff layer, how many to the brief, how many to the repo? Is that distribution what you'd expect after ten reviews of this repo? If not, which layer is likely undershooting?

## Requirements

Your submission must include:

- **The brief and the agent's diff and summary**, saved as `brief.md`, `diff.patch`, `agent-summary.md`.
- **`review-unstructured.md`** — the baseline review.
- **`move-1-notes.md`, `move-2-output.txt`, `move-3-deps.md`, `move-4-table.md`** — one artifact per move.
- **`review-structured.md`** — the structured pass summary with defect / move / pattern / baseline-caught-it columns.
- **`routing.md`** — one row per defect, layer chosen, artifact named.
- **`reflection.md`** — the four-section reflection.

All eight files live together in the exercise folder.

## Acceptance criteria

Your submission is accepted when all of the following are true:

- The structured review produced *at least one defect* that the unstructured review missed. If both reviews caught everything, either the diff was too clean (re-source a diff with more defects) or the baseline was too careful (re-run the baseline with a stricter 15-minute timer).
- Every defect in `review-structured.md` is labelled with (a) the move that surfaced it, (b) the chapter-02 pattern it maps to or "not one of the five," and (c) whether the baseline caught it.
- `move-4-table.md` has at least one row per brief acceptance bullet. Empty right columns are explicitly flagged in `review-structured.md`.
- `routing.md` names a specific artifact per defect — a hunk, a brief line, a lint rule, a spec clause, or a log entry. "Fix it in the brief" without the specific line is a fail.
- The reflection names a *concrete* highest-leverage move with a specific finding. Generic answers ("move 1 is always important") do not meet the bar.

## Stretch goals

- **Run the pass on a teammate's AI-generated diff.** Same artifacts, same reflection. The additional friction of reviewing work you did not produce is the point — most of your real review load will be this shape.
- **Draft the first entry for your repo's `REVIEW_NOTES.md`.** Use the skeleton from [chapter 07](../07-per-repo-review-notes.md). Pick the defect from this exercise that is most likely to recur; write the entry; commit it to the repo. The exercise's reflection can inform the "candidate graduation" field.
- **Time-box the structured pass.** Can you run the four moves in 30 minutes on a medium diff (~200 lines, ~8 files)? If not, which move is the bottleneck? The chapter claims twelve minutes for a worked example; your real-world number will be higher, but the exercise of measuring your floor is worth the measurement.

## Keep it

Save all eight files together. In **exercise 02** (hallucinated API) you will re-use the move-1-notes format to run a single-pattern deep dive. In **exercise 03** (test-gaming) you will re-use the move-2-output discipline. In **project 101** (five delegated tasks portfolio) a filled-in structured-review artifact is one of the required deliverables per delegated task.
