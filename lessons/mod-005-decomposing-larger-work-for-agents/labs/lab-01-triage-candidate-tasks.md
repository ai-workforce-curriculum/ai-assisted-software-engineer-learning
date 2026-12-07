# Lab 01 — Triage Candidate Tasks: One Brief, One Brief with Care, or a Staged Plan

> **Module:** mod-005-decomposing-larger-work-for-agents · **Duration:** ~30 minutes · **Format:** guided classification drill with worked expectations

## Objective

Take a supplied list of eight candidate tasks and sort each one into exactly one of three buckets:

- **one brief** — a single mod-002 six-part brief, run as one agent task.
- **one brief, with care** — a single brief that leans hard on the section answering the triage test's one "no."
- **staged plan** — a chapter 04 plan, because two or more of the four signals from chapter 01 are firing.

This lab isolates the **triage** move. It is the thing that comes *before* you write the plan, the brief, or the stage list. Exercise 01 assumes you have already triaged and picked a rename worth staging; this lab is where you learn to see the triage decision as its own, reversible call.

The failure this lab closes is the one every team hits early: the engineer who has just learned to write good briefs writes a strong brief for a task that is actually a plan, burns an afternoon, and ends up with a 400-line diff nobody can honestly review. The skill is spotting that before you've written the Context package.

This lab is distinct from the module's exercises:

- [Exercise 01](../exercises/exercise-01-exercise-01-split-a-repo-wide-rename.md) has you decompose a rename *you have already decided is a plan*. This lab is the step before — triaging candidate tasks so you can tell plan tasks from brief tasks in the first place.
- [Exercise 02](../exercises/exercise-02-exercise-02-stage-a-migration.md) and [Exercise 03](../exercises/exercise-03-exercise-03-fan-out-replan.md) run and amend plans against real repos. This lab touches no repo — the only move is the sort.

## Prerequisites

- [Chapter 01 — When a Task Is Too Big for a Single Agent Run](../01-when-a-task-is-too-big.md) read, especially §"Four signals a task is too big" and §"A quick triage test".
- [Chapter 02 — The METR Reliability Ceiling](../02-the-metr-reliability-ceiling.md) read for the two horizon-estimation proxies at the end of §"The practical consequence".
- A scratch directory. No real repo required.

## Starting artifacts

Create `lab-01-tasks.md` in your scratch directory and paste the list below. **Do not** edit the list. Create a second empty file `lab-01-triage.md` where you will record your sort.

```markdown
# Lab 01 — Candidate tasks

Each task is one you might pick up tomorrow. Treat them as if the acceptance bar
is a good-faith "ship this correctly," not a demo.

1. In `billing/invoice.py`, the `calculate_tax` function treats `None` the same
   as `0.0` and should treat it as a hard error. Fix it, update the three unit
   tests that cover the function, and don't touch anything else.

2. Our `User` model exposes `email` as a plain string. Legal wants it treated
   as PII everywhere — redacted in logs, encrypted at rest in the user table,
   included in the right-to-deletion flow, and surfaced through a new
   `/users/me/export` endpoint for GDPR exports. Four teams touch user data.

3. The CLI's `--verbose` flag currently prints to stderr. Switch it to stdout
   so pipes work, and update the one golden test that captures stderr.

4. Switch the job queue from Redis to SQS. Everything that enqueues (seven
   call sites across three services) and everything that dequeues (two
   workers, one scheduled task) has to keep working. Existing in-flight jobs
   must not be lost.

5. Add a `--dry-run` flag to the `sync` command. The behavior spec is in the
   RFC at `docs/rfcs/sync-dry-run.md`. Three test files cover `sync`; add a
   fourth for `--dry-run`.

6. Investigate why the nightly import job occasionally doubles rows. The last
   three incidents had different root causes. Produce a diagnosis and, if
   cheap, a fix.

7. Our deploy script posts a Slack message when a deploy finishes. Update the
   message template to include the commit author and the diff link. The
   template lives in one file.

8. Replace the custom `logging.Logger` wrapper with structured logging via
   `structlog`. All services depend on the wrapper. Existing log format must
   stay backwards-compatible for the ELK pipeline until a flag day we have
   not yet scheduled.
```

