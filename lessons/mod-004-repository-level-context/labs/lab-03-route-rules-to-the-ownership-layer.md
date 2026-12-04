# Lab 03 — Route Rules to the Right Ownership Layer

> **Module:** mod-004-repository-level-context · **Duration:** ~30 minutes · **Format:** guided routing drill against a supplied backlog of candidate rules

## Objective

Take a supplied backlog of twelve candidate context rules and route each one to the right **ownership layer** — individual engineer, team, or platform team — using the one question from [chapter 07](../07-the-repo-context-ownership-model.md). For every rule you also decide whether it is ready to sit at that layer today or is still earning its place at a narrower layer first.

The failure this lab closes is the one chapter 07 names: rules written at the wrong layer. A personal preference ends up in `CLAUDE.md` and makes taste calls for a team that did not agree. A compliance rule ends up in one team's hook and quietly diverges across the org. A platform default gets pushed down when nobody wanted it and gets routed around. Each misplacement costs the team a small tax forever. Practising the layer sort on a supplied backlog teaches the question as a reflex, which is cheaper than the cleanup.

This lab is distinct from the module's exercises:

- [Exercises 01–04](../exercises/) each ask you to *write* one artifact end-to-end (a `CLAUDE.md`, a skill, a hook, a slash command). None of them asks you to decide **what layer** that artifact should live at. Chapter 07 is explicitly the chapter with no corresponding exercise; this lab is where the layer-ownership move lands.
- [Lab 01](lab-01-sort-rules-to-the-right-surface.md) drills *which surface* a rule belongs on (brief / repo-instructions / skill / hook / slash command). This lab drills *which layer* (individual / team / platform). Surface and layer are orthogonal — a hook can live at any layer; a slash command can live at any layer — and chapter 07 is the chapter that separates them.

## Prerequisites

- [Chapter 07 — The Repo-Context Ownership Model](../07-the-repo-context-ownership-model.md) read end to end, especially §"The three layers", §"Why the distinction matters" (the three misplacement failure modes), and §"The promotion path".
- [Chapter 06 — Context as Code](../06-context-as-code.md) skimmed, especially §"Deprecating stale context" — the promotion path reads better when you have the deprecation path in your head too.
- Lab 01 completed is helpful but not required. The surface and layer sorts stack cleanly; this lab works without the surface vocabulary.

## Starting artifact

Create `lab-03-backlog.md` in your scratch directory and paste the list below. Do not edit the list. Create an empty `lab-03-routing.md` where you will record your decisions.

```markdown
# Lab 03 — Candidate rules awaiting a home

Context: Acme Co. is a 180-engineer SaaS company with a two-person platform team,
nine product teams, and roughly 35 engineers writing code against AI-assisted
agents daily. The platform team ships a default harness config to every repo
and a catalog of three default slash commands. There is no org-wide skills
catalog yet. Each of the twelve rules below is sitting in someone's notes
file waiting for a home.

1. Priya (a senior engineer on the Widgets team) has started typing
   "summarise your plan before editing anything" at the top of every brief.
   Nobody else on the team has asked for this behaviour.

2. Three teams (Widgets, Checkout, Reports) have independently written a
   pre-tool-use hook that scans shell commands for AWS secret-access-key
   patterns. Two of them also catch Stripe keys; one does not. None catch
   the new internal-token format security rolled out last month.

3. The Widgets team's `CLAUDE.md` has a line: "Tests live beside the source
   file as `*.test.ts`." This is specific to the Widgets codebase. The
   Checkout team's convention is `test/foo.test.ts` under a sibling
   directory.

4. A junior engineer on Reports keeps correcting the agent to use the
   internal `pretty_log` function instead of `print`. They have corrected
   this five times this month. The same correction has come up in two code
   reviews on the Reports codebase, and once on the Widgets codebase.

5. Legal has mandated that no code the agent writes may include a
   particular competitor's product name as a string literal or in a
   comment. This applies to every repo in the company.

6. Marco likes the agent to use British spelling in commit messages. He has
   not raised this as a team norm.

7. The Checkout team ships a slash command `/scaffold-checkout-flow` that
   generates a four-file scaffold matching their internal checkout-flow
   convention. The command assumes the Checkout codebase's directory layout
   and would produce nonsense in any other repo.

8. The platform team currently ships a default rule to every repo:
   "test files must be named `test_foo.py`". The Widgets team's convention
   is `foo_test.py`; they disabled the rule in their repo. The Reports team
   wrote a workaround skill that renames files after generation. The
   Checkout team is quietly ignoring it; their agents are producing
   mismatched filenames.

9. An agent-session stop hook that writes `.session/summary.md` with the
   changed files, test status, and any new TODOs. The Reports team has one
   version; the Widgets team has a near-identical version with one extra
   field. No other team has one.

10. A pre-commit hook that runs the formatter and fails if the diff
    changes. Every team in the company has a version of this, slightly
    different. All of them run on roughly the same command.

11. A hook that blocks any git push without an approved PR — only applies
    to the two codebases that are customer-facing (Widgets and Checkout);
    internal tools and the data pipeline repos push freely to main.

12. A `CLAUDE.md` note on the Widgets repo saying "the `experimental/`
    directory is a scratch area; agents should not read from it unless
    explicitly asked." No other repo has an `experimental/` directory.
```

