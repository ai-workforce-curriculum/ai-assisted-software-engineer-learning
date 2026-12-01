# 05 — Slash Commands as One-Shots

Most agent sessions have a handful of prompts that get retyped week after week. Rewrite a test for the new convention. Draft release notes from a range of commits. Summarise a pull request before review. Each of those is a short, stable instruction that you keep producing from memory. A **slash command** is the file that lets you stop doing that.

## Why this matters

The brief is the step with the highest leverage in the task cycle, and most engineers write the same three or four briefs over and over. Retyping them is not neutral — each retype is a chance to drop a clause, forget an acceptance bullet, or shorten a prompt that worked into one that doesn't. A slash command fixes the wording once, in a file, and gives you a two-token invocation that expands to the full instruction every time. The ergonomic win is small. The consistency win is large: the prompt you ran last Tuesday is the prompt you run today, bit for bit.

## Definition

A **slash command** is a short, user-triggered instruction — a name, often with one or two arguments — that expands to a longer, predictable prompt the agent then executes. You type `/review 1423`; the agent receives the expanded review instruction with the PR number substituted in, and runs it.

Three properties matter:

- **It is user-invoked, not agent-chosen.** You decide when to run it. The agent does not pick it off a shelf.
- **It is a shortcut, not a program.** The expansion is a prompt, same kind the agent would receive if you typed it by hand.
- **It is stable.** You don't tune the body per invocation. If you're editing the expansion every time you call it, it isn't a slash command yet — it's a snippet.

## Slash commands vs. skills

Chapter 03 covered **skills**: opt-in workflows the agent may invoke when the situation matches. The two mechanisms overlap in what they can express, but the ergonomics differ, and the difference is load-bearing:

- A **skill** is picked by the agent. You write the trigger conditions; the agent decides whether a task fits. Good for workflows you want applied consistently across sessions, including sessions where you forgot the workflow exists.
- A **slash command** is picked by you. The agent never invokes it on its own; you type the name. Good for prompts *you* want to fire deliberately at a specific moment.

A practical rule: if you want it to run **whenever the situation calls for it**, write a skill. If you want it to run **only when you ask**, write a slash command. Some workflows end up as both — a slash command for the explicit invocation, a skill for the ambient case — and that is fine.

## When to make one

Three signals. If two of the three fire, write the command.

- **Repetition.** You type or paste the same prompt more than three times a week. Twice a month isn't enough; the file will rot before you use it.
- **Small argument surface.** The prompt varies in one to three slots — a file path, a PR number, an issue id, a date range. If the "arguments" are really free-form context that changes every run, a slash command will not save you keystrokes.
- **Stable expansion.** The body of the prompt doesn't need tuning per call. You know what the prompt should say; you're tired of typing it.

Commands that fail these tests usually fail by being too general ("/help-me-with-this-pr") or too specific ("/review-the-auth-refactor-pr-1423"). The sweet spot is the task that is narrow enough to script and broad enough to run weekly.

## Anatomy of a good slash command

Four parts. Keep each one small.

- **A short, memorable name.** One or two words, hyphenated, named after the action. `/review`, `/scaffold-test`, `/release-notes`. If you can't remember the name a week later, the name is wrong.
- **A one-line description.** What it does, in a sentence a teammate could read and understand. This goes in a comment at the top of the command file so future-you knows why the file exists.
- **An argument spec.** The one to three values the invocation takes, named. `pr_number`, `file_path`, `since_ref`. Positional or keyword is fine; be consistent across your commands.
- **The expanded instructions.** The real prompt — the full brief the agent receives after substitution. This is where the design work lives. Write it as you would write a brief by hand (goal, context, constraints, done), then parameterise the one or two slots that vary.

How any particular product (Claude Code, Cursor, Copilot) names its command directory, file extension, and argument syntax varies. See resources.md and the primary docs.

<!-- needs-research: confirm the current file locations and argument-substitution syntax for slash commands in Claude Code, Cursor, and the GitHub Copilot coding agent. Do not guess paths; cite the product docs directly. -->

## A worked-example sketch

Suppose your repo has a convention for HTTP endpoint tests: a happy-path case, an auth-failure case, and a validation-failure case, each in a sibling file matching the endpoint path. You write this trio once or twice a week. A reasonable slash command for it:

```
/scaffold-endpoint-test <endpoint_path> <method>
```

Invocation:

```
/scaffold-endpoint-test /api/v1/widgets POST
```

The expansion the agent receives is a full brief: locate the endpoint handler at the given path, infer the request schema, generate three test files following the repo's naming convention — one happy-path, one 401/403 for the auth cases the middleware enforces, one 422 for a schema-violation case — and stop without running the tests, so you can review.

Notice what the command does and doesn't do. It **doesn't** invent coverage goals or decide which validations are important; those live in the repo's convention and in the handler. It **does** encode the "three test files, these three shapes, this naming" rule that you'd otherwise retype every time. The prompt body is where the convention is written down; the invocation is just the switch.

The implementation — where the file lives, how arguments are interpolated, how the agent is told to stop before running — is product-specific. The *shape* above is portable.

## Design pitfalls

Four failure modes to watch for.

- **Silent chaining without a review gate.** A command that runs three sub-steps, each editing files, and returns at the end is tempting. It also skips the review step between edits. Either make it one small step, or build in an explicit "stop and show me the diff" between stages. The review discipline from mod-001 doesn't disappear because you wrapped the prompt in a name.
- **Named after the topic, not the action.** `/auth` is a bad name — it describes an area, not a task. `/scaffold-auth-middleware-test` is a good name; it says what will happen. When you catch yourself writing a noun-only name, add the verb.
- **More arguments than the prompt is worth.** If the invocation is `/do-thing --mode=x --strict --since=main --exclude=vendor --tests-only`, you have rebuilt the command line, poorly. The prompt would have been shorter. Cap at three arguments; if you need more, split into two commands or move the extras into the body.
- **Unversioned drift.** Slash commands live in files. Files belong in the repo (or a dotfile repo) alongside the prompts they encode. A command that only exists on one laptop is a command the rest of the team cannot use and cannot review. Treat command files as code: commit them, review changes, and remove ones that stop getting used.

A lighter pitfall worth naming: commands that *could* be skills instead. If you find yourself wanting the command to run automatically "whenever the agent sees situation X", that's a skill. Don't force a slash command to carry the trigger logic a skill would carry better.

## Summary

- A slash command is a user-invoked shortcut: a short name plus one to three arguments that expands to a stable, longer prompt.
- Different from a skill in who picks it: you pick a slash command deliberately; the agent picks a skill when conditions match.
- Write one when the same prompt runs more than three times a week, varies in one to three slots, and doesn't need tuning per call.
- Anatomy: short action-named name, one-line description, small argument spec, a full brief as the expansion body.
- Watch for silent chaining without a review gate, topic-named commands, argument bloat, and files that never make it into the repo.
