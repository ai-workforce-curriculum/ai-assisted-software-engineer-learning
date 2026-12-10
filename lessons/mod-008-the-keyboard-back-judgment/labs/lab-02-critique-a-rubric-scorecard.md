# Lab 02 — Critique a Rubric Scorecard: Find the Drift and Route the Fix

> **Module:** mod-008-the-keyboard-back-judgment · **Duration:** ~45 minutes · **Format:** guided critique drill with worked expectations

## Objective

Take a supplied rubric scorecard — a quarter's worth of ten rows that a teammate has shown you and asked for a reading — and critique it against chapters 03, 05, and 06. For each row, score it on the chapter-05 four metrics; across the rows, flag the two anti-patterns from chapter 03 wherever they fire; and for each recurring friction, name the chapter-06 layer where the fix belongs (brief Constraint, CLAUDE.md, skill/slash command, review checklist, or "don't capture yet"). Finish with the chapter-05 three-question defensibility check applied to the teammate's rubric.

This lab isolates the **scorecard-review** move: the thing that happens between "we have a rubric" and "we have a rubric that would survive a skeptical colleague asking three questions." Chapter 05 is explicit that a rubric you can't *defend* is observational, not actionable; chapter 06 is where the defensible rubric becomes threshold-moving habit. Together they are the loop that turns a quarter of honest rows into a layer change — a new line in CLAUDE.md, a new review-checklist item, a one-sentence Constraint in the next brief. Practising the critique on someone else's scorecard is how you build the eye for your own drift before the drift finishes compounding.

The failure this lab closes is the one chapter 05 §"Defending the rubric" names: *"If the third [defensibility] question is weak — and it will be, the first quarter you track — the output of this module isn't the rubric; it's the **habit of looking at it**."* A rubric that records data but never routes a lesson to a layer is a dashboard, not a scorecard. The critique move catches that specifically.

This lab is distinct from the module's exercises:

- [Exercise 01 — Loop Decision Rubric](../exercises/exercise-01-exercise-01-loop-decision-rubric.md) produces *your* rubric document. This lab critiques someone else's finished scorecard, which is a cleaner setting for calibrating the reviewer eye before it has to turn on your own work.
- [Exercise 02 — Cost Your Last Five Tasks](../exercises/exercise-02-exercise-02-cost-your-last-five-tasks.md) has you score *your own* last five tasks against the chapter-05 four metrics. This lab assumes the scoring is done and asks the next question — *what does the record say, and where does the fix go?*
- [Exercise 03 — Abandon and Switch](../exercises/exercise-03-exercise-03-abandon-and-switch.md) practises the three mid-task switches live. The supplied scorecard here contains at least one row where a switch should have fired and didn't; the critique names it, without the uncomfortable live-switch pressure.

## Prerequisites

- [Chapter 03 — Two Anti-Patterns](../03-two-anti-patterns.md) read in full, especially §"Anti-pattern 1: Delegating the thing you don't understand", §"Anti-pattern 2: Accepting the diff because reviewing it is tedious", and §"How these two anti-patterns fit with the four loops".
- [Chapter 05 — A Personal Rubric You Can Defend](../05-a-personal-rubric-you-can-defend.md) read in full, especially §"The four metrics", §"What the four look like together", and §"Defending the rubric".
- [Chapter 06 — Moving the Delegation Threshold](../06-moving-the-delegation-threshold.md) read, especially §"The feedback loop" (the lesson-to-layer table), §"Which layer, when?", and §"A quarterly recalibration".
- A scratch directory for your critique.

## Starting artifacts

Create `lab-02-scorecard.md` in your scratch directory and paste the supplied scorecard below exactly as written. Do **not** fix it as you read. Create a second file `lab-02-critique.md` for your notes.

> **Note on honesty.** The supplied scorecard was written by its author (a composite of the engineers chapter 05 is addressing). The *rows* are honest data; the *counterfactual* column is where chapter 05 §"The honest counterfactual" warns about motivated reasoning, and one or two rows in this scorecard have it. Part of your critique is spotting those rows without being charitable.

