# Resources for mod-007 — Secure Use of Coding Agents

Citable primary sources for the topics this module covers. Official docs first; blog posts only when they are the canonical statement of a pattern. Policies and URLs in this space move frequently — verify each link against the current page before citing it in a real review.

## OWASP and standards bodies

- **OWASP Top 10 for Large Language Model Applications.** OWASP GenAI Security Project. <https://genai.owasp.org/llm-top-10/> <!-- needs-research: confirm the current version number (expected 2025) and that the numeric codes referenced in chapter 05 (LLM01 prompt injection, LLM03 supply chain, LLM05 improper output handling, and the current category for data poisoning) match the live list -->
- **OWASP Agentic AI Threat Model / Agentic Security Initiative.** Under the GenAI Security Project umbrella. <https://genai.owasp.org/> — follow the agent-focused project links. <!-- needs-research: confirm current project page and canonical document name -->
- **NIST AI Risk Management Framework (AI RMF 1.0).** <https://www.nist.gov/itl/ai-risk-management-framework> — GOVERN / MAP / MEASURE / MANAGE structure, applicable to using (not building) generative AI. <!-- needs-research: confirm the canonical hub URL and the link to the AI RMF 1.0 PDF -->
- **NIST AI 600-1 — Generative AI Profile.** July 2024 companion to the AI RMF. <https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf> <!-- needs-research: confirm the canonical NVLPubs URL and current revision date -->
- **CISA + UK NCSC — Guidelines for Secure AI System Development.** <https://www.cisa.gov/resources-tools/resources/guidelines-secure-ai-system-development> and the NCSC mirror at <https://www.ncsc.gov.uk/collection/guidelines-secure-ai-system-development>. <!-- needs-research: confirm both URLs still resolve to the same November 2023 document -->

## Provider data-use and permission docs

Verify each page against the version your plan is on; the specific clauses that matter (training on customer data, retention, BAA availability) move between revisions.

- **Anthropic — Claude Code.** <https://docs.claude.com/en/docs/claude-code/> for permissions, settings, hooks, and data handling. Commercial terms at <https://www.anthropic.com/legal>. <!-- needs-research: confirm the current Claude Code data-usage sub-page URL and the specific "we do not train on commercial customer data by default" clause location -->
- **GitHub Copilot and Copilot Coding Agent.** Trust Center entry at <https://github.com/trust-center>. Copilot business/enterprise data handling and the coding-agent product docs at <https://docs.github.com/en/copilot>. <!-- needs-research: confirm current URLs for Copilot Business / Enterprise data-handling policy and Copilot coding agent concept page -->
- **OpenAI — Enterprise Privacy and API data usage.** <https://openai.com/enterprise-privacy> and API data usage policy linked from the API docs. <!-- needs-research: confirm both URLs still resolve to canonical content on current data-use defaults (business vs. free, API vs. ChatGPT) -->
- **OpenAI — Codex CLI.** <https://github.com/openai/codex> for the open-source client; data-use follows whichever API endpoint the client is configured against. <!-- needs-research: confirm a canonical OpenAI product page for Codex CLI if one exists -->
- **Cursor.** Privacy policy at <https://cursor.com/privacy>. Enterprise and Privacy Mode documentation reachable from the main site. <!-- needs-research: confirm Privacy Mode is still the current name and verify its exact data-use clause -->
- **Aider.** <https://aider.chat> — data-use pointers; the runtime privacy posture is whichever model API you configure the client to use. <!-- needs-research: confirm the canonical Aider privacy page URL -->

## Secret and dependency scanners

- **pre-commit framework.** <https://pre-commit.com> — meta-framework for wiring the hooks below into `git commit`.
- **gitleaks.** <https://github.com/gitleaks/gitleaks> — Go-based secret scanner, works on the working tree and git history.
- **TruffleHog.** <https://github.com/trufflesecurity/trufflehog> — secret scanner with live-verification for some credential types.
- **detect-secrets.** <https://github.com/Yelp/detect-secrets> — Python scanner with baseline-file support for suppressing known-safe entries.
- **git-secrets.** <https://github.com/awslabs/git-secrets> — AWS Labs scanner, narrowly scoped to AWS-key and other common patterns.
- **GitHub secret scanning + push protection.** <https://docs.github.com/en/code-security/secret-scanning> — platform-managed scanning with upstream push-time rejection. <!-- needs-research: confirm current canonical docs URL -->
- **Semgrep.** <https://semgrep.dev> — SAST / policy-as-code engine with named rulesets (`p/python`, `p/javascript`, `p/secrets`).
- **Snyk.** <https://docs.snyk.io> — SCA / SAST / IaC platform; Snyk Code and Snyk Open Source are the most relevant CLIs here. <!-- needs-research: confirm current product-page URLs for Snyk Code and Snyk Open Source -->
- **Trivy.** <https://github.com/aquasecurity/trivy> — Aqua Security scanner for vulnerabilities, misconfigurations, and secrets in images, filesystems, and dependencies.
- **OSV-Scanner.** <https://github.com/google/osv-scanner> — Google-maintained scanner against the OSV vulnerability database.
- **Dependabot.** <https://docs.github.com/en/code-security/dependabot> — GitHub-managed dependency version alerts and PRs. <!-- needs-research: confirm current canonical docs URL -->

