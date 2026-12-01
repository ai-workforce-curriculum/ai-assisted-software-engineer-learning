# 05 — Handling Fan-Out: Re-Plan, Don't Let the Agent Descend

The plan from chapter 04 is a design artifact; real work does not respect design artifacts. Partway through a stage, the agent will surface work the plan didn't know about: "I also need to update the clients/ package, there are seven call sites there." That moment — **fan-out** — is a decision point, not a nuisance. How you handle it determines whether the plan stays reviewable or quietly collapses back into one long run.

## Why this matters

The agent's instinct, at a fan-out moment, is to descend: notice the new sub-task, open it, start editing files it was not briefed to touch, and continue. From the agent's perspective, this is helpfulness. From the plan's perspective, it is the beginning of the exact failure chapters 01–04 were designed to prevent — the task is suddenly longer than the stage's horizon, touches surfaces the Done section doesn't cover, and ends in a diff nobody planned to review.

The move is not to let the agent descend. The move is to **stop the run, write down what was surfaced, re-plan the remaining stages, and continue**. This chapter is about recognising the moment and executing the move cleanly.

## What fan-out looks like

Fan-out comes in two shapes, and the response is slightly different for each.

### Shape A: the "oh and also" discovery

Mid-run, the agent — or you watching it — realises the stage needs something that wasn't in the brief:

- "Updating the serializer field also requires updating the OpenAPI schema generator in a separate module."
- "The test fixture doesn't have the new column, so eighteen other tests fail; need to decide how to backfill the fixture."
- "The helper function I was going to reuse actually doesn't handle the new case; it needs a small refactor first."

The scope of this stage was wrong. Either the Context package missed a file, the invariant was broader than you drew, or the sub-task really is new work.

### Shape B: the "while I was in there" discovery

