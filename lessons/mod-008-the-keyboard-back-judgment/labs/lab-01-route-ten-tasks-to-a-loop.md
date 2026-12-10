# Lab 01 — Route Ten Tasks to a Loop: Autocomplete, Chat, Agent, Hands-On, or Escalate

> **Module:** mod-008-the-keyboard-back-judgment · **Duration:** ~45 minutes · **Format:** guided classification drill with worked expectations

## Objective

Take a supplied list of ten candidate tasks — the kind a teammate would read off a stand-up list and ask "how would you run this one?" — and route each into one of five buckets:

- **autocomplete** — inline suggestions as you type; the whole change is a line or two and the ceiling of what autocomplete can do.
- **chat completion** — paste-and-adapt against the model as a reference; no agent writes into your tree.
- **coding agent** — brief + run + review; the agent produces a diff.
- **hands-on** — you type the code, start to finish, as a *chosen* loop (not a fallback).
- **escalate** — the answer isn't in the training data or the context; a teammate or a design review is the next step, not more model work.

This lab isolates the move that comes *before* writing the brief: **loop selection**. Chapter 01 teaches the four loops and a four-question decision rule; chapter 02 teaches the three task shapes where delegation is a tax, not a leverage move; chapter 04 names a fifth move (escalation) as a legitimate loop choice, not a confession of weakness. This lab makes you apply all three to concrete tasks where the right answer isn't always "brief the agent."

The failure this lab closes is the one chapter 01 names up front: *no explicit rule for which loop to use. When the choice is implicit, it defaults to whichever loop you used last time, which has nothing to do with the task in front of you.* Practising the sort on a supplied list — with worked answers visible only after you commit — builds the reflex to run chapter 01's four questions in under thirty seconds before every task.

This lab is distinct from the module's exercises:

- [Exercise 01 — Loop Decision Rubric](../exercises/exercise-01-exercise-01-loop-decision-rubric.md) has you draft a personal rubric and run it against ten *real* decisions from your own working day. This lab drills the same move on a supplied list, where the "right" answer is pinned by the chapters rather than by your taste — a cleaner setting for calibrating the rule itself before you take it live.
- [Exercise 02 — Cost Your Last Five Tasks](../exercises/exercise-02-exercise-02-cost-your-last-five-tasks.md) scores *past* delegation decisions; this lab makes *forward* ones.
- [Exercise 03 — Abandon and Switch](../exercises/exercise-03-exercise-03-abandon-and-switch.md) practises the three mid-task switches during live work; this lab stays at the start-of-task routing step.

## Prerequisites

- [Chapter 01 — The Four Loops and Their Costs](../01-the-four-loops-and-their-costs.md) read in full, especially §"The four loops", §"What each loop costs", §"Reliability ceilings", and §"A short decision rule".
- [Chapter 02 — When Briefing Costs More Than Doing](../02-when-briefing-costs-more-than-doing.md) read, especially §"1. Very small mechanical edits" (including the fan-out exception), §"2. Tasks where you don't know the right answer", §"3. Tasks where verifying takes longer than writing", and §"Spotting the three shapes together".
- [Chapter 04 — Switching Loops Mid-Task](../04-switching-loops-mid-task.md) available for §"Switch 3: Escalate to a teammate, not the model" — the escalate bucket in this lab is the *start-of-task* version of that switch.
- A scratch directory. No real repo required.

## Starting artifacts

Create `lab-01-tasks.md` in your scratch directory and paste the list below exactly as written. **Do not** edit the list. Create a second empty file `lab-01-route.md` where you will record your routing.

