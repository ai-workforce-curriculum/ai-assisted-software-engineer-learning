# 07 — Regulated and Air-Gapped Environments

Most of this module assumes the default working posture: a hosted coding agent against a repo on your laptop, with brief hygiene and scanner gates taking most of the load. That assumption flips in regulated or cleared environments. Here the default is "nothing leaves the enclave," and every exception is a reviewable, auditable action. This chapter is for readers who may land in one of those roles and need to recognise what changes.

## Why this matters

Job postings in defense consulting, regulated health plans, investment banking, and government consulting — the Booz Allen, Elevance Health, Barclays, and CGI archetypes named in the module objectives — routinely require that software be built under compliance regimes that forbid sending certain classes of data to third-party model providers. Your workflow has to change before the first brief, not after a disclosure incident.

The failure mode here is silent: a hosted agent happily reads the file and answers the brief; the policy violation is on the cover sheet of the compliance review, not anywhere in the agent's output.

## The posture shift

Outside a regulated environment: "I can brief a hosted agent if I keep secrets out and respect the data-use policy" (chapters 02 and 03). The default is permissive; exceptions are what you call out.

Inside a regulated environment: "Nothing leaves the enclave." The default is forbidden; every exception is pre-approved, routed through a covered provider, and audited.

Treat the enclave — be it an air-gapped workstation, a secure cloud tenant, a FedRAMP-authorized service boundary — as the blast-radius boundary (chapter 01). Everything outside it is "the public internet" as far as the compliance team is concerned.

## The four regimes

Four regimes that an AI-Assisted SWE might encounter in industry, each with its own constraints on which model hosts, which routing, and which data are allowed. The specifics move with policy updates; author your decisions against the current compliance matrix, not against this chapter's snapshot.

### 1. US federal / FedRAMP and DoD impact levels

