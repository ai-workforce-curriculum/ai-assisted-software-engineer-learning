# Quiz 01 — Repo-Level Context Fundamentals

> **Module:** mod-004-repository-level-context · **Chapters covered:** 01–07 · **Questions:** 11 · **Format:** single-best-answer multiple choice

Each question has exactly one best answer. The goal is to test *understanding* of what each chapter teaches, not recall of wording — most questions give you a short scenario and ask you to apply the chapter's rule.

Use this as a self-check before you start the module's exercises. If you miss more than two questions, reread the chapter named in the explanation under each answer before continuing.

---

## 1. Sorting context into the right place

You are drafting a brief and find yourself typing the sentence:

> "This project uses pnpm. Never invoke `npm` or `yarn`."

According to chapter 01, where should this sentence live, and what is the test you should have applied?

A. In the brief, because the agent reads the brief first and this is the most important line.
B. In the repo-instructions file, because the same sentence is true for the *next* task in this repo.
C. In the brief, because it describes a constraint on tool use and constraints always belong in the brief.
D. In neither — the agent will infer the right package manager from the lock file on disk.

## 2. Which surface answers which question

Chapter 01 names four surfaces where session-persistent context lives and pairs each with a single question it answers. Which pairing is correct?

A. Repo-instructions answers "what must the harness enforce?"; hooks answer "what should the agent always know?"
B. Skills answer "what should the user be able to trigger without retyping?"; slash commands answer "what should the agent know how to *do*?"
C. Repo-instructions answers "what should the agent always know?"; skills answer "what should the agent know how to *do*?"; hooks answer "what must the harness enforce no matter what?"; slash commands answer "what should the user be able to trigger without retyping?"
D. All four surfaces answer the same question — "what context does the agent need?" — and differ only in file format.

## 3. Writing a section of CLAUDE.md

A teammate's draft `CLAUDE.md` contains the following under the **Architecture** heading:

> "This service was originally a side-project by Priya in 2023. Over time it absorbed the billing module when the payments team was reorganised. Today it mostly handles invoicing but there are still some old payment endpoints that only Chen fully understands."

According to chapter 02, what is the main problem with this section, and what should it be rewritten to?

A. It is too short — add a paragraph on each module's intended future direction.
B. It is onboarding prose for humans. Rewrite it as a dense map of top-level directories, what each owns, and where the non-obvious seams are.
C. It names people, which is fine for human readers but a privacy problem. Remove the names and leave the history.
D. It belongs under **Taste calls**, not Architecture. Move it to the end of the file.

## 4. Where new conventions come from

Chapter 02 names a specific heuristic for deciding when a convention earns a line in `CLAUDE.md`. Which one is it?

A. Any convention written in the team's design document is already important enough — copy it verbatim.
B. If you have made the same pull-request review comment twice, it belongs in `CLAUDE.md`.
C. If the linter catches it, do not put it in `CLAUDE.md` — linters and rules files should not duplicate.
D. Any convention older than six months is proven and should be added.

## 5. Promoting a workflow to a skill

You have briefed the agent the same four-step migration procedure twice this quarter. According to chapter 03, is it time to write a skill? What is the deciding factor?

A. Yes — twice is enough; always encode after the second repeat.
B. No — the test is three repeats, and even then only if the procedure is checklist-shaped and each step is reviewable before the next runs.
C. Yes, but only if the procedure fits on one screen.
D. No — skills are only for one-step prompts. Multi-step procedures belong in CI.

## 6. A tempting but misdesigned skill

A teammate proposes a `ship-feature` skill that reads the current branch, runs the full test suite, generates a changelog entry, commits all unstaged changes, pushes the branch, and opens a pull request — all in one invocation, with no stops. Chapter 03 names exactly this shape as a pitfall. Which pitfall, and what is the fix?

A. "Prompt-in-a-file" — rewrite the body as numbered steps.
B. "Too general to ever fire" — rename it from `ship-feature` to `ship-payments-feature`.
C. "Hiding the review step" — add an explicit stop before anything irreversible (the push, the PR) so the engineer can review the diff and the changelog first.
D. "The living-document trap" — add a review date to the frontmatter.

## 7. Choosing a hook's blast-radius posture

You are wiring a pre-tool-use hook that fires before any shell command containing `DROP TABLE`. According to chapter 04, what posture should the hook take by default, and why?

A. **Log-and-continue** — the agent is supposed to think before running SQL; blocking would be paternalistic.
B. **Fail-closed** (deny by default, require explicit approval to proceed) — because the action is irreversible and the cost of a wrong allow is higher than the cost of one extra approval step.
C. **Prompt the human on every command, not just `DROP TABLE`** — consistency across commands beats targeted gating.
D. **Silent transformation** — rewrite `DROP TABLE` to `TRUNCATE` and let the command continue.

## 8. An anti-pattern hook

A team has a pre-tool-use hook that pops up a yes/no prompt for every shell command the agent runs — `ls`, `cat`, `grep`, everything. Chapter 04 names the specific failure this creates. What is it?

A. The hook is too slow; chapter 04 says hooks must run in under a second.
B. The hook teaches *learned helplessness*: the human presses "y" without reading, and the next real question gets the same reflex.
C. The hook is in the wrong lifecycle moment — this behaviour belongs in a stop hook, not pre-tool-use.
D. The hook violates the "log loudly when you modify" rule, because yes/no prompts are not loud enough.

