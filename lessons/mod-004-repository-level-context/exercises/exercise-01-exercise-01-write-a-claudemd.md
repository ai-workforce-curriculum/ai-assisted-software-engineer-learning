# Exercise 01: Write a CLAUDE.md

**Role:** AI-Assisted Software Engineer · **Estimated effort:** 3 hours · **Output:** a committed CLAUDE.md plus a before/after comparison write-up

## Goal

Author a real, specific CLAUDE.md for a repository you work in, then measure whether it changes what the agent does. The artifact is a committed file. The learning is in the comparison.

Before you start, read [chapter 02](../02-authoring-a-living-claudemd.md). It lists the six sections you'll write and the tone that keeps them useful. If you skip it, you'll write something that looks like a CLAUDE.md and performs like a README.

If your agent reads a different file (`.cursor/rules`, `.github/copilot-instructions.md`, something else), use that path. The format is the same; the filename is not the point.

## Pick a repo

Choose one repository you actually contribute to. Good candidates:

- A work repo where you've reviewed at least a few PRs in the last month. Your review comments are the raw material for this exercise.
- A personal project with enough shape to have conventions worth writing down.
- A public repo you can clone and run locally, if your work repo is off-limits for AI tooling.

Avoid, this time:

- A brand-new repo. You won't have the review history to mine.
- A repo you only read and never change. You won't know which conventions are load-bearing.
- A monorepo with ten services. Pick one service or package inside it.

## Steps

1. **Harvest the raw material.** Open the last month of your review comments on this repo — PRs you reviewed, not just your own. The comments you wrote more than once are the rules the agent doesn't know yet. Write them down in a scratch file before you start drafting.
2. **Draft the six sections.** Using the list in [chapter 02](../02-authoring-a-living-claudemd.md), write one page covering: architecture tour, conventions, test commands, security boundaries, non-goals, taste calls. Each section gets at least one concrete item. "We write tests" is not concrete; name the directory, the command, and what must be tested. If a section genuinely does not apply, write one line saying why.
3. **Mark what you don't know.** Where you're guessing or where the answer is "I'd have to ask," leave a `<!-- needs-research: ... -->` marker or a TODO inline. Do not fabricate. Honesty about gaps is part of the grade.
4. **Commit it to a branch.** Not pasted into a chat window, not left in a gist. A branch in the repo, with a commit message you'd be willing to defend in review.
5. **Run the A/B.** Pick one small task in this repo — the kind of task from Exercise 01 in mod-001. Write one brief. Run it twice: once with the CLAUDE.md loaded (your agent's standard behavior), once in a fresh session with the CLAUDE.md temporarily removed or ignored. Keep both diffs.
6. **Write the comparison.** 300–500 words with: the brief you used, the diff produced without CLAUDE.md, the diff produced with CLAUDE.md, and one paragraph on which section of your CLAUDE.md made the biggest difference. If no section made a visible difference, say so and diagnose why — that's a real finding, not a failure.

## Acceptance criteria

Your submission is accepted when all of the following are true:

- A branch with a CLAUDE.md (or equivalent file for your agent) committed to the repo. Not a draft, not a chat transcript — a commit.
- A 300–500 word write-up containing the brief, the without-CLAUDE.md diff, the with-CLAUDE.md diff, and one paragraph on which section mattered most. If none did, the paragraph says so and explains why.
- At least one `<!-- needs-research: ... -->` marker or TODO in the CLAUDE.md flagging something you know is incomplete. A CLAUDE.md with zero gaps on first draft is either a lie or a repo too small to need one.
- Every section has a concrete item, or a one-line note explaining why the section doesn't apply to this repo.

## Keep it

The CLAUDE.md is a living document. You'll revisit it in later exercises in this module, and you'll extend it in mod-005 when you start decomposing larger work. The write-up is the baseline — the next time you measure whether context changes agent behavior, this is the number you're trying to beat.