```markdown
# Rubric — `payments-api` repo, 2026-Q4

Author: @dev
Columns: rework | review_min | reopened | counterfactual (vs. hands-on)
Window: 2026-10-01 → 2026-12-31 (10 agent tasks)

 1. 2026-10-04 · add pagination to `GET /subscriptions` endpoint
    one-correction | 18 | no | slightly slower
    notes: brief pointed at sibling pagination in `/invoices`; one
    off-by-one corrected; agent added a missing integration test.

 2. 2026-10-09 · investigate occasional 500s on `POST /refunds`
    multi-correction | 42 | yes (hotfix 2026-10-11) | slightly slower
    notes: couldn't reproduce locally; briefed agent to "investigate
    and fix"; three agent runs, each a different plausible fix; merged
    the third because "it looked right"; 500s continued, hotfix later
    identified a race in the idempotency check.

 3. 2026-10-15 · rename internal helper `apply_fee` → `apply_charge`
    across 8 call sites in `billing/`
    one-pass | 6 | no | slightly faster
    notes: sibling rename pattern already documented; agent landed in
    one shot. (Could have been IDE rename refactor in ~2 minutes.)

 4. 2026-10-22 · add retry logic to the Stripe webhook consumer
    multi-correction | 55 | yes (quiet rework 2026-10-30) | about the same
    notes: agent used `tenacity` (first time in repo); none of the
    existing retries use it; reviewer did not flag. Rework on 10-30
    switched it back to the repo-wide `@retry` decorator pattern.

 5. 2026-10-28 · add OpenAPI docs to the five `/v2/addresses` handlers
    one-pass | 11 | no | much slower
    notes: v1 pattern pointed at; CLAUDE.md convention cited; agent
    landed in one shot across all five handlers.

 6. 2026-11-03 · refactor `PaymentMethod.serialize` to use the new
    shared base serializer
    one-correction | 24 | no | slightly slower
    notes: brief pointed at the base serializer and two already-ported
    peers; one small fix on a nullable field.

 7. 2026-11-11 · fix flaky `test_webhook_signature_verifier`
    switched | 30 (agent) + 20 (hands-on) | no | much faster
    notes: agent produced three plausible-but-wrong fixes; abandoned
    after the third; typed the fix in 20 minutes once I read the
    actual HMAC spec. Added a note to CLAUDE.md: "HMAC comparison
    uses `hmac.compare_digest`, never `==`."

 8. 2026-11-19 · investigate why a specific tenant's reports are
    missing the `created_at` column
    multi-correction | 38 | yes (reopened 2026-11-27) | slightly slower
    notes: couldn't repro; briefed "investigate the reports
    generator"; agent proposed adding the column to the serializer;
    merged; reopened because the actual issue was a feature-flag
    filter in the tenant-specific middleware the agent never read.

 9. 2026-12-02 · add a `--dry-run` flag to the `payments reconcile`
    CLI command
    one-pass | 9 | no | slightly slower
    notes: pattern from `payments refund --dry-run`; agent landed
    clean; I would have typed it in ~12 minutes.

10. 2026-12-09 · add retry logic to the PayPal webhook consumer
    one-correction | 20 | no | slightly slower
    notes: agent used the repo-wide `@retry` decorator this time;
    one small fix on the max-retries constant. (See task 4.)
```

Read the whole scorecard once end to end before you begin. It will *feel* like a reasonable quarter — mixed rework labels, honest counterfactual scores, a couple of reopens. Chapter 05's whole point is that the specifics matter more than the aggregate, and the supplied scorecard encodes several of the chapters' exact failure patterns in the per-row notes.

## Steps

### Step 1 — Verify every row against the chapter-05 metric definitions (10 min)

Chapter 05 §"The four metrics" gives exact definitions for each column. For each of the ten rows, write one line in `lab-02-critique.md`: either `all four columns consistent with ch-05` or `mis-scored: <column> — <one-sentence reason>`.

Points to check:

