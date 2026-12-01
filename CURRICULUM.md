# AI-Assisted Software Engineer Curriculum

<!-- aicg:orientation:start -->
> **Start here:** [Module 00: Your Relationship to the Model](lessons/00-your-relationship-to-the-model/README.md). Where this role sits relative to the model, what it owns, and who it works with across the sibling curricula.
<!-- aicg:orientation:end -->

**Role level:** 20 (hands-on individual contributor — AI Workforce family)
**Family:** AI Workforce
**Status:** planned — modules and projects below are the planned scope authored from [`.aicg/curriculum-plan.json`](.aicg/curriculum-plan.json). Module 001 is drafted on disk; the rest are scheduled for subsequent autonomous content cycles.

## Overview

This track teaches an individual-contributor software engineer to ship product software with coding agents (Claude Code, Cursor, GitHub Copilot, Codex, Aider, Kiro) as part of the default workflow — not as a novelty and not as a toy. The spine of the role is the four-move loop: **brief, run, review, correct**. The modules practise each move in turn, then compose them:

- **Brief** — turn an intent into a usable instruction with goal, context, constraints, and done-criteria ([`mod-001`](lessons/mod-001-a-first-task-with-a-coding-agent) + [`mod-002`](lessons/mod-002-writing-briefs-and-spec-driven-delegation)).
- **Run** — operate a mainstream coding agent end-to-end on a single task ([`mod-001`](lessons/mod-001-a-first-task-with-a-coding-agent)), on repository-level context ([`mod-004`](lessons/mod-004-repository-level-context)), on decomposed cross-cutting work ([`mod-005`](lessons/mod-005-decomposing-larger-work-for-agents)), and on concurrent workstreams ([`mod-006`](lessons/mod-006-running-multiple-agents)).
- **Review** — read every line, run the tests yourself, catch hallucinated APIs, test-gaming, silently-introduced dependencies, architectural drift, and string-matched fixes ([`mod-003`](lessons/mod-003-reviewing-ai-generated-code)). Treat security review as a review mode, not a post-hoc audit ([`mod-007`](lessons/mod-007-secure-use-of-coding-agents)).
- **Correct, and decide when NOT to delegate** — route recurring corrections back into the brief / context / repo-rules layer; take the keyboard back when briefing cost exceeds doing-it-yourself cost ([`mod-008`](lessons/mod-008-the-keyboard-back-judgment)).

The track treats the model and its harness as given — this role does not build MCP servers, orchestration frameworks, or LLM-application platforms; it **uses** them well. The track also treats classical software engineering as given — language proficiency, Git, HTTP APIs, SQL, testing, Docker, CI/CD, and cloud fundamentals live in [`PREREQUISITES.md`](PREREQUISITES.md), not in the modules.

Total planned commitment: **106 hours across 8 modules** + **100 hours across 3 projects** = **~206 hours**.

## Ownership rule

Following the project-wide ownership rule, this curriculum:

