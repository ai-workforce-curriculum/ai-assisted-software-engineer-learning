# 03 — Data Disclosure to Model Providers

Every brief you send to a hosted coding agent, every file the agent reads on its way to answering, every test log it captures — all of it leaves your machine and lands on a provider's infrastructure. "Which content from this repo is enterprise-safe to brief?" is a question you have to answer *before* the first session, not after an incident.

## Why this matters

Chapter 02 keeps secret-shaped files out of the agent's context. This chapter addresses the content that *isn't* a secret but is still sensitive: customer PII, pre-release product details, legal-privileged correspondence, proprietary algorithms, source code you are contractually forbidden to disclose. None of these will trip a `gitleaks` rule. All of them are routinely included in agent sessions by default.

The agent does not know what is enterprise-safe. The provider does not know what is enterprise-safe. Only you know. If you do not know either, stop and find out before briefing anything.

## What "the agent uploads" actually means

When you hand a brief to a hosted coding agent, several things are transmitted to the model provider across the session:

- **The brief text** — every word you typed, including any context you pasted in by hand.
- **Files the agent reads** — explicitly via `Read`, implicitly via directory walks, indirectly via `grep` results that include surrounding context. The agent often reads more than it shows in its UI summary.
- **Command output** — test logs, stack traces, `git log`, `git diff`, anything captured from a shell invocation.
- **Tool metadata** — some harnesses send the current working directory, user name, OS, model-eligible environment hints.
- **The model's own outputs** — which become the next-turn input and are logged with the rest.

All of this is in the provider's hands once transmitted. Where it goes after that depends on the provider, the plan, and the clauses in the plan's data-use policy.

## The three questions to answer per provider

For every coding-agent harness you use, answer these three before the first session on a new repo:

1. **Does the provider train on my data?** The split is usually tier-based: consumer / free / personal tiers often grant the provider a license to train on your inputs; business / enterprise / API tiers usually do not. The clause lives in the data-usage policy for your specific plan, not in a marketing blurb.
2. **How long does the provider retain my data?** Retention defaults are typically 30 days for operational use (abuse detection, debugging). Enterprise plans often support zero-retention or customer-managed retention windows.
3. **Who has access to my data inside the provider, and under what circumstances?** Usually: automated abuse systems always; humans only on a documented trigger (customer support ticket, trust-and-safety review); legal access under subpoena.

Answers to these three dictate what content is safe to include in an agent session. Record them per-provider, per-plan, and date-stamp them — these change.

## Pointers to the primary sources

The policies move frequently; always check the current page rather than quoting what you remember. Below are the canonical entry points. Each author should verify before citing:

- **Anthropic / Claude Code.** Commercial terms and usage policy at <https://www.anthropic.com/legal>. Claude Code docs include the data-usage posture at <https://docs.claude.com/en/docs/claude-code/>. <!-- needs-research: cite the specific Claude Code data-usage subpage and the current wording on training opt-out; URL paths under docs.claude.com change frequently -->
- **GitHub Copilot.** Trust Center entry at <https://github.com/trust-center>. Business and Enterprise plans are documented to not train on customer code. <!-- needs-research: confirm the current URL for Copilot Business / Enterprise data-handling policy and the specific "we do not train on code" clause -->
- **OpenAI (including Codex CLI on the OpenAI API).** Enterprise privacy at <https://openai.com/enterprise-privacy>. API inputs are not used for training by default. <!-- needs-research: confirm current enterprise-privacy and API-data-usage URLs and the training-opt-out defaults for free vs. paid API -->
- **Cursor.** Privacy page at <https://cursor.com/privacy>. "Privacy Mode" is their equivalent of training opt-out. <!-- needs-research: confirm Privacy Mode is still the current name and what it covers -->
- **Aider.** Aider itself is a client; the data-use terms belong to whichever model API you point it at. Docs at <https://aider.chat>. <!-- needs-research: confirm Aider's documented privacy guidance -->

The *pattern* across providers is consistent even if the specifics shift:

- Consumer / free tiers: likely trained on, usually 30-day retention.
- Business / enterprise tiers: contractually no training, often configurable retention.
- Self-hosted / sovereign-cloud routing: covered by the DPA with the cloud provider (Azure OpenAI, AWS Bedrock), not the model vendor directly.

