# Resources for mod-002 — Writing Briefs: Spec-Driven Delegation

Citable primary sources for the topics this module covers. Follow the official docs first; blog posts and tutorials are secondary.

## The four-part brief, baseline

This module assumes the four-part brief from mod-001 [chapter 03](../mod-001-a-first-task-with-a-coding-agent/03-the-four-part-brief.md) as the floor. Chapter 01 here extends that minimum shape into the six-part skeleton the rest of the module practices against; if the four-part version is not already a habit, start there and come back.

## Spec-driven delegation

- [GitHub Spec Kit](https://github.com/github/spec-kit) — a packaged spec-driven workflow for agent use, the same reference noted in mod-001.
- Anthropic's [*Building effective agents*](https://www.anthropic.com/engineering/building-effective-agents) — primary source for the "agent" shape and the workflow / agent composition distinction this module's spec-vs-brief framing rests on.
<!-- needs-research: cite one or two durable primary-source essays on spec-driven development with coding agents (e.g., an Anthropic engineering essay, a GitHub Spec Kit launch post); verify URLs resolve. -->

## Coding agent documentation

Each of the products below implements the coding-agent shape mod-001 described; this module relies on them for brief authoring and running.

- **Anthropic — Claude Code.** Overview: <https://docs.claude.com/en/docs/claude-code/overview>. Engineering best-practices essay: <https://www.anthropic.com/engineering/claude-code-best-practices>.
- **GitHub — Copilot coding agent.** Concept page: <https://docs.github.com/en/copilot/concepts/agents/about-coding-agent>.
- **Cursor — agent mode.** Product homepage: <https://cursor.com>. <!-- needs-research: cite the canonical Cursor docs page for agent mode; docs.cursor.com paths move. -->
- **OpenAI — Codex CLI.** Repository: <https://github.com/openai/codex>.
- **Aider.** Project homepage: <https://aider.chat>.

## Repository-level context

Mod-004 (`../mod-004-repository-level-context/`) is the full treatment; the context-pack discipline in this module writes the file that mod-004 later integrates with the harness (skills, hooks, slash commands). Common pack filenames by tool:

- `CLAUDE.md` for Claude Code.
- `.cursor/rules/` for Cursor. <!-- needs-research: confirm whether current Cursor stable uses .cursor/rules/ (directory) or .cursorrules (file) as canonical; both have appeared in product history. -->
- `.github/copilot-instructions.md` for GitHub Copilot.
- `AGENTS.md` as a tool-agnostic convention several agents respect.

<!-- needs-research: cite the Claude Code docs section that specifies CLAUDE.md semantics once a stable URL is confirmed. -->

## Acceptance criteria and spec writing

The "done" section of a brief and the acceptance-criteria slot of a spec are the same classical artifact under two names. The agile and requirements-engineering literature on writing testable acceptance criteria — Given/When/Then style, one-criterion-per-behavior, criteria written before the work rather than after — applies here unchanged. Treat it as prerequisite reading rather than new material, and reach for it when a brief's "done when" slot is hard to write: that difficulty usually means the spec itself is under-specified.

<!-- needs-research: cite one widely-accessible, durable reference on writing acceptance criteria (e.g., Atlassian's agile acceptance-criteria guide, or a Mike Cohn piece) — verify URL resolves. -->

## The 2026-12 posting sample (provenance for module claims)

- [`JOB_REQUIREMENTS.md`](../../JOB_REQUIREMENTS.md) — the 30-posting evidence catalog for the track. Caterpillar (post-015), Nordavo (post-018), and Tech Holding (post-021) are the three postings in the sample that name spec-driven development explicitly; chapter 05 names them as the pattern source.

## OWASP GenAI Security Project

Mod-007 (secure use) builds on OWASP's LLM Applications Top 10 as the primary reference for the AI-specific defect categories a brief's "non-goals" and review-pass should consider. Project home: <https://genai.owasp.org/>.

## Pointers to other modules in this track

- [`CURRICULUM.md`](../../CURRICULUM.md) — role overview and module map.
- [`PREREQUISITES.md`](../../PREREQUISITES.md) — classical software-engineering prerequisites.
- mod-001 (`../mod-001-a-first-task-with-a-coding-agent/`) — the four-part brief foundation this module extends.
- mod-003 (`../mod-003-reviewing-ai-generated-code/`) — the review side of the loop.
- mod-004 (`../mod-004-repository-level-context/`) — in-repo context, skills, hooks, slash commands.
- mod-005 (`../mod-005-decomposing-larger-work-for-agents/`) — when a spec implies more than one brief should hold.
- mod-008 (`../mod-008-the-keyboard-back-judgment/`) — when the brief/spec cost exceeds doing-it-yourself cost.

<!-- needs-research: once the curriculum-wide freshness scan runs next, verify each URL above still resolves to a canonical primary source and replace any that have moved. -->