Read the backlog once end to end before you start routing. The layer sort depends on the organisation context at the top — a rule that is "platform" at Acme might be "team" at a 30-person company with no platform team at all.

## Steps

### Step 1 — Apply the three sub-questions to every rule (10 min)

Chapter 07 §"The question to ask" gives one question (*"At what layer does this belong?"*) and three sub-questions that decide it. For each of the twelve rules, write the three answers beside the rule number in `lab-03-routing.md`:

- **Who feels the consequences if this rule is wrong?** Me alone? One team? Everyone?
- **Who should be able to change this rule later?** Me alone? A pull-request reviewer? A platform team ticket?
- **Have I seen this problem more than once, outside my own work?** If no, start at the individual layer.

Keep each answer to a few words. Example for rule 1:

```
1. Consequences: Priya alone (no teammate has asked).
   Change control: Priya alone.
   Seen elsewhere: no.
   → Individual.
```

**Checkpoint:** Every rule has three one-line answers and a layer label. If you skipped the sub-questions and jumped to a layer, redo the rule — chapter 07 says the question costs ten seconds and the misplacement costs weeks; this is the ten-second step.

### Step 2 — Flag each rule for promotion readiness (10 min)

For every rule you labelled **team** or **platform**, add one more line: *is it ready to sit at that layer today, or is it still earning its place at a narrower layer first?*

Chapter 07 §"The promotion path" is explicit that broader scope is earned, not assumed. Three readiness checks:

- **Individual → team:** at least one other engineer has independently hit the same problem. One repeat is not enough; a pattern is.
- **Team → platform:** at least two teams have independently implemented the rule, *and* the rule applies to all teams (not just the two that happened to write it).
- **Platform → team** (demotion): the rule is being quietly ignored, routed around, or disabled by multiple teams. Chapter 07 says silent non-compliance is data, not a discipline problem.

Mark each rule as **ready-at-this-layer**, **promote-from-narrower**, or **demote-from-broader**. Example for rule 2:

```
2. Layer: platform.
   Readiness: promote-from-team. Three teams already implemented it; the
   rule applies to every repo in the org; a single platform-layer
   implementation fixes the subtly-different coverage.
```

**Checkpoint:** Rules that should move layers have the direction marked. Rules that are already correctly placed are marked ready-at-this-layer. If every rule is marked ready-at-this-layer, you are not using the promotion path — rules 2, 4, 8, and 10 all have a direction to move.

### Step 3 — Write the one-sentence rationale per rule (5 min)

Finish each entry with one sentence that would survive as a code-review comment. Not "this feels like a team rule" — a specific reason tied to the rule's content. Chapter 07 §"Why the distinction matters" gives the shape: name the layer, then the failure mode avoided.

Example for rule 5:

```
5. Platform, ready-at-this-layer. Legal mandate applying to every repo;
   platform hook gives one implementation with one update path and
   eliminates the subtly-different coverage failure mode.
```

**Checkpoint:** Every rationale either names a *failure mode* from chapter 07 (taste call made for people who did not agree, drift across repos, silent non-compliance) or a *property of the rule* (who feels it, who changes it, has it been seen elsewhere). Rationales that only name a layer without a reason are not finished.

### Step 4 — Compare against the worked routing (5 min)

Do not read the worked routing until step 3 is done.

## Worked routing

The numbers below are the defensible answer; genuine judgement calls are flagged.

