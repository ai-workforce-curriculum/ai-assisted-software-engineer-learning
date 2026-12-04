# Lab 01 — Sort Rules to the Right Surface

> **Module:** mod-004-repository-level-context · **Duration:** ~30 minutes · **Format:** guided classification drill with worked expectations

## Objective

Take a supplied list of fifteen candidate rules and sort each one into the surface where it should live — **the brief**, **the repo-instructions file**, **a skill**, **a hook**, or **a slash command**. This lab isolates the "which surface" decision from chapter 01 so that when you sit down to write real artifacts in the exercises, the sort step is already automatic.

The failure this lab closes is the one every team hits once: every rule ends up in `CLAUDE.md` because `CLAUDE.md` is the easiest file to edit. The result is a bloated repo-instructions file, empty skill and hook directories, and an agent that cannot tell the standing rules from the situation-specific ones. Deliberate practice on the sort — before you're attached to any particular artifact — is what prevents that.

This lab is distinct from the module's exercises:

- [Exercise 01](../exercises/exercise-01-exercise-01-write-a-claudemd.md) asks you to write a real `CLAUDE.md` for a real repo and A/B-test it. This lab supplies the candidate rules so that the only move is routing.
- [Exercise 02](../exercises/exercise-02-exercise-02-encode-a-repeated-correction-as-a-skill.md), [03](../exercises/exercise-03-exercise-03-wire-a-stop-hook.md), and [04](../exercises/exercise-04-exercise-04-design-a-slash-command.md) each ask you to pick and build **one** artifact end-to-end. This lab touches all four surfaces at once but writes none of them — the move is classification.

## Prerequisites

- [Chapter 01 — Context Lives in Two Places](../01-context-lives-in-two-places.md) read, especially §"Two kinds of context", §"Side by side", and §"Where session-persistent context lives".
- Chapters 02–05 skimmed so you know what each surface's output looks like. You do not need chapters 06–07 for this lab.
- A scratch directory for your answers. No real repo required.

## Starting artifacts

Create `lab-01-rules.md` in your scratch directory and paste the list below. **Do not** edit the list yet. Create a second empty file `lab-01-sorted.md` where you will write your sort.

```markdown
# Lab 01 — Candidate rules

1. "This repo uses pnpm. Never invoke `npm` or `yarn`."
2. "Add a `--dry-run` flag to the `sync` command that prints the plan and exits 0 without writing."
3. "Before any `git push` runs, deny the command unless a `PUSH_APPROVED=1` flag is set in the environment."
4. "When the current PR needs a review, generate a summary of the diff, group comments by subsystem, and leave a draft markdown file at `docs/reviews/DRAFT.md`."
5. "Tests live beside the source file as `*.test.ts`, not under a top-level `tests/` directory."
6. "For this task, touch only `src/commands/sync.ts` and its test file."
7. "`src/generated/` is machine-generated. Never edit by hand."
8. "When the user types `/scaffold-endpoint-test <path> <method>`, generate the three test files following the repo's endpoint-test convention and stop before running them."
9. "At the end of every session, write a session summary — changed files, test status, any new TODOs introduced — to `.session/summary.md`."
10. "The plan output format for the new `--dry-run` flag should match the existing `plan --json` output."
11. "Secrets live in `.env.local`, which is gitignored. Never commit values from it."
12. "Run the migration dry-run, show me the SQL diff, wait for approval, then apply."
13. "Before the agent writes to any file under `vendor/`, deny the write — that tree is a vendored fork."
14. "Out of scope for this task: changes to the config loader."
15. "Done when the new flag is documented in the README."
```

Read the list once end to end before you start sorting. A sort that works for rule 1 and rule 15 both needs the same test applied to every rule in between.

## Steps

### Step 1 — Apply the "next task in this repo" test to every rule (5 min)

For each of the fifteen rules, apply the test from chapter 01 §"Two kinds of context":

> If the same sentence is true for the *next* task in this repo, it belongs in session-persistent context. If it is only true for *this* task, it belongs in the brief.

Beside each rule number in `lab-01-sorted.md`, write **brief** or **session-persistent** — nothing more. Do not pick a specific surface yet. The point of this step is to isolate the first cut before you make the finer-grained call.

**Checkpoint:** You should have five or six rules marked **brief** and the remainder marked **session-persistent**. If every rule ended up in one bucket, you have not applied the test rule-by-rule — rewind and try each one in isolation.

### Step 2 — Split the session-persistent bucket into four surfaces (10 min)

Chapter 01 §"Where session-persistent context lives" names four surfaces and the one question each answers:

- **Repo-instructions file** — "what should the agent always know?"
- **Skills** — "what should the agent know how to *do*?"
- **Hooks** — "what must the harness enforce no matter what?"
- **Slash commands** — "what should the user be able to trigger without retyping?"

For each rule you marked **session-persistent** in step 1, replace that marker with one of the four surfaces above. Three prompts help when you are unsure:

- If the rule is a *fact* the agent should know — a path, a convention, a non-goal, a taste call — it is repo-instructions.
- If the rule is an *ordered procedure* with named steps and a review gate the agent runs when invoked by name, it is a skill.
- If the rule must fire regardless of what the agent or user wants, and its outcome is allow / deny / modify — it is a hook.
- If the rule is a *user-typed shortcut* that expands to a longer prompt the agent then executes, it is a slash command.

