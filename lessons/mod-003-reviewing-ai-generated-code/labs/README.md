# Labs for mod-003-reviewing-ai-generated-code (Reviewing AI-Generated Code: Structured Pass for Hallucinations, Test-Gaming, and Drift)

Guided, hands-on practice sessions for the module. Labs are deliberate-practice drills on individual review moves — they supply the brief, diff, and agent summary so you can isolate one move at a time. The module's [exercises](../exercises/) do the end-to-end work against real inputs (diffs you produce yourself, repos you work in); labs are the sparring that makes the exercises land.

## Available labs

Work through them in order; each one builds a reflex that shows up again later.

- [**Lab 01 — Run the Four-Move Pass on a Provided Diff**](lab-01-run-the-four-move-pass-on-a-provided-diff.md) — ~45 min. Given a brief, a short AI-generated diff patch, and the agent's summary, execute all four moves from chapter 01 (read → run → confirm deps → verify against brief) and produce the four per-move artifacts plus a final review note. Builds the mechanical pass before Exercise 01 runs it against a diff you produced yourself.
- [**Lab 02 — Label and Route Defects in a Provided Diff**](lab-02-label-and-route-defects-in-a-provided-diff.md) — ~30 min. Given a diff with five seeded defects, label each by chapter-02 pattern and apply the chapter-03 routing rules to decide where the correction lives (diff, brief, or repo). Pure classification drill — no fixing, no running — isolates the taxonomy and routing instincts before Exercises 02 and 03 ask you to induce patterns deliberately.
- [**Lab 03 — Walk the Data-Flow Trust Boundaries**](lab-03-walk-the-data-flow-trust-boundaries.md) — ~30 min. Given a feature description and a diff excerpt that threads user input through an LLM to an admin dashboard and back, enumerate each trust boundary, name the OWASP category that applies (classical Top 10 and/or LLM Top 10), and record the handled/partially/unhandled verdict per boundary. Drills chapter 06 move 2 on a controlled example before Exercise 04's stack build asks you to layer this on top of the scanners.

## How labs relate to exercises

Labs isolate individual moves on provided artifacts; exercises do the full cycle on real input. The pairing is deliberate:

| Lab | Exercise it prepares for |
| --- | --- |
| Lab 01 (four-move pass on a provided diff) | [Exercise 01](../exercises/exercise-01-exercise-01-structured-review-pass.md) — baseline-vs-structured review on a diff you produced yourself, including routing and reflection. |
| Lab 02 (label-and-route five seeded defects) | [Exercise 02](../exercises/exercise-02-exercise-02-catch-the-hallucinated-api.md) and [Exercise 03](../exercises/exercise-03-exercise-03-agent-gaming-the-tests.md) — induce specific patterns in your own diffs and write the countermeasures. |
| Lab 03 (data-flow trust boundaries) | [Exercise 04](../exercises/exercise-04-exercise-04-automated-verification-stack.md) — build three of the five automated verification stack layers in a real repo; the human security move from chapter 06 is what the scanner layer still cannot replace. |

Chapter 07 (per-repo review notes) does not have a dedicated lab because the artifact is produced naturally as a side effect of the other labs and exercises — any paste-ready rejection, any brief-layer Constraint, any pattern-with-no-clean-mechanical-check from labs 01–03 becomes a candidate `REVIEW_NOTES.md` entry when you commit it into a real repo.
