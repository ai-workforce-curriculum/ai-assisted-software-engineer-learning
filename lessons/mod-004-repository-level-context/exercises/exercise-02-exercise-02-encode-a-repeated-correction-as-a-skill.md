# Exercise 02: Encode a Repeated Correction as a Skill

**Role:** AI-Assisted Software Engineer · **Estimated effort:** 3 hours · **Output:** a committed skill file plus a before/after write-up

## Goal

Turn one correction you keep retyping into a skill the repository carries for you. The point isn't the skill file — it's noticing which corrections repeat, and shifting them from your fingers to the repo so the next engineer (and the next agent) inherits them.

Before you start, read [chapter 03](../03-skills-encode-workflows-not-prompts.md). The chapter sketches a release-notes skill as a worked shape; this exercise asks you to pick a different topic and follow that shape.

## Pick a repeated correction (the thing the learner is choosing)

You are looking for a **multi-step** correction you've issued to a coding agent at least three times, in any repo you work in. Shapes to consider:

- "Always regenerate the fixture after changing the schema."
- "Every endpoint needs a happy-path test, an auth-failure test, and a validation-failure test."
- "Run the migration dry-run before applying."

Vet your pick:

- It is a workflow, not a one-liner. If it collapses to a single instruction, it's a prompt, not a skill.
- You have issued it at least three times. If you have to invent the third time, pick again.
- Someone else on the team would also benefit. If it's a quirk of your editor setup, it belongs in your dotfiles, not the repo.

A useful trick: open your last 20 agent turns and count repeats. The correction that nags you is often not the one that actually repeats.

## Steps

1. **Find the correction.** Scroll your last 20 agent turns. Write down every correction you issued more than once. Pick the one with the most repeats. Note when it first happened and roughly how many times you've issued it since.
2. **Pick a tool and a path.** Decide where this skill lives: a Claude Code skill, a Copilot Custom Agent, or a Cursor custom agent. The committed path depends on the tool — see [resources.md](../resources.md) for the current conventions. <!-- needs-research: confirm current skills-directory paths per tool before learners run this -->
3. **Draft the skill.** Give it an explicit name, a one-line "when to invoke" description, and ordered steps. Keep it to 3–5 steps on the first version. At least one step must be a **review gate**: a place where you see the output before the next step runs. Do not skip this — a skill with no gate is a script with ambition.
4. **Dry-run it in your head.** Walk through the steps against the last time you issued the correction. If a step is ambiguous when you read it cold, rewrite it. If the gate is at the wrong point (too early to be useful, too late to catch anything), move it.
5. **Invoke it on a real task.** Pick a small, real task in the same repo where the correction keeps coming up. Run the task twice if you can afford it: once with the skill invoked, once without. If you can only afford one run, run it with the skill and compare against your memory of the untooled runs — but say so in the write-up.
6. **Commit it to the repo it governs.** Open a branch, add the skill file at the tool's expected path, and open a PR against the repo where the correction lives. A skill kept in your home directory helps you alone; one in the repo helps the team.
7. **Write it up.** 200–400 words with three parts:
    - **Origin.** One paragraph: what the correction is, when it first happened, how many times you issued it before encoding it.
    - **With and without.** Compare the skill-invoked run to the untooled one. Name at least one round-trip the skill saved.
    - **Where it was wrong.** Name at least one place the skill was underspecified or outright wrong on its first use. First versions are always wrong somewhere; the write-up is where you catch it.

## Acceptance criteria

Your submission is accepted when all of the following are true:

- A branch exists with the skill file committed in the repository's skills directory (the exact path depends on the tool chosen — see [resources.md](../resources.md)).
- A one-paragraph record of the original repeated correction: when it first happened, how many times you issued it before encoding it.
- A short write-up (200–400 words) comparing one agent run with the skill invoked to one without. It names at least one place the skill saved a round-trip and one place it was wrong or underspecified.
- The skill has an explicit name, a one-line "when to invoke" description, ordered steps, and at least one explicit review gate.
- The skill is a workflow (more than one step), not a restatement of a single prompt.

## Keep it

Save the write-up next to your other module artefacts. The "where it was wrong" paragraph is the one you'll reread — first versions of skills are always underspecified somewhere, and the habit of naming the gap is what makes the second version worth having. Later modules will ask you to review and extend this skill; don't throw it away when the PR merges.
