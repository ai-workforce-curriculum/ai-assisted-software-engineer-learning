# Quiz 01 — Choosing the Loop

> **Module:** mod-008-the-keyboard-back-judgment · **Chapters covered:** 01–06 · **Questions:** 12 · **Format:** single-best-answer multiple choice

Each question has exactly one best answer. The goal is to test *understanding* of what each chapter teaches, not recall of wording — most questions give you a short scenario and ask you to apply the chapter's rule.

Use this as a self-check before you start the module's exercises. If you miss more than two, reread the chapter named under the answer key before continuing.

---

## 1. How many loops the module actually names, and which one is new

A teammate summarises chapter 01 as *"there are three loops — autocomplete, chat, and coding agent — and the module's job is to help you pick between them."* Chapter 01 corrects this framing on two counts: what the fourth loop is, and why it was left off mod-001's earlier list. Which option matches the chapter's framing?

A. There are three loops; hands-on is the fallback you reach for when the three loops fail, not a loop you choose on purpose.
B. **There are four loops: autocomplete, chat completion, coding agent, and hands-on.** Hands-on was deliberately left off mod-001's list because mod-001's job was to get you to delegate once; this module's inverse job is to make "I will type this myself" a first-class, chosen loop — not a confession you fall back to after the agent failed. Treating hands-on as a fallback is the fingerprint of someone whose loop choices default to whichever loop they used last.
C. There are five loops — the four above plus "autonomous engineer" — and chapter 01's point is to teach you to prefer the fifth.
D. The number of loops depends on your harness; chapter 01 is tooling-specific and does not commit to a count.

## 2. The four cost dimensions, applied to one task

You're deciding whether to use the coding agent on a one-hour refactor in a repo you know well. Chapter 01 names four cost dimensions to compare loops on and insists you weight them *per task*. Which option matches the chapter's framing of those four and how to weight them?