If a specific clause is uncertain, write a `<!-- needs-research: ... -->` into your decision record and *do not* send the content until someone has read the current policy end-to-end.

## Enterprise-safe vs. not-enterprise-safe content

Independent of provider tier, some content classes are unsafe to brief against any third-party hosted agent:

| Content class | Why it does not go to a third-party agent |
|---|---|
| Production secrets / long-lived credentials | Covered by chapter 02; provider log retention makes rotation mandatory on any contact. |
| Customer PII (names, emails, SSNs, health data, payment data) | Your privacy agreements with your customers likely forbid disclosure to subprocessors you did not list. |
| HIPAA PHI | Requires a Business Associate Agreement (BAA); absent one, do not brief the data. |
| Classified / ITAR / EAR controlled material | Statutory restrictions on where and to whom the data may be processed. Chapter 07. |
| Attorney-client privileged correspondence | Disclosure to a third party may waive privilege. |
| Pre-release M&A or financial material | Regulatory and contractual constraints on dissemination. |
| Pre-release product details under NDA | Depending on NDA language, may be a contract breach. |
| Customer source code under a "no AI training" contract | Even if your plan doesn't train, scanners and vendor employees may still view under the retention window. |

The default posture is *inclusive* by content class, not by provider tier: if any of the above is present in a repo, the provider tier alone does not make it safe to brief.

## The onboarding question, not the afterthought

Before the first agent session on an unfamiliar repo, run through this short checklist:

1. **Which harness am I using, and which plan is it on?** Named vendor, named tier.
2. **What is the current data-use clause for that tier?** Pull the actual link; do not quote from memory.
3. **What classes of content are in this repo?** Walk the subdirectories, name the sensitive ones out loud.
4. **Does the intersection of (2) and (3) have any red cells?** If yes, either (a) move the sensitive classes out of the agent's reachable scope (chapter 01, chapter 02), (b) switch to a harness whose data-use clause covers them (chapter 07), or (c) do the task by hand.

Treat this as a one-time setup cost per repo, same shape as reading the README. It takes ten minutes and prevents the entire class of "we didn't realize the agent saw that" incidents.

## A practical pattern: the content-scope label

For repos that mix content classes (a service that handles both public API traffic *and* a sensitive internal data flow), a lightweight pattern:

- Label directories with their content class, in a `CONTENT_SCOPE.md` at the repo root or inline in `CLAUDE.md`:
  - `src/public_api/` — public, safe to brief.
  - `migrations/` — schema only, safe to brief.
  - `tools/pii_export/` — contains PII handling logic. Do not brief without redaction.
- Add the sensitive directories to the per-tool ignore file (chapter 02).
- Reference the label in every brief: "Only touch files under `src/public_api/`."

The label is both a reader-facing comment and a reviewable rule. Chapter 08 formalizes it as a section of the per-repo agent-security contract.

## When the policy says "no third-party hosted agents at all"

Some regulated environments and some customer contracts simply forbid third-party model hosting, full stop. In those cases, brief hygiene is not enough; you need either:

- A self-hosted model behind your network boundary, driven by a local agent client (Aider against a local Ollama / vLLM / llama.cpp endpoint is a common shape). <!-- needs-research: confirm current canonical names and URLs for self-hosted inference stacks -->
- A sovereign-cloud routing that keeps data inside the enclave (Azure OpenAI in a government cloud, AWS Bedrock in GovCloud).

Chapter 07 goes deeper into both. The decision this chapter demands is earlier: notice that you are in the "no third-party hosted agent" regime *before* the first session, and route accordingly.

## Summary

- Every brief and every file the agent reads is transmitted to the model provider. "The agent uploads" includes files you did not show the agent explicitly.
- Answer three questions per provider-plan: does it train on your data, how long is it retained, who has access and when. Document the answers.
- Provider-tier policy and content class are independent gates. Some content (PII, PHI, classified, M&A, customer source under no-AI contracts) stays out of third-party hosted sessions regardless of tier.
- Run the onboarding checklist — harness + tier + data-use clause + content classes — before the first session on a new repo.
- When the policy says no third-party hosting at all, do not try to make it work with brief hygiene. Switch to self-hosted or sovereign cloud, covered in chapter 07.
