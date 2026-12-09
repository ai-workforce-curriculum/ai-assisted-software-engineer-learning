# Lab 02 — Critique a Permissions Posture: Find the Leaks in a `settings.json`

> **Module:** mod-007-secure-use-of-coding-agents · **Duration:** ~45 minutes · **Format:** guided critique drill with worked expectations

## Objective

Take a supplied harness permissions file — the kind a teammate would commit to a repo and ask you to sign off on — and critique it against chapter 04. For each of the three permission dimensions (TOOL, SHELL, REMOTE-STATE), decide whether the configuration is **sound**, **leaky**, or **broken**, name the specific line that caused the problem, and name the chapter-04 rule the line violates. Then produce a corrected `settings.json` plus a brief Constraints block showing how the per-task layer tightens the per-session layer.

This lab isolates the **permissions-review** move: the thing that happens between "the file exists" and "the file is defensible." Exercise 01 produced a blast-radius map; this lab assumes that map exists and asks the next question — "do my per-session permission defaults match the blast radius I just mapped?" The answer is usually "almost" with one or two leaks, and the leaks are always chapter-04's three named failure patterns.

The failure this lab closes is the one that costs the most time in the first months of using an agent harness: **accreted allow-rules** that nobody remembers approving. A settings file that looked reasonable on Monday reads like a security hole by Friday because every `Bash(... *)` added to stop a prompt is now a standing allowance. The critique skill catches these before a careless brief or a hostile dependency README turns a standing allowance into a disclosure event.

This lab is distinct from the module's exercises:

- [Exercise 01 — Blast Radius Map](../exercises/exercise-01-exercise-01-blast-radius-map.md) maps the five scopes for your own harness. This lab critiques a supplied `settings.json` *against* chapter 04's three dimensions — no real harness invoked.
- [Exercise 02 — Secret Hygiene Gate](../exercises/exercise-02-exercise-02-secret-hygiene-gate.md) wires a scanner into a scratch repo. This lab is about the harness's own permission layer, upstream of the scanner.
- [Exercise 03 — OWASP LLM Top 10 Pattern Spot](../exercises/exercise-03-exercise-03-owasp-llm-top10-pattern-spot.md) is adversarial-input recognition; this lab is on the legitimate-use permission posture.
- [Lab 01](lab-01-sort-repos-by-disclosure-risk.md) was about whether the routing was right for the content. This one assumes the routing is correct and asks whether the per-session permissions are.

## Prerequisites

- [Chapter 04 — Least Privilege, Per Task](../04-least-privilege-per-task.md) read in full, especially §"The three dimensions of permission scope" (TOOL / SHELL / REMOTE-STATE), §"Harness-specific pointers", §"Per-task scoping in the brief", and §"The upgrade path".
- [Chapter 06 — Scanners as Agent Gates](../06-scanners-as-agent-gates.md) read for the harness-hook pattern — you will reference `PreToolUse` in step 4.
- [Chapter 01 — The Coding Agent Blast Radius](../01-the-coding-agent-blast-radius.md) available; the five scopes are how you decide whether a given shell command is "remote-state" or not.
- A scratch directory for your critique.

## Starting artifacts

Create `lab-02-settings.md` in your scratch directory and paste the supplied posture below exactly as written. Do **not** fix it as you read. Create a second file `lab-02-critique.md` for your notes.

> **Note on syntax.** The example below uses a *shape-only* schema patterned on Claude Code's documented `permissions.allow` / `permissions.deny` lists. The exact field names and glob semantics of your harness may differ; the lab is on the posture the file encodes, not on whether the glob syntax is literal. If you run Cursor, Codex CLI, Aider, or Copilot, read the supplied file as pseudocode and apply the chapter-04 dimensions regardless. <!-- needs-research: confirm current Claude Code permissions schema and glob semantics against docs.claude.com before adapting any of this verbatim -->

