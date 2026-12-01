# Resources for mod-004 — Repository-Level Context

Citable primary sources for the topics this module covers. Repo-level context is tool-specific in its file layout but portable in its ideas, so follow each vendor's official docs for exact paths and conventions. Blog posts and tutorials are secondary.

## Per-tool repo-instructions files

Session-persistent repo instructions are the first layer of repo-level context. Each mainstream tool reads a different file from a different path, but the role is the same: tell the agent what the brief would otherwise have to repeat.

- **Claude Code — `CLAUDE.md` memory.** Docs root: <https://docs.claude.com>. <!-- needs-research: cite the specific Claude Code memory / CLAUDE.md documentation page; the path under docs.claude.com for memory files is not stable enough to guess -->
- **Cursor — `.cursor/rules`.** Product docs: <https://cursor.com>. <!-- needs-research: cite the exact Cursor docs page describing `.cursor/rules` and the rule-file format -->
- **GitHub Copilot — `.github/copilot-instructions.md`.** Docs root: <https://docs.github.com>. <!-- needs-research: cite the exact GitHub Copilot docs page describing `.github/copilot-instructions.md` and any related per-path instructions files -->
- **AGENTS.md convention.** An emerging cross-tool pattern for a single vendor-neutral instructions file at the repo root. <!-- needs-research: cite the canonical AGENTS.md spec or coordinating site once one stabilises; avoid citing individual vendor adoption pages as the spec -->

Pick the file your mandated tool actually reads. If your team uses several tools, start with one and cross-reference from the others rather than maintaining parallel copies.

## Skills and custom agents

Skills — also called custom agents, modes, or subagents depending on the vendor — are reusable, named capabilities invoked explicitly rather than baked into every prompt. They are the second layer of repo context: the brief references a skill by name instead of restating the procedure.

- **Claude Code — skills.** Docs root: <https://docs.claude.com>. <!-- needs-research: cite the exact Claude Code skills documentation page and the on-disk layout for project-level skills -->
- **GitHub Copilot — custom agents.** Docs root: <https://docs.github.com>. <!-- needs-research: cite the exact GitHub Copilot custom agents documentation page -->
- **Cursor — custom agents.** Docs root: <https://cursor.com>. <!-- needs-research: cite the exact Cursor custom agents documentation page -->

Treat each skill as a small spec with its own review surface: inputs, outputs, failure modes. Mod-002's spec discipline applies here.

## Hooks

Hooks move policy out of the brief and into the toolchain. The vendor hook systems run on agent lifecycle events; git hooks and the pre-commit framework run on repository events and are the long-lived substrate every tool eventually integrates with.

- **Claude Code — hooks.** Docs root: <https://docs.claude.com>. <!-- needs-research: cite the exact Claude Code hooks documentation page and the event vocabulary -->
- **git hooks reference.** <https://git-scm.com/docs/githooks> — canonical, stable reference for client-side and server-side hook names and the invocation contract.
- **pre-commit framework.** <https://pre-commit.com> — the de-facto multi-language manager for client-side hooks; useful for sharing hook configuration across a team without each engineer installing tools by hand.

Mod-007 (secure use) builds on this layer: hooks are where you enforce the security gates the agent cannot be trusted to self-enforce.

## Slash commands and custom commands

Slash commands are named shortcuts that package a prompt, a tool invocation, or a small workflow behind a single trigger. They are the shortest-reach form of repo context: lower ceremony than a skill, higher reuse than a one-off brief.

- **Claude Code — slash commands.** Docs root: <https://docs.claude.com>. <!-- needs-research: cite the exact Claude Code slash-commands documentation page and the on-disk location for project-level commands -->
- **GitHub Copilot — slash commands.** Docs root: <https://docs.github.com>. <!-- needs-research: cite the exact GitHub Copilot slash-commands documentation page -->
- **Cursor — slash commands.** Docs root: <https://cursor.com>. <!-- needs-research: cite the exact Cursor slash-commands or custom-commands documentation page -->

A working rule of thumb: if you have typed the same preamble into the brief three times, it belongs in a slash command or a skill, not in the next brief.

## Context as code — related reading

Treating instructions, skills, hooks, and commands as code — versioned, reviewed, and tested — is the through-line of this module. <!-- needs-research: cite one or two canonical references on configuration-as-code, prompt-as-code, or spec-as-code once a durable source is identified; avoid citing ephemeral blog posts as the primary reference -->

## Pointers to other modules in this track

- [`CURRICULUM.md`](../../CURRICULUM.md) — role overview and module map.
- Mod-001 (`../mod-001-a-first-task-with-a-coding-agent/`) — the per-task brief this module turns into repo-level context.
- Mod-002 (`../mod-002-writing-briefs-and-spec-driven-delegation/`) — spec-driven delegation; skills and slash commands are specs by another name.
- Mod-003 (`../mod-003-reviewing-ai-generated-code/`) — the review discipline that applies to context-as-code the same way it applies to product code.
- Mod-005 (`../mod-005-decomposing-larger-work-for-agents/`) — decomposition patterns that lean on skills and commands to stay cheap.
- Mod-007 (`../mod-007-secure-use-of-coding-agents/`) — hooks and security gates connect here; this module sets up the plumbing mod-007 enforces with.
- Mod-008 (`../mod-008-the-keyboard-back-judgment/`) — judgment calls about when repo-level context stops helping and a human has to step in.

<!-- needs-research: once the curriculum-wide freshness scan runs next, verify each URL above still resolves to a canonical primary source and replace any that have moved. -->
