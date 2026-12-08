# Lab 01 — Sort Candidate Pairings: Parallel, Parallel-with-Care, or Sequential

> **Module:** mod-006-running-multiple-agents · **Duration:** ~30 minutes · **Format:** guided classification drill with worked expectations

## Objective

Take a supplied list of eight candidate *pairings* — two tasks each, that a teammate is proposing to run as a parallel sprint — and sort each pairing into one of three buckets:

- **parallel** — fits one of chapter 01's four cases cleanly; a coordination contract can be written in five lines without exceptions.
- **parallel-with-care** — fits one of the four cases, but with a specific shared-file risk the contract has to address; the contract is still writable, but needs a named forbidden-file clause.
- **sequential** — does not fit a parallel shape; the second agent would cost more than it saves. Chapter 01's "when parallel loses" bullets apply.

This lab isolates the move that comes *before* writing the contract and the briefs: deciding whether a pairing is a parallel shape at all. Exercise 01 assumes you have already picked two independent subsystems; this lab is where you learn to make that call on pairings you did not design yourself.

The failure this lab closes is the one the module names up front: reflexive parallelism. The engineer who has just read chapter 01 sees "four cases where parallel wins" and reads it as "four cases that fit most of the time." The skill is seeing which pairings actually fit and which ones are chapter-01's "when parallel loses" in disguise.

This lab is distinct from the module's exercises:

- [Exercise 01](../exercises/exercise-01-exercise-01-partition-by-subsystem.md) has you run a real parallel sprint on two subsystems *you have already decided are independent*. This lab is the step before — sorting pairings to tell parallel-shaped work from sequential-shaped work in the first place.
- [Exercise 02](../exercises/exercise-02-exercise-02-two-approaches-one-decision.md) and [Exercise 03](../exercises/exercise-03-exercise-03-background-agent-triage.md) run real agents against real repos. This lab touches no repo — the only move is the sort.

## Prerequisites

- [Chapter 01 — When Parallel Beats Sequential](../01-when-parallel-beats-sequential.md) read, especially §"The four cases where parallel wins", §"When parallel loses", and §"A diagnostic: the one-sentence test".
- [Chapter 02 — The Coordination Contract](../02-the-coordination-contract.md) skimmed for the shared-by-default file categories in §"File-ownership partitioning" — you will need them to spot the forbidden-list risks in step 2.
- A scratch directory. No real repo required.

## Starting artifacts

Create `lab-01-pairings.md` in your scratch directory and paste the list below. **Do not** edit the list. Create a second empty file `lab-01-sort.md` where you will record your sort.

