# Labs for mod-006-running-multiple-agents (Running Multiple Agents on Concurrent Workstreams)

Guided, hands-on practice sessions for the module. Labs are deliberate-practice drills on individual moves — they supply the artifacts (candidate pairings, a flawed contract, a sprint log that went sideways) and walk you through the mechanics so you can isolate one move at a time. The module's [exercises](../exercises/) do the end-to-end work against real repos; labs are the sparring that makes the exercises land.

## Available labs

Work through them in order; each one builds a reflex that shows up again later.

- [**Lab 01 — Sort Candidate Pairings**](lab-01-sort-candidate-pairings.md) — ~30 min. Given eight pairings of two tasks each, sort every pairing into {parallel, parallel-with-care, sequential} using chapter 01's one-sentence test and chapter 02's shared-by-default file categories. Builds the "is this a parallel shape?" reflex before any contract is written.
- [**Lab 02 — Critique a Coordination Contract**](lab-02-critique-a-coordination-contract.md) — ~45 min. Given a coordination contract that looks complete but isn't, score each of chapter 02's four parts, attribute every gap to a chapter 04 failure mode, and draft a corrected contract from the chapter 02 template. Builds the "reviewer eye" on a supplied contract before you have to apply it to one you wrote.
- [**Lab 03 — Diagnose a Failed Sprint**](lab-03-diagnose-a-failed-sprint.md) — ~45 min. Given an end-of-sprint log and a short narrative, run the chapter 04 three-sentence self-audit (`Hit / Nearly / Did not`), name the specific contract clause that would have prevented each fired failure mode, and apply chapter 05's four-condition throughput check with the specific numbers. Builds the honest-post-mortem reflex that chapter 05's "selective remembering" warning depends on.

## How labs relate to exercises

Labs isolate individual moves on provided artifacts; exercises do the full cycle on real input. The pairing is deliberate:

| Lab | Exercise(s) it prepares for |
| --- | --- |
| Lab 01 (sort pairings) | Every exercise — all three assume you have already decided the work is parallel-shaped. Lab 01 is where you practise making that call on pairings you did not pick. |
| Lab 02 (contract critique) | [Exercise 01](../exercises/exercise-01-exercise-01-partition-by-subsystem.md) — write a real contract for a real parallel sprint. Lab 02 drills the review side first, so you can apply the four-parts check to your own draft before you spawn the first agent. [Exercise 03](../exercises/exercise-03-exercise-03-background-agent-triage.md) uses the same contract shape across background surfaces. |
| Lab 03 (sprint diagnosis) | [Exercise 01](../exercises/exercise-01-exercise-01-partition-by-subsystem.md) and [Exercise 03](../exercises/exercise-03-exercise-03-background-agent-triage.md) — each ends with a sprint log and a chapter-04 self-audit. Lab 03 drills the audit move on a supplied log so your own audits land with the specificity chapter 04 §"Spotting these on your own runs" requires. |

[Exercise 02](../exercises/exercise-02-exercise-02-two-approaches-one-decision.md) — the two-approaches-one-decision drill — does not have a matching lab; the move is best practised live, with real agent output you choose between under a rubric you wrote first. Lab 01's "name the parallel case" reflex is the closest preparation; recognising prototyping-multiple-approaches as the chapter 01 case that is on the table is how the exercise does not collapse into "whichever diff looked better."

The quiz (`../quizzes/quiz-01-concurrent-agents-fundamentals.md`) covers chapters 01–05 at the diagnostic level — which case fits, which clause is missing, which failure mode fired. The labs then turn each diagnostic into a reflex you execute against a supplied artifact, before the exercises test the reflex on your own work.
