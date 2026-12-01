# Resources for mod-001 — A First Task with a Coding Agent

Citable primary sources for the topics this module covers. Follow the official docs first; blog posts and tutorials are secondary.

## Mainstream coding agents (pick one you already have)

Each of the products below implements the coding-agent shape described in [chapter 01](01-what-a-coding-agent-is.md). They diverge in surface (CLI vs. IDE vs. GitHub-native) and in how they handle sandboxing, but the brief/run/review/correct loop is portable across them.

- **Anthropic — Claude Code.** Overview: <https://docs.claude.com/en/docs/claude-code/overview>. Engineering best-practices essay: <https://www.anthropic.com/engineering/claude-code-best-practices>. CLI-first; reads and edits the local working tree.
- **GitHub — Copilot coding agent.** Concept page: <https://docs.github.com/en/copilot/concepts/agents/about-coding-agent>. Runs against a repository on GitHub and delivers changes as a pull request.
- **Cursor — agent mode.** Product homepage: <https://cursor.com>. <!-- needs-research: cite the specific Cursor docs section that defines agent mode and its task loop; URL paths under docs.cursor.com change frequently -->
- **OpenAI — Codex CLI.** Open-source repository: <https://github.com/openai/codex>. <!-- needs-research: cite OpenAI's canonical product page for Codex CLI once the location stabilises -->
- **Aider.** Project homepage and docs: <https://aider.chat>. Pair-programming CLI that commits changes in place.

If your team mandates a specific tool, use that one. If you have a choice, pick whichever has the lowest setup cost for your first task — switching tools later is cheap compared to the briefing habits you are building here.

## The briefing / spec-driven delegation idea

This module teaches the four-part brief as a minimum shape. The broader discipline — specs as the primary artifact, brief as the derived one — is a theme the industry has been converging on under various names. A workable entry point is the [GitHub spec-kit project](https://github.com/github/spec-kit), which packages a spec-driven workflow for agent use. <!-- needs-research: add one or two primary-source essays or papers on spec-driven development with agents; prefer sources that survive the next year -->

Mod-002 (`../mod-002-writing-briefs-and-spec-driven-delegation/`) is the deep dive on this; mod-001 stays at minimum-viable-brief depth deliberately.

## Reviewing AI-generated code (for context in Exercise 03)

The structured review pass is covered in full in mod-003. For Exercise 03, the three failure modes in [chapter 04](04-first-task-failure-modes.md) and the checklist in the exercise itself are sufficient. If you want earlier background on why AI-generated review is its own discipline, the [OWASP GenAI Security Project](https://genai.owasp.org/) — which maintains the LLM Applications Top 10 — is the primary reference the industry currently converges on, and mod-007 (secure use) builds directly on its categories.

## Terminology and framing

- **Autocomplete vs. chat completion vs. coding agent vs. autonomous engineer.** Chapter 01 uses the four-shape distinction informally. No single canonical source defines all four together; the distinction is operational, not taxonomic. If you want a primary source for just the "agent" end of the spectrum, Anthropic's [*Building effective agents*](https://www.anthropic.com/engineering/building-effective-agents) essay defines the agent shape and the difference from "workflow" composition patterns.

## Pointers to other modules in this track

- [`CURRICULUM.md`](../../CURRICULUM.md) — role overview and module map.
- [`PREREQUISITES.md`](../../PREREQUISITES.md) — classical software-engineering prerequisites this track treats as given.
- Mod-002 (`../mod-002-writing-briefs-and-spec-driven-delegation/`) — deliberate practice of the brief half of the cycle.
- Mod-003 (`../mod-003-reviewing-ai-generated-code/`) — the full review discipline, including the AI-specific defect patterns Exercise 03 only gestures at.
- Mod-004 (`../mod-004-repository-level-context/`) — turning per-task context into repo-level context (`CLAUDE.md`, skills, hooks, slash commands) so the brief gets shorter.
- Mod-008 (`../mod-008-the-keyboard-back-judgment/`) — the full rubric for when to take the keyboard back, which [chapter 04](04-first-task-failure-modes.md) only previews.

<!-- needs-research: once the curriculum-wide freshness scan runs next, verify each URL above still resolves to a canonical primary source and replace any that have moved. -->
