# Quiz 01 — Concurrent Agents Fundamentals

> **Module:** mod-006-running-multiple-agents · **Chapters covered:** 01–05 · **Questions:** 11 · **Format:** single-best-answer multiple choice

Each question has exactly one best answer. The goal is to test *understanding* of what each chapter teaches, not recall of wording — most questions give you a short scenario and ask you to apply the chapter's rule.

Use this as a self-check before you start the module's exercises. If you miss more than two questions, reread the chapter named in the explanation under each answer before continuing.

---

## 1. Spawning the second agent

You are about to launch a second agent alongside a first. Before you do, chapter 01 says you have to finish one specific diagnostic sentence out loud, with both blanks named concretely. Which option matches the chapter's rule?

A. *"The second agent is worth running because it will be faster, and it will not conflict with the first because they are different sessions."* — generic-but-accurate completions are enough to greenlight the spawn.
B. *"The second agent is worth running because \_\_\_ , and it will not conflict with the first because \_\_\_ ."* The first blank must name one of the four parallel-wins cases (independent subsystems, independent-review branches, prototyping approaches, embarrassingly-parallel refactors); the second must name a specific file-level scope statement (a path, a service name, a module boundary).
C. *"The second agent is worth running because the first agent is slow, and it will not conflict with the first because I will merge carefully."* — "I will merge carefully" counts as a valid second-blank completion so long as you believe it.
D. The sentence is a mnemonic for junior engineers; experienced practitioners can skip it once they can name the four cases from memory.

## 2. "Independent" subsystems that aren't

You have found two "independent" subsystems — an email-templating module and an unrelated reporting endpoint. Grepping confirms their source trees do not overlap. In the course of writing the two briefs you notice that each task will need to add one new Python dependency, which means both will edit `pyproject.toml`. According to chapter 01, what does this mean for the parallel run?

A. Nothing — the source trees are still disjoint; `pyproject.toml` is a project-level manifest, not a subsystem file, so it does not break "independent."
B. The subsystems are not independent *for the purpose of this run*. Treat `pyproject.toml` as forbidden territory for both briefs (chapter 02) — do the dependency edits in a serializing step owned by one hand — or drop back to sequential.
C. Independence is preserved as long as each agent adds a different dependency; the file conflict will be a textual one, which Git handles, so no coordination change is needed.
D. Carry on in parallel but add an integration test to catch the conflict after merge; chapter 04's post-merge test is the designed fix.

## 3. Reviewer bandwidth

A teammate argues for running five agents in parallel on five well-scoped, independent tasks because "the agents all run concurrently, so the elapsed time is bounded by the slowest agent." Chapter 01 gives a specific back-of-envelope rule and a specific failure shape this argument misses. Which option matches?

A. The teammate is right — with five genuinely-independent scopes, the slowest-agent bound holds; the only risk is cost.
B. One reviewer sustainably supervises two to three concurrent agents on well-scoped tasks. Beyond that the review queue backs up, agents idle waiting for feedback, and the "N× faster" fiction turns into "N agents, slower than one"; the elapsed time is bounded by *your* serial review throughput, not by the slowest agent.
C. Five is fine so long as the reviews happen the next morning; concurrency is a wall-clock property, not a throughput property.
D. Chapter 01 says the reviewer-bandwidth cap is six, with the first three being free; above six you need a second reviewer in the loop.

## 4. The four parts of the contract

Chapter 02 says a coordination contract has exactly four parts, and that **all four** must be written before the first agent starts. Which option lists all four correctly?

A. Goal, context, constraints, done — the mod-002 four-part brief shape, applied once at the top of the run.
B. Branch strategy, file-ownership partitioning, merge choreography, review-queue ordering.
C. Scope, forbidden list, rollback plan, cost budget.
D. Brief, agent assignment, CI command, merge button owner.

## 5. Shared-by-default files

Chapter 02 names several categories of files as "shared by default" — on the forbidden list of every agent in a parallel block, with any changes to them happening in a serializing step. Which option names the chapter's categories most accurately?

