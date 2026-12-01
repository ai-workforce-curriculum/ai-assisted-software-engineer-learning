# 08 — The Per-Repo Agent-Security Contract

Everything in the first seven chapters is policy. Policy without a written contract rots the week after everyone agrees to it. This chapter closes the module by producing one durable artifact — a per-repo agent-security contract — that captures the security posture of a specific repo in a form that is reviewable, enforceable, and inheritable by every future session.

## Why this matters

Ad-hoc security posture decays under agents faster than it decays under humans. Reasons:

- Humans accumulate context across years at a company; agent sessions start from zero every time.
- "We're careful" is not auditable. A reviewer cannot tell from behavior alone whether a team has a posture or whether they got lucky.
- Harness defaults drift as tools update; what was deny-by-default last quarter may be allow-by-default now.
- New team members inherit the actual configuration, not the reasoning. Without the reasoning, the configuration gets eroded one "just this once" at a time.

A written contract fixes all four: it names the posture, grounds the defaults, and gives new team members and new sessions the same starting point.

## Where the contract lives

Two reasonable homes, pick one:

- A dedicated file: `SECURITY_AGENTS.md` at the repo root, next to `README.md`, `OWNERS.md`, `CONTRIBUTING.md`. Advantage: discoverable by both humans and agents; easy to link to.
- A section of `CLAUDE.md` (or your harness's equivalent context file) titled "Security posture." Advantage: picked up automatically by every session in Claude Code; no extra step to make the agent read it.

For most repos, put the full contract in `SECURITY_AGENTS.md` and *link to it from `CLAUDE.md`* with the key constraints inlined. That way humans find it where they expect, and agents cannot run a session without seeing the key rules.

## The six sections of the contract

A minimum workable contract has six sections. Below is the shape of each; adapt the specifics to your repo.

### 1. Secrets inventory

What secrets this repo touches, where they live, which files may reference them, how they are rotated.

> **Secrets in use:**
> - Application auth: `APP_AUTH_TOKEN` — fetched at runtime from Vault at path `secret/data/app/auth`. Rotated monthly.
> - Database: `DB_PASSWORD` — AWS SSM parameter `/app/prod/db_password`. Rotated quarterly.
> - External API: `STRIPE_SECRET_KEY` — environment variable from 1Password CLI at session start.
>
> **Allowed references:** by name only (`${APP_AUTH_TOKEN}`). Literal values must never appear in source, config, test fixtures, or documentation.
>
> **Rotation on suspected disclosure:** immediate, via the runbook at `docs/runbooks/rotate-secrets.md`.

Cross-references chapter 02. Agents reading this section know what to look for when a brief mentions credentials, and what not to put in a file.

### 2. Allowed tools and commands

Which tools and commands the agent may invoke in this repo, and which are off-limits regardless of session defaults.

> **Allowed shell commands (deny-by-default elsewhere):**
> - `git status`, `git diff`, `git log`, `git add *`, `git commit *` (not `git push`).
> - `pytest *`, `pytest --snapshot-update` (with explicit approval).
> - `ruff *`, `mypy *`.
> - `rg *`, `ls *`.
>
> **Denied — always confirm with human:**
> - `git push`, `git push --force`, `git reset --hard`, `git rebase --onto`.
> - `gh pr merge`, `gh issue close`.
> - `kubectl apply`, `terraform apply`, `aws *` write commands.
> - `docker push`, `npm publish`, `pip upload`.
> - `curl * | sh`, `wget * | sh`, `sudo *`.

Cross-references chapter 04. The brief's Constraints section can tighten this per task; it should not loosen it.

### 3. Data classification

What data classes live in this repo, and what the agent-briefing policy is for each.

> **Content classes:**
> - `src/public_api/` — public, safe to brief against any approved agent.
> - `src/internal/` — internal, safe for business-tier agents (Claude Code on Enterprise, Copilot Business).
> - `data/customers/` — contains customer PII. Not safe for any third-party agent. Excluded in `.claudeignore`.
> - `vendor/pii_schemas/` — PII schema only (no data); safe to brief.

Cross-references chapter 03 and chapter 07. Tight coupling with the per-tool ignore file so classification is also enforced, not just documented.

### 4. Scanner gates

Which scanners run where, with what rules, and what bypass policy exists.

> **Pre-commit (enforced by `.pre-commit-config.yaml`):**
> - gitleaks (secret scan) — any secret-shaped finding blocks the commit.
> - semgrep p/python p/javascript (SAST) — any `ERROR` severity blocks the commit.
> - osv-scanner on lockfiles — any known high/critical CVE blocks the commit.
>
> **Agent-harness hooks (`.claude/hooks/`):**
> - `pre-write-secret-scan.sh` — fails on AWS/SSH key patterns in Write / Edit tool input.
>
> **CI:**
> - Semgrep full-ruleset, Snyk Open Source test, Dependabot.
>
> **Bypass policy:** no `SKIP=<hook>` by agents, ever. Humans may bypass with a single-commit rationale in the commit message; bypass events are reviewed weekly.

Cross-references chapter 06. This section is also where you record the specific tool versions, so a scanner upgrade is a reviewable change.

### 5. Agent-diff audit policy

How agent-authored diffs are reviewed — who reviews, and what they look for *beyond* a normal code review.

> **Agent-authored diffs are flagged in the PR with a `🤖 agent-authored` label or a commit trailer `Agent-Authored: <tool>` set by the harness.**
>
> **Mandatory review checks (in addition to the standard review):**
> - All five mod-003 defect patterns (hallucinated API, test-gaming, silent dependency, drift, string-matched fix).
> - The four mod-007 chapter 05 patterns (prompt injection via files, insecure output handling, supply-chain risk, context-file poisoning).
> - Verify no new dependencies added without a brief Constraint listing them.
> - Verify no edits to `CLAUDE.md`, `.claude/hooks/`, `.cursor/rules/` without a two-reviewer approval.
>
> **Reviewer eligibility:** the agent-authored flag requires review by a developer who has completed mod-003 and this module. Not everyone with commit access is a valid reviewer.

Cross-references mod-003 and chapter 05. This is where the "agent-authored code is a different kind of review target" policy becomes concrete.

### 6. Incident playbook

If a secret may have been disclosed to an agent provider, the step-by-step response.

> **If you suspect a secret touched an agent session:**
>
> 1. **Rotate immediately.** The runbook at `docs/runbooks/rotate-secrets.md` names the owners and the commands for each credential class.
> 2. **Invalidate derived tokens.** Any session tokens derived from the rotated credential are invalid as of the rotation timestamp.
> 3. **Audit for reuse.** Run `grep -r '<old-value>' .` across every repo that might have seen it, and check your secret manager's audit log.
> 4. **Record the event.** `docs/security/incidents.md` has a 60-second entry template. Date, credential class, rotation window, scanner rule to update.
> 5. **Update the gate.** Whatever let the secret through gets a new scanner rule or ignore entry in this same PR.
> 6. **Notify.** `#security-incidents` in Slack and the security on-call.

Keep this section brutal and short. In the middle of an incident nobody reads prose; they follow the numbered list.

## Ownership of the contract

The contract needs an owner, the way `OWNERS.md` needs an owner. Usually the repo's primary maintainer, with sign-off from the team's security partner. Three ownership rules:

- Updates to `SECURITY_AGENTS.md` require review from the owner and one other reviewer.
- The owner audits the contract against reality once per quarter — allowlist rules still make sense, scanner versions are current, data classifications still match the directories.
- If ownership lapses (owner leaves the team, is reassigned), the contract is re-assigned within a sprint. An ownerless contract rots in weeks.

## The smallest usable contract

For a repo that does not yet have one, start here and iterate:

```markdown
# SECURITY_AGENTS.md

**Owner:** @you · **Last reviewed:** 2026-11-01

## 1. Secrets

- Credentials fetched from Vault at runtime. No literal credentials in source.
- Rotation: see `docs/runbooks/rotate-secrets.md`.

## 2. Allowed tools and commands

- Allowed: `git status|diff|log|add|commit`, `pytest`, `ruff`, `mypy`, `rg`, `ls`.
- Denied (always confirm): `git push*`, `git reset --hard`, `gh pr merge`, `kubectl apply`, `terraform apply`, `aws` writes, `curl * | sh`.

## 3. Data classification

- Public: everything under `src/`.
- Not brief-safe: anything under `data/`. See `.claudeignore`.

## 4. Scanner gates

- Pre-commit: gitleaks, semgrep (python/javascript), osv-scanner.
- Harness hook: `.claude/hooks/pre-write-secret-scan.sh`.
- No `SKIP=` by agents.

## 5. Agent-diff review

- Agent-authored commits labeled with `Agent-Authored: <tool>` trailer.
- Review against mod-003 and mod-007 chapter 05 patterns.
- Edits to `CLAUDE.md` / `.claude/hooks/` require two-reviewer approval.

## 6. Incident

If a secret may have reached a provider: rotate, invalidate, audit, record, update the gate, notify security.
```

Ten lines of substance per section, honest about what the repo actually does. Iterate as the team learns.

## Keeping the contract honest

Two patterns to protect against drift:

- **The contract and the enforcement reference each other.** `SECURITY_AGENTS.md` names the scanner stack; `.pre-commit-config.yaml` has a comment pointing to section 4; `.claudeignore` has a comment pointing to section 3. A change in one triggers a check of the other.
- **Updates get the data-poisoning review.** A PR that edits the contract gets treated like a PR that edits `CLAUDE.md` (mod-007 chapter 05, data poisoning category). Two reviewers, both of whom read the whole file.

## Looping back

This chapter and the ones before it compose:

- **Diagram the blast radius** (chapter 01) before the first task, so you know what you are defending.
- **Keep secrets out of the sandbox** (chapter 02) with a four-layer stack.
- **Know where the data goes** (chapter 03) — provider, tier, retention, training clause.
- **Scope permissions per task** (chapter 04), not per session. Deny by default; confirm remote-state actions.
- **Recognise OWASP LLM Top 10 patterns** (chapter 05) when they show up in your workflow.
- **Use scanners as gates** (chapter 06), not post-hoc audits. Pre-commit is the main lever.
- **Respect the regulated case** (chapter 07): some environments flip every default.
- **Write it all down** (this chapter). The contract is what makes the posture outlast any one developer.

The module is called "Secure Use of Coding Agents." The use happens every day; the security is what you set up before the use begins and check against as it continues. The contract is the artifact that makes the security survive the week.

## Summary

- A per-repo agent-security contract captures the security posture of the repo in a form that is reviewable, enforceable, and inheritable.
- Six minimum sections: secrets inventory, allowed tools / commands, data classification, scanner gates, agent-diff audit policy, incident playbook.
- Location: `SECURITY_AGENTS.md` in the root, linked from `CLAUDE.md`. Both discoverable to humans and inherited by sessions.
- Ownership is explicit; quarterly review; updates reviewed as high-trust code review (the data-poisoning pattern from chapter 05 applies).
- Start with the ten-line skeleton and iterate. A thin honest contract beats a thick aspirational one.
- The module ends where it starts: diagram the blast radius, then set up every chapter's posture, then write them down. The contract is what keeps them live.