## 9. Slash command versus skill

A teammate wants an agent-facing procedure that runs **only when they type `/review`** — never automatically, never when the agent decides a task "looks like" a review. According to chapter 05, which mechanism fits, and what is the distinguishing property?

A. A skill — because skills are the only mechanism that accepts arguments.
B. A hook — because hooks are the only mechanism the user can trigger directly.
C. A slash command — because a slash command is user-invoked (you pick it deliberately), whereas a skill is agent-picked when the situation matches.
D. Either one is equivalent; the only difference is where the file lives on disk.

## 10. Measuring whether a context change worked

Last week you added a line to `CLAUDE.md` about wrapping database migrations in a transaction. According to chapter 06, which of the following counts as a **hard signal** that the rule is doing its job?

A. "The last session felt faster." You are shipping more confidently this week.
B. Across the next few DB-change sessions, agents stopped asking "should I wrap this in a transaction?" — the question the rule was supposed to preempt.
C. The file is now longer, which means you have more context invested in the repo.
D. A teammate said in standup that CLAUDE.md is "really coming together."

## 11. Picking the right ownership layer

Three teams in your org each maintain their own repo-level pre-tool-use hook that scans shell commands for AWS secret-access-key patterns. Two of them cover Stripe keys; one does not. None of them cover the new token format security rolled out last month. According to chapter 07, which layer should this rule live at, and what failure mode is the current setup?

A. Individual layer — each engineer should maintain their own scanner; teams differ too much to share.
B. Team layer — the current setup is correct; each team's codebase has different needs.
C. Platform layer — this is "team rule that should be a platform rule"; the current setup produces subtly different security posture across repos and makes gaps invisible until an incident surfaces them.
D. No layer — secret scanning is CI's job and does not belong in agent context at all.

---

## Answer key

1. **B** — Chapter 01 §"Two kinds of context" gives this test verbatim: *if the same sentence is true for the next task in this repo, it belongs in session-persistent context*. The pnpm rule is the canonical example in the side-by-side table (§"Side by side"). A and C conflate "important" or "constraint-shaped" with "per-task"; D is the "agents drift in long threads" failure the chapter warns against.

2. **C** — Chapter 01 §"Where session-persistent context lives" lists the four surfaces and assigns each exactly one question. A swaps repo-instructions and hooks; B swaps skills and slash commands; D contradicts the chapter's whole framing.

3. **B** — Chapter 02 §"The anti-pattern" names "a wall of text copied out of the team's onboarding doc" as the most common failure and contrasts it with the dense, agent-shaped map the Architecture section should be. The chapter's §"Architecture tour" is explicit that three sentences per directory is often enough and that the agent is reading the section to decide which folder to open.

4. **B** — Chapter 02 §"Conventions the team enforces in review" states the heuristic directly: *if you've made the same review comment twice, it belongs in CLAUDE.md*. A fails the "real vs aspirational" test in chapter 06; C conflates linter rules with team conventions (both can belong); D confuses age with evidence.

5. **B** — Chapter 03 §"When a workflow is a good candidate for a skill" names three tests: three or more repeats, checklist-shaped, and each step reviewable before the next runs. All three must pass. Twice is "a coincidence"; three times is "a pattern." A promotes too early; C invents a screen-size rule the chapter does not give; D contradicts the chapter's core framing of a skill as an ordered procedure.

6. **C** — Chapter 03 §"Design pitfalls" names this shape as "hiding the review step" and specifies the fix: put an explicit stop before anything irreversible so the engineer can still see each step. A describes a different pitfall (long paragraph instead of numbered steps); B inverts the "too general" rule — `ship-feature` is reasonably specific; D describes the living-document trap, a different failure.

7. **B** — Chapter 04 §"Prefer fail-closed for blast radius" states this exactly: *for anything irreversible — a push to a shared branch, a production deploy, a `DROP` against a shared database — the hook should deny the action by default and require explicit approval to proceed*. A gets the posture wrong for an irreversible action; C creates the learned-helplessness anti-pattern from the same chapter; D violates "log loudly when you modify" — silent transformation is specifically called out as a failure.

8. **B** — Chapter 04 §"Interrupt only for what matters" and the §"Anti-patterns" bullet "Hooks that teach learned helplessness" name this exactly: a matcher that fires on every command trains the human to approve blindly, so the *next* question — the one that actually matters — gets the same reflexive "y." A, C, and D are real principles from the chapter but are not the specific failure in the scenario.

9. **C** — Chapter 05 §"Slash commands vs. skills" draws this line: *a skill is picked by the agent; a slash command is picked by you*. The practical rule is in the same section: if you want it to run whenever the situation calls for it, write a skill; if you want it to run only when you ask, write a slash command. A, B, and D invent properties the chapter does not support.

10. **B** — Chapter 06 §"Measuring whether it worked" classifies "did the agent stop asking the question the rule was supposed to preempt" as a **hard signal** and "the session felt faster" as a **soft signal** vulnerable to confirmation bias. C and D confuse investment or social proof with observed behaviour change.

11. **C** — Chapter 07 §"Why the distinction matters" uses almost this exact scenario as the worked example of "team rule that should be a platform rule," and spells out the failure mode: every codebase has subtly different security posture, the gaps are invisible until an incident surfaces them, and a single platform-layer implementation would cover all of them with one update path. A violates "who feels the consequences" (an org-wide concern); B accepts the current drift as correct; D exits the ownership model entirely.
