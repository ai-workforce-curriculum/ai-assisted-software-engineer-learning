# Job Requirements — AI-Assisted Software Engineer

**Role level:** 20 (hands-on individual contributor — AI Workforce family)
**Track:** `ai-assisted-software-engineer-learning`
**Research window:** 2026-09-01 → 2026-12-01 (last 90 days)
**Today:** 2026-12-01
**Live postings sampled this cycle:** 30 (28 in-window + 2 out-of-window supplementary; see [`.aicg/job-requirements.json`](.aicg/job-requirements.json) `research_status`)

This file documents the requirements catalog used to seed the AI-Assisted Software Engineer curriculum. Raw normalised data lives in [`.aicg/job-requirements.json`](.aicg/job-requirements.json); the planned curriculum lives in [`.aicg/curriculum-plan.json`](.aicg/curriculum-plan.json); this cycle's additive delta is in [`.aicg/curriculum-plan-delta.json`](.aicg/curriculum-plan-delta.json).

## Status — 2026-12 research pass, 30 postings sampled

The 2026-12 research pass sampled 30 live postings whose titles or descriptions match the **AI-Assisted Software Engineer phenotype** — engineers who *use* coding agents (Claude Code, Cursor, GitHub Copilot, Codex, Aider, Kiro) to ship product software — as distinct from the **AI / Agentic Engineer phenotype** (engineers who *build* agents, MCP servers, LLM applications, and orchestration frameworks). See [`.aicg/job-requirements.json`](.aicg/job-requirements.json) `scoping_notes` for the exact phenotype rule applied.

**Title fragmentation is high in 2026-12.** Employers use "AI-Native Software Engineer", "AI-First Software Engineer", "AI-Assisted Software Engineer", "Agentic Software Engineer", "Spec-Driven AI Development Engineer", and plain "Senior Software Engineer (Claude Code)" nearly interchangeably for the same shape of work. Posting titles are noisy evidence; posting *bullets* (daily agent use, brief writing, review of AI output, repo context, keyboard-back judgment) are the reliable signal.

**Market structure (2026-12 sample, n=30):**

