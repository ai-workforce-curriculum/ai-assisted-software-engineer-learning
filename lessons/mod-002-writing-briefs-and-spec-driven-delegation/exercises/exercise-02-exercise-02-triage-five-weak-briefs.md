# Exercise 02: Triage Five Weak Briefs

**Role:** AI-Assisted Software Engineer · **Time:** ~2 hours · **Output:** five annotated briefs, five rewrites, one cheat sheet

## Goal

Diagnose which of the five failure modes from [chapter 04](../04-five-brief-failure-modes.md) each of the five weak briefs below suffers from, then rewrite each brief to remove the specific failure(s) you named.

The rewriting is the obvious part. The diagnosis is the part that compounds. Anyone can write a cleaner brief when told what's wrong; the rarer skill is noticing what's wrong in a brief you wrote yourself five minutes ago when you were in a hurry. That diagnosis muscle is what makes future-your briefs stay honest after this module ends.

## Prerequisites

- Read [chapter 04: five brief-failure modes](../04-five-brief-failure-modes.md). The whole exercise assumes you can name the five modes from memory.
- Chapters [01](../01-scaling-the-brief.md), [02](../02-the-reusable-context-package.md), and [03](../03-three-brief-genres.md) are helpful references for what a strong brief looks like when you reach the rewrite step.

## The five weak briefs

Work through these in order. For each one, the primary failure mode is called out after the quote — you do not have to guess the primary mode, you have to *confirm* it (and name the secondary modes it also drags in).

1. > "Fix the signup flow so new users can log in after registering. Make the test pass."

   *Primary mode:* underspecified done-criteria.

2. > "Add a background job to retry failed webhook deliveries. Use whatever we usually use for jobs."

   *Primary mode:* missing context.

3. > "Clean up the error handling in the orders module."

   *Primary mode:* unbounded scope.

4. > "Refactor OrderService for clarity. Don't change the public API. Rename methods where it helps. Don't break anything."

   *Primary mode:* ambiguous constraint priority.

5. > "Add idempotency keys to the payment endpoint. Do not add any new fields to the request body. Accept an Idempotency-Key header."

   *Primary mode:* embedded contradiction.

Use the briefs verbatim. Do not silently clean them up in your head before diagnosing — that defeats the exercise.

## Steps

1. **Diagnose each brief.** For each of the five, write a short diagnosis block:
    - *Primary mode*, in one sentence — confirm (or, if you disagree, argue against) the mode called out above, and say *where in the text* the mode shows up.
    - *Secondary modes*, up to two, in one sentence each — which other failure modes from chapter 04 does this brief also trigger, and where?

   Keep each sentence tight. If you're writing a paragraph, you're explaining the mode, not pointing at it.

2. **Rewrite each brief.** For each of the five, produce a rewritten version that removes the primary failure mode. The rewrites do not need production polish — this is a drill, not a portfolio piece — but the named defect must be gone. Use the four-part skeleton (Goal, Context, Constraints, Done) from mod-001 chapter 03 as scaffolding; add the extra parts from chapter 01 of this module (non-goals, boundary conditions) where they're the lever that kills the defect.

   Where you need a specific fact about a real codebase, use your own project (or any repo you can run tests in). Where the brief would need to reference a real file, use a real path. Inventing a plausible-sounding file name is the same defect as missing context; it just hides better.

3. **Build the cheat sheet.** Across your five rewrites, build a one-page cheat sheet with exactly one row per failure mode. Each row names a single **cue** — a textual or structural signal that would let future-you spot that mode in your own briefs before you hit enter. The cue must be specific enough that another engineer could use it as a grep pattern or a checklist item, not a vibe.

   Examples of the altitude the cue needs to hit:
    - For underspecified done-criteria: "Done section contains the words 'works', 'better', 'cleaner', or 'nicer'."
    - For missing context: "Brief names a system ('the jobs thing', 'our usual queue') but does not name a file path."

   Do not use those two as your own entries — write your own, from the rewrites you just did.

## Requirements

Your submission must include all of the following:

- **Five diagnoses**, one per weak brief, each naming the primary mode and up to two secondary modes.
- **Five rewrites**, one per weak brief, each one removing the primary mode at minimum.
- **One cheat sheet**, five rows, one cue per failure mode.
- **A per-rewrite one-liner** for each of the five rewrites: "what I removed, and what I deliberately left in." The "left in" half matters — it forces you to notice when you're over-rewriting past the defect into gold-plating.

## Acceptance criteria

Your submission is accepted when all of the following are true:

- Every diagnosis names a specific failure mode **from chapter 04**, not a vague "it's unclear" or "it's too short." If a diagnosis could apply equally to any of the five modes, it's not a diagnosis yet.
- Every rewrite is testably better: the specific defect is gone, confirmable via the one-minute brief test from mod-001 chapter 03. "Feels clearer" is not confirmation; the one-minute brief test is.
- Every cheat-sheet cue is specific enough to catch future briefs. "Done section is vague" does not meet the bar. "Done section has no command to run, no file to open, and no assertion to check" does.
- The per-rewrite "what I removed, and what I left in" one-liners are honest. If every one says "I removed everything bad and added everything good," redo them — you're narrating, not diagnosing.

## Stretch goals

Pick one of the following, or both if you're on a roll:

- **Triage your own.** Pick one of your real recent briefs (Exercise 01 of this module is a reasonable source, or anything you've sent an agent in the last two weeks), and run it through the same triage: diagnose, rewrite, add the cue it exposed to your cheat sheet. The point is proving the drill transfers out of the contrived five.
- **A/B the rewrites against the weak originals.** For two or three of the five, hand the weak brief to your agent in one fresh session and the rewrite to the same agent in another fresh session. Keep both diffs. Note which failure mode visibly produced which defect in the weak-brief output — this is the evidence that the diagnosis you wrote in step 1 was pointing at something real.

## Keep it

The cheat sheet goes on your desk — physical paper, pinned tab, whatever your "I will actually see this" surface is. Reread it before you send a brief, every brief, for the next month. The habit you are trying to build is not "write good briefs" — it is "notice, in the three seconds before hitting enter, that this brief has one of five named smells." After a month of rereading, the cues become reflexes and the sheet can come down.

If, at the end of that month, you notice a sixth cue that keeps catching your briefs, add it as a sixth row. The chapter names five because the posting sample named five; your personal cheat sheet is allowed to be longer than the curriculum's.
