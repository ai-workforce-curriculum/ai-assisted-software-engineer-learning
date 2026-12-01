# 04 — Least Privilege, Per Task

The usual permission question is "what should my agent be allowed to do in general?" That is the wrong frame. A session-wide allowlist has to anticipate every task you might run; a task allowlist only has to cover one. Scope permissions per task. It is cheaper, more auditable, and the only way "least privilege" stops being a slogan.

## Why this matters

Permission creep inside an agent harness looks like this: on Monday you approve `git push` for a specific branch cleanup; on Tuesday Monday's rule is still in effect; by Friday the settings file is full of allow-rules nobody remembers approving, and a careless brief can `git push --force` to main because somebody's expired "just this once" allowance is still live.

The alternative is to start from deny-by-default and grant the specific permissions each task needs, in writing, as part of the brief — and drop them when the task ends. Doing this consistently is boring; doing it inconsistently is the thing that keeps post-mortem meetings on the calendar.

This chapter deepens the destructive-actions warning in mod-001 chapter 04. There it was a one-sentence first-task safety tip; here it is the main discipline.

## The three dimensions of permission scope

You do not configure one allowlist. You configure three, and they interact.

### TOOL scope

Which of the harness's tools can the agent call at all. For most coding agents:

- **Read-only tools**: `Read`, `Grep`, `Glob`, `WebFetch` (sometimes). Safe to leave broadly open.
- **Mutating tools**: `Edit`, `Write`, `NotebookEdit`. Safe inside the project tree; dangerous if write scope is unbounded (chapter 01).
- **Shell**: `Bash` / `Terminal`. The riskiest; see below.
- **External**: `WebFetch`, `WebSearch`, MCP servers, custom skills. Each reaches outside the sandbox in ways chapter 01 flagged.

A reasonable default for a repo you don't yet trust the posture on: read-only tools on, mutating tools on with a tight write scope, shell off or deny-by-default, external tools off unless the task needs them.

### SHELL scope

Which commands the agent can run inside the shell tool, and under what posture:

- **Deny-by-default (allowlist)** — only pre-approved commands run; everything else prompts. This is the correct posture for anything with real-world side effects.
- **Allow-by-default (denylist)** — everything runs except pre-blocked commands. Only usable in a fully disposable sandbox (a throwaway container with no mounted creds, no network to anything that matters).

The usual compromise: deny-by-default for one class, allow-by-default for another. For example, `git status`, `git diff`, `ls`, `grep`, `rg`, `cat`, `head`, `tail` auto-approved; everything else prompts. The exact shape depends on your harness. Claude Code configures this via `settings.json` permissions blocks with allow/deny arrays. <!-- needs-research: cite the canonical Claude Code permissions reference page with the current schema -->