A. Anything under `tests/`, anything under `docs/`, and any file that imports more than three other files.
B. Dependency manifests (`package.json`, `pyproject.toml`, `go.mod`, `Cargo.toml`), schema/contract files (OpenAPI, GraphQL, Proto, migrations, generated clients), build/CI config (`Makefile`, `tsconfig.json`, `Dockerfile`, workflow YAML), barrel/index files (`__init__.py`, `mod.rs`, `index.ts`), and root-level config (`.env.example`, `settings.py`, `config/default.yaml`).
C. Only files larger than 500 lines; smaller files are cheap to re-merge so forbidding them costs more coordination than it saves.
D. Only files whose git-blame history shows edits from more than one team — ownership is the signal, not content type.

## 6. Merge choreography

You are planning a parallel run with two branches — `feat/billing` (a 400-line diff touching risky payment code) and `feat/pricing` (a 50-line diff adjusting a display helper). Chapter 02 names a default merge order. Which option matches the chapter's rule *and* its reasoning?

A. Merge `feat/billing` first because it is the riskier change — finishing the hard thing frees you to review the small one with fresh attention.
B. Merge `feat/pricing` first (smallest diff first, riskiest last); the small, obvious diff clears review quickly and goes in, so `feat/billing` rebases on the just-updated `main` — a cheaper rebase than the other direction, and one fewer thing to hold in your head.
C. Merge both into a long-lived integration branch and then into `main` at the end of the day; the integration branch keeps the history tidy.
D. Merge whichever finishes first — review-queue ordering decides who lands, not the plan.

## 7. The running-agent ledger

Chapter 03 names one habit as "if you only remember one thing from this chapter." Which option matches the habit *and* the chapter's reason for it?

A. Review every background diff twice — once for the brief, once for the forbidden-file list. The duplication is where the quality comes from.
B. Write the row in the running-agent ledger **before** you launch the agent, not after. The row is the acknowledgement that you've committed to review it; if you can't be bothered to write it, you should not launch the agent.
C. Use the same background-agent surface for every task in a sprint so your notification channel is predictable.
D. Keep the ledger in version control so the history of what you launched is auditable; medium matters more than timing.

## 8. Review without the run

A Copilot coding-agent PR lands on your desk from a task you briefed on Monday and did not watch. Chapter 03 names two signals you no longer get for free, and three compensations on the review side. Which option matches the chapter's compensations?

A. Trust the agent's harness log that the tests passed, merge quickly to keep the queue moving, and open a follow-up issue if anything breaks in production.
B. Read the diff with the brief next to it and ask per hunk whether each change is necessary or adjacent (adjacent = scope creep, delete-and-request-re-run); re-run the test suite in your own fresh checkout rather than relying on the harness log; check the files-changed list against the coordination contract's forbidden list.
C. Ask the agent for a summary of what it did and review the summary instead of the diff — summaries are faster and the agent knows its own work best.
D. Skip the review if CI is green on the branch — background agents that produce a green PR have already done the work a human review would do.

## 9. Silent merge conflicts

Two parallel branches merged cleanly into `main` with no textual conflict and green per-branch CI, but a test that passed on both branches now fails on `main`. One branch bumped a dependency in `package.json`; the other added a new dependency to the same file. Chapter 04 names this exact failure mode. Which option captures both *why* it happens and the layered fix?

A. It happens because Git's three-way merge is buggy for manifest files; the fix is to disable auto-merge for `package.json` and always resolve by hand.
B. It happens because "conflict" in Git is textual but concurrency failures are *semantic*: two branches edited the same system property (the dependency set) without editing the same lines. The fix is three layers used together — the forbidden-file list (dependency manifests are shared by default), a post-merge integration run from a fresh checkout (per-branch green CI is not sufficient), and the hard rule that migrations, dependency changes, and schema/contract files are one branch at a time.
C. It happens because the two agents lacked shared memory; the fix is to give both agents the same context file so they know what the other is doing.
D. It is an acceptable risk of parallel work — flaky tests on `main` after a double merge are expected, and the fix is to re-run CI until it passes.