Federal civilian agencies work under the FedRAMP program (<https://www.fedramp.gov>) at authorization levels Low, Moderate, and High. DoD workloads add further Impact Levels (IL2, IL4, IL5, IL6) where IL5 handles controlled unclassified information (CUI) with a higher sensitivity tier and IL6 handles classified. <!-- needs-research: confirm current FedRAMP levels and DoD IL definitions URLs -->

Model-hosting implications:

- Azure OpenAI is offered in both the commercial cloud and Azure Government; the two tenants are separate authorization boundaries. Azure Government is the one that holds the federal authorizations. <!-- needs-research: confirm current Azure OpenAI Government availability and authorization levels; this moves quarterly -->
- AWS Bedrock is similarly offered in commercial and GovCloud regions. <!-- needs-research: confirm current Bedrock GovCloud model availability -->
- Anthropic exposes Claude via Amazon Bedrock and Google Vertex; both may be available in restricted-tier form depending on the cloud. <!-- needs-research: confirm current Anthropic availability in GovCloud / IL-tagged regions -->

Use `<!-- needs-research: ... -->` liberally when citing a specific service's ATO status for a specific tier. The authorizations move and lagging data is worse than no data.

### 2. CMMC 2.0 for defense contractors

CMMC 2.0 (<https://dodcio.defense.gov/CMMC/>) is the DoD's framework for defense contractors handling CUI. <!-- needs-research: confirm the current canonical CMMC 2.0 URL and the Level 2 / Level 3 requirements summary --> The practical implication for an AI-Assisted SWE working under a CMMC Level 2 scope: CUI cannot be processed on infrastructure that is not itself inside the CMMC boundary. That includes model inference. A hosted model vendor without the right attestation cannot process CUI, regardless of marketing claims.

### 3. HIPAA for health data

HIPAA (<https://www.hhs.gov/hipaa/>) requires a Business Associate Agreement (BAA) between the covered entity and any subprocessor that handles PHI. A hosted model provider is a subprocessor as soon as PHI enters a prompt. Without a BAA, the processing is non-compliant.

Most major model vendors offer BAAs for enterprise tiers. Which tier, for which workload, under which conditions, is the question — not a general "they offer HIPAA." <!-- needs-research: confirm current BAA availability from Anthropic, OpenAI, Azure OpenAI, and AWS Bedrock -->

### 4. Export-controlled (ITAR / EAR) code

ITAR (<https://www.pmddtc.state.gov/>) and EAR (<https://www.bis.doc.gov/>) regulate the export of defense articles and dual-use technology. <!-- needs-research: confirm the canonical ITAR (State Department) and EAR (BIS / Commerce) URLs --> Code implementing certain defense capabilities is a controlled technical data; sending it to a hosted model provider outside the approved jurisdiction can be a direct export violation.

The practical answers for ITAR/EAR work tend to be the same as for classified: self-hosted models, no outbound network from the dev enclave, every tool whose vendor is not US-domiciled is suspect.

## What practically changes in your workflow

### Air-gapped / disconnected sandbox

The agent runs against a locally hosted model (self-hosted Llama or Mistral derivatives, or a vendor's on-prem offering) with no outbound network from the dev environment. Chapter 01's network scope is the knob here: the enclave firewall drops every outbound flow except to internal mirrors.

Operational implications:

- All package installs come from an internal registry mirror (JFrog Artifactory, Sonatype Nexus, a private PyPI). No direct `pip install` from PyPI, no `npm install` from the public registry.
- The agent's web-fetch tool is disabled or restricted to an internal allowlist.
- Documentation the agent would otherwise fetch (RFCs, vendor docs) is mirrored internally or available only through authorized review.
- Model routing is fixed to the internal inference endpoint; attempts to point the client at a public endpoint are audited and alerted.

Common self-hosted stacks at the time of writing include [Ollama](https://ollama.com), [llama.cpp](https://github.com/ggerganov/llama.cpp), and [vLLM](https://github.com/vllm-project/vllm). <!-- needs-research: confirm current canonical URLs and whether any of these have published guidance for regulated-environment deployment -->

Model quality on self-hosted stacks is improving but still typically trails frontier hosted models. Factor that into decomposition: a session with a smaller self-hosted model may need smaller tasks (mod-005 is relevant here).

### Model routing restricted

The agent can reach the internet but must use a specific covered endpoint:

- Azure OpenAI in a government region, with the client endpoint pinned in agent configuration.
- AWS Bedrock in GovCloud, with IAM policies that permit only the approved model IDs.
- A vendor's dedicated enterprise instance with a documented data-residency commitment.

The agent configuration — endpoint URL, model ID, authentication method — is itself a reviewable artifact. Attempts to override it (edit `~/.config/your-agent/`, pass `--base-url` on the CLI) should be logged by the agent harness and alerted.

### Data-use policy forbids certain context

Even with a covered model and a compliant endpoint, specific data classes may still not enter a prompt. This is where chapter 02's redaction hooks and chapter 06's scanner gates do double duty:

- A harness `PreToolUse` hook that rejects any prompt containing a pattern matching a classified file marker, PII schema, or CUI banner.
- A `.claudeignore` / content-exclusion file that excludes every directory holding a restricted data class.
- A policy section in `CLAUDE.md` naming the classes explicitly, so the agent surfaces them in briefs rather than silently ignoring.

The brief-side discipline from mod-002 applies: Constraints must name the classes that are off-limits for this task, not just the files.

## The audit angle

Regulated environments care about auditability as much as about confidentiality. Three questions worth answering before you adopt an agent in one:

- **Where are session transcripts stored, and for how long?** The agent's session logs contain the brief, the files it read, the commands it ran. If those logs sit outside the enclave, you have created a channel that bypasses every other control.
- **Can a compliance reviewer reconstruct what the agent did and why?** "Reasonable" is subjective; "reviewable" is objective. Prefer tools whose logs are machine-readable and complete.
- **Who can delete or alter session logs?** Audit integrity requires that a careless developer cannot unintentionally remove evidence of a compliance event.

For some harnesses these questions have clear answers; for others the answers are "not documented, ask the vendor." Assume the second until proven otherwise.

## When you are not formally regulated but mimic the posture

Banks, healthtech companies, legal practices, and critical-infrastructure operators often adopt regulated-like postures without being subject to the specific statute. If your team's data-handling policy reads like a compliance regime even though no statute names you, the same postures apply:

- Treat every third-party model host as a subprocessor that requires a DPA review before use.
- Keep sensitive data classes out of agent prompts using the chapter 02 and chapter 06 stack.
- Prefer customer-managed routing (Azure OpenAI, AWS Bedrock) over direct vendor routing when the cloud provider is already a trusted subprocessor.
- Write the posture down in the per-repo agent-security contract (chapter 08) so it is reviewed and inherited across the team.

The threshold question is not "is a statute written?" but "would the next incident lead a reasonable auditor to find us negligent?" If yes, operate as regulated.

## What this means for you

If you are landing in a regulated or restricted role: your first week should include reading the compliance policy the team operates under, mapping each clause to a chapter in this module, and confirming the specific agent configuration (endpoint, model, data retention) is approved. Do not assume the previous developer got it right; verify.

If you are not in such a role today but might be: the postures above are not harder than the default-case ones; they are stricter. If you can operate the default case fluently, moving to a regulated posture is mostly about adding gates and switching the model endpoint, not changing the way you think.

## Summary

- In regulated or cleared environments the default is "nothing leaves the enclave." Hosted agents are the exception, pre-approved and audited; self-hosted or sovereign-cloud routing is the norm.
- Four regimes to know about: FedRAMP / DoD impact levels, CMMC 2.0, HIPAA, ITAR/EAR. Each constrains which model hosts and which data can combine, and each moves on its own schedule.
- Air-gapped sandboxes change your network scope first: internal registry mirrors, internal docs, restricted or disabled web-fetch.
- Model routing is pinned to a covered endpoint; the pinning is itself a reviewable artifact.
- Scanner and ignore stacks from chapters 02 and 06 do double duty enforcing data-class restrictions.
- Audit integrity matters as much as confidentiality: know where session logs live and who can touch them.
- When operating "regulated-like" without a specific statute, apply the same postures. The threshold is "would an auditor find us negligent?", not "are we named?"