A worked example (shape only — your harness's syntax may differ):

```jsonc
{
  "permissions": {
    "allow": [
      "Bash(git status)",
      "Bash(git diff *)",
      "Bash(git log *)",
      "Bash(ls *)",
      "Bash(rg *)",
      "Bash(pytest *)"
    ],
    "deny": [
      "Bash(git push *)",
      "Bash(git reset --hard *)",
      "Bash(rm -rf *)",
      "Bash(curl * | sh)",
      "Bash(sudo *)"
    ]
  }
}
```

<!-- needs-research: confirm Claude Code's actual permission-rule syntax (glob, exact match, regex) in its current docs -->

The deny list is *not* a security boundary — the allowlist is. Denies protect you from obvious patterns; the allowlist is what keeps the long tail of unexpected commands out.

### REMOTE-STATE scope

Anything whose side effects leave your local tree:

- `git push`, `git push --force`
- `gh pr create`, `gh pr merge`, `gh issue close`
- `docker push`, `kubectl apply`, `terraform apply`
- `aws s3 cp` to a prod bucket, `aws lambda invoke` with side effects
- `npm publish`, `cargo publish`, `pip upload`
- Anything that sends mail, pages someone, or posts to Slack

These should *always* confirm with a human before firing, regardless of allowlist state. The confirm gate is the one non-negotiable posture of this chapter. In mod-001 chapter 04 it was "destructive or clearly off-track actions you interrupt the agent for"; in a structured harness it is a hard rule the configuration enforces.

If your harness does not natively support per-command confirmations, build one with a hook (see chapter 06) that intercepts the command, prints the proposed action, and waits for approval.

## Harness-specific pointers

The permission knobs by harness:

- **Claude Code.** `settings.json` at user and project scopes with `permissions.allow` and `permissions.deny` lists. Supports a `--dangerously-skip-permissions` CLI flag that disables the whole system — use only inside a disposable container. Hooks (`PreToolUse`, `PostToolUse`) let you add arbitrary gate logic. <!-- needs-research: confirm Claude Code CLI flag name and current hook event names -->
- **GitHub Copilot coding agent.** Permission is largely implicit in the PR-based model: the agent commits to a branch and a human reviews the PR before merge. There is no per-command shell gate in the same sense. The gate is the review. <!-- needs-research: confirm whether Copilot coding agent exposes command-level allowlisting, and link current docs -->
- **Cursor agent mode.** Settings for "auto-run" per tool; a specific toggle for allowing terminal commands. <!-- needs-research: confirm current Cursor agent command-approval settings and page -->
- **Codex CLI / Aider.** Both are terminal-driven; the gate is often "the shell the agent runs in" — containerize appropriately. <!-- needs-research: confirm whether either exposes per-command allowlist config -->

Even where the harness does not provide fine-grained controls, you can always add them with (a) a wrapper script that intercepts the shell, (b) a pre-commit hook on the repo, or (c) a dedicated OS user with reduced capabilities.

## Per-task scoping in the brief

The Constraints section of a four-part brief (mod-001 chapter 03) is where permission constraints belong. Treat them like any other falsifiable rule:

> **Constraints:**
> - Do not run `git push`, `gh pr create`, or `gh pr merge`.
> - Do not touch files outside `src/api/` and `tests/api/`.
> - Do not install new dependencies.
> - Do not run `terraform apply` under any circumstance.

The brief constraints are the *per-task* layer; the harness settings are the *default* layer. Where they differ, the stricter one wins. If the brief forbids `git push` but the harness allows it, the brief is the correct answer because it is scoped to this task. If the harness forbids `terraform apply` but the brief silently relaxes it, the harness wins because the harness constraint reflects a durable team policy.

This is also how you communicate the posture to a teammate reviewing the brief: they can see the restrictions without reading your settings file.

## The upgrade path

Start restrictive. Loosen deliberately. Never automatically.

- Session begins with deny-by-default on shell and remote-state.
- A specific task requires one additional capability (e.g., `pytest --snapshot-update` to regenerate golden files). Add it in the brief, for this task only. Do not add it to the global allowlist.
- At session end, confirm no residual rules have accumulated.
- Periodically (monthly, or at least per-quarter) audit the global allowlist. Anything whose purpose nobody can remember goes.

The anti-pattern is the "we'll clean it up later" allowlist — rules added mid-session to stop prompts, never removed. It is the harness-permissions equivalent of unmerged feature branches: they look harmless, and in the aggregate they are the thing that leaks state when something goes wrong.

## When you need to lift the gate

Sometimes a task genuinely requires broader shell. Three postures to pick from, in order of preference:

1. **Disposable sandbox.** Spin up a container or VM with no credentials, no outbound network to anything that matters, and run with wide permissions. When the task finishes, destroy the sandbox. This is the correct answer for "the agent needs to run arbitrary installer scripts and I don't want to curate the allowlist."
2. **One-shot elevated session.** Keep the agent in your normal environment but open a time-boxed, scope-named permission ("for the next 15 minutes, `terraform plan` is allowed; nothing else new is"). This matches most mid-task elevation needs.
3. **Standing allowance, documented.** If a specific command genuinely belongs in the default allowlist for this repo, add it to the per-repo agent-security contract (chapter 08), with a one-sentence justification. The contract is reviewed; ad-hoc rules are not.

## Summary

- Session-wide permission grants rot. Scope permissions per task.
- The three dimensions: TOOL (which tools at all), SHELL (which commands, under deny-by-default or allow-by-default), REMOTE-STATE (anything whose effects leave the tree — always confirms).
- Remote-state actions get a non-negotiable human-in-the-loop confirmation, regardless of allowlist state.
- Put per-task permission constraints in the brief's Constraints section; use harness settings for durable team defaults. The stricter rule wins.
- Loosen deliberately. Never accumulate "just this once" rules in the global allowlist. Audit periodically; prefer a disposable sandbox when a task genuinely needs wide permissions.
