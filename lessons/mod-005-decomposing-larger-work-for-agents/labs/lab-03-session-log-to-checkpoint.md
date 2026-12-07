# Lab 03 — Session Log to Checkpoint Note: Keep the Signal, Drop the Noise

> **Module:** mod-005-decomposing-larger-work-for-agents · **Duration:** ~40 minutes · **Format:** guided extraction drill with a worked target

## Objective

Take a supplied, messy session log — the kind the agent and you actually produce during a stage — and distil it into a chapter 06 checkpoint note. The move is **selection**: deciding, line by line, what belongs in the four categories that travel between stages (decisions, open questions, invariants, gotchas) and what belongs on the cutting-room floor (step-by-step run traces, dead-end reads, the agent's thinking-out-loud).

This lab isolates the **handoff artifact** move: the thing that, done well, lets the next stage's agent — or future-you — reload from the repo instead of from the previous session's token stream.

The failure this lab closes is the one chapter 06 §"The anti-patterns" names directly: the "chat log is the handoff" handoff, where the previous session's transcript is dumped into a markdown file and called a checkpoint. It is the most common failure in teams that *do* commit handoffs — they commit the wrong shape. The remedy is deliberate practice on a supplied transcript so the selection reflex is wired before you are writing checkpoints for your own stages.

This lab is distinct from the module's exercises:

- [Exercise 02](../exercises/exercise-02-exercise-02-stage-a-migration.md) has you write real checkpoints for real stages you ran. This lab supplies the session log so the only move is selection — no agent to run, no migration to design.
- [Lab 01](lab-01-triage-candidate-tasks.md) and [Lab 02](lab-02-critique-a-staged-plan.md) covered the moves *before* you brief and *before* you run. This one covers the move *after* you run.

## Prerequisites

- [Chapter 06 — Session Handoffs](../06-session-handoffs.md) read, especially §"What 'state' has to travel", §"Three handoff artifacts, worth writing" (specifically the checkpoint shape), §"What makes a handoff artifact trustworthy", and §"The anti-patterns".
- A scratch directory for your output.

## Starting artifacts

Create `lab-03-session-log.md` in your scratch directory and paste the transcript below exactly. Create a second empty file `lab-03-checkpoint.md` where you will write the extracted checkpoint.

```markdown
# Session log — argon2 verifier stage (stage 1 of password-hashing migration)

> This is the kind of log you get from a live stage: a turn-by-turn record
> of what the agent read, tried, revised, and concluded, plus your own
> interjections. Treat it as realistic noise. It is not the checkpoint.

**[turn 1, agent]**  Reading `auth/verify.py`, `auth/hash.py`, and
`requirements.txt`. Current verifier calls `bcrypt.checkpw(password, hash)`.
`requirements.txt` already pins `argon2-cffi==23.1.0` because it was added
during a 2024 spike that never shipped — the dependency is there but unused.

**[turn 2, agent]**  Draft plan: extend `verify()` to sniff the hash prefix.
If the stored hash starts with `$argon2`, call `argon2.verify`; else fall
back to bcrypt. Writing the change now.

**[turn 3, human]**  Hold on — what happens if the hash is `None` or empty?
That's the legacy-user table's trailing-newline case.

**[turn 4, agent]**  Good catch. Reading the test fixtures in
`tests/auth/fixtures/users.sql` — rows 1 through 40 are bcrypt, rows 41
through 45 have `hashed_password = ''` (looks like a test setup artifact).
Running existing `pytest tests/auth/test_verify.py` to see what currently
happens — six tests, all pass, no explicit empty-string case.

**[turn 5, agent]**  Updating `verify()` to return False (not raise) on
empty or None. Adding a new test `test_verify_empty_hash_returns_false`.

**[turn 6, agent]**  Reading `auth/verify.py` again to see where the
`b'...'` byte-string prefix handling is — some of the legacy rows have a
Python-2-era byte-string prefix on the hash column. Found it on line 34;
the existing code already handles it via a `.decode()` fallback. Noting
this for the next stage; do not remove the decode fallback without
reading the legacy_users view first.

**[turn 7, agent]**  Writing the argon2 path. `argon2.verify(hash, pw)`
raises `VerifyMismatchError` on mismatch instead of returning False;
wrapping in try/except. Adding a comment linking to the argon2-cffi
docs.

**[turn 8, agent]**  Running `pytest tests/auth/test_verify.py -v`.
Seven tests, all pass (the new empty-hash case is in).

**[turn 9, agent]**  Adding `tests/auth/test_verify.py::test_verify_argon2_hash`
with a fixture argon2id hash generated via `argon2.PasswordHasher().hash("pw")`.
Test fails first (sanity) — because I hadn't added the prefix check yet,
the code was still routing to bcrypt. Fixed by adding the prefix sniff.
Re-ran pytest: eight tests pass.

**[turn 10, human]**  Any decisions you took I should know about?

**[turn 11, agent]**  (1) I kept the bcrypt path completely unchanged; the
argon2 branch is a prefix-check addition. (2) I did NOT add a dependency
change — argon2-cffi was already pinned, so no requirements.txt diff. (3)
I did not touch `auth/hash.py` because the brief said verifier only; the
hasher stage comes next. (4) I chose to return False on empty-hash rather
than raise, to match the existing bcrypt path's behaviour on malformed
input.

**[turn 12, human]**  Good. What are you not sure about?

**[turn 13, agent]**  One open question I'd flag: the stage's brief said
"don't touch the login path." I didn't. But the login path currently
re-hashes on successful login only if an env var `AUTH_REHASH_ON_LOGIN`
is set, which is set in staging but not production. Whoever writes stage
2's brief should know this; stage 2 is going to need to flip that default.

**[turn 14, agent]**  Also: the argon2id parameters are the library defaults
(t=3, m=65536, p=4). I did not benchmark. Stage 2 or 3 should.

**[turn 15, human]**  Alright, I'm going to open the PR. Push.

**[turn 16, agent]**  Opened PR #412. Branch `argon2-verifier-stage-1`.
Dashboard `auth-hash-rollout` will start showing argon2-vs-bcrypt counts
once stage 2 ships (currently no argon2 hashes exist to count).

**[turn 17, human]**  Great. One more thing — can you add a note to the
plan file that stage 2 should cite the `AUTH_REHASH_ON_LOGIN` env var?

**[turn 18, agent]**  Added a one-line reminder to `docs/plans/
auth-hashing/plan.md` at the stage-2 section. Commit `f9c2d1e`.
```

Read the log once end to end before you start writing the checkpoint. You should feel the pull to copy large sections verbatim; chapter 06's whole point is that the chat log is not the handoff.

## Steps

### Step 1 — Mark every line by chapter 06 category (10 min)

Chapter 06 §"What 'state' has to travel" names four categories that *do* travel: **decisions**, **open questions**, **invariants**, **gotchas**. It also names what does *not* travel: the step-by-step run log, dead-end reads, the chat transcript's conversational structure.

Go through the log turn by turn. For each turn, tag it with one of six labels:

- `D` — a decision made (with reasoning that is not derivable from the code).
- `Q` — an open question deferred to a later stage.
- `I` — an invariant this stage established or preserved.
- `G` — a gotcha that will surprise the next run or reader.
- `R` — a re-entry fact (PR number, branch, dashboard, precondition for next stage).
- `–` — belongs on the cutting-room floor (process noise, dead-end read, intermediate test run, agent's internal revision, conversational filler).

Do this in `lab-03-checkpoint.md` as a scratchpad list (`turn 1: –`, `turn 2: –`, `turn 3: G`, etc.). Keep it mechanical.

**Checkpoint:** The majority of turns should be `–`. If you tagged more than half as non-dash, you are being too generous — reread chapter 06 §"What does *not* travel" and tighten. If you tagged everything as `–`, you've over-corrected; several turns contain genuine decisions, gotchas, or re-entry facts.

### Step 2 — Fill in the four checkpoint sections (15 min)

Chapter 06 §"The checkpoint note" names the four sections of a stage checkpoint:

- **What was done** — the invariant established, in one sentence.
- **What was learned** — any decisions, deferred questions, or gotchas that emerged during the stage. Three to five bullets.
- **What's next** — the precondition for the next stage, confirmed satisfied. Any corrections to the plan.
- **How to re-enter** — the one command, branch, or doc path that drops a fresh reader into the right state.

Using only the turns you tagged `D`, `Q`, `I`, `G`, or `R`, fill in each section. Keep bullets short (one sentence each). Do not invent material not in the log; also do not copy wording from the log verbatim — the checkpoint is a distillation, not a transcript.

**Checkpoint:** The checkpoint should fit on half a page or less. If it is longer, you kept too much. If it is shorter than four short bullets under "What was learned," you dropped something — the log contains at least three decisions, at least one open question, at least one gotcha, and at least one re-entry pointer.

### Step 3 — Apply the chapter-06 trustworthiness habits (10 min)

Chapter 06 §"What makes a handoff artifact trustworthy" names three habits. Walk through your checkpoint and tighten each one:

- **Cite by commit, not by filename.** Every file-path reference in the checkpoint should either include a commit SHA, a PR number, or be dropped. "See `auth/verify.py`" is a reference that may not survive a refactor; "PR #412 (commit `f9c2d1e` for the plan-file reminder)" is durable.
- **Cite the artifact, not the chat.** If your checkpoint says "see the Claude session from Tuesday," stop and inline the relevant fact. The whole log is about to be lost; nothing in the checkpoint should depend on it still existing.
- **Decay-date your decisions.** For any decision bound to today's hardware, library version, or convention, write a decay date. The argon2 parameter choice is the canonical candidate — mark it with something like "re-evaluate at 2027-06 or on a hardware class change."

**Checkpoint:** Every section passes all three habits. In particular, under "What was learned," every decision bullet should either have a decay date, be explicitly flagged as "not time-bound," or belong in a different section.

### Step 4 — Compare against the worked target (5 min)

Open the "Worked checkpoint" section below only after step 3. Compare section by section.

For disagreements, decide — before rewriting — whether yours is a defensible call. The one bullet most people miss is the stage-2 precondition (the `AUTH_REHASH_ON_LOGIN` env var); its presence or absence is a reliable signal for whether you read the open-questions section with enough care.

## Worked checkpoint

Do not read this until you have finished step 3.

```markdown
# Checkpoint: stage 1 — verifier-accepts-both

**Invariant established:** The password verifier accepts an argon2id hash
as valid for login. Existing bcrypt behaviour is unchanged.

**What was learned:**
- Decision — prefix-sniff routing: the verifier chooses argon2 vs bcrypt
  by inspecting the stored hash's prefix (`$argon2*`) rather than by any
  per-user flag. Rationale: zero migration state; the stored hash is
  self-describing. Not time-bound.
- Decision — argon2id parameters are the `argon2-cffi` 23.1.0 defaults
  (t=3, m=65536, p=4). Not benchmarked at this stage. Re-evaluate at
  2027-06 or when staging hardware class changes; a stage 2 or stage 3
  benchmark may force a parameter change before cutover.
- Decision — empty/None hashes return `False`, matching the existing
  bcrypt path's silent-fail behaviour on malformed input. Not time-bound.
- Open question — the login path's `AUTH_REHASH_ON_LOGIN` env var is set
  in staging but not production. Stage 2's brief must flip the default,
  or decide not to, and document the choice. Do not assume it is on.
- Gotcha — some legacy rows have a Python-2-era byte-string (`b'...'`)
  prefix on `hashed_password`. The existing verifier handles it via a
  `.decode()` fallback (line 34 of PR #412's `auth/verify.py`). Do not
  remove the decode fallback without reading the `legacy_users` view
  first; the fallback is load-bearing.

**What's next:**
- Precondition for stage 2 (`writer-dual-writes`): stage 1 is merged and
  deployed to production (dual-read is live before dual-write). Current
  status: PR #412 open, not yet merged.
- Plan correction: a one-line reminder about `AUTH_REHASH_ON_LOGIN` has
  been added to `docs/plans/auth-hashing/plan.md` at the stage-2 section
  (commit `f9c2d1e`).

**How to re-enter:**
- PR #412, branch `argon2-verifier-stage-1`.
- Dashboard `auth-hash-rollout` will start showing argon2-vs-bcrypt
  verification counts once stage 2 ships; no argon2 hashes exist yet.
- Stage 2's brief lives at `docs/plans/auth-hashing/plan.md` §"Stage 2".
```

If you missed any of the three decisions, the gotcha, the open question about `AUTH_REHASH_ON_LOGIN`, or the plan-correction entry under "What's next," reread the turns you tagged `–` — you are likely under-tagging either `D`, `Q`, or `G`. If you kept the intermediate pytest runs (turns 4, 8, 9), the fixture-reading tour (turn 4), or the verbatim conversational structure (turns 10, 12, 15, 17), you are over-keeping — chapter 06 §"The anti-patterns" calls that the "everything that happened" handoff.

## Expected output

A `lab-03-checkpoint.md` file containing:

- The four-section checkpoint (approximately half a page).
- Above or below the checkpoint, your per-turn tag list from step 1, kept as a reviewable audit trail.

Suggested order: tag list first (short, mechanical), then the checkpoint (clean, publishable), then a one-line note of which turns you promoted from `–` to a category after re-reading (so the reader can see where selection judgement was exercised).

## Final checkpoint

Answer at the bottom of `lab-03-checkpoint.md`:

1. Which single turn in the log did you tag `–` on first pass and promote to a real category on second pass? What did re-reading reveal?
2. If someone dumped the entire session log into the checkpoint instead of distilling it, what is the first specific signal a next-stage reader would miss, and why would they miss it in the noise? ("The `AUTH_REHASH_ON_LOGIN` open question is buried in turn 13, between a dashboard note and a push" is the shape of a good answer.)

If you can answer both without reopening chapter 06, the selection reflex is wiring. If you had to reopen, reread §"What 'state' has to travel" and redo step 1 — the per-turn tagging is where everything else in this lab compounds.

## Why this works

Checkpoints are easy to describe and hard to do, because the pull is to keep "just in case" material that looks like evidence of thorough work. The next-stage reader does not read "evidence of work" — they read for the four categories, and if those four are buried the handoff fails silently. Practising the selection on a supplied log, with a worked target visible only after you commit, is how you train the "what *has* to travel" filter chapter 06 is built around. Exercise 02's checkpoints come easier after this lab because the hard move — refusing to copy the transcript — is already a habit.