- **Core-user phenotype** (candidate ships product software with a coding agent as default workflow): 22 postings.
- **User + light-builder overlap** (candidate also integrates LLM APIs, writes simple agents, or sets up MCP connectors): 6 postings. Postings tagged `ai-assisted-swe-plus-agent-build` or `ai-assisted-swe-plus-platform` in the JSON.
- **Lead / senior / staff variants** (same craft, mentorship / standards layered on top): 4 postings tagged `ai-assisted-swe-lead` — included because the underlying craft is the L20 requirement set; the mentorship layer is deferred to [`ai-augmented-team-manager-learning`](https://github.com/ai-workforce-curriculum/ai-augmented-team-manager-learning).
- **Out-of-scope outliers**: 1 posting (post-030, Anthropic Software Engineer on Claude Code itself) is logged for context only — building the agent product is the agentic-ai-developer phenotype, not AI-Assisted SWE.

Alongside live evidence, this document grounds requirements in **authoritative public references** that document what the role is hired against:

- **Coding-agent product documentation** — [Claude Code docs](https://docs.claude.com/en/docs/claude-code/overview), [GitHub Copilot coding agent docs](https://docs.github.com/en/copilot/concepts/agents/about-coding-agent), [Cursor docs](https://docs.cursor.com/agent/overview), [OpenAI Codex CLI](https://openai.com/index/introducing-codex/), [Aider docs](https://aider.chat/docs/), [AWS Kiro / Amazon Q Developer](https://docs.aws.amazon.com/amazonq/latest/qdeveloper-ug/what-is.html).
- **Agent primitives and practice** — [Anthropic "Building effective agents"](https://www.anthropic.com/engineering/building-effective-agents), [Anthropic "Effective context engineering"](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents), [Anthropic Claude Code best practices](https://www.anthropic.com/engineering/claude-code-best-practices), [Cursor Rules](https://docs.cursor.com/en/context/rules), [GitHub Copilot Custom / Repository Instructions](https://docs.github.com/en/copilot/how-tos/configure-custom-instructions/add-repository-instructions), [Model Context Protocol](https://modelcontextprotocol.io/).
- **Secure AI-assisted coding** — [OWASP Top 10 for LLM Applications (2025)](https://owasp.org/www-project-top-10-for-large-language-model-applications/), [OWASP Secure Coding Practices Quick Reference](https://owasp.org/www-project-secure-coding-practices-quick-reference-guide/), [NIST SP 800-218A SSDF for AI](https://csrc.nist.gov/pubs/sp/800/218/a/final), [OpenSSF guidance on AI coding assistants](https://openssf.org/blog/2025/03/18/ai-coding-assistants-magnifying-maintainer-risk-in-oss/).
- **Measuring the work** — [SWE-bench](https://www.swebench.com/), [DORA 2024 — Impact of AI on software development](https://dora.dev/research/2024/dora-report/), [METR — Measuring AI's ability to complete long-horizon tasks (2025)](https://metr.org/blog/2025-03-19-measuring-ai-ability-to-complete-long-tasks/).
- **Software-craft baseline** — [Software Engineering at Google](https://abseil.io/resources/swe-book), [Pragmatic Programmer (20th Anniversary Edition)](https://pragprog.com/titles/tpp20/the-pragmatic-programmer-20th-anniversary-edition/).

Every requirement below cites at least one such reference, and every requirement is shaped so posting-frequency evidence can be added underneath it without restructure.

## Methodology

1. Sampled 30 live postings 2026-09-01 → 2026-12-01 whose title or description matches the AI-Assisted SWE phenotype across US, EU (UK, PL, ES), APAC (IN, SG, NZ, CN), and Americas-remote markets. Dedup was by employer + role + location; near-duplicates posted on multiple boards were collapsed to a single record.
2. Extracted verbatim requirement bullets into [`.aicg/job-requirements.json`](.aicg/job-requirements.json) `postings[].requirements`.
3. Grouped recurring bullets into **requirement themes** and computed per-theme frequency against n=30. A theme is proposed as a *curriculum requirement* when it clears 0.30 (appears in roughly one in three postings) and is not already owned by a lower / sibling / higher-level track.
4. Applied the **ownership rule** — assign coverage to the role on the level ladder that genuinely owns the skill; higher-level tracks link back rather than duplicate.
   - *Up* to [`ai-augmented-team-manager-learning`](https://github.com/ai-workforce-curriculum/ai-augmented-team-manager-learning) (level 30) for mentoring, championing adoption, and measuring team-scope delivery impact of AI-assisted work.
   - *Up* to [`ai-enablement-lead-learning`](https://github.com/ai-workforce-curriculum/ai-enablement-lead-learning) (level 40) for org-scope AI-assisted-engineering adoption.
   - *Sideways* to [`llm-application-developer-learning`](https://github.com/ai-engineering-curriculum/llm-application-developer-learning) (peer L20, AI Engineering family) for building LLM-backed applications end-to-end (prompt engineering, model selection, RAG wiring).
   - *Sideways* to [`agentic-ai-developer-learning`](https://github.com/ai-engineering-curriculum/agentic-ai-developer-learning) (level 25, AI Engineering family) for building agent infrastructure — MCP servers, orchestration frameworks (LangGraph, CrewAI), evals-as-infrastructure.
   - *Sideways* to [`ml-engineer-learning`](https://github.com/ml-engineering-curriculum/ml-engineer-learning) (peer L20, ML Engineering family) for classical ML / deep-learning / model-training craft.
   - *Down / out-of-scope to prerequisite* for programming-language proficiency, Git, HTTP APIs, SQL, testing, Docker, CI/CD, and cloud basics — carried in [`PREREQUISITES.md`](PREREQUISITES.md) and not re-taught.
5. Logged below-threshold themes so the next research cycle can monitor whether they cross 0.30 and trigger a curriculum delta.

## Requirement themes → curriculum ownership

The table below lists each requirement theme, its posting frequency this cycle (n=30), its planned owner per the level hierarchy, and the curriculum coverage path. Postings that evidence each theme are listed verbatim in [`.aicg/job-requirements.json`](.aicg/job-requirements.json) `requirement_groups[*].evidence_posting_ids`.

| # | Theme | Freq | Owner role | Coverage |
|---|---|---|---|---|
| 1 | Daily use of a mainstream coding agent (Claude Code, Cursor, GitHub Copilot, Codex, Aider, Kiro) as default workflow — not experimentally | 0.90 | `ai-assisted-software-engineer` (this) | [`mod-001-a-first-task-with-a-coding-agent`](lessons/mod-001-a-first-task-with-a-coding-agent) + [`mod-002-writing-briefs`](lessons/mod-002-writing-briefs-and-spec-driven-delegation) |
| 2 | Writing briefs / specs / context for the agent (goal, bounded scope, constraints, done-criteria) — explicitly called out in spec-driven and acceptance-criteria postings | 0.65 | `ai-assisted-software-engineer` | [`mod-002-writing-briefs-and-spec-driven-delegation`](lessons/mod-002-writing-briefs-and-spec-driven-delegation) |
| 3 | Reviewing AI-generated code: catch hallucinated APIs, test-gaming, silently-introduced dependencies, architectural drift, string-matched fixes; run the tests yourself before accepting the diff | 0.75 | `ai-assisted-software-engineer` | [`mod-003-reviewing-ai-generated-code`](lessons/mod-003-reviewing-ai-generated-code) + Exercise 03 in [`mod-001`](lessons/mod-001-a-first-task-with-a-coding-agent) |
| 4 | Repository-level AI context: CLAUDE.md / repository-instructions, custom agents / skills, hooks, slash commands, agent-guidance documents | 0.32 | `ai-assisted-software-engineer` | [`mod-004-repository-level-context`](lessons/mod-004-repository-level-context) |
| 5 | Decomposing larger work into agent-sized tasks | 0.20 | `ai-assisted-software-engineer` | [`mod-005-decomposing-larger-work-for-agents`](lessons/mod-005-decomposing-larger-work-for-agents) |
| 6 | Running multiple agents on concurrent workstreams; coordinating output; conflict-free review | 0.16 | `ai-assisted-software-engineer` | [`mod-006-running-multiple-agents`](lessons/mod-006-running-multiple-agents) |
| 7 | Secure use of coding agents: secrets handling, scope of permissions, blast radius of tools, data-disclosure risk to third-party model providers | 0.25 | `ai-assisted-software-engineer` | [`mod-007-secure-use-of-coding-agents`](lessons/mod-007-secure-use-of-coding-agents) |
| 8 | Judgment about when NOT to use an agent — taking the keyboard back | 0.30 | `ai-assisted-software-engineer` | [`mod-008-the-keyboard-back-judgment`](lessons/mod-008-the-keyboard-back-judgment) |
| 9 | Choosing the right loop (autocomplete / chat / coding-agent / hands-on) for each step of a feature | 0.22 (implicit in theme 1 + theme 8 postings) | `ai-assisted-software-engineer` | Threaded through [`mod-001`](lessons/mod-001-a-first-task-with-a-coding-agent) + [`mod-008`](lessons/mod-008-the-keyboard-back-judgment) |
| 10 | Core software engineering fundamentals — language proficiency (Python / JS/TS / Java / C# / Go), Git, PRs, APIs, databases, automated testing, Docker, CI/CD, cloud | 1.00 | *prerequisite* | [`PREREQUISITES.md`](PREREQUISITES.md); not re-taught |
| 11 | Mentoring other engineers on AI-assisted practice; championing adoption | 0.32 | `ai-augmented-team-manager` (level 30) | At L20 IC the mentorship *framing* is acknowledged but not re-taught; the manager / enablement curricula own it. Linked out. |
| 12 | Measuring team- or org-scope AI-assisted delivery impact | 0.16 | `ai-augmented-team-manager` (level 30) | Linked out. L20 ICs contribute data, not metrics ownership. |
| 13 | Building agent infrastructure itself — MCP server authoring, orchestration frameworks (LangGraph, CrewAI, LangChain), vector DBs, RAG pipelines, LLM-app evaluations as a platform service | 0.35 | `agentic-ai-developer` / `llm-application-developer` (AI Engineering family) | Sibling-curriculum territory. AI-Assisted SWE *consumes* these systems; AI Engineering *builds* them. Linked out. |
| 14 | Hands-on LLM API integration inside a product feature (OpenAI / Anthropic / Bedrock / Azure OpenAI SDKs; function calling; RAG consumption) | 0.27 | `llm-application-developer` (peer L20, AI Engineering) | Linked out. Postings tagged `ai-assisted-swe-plus-agent-build` cross this boundary; the building side is peer scope. |
| 15 | Classical ML / deep-learning / training / fine-tuning / sklearn / PyTorch craft | 0.00 | `ml-engineer` (peer L20, ML Engineering) | Linked out. |

## Emerging themes — below curriculum threshold this cycle

These themes appear in the 2026-12 sample but either (a) fall below the 0.30 frequency threshold for a new module, (b) are already covered by an existing module, or (c) belong to a sibling / higher-level track by the ownership rule. They are logged here for the next research cycle to monitor. Full details live in [`.aicg/job-requirements.json`](.aicg/job-requirements.json) `requirement_groups`.

| # | Emerging theme | Freq | Current coverage | Recommendation |
|---|---|---|---|---|
| E1 | Secure use of AI coding tools (secrets, permissions, blast radius) | 0.25 | Covered as [`mod-007`](lessons/mod-007-secure-use-of-coding-agents) — included in the plan despite the sub-threshold frequency because *every* regulated / cleared posting (Booz Allen, Barclays, Elevance Health, CGI) names it and because teaching review discipline (theme 3) without secure-agent-use discipline would ship a half-answer. | Keep. Watch frequency next cycle. |
| E2 | Running multiple agents in parallel | 0.16 | Covered as [`mod-006`](lessons/mod-006-running-multiple-agents) — included despite the sub-threshold frequency because ConsumerAffairs (senior IC) and Tech Holding (spec-driven) call it out by name and because, at L20, the teachable skill is the *coordination contract* between concurrent agents, which is cheap to add once decomposition (mod-005) is in place. | Keep at module scope (10h). Revisit sizing next cycle. |
| E3 | Decomposing larger work into agent-sized tasks | 0.20 | Covered as [`mod-005`](lessons/mod-005-decomposing-larger-work-for-agents) — included below threshold because ConsumerAffairs, Accenture Products, and Mars call it out explicitly and because the skill unlocks mod-006. | Keep. |
| E4 | MCP server authoring; building custom Copilot agents / Claude plugins | 0.17 | Out-of-scope, owned by `agentic-ai-developer`. A subset of postings (Infotree, Barclays, Las Vegas Sands, Fluent) mixes this into the AI-Assisted SWE title; the JSON tags those postings `ai-assisted-swe-plus-agent-build` or `ai-assisted-swe-plus-platform`. | Do NOT add to this curriculum. Learners who want this depth cross-train in `agentic-ai-developer-learning`. |
| E5 | Measuring the delivery impact of AI tooling | 0.16 | Out-of-scope, owned by `ai-augmented-team-manager`. L20 ICs contribute data, not ownership. | Linked out. Watch for L20-owned framing next cycle. |
| E6 | AI-first tooling + spec-driven development as an *organizational transformation program* | 0.13 | Out-of-scope, owned by `ai-augmented-team-manager` / `ai-enablement-lead`. | Linked out. |
| E7 | Hallucination detection and agent gaming of tests as a named discipline (ConsumerAffairs, Trilogy, OpenLane) | 0.20 | Covered as part of [`mod-003`](lessons/mod-003-reviewing-ai-generated-code) and Exercise 03 in [`mod-001`](lessons/mod-001-a-first-task-with-a-coding-agent). | Keep. Already planned. |

## Posting evidence

30 postings sampled 2026-09-01 → 2026-12-01 (28 in-window + 2 out-of-window). See [`.aicg/job-requirements.json`](.aicg/job-requirements.json) `postings` for full verbatim requirement bullets, dates, and locations.

| # | Employer | Title | Location | Posted | Phenotype |
|---|---|---|---|---|---|
| [post-001](https://freehire.me/jobs/ai-native-software-engineer-elevance-health-lawypdid) | Elevance Health | AI-Native Software Engineer | Atlanta, GA (hybrid) | 2026-10-30 | ai-assisted-swe |
| [post-002](https://freehire.me/jobs/ai-native-software-engineer-accenture-wq6w45fi) | Accenture | AI Native Software Engineer | Hyderabad, IN | 2026-11-14 | ai-assisted-swe |
| [post-003](https://freehire.me/jobs/software-engineer-ai-assisted-development-cgi-524hjfs6) | CGI | Software Engineer - AI-Assisted Development | Montréal, QC | 2026-10-20 | ai-assisted-swe |
| [post-004](https://freehire.me/jobs/ai-native-software-engineer-jti-fayj47uj) | JTI (Japan Tobacco International) | AI Native Software Engineer | Madrid, ES | 2026-11-09 | ai-assisted-swe |
| [post-005](https://freehire.me/jobs/ai-first-software-engineer-careers-demant-com-yugxl5le) | Demant | AI-First Software Engineer | Warszawa, PL (hybrid) | 2026-11-21 | ai-assisted-swe |
| [post-006](https://freehire.me/jobs/senior-software-engineer-openai-codex-claude-code-or-cursor-g2i-q4yu2wnn) | G2i Inc. | Senior Software Engineer (OpenAI Codex, Claude Code or Cursor) | Remote worldwide | 2026-10-22 | ai-assisted-swe-adjacent-evaluation |
| [post-007](https://www.itjobboard.co.uk/job/16817344/agentic-software-engineer/) | IntelliSense.io | Technology Team Lead (Agentic SWE) | Cambridge, UK | 2026-11-16 | ai-assisted-swe-lead |
| [post-008](https://www.itjobboard.co.uk/job/16817344/agentic-software-engineer/) | Arqiva | Software Engineer - Cloud/DevOps | UK (hybrid) | 2026-12-01 | ai-assisted-swe |
| [post-009](https://www.itjobboard.co.uk/job/16817344/agentic-software-engineer/) | SF Partners | Senior Full Stack Engineer | Leamington Spa, UK | 2026-12-01 | ai-assisted-swe |
| [post-010](https://www.itjobboard.co.uk/job/16817344/agentic-software-engineer/) | ARCA Consulting Ltd | Principal Software Engineer - React, Commerce | London, UK (hybrid) | 2026-12-01 | ai-assisted-swe-lead |
| [post-011](https://www.itjobboard.co.uk/job/16817344/agentic-software-engineer/) | Stratospherec Ltd | Senior .Net Developer - AI Experience | London, UK (remote) | 2026-12-01 | ai-assisted-swe |
| [post-012](https://www.remoteitjobs.app/job/fluent-inc-software-engineer-ai-agents-remote) | Fluent, Inc. | Software Engineer (AI Agents) | Remote USA | 2026-11-29 | ai-assisted-swe-plus-agent-build |
| [post-013](https://freehire.me/jobs/ai-native-software-engineer-presolv360-y77k7bhu) | Presolv360 | AI-Native Software Engineer | Remote (India) | 2026-11-26 | ai-assisted-swe-plus-agent-build |
| [post-014](https://freehire.me/jobs/sr-software-engineer-ai-first-consumeraffairs-1-tipt6zg4) | ConsumerAffairs | Senior Software Engineer - AI-First | Remote USA | 2026-09-17 | ai-assisted-swe |
| [post-015](https://zapply.jobs/jobs/0d0fe77f-85f2-46d6-aa7e-c2976b32cd38/) | Caterpillar | Senior Technical Product Owner (Spec-Driven Dev) | Chicago, IL | 2026-12-01 | adjacent-product-owner |
| [post-016](https://www.itjobboard.co.uk/job/16817344/agentic-software-engineer/) | Brio Digital | Tech Lead .Net Azure (Agentic SWE) | London, UK (hybrid) | 2026-12-01 | ai-assisted-swe-lead |
| [post-017](https://freehire.me/jobs/ai-native-software-engineer-84-recruitment-aimix7wq) | 84 Recruitment Limited | AI-Native Software Engineer | Auckland, NZ (hybrid) | 2026-11-16 | ai-assisted-swe-plus-agent-build |
| [post-018](https://freehire.me/jobs/agentic-ai-engineer-claude-code-cursor-nordavo-ffhf6ox5) | Nordavo | Agentic AI Engineer - Claude Code, Cursor | Bengaluru, IN | 2026-11-16 | ai-assisted-swe |
| [post-019](https://freehire.me/jobs/data-engineer-copilot-agent-sdlc-context-platform-engineer-infotree-global-solutions-rd77aqnu) | Infotree Global Solutions | Data Engineer, Copilot Agent & SDLC Context Platform Engineer | Poland | 2026-11-10 | ai-assisted-swe-plus-platform |
| [post-020](https://simplify.jobs/p/6175fe0d-545d-45e2-97ba-6db8ab8f3a36/Software-Engineer-AIClaude-Developer) | Barclays | Software Engineer - AI/Claude Developer | Bengaluru, IN | 2026-11-30 | ai-assisted-swe-plus-platform |
| [post-021](https://job-boards.greenhouse.io/techholding/jobs/4743075005) | Tech Holding | Software Engineer, Spec-Driven AI Development | Remote (Mexico) | 2026-11-15 | ai-assisted-swe |
| [post-022](https://zapply.jobs/jobs/0edbfa4c-e3a8-461a-9425-7825af8062cd/) | NVIDIA | Software Engineer, Coding Agent Harness Engineering - NCG 2026 | Santa Clara, CA | 2026-11-05 | ai-assisted-swe-plus-platform |
| [post-023](https://zapply.jobs/jobs/cace16cd-6cb4-44d4-bc57-3ae18b83995b/) | Booz Allen Hamilton | AI-Assisted Tooling Software Engineer, Senior | USA (cleared, hybrid) | 2026-10-28 | ai-assisted-swe |
| [post-024](https://jobsinjs.com/jobs/staff-ai-native-software-engineer-2e598fb7/) | Cricut | Staff AI-Native Software Engineer | South Jordan, UT (hybrid) | 2026-11-02 | ai-assisted-swe-lead |
| [post-025](https://www.theladders.com/job/ai-native-software-engineer-products-accenture-new-york-ny_87954441) | Accenture | AI Native Software Engineer - Products | New York, NY | 2026-10-15 | ai-assisted-swe-plus-agent-build |
| [post-026](https://openlane.wd115.myworkdayjobs.com/en-US/OPENLANE_Careers/job/AI-First-Software-Engineer--Remote-_R-254357) | OpenLane | AI First Software Engineer (Remote) | Remote USA | 2026-10-10 | ai-assisted-swe |
| [post-027](https://www.crossover.com/jobs/3889/trilogy/ai-first-software-engineer-ii) | Trilogy | AI-First Software Engineer II | Remote worldwide | 2026-10-05 | ai-assisted-swe |
| [post-028](https://freehire.me/jobs/ai-assisted-software-engineer-developer-mars-kzdq5sxq) | Mars | AI Assisted Software Engineer/Developer | Guangzhou, CN | 2026-07-13 (out-of-window) | ai-assisted-swe |
| [post-029](https://freehire.me/jobs/sr-software-engineer-ai-first-development-sands-yfgbbpmq) | Las Vegas Sands Corp. | Senior Software Engineer - AI-First Development | Remote USA | 2026-06-17 (out-of-window) | ai-assisted-swe-plus-agent-build |
| [post-030](https://job-boards.greenhouse.io/anthropic/jobs/5218395008) | Anthropic | Software Engineer, Systems - Claude Code | SF / NYC / Remote-US | 2026-11-20 | out-of-scope-agent-builder |

## Salary signal

Salary ranges are disclosed in **11 of 30** sampled postings (37%). Disclosure concentrates in US and US-remote postings; EU and APAC postings rarely disclose. All figures below are verbatim from the posting as of its `date_observed` and are in USD unless noted. Full table lives in [`.aicg/job-requirements.json`](.aicg/job-requirements.json) `salary_summary`.

| Band | Representative USD range | Example postings |
|---|---|---|
| L20 entry-to-mid IC (US / remote-US) | ~$100,000 – ~$180,000 / year | Fluent $125K–$155K; ConsumerAffairs $140K–$180K; OpenLane $107K–$140K; Trilogy $100K (contractor, worldwide) |
| L25 / senior-IC (US / remote-US) | ~$140,000 – ~$225,000 / year | Cricut staff $160K–$200K; Las Vegas Sands senior $150K–$225K |
| Specialty / cleared (federal) | ~$110,000 – ~$251,000 / year | Booz Allen $110.1K–$251K |
| New-grad campus band | ~$135,000 – ~$225,000 / year | NVIDIA NCG 2026 $135K–$225K |

<!-- needs-research: expand the L20 US band once more in-window US postings disclose ranges; add a rough EU and APAC band once those markets start disclosing more consistently in the next cycle. -->

## What this means for the curriculum

Three decisions fall out of the evidence:

1. **The core craft (brief → run → review → correct) is a *single, named workflow* in 2026-12 postings.** Every sampled posting that uses "AI-Native", "AI-First", "AI-Assisted", or "Spec-Driven AI" expects the same four moves. The curriculum keeps `mod-001` as the first encounter with that cycle and `mod-002` as the deliberate practice of the brief half.
2. **Reviewing AI-generated code is the second-most-frequently-named requirement (0.75) *and* the one with the richest named-failure-mode list** (hallucinated APIs, test-gaming, introduced dependencies, architectural drift). It earns its own module (`mod-003`) and a dedicated exercise in `mod-001`.
3. **Repo-level context (CLAUDE.md, skills, hooks, custom commands) crosses 0.30 (0.32) and is the largest *uncovered* gap** in the 2026-12 scaffold. The curriculum adds `mod-004` for it.

The remaining in-plan modules (`mod-005` decomposition, `mod-006` multi-agent, `mod-007` secure use, `mod-008` keyboard-back) sit below the 0.30 threshold individually but each is justified by a specific, verbatim employer callout (see JSON) and each is small (10-14h). Together they give the L20 track structural completeness — the posting-frequency weighting biases *module hour allocation*, not *module inclusion*, below the threshold. The `.aicg/curriculum-plan-delta.json` approach of waiting for a confirmed second signal applies to *amending* a plan in later research cycles, not to the initial scaffold.

<!-- needs-research: re-sample 25+ postings next cycle (research_window.start = 2026-12-01). Verify (a) whether repo-level context (currently 0.32) holds or climbs, (b) whether multi-agent parallel (currently 0.16) crosses 0.30 as frontier agents' background-execution matures, (c) whether MCP server authoring stays an agentic-ai-developer concern or drifts into AI-Assisted SWE expectation, and (d) whether EU / APAC postings begin disclosing salary ranges. -->
