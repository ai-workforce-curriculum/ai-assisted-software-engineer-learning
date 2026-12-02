# Quiz 01 — Brief and Spec Fundamentals

> **Module:** mod-002-writing-briefs-and-spec-driven-delegation · **Chapters covered:** 01–05 · **Questions:** 12 · **Format:** single-best-answer multiple choice

Each question has exactly one best answer. The goal is to test *understanding* of what each chapter teaches, not recall of wording — most questions give you a short scenario and ask you to apply the chapter's rule.

Use this as a self-check before you move on to mod-003. If you miss more than two questions, reread the chapter named in the explanation under each answer before continuing.

---

## 1. Renaming when you scale

Chapter 01 renames two sections of the mod-001 four-part skeleton when the task grows. Which pair is correct, and why?

A. **Context → Context package** and **Goal → Objective**, because "Objective" is a stronger verb.
B. **Context → Context package** and **Done → Acceptance criteria**, because the renames signal that a paragraph won't cover each section anymore.
C. **Constraints → Guardrails** and **Done → Deliverables**, because reviewers scan guardrails faster than constraints.
D. **Goal → Outcome** and **Done → Shippable**, because the words map more cleanly to product-management vocabulary.

## 2. Constraints vs. Boundary conditions

A brief contains the two lines below. Under which sections do they belong?

- "Don't add a new dependency."
- "An empty request body should return 400, not 500."

