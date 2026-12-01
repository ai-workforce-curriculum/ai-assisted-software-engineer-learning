# Exercise 04: Design a Slash Command

**Role:** AI-Assisted Software Engineer · **Estimated effort:** 2 hours · **Output:** a committed slash-command file plus three recorded invocations

## Goal

Take one task you repeat in a real repository and collapse it into a single slash command. The command should turn what is currently a three-to-five-turn conversation into one short invocation. The point isn't cleverness — it's that the next time this task comes up, you don't retype the setup.

Before you start, you should have read [chapter 05](../05-slash-commands-as-one-shots.md). The chapter sketches a `/scaffold-endpoint-test` command as a shape to study; use its shape, not its specifics.

## Pick a repeated task

Choose a task you did in your repository **in the last week**, not one you imagine you'll do someday. The command that saves you time is the one aimed at something you've already paid for by hand.

Candidates, as prompts for your memory — not a menu to pick from blindly:

- `/scaffold-endpoint-test` — generate a test file for a new endpoint following the repo's conventions.
- `/review-security` — run a scoped security pass over the current diff.
- `/release-notes-since-tag` — produce release notes from commits since a given tag.
- `/adr-template` — start a new architecture decision record in the repo's format.
- `/migrate-one-caller` — update a single caller of an API you're migrating away from.

The thread connecting these: each has a narrow, repeated shape. Each is specific. If your candidate is `/do-the-thing`, it's not specific enough yet.

Avoid, this time:

- Tasks you only did once. One data point isn't a pattern.
- Tasks whose shape changes every time. If the inputs are different enough that no argument spec fits, a slash command is the wrong tool.
- Tasks whose expanded body would need to inline the whole of CLAUDE.md. The command should **reference** repo conventions, not duplicate them.

## Steps

1. **Name the task and the pain.** In one sentence each: what the task is, and what currently takes three-to-five turns about it (missed conventions, wrong directory, forgotten edge case, etc.). If you can't name the pain, you don't yet know what the command is for.
2. **Draft the four parts of the command file.** A name, a one-line description, an argument spec, and the expanded instruction body. Keep the body short: it should delegate to the repo's CLAUDE.md for conventions ("follow the test conventions in CLAUDE.md") rather than restating them. If your body is longer than the CLAUDE.md section it leans on, you're inlining when you should be referencing.
3. **Place the file in the right directory.** The path depends on the tool you're using. <!-- needs-research: slash-command directory conventions per tool (Claude Code, Cursor, others) — point to resources.md --> See `../resources.md` for the current list. Commit the file on a branch named for the command.
4. **Check the argument spec against the friction bar.** Invocation should be short. If the command takes four positional arguments, you have not reduced friction — you have renamed it. Fold defaults into the body, or split the command, until the common invocation is one or two arguments.
5. **Run it on three distinct cases.** Not three variations of the same case — three genuinely different inputs the command will see in the wild. Record the exact string you typed and one line on what the agent produced. The first invocation always works. The third one tells you whether the argument spec is right.
6. **Write the post-mortem.** One paragraph. Which of the three invocations needed a follow-up brief? What would you add to the command body — or the repo's CLAUDE.md — to prevent that follow-up next time? If the answer is "nothing, it was perfect," you likely tested three variations of the same case.

## Acceptance criteria

Your submission is accepted when all of the following are true:

- A branch exists with the command file committed in the repo's command/prompt directory.
- The write-up contains **three example invocations** — the exact strings you typed — each with one line on what the agent produced.
- The write-up contains a **one-paragraph post-mortem** naming which invocation needed a follow-up and the specific change (to the command body or to CLAUDE.md) you would make to prevent it.
- The expanded body references CLAUDE.md (or the equivalent repo context file) rather than restating conventions inline.
- The common invocation is short. If you had to type four positional arguments to get your first case to work, go back to step 4.

## Keep it

Keep the branch and the write-up. You'll reuse them in mod-006 when you start running commands across multiple agents in parallel, and again in mod-008 when you decide which of your commands deserve to live in the repo versus your personal dotfiles. A slash command you wrote, ran three times, and then changed is worth more as a teaching artifact than one that looked clean on the first try.
