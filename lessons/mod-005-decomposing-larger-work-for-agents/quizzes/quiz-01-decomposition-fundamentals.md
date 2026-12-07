# Quiz 01 — Decomposition Fundamentals

> **Module:** mod-005-decomposing-larger-work-for-agents · **Chapters covered:** 01–06 · **Questions:** 11 · **Format:** single-best-answer multiple choice

Each question has exactly one best answer. The goal is to test *understanding* of what each chapter teaches, not recall of wording — most questions give you a short scenario and ask you to apply the chapter's rule.

Use this as a self-check before you start the module's exercises. If you miss more than two questions, reread the chapter named in the explanation under each answer before continuing.

---

## 1. Diagnosing a task before you brief it

You are about to brief an agent on "Rename the `tenant_id` column everywhere." A `grep` for `tenant_id` returns results in the models, the API serializers, a handful of templates, two generated SDK clients, and three test files. A teammate asked to list the affected files from memory gives you a different list than your grep did. You can describe the end state in one sentence, but one acceptance-criterion bullet keeps coming out as "and anything else that depends on `tenant_id`." According to chapter 01, how should you respond?

A. Write a longer, more careful six-part brief that pays extra attention to the Context package, then run it as one task.
B. Stop writing a brief. At least two of the four signals (unbounded blast radius and probably multi-session memory) are firing — you are writing a staged plan, not a brief.
C. Split the brief into a scaffolding stage ("add new column") and a logic stage ("migrate callers"), which is the chapter 03 shape for renames.
D. Keep the single brief but mark the task as "investigation first," since chapter 01's unknown-unknowns signal is the real issue.

## 2. The triage test at the border

You applied chapter 01's four-question triage test to a candidate task. You answered yes to three questions but no to one: "Could a single agent session hold the full state the task depends on, without re-reading the repo?" Chapter 01 gives a specific recommendation for exactly this case — one "no," three "yeses." What is it?

A. Write a plan with two to three stages, because any "no" means decomposition.
B. Write the mod-002 six-part brief and pay extra attention to the section that answers the "no," then run it as a single task.
C. Abandon the task and pick something smaller — the triage test is pass/fail at four yeses.
D. Delegate to a higher-reliability model; any "no" is a horizon problem (chapter 02), not a decomposition problem.

## 3. What the METR curve is actually saying

Chapter 02 describes the shape of the agent-reliability curve from the METR long-horizon paper. Which statement best captures the practical takeaway the chapter tells you to carry forward?

A. Agent success is roughly binary at a threshold — below the 50% horizon, agents succeed; above it, they fail. Plan around that threshold.
B. Success decays smoothly with task length, the per-step error rate compounds, and the 50% horizon shifts right over time — but the *shape* of the curve does not go away.
C. The 50% horizon is the single number worth memorising; the curve's shape is a technical detail that does not change how you plan.
D. The curve's slope has been getting steeper every quarter, so staged delegation is becoming more necessary, not less.

## 4. Why staging keeps winning as models improve

A teammate argues: "Next quarter's model will double the 50% horizon, so we can stop staging and just run the big tasks in one shot." According to chapter 02, what is wrong with this argument?

A. Nothing — the chapter says staging is specifically a workaround for weak models and becomes unnecessary once the horizon grows.
B. The ambition of tasks grows with the horizon, the curve's shape is the same at the new horizon as at the old, and the four stage-boundary benefits (review, deploy, fresh context, replan) have no analog inside a long one-shot run.
C. The argument is correct for migrations but wrong for refactors; chapter 02 only applies to refactors.
D. The argument is correct, but only if you also wait for the model's *vendor-claimed* capability to catch up to its benchmarked capability.

## 5. Spotting a code-generation-friendly cut

An agent proposes this decomposition of a feature that adds a new user-facing `display_name` field:

- Stage 1: add all new files (new model mixin, new validator, new serializer stub).
- Stage 2: wire them into the existing modules and add tests.

Chapter 03 names exactly this shape as a trap. Which test flags it, and what is the correct cut?

A. It passes the one-stage-only test; the trap is that stage 2 is too large. Split stage 2 into "wiring" and "tests."
B. It fails the one-stage-only test — stage 1 is dead code until stage 2 lands. The correct cut is by layer (schema → ORM → API → UI), so each stage establishes an invariant and is independently reviewable.
C. The trap is that the cut is by file type (new vs. modified). Fix it by renaming stages after the files touched, not after the invariant.
D. The cut is fine; chapter 03 only warns against test-last cuts and this plan does not defer tests.

## 6. Picking the right cut

You have three candidate tasks and need to pick the chapter 03 cut for each. Which pairing is correct?

A. (i) An audit-log feature spanning the auth, admin, and billing subsystems — **cut by layer**. (ii) Switching the session cookie from JWT to opaque tokens with existing sessions still valid — **cut by subsystem**. (iii) Adding a nullable `profile_bio` column surfaced through the ORM, API, and UI — **cut by invariant**.
B. (i) Audit-log feature across three subsystems — **cut by subsystem**. (ii) Session-cookie migration with backwards compatibility — **cut by invariant**. (iii) New column from DB up through the UI — **cut by layer**.
C. All three should use **cut by invariant**, because every cross-cutting change is ultimately a migration.
D. All three should use **cut by subsystem**, because subsystem boundaries are the most reliable review boundary.