| # | Layer | Readiness | Why |
| - | ----- | --------- | --- |
| 1 | Individual | ready-at-this-layer | One engineer wants it; no evidence of broader demand. Promote only after teammates independently hit the same gap (chapter 07 §"The promotion path"). |
| 2 | Platform | promote-from-team | Three teams, different coverage, no team catches the new token format. Canonical "team rule that should be a platform rule" — chapter 07 uses almost this exact scenario. |
| 3 | Team | ready-at-this-layer | Convention differs between Widgets and Checkout; a platform default would force one team to rename files or ignore the rule (chapter 07 §"Why the distinction matters", third failure mode). |
| 4 | Team | promote-from-individual | Five self-corrections *and* two review comments across two codebases is evidence of a pattern. Candidate for the Reports `CLAUDE.md` first; if it keeps coming up on Widgets, promote further after. |
| 5 | Platform | ready-at-this-layer | Legal mandate applying to every repo. Exactly the shape of a platform-owned pre-tool-use hook. |
| 6 | Individual | ready-at-this-layer | A single engineer's taste preference, not raised to the team. Classic "taste call for people who did not agree" risk if written higher. |
| 7 | Team | ready-at-this-layer | Specific to the Checkout codebase's layout; would produce nonsense in any other repo. Chapter 07 §"The three layers" describes exactly this case under *team*. |
| 8 | Team | demote-from-platform | Silent non-compliance across three teams (disabled, worked-around, ignored). Chapter 07 §"The promotion path" calls this out: *treat silent non-compliance as data, not as a discipline problem*. Move the default down; let teams pick the convention. |
| 9 | Team | ready-at-this-layer (today) | Two teams have variants; one more team adopting it would make it a candidate for platform promotion. For now, team-layer in each repo. (Defensible to call this "promote-from-team" already — it is a close call.) |
| 10 | Platform | promote-from-team | Every team has roughly the same hook; one platform implementation collapses the variation. The failure mode is drift across repos even though the rule is universal. |
| 11 | Team | ready-at-this-layer | Rule applies to two customer-facing codebases, not to internal or pipeline repos. A platform default would over-apply; keep it at team-layer on the two repos that need it. |
| 12 | Team | ready-at-this-layer | Repo-specific fact (the `experimental/` directory exists only in Widgets). Classic team-layer `CLAUDE.md` content. |

If your routing disagreed with rules 2, 5, 8, or 10, read chapter 07 §"Why the distinction matters" one more time — those four are the clearest illustrations of the three misplacement failure modes. If you disagreed with rules 3, 7, 9, or 11, your reasoning is probably defensible; the layer sort has genuine edge cases and the question is whether you can justify it.

## Expected output

A `lab-03-routing.md` in your scratch directory with twelve numbered entries, each containing:

- Three one-line answers to the sub-questions.
- A layer label (individual / team / platform).
- A readiness flag (ready-at-this-layer / promote-from-narrower / demote-from-broader).
- A one-sentence rationale that either names a chapter 07 failure mode or a property of the rule.

A short tally at the bottom — "N individual, N team, N platform; M promote-from-narrower, M demote-from-broader" — makes the shape of your routing scannable. The expected distribution on this backlog is roughly two individual, six team, four platform, with three or four promotion/demotion moves flagged.

## Final checkpoint

Answer at the bottom of `lab-03-routing.md`:

1. Which single rule, if misplaced one layer too high, would cause the most concrete harm, and what kind? (Taste call forced on a team that did not agree? Drift across repos? Silent non-compliance?)
2. Which single rule, if misplaced one layer too low, would cause the most concrete harm, and what kind?
3. If Acme Co. had *no* platform team yet, which two of your platform-labelled rules would move to team-layer, and what signal in the backlog tells you a platform team is now needed?

If you can answer all three without reopening chapter 07, the layer reflex is wiring. If you had to reopen it, redo step 1 — the sub-questions are the step chapter 07 is built around.

## Why this works

Surface (brief / repo-instructions / skill / hook / slash command) and layer (individual / team / platform) are two different decisions, and teams routinely conflate them. Every artifact in this module has both an answer — a slash command owned by the platform team is different from a slash command owned by a single team is different from a slash command owned by one engineer, even though the slash-command *shape* is identical. Practising the layer sort on a supplied backlog, separately from the surface sort, teaches the two moves as two muscles. By the time you ship your real exercises in this module, you will not accidentally commit a personal preference into the team `CLAUDE.md` or let a universal compliance rule sit at team-layer across three repos — the layer question costs ten seconds; the misplacement costs weeks.
