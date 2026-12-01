# 04 — Hooks as Team Norms

Prompts ask. Hooks enforce. If a norm has to happen every time, it does not belong in a system prompt or a memory file; it belongs in a hook.

## Why this matters

Most team norms — "run the formatter before committing," "never push without a review," "always run the test suite at the end of a session" — fail the same way. Someone writes them down. The agent forgets. You remind the agent. The agent forgets again. You add the reminder to your memory file. The agent remembers most of the time. On a tired Friday, it doesn't, and something ships that shouldn't.

A **hook** removes the agent's option to forget. The harness runs the hook whether the agent wants it to or not. The norm becomes a property of the environment, not a request the agent can decline.

## The core idea

A **hook** is a command the harness runs at a specific lifecycle moment — before a tool call, after a file edit, at the end of a session, on commit, on push. The harness owns the trigger; the hook owns the behaviour; the agent is subject to both.

The distinction that matters:

- **Prompt instructions and memory files ask the agent to behave.** They are suggestions the agent may follow, drop, or paraphrase.
- **Hooks make the harness enforce behaviour.** They run on the harness's schedule, not the agent's, and their exit code decides what happens next.

The rule of thumb: if the cost of skipping the norm is higher than the cost of a two-second delay every time, put it in a hook. If forgetting is only awkward, a memory file is fine.

## The common hook shapes

Different harnesses expose different lifecycle moments, but four shapes come up in almost every setup.

### Pre-tool-use hooks

Run **before the agent takes a specific action** — typically before a shell command, sometimes before a file write or a network call. The hook inspects what the agent is about to do and either allows it, denies it, or asks the human.

Use these to:

- Gate destructive operations (`rm -rf`, `git push --force`, `drop table`).
- Require explicit approval for a class of commands (anything touching production credentials).
- Block forbidden commands outright (a package manager you've banned, a deprecated deploy script).

<!-- needs-research: confirm per-product config file paths, keys, and matcher syntax for pre-tool-use hooks (Claude Code settings, Cursor rules, Aider config, etc.). The lifecycle names and file locations differ across products and move between versions. -->

### Pre-commit and pre-push hooks

The classical git hooks, in `.git/hooks/` (or managed by a framework that installs them there). These are not AI-specific. They run whether the committer is human, agent, or CI robot — which is exactly what makes them useful here. The agent is subject to the same gate as everyone else.

Typical uses:

- `pre-commit`: run the formatter, run the linter, block commits that fail either.
- `pre-push`: run the test suite, block the push on red.

An agent that learns it cannot commit unformatted code will stop trying.

### Stop hooks

Run **when the session ends** — when the agent returns control, or when the user exits. Use these for the end-of-session hygiene nobody remembers to do manually:

- Run a final lint or test pass and record the result.
- Write a session summary to a known file so the next session has context.
- Post a notification to a dashboard or a chat channel.

<!-- needs-research: confirm which harnesses support a stop/session-end hook and what the exact event name is. -->

### Notification hooks

Fire on **events** — long task completed, approval needed, idle timeout — and tell the human something changed. These are not gates; they are attention routers. When an agent is working for ten minutes on one turn and then needs a decision, the notification is what lets you keep doing other work in the meantime.

<!-- needs-research: confirm notification hook mechanics and payload shape per product. -->

## Design principles

A hook is a small program with an outsized effect on the flow of every session. Four principles keep them from becoming a problem of their own.

### One thing, fast

A hook that takes four seconds and runs on every tool call adds four seconds to every tool call. A hook that runs the full test suite on every file write will destroy the session's rhythm. Each hook should do one thing, do it in well under a second where possible, and defer anything heavy to a later lifecycle moment (pre-push, stop, CI).

### Interrupt only for what matters

A hook that pops up for every edit trains you — and the agent, by watching the transcript — to approve blindly. The approval becomes muscle memory and stops being judgment. Save interrupts for actions where a wrong answer actually costs something: destructive shell commands, writes outside the repo, network calls to production.

### Log loudly when you modify

A hook that quietly reformats the working tree, rewrites a file, or deletes something is a surprise. Surprises corrode trust in the environment. If a hook changes state, it should print what it changed, on one line, in a format the agent will read and include in its summary. Silent mutation is how you end up with diffs nobody can account for.

### Prefer fail-closed for blast radius

For anything irreversible — a push to a shared branch, a production deploy, a `DROP` against a shared database — the hook should **deny the action by default** and require explicit approval to proceed. Log-and-continue hooks are fine for lint warnings; they are the wrong shape for anything you can't undo.

## Example wirings

Described as patterns, not product-specific syntax. Each of these is one hook doing one thing.

### A pre-tool-use hook that denies `git push`

Before the harness runs any shell command, a hook inspects the command string. If it begins with `git push` and the session does not have a `PUSH_APPROVED=1` flag set, the hook exits non-zero and the command does not run. The agent sees the denial, stops, and asks.

```sh
#!/bin/sh
# Pseudocode: harness passes the pending command on stdin or argv.
case "$COMMAND" in
  "git push"*)
    if [ "$PUSH_APPROVED" != "1" ]; then
      echo "Denied: git push requires explicit approval." >&2
      exit 1
    fi
    ;;
esac
exit 0
```

<!-- needs-research: confirm how each harness passes the pending command and acknowledges the hook's exit code. -->

### A pre-commit hook that runs the formatter

In `.git/hooks/pre-commit` (or managed by a framework). Run the formatter against staged files; if anything changed, print the list of changed files and fail the commit so the agent re-stages.

```sh
#!/bin/sh
./scripts/format --staged
if ! git diff --quiet; then
  echo "Formatter changed files; re-stage and retry." >&2
  exit 1
fi
exit 0
```

The agent learns the norm by hitting the wall, not by being asked nicely.

### A stop hook that re-runs the tests

When the session ends, run the test suite once more. Write the result — pass, fail, which tests — to a known path (for example `.session/last-test-run.txt`). The next session can read that file to know whether the tree was left green or red.

Use this to catch the class of failure where the agent said "all tests pass" at turn 7, then edited three more files at turn 8 without re-running.

## Anti-patterns

Four shapes to avoid.

- **Hook forests nobody maintains.** Every team has them: twenty hooks accreted over two years, half of them broken, all of them slow. If a hook has not fired meaningfully in six months, delete it.
- **Hooks that stall the session on every tool call.** A linter that takes three seconds, run before every edit, costs you minutes an hour. Move heavy checks to pre-commit, pre-push, or stop.
- **Hooks that depend on a developer-only secret.** If the hook needs `~/.config/my-team/creds` to run, it will break for every new hire and every CI job. Make hooks work with repo-local state; prompt for secrets separately.
- **Hooks that teach learned helplessness.** A pre-tool-use hook that asks "allow this command?" for every `ls` trains the human to press "y" without reading. The next real question gets the same reflex. Scope the matcher tightly.

## Summary

- A **hook** is a command the harness runs at a specific lifecycle moment; a **prompt** is a request the agent may ignore. Norms that must happen belong in hooks.
- The common shapes are **pre-tool-use** (gate actions), **pre-commit / pre-push** (classical git), **stop** (end-of-session hygiene), and **notification** (attention routing).
- Good hooks do one thing fast, interrupt only for what matters, log loudly when they modify state, and fail-closed on anything with blast radius.
- Anti-patterns to avoid: unmaintained hook forests, per-tool-call stalls, developer-only secrets, and matchers so broad they train the human to approve blindly.
- Memory tells the agent what you want. Hooks make it true.
