# 04 — The Five Brief Failure Modes

The five patterns below are drawn from the 2026-12 posting sample this track is grounded in (see [`../../JOB_REQUIREMENTS.md`](../../JOB_REQUIREMENTS.md)). They name briefing pathologies that recur across the postings — not any one employer's style. If you can label which mode a weak brief fell into, the fix is a sentence away. If you can't, you will re-brief mid-task, which is the most expensive place to discover you're off target.

## Why this matters

Mod-001 chapter 04 named three *task-level* failure modes — reading-free approval, agent-rewritten tests, lost-scope creep (see [`../mod-001-a-first-task-with-a-coding-agent/04-first-task-failure-modes.md`](../mod-001-a-first-task-with-a-coding-agent/04-first-task-failure-modes.md)). Most of those failures start one layer earlier, in the brief. A diff you can't review because it sprawled across six files is usually a brief that never named the scope. A test the agent rewrote is usually a brief that never forbade it. Naming the five brief-level modes is how you stop producing the task-level ones.

The four-part brief in [`../mod-001-a-first-task-with-a-coding-agent/03-the-four-part-brief.md`](../mod-001-a-first-task-with-a-coding-agent/03-the-four-part-brief.md) is the shape. The five modes below are the recurring shape *failures*. Each has symptoms, a cause, and a short BEFORE/AFTER rewrite.

## 1. Underspecified done-criteria

**Symptoms.** The Done section says "make it work", "it should be clean", "add tests", or nothing at all. No command the agent could run to self-check. No test name that currently fails. No user-visible behaviour the reviewer could verify in a browser or a curl. The agent's summary at the end says "done" and you have no mechanical way to disagree.

**Why it happens.** You know what "done" looks like in your head, so writing it down feels redundant. It is not redundant to the agent, which cannot see your head. "Clean" and "works" are summaries *you* would produce *after* reviewing the diff — they are not instructions the agent can execute against. In the 2026-12 posting sample for this role, spec-driven and acceptance-criteria postings are explicit that the done-line is a named deliverable, not a feeling.

**Rewrite.**

- BEFORE: `Done: it should pass tests and look clean.`
- AFTER: `Done: pytest tests/test_signup.py::test_rejects_short_password passes; pytest tests/test_signup.py::test_rejects_missing_email passes; the full tests/test_signup.py suite stays green. Run pytest tests/test_signup.py -v and include the output in your summary.`

The AFTER version is longer by one line. It also removes every "I don't know if it's done" moment in the review.

## 2. Missing context

**Symptoms.** The diff is technically correct — syntactically valid, types check, tests the agent wrote pass — and wrong for your repo. It imports `requests` when the repo standardised on `httpx`. It hand-rolls a validator when `app/schemas/` has pydantic models the rest of the codebase uses. It puts the new file under `src/utils/` when your convention is `app/services/`. The agent got the task but not the taste.

**Why it happens.** The agent can grep your repo, but it doesn't know which patterns are *load-bearing* and which are historical accident. Without explicit context, it picks the most general-purpose implementation it has seen in training — which is rarely the one your team chose. This is the gap a reusable context package (chapter 02) is designed to close; this failure mode is what happens when you skip the package *and* skip putting the same information inline.

**Rewrite.**

- BEFORE: `Context: it's a Flask app. Add validation to the signup endpoint.`
- AFTER: `Context: endpoint lives in app/routes/auth.py. Validation across the repo uses pydantic models under app/schemas/ — see app/schemas/login.py for the exact pattern. Use httpx, not requests, for any outbound call. Error response shape matches app/routes/login.py: {"error": "<message>", "field": "<name>"}.`

The AFTER version points at in-repo prior art by path. "Mirror `login.py`" is cheaper and more accurate than describing the pattern in prose.

## 3. Unbounded scope

**Symptoms.** The brief says what to add but not where it may and may not touch. The agent reads adjacent code, spots a refactor it thinks is worth doing, bumps a dependency because the current pin has a CVE, renames a variable in a nearby module while it's in there. The resulting diff touches eight files when the task should have touched two. Each individual change looks defensible; the aggregate is a scope you did not agree to and a review you cannot finish on budget.

**Why it happens.** Coding agents are optimised to be helpful, and "helpful" without a scope bound means "do adjacent work too." The absence of a non-goal reads to the agent as permission. Mod-001 chapter 04 called the task-level version of this "lost scope — the quiet creep"; the brief-level version is what *produces* it.

**Rewrite.**

- BEFORE: `Add input validation to POST /signup.`
- AFTER: `Add input validation to POST /signup. In-scope files: app/routes/auth.py and tests/test_signup.py only. Non-goals: no refactoring of unrelated handlers; no dependency version bumps; no changes under migrations/, app/schemas/, or app/utils/. If you notice something worth changing outside this scope, name it in the summary; do not change it in this task.`

The AFTER version turns "helpful" into a mechanical check: the reviewer can read the changed-files list against the named scope in one glance.

## 4. Ambiguous constraint priority

