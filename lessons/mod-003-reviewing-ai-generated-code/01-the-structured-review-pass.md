# 01 — The Structured Review Pass

Mod-001 chapter 02 introduced *review* as the third step of the task cycle and mod-001 chapter 04 named the three first-task failure modes that eat most review value. Mod-002 moved the briefing side up a level — spec as contract, brief as derivation. This module does the same for review: moves it from "a careful read of the diff" up a level to **a structured pass with four named moves, every time, in order.**

## Why this matters

When review is a vibe, three things go wrong at once. You skim the hunks that look boring, you trust the test output in the agent's summary, you miss the two new lines in `pyproject.toml` because the diff opened on `app/routes/auth.py`. Each individual miss is small. Compounded across ten tasks, they accumulate into a codebase where a behaviour you never approved is in production and nobody is sure which task introduced it.

The fix is not "read more carefully." Careful readers still miss what they are not looking for. The fix is to run the same four checks in the same order on every diff. The checks are mechanical enough to teach, cheap enough to run on every change, and specific enough that you can name which one just failed when the review goes wrong.

The four-move pass below is the floor for every AI-generated diff that touches this repo. Chapter 02 names the five AI-specific defect patterns the pass is looking for; this chapter is the shape of the pass itself.

## The four moves, in order

1. **Read every changed line.** Not the summary, not the "LGTM," not a fold-and-scan of the first file. Every line in every file the diff touches. A twelve-file diff is twelve files you read.
2. **Run every changed test yourself.** The agent's claim that tests pass is not the result. You re-run them. On your machine, in your working tree, with the diff applied. If CI is the authority, the CI output is the artifact — not the chat log.
3. **Confirm every added dependency.** Open the manifest and the lock file (`pyproject.toml` + `uv.lock`, `package.json` + `package-lock.json` / `pnpm-lock.yaml`, `go.mod` + `go.sum`, `Gemfile` + `Gemfile.lock`). Any new line gets a deliberate yes-or-no from you. "I didn't notice" is not an approval.
4. **Verify every claimed behaviour against the brief.** For each bullet in the brief's acceptance criteria, name the specific hunk, test, or trace that proves it. If a claim has no proof, the claim is unmet — regardless of what the summary says.

Four moves. The order matters: read before you run (so the tests tell you what you expected them to tell you), run before you check dependencies (because a new dep often shows up as an import in the source you just read), check dependencies before you verify behaviour (so you know what surface area you are grading).

## Move 1 — Read every changed line

The failure mode this closes is mod-001 chapter 04's first: *running the agent without reading the diff*. The symptom is familiar — you trust the summary, approve, and discover the gap when a bug report lands two weeks later. The fix at this layer is to budget time to the diff by size, not by vibe.

Three concrete habits make the read productive:

- **Open the diff in a review tool that forces one-hunk-at-a-time.** `git diff --word-diff`, a split-view PR UI, or `tig` are all fine. Scrolling through a flat diff rewards skimming.
- **Narrate each hunk in one sentence.** "This hunk adds a null-check before dereferencing `user.email`." If you cannot narrate the hunk, you did not read it — you looked at it.
- **Mark the hunks you did not understand.** A review that ends with "all read, three hunks unclear" is a better review than one that ends "LGTM." The three unclear hunks are the three places to push back.

What you are reading *for* is not just correctness. You are also reading for the five AI-specific defect patterns from chapter 02 (hallucinated API, test-gaming, silent dependency, architectural drift, string-matched fix). Each pattern leaves a signature in the diff; the read is where you spot the signature.

## Move 2 — Run every changed test yourself

The summary says "tests pass." The question is *which* tests, run *how*. Agents routinely run a subset (the single test they just wrote) and summarise it as "tests pass." They are not lying; they are compressing. Your job is to decompress.

- **Run the full suite, not the single test the agent names.** If the brief said "signup rejects short passwords," run `pytest tests/test_signup.py` at minimum — and the broader suite if the diff touches shared code.
- **Run it on your machine, against the diff.** If the agent ran it in a sandbox you cannot inspect, the output is hearsay. A re-run that takes 30 seconds is worth the 30 seconds.
- **Save the output.** Paste the last twenty lines into the review note. Future-you, reviewing why the task was approved, will want to see the actual green.
- **Re-run the test that currently fails against the pre-diff code.** If the task was "fix bug X," the test that proves X was broken should fail on `main` and pass on the diff. If both pass, the test does not prove the fix — see chapter 04 on test-gaming.

The move is not about distrust of the agent. It is about *where the authoritative test output lives*. The authoritative output is the one you produced; the agent's summary is a hint about what to run.

## Move 3 — Confirm every added dependency

This is the move most reviewers skip. The diff view opens on the source files, the manifest is at the top or the bottom, and a one-line addition to `pyproject.toml` reads as boilerplate. It is not boilerplate. It is a supply-chain decision.