```markdown
# Lab 01 — Candidate tasks

Each item is a task on your morning stand-up list. Treat each one as all
you know — you cannot ask follow-up questions. Where the repo state
isn't named, assume a mature internal service with a good context pack
and the agent harness configured to your usual defaults.

1. In `auth/tokens.py`, rename the local variable `tok` to `token` in
   the three lines of `_refresh_access_token`. The file is open in your
   IDE; the function fits on one screen; no other file references this
   name (it is a local).

2. Rename the helper `format_money` to `format_amount` across its 247
   call sites in the monorepo, plus the `money/__init__.py` barrel file
   that re-exports it. All tests currently pass. Your IDE's project-wide
   rename refactor does not cover the Markdown docs that also reference
   the name in code fences.

3. The nightly aggregation job occasionally produces duplicated rows in
   the `daily_counts` table. You can reproduce it on one tenant but not
   on four others; the stack trace points at a scheduler module you
   have never read; the on-call rotation has three other open incidents.

4. Add a `--dry-run` flag to the existing `migrate` CLI command (files
   under `cli/commands/migrate/**`, four files). The flag should print
   the SQL that would be run and exit 0 without touching the database.
   Existing tests cover the non-dry-run path; the pattern for adding a
   flag is used in two sibling commands you can point the agent at.

5. Pick between three Python JSON Schema libraries (`jsonschema`,
   `fastjsonschema`, `python-fastjsonschema`) for a new validation
   layer on the public API. You have not used any of them in anger;
   performance under 10k RPS is load-bearing; the team has no prior
   ruling.

6. In the brief you just wrote for a 20-line change inside
   `billing/invoice_generator.py`: verifying the change is correct
   requires running the system under three load patterns, inspecting
   two Grafana dashboards, and cross-checking a scheduled job that
   fires once a week. The code change itself is boring.

7. The product team wants to know whether the new `/v2/subscriptions`
   endpoint should auto-renew lapsed accounts or require a manual
   reactivation. The business rule is not in any PRD you can find;
   the previous product manager left the company last month; the
   current product manager replies to Slack in ~2 hours.

8. Add OpenAPI documentation for the fourteen handlers under
   `api/handlers/v2/**`. Each handler follows the same structure as
   the already-documented v1 handlers in `api/handlers/v1/**`. The
   docstring convention is captured in `CLAUDE.md`.

9. You're typing the fifth near-identical `pydantic` model by hand
   when you realise the remaining eight follow the same pattern; the
   first four you wrote live on an unstaged branch. You are twenty
   minutes into the session; each model is ~40 lines; the pattern is
   now obvious.

10. An existing `KafkaConsumer` wrapper is hanging when the broker is
    unreachable instead of raising. You've read the wrapper (~200
    lines) and know the retry loop is swallowing the connection
    error. You can describe the fix in one sentence: "unwrap the
    exception and re-raise after N retries instead of logging and
    returning." Two sibling wrappers in the same package already do
    the unwrap-and-reraise pattern.
```

Read the whole list once end-to-end before you start routing. Each task's shape is different; the pattern of the sort — chapter 01's four questions × chapter 02's three shapes × the escalate option — is the same.

## Steps

### Step 1 — For each task, run chapter 01's four-question check in writing (10 min)

Chapter 01 §"A short decision rule" lists them in order:

1. Can I describe the right answer in a sentence?
2. Is the change smaller than the brief would be?
3. Will I be able to verify the diff in less time than it takes to write?
4. Does the loop I'm defaulting to still fit, now that I've answered 1–3?

For each of the ten tasks, write four single-letter answers (`y`/`n`/`?`) in `lab-01-route.md`. A `?` is allowed on questions 1 and 3 when the task description genuinely doesn't let you decide; it is *not* allowed on question 2 (which is mechanical) or question 4 (which is a choice you make). If you find yourself writing `?` on question 2 or 4, your loop default isn't explicit — go back and name it.

**Checkpoint:** Expect task 1 to produce `y / y / y / autocomplete-or-hands-on`, task 3 to produce `n / ? / ? / needs-work-before-delegating`, and task 5 to produce `n / n / ? / chat-or-hands-on`. If every task produces `y y y agent`, you are defaulting; the whole point of the four-question check is that the answers are *different* across the ten.

### Step 2 — For each task, name any task shape from chapter 02 that fires (10 min)

Chapter 02 §"Spotting the three shapes together" names the one-minute self-check. For each task, write one line in `lab-01-route.md`:

- `no shape` — none of chapter 02's three shapes fires; delegation is a candidate.
- `shape 1: mechanical` — the change fits in one imperative sentence ending in a filename; type it, unless the fan-out exception in §"The exception: fan-out renames" applies.
- `shape 1-exception: fan-out` — more call sites than you can hold in your head; delegate or script.
- `shape 2: unknown answer` — you can't write a Done section with testable criteria.
- `shape 3: unverifiable in less time than writing` — the code change is small but the verification context is large.

Where more than one shape applies, name them all. Use the chapter's exact names, not general terms like "simple" or "risky."

**Checkpoint:** At least five of the ten should flag a specific shape. Shape 1 fires on task 1; shape 1-exception fires on task 2; shape 2 fires on tasks 3, 5, and 7; shape 3 fires on task 6. Tasks 4, 8, 9, and 10 should flag `no shape` (none of the three failure shapes fires — they are candidates for either the agent or hands-on, chosen on the per-task cost comparison from chapter 01). If you flagged a shape on all ten, you are being too strict; if you flagged none, you are being too lenient — reread chapter 02 §"Spotting the three shapes together" and redo.

### Step 3 — Check for the chapter 04 escalate cue (5 min)

Chapter 04 §"Switch 3: Escalate to a teammate, not the model" is written as a *mid-task* switch, but the cues apply equally at *start* of task: the answer lives in a person's head or in a conversation that isn't written down; the brief would have load-bearing "assuming that..." clauses; the stakeholder is a specific reachable person.

For each task, write one line: `no escalate cue` or `escalate cue: <one-sentence reason>`. Escalation here means "write a short question for a specific person *before* briefing the agent" — not "give up and ask a human for everything." Where escalation is the right *first* loop, the agent run (if any) comes *after* the answer is captured in writing.

**Checkpoint:** At least one task should flag an escalate cue (task 7 — the product-rule question whose stakeholder is reachable and whose answer is not in the repo). Task 3 is a judgement call; the stack trace points at an unread module, and chapter 03 anti-pattern 1 says to resolve the knowledge gap first, which *can* mean escalation if the module owner is on the team. Task 5 does not escalate — the three options are evaluable without a stakeholder; chat is the right loop for the library comparison.

### Step 4 — Pick a bucket for each task (10 min)

Apply the chapter rules to the three pieces of information you now have. The five buckets:

- **autocomplete** — chapter 01's "current line or two" ceiling; task is a word or a small tweak you'd make faster by typing than by invoking any other loop.
- **chat completion** — chapter 02 shape 2 where you need the model as a *reference*, not as an executor (options, pros/cons, idioms); or a knowledge-gap resolution step before any agent runs.
- **coding agent** — no chapter 02 shape fires (or shape 1-exception fires) **and** the four-question check in step 1 returned `y y y <agent-or-equivalent>`; the brief would be shorter than the diff; verification is cheaper than writing; the task is bounded enough that the agent's long-horizon ceiling is not in play.
- **hands-on** — shape 1 fires without the fan-out exception, **or** shape 3 fires (verifying takes longer than writing), **or** you've already written the first part by hand and the remaining work is short enough that switching to the agent would cost more than finishing. Chapter 01 is explicit: this is a *chosen* loop, not a fallback.
- **escalate** — step 3 flagged a cue; the next move is a question to a specific person, captured in writing (CLAUDE.md, a design doc, a thread you can link to), and only then does any model work resume.

Write the bucket and a one-sentence reason next to each task.

**Checkpoint:** Every task now has four marks: the four-question answers, the shape flag, the escalate flag, and the bucket. If your bucket and your shape flag disagree — "coding agent" bucket with a shape-3 flag, say — one of the two steps was sloppy; redo it before continuing. The expected distribution across the ten is roughly: 1 autocomplete, 1–2 chat, 3–4 coding-agent, 2–3 hands-on, 1 escalate.

### Step 5 — Compare against the worked routing (10 min)

Open the "Worked routing" table below (only *after* you have finished step 4) and compare row by row.

For every task where your bucket differs from the worked expectation, decide — *before* changing your answer — whether yours is a defensible judgement call or whether you misapplied a rule. Tasks 3, 5, and 9 are the three worth most of your attention; each is a close call and the worked expectation explains why it tilts the way it does.

## Worked routing

Do not read this until you have finished step 4.

| # | Four-q (1/2/3/4) | Shape | Escalate cue | Bucket | Why |
| - | ---------------- | ----- | ------------ | ------ | --- |
| 1 | y / y / y / autocomplete | shape 1: mechanical | none | **autocomplete** (or hands-on) | A three-line local rename inside an open file is the canonical shape 1. Chapter 02 §"The fix" is explicit: "Type it. One second of hands-on beats one minute of agent-run." Autocomplete is the exact right ceiling here — the IDE helps across a few lines; nothing larger is at stake. |
| 2 | y / n / y / agent-or-script | shape 1-exception: fan-out (247 call sites + barrel file + docs) | none | **coding agent** (or scripted `sed`) | Chapter 02 §"The exception: fan-out renames" names 300-callsite renames as the agent's job precisely because "the dominant cost is not describing the change, it's touching every file consistently." 247 is comfortably past "more sites than you can hold in your head at once." The Markdown code-fence coverage the IDE's rename misses is exactly the reason the agent (or a script) beats the IDE here. |
| 3 | n / ? / ? / needs-work-before-delegating | shape 2: unknown answer (you don't yet know why the duplicates appear) | *possibly* — the scheduler-module owner, if reachable | **chat** (or hands-on spike) first; escalate if the scheduler module has a known owner | Chapter 03 anti-pattern 1 is the exact trap here: "You're in a debugging session and the stack trace points somewhere you've never looked." The agent cannot produce a root cause; a confident-looking diff would make it worse. Chat as a reference ("explain this scheduler module") or a hands-on spike (repro on the one failing tenant) is the right next step. If the scheduler module has a named owner, a short escalation question comes before either. |
| 4 | y / y / y / agent | no shape | none | **coding agent** | Four files, a known-good pattern in sibling commands, existing tests covering the non-dry-run path. The brief is short (point at the sibling commands and name the new flag's behaviour); the review is bounded (run the new tests, eyeball the printed SQL). This is the kind of task chapter 01 §"What this means for you" has in mind by "delegate more, by default" — a mature repo with a good context pack. |
| 5 | n / n / ? / chat | shape 2: unknown answer (three options, none eliminated) | none (no stakeholder owns the ruling) | **chat** | Chapter 02 §"2. Tasks where you don't know the right answer" names the "evaluating three options and haven't eliminated any" cue verbatim, and §"The fix" names the legitimate chat exception: "you can ask the agent to *help you think* in chat mode (not coding-agent mode) by producing options, pros/cons, a comparison. That's a chat task, not a coding-agent task." The distinction is whether you're asking for *text to reason about* or *a diff to accept*. The first is fine; the second is the trap. |
| 6 | y / y / n / hands-on | shape 3: unverifiable in less time than writing | none | **hands-on** | Chapter 02 §"3. Tasks where verifying takes longer than writing" is exactly this: "The code change is twenty lines. The review would require reading two thousand lines of surrounding context, running the system under three load patterns, and checking the interaction with a scheduled job that runs once a week." The chapter's prescription verbatim: "Type it yourself. Keep the agent in reserve for the *next* task in the same area, after the context pack (mod-004) has grown to carry some of that hidden knowledge." |
| 7 | n / n / ? / escalate | shape 2: unknown answer (business rule, not technical) | **yes** — the stakeholder is the current product manager and is reachable | **escalate** | Chapter 04 §"Switch 3" names the cue: "You're trying to decide 'should the system behave this way because of <business reason>?' and no part of that question is written in the repo." Writing a brief with an `assuming that auto-renew is the right default` clause is the chapter 04 anti-pattern — "the assumption is load-bearing." A ~2-hour Slack reply is cheaper than any guess, and the captured ruling (CLAUDE.md or a design doc) prevents the same escalation on the next related task (chapter 06 routing). |
| 8 | y / y / y / agent | no shape | none | **coding agent** | Fourteen handlers, a documented convention in CLAUDE.md, a worked v1 pattern to point the agent at. The brief is short (point at the v1 handlers and the CLAUDE.md convention; name the fourteen targets); the review is bounded (generate, read a sample, run the doc-build). Chapter 01 §"What this means for you": "For most tasks in a mature repo with a good context pack, the agent is the right loop." This is that case. |
| 9 | y / y / y / **switch-to-brief now** | no shape at start, but chapter 04 §"Switch 2" fires | none | **coding agent** (after switch) — commit the four hand-written models, brief the agent against the remaining eight using the first four as the pattern | Chapter 04 §"Switch 2: Stop typing, brief instead" names this cue verbatim: "You keep catching yourself typing the same five lines in different files. The remaining work is mechanical enough that you could write a regex for it — which means you could write a brief for it." §"Anti-pattern to avoid" names the "paste the file into the chat window to give it context" failure — **commit the four you have**, let the agent branch from a clean state. Note what you learned about estimating fan-out at the start. |
| 10 | y / y / y / agent | no shape | none | **coding agent** (or hands-on — close call) | You can describe the fix in one sentence; two siblings already implement the exact pattern; chapter 01 §"A short decision rule" question 1 (describe the right answer in a sentence) returns `y`. The size (~200 lines, one function) is a hands-on candidate too — this is the chapter 01 case where "Delegate more, by default" applies but hands-on is also defensible if your typing-with-the-pattern-in-front-of-you is faster than the brief + review round-trip. Either answer is defensible as long as the four-question check was honest; defaulting silently to one is not. |

If you routed task 1 to the coding agent, reread chapter 02 §"1. Very small mechanical edits" — the brief to describe the edit is longer than the edit. If you routed task 3 to the coding agent on the strength of "the agent is good at bugs," reread chapter 03 §"Anti-pattern 1" and the worked example (billing/invoices). If you routed task 7 to the coding agent with an "assuming that..." clause, reread chapter 04 §"Switch 3" and the §"Anti-pattern to avoid" line. If you routed task 9 to the agent *at the start* rather than mid-task after writing four models, reread the §"Switch 2" cues — the four you already typed are the brief's best context and were not available at the start.

## Expected output

A `lab-01-route.md` file containing ten numbered entries, each with:

- The four-question answers (four letters).
- The chapter-02 shape flag from step 2.
- The chapter-04 escalate flag from step 3.
- The bucket and one sentence of justification.

A short tally at the bottom — "N autocomplete, N chat, N coding-agent, N hands-on, N escalate" — makes the shape of your sort easy to review.

Suggested entry shape:

```markdown
6. four-q: y / y / n / hands-on
   shape: shape 3 — verification touches three load patterns and a
          scheduled job.
   escalate cue: none.
   bucket: hands-on — chapter 02 §3 verbatim; keep the agent in
           reserve for the next task in this area once the context
           pack has caught up with the hidden invariants.
```

## Final checkpoint

Answer at the bottom of `lab-01-route.md`:

1. Which single task was hardest to place, and which specific sentence from chapter 01, 02, or 04 decided it? (Expect 3, 5, 9, or 10.)
2. Task 1 (three-line local rename) and task 2 (247-call-site rename) are the same "rename" shape at face value. Name the exact sentence from chapter 02 §"The exception: fan-out renames" that splits them, and the specific threshold the chapter gives. (Expect: "The threshold is roughly 'more sites than you can hold in your head at once.'")
3. If a teammate rebutted your task-7 verdict with "writing a brief with an `assuming that auto-renew is the right default` clause is faster than waiting two hours for the product manager," which single sentence from chapter 04 §"Switch 3" would you quote back? (Expect the "assuming that..." / "the assumption is load-bearing" line, or the §"Anti-pattern to avoid" line about asking being cheap and guessing wrong costing everyone.)

If you can answer all three without reopening the chapters, the loop-selection reflex is wiring. If you had to reopen, reread chapter 01 §"A short decision rule" and chapter 02 §"Spotting the three shapes together" and redo step 1 for the task you missed — those are the two sections every finding in this lab turns on.

## Why this works

The chapter 01 four-question check and the chapter 02 three-shapes check are each simple in isolation; the skill is applying both at once to a task where one question says "fine" and the other says "no." Reflex failures land in the predictable places — a three-line local rename briefed because the brief habit is strong, a 247-call-site rename typed by hand because scale was not weighed, a business-rule question briefed with an "assuming" clause because the stakeholder felt far. Practising the sort on a supplied list — with the right answers visible only after you commit — is how you build the muscle to notice the right-loop question before the first brief lands. By the time you encounter the real stand-up list, the question "which loop is this?" is answered in thirty seconds; you are spending your energy on the brief and the review, not on recognising that the routing was needed.