**Checkpoint:** Every rule in `lab-01-sorted.md` now has exactly one of five labels: **brief**, **repo-instructions**, **skill**, **hook**, or **slash command**. Count your buckets. If every session-persistent rule ended up as **repo-instructions**, you have hit the failure this lab is designed to prevent — go back and try the three prompts again. The expected distribution for this list is roughly four repo-instructions, two skills, three hooks, one slash command, and five brief rules.

### Step 3 — Write one sentence of justification per rule (10 min)

Beside each label, add one short sentence naming the test you used. Keep each justification to one line. Examples of the altitude:

- `brief` — "True only for this specific task; the scope line names a file one time."
- `repo-instructions` — "Standing fact about the repo; true for every future task."
- `skill` — "Ordered procedure with a named output and an explicit review gate."
- `hook` — "Must run whether the agent cooperates or not; enforces blast radius."
- `slash command` — "User-triggered shortcut; the user picks when it fires, not the agent."

**Checkpoint:** Every justification cites either a *property of the rule* (standing vs task-specific, user-triggered vs agent-chosen, enforcement vs suggestion) or a *property of the surface* (reviewable steps, allow/deny semantics, shortcut expansion). If a justification is only "this feels like a CLAUDE.md line," rewrite it — "feels like" is not the sort test.

### Step 4 — Compare against the worked expectation (5 min)

Open the "Worked sort" section below (only *after* you have finished step 3) and compare label by label. For each rule where your label differs from the worked expectation, do **not** immediately rewrite your sort. First decide: is the difference a defensible judgement call, or did you apply the wrong test?

Some rules in this list are genuinely close calls and can be routed to two surfaces with a defensible reason. Rules 4 and 12 are the two worth most of your attention — the worked sort explains why each one tilts one way, and a well-reasoned other-way is acceptable.

## Worked sort

Do not read this until you have finished step 3.

| # | Label | Why |
| - | ----- | --- |
| 1 | repo-instructions | Standing rule about the package manager; true for every future task. Classic chapter 01 side-by-side example. |
| 2 | brief | Names the task itself; only true for this task. |
| 3 | hook | Must fire whether the agent cooperates or not; `git push` is irreversible against a shared branch and belongs behind a fail-closed gate (chapter 04 §"Prefer fail-closed for blast radius"). |
| 4 | skill | Ordered procedure with named inputs, an explicit output file, and the implied stop-for-review before anything is posted. Fits the chapter 03 release-notes shape. |
| 5 | repo-instructions | Convention the team enforces in review; agent would not infer it from file layout. |
| 6 | brief | Task-local scope line; next task will touch different files. |
| 7 | repo-instructions | Security boundary / non-goal; standing fact about generated code. (A hook that denies writes to `src/generated/` would also be defensible — see rule 13 for that pattern.) |
| 8 | slash command | User-typed shortcut with a small argument surface; expands to the three-test-files prompt. Chapter 05's worked example. |
| 9 | hook | Runs on a lifecycle event (session end), not at user or agent request; produces an artifact the next session can read. Chapter 04 §"Stop hooks". |
| 10 | brief | Names the specific output format for *this* flag; the format itself may be a convention, but the pointer is task-local. |
| 11 | repo-instructions | Standing security boundary; true across every task. |
| 12 | skill | Ordered procedure (dry-run → show diff → wait → apply) with an explicit review gate. Could also be a slash command if the engineer wants to trigger it by name; if you labelled it slash command, the justification is "I want to pick when it fires, not the agent." Both defensible. |
| 13 | hook | Pre-write enforcement on a specific path; must happen regardless of agent intent. |
| 14 | brief | Non-goal scoped to this task; next task may legitimately touch the config loader. |
| 15 | brief | Acceptance criterion for this task; the documentation requirement for other flags lives elsewhere. |

If you labelled any of rules 1, 5, 7, 11, or 14 as **brief** — or any of rules 2, 6, 10, 14, or 15 as a session-persistent surface — reread chapter 01 §"Side by side" before continuing. Those are the rows where the test most obviously decides the sort.

## Expected output

A `lab-01-sorted.md` file in your scratch directory containing fifteen numbered lines, each with one label from {brief, repo-instructions, skill, hook, slash command} and one sentence of justification. A rough count at the bottom of the file — "N brief, N repo-instructions, N skill, N hook, N slash command" — makes the shape of your sort easy to review.

## Final checkpoint

Answer in one or two sentences at the bottom of `lab-01-sorted.md`:

1. Which single rule was hardest to place, and what test decided it?
2. If you had sorted *every* rule as **repo-instructions** (the common failure mode), which three rules would have caused the most trouble, and why? ("`git push` cannot be enforced by a text file" is the shape of a good answer.)

If you can answer both without reopening the chapter, the sort reflex is wiring. If you had to reopen it, reread chapter 01 §"Where session-persistent context lives" and redo step 2 — that is the step this lab is built around.

## Why this works

The surfaces in this module overlap — most teams' first real `CLAUDE.md` contains at least one line that should have been a hook and one line that should have been a skill. Practising the sort on a supplied list, before you are attached to any particular artifact, teaches the test as a reflex instead of a decision. By the time you pick a real correction for Exercise 02 or a real stop hook for Exercise 03, the "is this actually the right surface?" question is already answered — you are spending your energy on the content, not on which file to open.