- `rework` labels (`one-pass` / `one-correction` / `multi-correction` / `switched` / `reverted`) match the per-row narrative in the notes. Chapter 05 is explicit that *"If a task fits two labels ambiguously, pick the one closer to the harder label"* — a row with a note that reads like multiple corrections but a `one-correction` label is mis-scored down.
- `review_min` is *focused* review minutes, not wall-clock. A row that says "quick glance, merged" with a review_min of 2 is plausible; a row with a 42-minute multi-correction investigation and a review_min of 5 is not.
- `reopened` is a two-week window. A row that merged on 2026-10-04 and was clean two weeks later scores `no`; a row that merged on 2026-12-09 is still inside the window as of the quarter's end — the column should read `too-early`, not `no`.
- `counterfactual` scores against the version of the author who had the same context going in. Chapter 05 §"The honest counterfactual" warns about *pro-agent bias* ("I didn't just get the diff, I learned to brief better") and *anti-agent bias* ("I could have typed it in five minutes, after you'd done the thinking").

Keep this step mechanical. Do not propose fixes yet.

**Checkpoint:** Expect at least two rows to flag a mis-scoring. Row 10 is the clearest `reopened` miss — it was merged on 2026-12-09 and the window is still open; `no` is not defensible yet, `too-early` is. Row 2 is a `rework` under-count candidate (three agent runs reads as `multi-correction`, which is what the row has; the subtler flag is that the row *merged* a diff that later hotfixed — the chapter-03 anti-pattern-2 reading of this row shows up in step 2, not here). Row 5 is a `counterfactual` candidate — `much slower` on a five-handler OpenAPI task where the agent landed in one shot and the pattern was already documented is plausible, but ask whether "much slower" is the right end of the scale or whether anti-agent deflation is in play (chapter 05 §"The honest counterfactual" warning).

### Step 2 — Flag the two chapter-03 anti-patterns per row (10 min)

Chapter 03 names the two patterns:

- **Anti-pattern 1 — delegating the thing you don't understand** (two unknowns: *does this change solve the problem* and *does the problem need the shape of solution the agent picked*). Cues: hedged-language brief ("investigate," "handle correctly"); you can't state the root cause in one sentence; you accepted the diff before you could explain, from memory, why the old code was wrong.
- **Anti-pattern 2 — accepting the diff because reviewing it is tedious** (sunk-cost rework). Cues: "it's fine, I'll fix it later" without being able to name what's fine; the 20% you accepted is a bug you'll eventually pay for; merged under time pressure, not capability.

For each row, write one line: `no anti-pattern`, `anti-pattern 1`, `anti-pattern 2`, or `both`. Name the specific cue from the row text that triggered the flag. §"How these two anti-patterns fit with the four loops" also gives the diagnostic from the rubric side: anti-pattern 1 shows up as high rework on a single task; anti-pattern 2 shows up as reopened `yes` on a merged task.

**Checkpoint:** At least two rows should flag an anti-pattern. Row 2 is anti-pattern 1 in canonical form — hedged brief ("investigate and fix"), three plausible-but-different diffs, merged "because it looked right" without naming a root cause; also anti-pattern 2 because the merge happened under the sunk-cost of two prior corrections. Row 4 is anti-pattern 2 with a chapter-06 angle (the `tenacity`-not-`@retry` miss is exactly the kind of lesson that belongs in CLAUDE.md after it fires once, caught on reopen two weeks later). Row 8 is anti-pattern 1 — the agent never read the tenant-specific middleware, so the first unknown ("where does the filter live?") wasn't resolved before the second unknown ("what shape should the fix be?") was delegated. If you flagged row 1 or row 5 as anti-pattern 2, reread chapter 03 — a clean one-pass with a one-correction tail on a well-pointed brief is not the sunk-cost shape.

### Step 3 — Read the three cross-row patterns from chapter 05 (5 min)

Chapter 05 §"What the four look like together" gives three example patterns an author would surface from fifty rows. The ten rows here are enough to see smaller versions of the same shapes. In `lab-02-critique.md`, write one line per pattern you can defend from the specific rows:

