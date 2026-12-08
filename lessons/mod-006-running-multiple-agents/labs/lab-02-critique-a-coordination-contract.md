# Lab 02 — Critique a Coordination Contract: Find the Missing Clauses

> **Module:** mod-006-running-multiple-agents · **Duration:** ~45 minutes · **Format:** guided critique drill with worked expectations

## Objective

Take a supplied coordination contract — the kind a teammate would paste into a chat window and ask you to sign off on — and critique it against the four parts from chapter 02. For each of the four parts, decide whether the contract covers it, name the specific gap (if any), and name the chapter-04 failure mode that gap is going to produce if it is not closed. Produce a corrected contract at the end.

This lab isolates the **contract-quality** move: the thing that happens between "we agreed to run in parallel" and "we have a contract we can actually hand to two agents." Exercise 01 has you *write* a contract for a real parallel sprint; this lab is where you learn to look at a contract someone else wrote — including a contract you might have written yesterday and should re-read today — and tell a complete contract from a plausible-looking one, without needing to know the repo.

The failure this lab closes is the one that costs the most time on a parallel sprint: a contract that *looks* done (branches named, scopes written, merge order stated) but whose clauses have holes sized exactly to the chapter-04 failure modes. Those contracts get used, agents get spawned, and the holes show up at merge time as silent conflicts and three-hour reviews. The critique skill catches the holes before the agents launch.

This lab is distinct from the module's exercises:

- [Exercise 01](../exercises/exercise-01-exercise-01-partition-by-subsystem.md) and [Exercise 03](../exercises/exercise-03-exercise-03-background-agent-triage.md) have you *write* contracts for real sprints. This lab has you *critique* a supplied contract — no real repo involved, no new sprint run, just the reviewer-side pass that chapter 02's four-parts check is designed to carry out.
- [Lab 01](lab-01-sort-candidate-pairings.md) was about deciding *whether* to parallelise. This one is about deciding whether a contract that has already been drafted is actually ready to run against.

## Prerequisites

- [Chapter 02 — The Coordination Contract](../02-the-coordination-contract.md) read in full, especially §"Four parts of the contract", §"File-ownership partitioning", §"Merge choreography", §"Review-queue ordering", and §"When the contract says 'stop'".
- [Chapter 04 — Three Concurrency Failure Modes](../04-three-concurrency-failure-modes.md) read for the three failure modes by name — you will attribute each contract gap to one of the three.
- A scratch directory for your critique.

## Starting artifacts

Create `lab-02-contract.md` in your scratch directory and paste the contract below exactly as written. Do **not** fix it as you read. Create a second file `lab-02-critique.md` for your notes.