- **Grep the diff for the manifest and lock files first.** Before you read any source file, know whether the dep surface changed. `git diff --name-only` gives you the list; if `pyproject.toml`, `package.json`, `go.mod`, `Gemfile`, `Cargo.toml`, or the paired lock file is in it, the dependency move is live.
- **Match every manifest change to an import in the source.** A new dep that isn't imported is a mistake. A new import that isn't in the manifest is a different kind of mistake (the agent is calling into a package you do not install).
- **Check the version pin.** Agents often choose a loose pin (`^1.0.0`, `>=2`, no pin) that the repo's convention would have tightened. The review catches it; the brief for the next task adds a constraint ("pin exact versions").
- **Note the dep for the security pass (chapter 06).** Even an approved dep needs a Snyk / Dependabot / `trivy` / `pip-audit` run before merge. The review note records which deps were added so the security pass has a short list, not a diff archaeology task.

See chapter 02 for the full treatment of *silently-introduced dependency* as one of the five defect patterns, and chapter 06 for the security discipline a reviewer applies to every added dep.

## Move 4 — Verify every claimed behaviour against the brief

A review that reads the diff, runs the tests, and checks the deps still misses the question: *does this diff do what the brief said it would do?* The agent's summary claims it does. The brief's acceptance criteria are what you grade against.

The mechanical form of this move is a two-column note:

| Brief acceptance bullet | Proof in the diff |
|---|---|
| `POST /signup` rejects a body with `password` shorter than 8 chars. | `app/routes/auth.py:42-48` adds the length check; `tests/test_signup.py::test_rejects_short_password` passes. |
| Existing `tests/test_signup.py` still green. | Full file re-run output attached below. |
| No new dependencies. | `pyproject.toml` and `uv.lock` unchanged (verified in move 3). |

Any row where the right column is blank is an unmet acceptance bullet. The fix is not to approve-with-notes; it is to send the diff back with the specific bullet named. "You approved" is a stronger signal than you mean it to be — if you approve a diff that doesn't meet the brief, the next brief inherits the message that this acceptance bar is optional.

If the brief did not have an acceptance bullet for a behaviour the diff changed, the brief was incomplete. That is a brief-layer fix — see chapter 03 on when to patch the diff and when to patch the brief instead.

## What a real review looks like end-to-end

A worked example makes the rhythm visible. The task: the agent was briefed to fix a bug where `POST /signup` returned a 500 on empty bodies. The acceptance bullet was: "`POST /signup` with an empty body returns 400; existing signup tests still pass; no new dependencies."

A twelve-minute review against this diff:

1. **(3 min) Read every changed line.** Three files touched: `app/routes/auth.py`, `tests/test_signup.py`, `pyproject.toml`. Narrate each hunk. Note two unclear points: a new `try/except Exception` block in `auth.py`, and a reformatted import list.
2. **(2 min) Run every changed test yourself.** `pytest tests/test_signup.py -v` — full file, 14 tests, all green. Save the last 20 lines of output.
3. **(1 min) Confirm every added dependency.** `pyproject.toml` has a new line: `pydantic-settings = "^2.4.0"`. The source has no corresponding import. The dep is probably a leftover from an abandoned refactor. Flag it.
4. **(5 min) Verify every claimed behaviour against the brief.** Empty-body-returns-400 is proven by `tests/test_signup.py::test_empty_body_returns_400`, re-run above. Existing tests green, same output. No-new-dependencies is *violated* by the `pydantic-settings` addition from move 3.
5. **(1 min) Write the review note.** Two issues: the unused new dep, and the `try/except Exception` block that hides a class of errors the brief did not permit. Reject with those two items named; ask the agent to re-run against the specific hunks.

The review takes twelve minutes. The four moves each have a timebox roughly proportional to their failure rate. The result is a review note that names specific hunks, specific tests, and specific manifest lines — not "please clean this up."

## When a move surfaces a defect

Moves 1-3 are mechanical. Move 4 is where most of the judgment lives. When any move surfaces a defect, the review note has three outcomes to choose between:

- **Fix in this diff.** The agent re-runs with the specific problem named. See chapter 03 for the rubric that keeps "fix in this diff" from devolving into a week of round-trips.
- **Fix in the brief next cycle.** The defect pattern is recurring and belongs in the brief or the context pack, not in a per-diff correction. Chapter 03 is the full treatment.
- **Fix in the repo rules.** The defect is a convention the whole codebase cares about. The fix is a lint rule, a pre-commit hook, or a repo-level instruction (see chapter 05 on the automated verification stack and mod-004 on in-repo context).

The three outcomes are not interchangeable. Routing a per-brief fix into a lint rule produces noise; routing a lint-rule-shaped fix into a per-brief Constraint produces drift. Chapter 03 names the decision explicitly.

## Summary

- The structured review pass is **four moves in order**: read every changed line, run every changed test yourself, confirm every added dependency, verify every claimed behaviour against the brief.
- The order is load-bearing — reading informs the test run, the test run informs the dep check, the dep check informs the behaviour verification. Skipping a move does not save time; it moves the cost later.
- Move 4 is where most judgment lives. A two-column `brief acceptance bullet | proof in the diff` note turns "LGTM" into a falsifiable approval.
- When a move surfaces a defect, the review note picks one of three outcomes — fix in this diff, fix in the brief next cycle, or fix in the repo rules. Chapter 03 names the routing rule; chapter 05 names the automation layer.
- Chapter 02 is the catalog of defects this pass is looking for. Chapter 04 goes deeper on test-gaming. Chapter 06 layers security review on top of the four moves. Chapter 07 turns the review notes you accumulate into a per-repo artifact the next session can reuse.