- A `one-pass` vs. `multi-correction` pattern by task *type*. Example: "4/4 of the CRUD-shaped tasks (1, 3, 5, 6, 9) landed `one-pass` or `one-correction`; 2/2 of the investigate-shaped tasks (2, 8) landed `multi-correction` and reopened." Name the specific rows; do not aggregate into percentages.
- A `review_min` pattern vs. counterfactual. Example: "The two rows with review_min > 35 (2, 4) both had the author's counterfactual within one step of `about the same` — the chapter-02 shape-3 line (`If review time on a task shape is trending above estimated hands-on time, that shape is a candidate to stop delegating`) fires on both."
- A `reopened` pattern vs. counterfactual. Example: "2/3 of the reopened rows (2, 8) scored `slightly slower` on counterfactual — the chapter-05 §'What the four look like together' third pattern (`defect-reopen rate is 10% overall but 30% on tasks where my counterfactual was slightly slower`) fires at this scale too."

Keep each line to one sentence citing specific row numbers. If a pattern doesn't hold in this scorecard, write `pattern not visible in 10 rows` rather than inventing one.

**Checkpoint:** All three patterns should be defensible from the specific rows in the scorecard. If you cannot find at least two, reread §"What the four look like together" and reread the scorecard — the specific comparisons are available in the ten rows (investigate-shape rows vs. CRUD-shape rows; long-review-time rows vs. counterfactual; reopened rows vs. counterfactual).

### Step 4 — Route each recurring friction to a chapter-06 layer (15 min)