## 10. Duplicated review burden

You held four concurrent agents in flight. All four diffs land in the same afternoon. You spent 45 minutes on diff 1, 40 minutes on diff 2, 25 minutes on diff 3, and 15 minutes on diff 4, and merged all four. A defect that would have been caught in diff 1's review slipped through diff 4's review. Chapter 04 names the sub-variant and the fix. Which option matches both?

A. **Shallow review under pressure** — the queue ages faster than you can clear it, so each successive review is skimpier; the fix is to cap the parallel degree (default two, three only with a scheduled review block and small, independent diffs), schedule the review block before launch rather than letting it arrive, review in the ordered order (blast radius then expiry) rather than the arrival order, and stop when fatigue shows.
B. **Model variance** — some agents produce higher-quality diffs than others; the fix is to pin everything to one agent/model so review quality is predictable.
C. **Context switching cost** — the fix is to review all four diffs in a single uninterrupted block so there is no switch between them.
D. **Review-tool deficit** — the fix is better diff-viewer tooling; chapter 04 names this as the primary cause of shallow review.

## 11. When to drop back to sequential

You have been running concurrent sprints for a while. Across your last three parallel sprints, the elapsed time has exceeded your serial baseline each time; review burden has grown roughly linearly with agent count rather than sub-linearly; integration failures have equalled clean merges. Chapter 05 names this pattern and the move it calls for. Which option matches?

A. Keep running parallel but add a second reviewer; the trend indicates a reviewer-bandwidth shortage, not a concurrency failure.
B. **Three consecutive sprints of flipped metrics** is the signal to drop back to sequential — the keyboard-back move for parallel. Dropping back is not a defeat; the AI-assisted software engineer compounds by making this call honestly, not by running as many agents as the tool allows.
C. The three sprints are noise; concurrency gains only show up at scale, so run more parallel sprints to smooth out the variance.
D. Switch agent products — the issue is the tool, not the discipline; chapter 05 recommends rotating products every three sprints.

---

## Answer key

1. **B** — Chapter 01 §"A diagnostic: the one-sentence test" gives the sentence verbatim and specifies both blanks: the first must name one of the four cases, the second must be "a specific file-level scope statement — a path, a service name, a module boundary." A and C accept exactly the generic completions the chapter rejects ("different sessions," "I will merge carefully"). D contradicts the chapter's entire framing — the sentence is the check against reflex spawning, not a mnemonic to be outgrown.

2. **B** — Chapter 01 §"Independent subsystems" names this verbatim: *"'Independent' that turns out to share a config file, a dependency pin, or an OpenAPI schema … If either agent will touch a `package.json`, a shared `settings.py`, a generated client, or the test-runner config, the subsystems are not independent for the purpose of this run. Treat those files as forbidden territory in the brief (chapter 02), or go sequential."* A misses that a shared manifest *is* a subsystem file for purposes of this contract. C is exactly the silent-merge-conflict shape from chapter 04 — the conflict will be semantic, not textual. D treats an integration test as a substitute for the forbidden list, not a complement — chapter 04 explicitly says the test is *in addition to*, not *instead of*, the forbidden list.

3. **B** — Chapter 01 §"The hidden cost: your attention is serial" gives the rule verbatim: *"one reviewer sustainably supervises two to three concurrent agents on well-scoped tasks. Beyond that, the review queue backs up, agents sit idle waiting for feedback, and the 'two is twice as fast' fiction becomes 'two is fifty percent slower.'"* The chapter's whole point is that elapsed time is bounded by the serial review, not by the slowest agent. A inverts the chapter's thesis. C mistakes deferred review for free review; a backed-up queue is the chapter's own failure case. D invents numbers the chapter does not give.

4. **B** — Chapter 02 §"Four parts of the contract" lists them in exactly this order and says "write all four before the first agent starts. Anything missing is a hole the work will leak through." A confuses the single-task brief shape from mod-002 with the multi-agent contract. C and D each list real-but-not-contract items; the contract is specifically about how two or more agents' work composes, not about the brief for any one agent.

