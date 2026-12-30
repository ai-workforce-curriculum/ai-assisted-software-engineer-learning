# Exercise 03: Build a Context Package

**Role:** AI-Assisted Software Engineer · **Time:** ~3 hours · **Output:** one context package (markdown), a diff log, a short retrospective

## Goal

Build the first version of a reusable context package for a repo you actually work in, then validate it by shrinking two briefs against it. The point of this exercise is not a polished pack — it is the **write-it-once discipline** from [chapter 02](../02-the-reusable-context-package.md). You will prove to yourself that anything you had to write into a brief twice belongs in the pack, and that the pack gets good by being *used*, not by being planned.

A pack that is never referenced is worse than no pack at all — it is a second source of truth that drifts. This exercise forces the reference step on purpose.

## Prerequisites

- [Chapter 02 — The Reusable Context Package](../02-the-reusable-context-package.md). This exercise is the hands-on pair to that chapter; you'll be applying the bootstrap pass and the maintenance loop directly.
- [Chapter 01 — Scaling the Brief](../01-scaling-the-brief.md) is helpful but not required. If you haven't read it, you can still complete the exercise.
- [Chapter 04 — Five brief failure modes](../04-five-brief-failure-modes.md) is a support reference for step 3. The review step turns on distinguishing a *pack gap* ("the pack never said to use `httpx`") from a *brief problem* ("the brief forgot to say don't touch the tests"). Chapter 04 is the taxonomy for the second half of that distinction — without it, every agent miss looks like a pack gap and the exercise's whole point collapses.
- **A note on scope.** Mod-004 (`../../mod-004-repository-level-context/`) is the fuller treatment of repository-level context later in the curriculum — custom skills, slash commands, hooks, harness integration. This exercise is the *writing discipline* — the content and the habit. Mod-004 is the *harness-integration layer* on top of that content. Do not conflate them. If you find yourself wanting to configure hooks here, note it as a mod-004 item and move on.

## Problem statement

Pick a repo you can (a) run the test suite in, (b) has at least two realistic candidate tasks you were going to do anyway, and (c) will be in your working rotation for the next couple of weeks. The third qualifier matters — a pack you build and then never touch again doesn't test the maintenance loop.

Good candidates:

- The repo you used in Exercises 01 and 02 of this module, if it meets (a)–(c).
- A service or library you own at work that you brief the agent against regularly.
- A side project you've been iterating on for more than a week.

If you genuinely don't have a repo that qualifies, use a public open-source repo you've previously run locally and can plausibly file two small PRs against. **Avoid repos you've never touched** — the memory-first pass in step 1 is the whole point. If you have to open the codebase to remember the directory names, the exercise is already defeated.

## Steps