Read the list once end-to-end before you start sorting. Each task's shape is different; the triage test is the same.

## Steps

### Step 1 — Apply the four signals to each task (10 min)

For each of the eight tasks, go through chapter 01's four signals and mark which ones fire:

- **Blast radius** — can you, right now, list every file the diff should touch?
- **Unknown unknowns** — does the right shape of the fix depend on facts you don't yet have?
- **Cross-subsystem** — would the diff require simultaneous changes across teams, layers, or deploy boundaries?
- **Multi-session memory** — is the state larger than one agent context can hold?

In `lab-01-triage.md`, write each task's number followed by a comma-separated list of the signals that fire. Use `-` for tasks where no signal fires.

Keep this step mechanical. Do not decide the bucket yet. The point is to make the signals visible before any triage judgement.

**Checkpoint:** Expect most tasks to have zero or one signal firing; two or three of the eight should have two or more. If every task has a signal firing, you are being too generous with the signals — reread §"Four signals a task is too big" and try again. If no task has any signal firing, you are being too strict — task 2 and task 4 should each fire at least two.

### Step 2 — Apply the four-question triage test (10 min)

For each task, answer chapter 01's four yes/no questions:

1. Can I list every file the diff should touch, and would a careful teammate list the same ones?
2. Do I know, before the run, what success looks like concretely — the test command, the acceptance bullets, the shape of the fix?
3. Does the whole change belong on one branch, under one review, with one deploy and one rollback?
4. Could a single agent session hold the full state the task depends on, without re-reading the repo?

Beside each task, write the count of "no" answers — `0 no`, `1 no`, `2 no`, etc. Then apply the chapter's rule:

- **0 no** → bucket **one brief**.
- **1 no** → bucket **one brief, with care** (and in your note, name which section of the mod-002 six-part brief answers the "no").
- **2+ no** → bucket **staged plan** (and in your note, name the chapter 03 cut that fits: by subsystem, by layer, or by invariant).

Write the bucket and the one-line note next to each task.

**Checkpoint:** Every task now has four marks: the signals (step 1), the no-count, the bucket, and the one-line note. If the signals and the no-count disagree radically on any task — three signals firing but zero nos, or no signals but three nos — one of the two steps was sloppy; redo that step before continuing.

### Step 3 — Sanity-check against the horizon proxies (5 min)

For every task you put in **one brief** or **one brief, with care**, apply the two proxies from chapter 02 §"The practical consequence":

- Could you hold the state in your head and finish uninterrupted in an afternoon?
- Does the task touch fewer than three or four distinct files, each with their own invariants?

If either answer is "no" for a task you labelled as a one-brief task, promote it to **staged plan**. The compounding per-step error rate is what the horizon proxies are catching, and it is cheap to over-stage a borderline task compared to one-shotting past the horizon.

**Checkpoint:** No remaining task in the **one brief** bucket should take an uninterrupted afternoon or touch five-plus invariants. If one does, it belongs in the staged bucket.

### Step 4 — Compare against the worked expectation (5 min)

Open the "Worked triage" table below (only *after* you have finished step 3) and compare row by row.

For every task where your bucket differs from the worked expectation, decide — before changing your answer — whether yours is a defensible judgement call or whether you misapplied the test. Tasks 6 and 8 are the two worth most of your attention; both are genuinely close and the worked expectation explains why each tilts the way it does.

## Worked triage

Do not read this until you have finished step 3.