5. **B** — Chapter 02 §"File-ownership partitioning" lists all five categories verbatim with examples ("Dependency manifests … Schema / contract files … Build / CI config … Barrel / index files … Root-level configuration"). A invents forbidden categories the chapter does not endorse. C uses size as a proxy, which the chapter never does — the chapter's categories are about *what the file controls*, not how many lines it has. D names a real heuristic (git-blame ownership) but is not the chapter's categorisation and misses most of the files the chapter explicitly flags (manifests, schemas, barrel files).

6. **B** — Chapter 02 §"Merge choreography" gives this as the workable default verbatim: *"smallest diff first, riskiest last. The small, obvious diff clears review quickly and goes in. The big, risky diff rebases on the just-updated `main`, which is a cheaper rebase than the other direction and gives you one fewer thing to hold in your head."* A inverts the rule by appealing to intuition; the chapter flags this exact "do the hard one first while you're fresh" pull as the thing the default is defending against. C invokes "long-lived integration branch," which the chapter names as a choice to *avoid*. D abandons the choreography entirely — the chapter says "'We'll see when they come back' is not an answer; it is an admission that you are going to hand-patch a conflict."

7. **B** — Chapter 03 §"The running-agent ledger" gives this verbatim: *"If you only remember one habit from this chapter: write the row before you launch the agent, not after. The row is the acknowledgement that you've committed to review it. If you can't be bothered to write the row, you should not launch the agent."* A and C name real habits but not the one the chapter singles out. D treats the medium (version control) as the point when the chapter is explicit that "the medium matters less than that it exists" — timing, not storage, is the habit.

8. **B** — Chapter 03 §"Review without the run" lists exactly these three compensations: read with the brief next to the diff and ask per hunk whether the change is necessary or adjacent, re-run the test suite in your own fresh checkout, and check files-changed against the forbidden list. A is the exact failure mode the chapter warns against ("you have only the harness's claim that they passed"). C treats a summary as a substitute for the diff — the chapter is clear the diff is what the review is on. D is the "losing track" failure at merge time — green CI on the branch does not catch silent conflicts (see chapter 04 failure mode 1).

9. **B** — Chapter 04 §"1. Silent merge conflicts" explains the semantic-vs-textual distinction in these exact terms: *"'Conflict' in Git is a *textual* notion … Concurrency failures are *semantic*: two branches edited the same system property without editing the same lines."* The three-layered fix (forbidden-file list, post-merge integration run, hard rule for migrations/dependencies/schemas) is the chapter's "The fix" section verbatim. A invents a Git bug the chapter doesn't claim. C misdiagnoses — the agents do not need shared memory; the *human* needed a contract. D treats the failure as acceptable, which is the exact posture the chapter is written to correct.

10. **A** — Chapter 04 §"2. Duplicated review burden" names **shallow review under pressure** as one of the two sub-variants: *"When the queue is long, you review each diff less carefully. The defect rate goes up, which means more follow-up loops, which means a longer end-to-end time *and* a worse diff at the end."* The fix bullets (cap parallel degree at two, schedule the review block, review in ordered order, stop when fatigue shows) are also verbatim. B, C, and D each redirect the fix to tooling, scheduling tricks, or model choice — the chapter is explicit that the failure is cognitive and the fix is a cap on degree plus scheduled review time, not a tooling improvement.

11. **B** — Chapter 05 §"When to stop" names **three consecutive sprints where parallel elapsed > serial baseline** as the first clear sign, and §"Honesty is the discipline" + the closing paragraph on "dropping back to sequential is not a defeat" are quoted in the option directly. A adds a reviewer rather than reducing agents, which the chapter does not recommend as the first move. C dismisses the trend as noise — the chapter explicitly says "Not noise; a trend." D redirects to tool choice, which chapter 05 does not endorse as a remedy for the pattern.
