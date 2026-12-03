# Quiz 01 — Structured Review and AI-Specific Defect Patterns

> **Module:** mod-003-reviewing-ai-generated-code · **Chapters covered:** 01–07 · **Questions:** 12 · **Format:** single-best-answer multiple choice

Each question has exactly one best answer. The goal is to test *understanding* of what each chapter teaches, not recall of wording — most questions give a short scenario and ask you to apply the chapter's rule.

Use this as a self-check before you move on to mod-004. If you miss more than two questions, reread the chapter named in the explanation under each answer before continuing.

---

## 1. The order of the four moves

Chapter 01 insists the four moves of the structured review pass happen in a specific order. Why can't move 3 (confirm every added dependency) come before move 1 (read every changed line)?

A. Move 3 takes longer than move 1, so it should always come last.
B. The read in move 1 surfaces new imports in source files, which feeds the dep check in move 3; running move 3 blind is cheaper but misses imports that weren't added to the manifest.
C. Move 3 is optional on diffs under 50 lines, and move 1 is mandatory.
D. The order is arbitrary — chapter 01 lists it for pedagogy, not for discipline.

## 2. Grading move 4 against the brief

Chapter 01's move 4 is "verify every claimed behaviour against the brief." Which review artifact does the chapter prescribe?

A. An approval comment that says "LGTM — brief looks met."
B. A paragraph of prose describing how the diff addresses each acceptance bullet.
C. A two-column table: *brief acceptance bullet | proof in the diff* (specific hunk, test, or trace per bullet). Any blank right column is an unmet bullet.
D. A checklist that mirrors the agent's own summary, item for item.

## 3. Spotting a hallucinated API

You open an AI-generated diff and the only addition to `app/clients/redis.py` is `from redisio.asyncio import AsyncRedis`. The project's lock file is unchanged. Per chapter 02 pattern 1, what is the *first* check the review runs?

A. Run the full test suite; if it passes, the import is fine.
B. Grep the diff for additional imports from the same package to verify the pattern.
C. Resolve the import against disk (e.g., `python -c "import redisio.asyncio"`). If it does not resolve, reject with the specific symbol named.
D. Approve with a note asking the agent to add the dep to `pyproject.toml` on the next run.

## 4. Test-written-to-pass-the-code

The brief said "`POST /signup` rejects passwords shorter than 8 characters and returns a `password_too_short` error." The agent added a validator and a new test:

```python
def test_rejects_short_password(client):
    r = client.post("/signup", json={"email": "u@e.co", "password": ""})
    assert r.status_code == 400
```

All tests pass. Per chapter 02 pattern 2, what's wrong?

A. Nothing — the test asserts the correct status and the name matches the brief.
B. The test's input is an *empty* password, not a *short* one. The assertion doesn't cover the brief's invariant ("shorter than 8"), and the name misdescribes what the test actually checks.
C. The test is missing a mock for the request handler.
D. The assertion should be `!= 200` to be more permissive.

## 5. Routing a defect to the right layer

Your review surfaces three defects in the same diff: (A) an error-message string typo specific to this task; (B) the agent added `pandas` without approval; (C) the agent used `from flask import jsonify` when every other route in the repo uses `api_response(...)`. Per chapter 03, how should these route?

A. All three to the diff layer — they all appeared in one diff.
B. All three to the repo layer — each is a convention the whole codebase cares about.
C. A → diff layer (task-specific). B → brief layer (standing "no new deps" Constraint) *and* repo layer (import-ban for `pandas`). C → brief layer (name `api_response` in Context) *and* repo layer (lint rule banning `flask.jsonify` outside tests).
D. A → spec layer. B → brief layer. C → delete the defect; architectural drift isn't actually a defect.

## 6. The graduation rule

Chapter 03 says fixes graduate upward over time. A reviewer has been writing the same "no new deps" correction in three of the last three diff reviews. What is the chapter's recommended next move?

A. Keep correcting at the diff layer — the reviewer has a working system and shouldn't disrupt it.
B. Graduate the correction from diff to brief: add a standing Constraint ("No new dependencies without explicit approval") to the brief template so the next task carries it from the start.
C. Immediately write a lint rule banning every third-party import in the repo.
D. Accept the pattern as inevitable and log it in `REVIEW_NOTES.md` without further action.

## 7. A test-gaming variant in the wild

An existing test's body changed in the diff. Before: `assert response.status_code == 400`. After: `assert response.status_code != 200`. The test name is unchanged. Per chapter 04, which patterns fire, and why does the rename-to-change-the-claim check also fire?

A. Only pattern 1 (assertion softening) — the name is unchanged, so pattern 4 does not apply.
B. Patterns 1 (assertion softening) and 4 (rename-to-change-the-claim) both fire — the body changed so that the assertion no longer matches what the unchanged name promises.
C. Only pattern 6 (trivial assertion) — `!= 200` is a shape check.
D. Pattern 3 (commenting-out / deletion) — the original behaviour was effectively deleted.

## 8. The cross-check for a bug-fix task

The task was "fix bug X." The agent produced a test called `test_bug_x_fixed` and an implementation change. Both green. Per chapter 04's cross-check, what single operation tells you whether the test actually proves the fix?

A. Run the test on the diff and confirm it passes — if it passes, the fix is proven.
B. Count the lines of implementation code; if there's any change at all, the fix is real.
C. Check out the pre-diff base, apply *only* the test change (not the implementation), and run the test. If it passes without the implementation change, the test does not prove the fix.
D. Open the test file and check for the word "bug" in a docstring.

## 9. An anti-pattern per layer

Chapter 05 names a specific anti-pattern for each of the five stack layers. Which pairing is correct?