Mid-run, the agent notices adjacent problems: a flaky test it fixed on the way through, a deprecated API it quietly upgraded, a lint warning it tidied. From a distance each item looks defensible; together they are scope creep (mod-001 chapter 04's third failure mode), and they expand the diff past what the plan said this stage would do.

The scope of this stage was *right*; the agent took liberties. The response is to revert the liberties and keep the planned scope.

Distinguishing the two matters. Shape A is a plan problem; the plan has to change. Shape B is a discipline problem; the plan is fine and the diff needs to shrink.

## The re-plan move, step by step

When shape A fires — a real sub-task, not just incidental cleanup — take the following moves in order. Don't skip to "let the agent keep going." Don't skip to "ship it, we'll fix later."

### Step 1 — stop the run

The agent is in the middle of a run that no longer matches the brief. Interrupt it. Saving half of a drifted run is a cost center, not an asset; let the agent finish an action it has started, but do not approve any further planning on its part.

What "stop" means in practice depends on your tool: cancel the current turn, close the session, or (for background agents) mark the task as stopped. The specific mechanic doesn't matter; the discipline is to not continue.

### Step 2 — write down what was surfaced

In the plan file, add a short note at the surfaced stage: what the agent found, how big it looks, and where the newly-touched surface lives. Three to five lines. This is the only durable artifact from the interrupted run; everything else can be discarded.

Example:

> **Stage 3 re-plan note (surfaced during run of 2026-11-14):** The serializer change also requires an update to `openapi/gen.py` and the generated client under `clients/python/`. The client is auto-generated from the OpenAPI spec but was last regenerated in 2026-04; the plan assumed the client was in sync. ~40 call sites use the renamed field across two downstream services.

That note is the pivot from "one stage" to "three stages": the original rename stage, a new client-regeneration stage, and a new downstream-migration stage.

### Step 3 — revert the drifted work

If the agent changed files beyond the stage's planned scope, revert those changes. Keep only the work that was on-plan. The temptation to "salvage" an off-plan diff is strong; resist it. A salvaged drifted diff is a brief whose scope silently expanded, which is the worst version of the chapter-04 "silent plan mutation" failure.

If the on-plan work was never finished (because the agent spent the run drifting), revert the whole stage and plan to re-run it after the plan update.

### Step 4 — re-plan the remaining stages

Open the plan file. The surfaced work becomes one or more new stages. Choose the cut from chapter 03 that fits (by subsystem, layer, or invariant). Insert the new stages in the right place in the dependency order. For each new stage, write the full five fields from chapter 04 (name, invariant, precondition, brief, Done artifact).

Three questions to check against:

- **Is each new stage one agent run inside the reliable horizon?** If not, cut it smaller.
- **Does the chain still end at the task-wide acceptance bar?** If the new stages don't advance toward it, you are solving a different problem; push the new work to a separate plan.
- **Did any already-merged stage get retroactively invalidated?** Sometimes the new information reveals a prior stage was wrong. If so, say so in the plan and add a corrective stage. Do not retroactively edit the Done artifacts of a merged stage.

Commit the plan update. The commit message is the explanation: "re-plan stage 3+ after fan-out in OpenAPI client. Added stages 3a (regen client), 3b (migrate downstream services)." Future-you reading the git log will thank present-you.

### Step 5 — re-brief and resume

Start the (possibly new) current stage fresh, with the updated brief. Do not resume the drifted run; the agent's context is now confused. A fresh session with a clean brief is cheaper than steering a confused one.

## When shape B fires: the drive-by-cleanup response

Shape B — the agent quietly picked up adjacent work — is a separate failure mode and the response is faster.

- **Revert the drive-by changes.** They are scope creep. If they're individually right and genuinely want doing, they are candidate briefs for later. Add a one-line note at the bottom of the plan file: "noticed during stage 2 run: the lint warning in `utils/helpers.py:88` is worth a separate brief."
- **Strengthen the stage's non-goals.** If the agent is drifting into a specific adjacent area, write a Non-goals line that explicitly forbids it, for both this stage's re-run and future stages' briefs.
- **Resume or re-run.** If the on-plan work is complete and only the drive-by work needs removing, you can accept the trimmed diff. If the drive-by work was entangled with the on-plan work, re-run the stage with the strengthened brief.

If shape B is firing repeatedly — three drive-bys across three stages — the plan has a Non-goals gap and the fix is at the plan level, not the stage level. Write the Non-goals bullet into the task-wide section so every stage inherits it.

## A worked example: a surprise sub-task during a repo-wide rename

Say the plan is the User.name → User.full_name rename from chapter 01, cut into five stages: `add-alias`, `migrate-api`, `migrate-templates`, `migrate-emailer`, `remove-alias`.

Partway through `migrate-api`, the agent reports:

> The API serializer uses `User.name` via `getattr(user, user_attr_name)` where `user_attr_name` is a string loaded from a config file. There's a `config/user_display.yaml` with ten more entries doing the same pattern. I can update all eleven or I can leave the rest alone.

This is shape A. The plan assumed the API change was one serializer file; the real surface is eleven config-driven lookups. A one-run attempt to "just handle them" would turn stage 2 into a stage with blast radius the plan did not draw.

The moves:

1. **Stop.** Don't let the agent proceed to "update all eleven."
2. **Note:** "Stage 2 re-plan note: `config/user_display.yaml` drives eleven attribute lookups via `getattr`. Each is a fresh call site for `User.name` the rename plan did not list."
3. **Revert** any changes the agent made to the ten lookups outside the serializer file — keep only the serializer change if it was complete, else revert the whole stage.
4. **Re-plan:** split `migrate-api` into `migrate-api-serializer` (one file, direct reference) and `migrate-api-config-lookups` (the eleven config-driven ones, which are a review-friendly batch because they share a lookup pattern). Also add a plan-wide Non-goals bullet: "no edits to call sites outside this stage's listed files."
5. **Re-brief** the new stage 2a with its narrowed scope and resume.

The plan is now six stages instead of five, and each stage still fits inside a reliable-horizon agent run. More importantly, the review surface is still small per-stage; the alternative — the agent descending into all eleven config lookups mid-run — would have produced a diff whose only honest review would have been "I'll trust it," which is not a review.

## Why not "just let the agent handle it"

Three reasons, each of which has already appeared in this module and is worth naming once more in context.

- **The horizon (chapter 02).** An agent that fans out mid-run is extending the task past its briefed scope and almost certainly past its reliable horizon. Compounding per-step errors become the dominant failure mode.
- **The review bar (chapter 03).** A fanned-out stage ships a diff whose shape the plan did not predict. The reviewer has nothing to compare it against; the "did this stage establish its invariant?" question has no answer, because the stage's invariant was blurred.
- **The audit trail (chapter 04).** A plan whose stages silently expanded on-the-fly is a plan with no history. Future-you cannot see why stage 3 touched eleven files instead of one; present-you cannot explain it to the reviewer. The replan commit is the audit trail.

## Signs you are not actually re-planning

Three patterns to recognise in your own work. Each is the kind of self-deception the exercise in `exercises/exercise-03-exercise-03-fan-out-replan.md` is designed to expose.

- **"I'll just let it finish this one."** One more fanned-out run becomes three, becomes the whole task-in-one-long-run that the plan was designed to prevent.
- **"I'll update the plan after."** The plan updated-after-the-fact is a rationalisation, not a plan. If you cannot explain, at plan-review time, why the stages are what they are, you have not re-planned; you have scribbled.
- **"It's a small enough side-trip to inline."** Maybe. If it is actually small and is truly in-scope, add it to the current stage's brief and re-run. If it is small but *not* in-scope, note it and skip. The anti-pattern is calling something "a small side-trip" when it was really a new stage you did not want to write.

## The habit this module compounds

The move in this chapter — see fan-out, stop, note, revert, re-plan, re-brief — is the single hardest habit in this module, because it requires turning down an output that looks like progress. Each time you do it well, three things improve: the plan gets more accurate, the briefs get sharper, and your sense of the agent's reliable horizon gets calibrated. Each time you do it badly, the next plan is worse than this one, because the cost of fan-out stays hidden.

The exercise and lab for this chapter are the cheapest place to practise. Do them on a task where the fan-out is cheap to revert and the stakes are low. The muscle you're building shows up on the real task six months from now, where the stakes are not low.

## Summary

- Fan-out mid-run comes in two shapes: a real sub-task the plan missed (shape A), and drive-by cleanup the agent took on uninvited (shape B).
- Shape A: stop, note, revert, re-plan the remaining stages, re-brief, resume. Do not let the agent descend.
- Shape B: revert the drive-by work, strengthen the non-goals, resume or re-run the stage.
- Re-planning is a commit to the plan file, not a mental note. The plan's history is part of the deliverable.
- The three self-deceptions — "just let it finish," "update the plan after," "small enough side-trip" — are how the chapter-04 discipline quietly dies. Name them in yourself; that's how they stop winning.
