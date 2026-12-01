# Resources for mod-005 — Decomposing Larger Work into Agent-Sized Tasks

Citable primary sources for the topics this module covers. Primary documentation first; blog posts and essays are secondary.

## The long-horizon reliability ceiling (chapter 02)

The METR paper is the single most useful outside reading for this module. If you read one thing on this list, read that one.

- **METR — Measuring AI Ability to Complete Long Tasks.** Kwa, Thomas, et al. METR, 2025-03-19. <https://metr.org/blog/2025-03-19-measuring-ai-ability-to-complete-long-tasks/> — introduces the 50% time horizon as a measurable property of frontier agents, reports the doubling trend across the 2019–2024 window, and shows the smoothly-decaying success curve against task length. The full arXiv preprint is linked from the blog post.
- **METR — HCAST and follow-up benchmarks.** <https://metr.org/> — track METR's blog for subsequent horizon measurements as frontier models are released. The number moves; the shape of the argument does not.

<!-- needs-research: refresh the cited 50% horizon value with the most recent public measurement at a reader's current date; cite a second long-horizon benchmark (SWE-Bench Verified or Terminal-Bench) once a stable canonical URL is available. -->

## Decomposition and staged delegation shape (chapters 03–04)

The discipline of cutting work along reviewable lines predates coding agents by decades. Three primary sources ground chapters 03 and 04.

- **Trunk-based development — small, frequent commits.** <https://trunkbaseddevelopment.com/> — Paul Hammant's living reference for the small-PR discipline. Chapter 03's one-stage-only test is the AI-assisted-engineering restatement of trunk-based's "every commit is deployable."
- **Martin Fowler — Branch By Abstraction.** <https://martinfowler.com/bliki/BranchByAbstraction.html> — the canonical pattern for staging a migration behind an abstraction so each stage ships independently. Chapter 04's worked password-hashing migration is a branch-by-abstraction shape; so is chapter 03's "by invariant" cut.
- **Martin Fowler — Parallel Change (expand / contract).** <https://martinfowler.com/bliki/ParallelChange.html> — the canonical pattern for the dual-read / dual-write / cutover sequence. Chapters 03 and 04 lean on this directly; Exercise 02 asks you to execute it.

## Reviewable plans as design artifacts (chapter 04)

Staged plans are a design document, not a to-do list. The spec-driven workflow mod-002 chapter 05 introduced is the per-task version of the same move; the module-sized version is this module.

- **GitHub — spec-kit.** <https://github.com/github/spec-kit> — a spec-driven delegation workflow packaged for agent use. The per-task shape; a staged plan is the multi-stage composition of this discipline.
- **Architectural Decision Records (ADRs).** <https://adr.github.io/> — index of the ADR movement. Chapter 06's checkpoint note is a lightweight, per-stage ADR for a staged plan; if your repo already uses ADRs, reuse the format.

## Session handoffs and audit trails (chapter 06)

Handoff artifacts are a special case of operational handoff documentation — a discipline from incident response and shift-handover that transfers cleanly.

- **Google SRE Workbook — On-Call & Incident Management.** <https://sre.google/workbook/on-call/> and <https://sre.google/workbook/incident-response/> — the handoff discipline for incident response. The structure of "what was done, what was learned, what's next, how to re-enter" is a lift from SRE handoff practice.
- **Anthropic — Claude Code sessions and context management.** <https://docs.claude.com/en/docs/claude-code/overview> — the canonical documentation for how Claude Code handles session boundaries and context compaction. Different tools have different session models; chapter 06 teaches the shape, not any one tool's syntax.

<!-- needs-research: add canonical doc URLs for Cursor session persistence, Copilot coding agent session model, and Codex CLI session model when their published pages stabilise; the shape of the handoff is tool-agnostic but learners want the per-tool pointer. -->

## Fan-out and re-planning (chapter 05)

Chapter 05's move — stop, note, revert, re-plan, re-brief — is adjacent to two published disciplines worth borrowing from.

- **Conway's Law and the subsystem cut.** <https://www.melconway.com/Home/Conways_Law.html> — the original note. Subsystem cuts (chapter 03, cut 1) line up with ownership and communication boundaries by design; when fan-out crosses an ownership line, the re-plan has to account for the new owner's review.
- **Dave Farley — Continuous Delivery.** <https://www.davefarley.net/> — a long-form source on small-batch, reversible changes. Chapter 05's "revert drifted work" discipline is downstream of the CD heuristic "small batches, reversible by default."

## Pointers to other modules in this track

- [`CURRICULUM.md`](../../CURRICULUM.md) — role overview and module map.
- Mod-001 ([`../mod-001-a-first-task-with-a-coding-agent/`](../mod-001-a-first-task-with-a-coding-agent/)) — the four-part brief; chapter 04's single-stage brief inherits its shape.
- Mod-002 ([`../mod-002-writing-briefs-and-spec-driven-delegation/`](../mod-002-writing-briefs-and-spec-driven-delegation/)) — the scaled six-part brief; each stage in a plan uses this shape.
- Mod-003 ([`../mod-003-reviewing-ai-generated-code/`](../mod-003-reviewing-ai-generated-code/)) — the structured review pass; applied per stage, with the Done artifact as the review anchor.
- Mod-004 ([`../mod-004-repository-level-context/`](../mod-004-repository-level-context/)) — repo-level context; a well-maintained `CLAUDE.md` and skills set shrinks the Context package every stage needs to restate.
- Mod-006 ([`../mod-006-running-multiple-agents/`](../mod-006-running-multiple-agents/)) — concurrent workstreams; staged plans with parallel branches execute here, under multi-agent coordination.
- Project 101 (`../../projects/project-101-five-delegated-tasks-portfolio/`) and Project 103 (`../../projects/project-103-multi-workstream-sprint-with-review-gates/`) — both accept staged-plan artifacts from this module as portfolio deliverables.

<!-- needs-research: once the curriculum-wide freshness scan runs next, verify each URL above still resolves to a canonical primary source and replace any that have moved. -->