Chapter 06 §"The feedback loop" gives the lesson-to-layer table verbatim; §"Which layer, when?" gives the default routing (once-off → don't capture; twice → brief Constraint; always → repo rules; multi-step repeat → skill/slash command; missed in review → checklist item).

From the scorecard, pull three recurring frictions — chapter 06 §"A quarterly recalibration" says *"pick three recurring frictions. Not the big ones — the small, boring ones that showed up five times."* Three is the right number here even though the scorecard is only ten rows deep. For each friction, write in `lab-02-critique.md`:

- The friction, in one sentence, citing the row numbers it showed up in.
- The chapter-06 layer where the fix belongs, by name.
- The one-line edit you would make to that layer.

Use the chapter's exact layer names:

- **don't capture yet** — happened once and the fix is easy; wait for the second occurrence.
- **brief Constraint** — twice, could apply to the next similar task; one-line edit to your brief template.
- **CLAUDE.md / repo rules** — would apply to any task in this repo; survives across tasks and sessions.
- **skill or slash command** — a multi-step action you keep asking for verbatim; one-shot invocation is cheaper than five-line brief fragments.
- **review checklist** — a defect you keep missing in review; a line item that fires every time.

Chapter 06's anti-pattern is capturing everything at the CLAUDE.md layer "just in case" — a CLAUDE.md with a hundred rules nobody reads is worse than one with ten rules the agent follows. Prune as aggressively as you add. If you catch yourself writing "add to CLAUDE.md" for every friction, revisit.

**Checkpoint:** The three frictions should be *different* kinds — different layer destinations, not three CLAUDE.md edits. Expected routing:

- Investigate-shaped tasks (rows 2 and 8) brief as "investigate X" and under-perform; this is a **brief template** or **CLAUDE.md** edit depending on whether you'd want the rule to fire on every investigate-shape task across every repo. A reasonable one-line brief-template addition is a Constraints clause: "If the brief is an investigation, the first turn is a root-cause claim, not a diff." A more aggressive CLAUDE.md edit says the same thing at the repo level.
- The `tenacity`-not-`@retry` miss (row 4, caught on row 10) is **CLAUDE.md** — a one-line repo rule ("Use the repo-wide `@retry` decorator; do not introduce `tenacity`") stops the same lesson from repeating. Row 7's HMAC note is already a CLAUDE.md edit the author made; that's the pattern.
- The IDE-rename shape-1 miss (row 3) is **don't capture yet** — one occurrence, the fix is obvious (use the IDE rename refactor); chapter 06 §"Which layer, when?" is explicit that one incident is noise.

If you routed row 3 to CLAUDE.md ("always prefer IDE rename refactor over agent"), reread §"Which layer, when?" — a one-time friction with an obvious fix does not belong in repo rules; it belongs in your head until the second occurrence. If you did not route rows 2 and 8 to the same layer, re-examine — they are the same anti-pattern-1 shape, firing twice, which is exactly the chapter 06 §"If it happened twice" cue.

### Step 5 — Run the chapter-05 three-question defensibility test on the scorecard (5 min)

Chapter 05 §"Defending the rubric" names three questions a skeptical colleague would ask:

1. **How did you score this task?** — the author can point at the chapter-05 definitions and explain the specific label.
2. **Why that definition?** — the author can name the failure mode or anti-pattern the metric is measuring.
3. **What did you do differently this quarter based on the record?** — the author can name at least one concrete habit change. *If you can't, the rubric is observational, not actionable.*

For each question, write a one-sentence verdict on whether the supplied scorecard would survive it: **passes** / **thin** / **fails**. Cite the specific rows or notes that justify each verdict.

**Checkpoint:** Expect question 1 to pass (the per-row notes are specific enough to re-score); question 2 to be thin (the metrics are consistent with chapter-05 definitions but the author doesn't tie them to anti-patterns in the notes); question 3 to **fail** — the only visible habit change in the ten rows is the CLAUDE.md HMAC note in row 7. The two anti-pattern-1 reopens (rows 2, 8) and the `tenacity` miss (row 4 → row 10) did not produce a visible layer edit. Chapter 05 §"Defending the rubric" is explicit that the third question is where the habit has to live; failing it is exactly the "observational not actionable" shape the chapter names.

## Step 6 — Compare against the worked critique (5 min)

Open the "Worked critique" section below only after step 5. Compare row by row and pattern by pattern.

For any disagreement, decide — *before* changing your critique — whether yours is a defensible judgement call or whether you misapplied a rule. Rows 2, 4, and 8 are the three worth most of your attention; each anchors one of the chapter-03 anti-patterns or the chapter-06 layer-routing move.

## Worked critique

Do not read this until you have finished step 5.

### Row-level mis-scoring

- **Row 10 — `reopened: no`.** Mis-scored. Merged on 2026-12-09; the quarter ends 2026-12-31. The two-week window closes 2026-12-23. The correct label is `too-early`, with a note to fill it in at quarter-close. Chapter 05 §"Scoring the defect-reopen column" (exercise 02) is explicit on the window.
- **Row 5 — `counterfactual: much slower`.** Judgement-call, borderline anti-agent bias. The task was a documented pattern across five identical handlers; the agent landed `one-pass` with review in 11 minutes. "Much slower" implies the author would have taken a fraction of the agent's time *after* counting the thinking — unlikely across five handlers. `slightly slower` is more defensible, unless the author's documentation-writing speed is genuinely 3× the agent's.
- Other rows: columns are consistent with chapter-05 definitions.

### Anti-pattern flags

- **Row 2 — anti-pattern 1 and anti-pattern 2.** The brief "investigate and fix" is the exact hedged-language cue from chapter 03 §"Anti-pattern 1: Delegating the thing you don't understand". Three plausible-but-different diffs is the chapter-03 cue *"You asked the agent the same question three different ways and gotten three different plausible answers — a signal that the answer isn't in the training data or the context"* (chapter 04 §"Switch 3" version; chapter 03 §"Anti-pattern 1" has the matching cue). Merging the third "because it looked right" is anti-pattern 2 in canonical form — "about to merge and you catch yourself thinking 'it's fine' without being able to name what's fine about it." Reopen two days later is the chapter-05 defect-reopen signal confirming the pattern.
- **Row 4 — anti-pattern 2.** Not the "I'll fix it later" shape, but the *compounding version*: the diff was accepted at 100% functional, but the convention miss (`tenacity` not `@retry`) was ignored because catching it would have meant another correction round. Chapter 03 §"The compounding version" is explicit: *"If someone handed you a diff from an unknown source that was 80% right, you would not merge it. The source of the diff should not change the bar."* The author merged a diff from a known source with a known convention miss; the source lowered the bar.
- **Row 8 — anti-pattern 1.** "Investigate the reports generator" with no root cause named is the same hedged-brief shape as row 2. The second unknown ("what shape should the fix be?") was delegated before the first ("where does the filter live?") was resolved. The reopen (2026-11-27) is the chapter-05 signal; the actual cause lived in middleware the agent never read because the brief didn't name it.
- **Row 7 — not an anti-pattern, a successful switch.** The row is a canonical chapter-04 §"Switch 1: Abandon the agent, take the keyboard" — three corrections on the same point, abandon, finish hands-on in 20 minutes, add the HMAC note to CLAUDE.md. The row models the successful version of what rows 2 and 8 should have done.
- **Rows 1, 3, 5, 6, 9, 10 — no anti-pattern.** Clean delegations with honest scores. Row 3 is a shape-1 miss (IDE rename refactor), but the chapter-02 shape miss is a routing failure at start-of-task, not a chapter-03 anti-pattern during the run.

### Cross-row patterns

- **Shape-based `rework` pattern.** 4/5 of the CRUD-shaped and documentation-shaped tasks (1, 3, 5, 6, 9) landed `one-pass` or `one-correction`; 2/2 of the investigate-shaped tasks (2, 8) landed `multi-correction` and reopened. The chapter 05 §"What the four look like together" first example pattern fires at this scale: *"My `one-pass` rate on CRUD tasks is 80%; on data-pipeline tasks it's 20% — a signal to change how you brief data-pipeline tasks, or to stop delegating them until the context pack improves."* The data-pipeline analogue here is the investigate-shape — a signal to change how investigations are briefed or to escalate the investigation step before any agent run.
- **`review_min` vs. counterfactual.** Rows 2 (42 min / slightly slower) and 4 (55 min / about the same) are the two rows with review_min comfortably above a reasonable hands-on estimate for the same change. Both are rows where the counterfactual is at or near "about the same" — i.e., the author got nothing for the extra review time. This is the chapter-02 §"A sharper test" signal visible in the rubric: on tasks where review_min > hands-on estimate, delegation is paying negative; the shape is a candidate to stop delegating.
- **`reopened` vs. counterfactual.** 2/3 of the reopened rows (2, 4, 8; counterfactual `slightly slower` / `about the same` / `slightly slower`) are in the "agent just barely won or tied" band. Chapter 05 §"What the four look like together" third pattern is this exactly: *"Defect-reopen rate is 10% overall but 30% on tasks where my counterfactual was slightly slower — a signal that the tasks where the agent 'just barely won' are also the tasks where I was over-approving under sunk-cost pressure."* The pattern is visible at ten rows; it would be sharper at fifty.

### Chapter-06 layer routing

Three recurring frictions in the scorecard and the layer each belongs in:

- **Investigate-shaped briefs under-perform (rows 2, 8).** Twice — the chapter 06 §"Which layer, when?" cue for a **brief Constraint** on the next investigation-shaped task. One-line edit to the brief template: `If the task is "investigate X", the first turn is a one-sentence root-cause claim with the evidence that supports it; do not propose a diff until the author has signed off on the root cause.` This encodes chapter-03 anti-pattern 1's "separate the two unknowns" fix at the brief layer. If this fires three more times, promote to CLAUDE.md as a repo-level rule.
- **Retry-library convention drift (row 4, corrected on row 10 via a small fix).** The miss cost a quiet rework two weeks after the merge; the correction was a reviewer catch, not a repo rule. One-line **CLAUDE.md** edit: `Retries: use the repo-wide @retry decorator from utils.retry. Do not introduce tenacity, backoff, or other retry libraries.` A repo-level rule because it applies to every task that touches retry logic; the brief-template layer is too narrow and the reviewer-checklist layer catches it only on the next PR, not before it's written.
- **Row 3's IDE-rename shape-1 miss.** Once. **Don't capture yet.** One incident is noise; the fix (use the IDE's rename refactor at 8 call sites) is obvious. If a second shape-1-briefed-instead-of-typed row shows up, escalate to a brief Constraint ("If the fan-out is under ~30 sites and the IDE refactor covers it, prefer the IDE"); if it keeps happening, the lesson is probably that the author's autocomplete / IDE habit is weak, which is a chapter-01 weighting problem, not a repo-rules problem.

Three frictions, three different layers. Chapter 06's anti-pattern — "capturing everything at the CLAUDE.md layer just in case" — doesn't fire in this routing. If your routing put all three in CLAUDE.md, re-read §"Which layer, when?" and reconsider.

### Defensibility verdicts

- **Q1 — "how did you score this task?"** — **passes.** Per-row notes are specific enough that a reviewer can recompute each column. Row 10's `reopened` is an exception (mis-scored, not un-scorable).
- **Q2 — "why that definition?"** — **thin.** The columns match chapter-05 definitions, but the author's notes don't explicitly tie the metrics to anti-patterns (no note reads "this is anti-pattern 2 firing"). A reviewer could derive the connection from the rows; the author hasn't.
- **Q3 — "what did you do differently this quarter based on the record?"** — **fails.** One habit change is visible in the ten rows (row 7's HMAC addition to CLAUDE.md). Rows 2, 4, and 8 each generated a lesson that did not land in a layer. Chapter 05 §"Defending the rubric" is explicit: *"If [the third question] is weak … the output of this module isn't the rubric; it's the **habit of looking at it**."* The author has the rubric; the habit of acting on it is not yet wired.

## Expected output

A `lab-02-critique.md` file with:

- A per-row consistency check (ten lines: `all four columns consistent with ch-05` or `mis-scored: ...`).
- A per-row anti-pattern flag with the triggering cue cited.
- Three cross-row patterns from chapter 05 §"What the four look like together", each citing specific rows.
- Three chapter-06 layer-routing prescriptions, each with a different layer and a one-line edit.
- A three-verdict defensibility check (`passes` / `thin` / `fails`) on the whole scorecard.

Keep the whole file under two pages. The critique's compactness is the point — you are proving that the rubric check can be applied quickly and produces concrete layer edits, not writing a quarterly review document.

## Final checkpoint

Answer at the bottom of `lab-02-critique.md`:

1. Which row would you most want to re-score, and what single sentence from chapter 05 decides it? (Expect row 10 — the `reopened` two-week window — or row 5 — the anti-agent `counterfactual` deflation.)
2. Rows 2 and 8 fire the same anti-pattern. Name the chapter-03 cue that both rows match, and the one-line brief-template edit (from your step-4 routing) that would prevent the next instance. (Expect: the hedged-language "investigate" cue from §"Anti-pattern 1" and the "first turn is a one-sentence root-cause claim" brief Constraint.)
3. The scorecard fails chapter 05's third defensibility question. Name the single row that *does* show a habit change surviving into a layer, and the chapter-06 layer that received it. (Expect: row 7's CLAUDE.md HMAC note; the layer is **CLAUDE.md / repo rules**.)

If you can answer all three without reopening the chapters, the scorecard-reading reflex is wiring. If you had to reopen, reread chapter 03 §"Anti-pattern 1", chapter 05 §"Defending the rubric", and chapter 06 §"Which layer, when?" — those are the three sections every finding in this lab turns on.

## Why this works

Rubric scorecards accumulate honest data faster than they accumulate honest *action*. The three-question defensibility check from chapter 05 is simple in isolation; the skill is applying it to a quarter of rows without being charitable about the author's omissions. The two anti-patterns from chapter 03 are easy to describe and hard to see in your own scorecard; a supplied scorecard — where the "author" is not you, so the sunk-cost of defending the choices isn't yours — is the sparring ground that builds the diagnostic eye. The chapter-06 layer-routing move is the one that turns the quarterly review from a reading exercise into a habit change; practising it on supplied frictions is how you avoid the "capture everything in CLAUDE.md just in case" failure the chapter names. By the time your own next-quarter scorecard arrives, the three-question check, the two anti-pattern flags, and the layer-routing table are wiring; you are spending your energy on *which* layer to edit, not on *whether* the rubric is telling you to edit one.
