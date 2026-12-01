# 05 — The Automated Verification Stack

The structured review pass from chapter 01 is four manual moves per diff. On any serious task flow — five agent-run diffs a day, ten reviewers — the manual load collapses to skimming within a week. The stack this chapter describes is the layer that does the mechanical checks *for* you so the human review budget goes to the patterns that actually need judgment.

The goal is not full automation. Full automation is the failure mode. The goal is **a layered stack that catches the catchable so the manual review catches what machines can't** — and that *fails loudly* when it misses, so the signal "I was waved through by the stack" never means "I am correct."

## Why this matters

Two failure modes bracket this layer. On one side, manual review alone — every reviewer runs the four moves on every diff, which scales linearly with agent throughput and burns out the team. On the other, over-automation — a green CI badge replaces the review pass, the reviewer approves without reading, and the stack's gaps become production bugs.

The stack is a *shield*, not a ceiling. It catches the mechanically-detectable defects (hallucinated imports fail `pyre` / `mypy`; silent deps show up in Dependabot; linter rules enforce conventions). The human pass stays — shortened, focused on behaviour and judgment — because the other three defect patterns (test-gaming's semantic variants, architectural drift, string-matched fixes) are not mechanically detectable with today's tools.

The design choice is *layered detection with loud failure*, not single-point-of-failure gating.

## The five layers

Each layer catches a specific class of defect. Each is cheap to run on every PR; expensive is the one that fails *silently*.

### Layer 1 — Linters

Static-analysis rules that fire on syntax, style, and convention violations. The cheapest layer; the one that catches the most pattern-4 (architectural drift) defects.

**What it catches.**

- Pattern 1 (hallucinated API): forbidden imports that resolve to a hallucinated package.
- Pattern 4 (architectural drift): missing docstrings, wrong import order, wrong exception type, missing decorator, direct DB access when the repo has a repository layer.

**Concrete tools.** `ruff` or `pylint` for Python, `eslint` for JS/TS, `clippy` for Rust, `golangci-lint` for Go, `rubocop` for Ruby. Supplement with repo-specific rules — forbidden imports, enforced decorators, naming conventions — not just the stock rule set.

**How to use it in the AI-agent flow.**

- Run the linter in pre-commit so the agent sees failures before you review. Many agent harnesses run lint on their own after a change; the pre-commit shortens the correction loop.
- Fail the CI build on new lint violations introduced by the PR, not on pre-existing violations (`ruff --diff` or `eslint --fix-dry-run` against the base branch). Legacy debt should not block new work.
- Add an *import-ban* rule for every dependency the repo has deprecated (`requests` when the repo uses `httpx`; `urllib3` when `httpx` is the standard). Ban rules are the single most effective lint-layer AI countermeasure.

**Anti-pattern.** Running lint but auto-fixing everything the agent produced. Auto-fix is fine for formatting; auto-fix on import-ban rules *hides* the violation by letting the agent regenerate silently. Prefer fail-build to auto-fix on anything that encodes a convention decision.

### Layer 2 — Type checkers

Static type analysis. The second-cheapest layer; catches most pattern-1 (hallucinated API) defects at compile time, and many pattern-5 (string-matched fix) defects when the type system can see that the fix narrows a return to a subset the caller doesn't accept.

**What it catches.**

- Pattern 1: method calls that don't exist (`AttributeError` at check time), wrong signatures, wrong return types.
- Pattern 5: an early-return of `None` that changes the function's return type from `User` to `User | None`. The caller sites light up red if they weren't updated.

**Concrete tools.** `mypy` or `pyright` or `pyre` for Python; TypeScript's `tsc`; `cargo check` for Rust; Go's compiler. For dynamically-typed languages without types, run the type checker in strict mode on the changed files only — partial coverage is worth more than none.

**How to use it in the AI-agent flow.**

- Fail the build on new type errors. Allow a grace period for legacy errors — a `// ts-expect-error` or `# type: ignore[...]` with a specific code that the lint layer can then audit.
- Watch for `# type: ignore` / `@ts-ignore` / `#[allow(…)]` additions in the diff. These are the type-system equivalent of skipping a test. Grep them in every review.
- Pin the version of the type checker in the repo. Different versions of `mypy` disagree on edge cases; agents trained on different versions produce drift.

**Anti-pattern.** Treating the type checker as advisory. If it's advisory, the agent will silence it; the signal degrades to noise.

### Layer 3 — Smoke tests

A small, fast subset of tests that exercises the critical paths of the system end-to-end, meant to run on every PR in under two minutes. Not comprehensive — that's the full test suite's job. Smoke tests are the bar below which the diff is obviously broken.

**What it catches.**

- Pattern 1: any import that fails at module load.
- Pattern 5: an invariant-breaking fix that routes requests to an unexpected branch — if the smoke test hits that branch.
- Pattern 2 (test-gaming) partially: smoke tests the agent did not write, and did not have the context to game.

**Concrete tools.** Whatever the project uses — `pytest`, `jest`, `go test`, `mix test`, etc. — with a smoke marker: `pytest -m smoke`, `jest --testPathPattern=smoke`, a `smoke` tag in Go build tags. One command, fast, run on every PR.

**How to use it in the AI-agent flow.**

- The smoke suite is the agent's own self-check. Instruct it to run `make smoke` after every change and include the output in the summary. Verify in your review that the output is present and actually passes.
- Keep the smoke suite small. Every added test is a tax on every PR; delete smoke tests that haven't caught anything in a quarter.
- Smoke tests should be the ones *you* wrote, not the agent — the whole point is that the agent cannot game tests it did not write.

**Anti-pattern.** Growing the smoke suite into the full suite. Every added test slows every review; the discipline is to keep it to the five or ten most important behaviours and run the full suite on merge-queue or nightly.

### Layer 4 — Snapshot and contract diffs

Compare machine-readable surfaces before and after the diff: OpenAPI specs, generated SDK outputs, UI snapshots, serialised fixtures. Any unintended change surfaces as a diff in a generated file.

**What it catches.**

- Pattern 4 (architectural drift): the agent changed a response shape, a decorator, a public method name — any change that leaks through to a published surface.
- Pattern 5: an invariant-breaking fix that changes the API's observable behaviour (a field now returns `None` where it previously returned a string).

**Concrete tools.**

- OpenAPI: generate the spec from the server code on every PR; diff against `main`. Tools: `openapi-diff`, `oasdiff`.
- SDK outputs: regenerate the client SDK against the new API; diff.
- UI snapshots: `playwright --update-snapshots`, Storybook Chromatic, Percy. Use with caution — flaky snapshots train reviewers to approve diffs without reading.
- Database schema: `pg_dump --schema-only | diff`; `atlas-go` or `sqldef` for declarative schema diffs.

**How to use it in the AI-agent flow.**

- Any snapshot diff that is not justified by the brief is a flag. The agent should name the snapshot change in the summary; a silent snapshot change is a pattern-3 (silent introduction) variant for API surfaces.
- Snapshot updates that the agent proposes should require a human update of the snapshot, not an auto-accept. Auto-accept is how UI test suites rot into rubber stamps.

**Anti-pattern.** Snapshot-by-default. If every test produces a snapshot, the reviewer tunes out; the snapshot that matters gets rubber-stamped. Snapshot the published contracts (API, SDK, UI primitives) and nothing else.

### Layer 5 — Security scanners

Automated scans for known-bad patterns in dependencies, data flow, and committed secrets. Chapter 06 is the full treatment; this is the stack-level framing.

**What it catches.**

- Pattern 3 (silently-introduced dependency): new deps with CVEs, deps with abandoned maintenance, license mismatches.
- Pattern 1 and 5 when the hallucinated/wrong behaviour creates a security defect (an auth bypass, a logging leak, a serialization issue).
- Classes of defect the other four layers cannot detect — e.g., a secret committed to the repo.

**Concrete tools.**

- Dependencies: Snyk, Dependabot, Trivy, `pip-audit`, `npm audit`, `cargo audit`, `govulncheck`.
- Static application security: `bandit` (Python), `semgrep`, `brakeman` (Ruby), CodeQL.
- Secrets: `gitleaks`, `trufflehog`, GitHub's secret-scanning.
- LLM-specific: lightweight pattern matches for OWASP LLM Top 10 cases that affect your repo's data flow — unsanitised prompt injection sinks, outputs rendered without escaping, over-broad agent tool scopes.

**How to use it in the AI-agent flow.**

- Dependency scanners on every manifest change. Fail the PR on new high-severity vulnerabilities; informational-only on medium and below.
- Secret scanner as a pre-commit hook *and* a CI check. Pre-commit alone can be bypassed with `--no-verify`; CI alone leaks secrets onto the branch before they are caught.
- Chapter 06 names the OWASP LLM Top 10 patterns a human reviewer applies on top of scanners.

**Anti-pattern.** Scanner fatigue. If the scanner surfaces a dozen advisories per PR and most are irrelevant, reviewers approve without reading. Tune the severity thresholds, allowlist known-irrelevant findings with justification, and keep the signal useful.

## How the layers compose

A diff moves through the layers in order. Each layer either blocks or passes with a signal; the human review runs after all layers have reported.

```
agent diff
   │
   ▼
┌───────────┐     ┌───────────┐     ┌───────────┐     ┌───────────┐     ┌───────────┐
│ 1. lint   │ ──▶ │ 2. types  │ ──▶ │ 3. smoke  │ ──▶ │ 4. snap   │ ──▶ │ 5. scans  │
└───────────┘     └───────────┘     └───────────┘     └───────────┘     └───────────┘
   │                                                                          │
   └───────────────────  all layers report, pass/fail  ──────────────────────┘
                                         │
                                         ▼
                                 ┌───────────────┐
                                 │ human review  │  ← chapter 01's four moves,
                                 │  (focused)    │     chapter 02's defect patterns,
                                 └───────────────┘     chapter 04's test-gaming pass
```

A lint failure does not block the type check — all layers report on every PR. The human review happens *regardless of layer outcomes*; a green stack does not mean the diff is correct. What the stack earns is a shorter, more focused human pass: the reviewer knows the mechanical defects are caught, so the attention budget goes to behaviour, judgment, and the patterns the stack cannot see.

## What the stack cannot catch

Name the gaps explicitly. If a reviewer believes the stack catches everything, the reviewer becomes the rubber stamp.

- **Semantic test-gaming.** A trivially-passing assertion is syntactically valid. A test that mocks the code under test is a legitimate pattern in some contexts. The stack can flag suspicious shapes; judging whether an assertion pins the behaviour requires the brief.
- **Architectural intent.** Linters enforce conventions that are written down. A convention that only exists in the team's shared taste cannot be linted; a reviewer's "this doesn't look like our codebase" is still load-bearing.
- **The specific behaviour the brief asked for.** Chapter 01 move 4 is the only layer — manual or automated — that grades the diff against the brief's acceptance criteria. There is no linter for "this does what the ticket said."
- **Novel defects.** The first time a pattern appears, no scanner catches it. The reviewer who names the new pattern and turns it into a scanner rule is the one who protects the next quarter of PRs.

The gaps are not a failure of the stack. They are the shape of the problem. The stack is *necessary* to keep review cost sub-linear; it is not *sufficient* to replace the review itself.

## Designing the stack for an existing repo

A repo without an automated verification stack is the common case. The migration path is incremental.

1. **Start with layer 1 (lint) — one import-ban rule.** The single most impactful first rule is a ban on a dependency the repo has already standardised away from. Cost: one line of config. Benefit: every PR that reintroduces the ban dep fails loudly.
2. **Add layer 2 (types) in diff-only mode.** Run the type checker against the files the PR changed, fail on new errors. Do not try to boil the ocean of legacy errors; you will stall.
3. **Add layer 3 (smoke) with your three most important tests.** Not "a representative sample" — the three whose failure would be a visible outage. If you can't name three, you are not ready for a smoke suite; name the three, then add them.
4. **Add layer 4 (snapshots) only for published contracts.** API and SDK first. Do not add UI snapshots until you have discipline about updating them.
5. **Add layer 5 (scanners) in the order Dependabot → secret scanning → SAST.** Dependabot and secret scanning have the highest signal-to-noise; SAST (semgrep, bandit) takes tuning.

Each layer is a separate PR. The stack is a quarter of work, not a weekend. Treat it as infrastructure — it pays back on every future PR.

## When to tighten the stack vs. loosen the review

The stack-vs-review balance is a rolling decision. Two heuristics:

- **A defect pattern caught manually three times in a month → automate it.** The third time is the signal. Chapter 03's graduation rule.
- **A stack layer with a false-positive rate over 5% → tune or drop it.** Noisy checks train reviewers to approve without reading. The false-positive rate is a measurable quantity; track it.

## Summary

- The automated verification stack is **five layers in order: linters, type checkers, smoke tests, snapshot / contract diffs, security scanners**. Each catches a specific class of defect; together they catch the mechanically-detectable so the human review focuses on behaviour and judgment.
- The stack is a shield, not a ceiling. Chapter 01's four manual moves run on every diff *regardless* of the stack's outcome; a green stack shortens the review but does not replace it.
- Each layer has a specific anti-pattern: auto-fix hiding violations, advisory-only type checks, bloated smoke suites, snapshot-by-default, scanner fatigue. Watch for them.
- The stack has visible gaps — semantic test-gaming, architectural intent, brief-level behaviour, novel defects. Naming the gaps is what keeps reviewers from becoming rubber stamps.
- Migrate an existing repo one layer at a time, starting with a single import-ban rule. Each layer is a separate PR; the stack is a quarter of work, not a weekend.
- Chapter 06 goes deeper on the security scanner layer and the OWASP LLM Top 10 patterns a human reviewer still applies on top of the scanners.
