# Labs for mod-005-decomposing-larger-work-for-agents (Decomposing Larger Work into Agent-Sized Tasks)

Guided, hands-on practice sessions for the module. Labs are deliberate-practice drills on individual moves — they supply the artifacts (candidate tasks, a flawed plan, a messy session log) and walk you through the mechanics so you can isolate one move at a time. The module's [exercises](../exercises/) do the end-to-end work against real repos; labs are the sparring that makes the exercises land.

## Available labs

Work through them in order; each one builds a reflex that shows up again later.

- [**Lab 01 — Triage Candidate Tasks**](lab-01-triage-candidate-tasks.md) — ~30 min. Given eight candidate tasks, sort each into {one brief, one brief with care, staged plan} using chapter 01's four signals and the four-question triage test, with a chapter 02 horizon sanity check. Builds the "is this a brief or a plan?" reflex before any planning starts.
- [**Lab 02 — Critique a Staged Plan**](lab-02-critique-a-staged-plan.md) — ~45 min. Given a four-stage plan that looks reasonable but isn't, apply chapter 03's one-stage-only test to each stage, name the anti-pattern (scaffolding-and-polish, horizontal-first, …), and draft a corrected cut. Builds the "reviewer eye" on a supplied plan before you have to apply it to one you wrote.
- [**Lab 03 — Session Log to Checkpoint Note**](lab-03-session-log-to-checkpoint.md) — ~40 min. Given a messy stage-1 session transcript, extract only the state that travels — decisions, open questions, invariants, gotchas, re-entry pointers — and write the four-section checkpoint note from chapter 06. Builds the selection reflex that keeps the "chat log is the handoff" anti-pattern from winning.

## How labs relate to exercises

Labs isolate individual moves on provided artifacts; exercises do the full cycle on real input. The pairing is deliberate:

| Lab | Exercise(s) it prepares for |
| --- | --- |
| Lab 01 (triage) | Every exercise — all three assume you have already decided the task needs a plan. Lab 01 is where you practise making that call on candidates you did not pick. |
| Lab 02 (plan critique) | [Exercise 01](../exercises/exercise-01-exercise-01-split-a-repo-wide-rename.md) — write a real plan for a real rename. Lab 02 drills the review side first, so you can apply the one-stage-only test to your own draft before you commit it. |
| Lab 03 (checkpoint extraction) | [Exercise 02](../exercises/exercise-02-exercise-02-stage-a-migration.md) — stage a real migration with two merged stages, each with a committed checkpoint note. Lab 03 drills the selection move on a supplied log so the real-stage checkpoints are not written against a transcript. |

[Exercise 03](../exercises/exercise-03-exercise-03-fan-out-replan.md) — the fan-out replan drill — does not have a matching lab; the move is best practised in-the-wild, with real agent output that chooses when to fan out. Lab 02's "review a plan that doesn't hold up" reflex is the closest preparation; it is what keeps the replan from being retroactive rationalisation.

The quiz (`../quizzes/quiz-01-decomposition-fundamentals.md`) covers chapters 01–06 at the diagnostic level — which signal is firing, which cut applies, which self-deception is live. The labs then turn each diagnostic into a reflex you execute against a supplied artifact, before the exercises test the reflex on your own work.
