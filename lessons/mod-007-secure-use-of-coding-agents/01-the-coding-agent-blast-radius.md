# 01 — The Coding Agent Blast Radius

Before the first task in an unfamiliar repo or an unfamiliar harness, there is one question worth answering: *what can this thing actually touch?* The agent takes multi-step actions in a code environment (that is the whole point — see mod-001 chapter 01). The scope of those actions is the scope of the mistakes they can make, the data they can leak, and the state they can corrupt. That scope is the blast radius. Name it before you delegate.

## Why this matters

First-week incidents with coding agents are almost always blast-radius surprises, not model surprises. The agent didn't misunderstand the task; it did exactly what was in scope, and the scope was wider than you thought. Classic examples:

- The agent ran `pip install` and pulled from a package registry you did not want it reaching.
- The agent wrote a file into `../` because nothing stopped it from leaving the repo root.
- The agent read `.env` on the way to answering a brief that had nothing to do with secrets.
- The agent ran a command that triggered your pre-commit hook, which auto-staged files, which the agent then committed along with the intended diff.

None of these are hallucinations. They are the agent faithfully doing what the harness allowed. Fix them at the harness layer, not by writing longer briefs.

## The five scopes

Any coding-agent harness grants (or denies) five scopes. Enumerate each one for your current setup before you brief it.

| Scope | What to ask | Where it usually lives |
|---|---|---|
| **Read** | Which files and directories can the agent open? What about dotfiles, `.git/`, mounted volumes, sibling repos? | Ignore-files (`.claudeignore`, `.cursorignore`, `.gitignore` indirectly), working-directory boundaries, container mounts. |
| **Write** | Which files can the agent create or modify? Can it touch `.git/`, CI config, pre-commit hooks, the harness's own config? | Working-directory boundaries, read-only mounts, per-tool permission settings. |
| **Shell** | Which shell commands can the agent run? Is the posture deny-by-default (allowlist) or allow-by-default (denylist)? | Harness permission config (e.g., Claude Code `settings.json` permissions block). <!-- needs-research: confirm current Claude Code permission schema field names and location --> |
| **Network** | Can the agent reach the internet? Internal artifact stores? Cloud APIs with creds from the environment? Package registries? | Container network config, shell command allowlist (curl, wget, package managers), harness web-fetch tools. |
| **Tool** | Which non-shell tools does the harness expose — Edit, Write, Grep, WebFetch, MCP servers, custom skills? | Harness tool list, MCP server config, skill / command registry. |

The point of the five-row table is that each row has a *different* configuration knob, and skipping one leaves a surprise. Two teams can have the same shell allowlist and still have very different blast radii if one of them mounted `~/.aws/credentials` into the dev container and the other did not.

### A worked example: Claude Code on a laptop

Here is what one row looks like filled in for a developer running Claude Code against a local working tree, using documented behavior only.

> **Read scope.** Default: the current working directory and its subtree. Dotfiles are included unless an ignore file excludes them. `.git/` is readable. Parent directories (`../`) are *not* part of the agent's working tree by default, but the agent can cd into them via Bash unless shell is restricted. `~/.aws/credentials`, `~/.ssh/*`, `~/.kube/config` are *outside* the working tree but reachable if shell can run `cat` on them.
>
> **Write scope.** Default: same subtree as read, plus `.git/` for operations like commit. Can write new files anywhere `Bash` + `mkdir`/`tee` can reach — not restricted by the harness unless you add rules.
>
> **Shell scope.** Default on first run: Claude Code asks for permission on each new command; in auto-approve or `--dangerously-skip-permissions` modes, that gate is gone. You can configure `settings.json` to deny specific commands or allow specific ones. <!-- needs-research: cite the canonical Claude Code permissions documentation page once URL path is confirmed; expected location under docs.claude.com/en/docs/claude-code/ -->
>
> **Network scope.** Inherits the host: whatever `curl`, `pip install`, `npm install`, `gh api`, etc. can reach from your shell is reachable from the agent's shell. No firewalling by default.
>
> **Tool scope.** Built-in Edit / Write / Read / Bash / Grep / WebFetch. Any MCP servers you have configured. Any skills in `~/.claude/skills/` or project-local skills.

Fill in the same table for your own harness. If you do not know a row, stop and find out. "Probably" is not an answer.

## The second-order blast radius

The direct actions are only half the picture. The agent's edits cascade through:

- **Editor save hooks.** If your editor auto-formats on save and the formatter touches imports or reorders code, the diff the agent produced is not the diff that ends up staged.
- **Pre-commit hooks.** A hook that auto-fixes lint can introduce changes the agent did not write. If the hook *stages* those changes, the agent's commit now contains them.
- **Language servers and generators.** Writing one file triggers `go generate`, `cargo build`, a container rebuild, a schema regeneration. Each of those is a side effect of the agent's edit, not something the agent "did".
- **Hooks in the harness itself.** Claude Code `PreToolUse` / `PostToolUse` hooks run shell commands on tool events. They are a security feature (chapter 06 uses them), but they are also part of the blast radius: a buggy hook can corrupt output or mask failures.

The second-order effects usually bite in the first few sessions in a new repo, when you have not yet learned which auto-tools will run. Treat them as "what else gets written when the agent writes one file?" and audit once per repo.

## Posture for the first task in an unfamiliar repo

Before the first delegated task in a repo or harness you have not tested, do the minimum:

- **Work in an isolated git worktree or container.** `git worktree add ../scratch-branch` costs a few seconds and gives you a disposable workspace. A dev container limits what the agent can reach even if it goes off-script.
- **Scrub the environment of production credentials.** Long-lived AWS keys, GitHub PATs with write scope, production database URLs — these should not be in the shell the agent inherits. Use short-lived creds (AWS SSO, GitHub fine-grained tokens, Doppler / 1Password CLI) or no creds at all for first tasks. Chapter 02 is where this gets detailed.
- **Confine writes to a branch.** The commit the agent produces should land on a branch nobody else is depending on, in a working tree you can throw away. "I can revert" is not a plan; "this tree is disposable" is.
- **Make remote-state calls explicit.** Nothing that leaves the sandbox — no `git push`, no `gh pr create`, no `kubectl apply`, no `terraform apply` — should fire without your approval. Chapter 04 formalizes this as the *confirm-before-mutating-remote-state* posture.

The posture is deliberately paranoid for the first run. Loosen it, deliberately, once you have evidence from the actual harness that the rows above behave the way you expect.

## What this means for you

The chapters that follow each pick one scope and go deeper:

- Chapter 02 (secrets) is mostly a read-scope and network-scope problem.
- Chapter 03 (data disclosure to model providers) is a read-scope problem that leaves your machine entirely.
- Chapter 04 (least privilege per task) is a tool / shell / remote-state problem, scoped by task instead of by session.
- Chapter 06 (scanners as gates) uses hooks (part of the tool scope) to enforce rules at write time.
- Chapter 08 (the per-repo contract) is where all five scopes get written down for your team.

Without the blast-radius diagram, those chapters are a pile of checklists. With it, they are each a column in the table you just filled in.

## Summary

- The blast radius is the set of things your coding agent's actions can touch — read, write, shell, network, and tool scopes.
- Each scope has its own configuration knob. Skipping one leaves the surprise there.
- Second-order effects (format-on-save, pre-commit, generated code, harness hooks) cascade from the direct actions; audit them once per repo.
- For a first task in an unfamiliar harness, work in a worktree or container, scrub production creds, confine writes to a branch, and require confirmation for anything that leaves the sandbox.
- Fill in a five-row blast-radius table for your harness before the first delegated task. The rest of this module assumes you have one.
