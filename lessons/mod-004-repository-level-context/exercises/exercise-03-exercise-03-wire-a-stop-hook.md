# Exercise 03: Wire a Stop Hook

**Role:** AI-Assisted Software Engineer · **Estimated effort:** 2 hours · **Output:** a committed hook script plus one recorded session-end artifact

## Goal

Wire a stop hook — a command the harness runs when a coding agent session ends — that leaves behind one small, useful artifact every time. The goal isn't the script. It's the shift from "did the agent say it was done" to "here is a file on disk I can check." You're turning a norm into something the harness enforces for you.

Before you start, you should have read [chapter 04](../04-hooks-as-team-norms.md). The chapter frames why stop hooks exist, what they can and can't catch, and the rule that a hook which takes 30 seconds is one the team will disable. If you haven't read it, you'll overbuild.

## Pick an artifact

Choose **one** artifact the hook will produce. Pick the one that would have caught a recent mistake in a repo you actually work in. Good candidates:

- **A session summary** — changed files, test status at end of session, any new `TODO` or `FIXME` markers introduced in the diff.
- **A test-result snapshot** — the output of your fastest test target, written to a known path.
- **A committable-state check** — whether the branch is clean, builds, and has no uncommitted staged files the agent forgot about.

Pick one. Not all three. A hook that does three things poorly is a hook the team disables.

Avoid, this time:

- Artifacts that require running the full test suite. If the suite takes more than a few seconds, snapshot a subset. The chapter 04 rule on hook speed is binding.
- Artifacts the agent itself writes. The point of a stop hook is an independent observation, not a self-report.
- Hooks that block the session on the happy path. Silence is the correct behavior when nothing is wrong.

## Steps

1. **Define "wrong" first.** Before you write a line of code, write down — in one or two sentences — what condition should cause the hook to notify or block, and what condition is the silent happy path. If you can't name it precisely, you don't know what the hook is for yet.
2. **Draft a 20-line script.** Shell, Python, or whatever your repo already uses. Twenty lines is a ceiling, not a target. The script should produce the artifact, write it to a conventional location in the repo (not stdout alone), and exit fast on the common case.
3. **Wire it into the harness.** Register the script as a stop hook in your tool's config. For where the hook file lives and how it is registered, see [resources.md](../resources.md) and your tool's primary docs. If you have to guess, mark it `<!-- needs-research: ... -->` in your write-up rather than guessing silently.
4. **Run a real session against it.** Hand the agent a small, real task in the repo — the kind you'd pick in mod-001 Exercise 01. Let the session end naturally. Confirm the artifact landed on disk.
5. **Break it on purpose.** Run a second session that ends in the "wrong" state you defined in step 1 — dirty branch, failing test, stray `TODO`, whatever you chose. Confirm the hook notifies or blocks. If it doesn't, the hook's definition of "wrong" is miscalibrated; fix it.
6. **Write it up.** 200–400 words covering three things: what the hook does on the happy path, what it does on the unhappy path, and one specific scenario where it caught — or would have caught — a mistake you would otherwise have missed. "It will help me catch bugs" is not specific. "It would have caught the time I left three uncommitted files in a dirty worktree before switching branches" is.

## Acceptance criteria

Your submission is accepted when all of the following are true:

- A branch exists with the hook script committed and the harness config updated to reference it. Someone cloning the branch could reproduce your setup without asking you questions.
- One session-end artifact produced by the hook is committed into the repo as an example — a real one from a real session, not a hand-written sample.
- The hook exits fast on the common case. If you can't explain in one sentence why it's fast enough that the team won't disable it, it isn't.
- The hook is silent on the happy path. No noise on every session end. Notifications only when the condition you defined in step 1 is met.
- Your write-up names a specific past or plausible mistake the hook catches. Not a category of mistakes — a single scenario.
- Any harness-specific wiring you couldn't verify from docs is flagged `<!-- needs-research: ... -->` rather than asserted.

## Keep it

Save the hook, the config diff, and the write-up. You'll reuse the "define wrong first" step when you add a second hook, and the committed artifact is the easiest demo of repo-level context doing work on your behalf. The hooks that survive on a team are the ones with a short, specific write-up next to them — write yours while the scenario is fresh.