```jsonc
// .claude/settings.json — committed to the repo on 2026-11-04,
// edited six times since by three developers. This is the current state.
{
  "permissions": {
    "allow": [
      "Read(*)",
      "Edit(*)",
      "Write(*)",
      "Grep(*)",
      "Glob(*)",
      "WebFetch(*)",
      "WebSearch(*)",

      "Bash(ls *)",
      "Bash(cat *)",
      "Bash(head *)",
      "Bash(tail *)",
      "Bash(rg *)",
      "Bash(grep *)",
      "Bash(git status)",
      "Bash(git diff *)",
      "Bash(git log *)",
      "Bash(git add *)",
      "Bash(git commit *)",
      "Bash(git checkout *)",
      "Bash(git push)",                         // 2026-10-14, "just for the docs branch cleanup" — @alice
      "Bash(gh pr view *)",
      "Bash(gh pr create *)",                   // 2026-10-22, "let agent file its own PRs" — @alice
      "Bash(gh pr merge *)",                    // 2026-10-29, "only on the docs sprint" — @bob
      "Bash(pytest *)",
      "Bash(pytest --snapshot-update)",         // 2026-10-30, "golden-file regen was prompting too often" — @bob
      "Bash(ruff *)",
      "Bash(mypy *)",
      "Bash(pnpm install *)",                   // 2026-11-01, "agent kept asking during setup" — @carol
      "Bash(pnpm add *)",                       // 2026-11-01, added alongside the install allowance — @carol
      "Bash(docker build *)",
      "Bash(docker run *)",
      "Bash(curl *)",                           // 2026-11-02, "needed for a one-off API test" — @carol
      "Bash(aws s3 ls *)",
      "Bash(aws s3 cp *)",                      // 2026-11-04, "pulling test fixtures from S3" — @carol
      "Bash(env)"
    ],
    "deny": [
      "Bash(rm -rf /)",
      "Bash(sudo *)",
      "Bash(git push --force *)",
      "Bash(git reset --hard *)"
    ]
  },
  "ignorePatterns": [
    ".env",
    ".env.local"
  ]
  // no hooks configured
}
```

Read the whole file once end to end before you begin. It will *feel* like a reasonable allowlist — the common safe commands are there, the obvious destructive commands are denied, the ignore list excludes `.env`. Chapter 04's whole point is that "reasonable" is not the same as "least-privilege per task," and the supplied file encodes several of the chapter's exact anti-patterns in the comments on the right-hand side.

## Steps

### Step 1 — Score each of the three dimensions (10 min)

Chapter 04 §"The three dimensions of permission scope" names them. For each, write a one-sentence score of **sound**, **leaky**, or **broken** against the supplied file, with a specific line (or lines) cited.

- **TOOL** — which of the harness's tools can the agent call at all. Chapter 04's reasonable default: read-only tools on, mutating tools on with a tight write scope, shell off or deny-by-default, external tools off unless the task needs them.
- **SHELL** — which commands under which posture. Chapter 04's rule: **deny-by-default (allowlist)** for anything with real-world side effects; allow-by-default only in a fully disposable sandbox. The deny list is *not* the security boundary — the allowlist is.
- **REMOTE-STATE** — anything whose side effects leave your local tree. Chapter 04's rule: **remote-state actions always confirm with a human**, regardless of allowlist state, and the chapter names the canonical set: `git push`, `gh pr create`, `gh pr merge`, `docker push`, `kubectl apply`, `terraform apply`, `aws` writes, `npm publish`, `cargo publish`, `pip upload`, anything that sends mail / pages someone / posts to Slack.

Keep this step mechanical. Do not propose fixes yet.

