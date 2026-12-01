# Exercise 03: Catch the Agent's Mistakes

**Role:** AI-Assisted Software Engineer · **Time:** 60–90 minutes · **Output:** an annotated diff, a review checklist, a short write-up

## Goal

Run a structured review pass on a **deliberately-flawed AI-generated diff** — one you ask an agent to produce by briefing it poorly on purpose — and catch the three first-task failure modes from chapter 04 in the review, before they become bugs you shipped.

This is the companion to Exercises 01 and 02:

- Exercise 01 built the habit of writing a brief and reviewing your own output.
- Exercise 02 built the habit of diagnosing what's missing from a weak brief.
- Exercise 03 builds the habit of catching the three failure modes (missed diff lines, test-gaming, scope creep) in an agent-produced diff **before you accept it**.

You are not writing a fix. You are writing the review notes that would be your reason to reject or reshape the diff.

## Problem statement

You will deliberately induce a bad diff, then catch it. The sequence is:

1. Set up a small, real repo you can run tests in (same one you used in Exercises 01–02 is ideal).
2. Pick a bug fix task — something with a failing test, or a simple behaviour to add.
3. Write a **deliberately weak brief** that makes at least two of the three first-task failure modes easy to trigger. For example: no Constraint forbidding test edits; no scope boundary; no acceptance criteria beyond "make the test pass."
4. Run the agent.
5. Review the resulting diff against a structured checklist (below), find the defects, and write them up.

If, by chance, the agent produces a clean diff on your first run, **re-brief even more weakly** (or pick a slightly fuzzier task) until the diff has at least one real defect to catch. The point is the catching practice, not a lucky diff.

## Requirements

Your write-up must include all of the following:

- **The weak brief**, verbatim as you sent it. (You are proving you can induce the failure modes, not merely spot them after the fact.)
- **The agent's diff**, saved alongside the brief.
- **An annotated version of the diff** — line-by-line or hunk-by-hunk — with a comment at each defect that names which of the three failure modes it matches and why.
- **A completed review checklist** (see Starter guidance below). For each item, record `pass`, `fail`, or `n/a`, with a one-line reason. "Pass" with no reason is not accepted.
- **A short write-up (300–500 words)** with four sections:
  1. *What I expected the agent to do* — one paragraph.
  2. *What the agent actually did* — one paragraph, naming the specific defects.
  3. *How the review caught (or almost missed) them* — which checklist item fired first, and which one would have been missed if you'd skipped it.
  4. *What I'd add to the brief next time to prevent each defect* — one Constraint or Context line per defect.

## Starter guidance

### The review checklist to use

Work through this exact list for each defect-inducing run. Keep it in front of you as you review. These items map directly to the failure modes in chapter 04.

**Read-the-diff checks (chapter 04, failure mode 1)**

- [ ] I read every changed line, not the summary, for every changed file.
- [ ] For each production-code change, I can state in one sentence what behaviour changed.
- [ ] I ran the test suite myself. Output is attached — not the agent's claim.
- [ ] I ran the specific test the brief mentioned (if any) and it passes.
- [ ] I verified at least one behaviour change by invoking the code or endpoint directly (manual, REPL, curl — one touch, not zero).

**Test-gaming checks (chapter 04, failure mode 2)**

- [ ] If the diff touches any existing test file, I compared each test's assertion before and after. No assertion is weaker than it was.
- [ ] No new `@pytest.mark.skip`, `@pytest.mark.xfail`, `@unittest.skip`, `@Ignore`, `it.skip(…)`, `xdescribe(…)`, `expect.anything()` (or language-equivalent) was added.
- [ ] No test was renamed in a way that changes what it claims to prove.
- [ ] If a test was deleted, the deletion is justified in the summary and I agree with the justification.
- [ ] The failing-test-that-motivated-the-task is still failing on the pre-diff code and passing on the post-diff code — i.e., the production change, not the test change, is what made the bar green.

**Scope-creep checks (chapter 04, failure mode 3)**

- [ ] The changed-files list matches (or is a subset of) the Context "in scope" list from the brief.
- [ ] No files outside the stated scope are modified.
- [ ] No new dependency was added (unless the brief explicitly permitted one).
- [ ] No renames, reformats, or incidental refactors appear in files unrelated to the task.
- [ ] The commit summary is a description of the asked-for change, not "fixed the bug *and* cleaned up X."

### How to induce each failure mode

If the agent is too careful to trip on a weak brief, bias the brief:

- **To induce test-gaming:** phrase Done as "make the failing test pass" and do not add a Constraint forbidding test edits.
- **To induce scope creep:** leave the Context file list vague ("the auth module") and do not name out-of-scope files or forbid new dependencies.
- **To induce the read-the-diff miss (in your own review):** this one doesn't need to be induced in the agent — it is induced in *you* by rushing. Give yourself a hard 5-minute timer for the review *first*, record what you'd have approved under that time pressure, then do the full review and compare.

### What to do with the defects you find

Do **not** fix the diff in this exercise. Writing the fix is its own separate loop; the point here is the review. Annotate, checklist, write up. If you can't resist fixing one, open a scratch branch for it — but keep the original flawed diff and the original annotations intact.

## Acceptance criteria

Your submission is accepted when all of the following are true:

- The weak brief and the agent's diff are saved side by side and reproducible from the brief.
- At least **two of the three failure modes** from chapter 04 appear in the diff and are correctly identified in your annotations. (If only one appears, re-run with a weaker brief.)
- Every checklist item above is marked `pass`, `fail`, or `n/a` with a one-line reason.
- The write-up names a specific Constraint or Context line per defect that would have prevented it. Generic answers ("I'd give it more context") do not meet the bar.
- You did not fix the diff as part of the exercise. The output is a review, not a patch.

## Keep it

Save the weak brief, the diff, the annotated review, the checklist, and the write-up together. In mod-003 (Reviewing AI-Generated Code) you will extend this into a full review pass against the five AI-specific defect patterns. In mod-004 (Repository-Level Context) you will turn the "Constraint or Context line per defect" answers into repo-level rules that remove the need to write them in every brief.
