# 02 — Keeping Secrets Out of the Sandbox

The single most common first-week incident with a new coding agent is also the most predictable one: the agent reads `.env`, or `~/.aws/credentials`, or `terraform.tfstate`, and the secrets inside it end up in a hosted model provider's logs. The fix is not "be more careful." The fix is a stack of cheap defenses that assume this will happen and prevent it four layers deep.

## Why this matters

The agent is not malicious. It is helpful. When it reads a file to understand how to answer your brief, it does not know which files are sensitive — it only knows which files are reachable (chapter 01, read scope). A one-line brief about "making the deploy script configurable" can plausibly pull `.env`, `kubeconfig`, and `.aws/credentials` into the agent's context on its way to a reasonable answer.

Once a file is in the agent's context, it has crossed three of the five scopes: read (obvious), network (the brief and context go to the provider — see chapter 03), and potentially write (the agent may quote the value back into a comment or a test fixture). You cannot un-send it.

Treat "the agent exfiltrated a secret" as a *when*, not an *if*, and put the defenses in first.

## The four defenses, cheapest to set up first

Use all four. They are not alternatives; they cover different failure paths.

### 1. `.gitignore` and `.env` conventions

The first wall keeps secrets out of version control, which is the thing most tools (and all remote mirrors) actually trust.

- One or more `.env*` files in the repo root, each listed in `.gitignore`.
- A checked-in `.env.example` with *no real values* — just key names and placeholders.
- Credentials never literal in code; only read by name from the environment.

This defense predates coding agents and most teams already have it. The failure mode is subtle: a developer added `.env.local` for a one-off experiment and did not update `.gitignore`. Verify with `git ls-files | grep -i env` once per repo; do not assume.

### 2. Per-tool ignore files that stop the agent from *reading* the file

`.gitignore` only tells Git what not to track. It does not stop a coding agent from opening a file. Each major harness has its own ignore convention:

- Claude Code honors `.claudeignore` (and the project-level `.gitignore` as a secondary source). <!-- needs-research: confirm current Claude Code ignore-file name and precedence rules; expected at docs.claude.com/en/docs/claude-code/ -->
- Cursor honors `.cursorignore` and `.cursorindexingignore`. <!-- needs-research: confirm current Cursor ignore-file conventions -->
- GitHub Copilot's coding agent respects repo-level content-exclusion settings configured in GitHub. <!-- needs-research: confirm current Copilot content exclusion URL and scope -->

A minimal ignore file for most repos:

```
# tool-level ignore — do not let the agent open these at all
.env
.env.*
!.env.example
*.pem
*.key
id_rsa*
.aws/
.ssh/
.kube/
terraform.tfstate
terraform.tfstate.backup
*.tfvars
kubeconfig*
.npmrc
```

The rule: if the file's contents never belong in a model provider's logs, add it. Ignore files are the cheapest defense in minutes-of-work, and they eliminate the most common vector.

### 3. A pre-session secret scanner that fails loudly

Even with the ignore files, a secret can land in the tree through a careless commit, an imported fixture, a generated file, or a dependency. Before you open an agent session, scan:

```bash
# in the repo root, before kicking off an agent session
gitleaks detect --redact --no-banner --exit-code 1
```

If this returns non-zero, do not start the agent session. Rotate the leaked credential, delete it from the tree, re-run. Two tools worth knowing by name:

- [gitleaks](https://github.com/gitleaks/gitleaks) — Go binary, rule-based secret detection, works on both the working tree and full history.
- [TruffleHog](https://github.com/trufflesecurity/trufflehog) — similar scope, with additional live-verification for some credential types.
- [detect-secrets](https://github.com/Yelp/detect-secrets) — Python, maintains a baseline file so known-safe entries don't re-fire.

Any of the three is fine; pick whichever your team already uses. Chapter 06 wires them into the pre-commit layer so they run automatically on every edit, including agent edits.

### 4. Read-only mounts, dedicated runtime users, and redaction hooks

If the agent runs in a container or dedicated environment (which it should, for anything beyond toy tasks), use OS-level separation:

- Mount the repo read-write; mount credential directories (`~/.aws`, `~/.ssh`, `~/.kube`) read-only or not at all.
- Run the agent as a user that cannot read `/etc/shadow`, cannot `sudo`, and cannot escape the repo path for writes.
- For the agent runtime (Claude Code hooks, Cursor command hooks, or an external wrapper), add a *redaction hook* that pattern-matches secret-shaped strings before the content is sent to the provider. This is belt-and-suspenders — the ignore file should have already stopped the file from being read — but a redaction hook catches cases where the secret arrives via command output (e.g., `aws sts get-caller-identity`) rather than via a file read.

A sketch of a Claude Code `PreToolUse` hook that blocks tool calls whose arguments match AWS-key-shaped strings:

```bash
#!/usr/bin/env bash
# .claude/hooks/block-secret-in-tool-args.sh
# Fails non-zero if the tool invocation contains anything that looks like an AWS access key.
if echo "$CLAUDE_TOOL_INPUT" | grep -qE '(AKIA|ASIA)[A-Z0-9]{16}'; then
  echo "blocked: tool input contains an AWS-access-key-shaped string" >&2
  exit 2
fi
```

<!-- needs-research: confirm Claude Code hook event names, env var names ($CLAUDE_TOOL_INPUT may be named differently), and the exit-code semantics for blocking a tool call -->

The idea generalizes: short scripts at the harness's hook points enforce rules the brief alone cannot.

## Subtle variants that still bite experienced users

Experienced users know about `.env`. The next tier of leaks comes from files that *look* operational and get mounted into dev environments without thought:

- **`terraform.tfstate`** often contains the plaintext of every secret the stack provisioned. Add to ignore files and never let it enter the agent's context.
- **`.aws/credentials`** mounted into a dev container because "it's easier than SSO" — the dev container is shared with the agent.
- **`kubeconfig`** with embedded client certificates and tokens.
- **`.npmrc`** with `_authToken` entries for private registries.
- **Jupyter notebooks** where someone hard-coded a key in an exploratory cell and committed the notebook, metadata and all.
- **Test fixtures** that look like dummy credentials but are the real staging credentials copied in "temporarily."
- **CI config** (`.github/workflows/*.yml`) that references secrets by name but also contains deploy keys inline.

For each one, the question is the same: if this file's contents appear in a hosted model provider's logs, is my next action to rotate? If yes, it belongs in the ignore list and behind a scanner gate.

## The rotation posture

If you suspect a secret touched the agent's context — even briefly, even "it probably didn't get sent anywhere bad" — assume it reached the provider's logs and rotate. Do not try to argue your way out of it:

- "The agent only read it for a moment" — the file contents are in the session transcript regardless.
- "My plan has zero-retention" — verify the plan, verify the clause, and even then: rotation is cheaper than certainty. Chapter 03 covers how to actually check.
- "It was only staging" — staging credentials get used against production more often than any post-mortem admits.

The playbook: rotate the credential, invalidate any session tokens derived from it, grep history to see if the value appears anywhere else, update the ignore and scanner rules so the next copy gets blocked. Chapter 08 turns this into an explicit incident step in the per-repo contract.

## Prefer fetching credentials at runtime

The best defense against "the agent read my credentials file" is not having a credentials file:

- AWS SSO or OIDC federation with short-lived tokens, fetched on demand.
- HashiCorp Vault, 1Password CLI, or Doppler fetching values into the environment at the moment of use, not storing them in a dotfile.
- SOPS- or age-encrypted files checked in, decrypted on demand via a key the agent runtime does not hold.

This is a change to how your team handles secrets generally, not specifically to agents. But the agent is the forcing function that makes the change worth doing: a one-second delay to fetch a token from Vault is nothing; a leaked long-lived key is a whole afternoon of rotation and incident paperwork.

## What this means for you

For every repo you run an agent against, confirm all four layers before the first session:

1. `.gitignore` excludes `.env*`, `*.tfstate`, `*.pem`, and similar — and `git ls-files` proves nothing sensitive is tracked.
2. `.claudeignore` / `.cursorignore` / Copilot content exclusions prevent the agent from reading those files.
3. `gitleaks detect --redact` returns zero on the current tree.
4. The agent's runtime cannot read credential directories outside the project, and a harness-level redaction hook catches secret-shaped tool inputs.

If any of the four is missing, add it before the first brief. Chapter 06 is where these move from "manual pre-session step" to "pre-commit hook the agent itself has to pass."

## Summary

- "The agent read my secrets" is a predictable first-week incident. Prevent it with a stack, not with care.
- The four-layer stack: `.gitignore` (keeps secrets out of version control), per-tool ignore files (keeps the agent from reading them), pre-session secret scanner (fails loudly on surprises), read-only mounts + redaction hooks (OS- and harness-level fallback).
- Subtle variants — tfstate, mounted creds, notebooks, test fixtures — bite experienced users more than `.env` does. Put them in the ignore list.
- If a secret may have touched the agent's context, rotate. Do not negotiate with uncertainty.
- Prefer fetching credentials at runtime over storing them in dotfiles. The agent is a forcing function to adopt the posture your team should have anyway.
