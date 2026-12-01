# Exercise 01: Brief Three Genres

**Role:** AI-Assisted Software Engineer · **Time:** ~2 hours · **Output:** three source documents, three briefs, one short reflection

## Goal

Translate three different kinds of real input — a product ticket, a bug report, and a paragraph of a design doc — into three agent-ready briefs that all follow the same four-part skeleton (or the six-part extension when the task's blast radius demands it).

The skill being practised is not writing briefs from scratch. It is *translation*: taking the shape of the input you were handed and reshaping it into the shape the agent can execute on, without losing fidelity and without inventing requirements that aren't there. Each genre leaks a different kind of information and hides a different kind of gap. This exercise makes you feel all three in one sitting.

## Prerequisites

Before you start, you should have read:

- [Chapter 01](../01-scaling-the-brief.md) — the six-part extension to the four-part skeleton, and when to use which.
- [Chapter 02](../02-the-reusable-context-package.md) — what belongs in the Context package vs. inline in a brief.
- [Chapter 03](../03-three-brief-genres.md) — the worked examples for ticket, bug report, and design-doc translation. The three samples in this chapter are your fallback inputs if you don't have your own.
- [Chapter 04](../04-five-brief-failure-modes.md) — the five failure modes you are translating *away from*: underspecified done-criteria, missing context, unbounded scope, ambiguous constraint priority, embedded contradictions.

If you have not read chapter 03's worked examples, do that before step 1 — otherwise you will reinvent the translation moves from first principles and the exercise will take four hours, not two.

## Problem statement

You need three source documents, one from each genre:

1. **A product ticket** — anything from Jira, Linear, GitHub Issues, or an equivalent tracker. Written by a PM or designer, not by you. A feature request or small enhancement.
2. **A bug report** — a user-facing or QA-filed report. Steps-to-reproduce, expected vs. actual, maybe a stack trace. Written in the voice of "something is wrong," not in the voice of "here is the fix."
3. **A design-doc paragraph** — one paragraph from an architecture note, RFC, or design review. Prose, not bullets. The kind of paragraph that assumes shared vocabulary and leaves the implementation author to figure out which files and which seams.

**Option A (preferred): use real inputs from your own work.** Grab them verbatim from whatever tracker and doc tool you use. Do not clean them up. The messiness is the point.

**Option B (fallback): use the three samples from [chapter 03's worked examples](../03-three-brief-genres.md).** If you don't have access to three real inputs, start from the chapter's samples — but re-ground each one against a repo you can actually run. Swap the file paths, test commands, and concrete details for ones that match a real codebase. A ticket about an API endpoint is useless if there's no API you can run the resulting brief against.

Do not do both. Pick one option and commit to it. Mixing real and fictional sources muddles the reflection at the end.

## Steps

1. **Collect the three source documents verbatim.** Paste each one into its own file (`source-ticket.md`, `source-bug.md`, `source-design.md`) without editing. No typo fixes, no reformatting, no "I'll just clarify this one line." The source is the source. Everything you want to change goes into the brief, not the source.
2. **Translate each source into a brief.** Use the four-part skeleton from mod-001 chapter 03 by default (Goal, Context, Constraints, Done). If the task genuinely spans multiple files or services, switch to the six-part skeleton from [chapter 01](../01-scaling-the-brief.md) (Goal, Context package, Constraints, Acceptance criteria, Boundary conditions, Non-goals). Pick one shape per brief; don't half-upgrade. Save each brief next to its source: `brief-ticket.md`, `brief-bug.md`, `brief-design.md`.
3. **Reference the context package by path, or mark the gap.** If you already have a context package for the target repo (from mod-002 Exercise 03, or an earlier draft), link to it from each brief. If you don't, write one line in each brief naming what the context package *would* contain — architecture tour, conventions, test-runner contract — and note that it's a gap. Exercise 03 is the full treatment; this exercise just asks you to notice the hole.
4. **Run the one-minute brief test on each.** The test is: can a teammate who isn't you read this brief and (a) name the files that will change, (b) name the test or check that proves Done, and (c) name one thing the agent is *not* allowed to do? If any of the three briefs fails on any of the three questions, fix the brief. Do not move on until all three pass. (This is the single highest-leverage habit in the module — do not skip it.)
5. **(Optional, strongly recommended) Run each brief.** Hand each brief to the agent in a fresh session — three separate sessions, so no cross-contamination. Save each output next to its brief: `output-ticket.diff`, `output-bug.diff`, `output-design.diff`. Do not fix the output in this exercise; that's Exercise 02's job. Save it as-is.
6. **Write a short reflection (300–500 words).** Four sections:
    - **Which genre was hardest to translate, and why.** Name the specific gap the genre hid from you. Tickets hide constraints. Bug reports hide scope. Design docs hide acceptance criteria. Which did your three sources do, specifically?
    - **Which part of the skeleton saved the most review time.** Of Goal, Context, Constraints, Done (or the six-part extension), which one did the most work? This is the part you will under-invest in next time unless you name it clearly now.
    - **One concrete failure the translation prevented.** Name something you are reasonably sure the agent would have gotten wrong if you had handed it the source document instead of the brief. Be specific. "It would have been confused" doesn't count.
    - **One line to add to your context package.** The repo-level fact that, if it had been in the context package, would have shortened one of the three briefs by at least a sentence.

## Requirements

Your submission must include:

- **Three source documents**, saved verbatim: `source-ticket.md`, `source-bug.md`, `source-design.md`.
- **Three derived briefs**, each using the four-part or six-part skeleton explicitly (headings present, not implied): `brief-ticket.md`, `brief-bug.md`, `brief-design.md`.
- **The reflection** (300–500 words), in a single file: `reflection.md`.
- **A one-liner context-pack edit**, captured at the end of the reflection, in the form: `Add to context package: <one sentence>`. This is the artifact the exercise's reflection step produces — don't bury it.
- **(If run) Three agent outputs**, saved next to their briefs.

## Acceptance criteria

Your submission is accepted when all of the following are true:

- Each of the three briefs is *agent-ready*: a teammate who has access to the same repo could hand it to an agent and get back a diff you'd be willing to review. "Agent-ready" is a higher bar than "written down" — it means file paths are named, the test or check that proves Done is named, and the Context section points at real files, not at a vague area of the codebase.
- Each brief names at least one specific file path and at least one specific acceptance bullet. "It should work" and "it should match the spec" are both automatic fails. If the acceptance bullet can't be falsified by running a command or reading a diff, rewrite it.
- The reflection names a *concrete* failure the translation prevented — a specific wrong file the agent would have touched, a specific missing edge case, a specific constraint the agent would have ignored. Generic answers ("it would have gone off-track") do not meet the bar.
- If you ran the briefs against the agent, the three outputs are saved alongside the three briefs, unedited. Running the briefs is optional; saving the outputs unedited, if you ran them, is not.

## Stretch goals

- **A fourth genre.** Translate one more input from a messier source: an incident post-mortem, a customer-support escalation chain, a Slack thread of complaints distilled into a task. These genres hide more context than the three canonical ones and are worth practising before you need them under pressure.
- **A team cheat sheet.** Turn the gap patterns you noticed (tickets hide X, bug reports hide Y, design docs hide Z) into a one-page reference your team can pin next to the tracker. One concrete example per gap. Ship it to the team and watch which gap gets closed first.

## Keep it

Save the three source documents, the three briefs, the reflection, and (if you ran them) the three outputs together. You'll come back to this set twice in this module:

- **Exercise 02 (Triage five weak briefs)** uses your three briefs as the strong-side baseline when you grade the weak ones. If your Exercise 01 briefs aren't actually strong, the triage exercise will surface it — which is fine, but go in expecting it.
- **Exercise 04 (Acceptance criteria under pressure)** drills the acceptance-criteria bullet from each of your three briefs. The one you wrote most carelessly here is the one that will cost you the most there.
