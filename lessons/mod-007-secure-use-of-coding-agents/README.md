# Module 007: Secure Use of Coding Agents

> **Role:** AI-Assisted Software Engineer · **Level:** L20 · **Estimated effort:** ~12 hours

Secrets, permissions, and blast radius. Mod-003 reviews the diff for correctness; this module reviews the *setup* and the *context* — the harness the agent runs in, the files it can reach, the places data goes, the gates that catch an unsafe commit before it lands. It sits between mod-006 (running multiple agents, which multiplies all of these concerns) and mod-008 (the keyboard-back judgment, which this module informs).

## Learning objectives

By the end of this module you will be able to:

- Enumerate what a coding agent in your harness can actually touch — read, write, shell, network, and tool scopes — and diagram the blast radius before starting the first task.
- Keep secrets out of the agent's sandbox with a four-layer defense: `.gitignore`, per-tool ignore files, pre-session secret scanners, and read-only mounts with redaction hooks.
- Reason about data disclosure to third-party model providers: what the agent uploads, what the provider logs, which content is enterprise-safe to brief and which is not.
- Scope permissions per task, not per session: least-privilege tool whitelists, deny-by-default shell commands, confirm-before-mutating-remote-state posture.
- Recognise the OWASP LLM Top 10 patterns inside the AI-assisted workflow — prompt injection via files and dependencies, insecure output handling, supply-chain risk, data poisoning of in-repo context files — and route each to its defense.
- Use secret, dependency, and vulnerability scanners as *agent gates* rather than post-hoc audits by wiring them into pre-commit and harness hooks.
- Handle the regulated and cleared cases: what changes when the sandbox is air-gapped, when model routing is restricted, and when data-use policy forbids certain context.
- Write a per-repo agent-security contract that captures the posture in a form reviewable, enforceable, and inheritable by every future session.

## Chapters

Read in order. Each takes 15–30 minutes.

1. [**01 — The Coding Agent Blast Radius**](01-the-coding-agent-blast-radius.md) — the five scopes (read, write, shell, network, tool), how to fill in the table for your harness, and the setup posture for a first task in an unfamiliar repo.
2. [**02 — Keeping Secrets Out of the Sandbox**](02-keeping-secrets-out-of-the-sandbox.md) — the four-layer defense against the "the agent uploaded my `.env`" incident, with the specific ignore-file and scanner patterns to put in place.
3. [**03 — Data Disclosure to Model Providers**](03-data-disclosure-to-model-providers.md) — what the agent really transmits, the three questions to answer per provider plan, and which content classes should never land in a third-party hosted session.
4. [**04 — Least Privilege, Per Task**](04-least-privilege-per-task.md) — tool / shell / remote-state permission scopes, the deny-by-default posture, and the non-negotiable confirm-before-mutating-remote-state rule.
5. [**05 — OWASP LLM Top 10 in the Agent Loop**](05-owasp-llm-top-10-in-the-agent-loop.md) — the four categories that map directly onto the coding-agent workflow, with a cross-walk to the defense each one gets.
6. [**06 — Scanners as Agent Gates, Not Post-Hoc Audits**](06-scanners-as-agent-gates.md) — pushing secret, SAST, and SCA scanners left into pre-commit and harness hooks so the agent cannot ship an unsafe diff.
7. [**07 — Regulated and Air-Gapped Environments**](07-regulated-and-airgapped-environments.md) — FedRAMP, CMMC, HIPAA, and ITAR/EAR wedges; what changes when the enclave is the blast-radius boundary and model routing is pinned.
8. [**08 — The Per-Repo Agent-Security Contract**](08-the-per-repo-agent-security-contract.md) — the six-section written artifact that captures the posture for one repo and keeps it alive across sessions and developers.

## Exercises

Do them in order. Each builds on the artifacts from the previous one.

- [**Exercise 01 — Blast Radius Map**](exercises/exercise-01-exercise-01-blast-radius-map.md) — fill in the five-scope table for your actual harness and prove it empirically with a few test-the-bounds prompts. ~90–120 minutes.
- [**Exercise 02 — Secret Hygiene Gate**](exercises/exercise-02-exercise-02-secret-hygiene-gate.md) — stand up a real pre-commit secret scanner, plant a dummy credential, watch the hook reject your commit and then your agent's. ~2 hours.
- [**Exercise 03 — OWASP LLM Top 10 Pattern Spot**](exercises/exercise-03-exercise-03-owasp-llm-top10-pattern-spot.md) — read four seeded snippets, name the OWASP pattern each one exemplifies, and map each to its defense. 2–3 hours.

## Resources

- [`resources.md`](resources.md) — primary sources for OWASP, NIST, CISA/NCSC, provider data-use and permission docs, secret / SCA / SAST scanners, and regulated-environment references.

## Before you move on

- Complete all three exercises. Keep your `blast-radius.md`, your scanner write-up, and your `ANSWERS.md` — you will reference them when drafting the per-repo contract in chapter 08 and again in mod-008 (the keyboard-back judgment).
- If you operate in a regulated environment, read chapter 07 against your current compliance matrix before you touch a hosted agent against production code.
- Return to [`CURRICULUM.md`](../../CURRICULUM.md) for the next module.