## Regulated and air-gapped references

- **FedRAMP.** <https://www.fedramp.gov> — authorization levels (Low, Moderate, High) and the service marketplace. <!-- needs-research: confirm the marketplace URL for cross-referencing specific model-hosting ATOs -->
- **DoD Cloud Computing Security Requirements Guide (SRG) — Impact Levels (IL2/IL4/IL5/IL6).** DISA resource; URL moves between DoD domains. <!-- needs-research: cite the current canonical URL for the SRG and the impact-level definitions page -->
- **CMMC 2.0.** <https://dodcio.defense.gov/CMMC/> — DoD framework for defense-contractor handling of CUI. <!-- needs-research: confirm current canonical URL and the Level 2 / Level 3 practice list -->
- **HIPAA.** <https://www.hhs.gov/hipaa/> — Office for Civil Rights hub; Business Associate Agreement guidance linked from the main page.
- **ITAR.** <https://www.pmddtc.state.gov/> — US State Department Directorate of Defense Trade Controls.
- **EAR.** <https://www.bis.doc.gov/> — US Commerce Department Bureau of Industry and Security.
- **Azure OpenAI in Azure Government.** <https://learn.microsoft.com/en-us/azure/azure-government/documentation-government-cognitiveservices> — covered-cloud posture; specific model availability moves. <!-- needs-research: confirm current URL and the list of models available in Azure Government vs. commercial -->
- **AWS Bedrock in GovCloud.** <https://docs.aws.amazon.com/bedrock/> and the AWS GovCloud region-availability tables. <!-- needs-research: confirm current Bedrock GovCloud model-availability URL -->
- **Self-hosted inference stacks** for air-gapped environments: [Ollama](https://ollama.com), [llama.cpp](https://github.com/ggerganov/llama.cpp), [vLLM](https://github.com/vllm-project/vllm). None is a compliance-authorized product on its own; they are building blocks for a privately-deployed inference tier.

## Prompt injection and insecure-output-handling research

- **Simon Willison — prompt injection tag.** <https://simonwillison.net/tags/prompt-injection/> — long-running blog that remains the canonical plain-English write-up of each wave of prompt-injection research. <!-- needs-research: confirm the tag URL is still canonical; the blog's tag paths occasionally shift -->
- **NIST AI 100-2 — Adversarial Machine Learning Taxonomy.** <https://doi.org/10.6028/NIST.AI.100-2e2025> — formal taxonomy including prompt injection and other agent-era attack classes. <!-- needs-research: confirm the current NIST DOI and that the 2025 revision is the latest -->
- **Vendor guidance on prompt-injection mitigation.** Anthropic, OpenAI, and Google each publish guidance under their respective trust/safety documentation hubs. <!-- needs-research: cite one canonical URL per vendor once confirmed -->

## Other modules in this track

- [mod-001 — A First Task with a Coding Agent](../mod-001-a-first-task-with-a-coding-agent/) — the brief / run / review / correct task cycle this module's postures protect.
- [mod-003 — Reviewing AI-Generated Code](../mod-003-reviewing-ai-generated-code/) — the correctness review this module complements with a security-posture review.
- [mod-004 — Repository-Level Context](../mod-004-repository-level-context/) — `CLAUDE.md`, hooks, skills, and slash commands; the context-as-code layer where this module's contract lives.
- [mod-008 — The Keyboard-Back Judgment](../mod-008-the-keyboard-back-judgment/) — the wider decision rubric that this module's caution patterns feed into.

<!-- needs-research: once the curriculum-wide freshness scan runs, re-verify every URL above resolves to canonical content. Scanner tool rev tags, provider policy URLs, and government compliance URLs are the highest-churn entries. -->