**Symptoms.** Two constraints in the same brief pull against each other, and the agent picks one silently. "Don't change the public API" and "rename the method to be clearer" is the archetype. "Don't add new dependencies" and "use a well-tested CSV library" is another. The agent commits to a path, sometimes the one you would have picked and sometimes not, and the summary doesn't mention that it chose — because from the agent's point of view it just followed the brief.

**Why it happens.** When you write constraints separately, each one is correct in isolation. The contradiction only surfaces when the agent tries to satisfy both at once. The agent won't stop and ask by default; it will resolve the tension in whatever direction looks cheapest and keep going. The 2026-12 posting sample names "clear acceptance criteria and constraint ordering" as part of spec-driven work for a reason — the ordering is where silent wrong-answers hide.

**Rewrite.**

- BEFORE: `Constraints: don't change the public API; rename update_user_record to update_user for clarity.`
- AFTER: `Constraints: do not change the public API of UserService. If that conflicts with any naming improvement you'd otherwise make, favour the API stability — leave the name as-is and stop if the conflict is sharper than one line, and describe it in your summary before continuing.`

The AFTER version does two things: picks the winner, and gives the agent a rule for the case you didn't anticipate ("stop and ask").

## 5. Embedded contradictions

**Symptoms.** Two bullets in the same brief could only both be followed by ignoring one of them. "Add a test for the new behaviour" and "no new files" when the test file doesn't exist yet. "Use the existing auth middleware" and "for this endpoint, skip the auth check." "Keep the diff under 50 lines" and a Done section whose acceptance criteria require 200 lines to satisfy. The brief contradicts itself, usually because a bullet was copy-pasted from a different task and never reconciled.

**Why it happens.** Briefs grow by accretion. You write a first draft, paste in a Constraint block from last week, update the Done section, and never re-read the brief end-to-end. The contradiction is obvious on re-read; it is invisible during writing because each edit touched only one part at a time. Distinct from mode 4 (constraints pull against each other but can both be *partially* honoured): a true contradiction cannot be partially honoured. One side has to be wrong.

**Rewrite.**

- BEFORE: `Constraints: no new files. Done: add a test for the rejection path in a new test file.`
- AFTER: (either) `Constraints: no new files. Done: add the rejection-path test case to the existing tests/test_signup.py.` (or) `Constraints: new test files are allowed; no new source files under app/. Done: add tests/test_signup_validation.py with the rejection-path case.`

The AFTER version picks one, deliberately. The rewrite step is reading the brief top-to-bottom and asking "can every bullet be true at once?" If not, one bullet is wrong.

## The one-minute brief test, expanded

Chapter 03 of mod-001 ended with a five-question check (Goal / Context / Constraints / Done / outcome-not-instruction). Layer the five failure-mode checks on top of it. Before you run the task, read your own brief and ask:

1. **Done-criteria:** Is there a command, a named test, or a specific user-visible behaviour the agent could check against? If not, see mode 1.
2. **Context:** Would a new hire with repo access know which files, which patterns, and which libraries from this alone? If not, see mode 2.
3. **Scope:** Did I name both in-scope and out-of-scope files, and at least one non-goal? If not, see mode 3.
4. **Constraint priority:** If any two constraints could conflict, did I name the winner or the stop-and-ask rule? If not, see mode 4.
5. **Contradictions:** Did I read the brief end-to-end and check that every bullet can be true at the same time? If not, see mode 5.

Any "no" is cheaper to fix now than mid-task. Exercise 02 in this module ([`exercises/exercise-02-exercise-02-triage-five-weak-briefs.md`](exercises/exercise-02-exercise-02-triage-five-weak-briefs.md)) drills the diagnosis on five weak briefs, one per mode; chapter 05 ([`05-the-spec-driven-workflow.md`](05-the-spec-driven-workflow.md)) moves from catching failures in a single brief to writing specs that avoid them by construction. The review-side counterparts to these modes — what they look like in the diff, and how to catch what slipped through — are covered in [`../mod-003-reviewing-ai-generated-code/`](../mod-003-reviewing-ai-generated-code/).

## Summary

- The five brief failure modes recur across the 2026-12 posting sample: **underspecified done-criteria, missing context, unbounded scope, ambiguous constraint priority, embedded contradictions**. Each has a specific fix at brief-time that is cheaper than the mid-task correction it prevents.
- Done-criteria must be mechanically checkable — a command, a named test, or a user-visible behaviour. "Clean" and "works" are post-hoc summaries, not instructions.
- Missing context produces diffs that are correct in isolation and wrong in your repo. Point at in-repo prior art by path; it is faster and more accurate than describing the pattern.
- Unbounded scope is the brief-level root of the "lost scope" task failure in mod-001 chapter 04. Name both in-scope files and non-goals; absence of a non-goal reads to the agent as permission.
- Ambiguous constraint priority and embedded contradictions are distinct: the first is a tension the agent can partially honour (and silently will); the second cannot be honoured at all. Both are caught by reading your own brief end-to-end before running.
- Layer the five mode-checks on top of mod-001's one-minute brief test. The three task-level failure modes you read about earlier mostly start one layer upstream — in the brief.
