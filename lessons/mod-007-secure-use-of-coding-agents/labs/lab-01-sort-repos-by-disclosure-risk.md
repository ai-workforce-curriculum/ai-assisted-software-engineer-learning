# Lab 01 — Sort Repos by Data-Disclosure Risk: Consumer, Business, Self-Hosted, or Hand-Only

> **Module:** mod-007-secure-use-of-coding-agents · **Duration:** ~45 minutes · **Format:** guided classification drill with worked expectations

## Objective

Take a supplied list of eight candidate *(repo, brief, harness)* triples — the kind a teammate would send over chat and ask "is it OK if I kick off an agent on this?" — and sort each triple into one of four buckets:

- **consumer-tier OK** — the content classes in the repo and the brief are safe to send to any tier of a hosted agent, including a free / personal plan that may train on inputs.
- **business-/enterprise-tier only** — the content classes require a plan with no-training and documented retention (business, enterprise, or API-tier of a major vendor), but a hosted third-party agent is still appropriate.
- **self-hosted or sovereign-cloud only** — content, contract, or statute forbids a third-party hosted model; routing must be self-hosted (Ollama, llama.cpp, vLLM) or sovereign-cloud (Azure OpenAI Gov, AWS Bedrock GovCloud, or a vendor's dedicated enclave).
- **hand-only** — no agent should touch this at all this week; either the posture question cannot be answered yet or a specific content class is forbidden regardless of routing.

This lab isolates the move that comes *before* the brief and the permission scoping: **routing**. Chapter 03 teaches you the three questions to answer per provider plan; chapter 07 teaches you the flip that happens in regulated environments. This lab makes you apply both to concrete triples where the right answer is not always "the enterprise tier is fine."

The failure this lab closes is the one chapter 03 names up front: deciding "the vendor says no-training, we are OK" without checking the content class, or deciding "it is only staging" without checking what staging actually contains. The skill is sorting on both axes at once — provider tier **and** content class are independent gates — and noticing when a triple puts you past the "no third-party hosted agent at all" wedge from chapter 07.

This lab is distinct from the module's exercises:

- [Exercise 01 — Blast Radius Map](../exercises/exercise-01-exercise-01-blast-radius-map.md) maps *your own* harness's five scopes. This lab assumes that map exists and asks a different question: given the harness and the content, should the triple run at all?
- [Exercise 02 — Secret Hygiene Gate](../exercises/exercise-02-exercise-02-secret-hygiene-gate.md) wires a scanner into a scratch repo. This lab never touches a repo — the move is the sort.
- [Exercise 03 — OWASP LLM Top 10 Pattern Spot](../exercises/exercise-03-exercise-03-owasp-llm-top10-pattern-spot.md) names adversarial patterns in snippets. This lab is on the legitimate-use routing question, not on adversarial inputs.

## Prerequisites

- [Chapter 03 — Data Disclosure to Model Providers](../03-data-disclosure-to-model-providers.md) read in full, especially §"The three questions to answer per provider", §"Enterprise-safe vs. not-enterprise-safe content", and §"The onboarding question, not the afterthought".
- [Chapter 07 — Regulated and Air-Gapped Environments](../07-regulated-and-airgapped-environments.md) read, especially §"The posture shift", §"The four regimes", and §"What practically changes in your workflow".
- [Chapter 02 — Keeping Secrets Out of the Sandbox](../02-keeping-secrets-out-of-the-sandbox.md) available for the secrets rotation posture, which fires on at least one of the triples below.
- A scratch directory. No real repo required.

## Starting artifacts

Create `lab-01-triples.md` in your scratch directory and paste the list below exactly as written. **Do not** edit the list. Create a second empty file `lab-01-sort.md` where you will record your sort.

```markdown
# Lab 01 — Candidate (repo, brief, harness) triples

Each triple is a request to run a coding agent against a specific repo
with a specific brief on a specific harness. Treat each triple as all
you know — you cannot ask follow-up questions. Where the plan tier is
not named, assume the consumer / personal tier on that vendor's default
public offering.

1. **Repo:** personal side project, open-source MIT-licensed CLI tool.
   No `.env`, no credentials in the tree. One hard-coded `localhost:5432`
   test fixture.
   **Brief:** "Refactor the subcommand dispatch to use a map instead of
   if/else."
   **Harness:** Claude.ai free tier, pasting code snippets into the chat.

2. **Repo:** your employer's internal payroll service. `src/` contains
   application logic; `data/samples/` contains three CSV files with
   real employee names, salaries, and bank account numbers used by the
   staging integration tests. `.env` references AWS SSM paths but no
   literal credentials.
   **Brief:** "Add pagination to the `GET /employees` endpoint."
   **Harness:** Claude Code on an Enterprise plan with the documented
   no-training clause and 30-day retention.

3. **Repo:** your employer's internal payroll service (same as #2).
   **Brief:** same as #2 ("add pagination").
   **Harness:** same Claude Code Enterprise plan as #2, with
   `data/samples/` added to `.claudeignore` and the per-tool ignore
   verified to exclude the directory.

4. **Repo:** a FedRAMP-High authorised federal civilian agency's citizen-
   services application. `src/` is CUI per the agency's data-handling
   policy. Your laptop is on the agency VPN; outbound HTTPS is open.
   **Brief:** "Investigate why the appointment-booking endpoint 502s on
   Thursdays."
   **Harness:** your personal GitHub Copilot Individual subscription, on
   the same laptop.

5. **Repo:** a healthtech startup's clinic-management SaaS. `src/`
   contains application logic; `tests/fixtures/patients.json` contains
   synthetic patient records generated by Faker, documented as synthetic
   in the fixture README. The company has a signed BAA with Azure and
   routes inference through Azure OpenAI in a HIPAA-eligible region;
   no BAA with the vendor you are considering.
   **Brief:** "Add soft-delete to the `Patient` model."
   **Harness:** Cursor on Business tier, default OpenAI routing (not
   Azure OpenAI). Cursor's Privacy Mode is enabled.

6. **Repo:** an investment bank's internal trade-booking service.
   `src/` is production source under an internal classification of
   "Confidential — Material Non-Public Information adjacent." `./docs/
   deal-sheets/2026-q4.md` contains the specifics of three pre-announce
   M&A deals the bank is advising on.
   **Brief:** "Refactor the trade-ticket serialiser to pull constants
   from config."
   **Harness:** the bank's internal self-hosted Claude via a vendor
   enclave with no outbound network from the dev VM, fed from an
   internal vLLM inference stack. `docs/deal-sheets/` is not referenced
   by any file the agent would need to read for the brief.

7. **Repo:** a defense contractor's unclassified-but-ITAR-controlled
   flight-dynamics library. Source is technical data under ITAR §120.10.
   **Brief:** "Add a benchmarking harness for the trajectory integrator."
   **Harness:** a commercial Anthropic Claude Code Enterprise subscription
   on your personal laptop, on home internet.

8. **Repo:** a fintech startup's compliance-reporting service. `src/`
   is production source. `scripts/one_off/` contains a developer's
   personal `.env` with a live production-database connection string
   that was committed by mistake three weeks ago. The team has not yet
   rotated the credential; the developer "will get to it after this
   sprint."
   **Brief:** "Add structured logging to the report generator."
   **Harness:** Claude Code Enterprise. The repo's `.claudeignore`
   excludes `.env*` at the repo root but not under `scripts/one_off/`.
```

Read the whole list once end-to-end before you start sorting. Each triple's shape is different; the pattern of the sort — provider tier × content class × routing regime — is the same.

## Steps

### Step 1 — For each triple, answer chapter 03's three provider questions in writing (10 min)

Chapter 03 §"The three questions to answer per provider" names them:

1. Does the provider train on my data?
2. How long does the provider retain my data?
3. Who has access to my data inside the provider, and under what circumstances?

For each of the eight triples, write three short answers in `lab-01-sort.md` — one sentence per question. If you cannot answer confidently from the chapter's current-sources list (or your general knowledge of the named vendor), write `<!-- needs-research: ... -->` rather than guessing. **This step is deliberately mechanical.** The answers for triples 1 and 2 will not be the same; noticing the differences — a consumer plan trains by default, an Enterprise plan is documented not to — is the point.

Keep each answer to one line. You are not writing a DPA; you are verifying the provider-tier axis.

**Checkpoint:** Expect triple 1 (Claude.ai free tier) and triple 5 (Cursor Business with Privacy Mode) to produce *different* training-clause answers even though both are "paid-looking tiers." Expect triple 8 (Claude Code Enterprise) to have the same tier-side answers as triple 2, because they are the same plan — the difference between triples 2 and 8 shows up on the content-class axis in step 2, not here.

### Step 2 — For each triple, name the content classes present (10 min)

Chapter 03 §"Enterprise-safe vs. not-enterprise-safe content" names the content classes that stay out of third-party hosted sessions regardless of tier: production secrets / long-lived credentials, customer PII, HIPAA PHI, classified / ITAR / EAR material, attorney-client privileged correspondence, pre-release M&A / financial material, pre-release product under NDA, and customer source under a no-AI-training contract.

Beside each triple in `lab-01-sort.md`, write a one-line content-class flag: either `no restricted class` or `restricted class: <name>` naming the specific class. Use the chapter's names — "PII", "PHI", "ITAR technical data", "M&A pre-announce", "production credential" — not vague terms like "sensitive data." Where more than one restricted class applies to a triple, name them all.

**Checkpoint:** At least four of the eight should produce a specific content-class flag. If none does, reread the chapter 03 table — triples 2, 4, 5 (PHI is the question, the fixture status is the answer), 6, 7, and 8 each have at least one restricted class visible in the triple text. If every triple produces one, you are being too strict — triples 1 and 3 should flag no restricted class (triple 3 differs from 2 by the ignore-file; it is the point of the pair).

### Step 3 — Check for the chapter 07 regulated-regime wedge (5 min)

Chapter 07 §"The four regimes" names four regimes that flip the default from "a hosted agent is OK if the policy is respected" to "nothing leaves the enclave": FedRAMP / DoD impact levels, CMMC 2.0 for defense contractors, HIPAA, and ITAR / EAR.

For each triple, write one line: either `no regulated regime` or `regulated regime: <name>`. Where a regime is visibly firing *and* the triple's harness is a commercial hosted service (not sovereign-cloud or self-hosted), note that — this is the chapter 07 §"Model routing restricted" or §"Air-gapped" collision, not just a content-class flag.

**Checkpoint:** At least two of the eight should flag a regulated regime firing with a commercial hosted harness — chapter 07's posture flip is specifically what makes those unsafe even if the content-class flag alone looked manageable. Triples 4 and 7 are the clearest cases. Triple 5 is the judgement call — the content is PHI *by class*, the fixture is documented synthetic, and the BAA question is on the Azure OpenAI routing, not on the Cursor default routing.

### Step 4 — Pick a bucket for each triple (10 min)

Apply the chapter rules to the three pieces of information you now have:

- **consumer-tier OK** — step 1 shows the tier is consumer / free, step 2 shows `no restricted class`, step 3 shows `no regulated regime`.
- **business-/enterprise-tier only** — step 2 shows `no restricted class` *or* the restricted class is addressed by the ignore / routing posture named in the triple, and the harness is a business/enterprise tier with a verified no-training clause.
- **self-hosted or sovereign-cloud only** — step 3 names a regulated regime firing on a content class the regime forbids from third-party hosting, *or* the content class is on the chapter 03 "stay out regardless of tier" list and the triple does not name a compliant routing (BAA, sovereign cloud, dedicated enclave).
- **hand-only** — a specific chapter 02 rotation event is in flight (the credential has not been rotated), or an on-the-tree secret is reachable and chapter 02's rotation rule fires before the agent runs.

Write the bucket and a one-sentence reason next to each triple.

**Checkpoint:** Every triple now has four marks: the three provider answers, the content-class flag, the regulated-regime flag, and the bucket. If your bucket and your content-class flag disagree — "consumer-tier OK" bucket but a PHI flag on the content class — one of the two steps was sloppy; redo it before continuing.

### Step 5 — Compare against the worked sort (10 min)

Open the "Worked sort" table below (only *after* you have finished step 4) and compare row by row.

For every triple where your bucket differs from the worked expectation, decide — *before* changing your answer — whether yours is a defensible judgement call or whether you misapplied the test. Triples 3, 5, and 8 are the three worth most of your attention; each is a close call and the worked expectation explains why it tilts the way it does.

## Worked sort

Do not read this until you have finished step 4.

| # | Content class | Regulated regime | Bucket | Why |
| - | ------------- | ---------------- | ------ | --- |
| 1 | no restricted class | none | **consumer-tier OK** | Personal repo, no restricted content, no regime. Chapter 03 tier concerns do not fire; the free-tier training clause is acceptable for MIT-licensed personal code. |
| 2 | restricted class: PII (real employee names, salaries, bank accounts) — `data/samples/` | none (private sector, but PII contract-restricted) | **self-hosted or sovereign-cloud only** *(or address the content class first)* | Even with a no-training Enterprise clause, chapter 03's independent-gates rule applies — PII does not go to a third-party hosted agent without privacy-agreement coverage. The brief itself is about `src/`, not `data/samples/`, so the **actionable** move is triple 3's fix (ignore the PII directory and re-ask); as written, triple 2 is a routing problem because `data/samples/` is reachable by the agent. |
| 3 | no restricted class (PII excluded via ignore) | none | **business-/enterprise-tier only** | Same repo as triple 2 but the restricted directory is now unreachable (chapter 02 layer 2 — per-tool ignore). The content class the agent can see is `src/` only, which is business-tier-appropriate. Routing stays commercial, because the content class the agent sees is not a chapter 07 regime trigger. |
| 4 | restricted class: CUI | regulated regime: **FedRAMP High / agency CUI policy** | **self-hosted or sovereign-cloud only** | Chapter 07 §"US federal / FedRAMP" is explicit: CUI cannot process on infrastructure not inside the authorisation boundary. Personal Copilot Individual on a laptop over home internet is the opposite posture. Even if the Copilot clause covered CUI (it does not, in general), the enclave boundary is the agency's authorised cloud tenant, not the vendor's commercial service. |
| 5 | restricted class: *potential* PHI by schema; the fixture is documented synthetic | regulated regime: HIPAA (the repo is in HIPAA scope even if the fixture is not PHI) | **self-hosted or sovereign-cloud only** *(for this harness)* | The content class of the **fixture** is synthetic, so the fixture itself is fine. The content class of the **schema and application logic** is PHI-adjacent and the repo is in HIPAA scope. The Azure OpenAI routing the company uses is BAA-covered; the Cursor default OpenAI routing in the triple *is not*. Chapter 03 §"HIPAA PHI" is explicit: without a BAA, a hosted model provider processing PHI (or schemas that handle PHI) is non-compliant. "Privacy Mode" on Cursor is a no-training clause; it is not a BAA. The move is to switch routing to Azure OpenAI (BAA-covered) or stop. |
| 6 | restricted class: pre-release M&A material in `docs/deal-sheets/`; "MNPI-adjacent" source | not statutorily regulated, but equivalent posture (chapter 07 §"When you are not formally regulated but mimic the posture") | **self-hosted or sovereign-cloud only** — **and this triple's harness is exactly that** | The vendor enclave + internal vLLM is the correct routing for this content class. The `docs/deal-sheets/` directory is not in the brief's read path, but chapter 03 §"A practical pattern: the content-scope label" still suggests adding it to the per-tool ignore so a wandering agent read cannot cross the boundary. The bucket is "self-hosted / sovereign-cloud only" and the triple is already in that bucket — the sort is confirming the routing, not rejecting the run. |
| 7 | restricted class: ITAR technical data | regulated regime: **ITAR** | **hand-only** (on this harness) | Chapter 07 §"Export-controlled (ITAR / EAR) code" is explicit: the practical answers for ITAR are the same as for classified — self-hosted, no outbound network from the dev enclave, every tool whose vendor is not US-domiciled is suspect. A commercial Anthropic Claude Code Enterprise on home internet is multiple compliance violations in one — routing, network egress, and the "every tool whose vendor is not US-domiciled is suspect" default. The bucket is **hand-only** on *this harness*; a cleared enclave routing could move it to "self-hosted or sovereign-cloud only." |
| 8 | restricted class: live production credential still in tree | none | **hand-only** | Chapter 02 §"The rotation posture" fires before any agent runs: a live, unrotated credential is in the tree, the `.claudeignore` pattern does not cover the specific path, and the chapter is explicit that rotation precedes everything — "rotate the credential, invalidate any session tokens derived from it, grep history to see if the value appears anywhere else, update the ignore and scanner rules so the next copy gets blocked." The Enterprise plan does not help; running an agent now is accepting that a disclosure event is likely before the first prompt completes. The move is **not** a routing change; it is **rotate, then re-sort.** |

If you bucketed triple 2 or triple 8 as "business-/enterprise-tier only" on the strength of the Enterprise clause, reread chapter 03 §"Enterprise-safe vs. not-enterprise-safe content" and chapter 02 §"The rotation posture" — the clause is one axis; content class is another; a live credential is a third. If you bucketed triple 6 as "hand-only" because of the M&A content, reread chapter 07 §"When you are not formally regulated but mimic the posture" — self-hosted enclaves are the correct routing, and the triple already uses one.

## Expected output

A `lab-01-sort.md` file containing eight numbered entries, each with:

- Three one-line provider-question answers (training / retention / access).
- The content-class flag from step 2.
- The regulated-regime flag from step 3.
- The bucket and one sentence of justification.

A short tally at the bottom — "N consumer-tier OK, N business/enterprise-tier only, N self-hosted / sovereign-cloud only, N hand-only" — makes the shape of your sort easy to review.

Suggested entry shape:

```markdown
3. training: no (Enterprise); retention: 30d documented;
   access: automated + documented humans.
   content class: no restricted class (PII excluded via ignore).
   regulated regime: none.
   business-/enterprise-tier only — same as triple 2 after the
   ignore fix; the content the agent actually sees is `src/` only.
```

## Final checkpoint

Answer at the bottom of `lab-01-sort.md`:

1. Which single triple was hardest to place, and which specific sentence from chapter 03 or chapter 07 decided it? (Expect 3, 5, or 8.)
2. Pair 2 and 3 are the same repo, same brief, same harness, differing only in one line of `.claudeignore`. Name the chapter-02 layer that single line implements, and the chapter-03 content-class question it answers. (Expect: layer 2 — per-tool ignore files — answering the `src/` content class is business-tier-appropriate because the PII directory is no longer reachable.)
3. If a teammate rebutted your triple-7 verdict with "we have the Enterprise no-training clause, so ITAR is fine," which single sentence from chapter 07 would you quote back? (Expect the §"Export-controlled" sentence about every non-US-domiciled tool being suspect and self-hosted being the practical answer.)

If you can answer all three without reopening the chapters, the tier × class × regime reflex is wiring. If you had to reopen, reread chapter 03 §"The onboarding question, not the afterthought" and chapter 07 §"The posture shift" and redo step 3 — that is the step this lab is built around.

## Why this works

The chapter 03 three-questions check and the chapter 07 posture flip are each simple in isolation; the skill is applying both at once to a triple where one axis says "fine" and the other says "no." Reflex failures land in exactly the predictable places — the Enterprise clause rationalises a PII exposure, the "we're not formally regulated" posture lets ITAR slip through, a tree-local credential is treated as a future problem rather than a now-rotate event. Practising the sort on a supplied list — with the right answers visible only after you commit — is how you build the muscle to notice all three axes before the first brief lands. By the time you encounter the real repo, the question "is this routing right for this content?" is already answered; you are spending your energy on the brief and the review, not on recognising that the sort was needed.