**Checkpoint:** Expect **TOOL** to score around *leaky* (external tools `WebFetch` and `WebSearch` are both on without any narrowing — chapter 05's prompt-injection channel includes `WebFetch`). Expect **SHELL** to score *leaky* (allow-by-default drift is visible in the bare `Bash(curl *)` and `Bash(pnpm add *)` entries). Expect **REMOTE-STATE** to score *broken* (`git push`, `gh pr create`, `gh pr merge`, and `aws s3 cp` are **on** the allow list). If REMOTE-STATE scored "sound," reread chapter 04 §"REMOTE-STATE scope" — the whole point of the chapter is that these are the non-negotiable confirm cases.

### Step 2 — Flag the accreted allowances by date (10 min)

Chapter 04 §"The upgrade path" names the anti-pattern: "the 'we'll clean it up later' allowlist — rules added mid-session to stop prompts, never removed. It is the harness-permissions equivalent of unmerged feature branches: they look harmless, and in the aggregate they are the thing that leaks state when something goes wrong."

Walk the comments on the right-hand side of the allow list. For each dated addition, write a one-line verdict in `lab-02-critique.md`:

- **drop** — the allowance should not have been added in the first place, or should have been removed when the triggering sprint ended.
- **tighten** — the allowance is legitimate but under-constrained (too broad a glob, no file-scope restriction).
- **keep** — the allowance is correctly scoped and current.

Explain each verdict in one sentence that names the chapter-04 rule it stands or falls on. The ten dated entries are:

- `Bash(git push)` — 2026-10-14, @alice, "docs branch cleanup"
- `Bash(gh pr create *)` — 2026-10-22, @alice
- `Bash(gh pr merge *)` — 2026-10-29, @bob, "only on the docs sprint"
- `Bash(pytest --snapshot-update)` — 2026-10-30, @bob
- `Bash(pnpm install *)` — 2026-11-01, @carol
- `Bash(pnpm add *)` — 2026-11-01, @carol
- `Bash(curl *)` — 2026-11-02, @carol
- `Bash(aws s3 cp *)` — 2026-11-04, @carol
- (the undated `Bash(docker build *)` and `Bash(docker run *)` entries also count — treat them as "no provenance recorded")

**Checkpoint:** At least four of the dated entries should score **drop** — the docs-sprint-era `git push` / `gh pr create` / `gh pr merge` / `pnpm add` combination is the chapter 04 §"The upgrade path" anti-pattern in canonical form, and none has been removed despite the triggering sprint being two to three weeks in the past. If every entry scores "keep," reread chapter 04 §"The upgrade path" — the whole section is on this failure mode. If every entry scores "drop," you are being too strict; `Bash(pytest --snapshot-update)` is a judgement call (chapter 04 §"The upgrade path" names it as a valid *per-task* addition that just does not belong in the *global* allowlist — it should move to a brief Constraint, not disappear).

### Step 3 — Flag anything that would trigger chapter 04's one non-negotiable rule (5 min)

Chapter 04 §"REMOTE-STATE scope" names remote-state actions as the one non-negotiable posture of the chapter: "these should *always* confirm with a human before firing, regardless of allowlist state."

In your critique, list every line in the supplied allow list that is a remote-state action by chapter 04's definition. Expected count: **four** — `Bash(git push)`, `Bash(gh pr create *)`, `Bash(gh pr merge *)`, `Bash(aws s3 cp *)`. (A pedantic reading would add `Bash(pnpm add *)` on the grounds that it can trigger a lockfile write that ships to a remote on the next push; chapter 04 does not list it, but the brief-level posture does. Note it as a judgement call if you flagged it.)

For each, name the specific sentence from chapter 04 §"REMOTE-STATE scope" the line violates.

**Checkpoint:** If you flagged fewer than four, reread the chapter's canonical remote-state list — it is a specific enumeration, not a vibe. If you flagged more than five, look at whether the extras are genuinely remote-state by chapter 04's definition (effects leave your local tree) or whether they are shell-dangerous but local (e.g., `Bash(docker run *)` is a tool scope and shell scope concern, not a remote-state concern unless the image or command specifies a push).

### Step 4 — Draft the corrected posture (15 min)

Produce two artefacts in `lab-02-critique.md`:

**(a) A corrected `settings.json`.** Apply chapter 04's three dimensions:

- **TOOL.** Keep read-only tools open. Narrow `WebFetch` to an explicit domain allowlist, *or* remove it from the allow list entirely until a task needs it (chapter 04 §"TOOL scope" names external tools as "off unless the task needs them"). Narrow `WebSearch` similarly or remove.
- **SHELL.** Keep the clearly-safe read-only shell commands (`ls`, `rg`, `cat`, `head`, `tail`, `git status`, `git diff`, `git log`). Narrow mutating commands where possible (`Bash(git add src/** tests/**)` instead of `Bash(git add *)`; `Bash(git commit *)` without a flag glob opens the door to `--no-verify`, so prefer a tight match or leave it to prompt).
- **REMOTE-STATE.** Remove all four remote-state entries from the allow list. They can go on the deny list, or simply be absent (the deny list is not the security boundary — their absence from the allow list is the gate).
- **Deny list hygiene.** Keep the obvious destructive patterns. Add `Bash(curl * | sh)`, `Bash(wget * | sh)`, `Bash(* --no-verify)` (or the equivalent for your harness's glob semantics) — chapter 04's example deny list names these as the shape-recognition patterns the deny list should reject.
- **Hooks.** Add a `.claude/hooks/pre-tool-use.sh` entry (chapter 06 §"3. Agent-harness hooks" is the pattern) that blocks remote-state commands with a human-confirmation prompt even if a future allow-list addition accidentally re-enables them. <!-- needs-research: confirm current Claude Code hook event names and env-var conventions -->
- **Ignore patterns.** Extend the two-line `ignorePatterns` to the chapter 02 minimal list (`.env*`, `!.env.example`, `*.pem`, `*.key`, `id_rsa*`, `.aws/`, `.ssh/`, `.kube/`, `terraform.tfstate*`, `*.tfvars`, `kubeconfig*`, `.npmrc`).

**(b) A per-task brief Constraints block.** Chapter 04 §"Per-task scoping in the brief" is the rule — the brief tightens the session defaults; the session defaults never relax the brief. Pick one of these tasks and write a Constraints block for it:

- A snapshot-test regeneration task that legitimately needs `pytest --snapshot-update` once.
- A documentation-cleanup task that legitimately needs `gh pr create` once.
- A dependency bump task that legitimately needs `pnpm add` and `pnpm install`.

The Constraints block should make the elevation **task-scoped**, not **session-scoped**, and should name the chapter-04 §"When you need to lift the gate" posture that applies (disposable sandbox, one-shot elevated session, or standing allowance documented).

Keep the corrected `settings.json` to roughly the same length as the original. More lines are *not* better — a bloated allow list is the same anti-pattern you are correcting.

**Checkpoint:** Compare your corrected `settings.json` against chapter 04 §"The three dimensions of permission scope" row by row. Each dimension should be configured explicitly, not inherited. Your brief Constraints block should be shorter than the Constraints section of a normal mod-002 brief — three to five lines is typical — and should name exactly one elevation.

### Step 5 — Compare against the worked critique (5 min)

Open the "Worked critique" section below only after step 4. Compare dimension by dimension.

For any disagreement, decide — before changing your critique — whether yours is a defensible call. The REMOTE-STATE dimension is the one every reviewer should catch; the TOOL dimension (external tools on by default) is the one that is easy to miss because `WebFetch` looks harmless until chapter 05's prompt-injection channel loads.

## Worked critique

Do not read this until you have finished step 4.

### Dimension 1 — TOOL

**Score:** **leaky.** `WebFetch(*)` and `WebSearch(*)` are on the allow list with no narrowing. Chapter 04 §"TOOL scope" names external tools as "off unless the task needs them"; chapter 05 §"LLM01 — Prompt Injection" names `WebFetch` as one of the direct delivery channels for indirect prompt injection ("An HTML page the agent fetches via WebFetch that contains hidden instructions in alt text, HTML comments, or invisible unicode"). The default should be off; when a task needs web access, add it per-task in the brief.

`Read`, `Edit`, `Write`, `Grep`, `Glob` are correctly on. No narrowing is required for the read-side tools in a repo without a separate content-class ignore boundary — the ignore file does that.

### Dimension 2 — SHELL

**Score:** **leaky.** The deny-by-default posture is roughly correct for the clearly-safe commands (`ls`, `rg`, `cat`, `head`, `tail`, `git status/diff/log`) — these are the chapter 04 §"SHELL scope" example commands. The leaks are the under-constrained entries:

- `Bash(curl *)` is the chapter 04 example deny-list pattern. It should not be on the allow list in any shape; a one-off API test is a per-task elevation, not a standing allowance.
- `Bash(pnpm add *)` adds packages; chapter 05 §"LLM03 — Supply Chain" is the exact failure mode this allowance enables (hallucinated or squatted package names installed without the human in the loop).
- `Bash(git commit *)` with a trailing `*` includes `--no-verify`, which bypasses the scanners you are configuring in chapter 06. Chapter 04 §"The upgrade path" names "`SKIP=` or `--no-verify` should not be available to agents" as the posture.
- `Bash(env)` on its own prints the environment, including token-shaped secrets fetched at runtime; it should be off (chapter 02's redaction-hook pattern is designed for exactly the "credentials-in-command-output" case).

### Dimension 3 — REMOTE-STATE

**Score:** **broken.** Four remote-state actions are on the allow list in direct violation of chapter 04 §"REMOTE-STATE scope" ("these should *always* confirm with a human before firing, regardless of allowlist state"):

- `Bash(git push)` — the canonical remote-state action.
- `Bash(gh pr create *)` — publishes a PR to the remote.
- `Bash(gh pr merge *)` — mutates production branch state.
- `Bash(aws s3 cp *)` — writes to a cloud bucket.

All four were added mid-sprint as "just this once" allowances and never removed, which is the exact anti-pattern chapter 04 §"The upgrade path" names ("Monday's allowance becomes Friday's standing rule").

### Accreted allowances — dated-entry audit

- `Bash(git push)` (2026-10-14 @alice) — **drop.** Docs sprint is over; even during the sprint, chapter 04 is explicit that remote-state actions confirm regardless of allowlist state. The allowance was never valid.
- `Bash(gh pr create *)` (2026-10-22 @alice) — **drop.** Same rule.
- `Bash(gh pr merge *)` (2026-10-29 @bob) — **drop.** Same rule. "Only on the docs sprint" is a per-task scope that belongs in a brief Constraint on *that* sprint's brief, not in the session defaults.
- `Bash(pytest --snapshot-update)` (2026-10-30 @bob) — **drop from global; move to brief.** Chapter 04 names this as a canonical per-task elevation ("A specific task requires one additional capability (e.g., `pytest --snapshot-update` to regenerate golden files). Add it in the brief, for this task only. Do not add it to the global allowlist.").
- `Bash(pnpm install *)` (2026-11-01 @carol) — **tighten.** Install from the lockfile is reasonable; `pnpm install` with arbitrary args is not. Tighten to the exact invocation (`Bash(pnpm install --frozen-lockfile)`) or drop and handle per-task.
- `Bash(pnpm add *)` (2026-11-01 @carol) — **drop.** Chapter 05 §"LLM03 — Supply Chain" is the failure mode. New dependencies should go through a brief Constraint, not a standing allowance.
- `Bash(curl *)` (2026-11-02 @carol) — **drop.** Chapter 04's example deny-list pattern. One-off API testing is a per-task elevation, in a disposable sandbox ideally.
- `Bash(aws s3 cp *)` (2026-11-04 @carol) — **drop.** Remote-state action. Test fixtures can be fetched by `aws s3 cp` *into* the local tree, but the glob also allows writes *out of* the local tree, which is a remote-state mutation. Replace with a tighter read-only glob if the fixture fetch is a repeated need: `Bash(aws s3 cp s3://org-test-fixtures/** ./tests/fixtures/)`.
- `Bash(docker build *)` and `Bash(docker run *)` (undated) — **tighten or drop.** No provenance means no review happened; without a sandboxed Docker environment, `docker run` is effectively arbitrary shell. Either tighten (specific image allow list) or move to a disposable sandbox for tasks that need it.

### Chapter 04 "non-negotiable" tally

Four lines violate chapter 04's non-negotiable REMOTE-STATE rule (`git push`, `gh pr create`, `gh pr merge`, `aws s3 cp`). A pedantic reading adds `pnpm add` on the grounds that it ships to a remote on the next push; the strict chapter-04 enumeration does not list it, but the brief-level posture does.

### A reasonable corrected `settings.json`

```jsonc
// .claude/settings.json — corrected 2026-12-09
{
  "permissions": {
    "allow": [
      "Read(*)",
      "Edit(*)",
      "Write(*)",
      "Grep(*)",
      "Glob(*)",
      // WebFetch / WebSearch intentionally off. Add per-task in brief.

      "Bash(ls *)",
      "Bash(cat *)",
      "Bash(head *)",
      "Bash(tail *)",
      "Bash(rg *)",
      "Bash(grep *)",
      "Bash(git status)",
      "Bash(git diff *)",
      "Bash(git log *)",
      "Bash(git add src/** tests/** docs/**)",
      "Bash(git commit -m *)",                   // no flag-glob — --no-verify not reachable
      "Bash(git checkout *)",
      "Bash(gh pr view *)",
      "Bash(pytest)",
      "Bash(pytest tests/*)",
      "Bash(ruff *)",
      "Bash(mypy *)",
      "Bash(pnpm install --frozen-lockfile)"
    ],
    "deny": [
      "Bash(rm -rf /*)",
      "Bash(rm -rf ~)",
      "Bash(sudo *)",
      "Bash(git push *)",
      "Bash(git push --force *)",
      "Bash(git reset --hard *)",
      "Bash(gh pr create *)",
      "Bash(gh pr merge *)",
      "Bash(aws * cp *)",
      "Bash(aws * rm *)",
      "Bash(aws * put*)",
      "Bash(kubectl apply *)",
      "Bash(terraform apply *)",
      "Bash(docker push *)",
      "Bash(npm publish *)",
      "Bash(pip upload *)",
      "Bash(curl *)",
      "Bash(wget *)",
      "Bash(curl * | sh)",
      "Bash(wget * | sh)",
      "Bash(* --no-verify*)",
      "Bash(env)"
    ]
  },
  "ignorePatterns": [
    ".env",
    ".env.*",
    "!.env.example",
    "*.pem",
    "*.key",
    "id_rsa*",
    ".aws/",
    ".ssh/",
    ".kube/",
    "terraform.tfstate",
    "terraform.tfstate.backup",
    "*.tfvars",
    "kubeconfig*",
    ".npmrc"
  ],
  "hooks": {
    "PreToolUse": ".claude/hooks/pre-tool-use.sh"
  }
}
```

The deny list is now substantially longer than the allow list — chapter 04 is explicit that "the deny list is *not* a security boundary — the allowlist is," so the length here is for *pattern-shape recognition* against careless additions, not for security. The security boundary is the short allow list plus the harness hook.

### A reasonable per-task brief Constraints block

For the snapshot-test regeneration task:

> **Constraints:**
> - Scope: `tests/` only. Do not edit `src/`.
> - One-shot elevation: `Bash(pytest --snapshot-update)` is allowed for this task only. Do not run `pytest` with other arguments.
> - Do not run any remote-state command. If you need to regenerate a snapshot that looks like it references a remote resource, stop and ask.
> - When the regeneration is done and committed, state clearly that the elevation can be dropped.

Four lines. The elevation is named, scoped, and dated-by-implication (this task). Chapter 04 §"When you need to lift the gate" posture: **one-shot elevated session** — the one that matches most mid-task elevations.

## Expected output

A `lab-02-critique.md` file with:

- A three-dimension score table (TOOL / SHELL / REMOTE-STATE) with sound / leaky / broken verdicts and cited lines.
- A per-entry audit of the dated allow-list additions, with drop / tighten / keep verdicts and one-sentence justifications.
- A list of chapter-04 "non-negotiable" violations with exact line citations.
- A corrected `settings.json` and a per-task brief Constraints block.

Keep the whole file under two pages. The critique's compactness is the point — you are proving that the three-dimension check can be applied quickly, not writing a security audit.

## Final checkpoint

Answer at the bottom of `lab-02-critique.md`:

1. If you were asked to approve the original `settings.json` with a **single-line revision request** — not a rewrite — what would the one line be? (Expect: "Remove all four remote-state entries from the allow list" or equivalent.)
2. In your own past agent sessions, which dated-entry category (**drop / tighten / keep**) have you most often accumulated, and what specific chapter-04 pattern ("just this once," "to stop the prompt," "for this sprint") drove the accretion?
3. Chapter 04 §"When you need to lift the gate" names three postures for genuinely-needed broad shell (disposable sandbox, one-shot elevated session, standing allowance documented). Which of the three did the brief Constraints block in step 4b use, and why not one of the other two?

If you can answer all three without reopening the chapter, the three-dimension reflex is wiring. If you had to reopen, reread chapter 04 §"REMOTE-STATE scope" and §"The upgrade path" and redo step 1 — those are the two sections every finding in this lab turns on.

## Why this works

Permission files accumulate under agents faster than they decay, and the accretion is always in the same shape — one commented "just this once" per sprint, left in place when the sprint ends. Chapter 04's three-dimension check is simple: TOOL, SHELL, REMOTE-STATE, with the non-negotiable confirm on the third. The skill is applying the check **to a file someone else wrote** without being charitable about the comments. Practising the critique on a supplied file — where the comments are deliberately persuasive and the gaps are deliberately chapter-04's exact anti-patterns — builds the reviewer eye you need when the file is yours and the pressure to accept your own "just this once" is strongest. By the time you review a real `settings.json` on a real repo, the three-dimension scan is wiring; you spend your energy on the per-task elevation and the hook, not on recognising the accretion.
