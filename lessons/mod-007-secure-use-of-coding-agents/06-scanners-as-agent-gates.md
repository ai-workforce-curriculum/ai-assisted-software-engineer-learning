# 06 — Scanners as Agent Gates, Not Post-Hoc Audits

Secret scanners, SAST, and SCA tools were designed to catch human mistakes on CI, after the fact. For agent-written code, "after the fact" is too late: the agent has already moved on to the next task, and you have ten diffs stacked up to review instead of one. The move this chapter teaches is to push those same scanners *left* — into pre-commit and into the agent's harness — so they stop being audits and start being prerequisites for landing a diff.

## Why this matters

The review window for agent-generated code is thin. One brief produces five file edits in under a minute; the agent then wants to proceed. If your defense is "CI will catch it," you have accepted that:

- The vulnerable code has already been committed.
- The secret (if there was one) has already been pushed to a remote.
- You will do the review at CI-failure time, which is after you have already context-switched twice.

Scanners at pre-commit (or earlier) fix this: the agent's `git commit` fails, the agent sees the error, and the agent either self-corrects or surfaces the problem to you *before* the diff leaves your machine. The scanner becomes a function the agent must satisfy to make progress, the same way tests already are.

## The four gate points

From left (earliest) to right (latest), the places a scanner can run:

### 1. Pre-session — scan the repo before the agent sees it

If secrets are already in the tree when the agent opens, the agent will encounter them. Scan first:

```bash
gitleaks detect --redact --no-banner --exit-code 1
```

Non-zero exit? Rotate the leaked credentials, clean history (`git filter-repo` or equivalent for anything sensitive), re-scan, then start the session. This is a human step; it is not automatable all the way because the "rotate" bit requires judgment. Chapter 02 already laid this out — this chapter notes that the pre-session scan is also the correct spot to catch any residual mess before the agent has a chance to reproduce it.

### 2. Pre-commit — the main lever

This is where most of the real work goes. A `.pre-commit-config.yaml` in the repo wires hooks into `git commit`; the agent runs `git commit` as part of its normal workflow and the hooks fire against the staged diff. If a hook fails, the commit does not happen.

A minimal example:

```yaml
# .pre-commit-config.yaml
repos:
  - repo: https://github.com/gitleaks/gitleaks
    rev: v8.18.0  # pin to current; update deliberately
    hooks:
      - id: gitleaks
        name: gitleaks (secret scan on staged diff)

  - repo: https://github.com/semgrep/semgrep
    rev: v1.75.0  # pin to current
    hooks:
      - id: semgrep
        args: ["--config", "p/python", "--config", "p/javascript", "--error", "--quiet"]
        name: semgrep (SAST on staged diff)

  - repo: https://github.com/google/osv-scanner
    rev: v1.8.0  # pin to current
    hooks:
      - id: osv-scanner
        args: ["--lockfile", "pnpm-lock.yaml", "--lockfile", "poetry.lock"]
        name: osv-scanner (SCA against known-vulnerability database)
```

<!-- needs-research: confirm current rev tags and hook IDs for each tool; these move on a release cadence of weeks to months -->

Three tools, three concerns:

- **gitleaks** — catches the secret-shaped-string in the staged diff before it is committed.
- **Semgrep** — catches a subset of insecure-output-handling patterns (chapter 05, LLM05). Its `p/*` named rulesets are a good start; tune after.
- **osv-scanner** (or Snyk, Trivy) — catches known-vulnerable dependencies in lockfiles. If the agent added a package with a published CVE, this is where you find out.

Install the pre-commit framework once per developer (`pip install pre-commit`, then `pre-commit install` inside the repo); after that, hooks run on every `git commit`. The pre-commit framework homepage is at <https://pre-commit.com>. The specific tools are documented at:

- gitleaks — <https://github.com/gitleaks/gitleaks>
- TruffleHog — <https://github.com/trufflesecurity/trufflehog>
- detect-secrets — <https://github.com/Yelp/detect-secrets>
- Semgrep — <https://semgrep.dev>
- OSV-Scanner — <https://github.com/google/osv-scanner>
- Snyk CLI — <https://docs.snyk.io>
- Trivy — <https://github.com/aquasecurity/trivy>

<!-- needs-research: confirm the above URLs resolve to canonical docs, including the pre-commit integration page for each tool -->

### 3. Agent-harness hooks

Some harnesses expose their own hook system that fires *before* the agent even tries to commit. Claude Code supports `PreToolUse` and `PostToolUse` hooks that run on every tool invocation. <!-- needs-research: confirm Claude Code hook event names and environment variable conventions --> You can wire a hook that inspects `Write` / `Edit` tool arguments for secret-shaped content and blocks the tool call:

```bash
#!/usr/bin/env bash
# .claude/hooks/pre-write-secret-scan.sh
# Triggered before a Write tool call. Fails non-zero to block the write.
content="${CLAUDE_TOOL_INPUT:-}"
if echo "$content" | grep -qE '(AKIA|ASIA)[A-Z0-9]{16}|-----BEGIN (RSA |EC |DSA |OPENSSH )?PRIVATE KEY-----'; then
  echo "blocked: Write tool input contains secret-shaped content" >&2
  exit 2
fi
```