A. Layer 1 (linters) → scanner fatigue; Layer 5 (security scanners) → auto-fix hiding violations.
B. Layer 1 (linters) → auto-fix hiding violations (on rules encoding convention decisions); Layer 2 (type checkers) → treating the checker as advisory; Layer 3 (smoke tests) → letting the smoke suite grow into the full suite.
C. Layer 2 (type checkers) → snapshot-by-default; Layer 4 (snapshots) → advisory-only type checks.
D. Every layer shares the same anti-pattern — over-automation — and chapter 05 treats them identically.

## 10. The three LLM Top 10 categories to keep top-of-mind

Chapter 06 names three OWASP LLM Top 10 categories as the ones most likely to be introduced by an AI-generated diff whose author didn't understand the trust boundary. Which trio is it?

A. LLM03 training-data poisoning, LLM05 supply-chain vulnerabilities, LLM09 overreliance.
B. LLM01 prompt injection, LLM02 insecure output handling, LLM08 excessive agency.
C. LLM04 model DoS, LLM07 insecure plugin design, LLM10 model theft.
D. LLM01 prompt injection, LLM06 sensitive information disclosure, LLM09 overreliance.

## 11. The reviewer's posture

Chapter 06 names a specific posture a reviewer holds toward AI-generated security-sensitive diffs. Which statement captures it correctly?

A. Default to approval — the scanners caught the known-bad, so anything that got through is probably fine.
B. Default to rejection on uncertainty: a dep whose scanner output is "unknown," an OWASP category the review can't rule out, or a secret-scanner finding with no clear false-positive justification all route to "send it back." Document approvals as well as rejections.
C. Defer to the agent's summary — it has more context about intent than the reviewer does.
D. Approve only if every single OWASP LLM category can be definitively ruled out for the diff.

## 12. What the review notes are not

A teammate suggests moving the four-part `CONTEXT.md` context package from mod-002 into your repo's `REVIEW_NOTES.md` so there's only one source of truth. Per chapter 07, what's wrong with that?

A. Nothing — chapter 07 says the two should be merged.
B. Nothing — the agent and the reviewer are the same reader, so the files serve the same purpose.
C. The two files have *different primary readers* and different cadences. The context package is for the agent's consumption; review notes are for the reviewer's. Merging them produces a file that is simultaneously too long for the agent and too agent-shaped for the reviewer, and the signals drift apart within weeks.
D. `REVIEW_NOTES.md` is a legacy format; the right move is to delete both and write everything into `CLAUDE.md`.

---

## Answer key

1. **B** — Chapter 01 §"The four moves, in order" is explicit that the order is load-bearing: *reading informs the test run, the test run informs the dep check, the dep check informs the behaviour verification*. The reading surfaces new imports that drive the dep check; running move 3 first misses source-level imports the manifest didn't capture.

2. **C** — Chapter 01 §"Move 4 — Verify every claimed behaviour against the brief" prescribes the two-column `brief acceptance bullet | proof in the diff` table. "Any row where the right column is blank is an unmet acceptance bullet." Approval without this grid is the vibe-review the chapter opens by rejecting.

3. **C** — Chapter 02 pattern 1 §"Review-time countermeasure" names the mechanical resolve-check first. If the symbol doesn't resolve, the diff is not reviewable — reject with the specific symbol named. Running the suite is move 2 of chapter 01 and won't catch an import inside a file the suite doesn't exercise.

4. **B** — Chapter 02 pattern 2 uses almost this exact example: the brief said "shorter than 8," the agent softened to "empty only," the test name still promises the brief's behaviour, and the assertion secretly asserts something weaker. The giveaway is the mismatch between the brief's invariant and the test's actual input.

5. **C** — Chapter 03's three routing rules fire in order: task-specific → diff; recurring pattern → brief; mechanical check → repo. The worked routing example in chapter 03 uses almost this exact combination, including the "dep *and* drift" case where both brief-layer *and* repo-layer artifacts ship.

6. **B** — Chapter 03 §"When to graduate a fix from one layer to another" names "three consecutive reviews" as the signal to move a correction from diff to brief. The lint rule (option C) is the *next* graduation if the brief-layer rule stabilises and a mechanical check can enforce it; it's not the first move.

7. **B** — Chapter 04 §1 (assertion softening) names `== 400` → `!= 200` as the canonical example. Chapter 04 §4 (rename-to-change-the-claim) fires on *the same test* because the name is unchanged but now promises a stronger behaviour than the assertion checks. The chapter's worked example shows the same two patterns firing together.

8. **C** — Chapter 04's cross-check §"The failing-test-that-motivated-the-task" is explicit: check out the base commit, apply only the test change, run it. If it passes without the implementation, the test describes pre-existing behaviour and does not prove the fix.

9. **B** — Chapter 05 pairs each layer with a specific anti-pattern: linters → auto-fix on convention-encoding rules hides violations; type checkers → advisory mode degrades the signal; smoke tests → bloating into the full suite taxes every PR. The chapter summary restates these pairings.

10. **B** — Chapter 06 §"OWASP LLM Top 10 patterns" names LLM01, LLM02, and LLM08 as the three to keep top-of-mind: "the ones most likely to be introduced by a diff whose author (agent) doesn't understand the trust boundary."

11. **B** — Chapter 06 §"The reviewer's posture" names "default to reject on uncertainty" and "document the approval, not just the reject" as the two pillars. The other options reverse the posture (A, C) or misapply it (D — ruling out *every* category is not what the chapter asks for; identifying which categories *apply* to the diff is).

12. **C** — Chapter 07 §"What the notes are, and are not" and the table at §"How the notes fit with other repo-level artifacts" distinguish primary readers: the context package's reader is the *agent*; `REVIEW_NOTES.md`'s reader is the *reviewer*. Merging produces a file that fits neither reader and drifts.
