# Resources for mod-006 — Running Multiple Agents on Concurrent Workstreams

Primary sources for the surfaces and plumbing this module depends on. Follow the official docs first; blog posts and tutorials are secondary. Products in this space move quickly — if a URL below has moved, treat the `needs-research` marker as a reminder to recheck before relying on the specific page.

## Background / async agent surfaces

The three products named in this module's learning objectives, plus a note on the broader category. [Chapter 03](03-background-and-async-agents.md) treats the shape as portable — these are the reference implementations.

- **Anthropic — Claude Code.** Overview: <https://docs.claude.com/en/docs/claude-code/overview>. Engineering best-practices essay: <https://www.anthropic.com/engineering/claude-code-best-practices>. <!-- needs-research: cite the specific Claude Code docs section covering background / headless / asynchronous session invocation — the exact path under docs.claude.com changes between versions; verify before relying on it. -->
- **GitHub — Copilot coding agent, async / issue-assigned tasks.** Concept page: <https://docs.github.com/en/copilot/concepts/agents/about-coding-agent>. <!-- needs-research: cite the Copilot coding agent "assign a task via issue" / async delivery workflow page on docs.github.com and the PR-review flow it delivers into. -->
- **Cursor — Background Agents.** Product homepage: <https://cursor.com>. <!-- needs-research: cite the specific Cursor docs section defining Background Agents, their sandboxing / branching model, and how results land back in the IDE. URL paths under docs.cursor.com change frequently. -->
- **Other surfaces** that implement a similar shape — OpenAI Codex CLI's hosted tasks, Aider's background flows, Devin-style delivery-by-PR agents, MCP-hosted remote runners. <!-- needs-research: once the industry has settled on 2–3 additional reference implementations whose docs are stable, list them here with primary links. -->

If your team mandates a specific surface, use that one. If you have a choice, the ledger + contract discipline from this module ports between them — use the surface with the lowest setup cost for your first parallel run.

## Branch, worktree, and merge plumbing

The coordination contract from [chapter 02](02-the-coordination-contract.md) is implemented in Git primitives. Primary references:

- **`git worktree`** — manage multiple working trees attached to the same repository. Docs: <https://git-scm.com/docs/git-worktree>. The single most useful primitive for running multiple local-filesystem agents without clobbering each other's checkouts.
- **Pro Git book — Branching workflows chapter.** <https://git-scm.com/book/en/v2/Git-Branching-Branching-Workflows>. Background for the merge-choreography decisions in chapter 02; the long-lived-vs-topic-branch distinction is the one the module leans on.
- **`git rebase`** — specifically the rebase-feature-on-main pattern used in chapter 02's merge choreography. Docs: <https://git-scm.com/docs/git-rebase>.

The module does not teach Git from scratch — [`PREREQUISITES.md`](../../PREREQUISITES.md) treats Git as given. These references are for the *specific* commands the parallel-run discipline uses.

## The concurrency reasoning in general

The failure modes in [chapter 04](04-three-concurrency-failure-modes.md) are concurrency failures the industry has written about for decades; the agent-specific flavour is new, the underlying shape is not. Useful background reading:

- **Amdahl's law**, informally stated: the serial fraction of a task caps the speedup from parallelising the rest. In this module, *your* review is the serial fraction. Chapter 05's "your review is always serial" callout is Amdahl's law in disguise. See the entry in the Encyclopedia of Parallel Computing or any standard parallel-computing textbook for a formal treatment. <!-- needs-research: cite a durable primary source for Amdahl's law — the original 1967 paper is behind a paywall; prefer a canonical secondary source such as the Encyclopedia of Parallel Computing entry. -->
- **Trunk-based development** as a long-standing argument that short-lived branches off a shared trunk reduce merge-conflict burden. <https://trunkbaseddevelopment.com>. The merge-choreography defaults in chapter 02 inherit this reasoning: small branches, rebase on main, land often.

## Reviewing async-delivered diffs

[Chapter 03](03-background-and-async-agents.md) names "review without the run" as the main risk of background agents. The full review discipline is mod-003's subject; for this module, the three first-task failure modes in mod-001 chapter 04 (reading-the-diff, test-gaming, scope creep) are the ones the review checklist in Exercise 03 inherits. Primary reference inside this track:

- Mod-001 chapter 04 — [First-Task Failure Modes](../mod-001-a-first-task-with-a-coding-agent/04-first-task-failure-modes.md).
- Mod-003 (planned, `../mod-003-reviewing-ai-generated-code/`) — the AI-specific review discipline (hallucinated APIs, test-gaming, silently-introduced dependencies, architectural drift, string-matched fixes) that composes with this module's background-review subsection.

## Pointers to other modules in this track

- [`CURRICULUM.md`](../../CURRICULUM.md) — role overview and the full module map.
- [`PREREQUISITES.md`](../../PREREQUISITES.md) — Git fluency, HTTP APIs, SQL, testing, CI/CD — treated as given here.
- Mod-001 — [A First Task with a Coding Agent](../mod-001-a-first-task-with-a-coding-agent/README.md). The brief / run / review / correct loop this module extends.
- Mod-002 (planned, `../mod-002-writing-briefs-and-spec-driven-delegation/`) — the briefing discipline that makes each agent in a parallel sprint cheap to brief.
- Mod-003 (planned, `../mod-003-reviewing-ai-generated-code/`) — the review discipline background agents especially depend on.
- Mod-004 (planned, `../mod-004-repository-level-context/`) — repository-level context (CLAUDE.md, Cursor Rules, repository instructions) that lets the forbidden-file list live in the repo instead of in every brief.
- Mod-005 (planned, `../mod-005-decomposing-larger-work-for-agents/`) — decomposition. Required reading for the "if the contract is hard to write, the run is not shaped right" case in chapter 02.
- Mod-007 (planned, `../mod-007-secure-use-of-coding-agents/`) — concurrent agents multiply blast radius and secret-exposure surfaces; compose with this module whenever any agent touches production-adjacent systems.
- Mod-008 (planned, `../mod-008-the-keyboard-back-judgment/`) — the full keyboard-back rubric, which includes "drop back to sequential" as one of its moves.

## Projects that compose with this module

- `projects/project-103-multi-workstream-sprint-with-review-gates/` — a full sprint that composes the coordination contract, the running-agent ledger, the sprint log, and the honest-throughput measurement discipline on a feature larger than any single exercise here.

<!-- needs-research: once the curriculum-wide freshness scan runs again, verify each URL above still resolves to a canonical primary source and replace any that have moved. Product-doc paths for Claude Code, Copilot, and Cursor move most often. -->