## 7. What a stage must contain

Chapter 04 says a staged plan has five fields for each stage. One of the fields is "load-bearing" — the chapter's word — because it is what commits state to the repo so the next stage can reload from there, not from the previous run's context. Which field is it, and why?

A. **Brief** — because the next stage's agent reads the previous stage's brief to understand what happened.
B. **Done artifact** — a specific, committed thing (a test command that passes, a new file in a known location, a row in a migration log) that the next stage's brief can reference by name.
C. **Precondition** — because it is the field a reviewer checks before approving the next stage.
D. **Invariant** — because the invariant is what the plan is really about.

## 8. The plan is a commit, not a chat message

Chapter 04 is explicit about where the plan lives before stage 1 runs. Which statement matches the chapter's rule and its reasoning?

A. The plan can live in the agent's chat window during the first stage; commit it to `docs/plans/` only once the first stage has merged and you know the plan is good.
B. The plan should be committed to a markdown file in the repo *before* stage 1 runs, because a plan living only in chat is a plan nobody else can see, future-you cannot read, and whose history is not auditable.
C. The plan should be a comment in the stage 1 PR description, so it is adjacent to the first review.
D. The plan is an internal artifact — do not commit it; it should not be part of the public repo history.

## 9. The agent surfaces a sub-task mid-run

You are running stage 2 of a plan. The agent reports: "The helper I was going to reuse actually doesn't handle the new case; it needs a small refactor first. I can handle it now." Chapter 05 names two shapes of fan-out and a specific five-step move for the real-sub-task case. What is the correct response, in order?

A. Approve the helper refactor — it is incidental cleanup (shape B); the agent is saving you a round trip.
B. Stop the run, add a short note to the plan describing what was surfaced, revert any work the agent did outside the stage's planned scope, re-plan the remaining stages (inserting a new stage for the helper refactor), and re-brief the current stage with the narrowed scope. Do not let the agent descend.
C. Let the agent finish the refactor and this stage; update the plan afterwards to reflect what actually happened.
D. Cancel the whole plan and pick a different task — mid-run fan-out means the original decomposition was wrong beyond repair.

## 10. Recognising a self-deception

You interrupt a drifted run, update the plan, and re-brief. The agent's previous run produced a diff that looks roughly like changes you were going to make in the *next* stage anyway. You feel the pull to keep it rather than revert — "the work is already done." Chapter 05 names this exact pull as one of three self-deceptions. Which is it, and what is the discipline that answers it?

A. "I'll just let it finish this one" — the discipline is to interrupt before the next agent action.
B. "I'll update the plan after" — the discipline is to commit the plan update before resuming.
C. "It's a small enough side-trip to inline" — the discipline is to revert the drifted diff anyway, because the re-planned stage will produce the same files under a reviewed brief in an auditable sequence, and *that* difference is the whole point.
D. "The agent already paid the token cost" — chapter 05 says it is fine to salvage drift when the drift happens to match the next planned stage.

## 11. Writing a trustworthy checkpoint

You are writing the checkpoint note for stage 2 of a schema migration. You want to cite the stage's produced work and a decision you made about index creation. Which pair of choices best matches chapter 06's guidance on handoff artifact durability?

A. Cite the stage's changes as "see `migrations/0042_add_profile_bio.py` and the `apply_bio_default()` helper in `app/models.py`." Describe the index decision as "picked the default B-tree, see Claude session from Tuesday for reasoning."
B. Cite the stage's changes as "PR #412 (commit `abc1234`)" and describe the index decision with its reasoning inline, plus a decay date: "B-tree over the composite (tenant_id, created_at); re-evaluate at 2027-06 or when the table exceeds 50M rows, whichever comes first."
C. Dump the full agent chat transcript into the checkpoint so the next reader has everything that was considered. Trustworthiness comes from completeness.
D. Omit the citations entirely — the next stage's agent will re-read the diff anyway, and inline citations rot as the repo moves.

---

## Answer key

1. **B** — Chapter 01 §"A quick triage test" is explicit: two or more "no"s means you are writing a plan, not a brief. The grep across three-plus subsystems and the teammate's different list are the chapter's own tells for **unbounded blast radius**; "all afternoon and I'd have to take notes" is the chapter 02 heuristic for **multi-session memory**. A is the exact failure the chapter names ("writing a strong brief for a task that no single agent run can finish correctly"). C invokes chapter 03's scaffolding-and-polish anti-pattern verbatim. D misplaces the signal — the perimeter is unbounded, not the facts.

2. **B** — Chapter 01 §"A quick triage test" specifies three responses: yes to all four → one brief; **one no → scalable with a mod-002 six-part brief, paying extra attention to the section that answers the "no"**; two or more nos → a plan. A over-stages a borderline case; C contradicts the chapter's own "scalable with one brief" language; D confuses chapter 02's horizon reasoning with chapter 01's triage.