- **Owns** the hands-on IC craft of shipping software with coding agents — the brief / run / review / correct cycle, spec-driven delegation, structured review of AI-generated code, repository-level AI context (CLAUDE.md, skills, hooks, slash commands), decomposing larger work into agent-sized tasks, running concurrent agent workstreams, secure use of coding agents (secrets, permissions, blast radius, OWASP LLM Top 10 pattern recognition during review), and the keyboard-back judgment.
- **Defers up** in the same AI Workforce family to [`ai-augmented-team-manager-learning`](https://github.com/ai-workforce-curriculum/ai-augmented-team-manager-learning) (level 30) for mentoring, championing adoption, and measuring team-scope delivery impact of AI-assisted work; to [`ai-enablement-lead-learning`](https://github.com/ai-workforce-curriculum/ai-enablement-lead-learning) (level 40) for org-scope AI-assisted-engineering adoption programs; to [`ai-engineering-manager-learning`](https://github.com/ai-workforce-curriculum/ai-engineering-manager-learning) (level 50) for people-management, budget, and headcount of AI-assisted engineering teams.
- **Defers sideways** to [`llm-application-developer-learning`](https://github.com/ai-engineering-curriculum/llm-application-developer-learning) (peer, level 20, AI Engineering family) for *building* LLM-backed applications end-to-end (prompt engineering, model selection, RAG wiring); to [`agentic-ai-developer-learning`](https://github.com/ai-engineering-curriculum/agentic-ai-developer-learning) (peer, level 25, AI Engineering family) for *building* agents and agent infrastructure (MCP server authoring, orchestration frameworks like LangGraph / CrewAI, evals-as-infrastructure); to [`ml-engineer-learning`](https://github.com/ml-engineering-curriculum/ml-engineer-learning) (peer, level 20, ML Engineering family) for classical ML / deep learning / model training craft; to [`ai-augmented-analyst-learning`](https://github.com/ai-workforce-curriculum/ai-augmented-analyst-learning) (peer, level 15, AI Workforce family) and [`ai-augmented-product-manager-learning`](https://github.com/ai-workforce-curriculum/ai-augmented-product-manager-learning) (peer, level 25, AI Workforce family) for analyst / PM work with AI assistance — same relationship-to-the-model, different task domain.
- **Defers down / out to prerequisite** for classical software engineering — programming language proficiency (Python, JavaScript/TypeScript, Java, C#/.NET, Go), Git, HTTP APIs, SQL, testing, Docker, CI/CD, cloud basics. Every sampled posting treats these as entry criteria; this track does not re-teach them.
- **Out of scope** to building agent infrastructure itself (MCP servers, orchestration frameworks, vector DBs, RAG pipelines, LLM-application evals as a platform service) — that is sibling AI Engineering territory — and to training, fine-tuning, or evaluating base models — that is ML Engineering / AI Governance territory. A significant minority of 2026-12 postings (8 of 30) mix the AI-Assisted SWE phenotype with these builder expectations; this curriculum teaches the user side, and cross-links to the AI Engineering tracks for the builder side.

See [`JOB_REQUIREMENTS.md`](JOB_REQUIREMENTS.md) for the 30-posting evidence catalog, the requirement-to-coverage map, and the cited public references that ground the plan.

## Module Plan

| Module | Title | Hours | Status |
|---|---|---|---|
| [mod-001-a-first-task-with-a-coding-agent](lessons/mod-001-a-first-task-with-a-coding-agent) | A First Task with a Coding Agent | 10 | drafted (2 of 3 exercises on disk) |
| [mod-002-writing-briefs-and-spec-driven-delegation](lessons/mod-002-writing-briefs-and-spec-driven-delegation) | Writing Briefs: Spec-Driven Delegation | 14 | planned |
| [mod-003-reviewing-ai-generated-code](lessons/mod-003-reviewing-ai-generated-code) | Reviewing AI-Generated Code: Structured Pass for Hallucinations, Test-Gaming, and Drift | 18 | planned |
| [mod-004-repository-level-context](lessons/mod-004-repository-level-context) | Repository-Level Context: CLAUDE.md, Skills, Hooks, and Custom Commands | 16 | planned |
| [mod-005-decomposing-larger-work-for-agents](lessons/mod-005-decomposing-larger-work-for-agents) | Decomposing Larger Work into Agent-Sized Tasks | 14 | planned |
| [mod-006-running-multiple-agents](lessons/mod-006-running-multiple-agents) | Running Multiple Agents on Concurrent Workstreams | 12 | planned |
| [mod-007-secure-use-of-coding-agents](lessons/mod-007-secure-use-of-coding-agents) | Secure Use of Coding Agents: Secrets, Permissions, and Blast Radius | 12 | planned |
| [mod-008-the-keyboard-back-judgment](lessons/mod-008-the-keyboard-back-judgment) | The Keyboard-Back Judgment: Choosing the Loop | 10 | planned |

## Project Plan

| Project | Title | Hours | Status |
|---|---|---|---|
| project-101-five-delegated-tasks-portfolio | Five Delegated Tasks: A Brief / Run / Review Portfolio | 30 | planned |
| project-102-repository-context-pack | A Repository Context Pack: CLAUDE.md, Skills, Hooks, Slash Commands | 30 | planned |
| project-103-multi-workstream-sprint-with-review-gates | Multi-Workstream Sprint with AI Review Gates | 40 | planned |

## Module summaries

### mod-001 — A First Task with a Coding Agent
Before you can delegate well, you need to delegate once. Walks a single, well-scoped task from brief to merged change and names the moves that make the cycle work. Introduces the four-part brief (Goal / Context / Constraints / Done), the task cycle (brief / run / review / correct), the first-task failure modes (not reading the diff, letting the agent fix the test, lost scope), and the keyboard-back instinct for when briefing cost exceeds doing-it-yourself cost. First exposure to Claude Code, Copilot coding agent, Cursor agent, Codex CLI, or Aider — tool-agnostic framing, picking what the learner already has. Exercise 01 runs a first task; Exercise 02 rewrites a weak brief; Exercise 03 (planned per the 2026-12 delta) runs a structured review of a deliberately-flawed AI-generated diff.

### mod-002 — Writing Briefs: Spec-Driven Delegation
Deliberate practice of the brief half of the cycle. Scales the four-part skeleton from one-line fixes to multi-file features. Builds a reusable context package (architecture tour, conventions, test-runner contract) that short-circuits briefing overhead on every subsequent task. Translates three brief genres — product ticket, bug report, design-doc paragraph — into agent-ready briefs. Names and removes five brief-failure modes from the 2026-12 posting sample (underspecified done-criteria, missing context, unbounded scope, ambiguous constraint priority, embedded contradictions). Adopts a spec-driven workflow — write the spec first, review the spec before the agent runs, measure the agent's output against the spec rather than re-briefing mid-task — as named explicitly by the Caterpillar, Tech Holding, and Nordavo postings.

### mod-003 — Reviewing AI-Generated Code
The second-most-named requirement in the 2026-12 sample (0.75 frequency) and the one with the richest named-failure-mode list. Teaches a structured review pass that runs before any AI-generated diff is accepted: read every changed line, run every changed test yourself, confirm every added dependency, verify every claimed behaviour against the brief. Names and catches the five AI-specific defect patterns: hallucinated API / library, test-written-to-pass-the-code, silently-introduced dependency, architectural drift from existing repo patterns, string-matched 'fix' that satisfies the error message but not the invariant. Teaches the distinction between "fix in the brief next cycle" and "fix in the diff now", so recurring defects route back into the brief / context / repo-rules layer instead of being corrected by hand every time. Teaches the automated-verification layer (linter rules, type checks, smoke tests, snapshot diffs, security scanners) that reduces manual review burden without hiding failure modes.

### mod-004 — Repository-Level Context
The biggest 2026-12 *gap* — the repo-level context layer crossed 0.30 frequency (0.32) and is not covered in the current scaffold. Teaches the distinction between per-task context (what lives in each brief) and session-persistent context (what lives in the repo and in the agent harness configuration). Authors a living CLAUDE.md / repository-instructions / Cursor Rules file for a real repo (architecture tour, conventions, test commands, security boundaries, non-goals, taste calls). Designs and ships a repository skill or custom agent — not a prompt, a workflow — plus hooks that encode team norms the agent would otherwise need to be reminded of every session, plus slash commands that collapse a common five-step task into a one-shot invocation. Treats context as code: version it, review it, measure whether the next session is actually better than the one before.

### mod-005 — Decomposing Larger Work for Agents
Diagnoses when a task is too big for a single agent run — unbounded blast radius, unknown unknowns, cross-subsystem dependencies, multi-session memory requirement — and splits it along review-friendly cuts, not along code-generation-friendly cuts. Drafts staged plans where each stage is independently reviewable and the next stage depends only on the state the previous stage committed. Handles fan-out: when a sub-task surfaces new sub-tasks mid-run, re-plans instead of letting the agent descend. Grounds the decomposition instinct in the METR long-horizon-task reliability ceiling — staged delegation beats one-shot big-task delegation for any task longer than the current agent's horizon. Teaches handoffs, checkpoints, and session summaries that preserve state across sessions.

### mod-006 — Running Multiple Agents on Concurrent Workstreams
Called out explicitly by ConsumerAffairs and Tech Holding in the 2026-12 sample. Teaches when parallel agent sessions beat sequential ones (independent subsystems, independent-review branches, prototyping multiple approaches, embarrassingly-parallel refactors) and when they do not. Designs the coordination contract between concurrent agents — branch strategy, file-ownership partitioning, merge choreography, review-queue ordering. Operates background / asynchronous agents (Cursor Background Agents, Claude Code background sessions, Copilot coding agent async tasks) without losing track of what's running where. Avoids the three concurrency failure modes from the sample: silent merge conflicts, duplicated review burden, cost blow-up from overlapping scopes. Measures whether two agents are actually beating one or being paid back in merge / review overhead.

### mod-007 — Secure Use of Coding Agents
Enumerates what a coding agent in your harness can actually touch — read scope, write scope, shell scope, network scope, tool scope — and diagrams the blast radius before the first task. Keeps secrets out of the sandbox (.env patterns, secret scanners pre-session, read-only mounts, redaction hooks). Reasons about data disclosure to third-party model providers (what the agent uploads, what the provider logs, what the provider's data-use terms are, which repo content is enterprise-safe to brief and which is not). Scopes permissions per task, not per session (least-privilege tool whitelists, deny-by-default shell commands, confirm-before-mutating-remote-state posture). Recognises OWASP LLM Top 10 patterns inside the AI-assisted workflow — prompt injection via README / dependencies, insecure output handling when accepting generated code, supply-chain risk of agent-suggested packages, data poisoning of in-repo context files. Uses secret / dependency / vulnerability scanners as agent gates, not post-hoc audits. Handles the regulated / cleared posting cases explicitly (Booz Allen, Elevance Health, Barclays, CGI): what changes when the sandbox is airgapped, when model routing is restricted, when the data-use policy forbids certain context.

### mod-008 — The Keyboard-Back Judgment
Articulates a decision rule for each step of a feature — autocomplete, chat completion, coding agent, or hands-on. Each has a cost structure (your attention, your time, your money, your risk) and a reliability ceiling. Identifies the three tasks where briefing cost exceeds doing-it-yourself cost (very small mechanical edits, tasks where you don't know the right answer, tasks where verifying the agent's output takes longer than writing the code). Spots the two anti-patterns the 2026-12 sample flags — 'delegating the thing you don't understand' (two unknowns at once) and 'accepting the diff because reviewing it is tedious' (the sunk-cost rework trap). Switches loops mid-task when the honest answer is to stop briefing and type, or to stop typing and brief, or to escalate to a teammate instead of the model. Builds a personal rubric the learner can defend — rework rate, review time, defect-reopen rate, 'would I have done it faster myself' honest answer — and carries judgment back into the brief / context / repo-rules layer so delegation becomes cheaper next time.

## Assessment

Each module ships **1 quiz** plus the exercises and lab(s) listed in [`.aicg/curriculum-plan.json`](.aicg/curriculum-plan.json). Each project ships a portfolio-grade README, a reproducibility bundle (the briefs, the diffs, the review notes, the retrospectives, the context-pack versions, the sprint log), and an explicit rubric covering brief quality, review quality, context-pack completeness, decomposition quality, concurrency discipline, security-contract defensibility, loop-decision defensibility, and the honesty of the retrospectives.

## Where to go after this curriculum

- [`ai-augmented-team-manager-learning`](https://github.com/ai-workforce-curriculum/ai-augmented-team-manager-learning) (next up in the same family, level 30) — mentoring, team standards, measuring team-scope delivery impact of AI-assisted work.
- [`ai-augmented-product-manager-learning`](https://github.com/ai-workforce-curriculum/ai-augmented-product-manager-learning) (peer, level 25, same family) — product management with AI assistance; shares the spec-writing discipline, different accountability scope.
- [`llm-application-developer-learning`](https://github.com/ai-engineering-curriculum/llm-application-developer-learning) (peer, level 20, AI Engineering family) — natural cross-training for engineers who want to build the LLM-backed applications they currently use.
- [`agentic-ai-developer-learning`](https://github.com/ai-engineering-curriculum/agentic-ai-developer-learning) (peer, level 25, AI Engineering family) — natural cross-training for engineers who want to build the agent harnesses, MCP servers, and orchestration frameworks they currently use.
- [`ai-enablement-lead-learning`](https://github.com/ai-workforce-curriculum/ai-enablement-lead-learning) (higher in the same family, level 40) — org-scope AI-assisted-engineering adoption programs.
- [`ai-engineering-manager-learning`](https://github.com/ai-workforce-curriculum/ai-engineering-manager-learning) (higher in the same family, level 50) — people management, budget, and headcount for AI-assisted engineering teams.

<!-- needs-research: backfill industry-frequency evidence into JOB_REQUIREMENTS.md once the autonomous research loop runs again against live job boards; demote any module or exercise whose underlying requirement does not show up in ≥3 in-window postings over two consecutive research cycles. -->