1. **Draft from memory first. 20 to 40 minutes. No exploration.** Open a blank file — do not open the codebase in another window. Write three sections:
   - **Architecture tour.** Top-level directories, request/data-flow path, module boundaries, the handful of load-bearing files. (See [chapter 02 §Architecture tour](../02-the-reusable-context-package.md#1-architecture-tour) for the shape.)
   - **Conventions.** Preferred libraries, naming, error-handling shape, log format, files managed by tooling, taste rules you'd otherwise explain in review.
   - **Test-runner contract.** The literal commands — run all, run one file, run one test by name, lint, type-check, build if separate — and what a green result looks like.

   Save as `CONTEXT.md` at the repo root, or the tool-specific equivalent your team uses: `CLAUDE.md` (Claude Code), `.cursor/rules/` (Cursor), `.github/copilot-instructions.md` (GitHub Copilot), or `AGENTS.md` (picked up by several tools). Pick what the team uses; the shape is the same regardless. If you hit a directory name or a convention you can't remember, leave a `<!-- TBD -->` placeholder and keep moving. The placeholders are evidence, not failure.

2. **Pick two real tasks. Write two briefs that reference the pack.** The tasks should be things you were going to do anyway — a small feature, a bugfix, a refactor, a missing test case. For each one, write a four-part brief (Goal, Context, Constraints, Done) using the shape from [mod-001 chapter 03](../../mod-001-a-first-task-with-a-coding-agent/03-the-four-part-brief.md), but with one discipline: **the Context section references the pack by section path or anchor, never by restating content.** Shapes like `See CONTEXT.md §Conventions` or `Test-runner contract: see CONTEXT.md` are the move. If any brief line you write duplicates something in the pack, either delete it from the brief or promote it to the pack — pick one, do not keep both. Two sources of truth is the bug this chapter exists to prevent.

3. **Run both briefs with the agent.** Save each agent output (diff, command transcript, or wherever your tool records a run) alongside its brief. Then — and this is the review step the whole exercise turns on — note every place the agent got something wrong because the **pack** was wrong or incomplete. Not places the *brief* was weak. If the brief forgot to say "don't touch the tests," that's a brief problem, not a pack problem. If the brief referenced `§Conventions` and the agent still used `requests` instead of `httpx` because the pack never said so, that is a **pack gap**. Those are the ones you're hunting.

4. **Edit the pack to close the gaps. Commit.** Keep a diff log — a plain text file, one bullet per edit, naming the brief that surfaced it. Shape: `- Added §Conventions rule: "Use httpx, not requests." Surfaced by brief #2 (webhook retry fix).` The diff log is evidence that the surfacing-then-promoting loop actually ran. It's also the artefact you'll reread in mod-004 and notice how much of the pack came from running two briefs, not from one planning session.

5. **Short retrospective. 300 to 500 words. Three sections, titled verbatim.**
   - *What the pack said from memory that wasn't actually true.* The placeholders you filled in with wrong names. The library you thought you were using but weren't. The directory that moved.
   - *What I missed entirely.* The convention you didn't realise was a convention until the agent broke it. The test-runner quirk you've internalised so deeply you forgot to write it down.
   - *The single rule I'll apply from now on.* Write this verbatim: *"Anything I had to add to a brief that could apply to the next brief gets promoted to the pack."* Then, under it, one or two sentences on how you'll notice that in your own workflow — what the trigger will look like for you.

## Requirements

Your submission is complete when you have all of these, saved together:

- The committed context pack (`CONTEXT.md` or its toolchain equivalent).
- The two briefs that reference the pack.
- The two agent outputs (diffs and/or transcripts), saved.
- The diff log — one bullet per pack edit, each bullet naming the brief that surfaced it.
- The retrospective, with the three named sections.

## Acceptance criteria

Your submission meets the bar when all of these are true:

- **(a) The pack has all three sections, and the test-runner contract is copy-pasteable commands.** Not descriptions of commands — the actual command strings, exactly as they'd be typed into a terminal, plus what a green result looks like. If a reader has to interpret your test-runner contract, it isn't a contract yet.
- **(b) Both briefs reference the pack by section path or anchor, not by re-stating its content.** `See CONTEXT.md §Conventions` is a reference. Pasting the convention text into the brief is not. If the brief would still make sense with the pack deleted, you're duplicating.
- **(c) The diff log shows at least two real edits to the pack after running the briefs.** Zero edits means one of two things: the briefs were too small to surface anything, or the surfacing step wasn't honest. Either way, go back to step 2 and pick a different pair of tasks. Two real edits is the floor, not the target.
- **(d) The retrospective names the specific gap you missed, not a generic one.** "I missed something about conventions" doesn't meet the bar. "I missed that handlers log the request id on every line — the agent produced a diff that logged the error body without the request id, and I didn't notice until review" meets it.

## Stretch goals

Pick one if you have time. Neither is required for completion.

- **Port the pack to a second tool.** If you wrote `CONTEXT.md`, produce a `.cursor/rules/`-shaped version (or vice versa) and compare. What did the second tool's format force you to say explicitly that the first let you leave implicit? That friction is the stretch-goal lesson. Do not maintain both long-term — pick one source of truth and point the other at it.
- **Add a 30-line "taste calls" section.** Encode the conventions you'd otherwise explain in review every time: "small files are better than clever ones", "one public function per file in `handlers/`", "no new top-level directories without discussion", the specific one-liners your team repeats. Thirty lines is a cap, not a target — if you can't keep it under thirty, the section is doing too many jobs.

## Keep it

The pack is living. Edits to it between now and mod-004 are the measure of whether the discipline stuck — if the pack in two weeks looks identical to the pack you committed today, either the discipline didn't take or you stopped briefing the agent. Mod-004 (`../../mod-004-repository-level-context/`) will extend this exercise with harness integration: turning the pack into skills the agent loads conditionally, hooks that enforce its rules, slash commands that invoke it. The content you write here is the input to that work. Keep the diff log too — it's the single best predictor of which sections of the pack are actually load-bearing versus which were written once and never surfaced a gap.