3. **B** — Chapter 02 §"The shape of the curve (not a point)" names exactly these three properties: smooth decay, per-step error accumulation, and a right-shifting but same-shape curve. A inverts the chapter's "reliability drops smoothly … not binary, not stepped." C is the specific framing the chapter argues against ("the shape of the curve is worth seeing with your own eyes … more important than the headline number"). D invents a slope change the chapter does not claim.

4. **B** — Chapter 02 §"But the model will be better next quarter" answers this argument directly: *"A senior engineer in a world of weak agents stages 5-minute increments; in a world of strong agents she stages 2-hour increments. Same move, different granularity."* The failure mode the chapter flags is "deciding, because the horizon doubled, that staging is no longer needed and running a 16-hour task in one shot." Chapter 04's §"What the stage boundary buys you" names the four benefits — review, deploy, fresh context, replan — that no long one-shot preserves. A contradicts the chapter's thesis. C invents a refactor-vs-migration distinction the chapter doesn't draw. D misreads §"A note on measurement vs. claim," which is about not planning against vendor demos, not about waiting for them to catch up.

5. **B** — Chapter 03 §"Code-generation-friendly cuts (the trap)" names "Stage 1: all the new files. Stage 2: wire them up." as the first example of this trap. The chapter's one-stage-only test asks "if I accept this stage and nothing else, is the system in a valid, review-passing state?" — stage 1's dead code fails it. The correct cut for a cross-cutting feature with per-layer deploy safety is **by layer** (chapter 03 cut 2, worked through for exactly a `display_name` field). A keeps the bad shape; C treats the real problem (reviewability) as a naming problem; D is wrong about the chapter's scope — the four anti-patterns include scaffolding-and-polish, which is exactly this cut.

6. **B** — Chapter 03 §"How to pick which cut" gives the selector: owners → **by subsystem**; deploy/rollback boundaries → **by layer**; migration/refactor → **by invariant**. The audit-log feature spans subsystems with distinct owners (cut 1's worked example). The session-cookie migration preserves an invariant (existing sessions still valid) through dual-support stages (cut 3's shape). The `profile_bio` field is a classic cross-layer feature where per-layer rollback matters (cut 2's worked example). A permutes the pairings incorrectly; C and D collapse the three-cut selector the chapter explicitly builds.

7. **B** — Chapter 04 §"The stage list" uses the word "load-bearing" for exactly the Done artifact: *"The Done artifact is load-bearing. It is the thing that commits state to the repo so the next stage can reload it from there. Vague Done artifacts … create the same problem as vague Done sections in a single brief: no shared bar, no clean handoff."* A has the dependency backwards — the next stage's brief references the Done artifact, not the previous brief. C and D are each one of the five fields, but the chapter calls out the Done artifact as the one that carries state across the stage boundary.

8. **B** — Chapter 04 §"Two warnings" is explicit: *"Plans that live only in chat die with the chat … Commit the plan file *before* running stage 1. The first commit of a staged task is the plan."* The reasoning in §"Why this matters" and §"When the plan should change" is that the sequence of plan decisions is the second-most-valuable artifact in the module after the diffs — a silently mutated plan is almost as bad as no plan. A, C, and D each break the "committed before stage 1" rule in different ways; B is the only option that matches the chapter.

9. **B** — Chapter 05 §"Shape A: the 'oh and also' discovery" uses this scenario verbatim ("the helper function I was going to reuse actually doesn't handle the new case; it needs a small refactor first") as a shape-A example, and §"The re-plan move, step by step" gives the five-step sequence in order: stop, note, revert, re-plan, re-brief. A misclassifies shape A as shape B — a helper refactor is *new work*, not drive-by cleanup. C is the "I'll update the plan after" self-deception from §"Signs you are not actually re-planning." D is a false binary; the chapter is explicit that the plan can be amended mid-run, not abandoned.

10. **C** — Chapter 05 §"Signs you are not actually re-planning" lists three self-deceptions, and the pull to keep a drifted diff because it matches next-stage work is the "small enough side-trip to inline" shape. The §"The hardest move" paragraph in exercise 03 and the chapter's own §"Step 3 — revert the drifted work" give the discipline verbatim: *"A salvaged drifted diff is a brief whose scope silently expanded … The re-planned stage will produce the same files, under a brief that was reviewed, in a sequence that is auditable. That difference is the whole point."* A and B name real self-deceptions but describe different failures. D contradicts the chapter directly — "resist the salvage" is its explicit guidance.

11. **B** — Chapter 06 §"What makes a handoff artifact trustworthy" names three habits in order: **cite by commit, not by filename**; **cite the artifact, not the chat**; **decay-date your decisions**. B does all three. A does the opposite on all three (filename reference, chat-session citation, no decay date), and §"The anti-patterns" names those as the "stale-but-committed note" and "chat log is the handoff" failures. C is the "everything that happened" anti-pattern — chapter 06 §"What 'state' has to travel" explicitly excludes step-by-step run logs and chat transcripts. D abandons the handoff entirely, which is the "I'll remember" anti-pattern at scale.