A. The four costs are attention, time, money, and risk, and they are weighted the same on every task — the agent is cheaper on all four for any task over ten minutes.
B. **The four costs are attention, wall-clock time, money, and risk — and the weighting depends on the task.** A throwaway prototype weights money and risk low; a production hotfix weights risk high; a learning task weights attention high *because learning is the output*. "More risky" is also the wrong frame — ask "what kind of risk, and am I set up to catch it?" because autocomplete-risk (a wrong token you Tab through), agent-risk (a diff you approve without reading), and hands-on-risk (a typo you'll catch in review) have different shapes.
C. The four costs are tokens, API spend, review time, and defects — three money metrics and one quality metric.
D. The four costs are speed, correctness, cost, and happiness; chapter 01's framing is a general productivity rubric, not loop-specific.

## 3. The four-question decision rule — what each question screens for

Chapter 01 closes with a four-question rule you run *before* each task. A new engineer argues it is a flowchart — "answer each question yes and you proceed, answer any no and you don't delegate." Chapter 01's framing is different, and the order matters. Which option matches?

A. It is a flowchart; any "no" means "do not delegate" and routes you to hands-on.
B. **The four questions screen different failures and route to different loops, not a single yes/no verdict.** (1) *Can I describe the right answer in a sentence?* — if no, you don't know what you'd accept; hands-on or **chat** for exploration (not automatic hands-on). (2) *Is the change smaller than the brief would be?* — if yes, type it. (3) *Will I verify in less time than it takes to write?* — if no, delegating is a fake win; simplify the task **or** write it yourself. (4) *Does the loop I'm defaulting to still fit, now that I've answered 1–3?* — if no, switch *before* you start, not after you've sunk twenty minutes in.
C. The four questions are a retrospective tool — you answer them after each task to score it, not before.
D. The four questions are the same as mod-001's "three signs for taking the keyboard back"; chapter 01 just renames them.

## 4. The three task shapes where briefing costs more than doing

Chapter 02 names three task shapes where delegation is a tax, not a leverage move. A teammate lists "complex tasks, risky tasks, and tasks you're not sure about" as the three. Chapter 02's three are specific and different. Which option matches the chapter's three, each with the diagnostic cue it uses?

A. Complex, risky, and uncertain tasks — the three are a general "high-stakes" list.
B. Boilerplate, config, and test tasks — the three are category-named by code type.
C. **(1) Very small mechanical edits** — you can describe the whole change in one imperative sentence ending in a filename and a line number; your IDE offers the refactor from a keyboard shortcut; the change is purely structural. **(2) Tasks where you don't know the right answer** — you can't write a Done section with testable criteria; you're in a debugging session and the stack trace points somewhere you've never looked; you're evaluating three options and haven't eliminated any. **(3) Tasks where verifying takes longer than writing** — you can write the change in your head faster than you can describe it; the code change is small but the system touched is large; most of what makes the change correct is context not in any file the agent will read.
D. Hotfixes, prototypes, and documentation — three categories where the chapter argues the agent cannot help at all.

## 5. The fan-out exception to shape 1

A teammate catches you about to type a rename by hand across 220 call sites and says "chapter 02 says to type small mechanical edits." Chapter 02 has a specific exception for exactly this shape. Which option matches the chapter's framing?

A. The teammate is right — chapter 02's advice is to type all mechanical edits by hand regardless of scale; discipline is the point.
B. **The exception is scale.** A single-call-site rename is a mechanical edit; a 300-call-site rename is not — the agent (or a scripted `sed`, or the IDE's rename refactor) is the right tool because at that scale the dominant cost is not describing the change, it is touching every file consistently. The threshold is roughly "more sites than you can hold in your head at once." Below it, type it; above it, delegate or script it.
C. Chapter 02 does not distinguish by scale — the test is whether the change is "structural," and a 220-call-site rename is still a structural change, so type it.
D. Any rename at all is shape 1 and belongs to the IDE; the agent is not for renames at any scale.

## 6. Shape 3 and the honest brief-vs-type estimate

You're deciding whether to delegate a twenty-line change in a subsystem with an interaction pattern that only shows up under a specific scheduled job. Your first estimate is "briefing takes five minutes." Chapter 02 names a sharper test and a specific honesty failure the test corrects. Which option matches?

A. Delegate anyway — the agent's briefing cost does not scale with verification complexity, so a five-minute brief handles any size verification.
B. Delegate if the system is well-tested — a passing test suite substitutes for the manual verification, so shape 3 collapses to shape 1.
C. **Estimate two numbers honestly: (1) brief + review time if you delegate, and (2) hands-on time if you type it. If (2) is less than (1), the task is shape 3.** The honesty move is specific: "briefing takes five minutes" is a lie if your real brief takes fifteen; use your own recent history as the ruler, not the aspirational brief you *wish* you wrote. The chapter also names the specific failure of this shape: hidden invariants — things that have to be true for the change to be safe — don't show up in the diff, so a cheap-to-produce *and* cheap-to-approve diff is a recipe for shipping a bug. Exercise 02 of the module is the calibration drill for this.
D. If verification is expensive, the correct response is to add tests first, then delegate — shape 3 never actually fires in a mature repo.

## 7. Delegating what you don't understand — the "two unknowns" fix

You hit a bug you cannot reproduce in a subsystem you inherited last week. You're tempted to brief the agent to "investigate the invoice calculation in `billing/invoices.py` and fix any bugs you find." Chapter 03 names this shape as anti-pattern 1 and prescribes a specific separation. Which option matches the chapter's framing?

A. Write a more detailed brief — chapter 03's fix is to be more specific in the brief about what "investigate" means.
B. **Separate the two unknowns.** (1) *Resolve the knowledge gap first* — read the code, reproduce the bug, use chat as a reference ("explain this code") not as an agent ("fix this code"). (2) *Write the one-sentence root cause* — if you can't, you don't have an answer yet; keep investigating. (3) *Only then delegate the implementation*, with one unknown instead of two, the agent executing a plan you own. (4) If step 1 reveals the knowledge isn't yours, the fourth loop is **escalate to a teammate**, not "try harder with the agent." Chapter 03 is explicit: the green test is a false ceiling — tests only check the invariants that were written down, and the ones in your head don't fire.
C. Keep the hedged "investigate" brief and run three agents in parallel; the majority answer across their diffs is the root cause.
D. Delegate anyway — the agent's confidence is cheaper to buy than your own, and sitting with "I don't know" looks like not working.

## 8. The sunk-cost rework trap and how to reset the bar

The agent returned a diff that is 80% right. You already briefed and corrected once. Fixing the remaining 20% would be another ten minutes of your attention; alternatively you can tell yourself "it's fine, I'll fix it later" and merge. Chapter 03 names this as anti-pattern 2 and prescribes a specific reset. Which option matches?

A. Merge and open a follow-up ticket — "it's fine, I'll fix it later" is the correct move as long as the ticket is logged.
B. Trust the agent's summary — if the diff summary says "done," the 20% you noticed is probably in scope of the "done" claim.
C. Keep correcting until the diff is 100% right — chapter 03's rule is that any shaky diff must be driven to completeness within the same loop, never abandoned.
D. **Three moves, in order.** (1) *Name the remaining gap in one sentence* — if you can't name it, you haven't read the diff carefully enough to know whether it's OK. (2) *Decide the loop for closing the gap, not the loop for feeling done* — small-and-known → take the keyboard, finish it hands-on (chapter 04); larger → revert and re-brief with the gap called out as a Constraint; shape-3 all along → abandon the agent run and type the whole thing. (3) *Reset the bar to what you'd require from an unknown-source diff* — if someone else had written this, would you ask them to change the 20% before you approved? If yes, that's what you owe this diff too. The source of the diff should not change the bar.

## 9. Switch 1 — abandon the agent, take the keyboard

You briefed. The first diff was 60% right. You corrected once; the correction was 70% right. You're about to issue a third correction. Chapter 04 names the cue this scenario is converging on and the specific move it calls for. Which option matches, including what you *keep* from the agent's work and the one sentence you write afterwards?

A. Issue the third correction with sharper language — the chapter's rule is that three corrections are the threshold at which the agent finally locks in; one more is the right move.
B. **Stop. The decision isn't "re-brief vs. keep going"; it is "re-brief vs. type."** Three corrections on the same point is the mod-001 rule of thumb that survives into this chapter. Decide what you keep from the agent's work — often the structure is salvageable and the specific logic is wrong (keep the structure, replace the logic); sometimes nothing is salvageable (revert cleanly, start from the branch's base). Finish hands-on; the commit message names it honestly ("finished <feature> by hand after three agent runs") — that's a rubric data point (chapter 05), not an embarrassment. Then write *one sentence* about what would have made the brief work (e.g., "agent didn't know we use `httpx` repo-wide — add to CLAUDE.md"); that feeds the chapter 06 habit of routing lessons back to the layer that stops them repeating. The anti-pattern to avoid is switching to hands-on and *also* throwing away the useful partial out of spite.
C. Revert the whole branch and rewrite from scratch by hand — any partial progress is a trap that will bias you toward accepting what's there.
D. Start a second agent with a different prompt; one of the two will converge.

## 10. Switch 3 — escalate to a teammate, not the model

You're trying to decide "should the system behave this way because of <business reason>?" and no part of that question is written in the repo. You've asked the agent the same question three different ways and gotten three different plausible answers. Chapter 04 names this specifically, and the move it prescribes is not more agent work. Which option matches, including what you do *with* the answer once you have it?

A. Ask the agent a fourth way, more specifically — the three plausible answers mean the previous prompts were under-specified, not that the answer isn't in the training data.
B. Make the decision yourself — the agent produced three options; pick the one that reads best and move on.
C. **Write the question for the person, not the model.** Three different plausible answers to the same question is the chapter-04 cue that the answer isn't in the training data or the context — it's in a person's head or in a conversation that isn't written down. A good question to a teammate is shorter than a brief: the one specific thing you need to know, enough context for them to answer, and what you'll do with the answer. **Capture the answer in writing** — reply in a thread you can link to, or add the ruling to CLAUDE.md / the design doc / wherever it belongs; the next agent task in this area should not need the same escalation. Then resume delegation with the human answer embedded in the brief. Chapter 04 is explicit that escalation is a legitimate loop choice, not a confession of weakness — asking is cheap; guessing wrong costs everyone.
D. Add an "assuming that..." clause to the brief and let the agent proceed; load-bearing assumptions in briefs are handled by the review step.

## 11. The four metrics in the rubric, and the specific failure each catches

Chapter 05 names four lagging indicators that together make your delegation habits visible over a quarter. A teammate argues the four are "velocity, quality, cost, and happiness." Chapter 05's four are different, each specifically tied to a failure mode from an earlier chapter. Which option matches the chapter's four and the mapping?

A. Velocity, quality, cost, and happiness — the standard four-metric productivity scorecard, repurposed per engineer.
B. Lines of code shipped, tokens spent, PRs merged, and defects filed — four countable outputs.
C. **(1) Rework rate** (`one-pass` / `one-correction` / `multi-correction` / `switched` / `reverted`) — maps to brief quality; a stable rate tells you whether your briefs are getting better over time. **(2) Review time** in honest focused minutes — maps to the shape-3 trap from chapter 02; most engineers underestimate their own review time by a factor of two when deciding whether to delegate. **(3) Defect-reopen rate**, counted in a running fraction over a two-week window — the single number that catches anti-pattern 2 (sunk-cost acceptance) from chapter 03. **(4) The honest counterfactual** ("would I have done it faster myself?") scored against the version of yourself who had the same context going in, counting the thinking as well as the typing — the subjective counterweight to the three objective metrics, measuring whether the loop was the right fit for *you* on *this* task.
D. The four metrics are the four loops themselves — you count how many tasks you ran in each loop and target an even spread.

## 12. Moving the delegation threshold — which layer captures which lesson

You notice over three tasks that the agent keeps producing diffs that don't follow the repo's `httpx`-not-`requests` convention. On a fourth task, you rename the agent's output by hand again. Chapter 06 names the routing table for this kind of lesson. Where does the fix belong, and what is the general rule — including the specific anti-pattern of capturing everything at one layer "just in case"?

A. Add the rule to the brief for every task — every brief gets a Constraints section that says "use `httpx`, not `requests`."
B. **Promote the rule to CLAUDE.md / repo rules.** Chapter 06's routing table is specific: once-off → don't capture; twice → brief Constraint; *if it would apply to any task in this repo*, promote it to repo-level context (survives across tasks and sessions; per-brief Constraints die with the brief); multi-step repeat → skill/slash command; missed in review → review checklist item. The anti-pattern the chapter names is capturing everything at the CLAUDE.md layer "just in case" — a CLAUDE.md with a hundred rules nobody reads is worse than one with ten rules the agent follows. Prune as aggressively as you add. The whole chapter's point is that the delegation threshold is not fixed; it moves as you invest in the layers around each task, and head-only capture teaches the same lesson on the next three tasks.
C. Add a review-checklist item — "did the agent use `httpx`?" — and leave the agent's default behaviour unchanged.
D. Capture it in all five layers (brief template, CLAUDE.md, a skill, the review checklist, and the decomposition pattern) so no future lapse can slip through.

---

## Answer key

1. **B** — Chapter 01 §"The four loops" lists autocomplete, chat completion, coding agent, and *hands-on* as a first-class choice, and §"What this means for you" is explicit that "'I will type this myself' [is] a first-class option you pick on purpose, not a confession you fall back to after the agent failed." A reduces hands-on to a fallback (which the chapter rejects); C treats the aspirational "autonomous engineer" as a real option (§"The four loops" names this as "the fastest way to ship a diff you didn't read"); D contradicts the chapter's explicit four.

2. **B** — Chapter 01 §"What each loop costs" names attention, wall-clock time, money, and risk, and §"Reliability ceilings" and the surrounding paragraphs are explicit on per-task weighting ("Weight these differently depending on the task") and on the "different shape, not more risky" framing ("ask 'what kind of risk, and am I set up to catch it?'"). A flattens the per-task weighting the chapter insists on; C and D list different four-tuples the chapter does not name.

3. **B** — Chapter 01 §"A short decision rule" gives the four questions in exactly that order with the exact routing described, including "switch loops *before* you start, not after you've sunk twenty minutes in." A misreads the rule as a flowchart with a single yes/no verdict; C treats it as retrospective (the chapter explicitly says "before each task"); D confuses it with mod-001's three-signs test, which chapter 01 only *references* (the four-question rule is new).

4. **C** — Chapter 02 §§"1. Very small mechanical edits", "2. Tasks where you don't know the right answer", and "3. Tasks where verifying takes longer than writing" name the three shapes verbatim with the diagnostic cues quoted in option C. §"Spotting the three shapes together" collates the cues into the one-minute self-check. A, B, and D are plausible-sounding lists the chapter does not name — the specificity of shapes 1, 2, and 3 is what makes the three-cue check possible.

5. **B** — Chapter 02 §"The exception: fan-out renames" states the rule verbatim: "A single-callsite rename is a mechanical edit. A 300-callsite rename is not … The threshold is roughly 'more sites than you can hold in your head at once.' Below that, type it. Above it, delegate or script it." A ignores the exception; C mischaracterises the test (the chapter is explicit that scale is the exception to the structural test); D is the over-strict reading the chapter pre-empts.

6. **C** — Chapter 02 §"A sharper test" names the two-number estimate verbatim and the "briefing takes five minutes is a lie if your real brief takes fifteen" honesty-correction. The §"3. Tasks where verifying takes longer than writing" section also names the hidden-invariants argument and the "cheap-to-produce *and* cheap-to-approve" recipe-for-shipping-a-bug framing. A misses the shape entirely; B is the "tests substitute for verification" rationalisation the chapter does not endorse (tests only check the invariants that were written down); D ("add tests then delegate") is a longer-horizon move that does not fix the specific task shape in the moment.

7. **B** — Chapter 03 §"Anti-pattern 1: Delegating the thing you don't understand" and the worked example (billing/invoices) name exactly this four-step separation, including the escalate-to-teammate option at step 4 and the "green test is a false ceiling" framing. A is the response the chapter pre-empts ("a more detailed brief" doesn't help when the first unknown is a knowledge gap, not a specification gap); C adds another mode (parallel voting) the chapter does not endorse for a shape-2 task; D is the exact pattern the chapter names as seductive and warns against.

8. **D** — Chapter 03 §"The fix" under anti-pattern 2 names these three moves verbatim ("Name the remaining gap in one sentence"; "Decide the loop for closing the gap, not the loop for feeling done"; "Only merge when the diff you'd defend in a code review is the diff you're merging"), and §"The compounding version" is explicit on the unknown-source-diff bar reset ("The source of the diff should not change the bar"). A, B, and C are the three rationalisations the chapter is written to pre-empt — follow-up-ticket deferral is how 20%-right diffs reach production, the "done" summary is called out as a framing bias, and "keep correcting until 100%" is the exact sunk-cost spiral the chapter diagnoses.

9. **B** — Chapter 04 §"Switch 1: Abandon the agent, take the keyboard" names the three-correction cue verbatim as "the mod-001 rule of thumb; it survives contact with this module", prescribes "Decide what you keep from the agent's work" (structure often salvageable, logic replace), names the honest commit message as a rubric data point, and ends with the one-sentence brief/CLAUDE.md feedback into chapter 06. §"Anti-pattern to avoid" names the throw-away-the-partial-out-of-spite failure. A is the sunk-cost spiral; C discards useful partial; D is a chapter-06 "move the threshold" response, not a mid-task switch.

10. **C** — Chapter 04 §"Switch 3: Escalate to a teammate, not the model" lists these cues verbatim ("asked the agent the same question three different ways and gotten three different plausible answers — a signal that the answer isn't in the training data or the context"), prescribes writing-the-question-for-the-person-not-the-model, capturing the answer in writing ("Reply in a thread you can link to, or add the ruling to CLAUDE.md / the design doc"), and resuming delegation with the human answer embedded. §"Anti-pattern to avoid" rejects "escalation as a confession of weakness." A is the exact failure the three-plausible-answers cue is trying to stop; B skips the capture step the chapter requires; D is the "assuming that..." anti-pattern chapter 04 lists verbatim.

11. **C** — Chapter 05 §§"1. Rework rate", "2. Review time", "3. Defect-reopen rate", and "4. The honest counterfactual" name the four metrics verbatim, with the scale labels for rework and counterfactual exactly as listed, the review-time underestimation-by-a-factor-of-two line, and the defect-reopen two-week window. §"What the four look like together" and §"Defending the rubric" close the mapping to earlier-chapter failures: rework → brief quality, review time → shape-3 trap, defect-reopen → sunk-cost anti-pattern 2, counterfactual → "was the loop right for me." A, B, and D are either generic productivity metrics or counting proxies the chapter rejects as substitutes.

12. **B** — Chapter 06 §"Which layer, when?" gives the routing table verbatim: "If it happened once and the fix is easy, don't capture it anywhere yet"; "If it happened twice, write a one-line Constraint in your next brief template"; "If it would apply to any task in this repo, promote it to CLAUDE.md / repo rules"; "If it's a multi-step action you keep asking for verbatim, promote it to a skill or slash command"; "If it's a defect you keep missing in review, add it to your review checklist." The §"The anti-pattern" line — "capturing everything at the CLAUDE.md layer 'just in case'" with the hundred-rules-nobody-reads warning — is named verbatim. A captures too low (per-brief Constraints die with the brief); C under-captures (the fix stays in head + checklist, not in the repo context the agent reads); D is the exact "just in case" anti-pattern the chapter calls out.