```markdown
# Parallel run 2026-12-09 — checkout + search

Two agents, two branches, same repo. We want to ship both by Friday.

## Agents

- **A:** Add a "save for later" button to the checkout flow. Files under
    `src/checkout/**`. Branch `feat/save-for-later`.
- **B:** Add a typeahead to the product search box. Files under
    `src/search/**`. Branch `feat/search-typeahead`.

## Merge order

We'll merge them in whatever order they're ready. Both are small enough
that the review should be quick either way.

## Review

Reviewer: me. I'll get to each one when I can.

## Integration

Each branch has its own CI on the PR. If both are green we're good.
```

Read the whole contract once end to end before you begin. It will *feel* complete — four headings, named branches, named scopes, a merge rule, a review rule, an integration note. Chapter 02's whole point is that the parts of the contract are exact, and that "something plausible under each heading" is not the same as "the four-parts check passes."

## Steps

### Step 1 — Score the contract against the four parts (10 min)

Chapter 02 §"Four parts of the contract" names them:

1. **Branch strategy** — where each agent commits.
2. **File-ownership partitioning** — what each agent is allowed to touch, including the forbidden list.
3. **Merge choreography** — what order the branches land and who rebases on whom.
4. **Review-queue ordering** — what order *you* read the diffs in.

For each of the four parts, score the supplied contract **present-and-complete**, **present-but-thin**, or **missing**. Write one sentence per part naming the specific gap (or affirming completeness).

Keep this step mechanical. Do not propose fixes yet.

**Checkpoint:** Expect at least two parts to score **missing** or **present-but-thin**. If every part scores complete, reread chapter 02's description of the four parts — the supplied contract is deliberately constructed to have specific holes in at least three of the four. If every part scores missing, you are being too harsh; the contract does name branches and does name scopes.

### Step 2 — Attribute each gap to a chapter-04 failure mode (10 min)

Chapter 04 names three failure modes:

- **Silent merge conflicts** — two branches edit the same system property without editing the same lines.
- **Duplicated review burden** — serial review is unplanned and fatigue degrades the later reviews.
- **Cost blow-up from overlapping scopes** — two agents redo the same discovery or produce overlapping work.

For every gap you flagged in step 1, name the failure mode (or modes) it is going to produce. Where a gap maps to more than one failure mode, name both. Write a one-sentence prediction in the form "if this ships as-is, X will happen because Y clause is missing."

**Checkpoint:** At least one gap should point at **silent merge conflicts** (the forbidden-list gap) and at least one should point at **duplicated review burden** (the review-queue gap). If neither name shows up, the chapter-04 taxonomy is not yet loaded; reread chapter 04 §§1 and 2 before moving on.

### Step 3 — Flag anything that would trigger chapter 02's "stop" clause (5 min)

Chapter 02 §"When the contract says 'stop'" names four conditions that mean the run does not fit a parallel shape yet. Check the supplied contract against each:

- The forbidden list covers more than half the repo.
- You cannot cleanly describe each agent's scope without three sub-clauses.
- The merge order has a cycle (each branch rebases on the other).
- The review queue is already longer than two.

In your critique, note whether any of the four conditions are visibly firing or at risk of firing. If none are, say so explicitly — the fact that the run is *shaped right* even if the contract is incomplete is worth recording.

**Checkpoint:** For this particular contract, none of the four "stop" conditions should fire — the run is parallel-shaped, but the contract is under-specified. If you found a "stop" condition firing, name the specific line in the supplied contract that caused it; otherwise the critique is being imported from a different scenario.

### Step 4 — Write the corrected contract (15 min)

Draft a replacement for `lab-02-contract.md` using the template from chapter 02 §"Writing the contract down". The corrected contract must:

- Name each agent's branch strategy explicitly (feature branches off the same base, worktrees, or separate clones — chapter 02 §"Branch strategy").
- Include a **forbidden for both** list naming at least three specific files (one from each of the chapter 02 §"File-ownership partitioning" categories you can justify from the supplied text — dependency manifest, schema file, barrel, config, or CI file).
- State the merge order using the chapter 02 §"Merge choreography" default (smallest and safest first; the riskier rebases on main after). You will have to decide which of A and B is smaller/safer — justify it in one sentence.
- State a review-queue ordering rule using the chapter 02 §"Review-queue ordering" ranking (blast radius first, then expiry; small-first as the tiebreaker). Rank the two expected diffs under that rule.
- Name a post-merge integration test command and whose job it is to run it (chapter 02 §"Merge choreography" closes with "the last agent to land does the integration test run").

Keep the corrected contract to the five-to-fifteen lines chapter 02 prescribes. More lines are not better — a bloated contract is a sign the run is not shaped right.

**Checkpoint:** Compare the corrected contract against the chapter 02 template verbatim. Every part of the template should appear in your version. If you find yourself writing a sixth or seventh clause, re-read §"Writing the contract down" — the point of the contract is to be short and complete, not to be exhaustive.

### Step 5 — Compare against the worked critique (5 min)

Open the "Worked critique" section below only after step 4. Compare part by part.

For any disagreement, decide — before changing your critique — whether yours is a defensible call. The forbidden-list gap is the one every reviewer should catch; the review-queue gap is the one that is easy to miss because the supplied contract has a sentence under the "Review" heading. The merge-order gap is the tightest call — the supplied contract has a merge rule, just the wrong one.

## Worked critique

Do not read this until you have finished step 4.

### Part 1 — Branch strategy

**Score:** **Present-but-thin.** The contract names each agent's branch (`feat/save-for-later`, `feat/search-typeahead`) but does not say whether the two agents run against the same checkout, two worktrees, or two clones. Chapter 02 §"Branch strategy" is explicit that the filesystem layout is part of the contract because the choice between worktrees and separate clones changes what each agent can see. For foreground agents sharing a repo (Claude Code, Codex CLI), this ambiguity is the first place a run goes off the rails.

**Failure mode on gap:** Risk of **silent merge conflicts** if the two agents end up sharing a working tree and clobber each other's uncommitted state; also **cost blow-up** if they re-read the same files from scratch because each is pointed at a different clone.

### Part 2 — File-ownership partitioning

**Score:** **Missing.** The contract names scope prefixes (`src/checkout/**`, `src/search/**`) but no forbidden list. Chapter 02 §"File-ownership partitioning" is explicit that "'in scope' tells the agent where to work; 'do not touch' is the binding promise that lets agent B assume agent A's diff won't appear under its feet." A checkout button and a search typeahead will plausibly both touch `package.json` (new frontend dependency), the shared `src/components/Button.tsx`-style barrel, the application-level styles, and possibly the OpenAPI schema if either exposes a new endpoint — none of which the contract has forbidden.

**Failure mode on gap:** **Silent merge conflicts**, the chapter-04 failure mode 1, in its most common form. If either agent bumps a dependency in `package.json` and the other adds one, the merge will be textually clean and the running tree will be wrong. Also **cost blow-up**: without a forbidden list, both agents will read the shared files to orient themselves, paying for the same discovery twice.

### Part 3 — Merge choreography

**Score:** **Present-but-thin.** The contract says "whatever order they're ready" — that is a merge rule, but it is the specific rule chapter 02 warns against: *"'We'll see when they come back' is not an answer; it is an admission that you are going to hand-patch a conflict."* The default chapter 02 prescribes is **smallest and safest first; riskier rebases on main** — and there is no mention of who rebases on whom, no integration-test clause tied to the final merge, no rebase-don't-merge-back-and-forth rule.

**Failure mode on gap:** Risk of **silent merge conflicts** amplified by whichever branch merges second getting a surprise rebase against an updated main; also **duplicated review burden** if both branches land on the review queue at the same moment and have to be reviewed back-to-back (chapter 04 failure mode 2).

### Part 4 — Review-queue ordering

**Score:** **Missing.** "I'll get to each one when I can" is not an ordering rule; it is an acknowledgement that there is no ordering rule. Chapter 02 §"Review-queue ordering" names the ranking explicitly: *"Rank by blast radius, then by expiry. If both diffs are equally urgent, review the smaller one first."* The contract names none of this.

**Failure mode on gap:** **Duplicated review burden** (chapter 04 failure mode 2), in the sub-variant chapter 04 calls "shallow review under pressure" — when the queue is undefined, you review whichever diff caught your eye first, which is rarely the diff that most needs to be first. If the two diffs land together, back-to-back review fatigue will degrade the second review, and a defect caught in the first will slip through the second.

### Chapter 02 §"stop" conditions

None are firing. The forbidden list is not obviously larger than half the repo; each scope is cleanly describable in one clause; no rebase cycle exists; the review queue is two. The run is parallel-shaped. The contract is under-specified, which is fixable; the run itself is not broken.

### A reasonable corrected contract

```markdown
# Parallel run 2026-12-09 — checkout + search

Agents:
- A: branch feat/save-for-later  — worktree ../repo-checkout
     scope: src/checkout/**, tests/checkout/**
- B: branch feat/search-typeahead — worktree ../repo-search
     scope: src/search/**, tests/search/**

Forbidden for both:
- package.json, pnpm-lock.yaml
- src/api/schema.graphql, migrations/**
- src/components/index.ts, src/styles/global.css

Merge order:
1. feat/save-for-later (smaller UI diff, no new backend wiring — lands first)
2. feat/search-typeahead (rebases on main after #1)

Review queue:
- Rank by blast radius first (either diff that touches a forbidden file is
  rejected, not merged); then by expiry; small-first as the tiebreaker.
- If both arrive together: feat/save-for-later first (smaller).

Integration test:
- `pnpm test && pnpm e2e` on main after step 2 — my job to run it.
```

This version names each of the four parts explicitly, keeps the forbidden list to the chapter 02 §"File-ownership partitioning" categories that plausibly apply (manifest + lockfile, schema, migrations, barrel, global styles), uses the chapter 02 default merge order with a one-sentence justification, states the review-queue ranking from chapter 02 verbatim, and closes with the chapter 02 §"Merge choreography" integration-run clause. Every part of the chapter 02 template appears. Total: twelve lines of content, inside the five-to-fifteen band.

The merge-order call between A and B is a judgement — either defensible one has to be named, not hand-waved. The worked answer picks A on the "smaller UI diff with no new backend wiring" grounds; if you picked B, state the reason, and both are acceptable as long as the contract names the order and the rebase direction.

## Expected output

A `lab-02-critique.md` file with:

- A four-part table or short section covering each of chapter 02's parts, each with its score (present-and-complete / present-but-thin / missing), its named gap (one sentence), and its predicted chapter-04 failure mode(s).
- A one-line note on whether any chapter 02 §"stop" condition is firing.
- A corrected contract (five to fifteen lines) matching the chapter 02 §"Writing the contract down" template.

Keep the whole file under one page. The critique's compactness is the point — you are proving that the four-parts check can be applied quickly, not writing an essay.

## Final checkpoint

Answer at the bottom of `lab-02-critique.md`:

1. If you were asked to approve the original contract with a **single-line revision request** — not a rewrite — what would the one line be? ("Add a forbidden list including `package.json`, the barrel file, and any schema file" is the shape of a good answer.)
2. In your own past parallel sprints (or past delegated two-task sprints that *should* have had a contract and did not), which of the four parts have you most often left out? What specific failure mode from chapter 04 did you hit, or almost hit, as a result?

If you can answer both without reopening the chapter, the four-parts reflex is wiring. If you had to reopen, reread chapter 02 §"Four parts of the contract" and redo step 1 — that is the step everything else in this lab turns on.

## Why this works

Contracts written in a hurry — or copy-pasted from a previous sprint — look complete because each of the four parts has *something* under it. Chapter 02's rule is that each part has to have the *right* thing under it, and the chapter-04 failure modes map one-to-one onto the specific wrongnesses that look like completeness. Practising the critique on a supplied, deliberately-flawed contract builds the "reviewer eye" for contracts that chapter 02 is trying to train, before you are attached to a contract you wrote yourself and have to be honest about redoing. The habit lands in Exercise 01 as "I apply the four-parts check to my own contract before I spawn the first agent," which is cheaper by two orders of magnitude than discovering the hole at merge time on a Friday afternoon.