A. Both are Constraints — they tell the agent what it can't do.
B. Both are Boundary conditions — they describe failure cases.
C. The first is a Constraint (checked against the diff); the second is a Boundary condition (checked against the running code's behavior).
D. The first is a Non-goal; the second is an Acceptance criterion.

## 3. Collapsing back to four parts

Chapter 01 says when to *collapse* a six-part brief back into the four-part shape. Which rule is correct?

A. When the task is urgent — fewer sections means faster writing.
B. When Boundary conditions and Non-goals would each be empty or a single trivial bullet, because an empty heading trains readers to skim.
C. When the brief exceeds one screen of text, regardless of content density.
D. Never — the six-part shape is strictly better than the four-part one.

## 4. Minimum shape of a context package

Chapter 02 names three sections that every context package must have at minimum. Which trio is correct?

A. Problem statement, success metrics, open questions.
B. Architecture tour, conventions, test-runner contract.
C. Introduction, module boundaries, code of conduct.
D. Setup guide, API reference, troubleshooting log.

## 5. The maintenance signal

You just wrote `Validation across the repo uses pydantic models under app/schemas/ — see app/schemas/login.py for the exact pattern` into this week's brief. You remember writing something very similar last week. What does chapter 02 say to do?

A. Keep the line in both briefs so each brief is self-contained.
B. Delete the line from this brief and trust the agent to figure it out.
C. Add the rule to the context package right now, and shorten the next brief to point at `§Conventions`.
D. File a backlog ticket to "someday" document the pattern in a `README.md` under `app/schemas/`.

## 6. Brief genres and their characteristic gaps

Chapter 03 pairs each genre with the gap it characteristically leaves. Match them:

- I. Product ticket
- II. Bug report
- III. Design-doc paragraph

- a. Hides a root-cause hypothesis behind a repro and a symptom, and urgency pushes toward "make it green."
- b. Hides file paths, library choices, and agent-checkable acceptance behind human-reviewer prose.
- c. Hides constraints inside prose sentences and leaves HOW implicit under a laboriously explicit WHY.

A. I-a, II-b, III-c
B. I-b, II-a, III-c
C. I-c, II-b, III-a
D. I-b, II-c, III-a

## 7. Writing a bug-report brief that survives urgency

A bug report brief says "Make the checkout test pass." According to chapter 03, which line should the derived brief include to prevent the most common failure in this genre?

A. "Reword the test assertion to be clearer while you're in there."
B. "Do not edit any file under `tests/` to make this pass. Reproduce the failure on `main`, then verify it stops reproducing on the branch."
C. "Add a try/except around the failing call so the test stops failing."
D. "Delete the test and re-add it after the fix lands."

## 8. Ambiguous priority vs. embedded contradiction

Chapter 04 is explicit that failure mode 4 (ambiguous constraint priority) is distinct from failure mode 5 (embedded contradictions). What is the distinction?

A. Mode 4 is about Done sections; mode 5 is about Constraint sections.
B. Mode 4 constraints pull against each other and the agent can *partially* honour both; mode 5 bullets cannot both be true at once and one side must be wrong.
C. Mode 4 only shows up on tasks over 50 lines; mode 5 only shows up on tasks under 50 lines.
D. Mode 4 is caught by linters; mode 5 is caught only in review.

## 9. Diagnosing a weak brief

A brief says: `Constraints: no new files. Done: add a test for the rejection path in a new test file.` Which failure mode from chapter 04 is this, and what is the rewrite move?

A. Missing context — add a pointer to prior art under `tests/`.
B. Unbounded scope — add a non-goal naming the files that may not change.
C. Embedded contradiction — pick one side deliberately: either add the case to an existing test file, or allow new test files.
D. Underspecified done-criteria — add a specific pytest command.

## 10. Routing a correction through the spec

Chapter 05 says every mid-task correction must route through the spec. Which of the actions below *violates* that rule?

A. The diff is 80% right, so you add `and also, don't change the response format for existing clients` to the follow-up brief without touching the spec.
B. The spec is met and you don't like the result — you fix the spec first, then re-derive the brief.
C. The spec is unmet in a clause the brief covered — you correct the brief, point at the specific spec clause, and re-run.
D. The spec is unmet in a clause the brief did not cover — you correct the brief (not the spec), because the derivation was lossy.

## 11. Spec invariant vs. brief-local scope

Chapter 05 gives a rule of thumb: is this constraint a *spec invariant* or a *brief-local scope line*? Which of the lines below belongs in the spec, not the brief?

A. "Touch only `signup_service.py` in this task."
B. "At most one account per email across any sequence of /signup requests, with or without an idempotency key."
C. "Run `pytest tests/test_signup.py -v` and paste the output in the summary."
D. "Use the `client` fixture from `tests/conftest.py`."

## 12. The "spec IS the brief" anti-pattern

Chapter 05 names three spec-driven anti-patterns. Which description below matches "the spec *is* the brief"?

A. The team adopted spec-driven development on paper; specs are written after the first run and serve as post-hoc documentation.
B. The spec names files to change and function signatures to add, reads like an implementation plan, and its invariants section is empty.
C. Each follow-up brief adds a small constraint directly, bypassing the spec; by task four, the spec and the running code disagree.
D. The spec is kept in a design-doc tool the agent cannot read, so the brief has to re-state the contract.

---

## Answer key

1. **B** — Chapter 01 §"The six-part brief, when you need it" states the two renames explicitly as **Context → Context package** and **Done → Acceptance criteria**, and calls out that each rename signals a paragraph will no longer cover the section.

2. **C** — Chapter 01 §"Boundary conditions pay for themselves" uses these two lines as the canonical example. Constraints are checked against the *diff*; boundary conditions are checked against the *behavior* of the running code.

3. **B** — Chapter 01 §"When to collapse back to four parts" says the test is not line count but whether there is anything real to say under the heading. An empty heading trains readers to skim; a missing one costs a review round-trip.

4. **B** — Chapter 02 §"The three sections every pack needs" names architecture tour, conventions, and test-runner contract as the minimum workable shape.

5. **C** — Chapter 02 §"The maintenance loop" is explicit: when a brief has to include context that "should have been in the pack," edit the pack right then — not later, not in a backlog — and shorten the brief in the next task.

6. **B** — Chapter 03 names the gaps as: ticket → no file paths or library choices (human-reviewer acceptance); bug report → repro + symptom but no root-cause framing and urgency pressure; design-doc paragraph → WHY explicit, HOW and constraints buried in prose.

7. **B** — Chapter 03 Genre 2 §"Translation failure to watch for" names the "no test edits" constraint and the "reproduce on main, then on branch" acceptance as the two moves that prevent urgency from turning the fix into a test deletion.

8. **B** — Chapter 04 §5 draws this distinction directly: mode 4 tensions can be *partially* honoured (and the agent will silently choose one); a true contradiction cannot be honoured at all — one side has to be wrong.

9. **C** — Chapter 04 §5 uses almost this exact example and offers two symmetric rewrites, each of which picks one side of the contradiction deliberately. The rewrite step is reading the brief end-to-end and checking that every bullet can be true at once.

10. **A** — Chapter 05 §3 names this behaviour as drift: adding a constraint to a follow-up brief without first promoting it to the spec. B, C, and D are the three legitimate outcomes the section lists for when a diff comes back wrong.

11. **B** — Chapter 05 §"Spec → brief" gives the test: a constraint that should still be true for the *next* brief derived from the same spec is a spec invariant. B is the canonical invariant from the worked signup-idempotency spec; A and D are task-local scope lines, and C is a per-task Done pointer.

12. **B** — Chapter 05 §"Anti-patterns" names "the spec *is* the brief" with exactly these two signs: files referenced by path in the user-visible-behavior section, and an empty invariants section. A describes "the spec exists but no one reads it before the agent runs"; C describes "re-briefing mid-task without updating the spec."
