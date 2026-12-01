# Resources for mod-008 — The Keyboard-Back Judgment

Citable primary sources for the topics this module covers. Follow the official docs first; blog posts and tutorials are secondary. The module leans less on specific tooling docs than earlier modules — the judgment skill is tool-agnostic — so this list is shorter and more reference-like.

## Agent reliability ceilings and long-horizon tasks

[Chapter 01](01-the-four-loops-and-their-costs.md) names a "long-horizon reliability ceiling" for coding agents. The empirical case for that ceiling comes from benchmarks of agent performance on multi-step tasks, where success rate falls as task duration grows. The canonical measurement work has been run by METR:

- **METR — Measuring AI capability on long-horizon tasks.** Research hub: <https://metr.org/>. METR's publications on long-horizon autonomy are the primary reference for the shape of the ceiling; cite the methodology rather than any specific number, which will date. <!-- needs-research: cite the specific METR publication(s) and the current figure for 50%-success horizon on the frontier model generation when this module next passes a freshness scan. Replace the URL if the publications have moved under a stable DOI or arXiv link. -->

The practical response to the ceiling — decomposition — is covered in [mod-005](../mod-005-decomposing-larger-work-for-agents/). This module uses the ceiling framing, not the decomposition response.

## Coding-agent cost structure

The "cost structure" framing in [chapter 01](01-the-four-loops-and-their-costs.md#what-each-loop-costs) — attention, time, money, risk — is operational rather than drawn from a single paper. The closest primary-source framings come from the vendors themselves, who publish best-practices documents that reason about attention and review cost explicitly:

- **Anthropic — Claude Code best practices.** <https://www.anthropic.com/engineering/claude-code-best-practices>. Reasons about brief-run-review cadence and the attention trade-off inside an agent session.
- **Anthropic — Building effective agents.** <https://www.anthropic.com/engineering/building-effective-agents>. Distinguishes "agent" from "workflow" composition patterns; useful for the loop-selection distinction in [chapter 01](01-the-four-loops-and-their-costs.md).

Vendor documents are not neutral — they're incentivised to show agents in a flattering light — but their descriptions of the mechanics (what the agent does per turn, what it reads, what it costs) are reliable primary sources.

## Developer productivity measurement (for the rubric)

The scorecard in [chapter 05](05-a-personal-rubric-you-can-defend.md) is personal, not organisational, but the broader measurement conversation gives useful outside-view framing:

- **Forsgren, Storey, Maddila, Zimmermann, Houck, Butler — The SPACE of Developer Productivity (2021).** ACM Queue, 19(1). <https://queue.acm.org/detail.cfm?id=3454124>. The canonical case against single-metric productivity measurement; its "satisfaction and well-being, performance, activity, communication, efficiency and flow" frame is a useful counterweight if you're tempted to reduce the rubric to one number.
- **DORA — Accelerate State of DevOps reports.** <https://cloud.google.com/devops>. Team-level delivery metrics (lead time, change-fail rate, etc.). Mentioned for contrast: the mod-008 rubric is individual-scope and lagging; DORA metrics are team-scope and operational. Different questions, different tools.

These are *outside-view* references — the mod-008 rubric is deliberately personal and lightweight, not a SPACE or DORA implementation. Read them to understand where the rubric fits in the broader landscape, not as templates to copy.

## Sunk-cost reasoning and acceptance bars (for the anti-patterns chapter)

The second anti-pattern in [chapter 03](03-two-anti-patterns.md) — accepting a shaky diff because reviewing again is tedious — is a specific instance of sunk-cost / escalation-of-commitment reasoning. The decision-science literature on these is large; two entry points that have survived well:

- **Arkes & Blumer — The Psychology of Sunk Cost (1985).** Organizational Behavior and Human Decision Processes. The classic description of sunk-cost reasoning and when people over-commit to failing plans. <!-- needs-research: add a stable DOI or open-access link for the Arkes & Blumer paper if one exists under the current copyright terms. -->
- **Kahneman — Thinking, Fast and Slow (2011).** Chapters on loss aversion, endowment effect, and commitment escalation give a readable popular-science framing. Standard reference; any edition works.

These are context for why the anti-pattern exists, not required reading. The chapter is operational — these are for the learner who wants to understand *why* the pattern is so hard to shake.

## Pointers to other modules in this track

- [`CURRICULUM.md`](../../CURRICULUM.md) — role overview and module map.
- [`mod-001`](../mod-001-a-first-task-with-a-coding-agent/) — the first-task loop; [chapter 04](../mod-001-a-first-task-with-a-coding-agent/04-first-task-failure-modes.md#taking-the-keyboard-back-a-related-judgment) previews the keyboard-back move this module expands.
- [`mod-003`](../mod-003-reviewing-ai-generated-code/) — review discipline; the "accept because reviewing is tedious" anti-pattern in [chapter 03](03-two-anti-patterns.md) is a review-side failure the mod-003 checklist directly fights.
- [`mod-004`](../mod-004-repository-level-context/) — CLAUDE.md, skills, slash commands; [chapter 06](06-moving-the-delegation-threshold.md) depends on the context-pack layer this module names.
- [`mod-005`](../mod-005-decomposing-larger-work-for-agents/) — the long-horizon reliability ceiling from [chapter 01](01-the-four-loops-and-their-costs.md#reliability-ceilings) is the empirical motivation for mod-005's decomposition discipline.
- [`project-101`](../../projects/project-101-five-delegated-tasks-portfolio/) — the five-task portfolio project is a natural home for the rubric and scorecard from this module.
- [`project-103`](../../projects/project-103-multi-workstream-sprint-with-review-gates/) — the sprint-scale project is where loop-decision mistakes get expensive fast; the mod-008 rubric is an input.

<!-- needs-research: on the next curriculum-wide freshness scan, verify each URL above still resolves to a canonical primary source and replace any that have moved. Particularly verify METR's publication location, as research hubs often restructure. -->