```markdown
# Lab 01 — Candidate pairings

Each pairing is two tasks a teammate is proposing to run as a parallel
sprint, two agents, two branches. Treat each pairing as all you know —
you cannot ask follow-up questions.

1. **A:** Add input validation to the `POST /pricing/quotes` endpoint
     (files under `src/pricing/**`).
   **B:** Fix a flaky test in the reporting service that hits
     `src/reporting/generators/weekly.py` and `tests/reporting/**`.
   Neither service imports the other.

2. **A:** Add a nullable `display_name` column to the users table,
     surfaced through the ORM, the API serializer, and the profile
     page.
   **B:** Add a nullable `display_name` field to the notifications
     subscriber record, surfaced through the ORM, the API serializer,
     and the notifications settings page.
   Both tasks need a new Alembic migration; both edit
     `app/models/user.py` indirectly via an import; both edit the
     shared `app/api/serializers/base.py` to add the field pattern.

3. **A:** Rename the internal helper `format_money` to `format_amount`
     across all 23 call sites. Do not touch the `money/__init__.py`
     barrel file that re-exports it.
   **B:** Rename the internal helper `parse_cents` to `parse_minor_units`
     across all 18 call sites. Also do not touch the
     `money/__init__.py` barrel file.
   The barrel file re-exports both helpers.

4. **A:** Build a prototype of "store user theme preference as a JSON
     blob on the users row."
   **B:** Build a prototype of "store user theme preference in a
     separate `user_prefs` table keyed by user_id."
   Only one of the two will be merged; the other is thrown away.

5. **A:** Fix a lint warning in `services/billing/invoice.py`.
   **B:** Fix a lint warning in `services/email/templates/welcome.py`.
   Different services; no shared files; different test suites.

6. **A:** Add a `--verbose` flag to the `cli migrate` command (files
     under `cli/commands/migrate/**`).
   **B:** Refactor the `cli commands/report` helper into two smaller
     helpers (files under `cli/commands/report/**`).
   Both touch the shared `cli/commands/__init__.py` barrel to re-export
     their public symbols.

7. **A:** Investigate why the nightly import job occasionally doubles
     rows. The last three incidents had different root causes.
   **B:** Investigate why the monthly billing job occasionally skips
     tenants. The last two incidents had different root causes.
   Both are "diagnose, then fix if cheap."

8. **A:** Add a copyright header to every file under `src/` that doesn't
     have one (estimated 180 files, mechanical).
   **B:** Add a copyright header to every file under `tests/` that
     doesn't have one (estimated 95 files, mechanical).
   No file under `tests/` is edited by anything under `src/` and vice
     versa; no barrel file re-exports either tree.
```

Read the list once end-to-end before you start sorting. Each pairing's shape is different; the one-sentence test is the same.

## Steps

### Step 1 — Finish chapter 01's one-sentence test on every pairing (10 min)

For each pairing, finish the sentence from chapter 01 §"A diagnostic: the one-sentence test":

> *The second agent is worth running because \_\_\_ , and it will not conflict with the first because \_\_\_ .*

Rules for the blanks (from the chapter):

- The **first blank** must name one of the four cases: *independent subsystems*, *independent-review branches*, *prototyping multiple approaches*, *embarrassingly-parallel refactors*. If no case fits, write "none."
- The **second blank** must be a specific file-level scope statement — a path, a service name, a module boundary. Generic completions like "they are different branches" do not count.

In `lab-01-sort.md`, write each pairing's number followed by your completed sentence. Where either blank cannot be filled, leave it empty and note what is missing.

Keep this step mechanical. Do not decide the bucket yet. The point is to make the shape of each pairing visible before you commit to a sort.

**Checkpoint:** Expect four to five of the eight to produce a cleanly-filled sentence on the first pass. If every pairing fills cleanly, you are being too generous with the first blank — reread §"What makes it break" under each of the four cases. If none fills, you are being too strict — pairings 1, 4, 5, and 8 should each produce a clean completion.

### Step 2 — Flag shared-file risks (10 min)

For each pairing, walk the chapter 02 §"File-ownership partitioning" list of shared-by-default categories (dependency manifests, schema/contract files, build/CI config, barrel/index files, root-level config) and ask whether either task would plausibly touch one.

Beside each pairing in `lab-01-sort.md`, write a one-line flag: either `no shared-file risk` or `shared-file risk: <file>` naming the specific file at issue. Use the category names from chapter 02 — "barrel file" or "migration" or "manifest" — not vague terms.

**Checkpoint:** At least three of the eight should produce a specific shared-file flag (migration, barrel, serializer base). If none produces a flag, reread chapter 02's five categories — pairings 2, 3, and 6 each name a shared file directly in the pairing text, so missing all three means the categories are not loaded yet.

### Step 3 — Pick a bucket for each pairing (5 min)

Apply the chapter's rule to the two pieces of information you now have:

- **Parallel**: the one-sentence test completed cleanly in step 1 *and* step 2 produced `no shared-file risk`.
- **Parallel-with-care**: the one-sentence test completed cleanly in step 1, but step 2 found a shared-file risk that can be put on a forbidden list (chapter 02) and handled in a serializing step. The pairing is still parallel-shaped; it just needs a specific contract clause.
- **Sequential**: either the first blank of the one-sentence test could not be filled, *or* the shared-file risk is central to both tasks' scope (you cannot complete the work without both agents editing the shared file). Chapter 01 §"When parallel loses" is the diagnostic — shared critical files, design-ambiguous tasks, serialised-review dependencies, saturated reviewer bandwidth.

Write the bucket and a one-sentence reason next to each pairing.

**Checkpoint:** Every pairing now has three marks: the completed sentence (or the gap), the shared-file flag, and the bucket. If your bucket and your step-1 blank disagree — "parallel" bucket but the first blank was empty — one of the two steps was sloppy; redo it before continuing.

### Step 4 — Compare against the worked expectation (5 min)

Open the "Worked sort" table below (only *after* you have finished step 3) and compare row by row.

For every pairing where your bucket differs from the worked expectation, decide — before changing your answer — whether yours is a defensible judgement call or whether you misapplied the test. Pairings 3, 6, and 7 are the three worth most of your attention; each is a close call and the worked expectation explains why it tilts the way it does.

## Worked sort

Do not read this until you have finished step 3.

| # | Case (first blank) | Shared-file risk | Bucket | Why |
| - | ------------------ | ---------------- | ------ | --- |
| 1 | independent subsystems | no shared-file risk | **parallel** | Two services with disjoint trees and no shared config touched by either task. The classic chapter 01 case 1. |
| 2 | — (no case fits cleanly) | shared-file risk: two new migrations, shared `app/api/serializers/base.py` | **sequential** | Both tasks require a new migration (chapter 04's hard rule: migrations are one-branch-at-a-time) *and* both edit a shared serializer base. Looks like "independent subsystems" but the shared critical files make it chapter 01 §"When parallel loses" verbatim. |
| 3 | embarrassingly-parallel refactor | shared-file risk: `money/__init__.py` barrel | **parallel-with-care** | Both renames are per-call-site refactors (chapter 01 case 4), but the barrel file re-exports both helpers. The forbidden-list clause from chapter 02 handles it — forbid the barrel for both agents, do the barrel edit in a serializing step (one agent, after both renames land). |
| 4 | prototyping multiple approaches | no shared-file risk (one will be discarded) | **parallel** | Chapter 01 case 3: same goal, intentionally different implementations, you accept only one. The pairing text is explicit that one will be thrown away, which is the chapter's required condition for this case. (You still need a decision rubric *before* the diffs arrive — Exercise 02's discipline — but the pairing is parallel-shaped.) |
| 5 | independent-review branches | no shared-file risk | **parallel** | Two unrelated lint fixes in two services that would get two PRs and two reviews anyway (chapter 01 case 2). Parallelising costs only the briefing overhead. |
| 6 | embarrassingly-parallel refactor | shared-file risk: `cli/commands/__init__.py` barrel | **parallel-with-care** | Same shape as pairing 3 — mechanically independent per-file work with one shared barrel. Forbidden-list clause fixes it; both tasks avoid the barrel and the public-symbol wiring happens in a serializing step. |
| 7 | — (no case fits cleanly) | no shared-file risk | **sequential** | Both tasks are "investigate, then fix if cheap" — chapter 01 §"When parallel loses" names "design-ambiguous tasks" and "the review of one informs the brief of the other" as sequential shapes. Two open investigations in parallel will each produce a diagnosis you have to read to decide the next step; the work you save on the agent clock is paid back in the serial reading you cannot skip. Chapter 03's "when not to go background" section flags the same shape. |
| 8 | embarrassingly-parallel refactor | no shared-file risk | **parallel** | Chapter 01 case 4's textbook form: the same mechanical change over N independent files, partitioned by non-overlapping trees. No barrel file is edited by either task (the pairing is explicit about this). Merge is concatenation; review is spot-check-plus-greenlight. |

If you bucketed pairing 2 or pairing 7 as **parallel**, reread chapter 01 §"When parallel loses" — both are the chapter's exact failure shapes (shared critical files, design ambiguity). If you bucketed pairings 1, 5, or 8 as **sequential**, reread §"The four cases where parallel wins" — you are being too strict with the first blank.

## Expected output

A `lab-01-sort.md` file containing eight numbered entries, each with: the completed one-sentence test (or the gap), the shared-file flag, the bucket, and one sentence of justification. A short tally at the bottom — "N parallel, N parallel-with-care, N sequential" — makes the shape of your sort easy to review.

Suggested entry shape:

```markdown
3. "The second agent is worth running because this is an embarrassingly-parallel
    refactor, and it will not conflict with the first because A touches only
    `format_money` call sites and B touches only `parse_cents` call sites,
    with `money/__init__.py` forbidden for both."
   shared-file risk: `money/__init__.py` barrel
   parallel-with-care — forbidden-list clause + serializing barrel edit
```

## Final checkpoint

Answer at the bottom of `lab-01-sort.md`:

1. Which single pairing was hardest to place, and which specific sentence-blank or shared-file category decided it? (Expect pairing 3, 6, or 7.)
2. If you had reflexively bucketed every pairing as **parallel** (the common over-correction after reading chapter 01), which two pairings would have cost you the most, and which specific chapter-04 failure mode would have fired on each?

If you can answer both without reopening the chapter, the one-sentence-test reflex is wiring. If you had to reopen, reread chapter 01 §"A diagnostic: the one-sentence test" and redo step 1 — that is the step this lab is built around.

## Why this works

The one-sentence test is where chapter 01 lands in practice. It is also the step most engineers skip, because the alternative — "launch both agents and see what happens" — produces apparent progress immediately. Skipping the test is cheap when the pairing really is one of the four cases (you spent five seconds not saying a sentence) and expensive when it isn't (a silent migration conflict, a review queue that stretches past bedtime). Practising the sort on a supplied list, with the right answers visible only after you commit, is how you build the muscle to finish the sentence out loud before you spawn. By the time you reach Exercise 01, the "is this a parallel shape?" question is already answered — you are spending your energy on the contract and the briefs, not on recognising that a sort is needed.
