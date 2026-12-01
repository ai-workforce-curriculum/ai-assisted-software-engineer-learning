# Prerequisites for the AI-Assisted Software Engineer track

**Role level:** 20 (hands-on individual contributor — AI Workforce family)

Every one of the 30 postings sampled for this track in 2026-12 treats working software engineering as entry criteria, not role content. This file lists what the curriculum assumes you already have. If something here is unfamiliar, learn it first in a dedicated track (linked below) — the AI-Assisted SWE modules will not re-teach it.

## Assumed engineering experience

You can already, without supervision:

- **Write and ship code in at least one production language.** Python, JavaScript / TypeScript, Java, C# / .NET, or Go are the languages the 2026-12 postings name explicitly. You can read and write code in your language of choice without constantly checking syntax.
- **Work in a Git-based repository.** Branches, pull requests, code review, rebases, resolving conflicts, understanding what a commit represents.
- **Read and write tests.** You know how to write a unit test, know the difference between a unit and integration test, and know that a test-suite green does not mean the code is correct.
- **Design and consume HTTP APIs.** Request / response shape, status codes, authentication, pagination, error handling. REST or GraphQL as the default; gRPC if your stack uses it.
- **Query a relational database.** Basic SQL — joins, indexes, transactions — and the shape of ORMs. Enough to read the queries your agent writes.
- **Operate a shell.** Navigate a filesystem, run scripts, read process output, understand environment variables, use basic text-processing tools.
- **Package and deploy an application.** Docker fundamentals, understanding what CI/CD does, familiarity with at least one cloud (AWS, Azure, GCP).
- **Debug code you did not write.** Trace an error through a stack, isolate a failing test, read someone else's code for intent.

## Assumed working knowledge

You do not need to be expert here, but you should not be surprised by the shape of these:

- **Modern coding-agent harnesses.** You have at least tried Claude Code, Cursor, GitHub Copilot, Codex CLI, Aider, or AWS Kiro once. You do not need to be fluent — [`mod-001`](lessons/mod-001-a-first-task-with-a-coding-agent) is the first-task entry point — but if you have never seen the brief / run / review loop, work through a vendor quickstart before Module 001.
- **The relationship between a model and its harness.** [Module 00: Your Relationship to the Model](lessons/00-your-relationship-to-the-model/README.md) establishes this in orientation; it is a scaffolded orientation module, not foundational SWE education.
- **The idea of secrets management.** You know that API keys do not go in Git, you have used `.env` files or a vault once, and you know roughly what happens if a key leaks. [`mod-007`](lessons/mod-007-secure-use-of-coding-agents) builds on this, not from zero.
- **Review discipline.** You have reviewed at least a few human-authored pull requests. [`mod-003`](lessons/mod-003-reviewing-ai-generated-code) builds AI-specific review muscle on top of general review discipline.

## What this track does NOT teach

The following are explicitly out of scope and belong to sibling or prerequisite tracks:

- **Foundational software engineering.** Programming languages, Git, APIs, databases, testing, Docker, CI/CD, cloud basics. If you are missing these, work through [`ai-infra-junior-engineer-learning`](https://github.com/ai-infra-curriculum/ai-infra-junior-engineer-learning) (level 10) or an equivalent generalist introductory SWE curriculum first.
- **Building LLM-backed applications.** Prompt engineering as a product discipline, model selection, RAG wiring, fine-tuning, cost / latency / quality trade-offs — see [`llm-application-developer-learning`](https://github.com/ai-engineering-curriculum/llm-application-developer-learning) (peer, level 20, AI Engineering family).
- **Building agent infrastructure.** MCP server authoring, orchestration frameworks (LangGraph, CrewAI, LangChain), evals-as-infrastructure — see [`agentic-ai-developer-learning`](https://github.com/ai-engineering-curriculum/agentic-ai-developer-learning) (peer, level 25, AI Engineering family).
- **Training or fine-tuning models.** Classical ML, deep learning, PyTorch / sklearn, model packaging — see [`ml-engineer-learning`](https://github.com/ml-engineering-curriculum/ml-engineer-learning) (peer, level 20, ML Engineering family). Fine-tuning specifically: [`fine-tuning-engineer-learning`](https://github.com/ml-engineering-curriculum/fine-tuning-engineer-learning).
- **Governance, safety-eval, or risk-engineering of AI systems.** NIST AI RMF, ISO 42001, EU AI Act implementation, red-teaming methodology — see [`ai-risk-engineer-learning`](https://github.com/ai-governance-curriculum/ai-risk-engineer-learning) (level 25, AI Governance family) and the broader AI Governance curriculum.
- **Managing, measuring, or championing AI-assisted engineering at team scope.** Mentoring, enablement programs, team-wide metrics, adoption — see [`ai-augmented-team-manager-learning`](https://github.com/ai-workforce-curriculum/ai-augmented-team-manager-learning) (level 30) and [`ai-enablement-lead-learning`](https://github.com/ai-workforce-curriculum/ai-enablement-lead-learning) (level 40) in the same family.

## Recommended reading before you start

If you have the engineering baseline but want to warm up on the specific discipline this track teaches:

- [Software Engineering at Google](https://abseil.io/resources/swe-book) — the review, testing, and craft baseline this track assumes.
- [Pragmatic Programmer, 20th Anniversary Edition](https://pragprog.com/titles/tpp20/the-pragmatic-programmer-20th-anniversary-edition/) — the review, refactor, and judgment-under-pressure habits that generalise.
- [Anthropic — Claude Code best practices](https://www.anthropic.com/engineering/claude-code-best-practices) — a short public overview of the four-part brief, CLAUDE.md, skills, hooks, and the review discipline most modules reinforce.
- [Anthropic — Building effective agents](https://www.anthropic.com/engineering/building-effective-agents) — the shape of the agent task loop you will be operating.
- [DORA 2024 — Impact of AI on software development](https://dora.dev/research/2024/dora-report/) — empirical background on where AI coding assistants help, where they hurt, and what the honest measurement looks like.
- [OWASP Top 10 for LLM Applications (2025)](https://owasp.org/www-project-top-10-for-large-language-model-applications/) — the threat taxonomy [`mod-007`](lessons/mod-007-secure-use-of-coding-agents) will anchor to.

<!-- needs-research: once the autonomous loop confirms the base SWE prerequisites against a second posting cycle, cite the lowest-frequency prerequisite bullet and flag any emerging prerequisites (e.g. terminal UIs, CLI agent fluency) that are drifting from "assumed experience" into "required warm-up". -->
