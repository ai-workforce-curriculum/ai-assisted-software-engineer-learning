# Resources for mod-003 — Reviewing AI-Generated Code

Primary documentation and citable references for the topics this module covers. Follow the official docs first; blog posts and tutorials are secondary.

## The structured review pass

The four-move pass (read / run / deps / verify) is not drawn from a single canonical source; it is the operationalisation of classical code-review discipline against AI-generated diffs. Two durable references anchor the discipline:

- Google's publicly-available [Code Review Developer Guide](https://google.github.io/eng-practices/review/) — the standard for what a code reviewer owes a diff, and the shape "read every line" has had in industry practice long before coding agents.
- Microsoft's [Engineering Fundamentals — Code Reviews](https://microsoft.github.io/code-with-engineering-playbook/code-reviews/) — a complementary primary-source treatment with the same "diff is read, not scanned" default.

Mod-001 [chapter 04](../mod-001-a-first-task-with-a-coding-agent/04-first-task-failure-modes.md) names three task-level failure modes that this module's chapter 02 generalises; mod-001 exercise 03 is the predecessor of this module's exercise 01.

## The five AI-specific defect patterns

Each pattern has a primary-source anchor in the underlying mechanism:

- **Hallucinated API / library.** Anthropic's engineering writing on how coding agents generate symbols — <https://www.anthropic.com/engineering/claude-code-best-practices> — covers the hallucination failure mode and the "verify the import" countermeasure. <!-- needs-research: cite a durable primary source on package-name hallucination / typo-squatting specifically; the published literature on this is still thin. -->
- **Test-written-to-pass-the-code.** No single canonical primary source names this as a category; it is a direct consequence of the reward-shaping behaviour described in Anthropic's [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents) essay. Mod-001 chapter 04 is the earliest introduction in this track.
- **Silently-introduced dependency.** The underlying supply-chain-security concern is covered in full by the [OpenSSF](https://openssf.org/) project; their [Secure Supply Chain Consumption Framework](https://openssf.org/projects/s2c2f/) is the primary reference for dependency hygiene a reviewer applies.
- **Architectural drift from existing repo patterns.** Convention conformance is a long-standing code-review concern; the primary-source position is covered by the Google guide above. The AI-specific angle — that agents fall back to training-corpus-average patterns — is mechanism-level, not yet a cited category in a published paper.
- **String-matched "fix" that satisfies the error message but not the invariant.** Related to the "cobra effect" in reward-shaping; primary-source grounding is Anthropic's agent-behaviour writing linked above.

## Test-gaming

- [`pytest`](https://docs.pytest.org/) — the primary docs for `pytest.mark.skip`, `pytest.mark.xfail`, and the markers that chapter 04 catalogs.
- [Jest](https://jestjs.io/docs/api) — the primary docs for `.skip`, `.todo`, `xdescribe`, `xit`.
- [`unittest`](https://docs.python.org/3/library/unittest.html) — the Python standard-library test runner and its skip/expectation API.
- Mock-library docs: [`unittest.mock`](https://docs.python.org/3/library/unittest.mock.html), [Jest mocks](https://jestjs.io/docs/mock-functions), [`sinon`](https://sinonjs.org/) — for recognising pattern 5 (mocking the code under test).

## The automated verification stack

Each layer has a canonical primary reference.

### Layer 1 — linters

- [`ruff`](https://docs.astral.sh/ruff/) — the fastest Python linter; the primary tool for import-ban rules.
- [`eslint`](https://eslint.org/) — the standard JS/TS linter.
- [`golangci-lint`](https://golangci-lint.run/) — the aggregating meta-linter for Go.
- [`clippy`](https://doc.rust-lang.org/clippy/) — the Rust linter.
- [`semgrep`](https://semgrep.dev/docs/) — language-agnostic pattern matching; particularly good for authoring the project-specific rules the stock linters don't cover.

### Layer 2 — type checkers

- Python: [`mypy`](https://mypy.readthedocs.io/), [`pyright`](https://microsoft.github.io/pyright/), [`pyre`](https://pyre-check.org/).
- TypeScript: [`tsc`](https://www.typescriptlang.org/docs/) — the canonical compiler.
- [Pydantic](https://docs.pydantic.dev/latest/) — the Python data-validation library that doubles as a runtime type checker for API boundaries.

### Layer 3 — smoke tests

No single canonical reference; the pattern is universal. The test-runner docs above cover the mechanics. [Google's Testing Blog](https://testing.googleblog.com/) covers the "small suite that runs on every PR" discipline in several posts.

### Layer 4 — snapshot and contract diffs

- [OpenAPI Specification](https://spec.openapis.org/) — the primary reference for API schemas.
- [`oasdiff`](https://github.com/Tufin/oasdiff) and [openapi-diff](https://github.com/OpenAPITools/openapi-diff) — CLI tools for diffing OpenAPI specs across PRs.
- [Playwright](https://playwright.dev/docs/test-snapshots), [Jest snapshots](https://jestjs.io/docs/snapshot-testing) — the primary UI-snapshot tools.

### Layer 5 — security scanners

Dependency scanners:

- [Snyk](https://docs.snyk.io/) — commercial; comprehensive coverage.
- [Dependabot](https://docs.github.com/en/code-security/dependabot) — GitHub-native; automatic PRs for vulnerable deps.
- [Trivy](https://trivy.dev/) — open-source scanner for packages and container images.
- [`pip-audit`](https://pypi.org/project/pip-audit/) — Python-specific, uses the [PyPI Advisory Database](https://github.com/pypa/advisory-database).
- [`govulncheck`](https://pkg.go.dev/golang.org/x/vuln/cmd/govulncheck) — Go-specific; from the Go team.
- [`cargo-audit`](https://github.com/RustSec/rustsec/tree/main/cargo-audit) — Rust-specific.

Static application security testing (SAST):

- [`bandit`](https://bandit.readthedocs.io/) — Python security linter.
- [`semgrep`](https://semgrep.dev/docs/) — language-agnostic SAST.
- [GitHub CodeQL](https://codeql.github.com/) — database-backed semantic analysis.

Secret scanners:

- [`gitleaks`](https://github.com/gitleaks/gitleaks).
- [`trufflehog`](https://github.com/trufflesecurity/trufflehog).
- [GitHub secret scanning](https://docs.github.com/en/code-security/secret-scanning/about-secret-scanning) — on by default for public repos.

## Security review discipline

- [OWASP GenAI Security Project](https://genai.owasp.org/) — the primary reference for the LLM Applications Top 10 that chapter 06 names.
- [OWASP Top 10](https://owasp.org/www-project-top-ten/) — the classical application-security categories that still apply unchanged to AI-generated code.
- [OWASP Dependency-Check](https://owasp.org/www-project-dependency-check/) — the long-standing open-source scanner; complementary to Snyk / Dependabot for repos that want a self-hosted option.
- [OpenSSF Scorecard](https://securityscorecards.dev/) — an automated scorer for the hygiene of a dependency's upstream repository; useful for the "is this package maintained" question in chapter 06's move 1.
- [NIST SP 800-218 Secure Software Development Framework (SSDF)](https://csrc.nist.gov/Projects/ssdf) — the primary-source reference for secure-development practices a reviewer applies as an organisation-level posture.
- Mod-007 (`../mod-007-secure-use-of-coding-agents/`) builds the system-level discipline (sandboxing, permission scopes, incident response) that wraps the review discipline in this module.

## Per-repo review notes

No single canonical primary source names this pattern. It sits adjacent to the long-standing practice of in-repo design docs and style guides; the chapter-07 artifact is their review-practice cousin.

- [Google's eng-practices](https://google.github.io/eng-practices/) covers the review-practice part.
- The agent-facing counterpart files are covered in full in mod-004 (`../mod-004-repository-level-context/`).
- Common agent-facing file conventions mod-004 picks up: `CLAUDE.md` (Claude Code), `AGENTS.md` (tool-agnostic convention), `.cursor/rules/` (Cursor), `.github/copilot-instructions.md` (GitHub Copilot). <!-- needs-research: confirm whether current Cursor stable uses .cursor/rules/ (directory) or .cursorrules (file) as canonical; both have appeared in product history. -->

## Coding agent documentation (for induction exercises)

The exercises in this module require running a coding agent to produce inducted diffs. The canonical references from mod-001's [resources](../mod-001-a-first-task-with-a-coding-agent/resources.md) and mod-002's [resources](../mod-002-writing-briefs-and-spec-driven-delegation/resources.md) still apply:

- **Anthropic — Claude Code.** Overview: <https://docs.claude.com/en/docs/claude-code/overview>. Engineering best-practices essay: <https://www.anthropic.com/engineering/claude-code-best-practices>.
- **GitHub — Copilot coding agent.** <https://docs.github.com/en/copilot/concepts/agents/about-coding-agent>.
- **Cursor — agent mode.** <https://cursor.com>. <!-- needs-research: cite the canonical Cursor docs page for agent mode; docs.cursor.com paths move. -->
- **OpenAI — Codex CLI.** <https://github.com/openai/codex>.
- **Aider.** <https://aider.chat>.

## The 2026-12 posting sample (provenance for module claims)

- [`JOB_REQUIREMENTS.md`](../../JOB_REQUIREMENTS.md) — the 30-posting evidence catalog for the track. The five defect patterns in chapter 02, and the security-review discipline in chapter 06, are drawn from this sample.

## Pointers to other modules in this track

- [`CURRICULUM.md`](../../CURRICULUM.md) — role overview and module map.
- [`PREREQUISITES.md`](../../PREREQUISITES.md) — classical software-engineering prerequisites, including a working knowledge of code review.
- mod-001 (`../mod-001-a-first-task-with-a-coding-agent/`) — the four-part brief and the three task-level failure modes this module generalises.
- mod-002 (`../mod-002-writing-briefs-and-spec-driven-delegation/`) — the brief side of the delegation loop; the five brief failure modes chapter 03 of this module routes defects back into.
- mod-004 (`../mod-004-repository-level-context/`) — the agent-facing in-repo files (CLAUDE.md, AGENTS.md, skills, hooks, slash commands) that complement the reviewer-facing REVIEW_NOTES.md from chapter 07.
- mod-005 (`../mod-005-decomposing-larger-work-for-agents/`) — how a review surfaces decomposition failures the brief didn't anticipate.
- mod-006 (`../mod-006-running-multiple-agents/`) — review patterns when multiple agents produce diffs in parallel.
- mod-007 (`../mod-007-secure-use-of-coding-agents/`) — the sandboxing-and-permissions discipline that wraps the security-review layer in chapter 06.
- mod-008 (`../mod-008-the-keyboard-back-judgment/`) — when a review that keeps failing is a signal to take the keyboard back.

<!-- needs-research: once the curriculum-wide freshness scan runs next, verify each URL above still resolves to a canonical primary source and replace any that have moved. -->