The hook catches the *intent to write* a secret before the file is created. Belt-and-suspenders with pre-commit: pre-commit catches it at commit time; the harness hook catches it at write time. The redundancy is intentional — if the agent puts a secret in one place, the two layers cover different windows.

Mod-004 chapter 04 teaches hooks as a team-norm encoding mechanism. This chapter uses them specifically as a security gate.

### 4. CI — the last net, not the first

CI-side scanners (Snyk, Semgrep, Dependabot, GitHub Advanced Security secret scanning) are still useful, but they are backstop. By the time CI tells you there is a secret in a diff:

- The diff is already on a remote branch.
- Whoever has read-access to that branch has read-access to the secret.
- Rotation is now mandatory regardless of your "maybe it wasn't actually logged" reasoning.

Dependabot (<https://docs.github.com/en/code-security/dependabot>) and GitHub secret scanning with push protection (<https://docs.github.com/en/code-security/secret-scanning>) are useful as layered defenses, not replacements. <!-- needs-research: confirm current Dependabot and push-protection URLs -->

The rule: scan at pre-commit *first*; have CI scan again *second*. If a secret only shows up at CI, the pre-commit layer failed and that is a bug to fix, not a system working as intended.

## Why this works with agents specifically

Pre-commit hooks produce actionable error output, and coding agents are good at reading error output. When gitleaks rejects a commit with:

```
Secret found: AWS Access Key
File: src/config.py:42
Commit: (uncommitted)
```

...an agent sees this, typically understands what happened, and self-corrects by replacing the literal with a reference to an environment variable. You can brief the agent to expect this: "Pre-commit hooks will reject commits with secrets or known-vulnerable dependencies. Read the hook output and fix the issue before retrying."

This is a different kind of feedback loop than manual review. The scanner is the primary reviewer for the easy cases (literal secrets, obvious SQL concatenation, known-vulnerable packages); the human reviewer (mod-003) handles the hard cases (architectural drift, test-gaming, subtle logic errors). The scanner catches what it catches cheaply; the human catches what the scanner cannot.

## When a scanner false-positives

Scanners will occasionally fire on things that are not real problems: a test fixture that includes a dummy credential pattern, a comment that includes a regex that matches a secret shape, a package your SCA tool does not recognize.

The correct response is to **narrow the rule**, not to disable the hook:

- `gitleaks` — update `.gitleaksignore` with specific allowed fingerprints.
- `detect-secrets` — maintain a baseline file with approved entries.
- `semgrep` — add `nosemgrep:` pragmas with a justifying comment at the specific line.
- `osv-scanner` — pin the version allowlist with documentation.

The pre-commit framework supports a `SKIP` environment variable (`SKIP=gitleaks git commit`) that skips specific hooks. This is a **code smell** in day-to-day use: if you catch yourself typing `SKIP=` more than occasionally, one of three things is true: the hook is misconfigured, the diff is wrong, or you are tired. None of the three is solved by skipping.

For agent-run commits, `SKIP` should be unavailable: the agent should never be in a position to decide a scanner's judgement is overrideable. If a legitimate exception exists, you — the human — handle it by hand, with the hook explicitly disabled on the specific commit and the reasoning in the commit message.

## Error messages that agents can act on

Design the scanner output the agent sees so that the agent has a reasonable chance of self-correcting without human intervention:

- The output should name the file, line, and rule in a format the agent can parse.
- The output should suggest a next action where possible (e.g., "use environment variable `AWS_ACCESS_KEY_ID` instead of literal").
- Exit codes should be unambiguous (0 = pass, non-zero = fail; no "pass with warnings" that the agent might ignore).

The tools above do most of this out of the box. If you write a custom hook, follow the same conventions.

## What this means for you

Minimum viable scanner stack for a repo you take seriously:

1. `pre-commit` installed; `.pre-commit-config.yaml` with gitleaks + Semgrep + OSV-Scanner (or the equivalents your stack prefers).
2. `pre-commit install` run on every clone (document in README).
3. A harness-level hook on `Write` / `Edit` tool calls that blocks secret-shaped content.
4. CI running the same scanners (or more thorough variants) as a backstop.

Chapter 08's per-repo agent-security contract names the scanner stack explicitly so it is reviewable and inheritable across the team.

## Summary

- Scanners on CI alone are too late for agent-authored code: by then the diff has already shipped to a remote and your review backlog is bigger.
- The four gate points, left to right: pre-session scan, pre-commit hooks, agent-harness hooks, CI. Use all four; the first three are the primary defenses.
- Pre-commit is where most of the work goes. Minimum stack: gitleaks (secrets), Semgrep (SAST), OSV-Scanner or Snyk or Trivy (SCA), wired into `.pre-commit-config.yaml`.
- Harness hooks (Claude Code `PreToolUse`) block secret-shaped writes before a file is created — belt-and-suspenders with pre-commit.
- When a scanner false-positives, narrow the rule. Do not `SKIP=` the hook casually; it is how real secrets eventually leak.
- Scanner output is agent-readable error input: the agent self-corrects on most easy cases. The human reviewer (mod-003) handles the hard cases the scanners cannot catch.
