# Labs for mod-007-secure-use-of-coding-agents (Secure Use of Coding Agents: Secrets, Permissions, and Blast Radius)

Guided, hands-on practice sessions for the module. Labs are deliberate-practice drills on individual moves — they supply the artifacts (a list of (repo, brief, harness) triples to route, a `settings.json` to critique, a thin security contract to repair) and walk you through the mechanics so you can isolate one move at a time. The module's [exercises](../exercises/) do the end-to-end work against your own harness; labs are the sparring that makes the exercises land.

## Available labs

Work through them in order; each one builds a reflex that shows up again later.

- [**Lab 01 — Sort Repos by Data-Disclosure Risk**](lab-01-sort-repos-by-disclosure-risk.md) — ~45 min. Given eight *(repo, brief, harness)* triples, sort each into {consumer-tier OK, business/enterprise-tier only, self-hosted / sovereign-cloud only, hand-only} using chapter 03's three provider questions, chapter 03's content-class × tier independent gates, and chapter 07's regulated-regime wedge. Builds the routing reflex that sits upstream of every brief.
- [**Lab 02 — Critique a Permissions Posture**](lab-02-critique-a-permissions-posture.md) — ~45 min. Given a `settings.json` whose allow list has accreted a month of "just this once" entries, score each of chapter 04's three dimensions (TOOL / SHELL / REMOTE-STATE), audit every dated allowance with drop / tighten / keep verdicts, identify every violation of chapter 04's non-negotiable remote-state confirm rule, and draft a corrected posture plus a per-task brief Constraints block. Builds the "reviewer eye" on a supplied permissions file before you have to apply it to one you wrote.
- [**Lab 03 — Critique a Per-Repo Agent-Security Contract**](lab-03-critique-a-security-contract.md) — ~45 min. Given a `SECURITY_AGENTS.md` whose six sections all look reasonable and none of which are actually complete, score every section (present-and-complete / present-but-thin / missing), attribute each gap to the chapter whose rule it violates (02 / 03 / 04 / 05 / 06 / 07), check chapter 08's ownership and self-review policies, and draft a corrected contract matching chapter 08's §"The smallest usable contract" shape. Builds the end-of-module synthesis reflex — the contract is only as good as the chapter cross-references it faithfully encodes.

## How labs relate to exercises

Labs isolate individual moves on provided artifacts; exercises do the full cycle on your own harness and repo. The pairing is deliberate:

| Lab | Exercise(s) it prepares for |
| --- | --- |
| Lab 01 (sort by disclosure risk) | [Exercise 01](../exercises/exercise-01-exercise-01-blast-radius-map.md) — mapping the five scopes for your own harness assumes you have already decided the harness is routable for the content. Lab 01 drills that upstream call. |
| Lab 02 (permissions critique) | [Exercise 01](../exercises/exercise-01-exercise-01-blast-radius-map.md) ends with a hardening change to your own harness's config; Lab 02 drills the reviewer eye on a supplied config first so your own hardening lands on the chapter-04 three dimensions rather than on vibes. |
| Lab 03 (contract critique) | Every exercise — all three produce artifacts (blast-radius map, scanner-gate write-up, OWASP `ANSWERS.md`) that chapter 08 says belong in sections of the contract. Lab 03 drills the reviewer eye on a supplied contract so you can apply the six-section check to your own draft before it is committed to a real repo. |

## How labs relate to the quiz

The quiz (`../quizzes/quiz-01-agent-security-fundamentals.md`) covers chapters 01–08 at the diagnostic level — which scope is missing, which content class is on the forbidden list, which OWASP pattern fired. The labs then turn each diagnostic into a reflex you execute against a supplied artifact — "given *this* `settings.json`, name the remote-state violations" — before the exercises test the reflex against your own harness and your own repo.

## A note on safety

Labs are paper exercises. No real credentials, no real patient data, no real production routing choices get touched. Where a lab mentions a "real" credential or classified file, it is either (a) a fictional detail in the supplied artifact or (b) a pointer to the chapter 02 §"⚠ Safety note" / exercise-02 convention of inventing obviously-fake dummy values. Do not paste real values into a lab artifact at any point — the labs are designed so you never need to.