| # | Signals that fire | No-count | Bucket | Why |
| - | ----------------- | -------- | ------ | --- |
| 1 | – | 0 no | **one brief** | Bounded perimeter (one function, three tests), known fix shape, one review, fits a session. Canonical mod-001 / mod-002 task. |
| 2 | blast radius, cross-subsystem, multi-session memory | 3 no | **staged plan** | Four teams, four deploy boundaries, several invariants (redaction, encryption, deletion, export). Cut **by subsystem** (chapter 03 cut 1) with an export-flow stage last. |
| 3 | – | 0 no | **one brief** | One flag, one golden test. The "stderr vs stdout" change has a known destination and a bounded test. |
| 4 | blast radius, cross-subsystem, multi-session memory | 3 no | **staged plan** | Migration with an invariant (no in-flight jobs lost) and a dual-support window. Cut **by invariant** (chapter 03 cut 3): queue adapter abstraction → dual-enqueue → dual-dequeue → cutover → remove Redis path. |
| 5 | – | 0 no | **one brief** | The RFC is the shape of the fix; the acceptance bar is one new test file. Known destination, bounded perimeter. |
| 6 | unknown unknowns | 1 no | **one brief, with care** | The "investigate and then fix" shape (chapter 01 §"Unknown unknowns"). The brief leans hard on the Acceptance criteria: the Done artifact is a *diagnosis*, not necessarily a fix. If the diagnosis turns out to require a fix in two services, that is the *next* task (and probably a plan), surfaced via chapter 05's shape-A move. Labelling this as a staged plan up-front is overkill; labelling it as a trivial one-brief is the chapter 01 unknown-unknowns failure mode. |
| 7 | – | 0 no | **one brief** | One template file, known fields. Quintessential small brief. |
| 8 | cross-subsystem, multi-session memory | 2 no | **staged plan** | Every service imports the wrapper, there is a backwards-compat invariant, and the flag day is unscheduled — this is a chapter 04 plan with at least a dual-emit stage and a per-service migration cadence. Cut **by invariant** at the wrapper boundary, then **by subsystem** for the per-service calls. The blast-radius signal may or may not fire depending on whether every caller is already grep-able; mark it if your grep over a hypothetical codebase would be unbounded. |

If you bucketed task 2 or task 4 as a one-brief, reread chapter 01 §"Four signals a task is too big." If you bucketed task 1, 3, 5, or 7 as a staged plan, reread chapter 02 §"If the task fits inside the agent's reliable horizon" — the cost of over-staging is small but real, and reflexive staging is as much a failure of calibration as reflexive one-shotting.

## Expected output

A `lab-01-triage.md` file containing eight numbered entries, each with: the signals that fire, the no-count, the bucket, and one sentence of justification. A short tally at the bottom — "N one brief, N one brief with care, N staged plan" — makes the shape of your sort easy to review.

Suggested entry shape:

```markdown
2. signals: blast radius, cross-subsystem, multi-session memory | 3 no | staged plan
   Cut by subsystem — four teams own four surfaces of the PII change.
```

## Final checkpoint

Answer at the bottom of `lab-01-triage.md`:

1. Which single task was hardest to place, and which specific question or signal decided it? (Expect task 6 or task 8.)
2. If you had reflexively bucketed every task as a **staged plan** (the common over-correction after reading this module), which two tasks would have cost you the most time for the least benefit, and why?

If you can answer both without reopening the chapter, the triage reflex is wiring. If you had to reopen, reread chapter 01 §"A quick triage test" and redo step 2 — that is the step this lab is built around.

## Why this works

The triage is where chapter 01 lands in practice. It is also the step most engineers skip, because the alternative — "write the brief and see how it goes" — produces visible output immediately. Skipping triage is cheap on small tasks (a wasted hour) and ruinously expensive on large ones (an unreviewable PR, a weekend lost reverting). Practising the sort on a supplied list, with the right answers visible only after you commit, is how you build the muscle to pause before the first keystroke. By the time you reach Exercise 01, the "is this a brief or a plan?" question is already answered — you are spending your energy on the cut, not on recognising that a cut is needed.
