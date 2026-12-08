# Lab 03 — Diagnose a Failed Sprint: Name the Failure Mode and the Missing Clause

> **Module:** mod-006-running-multiple-agents · **Duration:** ~45 minutes · **Format:** guided post-mortem drill with worked expectations

## Objective

Take a supplied end-of-sprint log — the kind chapter 05 asks you to keep — plus a short narrative of what went wrong, and run the chapter 04 self-audit on it. For each of the three failure modes, decide whether this sprint **hit** it, **nearly hit** it, or **did not hit** it, with a specific-enough sentence that a reader six months from now would believe you. Then write the one line of the coordination contract (chapter 02) that would have prevented each failure that fired, and compare the sprint's wall-clock elapsed time against its baseline using chapter 05's framing.

This lab isolates the **honest post-mortem** move: the thing that happens between "the sprint finished" and "I know what to change for next time." Exercise 01 has you write a sprint log on a real parallel run; this lab is where you learn to read a log — including your own next week — with the chapter 04 and chapter 05 frames instead of with the "it felt fine, let's move on" default.

The failure this lab closes is the most quietly expensive one in the whole module: **selective remembering** (chapter 05's own term). The parallel sprint that went well is vivid; the one that silently hit failure mode 1 and quietly hit failure mode 2 is misremembered as "fine." The audit skill makes the failure modes visible in words you cannot pretend not to see later.

This lab is distinct from the module's exercises:

- [Exercise 01](../exercises/exercise-01-exercise-01-partition-by-subsystem.md) and [Exercise 03](../exercises/exercise-03-exercise-03-background-agent-triage.md) have you produce a sprint log and a ledger for sprints you ran. This lab has you *read* a supplied log for a sprint someone else ran, naming failure modes and prescribing specific contract changes — no agents spawned, no repo touched.
- [Lab 01](lab-01-sort-candidate-pairings.md) was about deciding *whether* to parallelise; [Lab 02](lab-02-critique-a-coordination-contract.md) was about critiquing a contract before launch. This one is the post-launch counterpart — reading the evidence from a sprint that already finished.

## Prerequisites

- [Chapter 04 — Three Concurrency Failure Modes](../04-three-concurrency-failure-modes.md) read in full, especially the Symptoms / Why it happens / Diagnostic cues / Fix structure for all three modes and §"Spotting these on your own runs".
- [Chapter 05 — Measuring Throughput Honestly](../05-measuring-throughput-honestly.md) read, especially §"The right metric: elapsed to clean merge", §"A simple sprint log", and §"When concurrency is paying off".
- [Chapter 02 — The Coordination Contract](../02-the-coordination-contract.md) available for reference — each prescribed fix in step 3 cites a specific clause.
- A scratch directory for your audit.

## Starting artifacts

Create `lab-03-sprint.md` in your scratch directory and paste the sprint log and narrative below exactly as written. Do **not** fix the log as you read. Create a second file `lab-03-audit.md` for your notes.

```markdown
# Sprint log — 2026-11-25 pricing + billing + reporting (parallel, 3 agents)

baseline-serial-estimate: 3h (three ~1h tasks)

Agents:
- A: branch feat/pricing-tiers    — scope: src/pricing/**
- B: branch feat/billing-refund   — scope: src/billing/**
- C: branch feat/report-filters   — scope: src/reporting/**

Forbidden for both: <not filled in>

briefing:               20 min   (3 briefs, 7 min each, little coordination)
agent runtime:          35 min   (parallel; A 24, B 31, C 35)
review:                 2h 10m   (A 40, B 55, C 35 — reviewed arrival order:
                                  C first because it finished last and I was
                                  there, then B, then A; noticed I skimmed C
                                  after an hour straight)
rework:                 55 min   (B had to be redone after a package.json
                                  conflict with A broke the typecheck on main;
                                  one follow-up brief to B took 40 min)
merge + integration:    35 min   (clean per-branch CI, red CI on main after
                                  the second merge, rolled back once)
-----------------------------------------------------------------
elapsed wall clock:     4h 35m
vs. serial baseline:    3h 00m → ~1h 35m SLOWER than serial
cost (harness-reported):  ~2.6x a comparable serial sprint's cost

Narrative:
- A and B both needed a new dependency — A upgraded a types package,
  B added a new PDF renderer. Each bumped/added a line in package.json.
  Merges were textually clean. Tests red on main.
- I meant to review in a specific order but C finished last and I
  reviewed it first because it was in front of me. By the time I got
  to A and B I was tired.
- I did not pre-digest a context note for the three briefs; each agent
  read src/shared/** from scratch, and the harness telemetry shows
  roughly 40% of the token spend was in those reads.
- Every agent's brief mentioned "if you need to add a dependency, go
  ahead" — both A and B took the opening.
```

Read the whole log once end to end before you begin. The log is deliberately shaped so that at least one failure mode fires loudly, at least one fires quietly, and the third is a judgement call. The point is to practise naming all three with the chapter 04 §"Spotting these on your own runs" specificity.

## Steps

### Step 1 — Run the chapter 04 three-sentence self-audit (10 min)

Chapter 04 §"Spotting these on your own runs" prescribes writing one of three sentences per failure mode:

- `Hit it, here's how:` — name the file, the hour, or the diff where it happened.
- `Nearly hit it, caught it because:` — name the clause of the contract, the item in the ledger, or the review habit that caught it.
- `Did not hit it this time because:` — name the specific guard that made it impossible.

Write all three sentences — one each for **silent merge conflicts**, **duplicated review burden**, and **cost blow-up from overlapping scopes**. For each, use the specificity rule: "I think the merge was clean" is not a clause; "I checked `package.json` on both branches and neither touched it" is. Where the log has specific-enough evidence, quote the line. Where it does not, say so and mark the audit uncertain.

Keep this step mechanical. Do not propose fixes yet.

**Checkpoint:** At least one of the three should be a clean `Hit it`; at most one should be `Did not hit it`. If every mode looks like `Hit it`, you are being too generous — the log has specific evidence of one hit and a near-miss, not three. If every mode looks like `Did not hit it`, reread the chapter 04 §§1–3 "Diagnostic cues" subsections — the log's narrative lists cues for at least two of the three modes explicitly.

### Step 2 — Attribute each `Hit it` to a specific contract gap (10 min)

For every failure mode you marked `Hit it` or `Nearly hit it`, name the clause of the coordination contract (chapter 02) that would have prevented it. The clause must be specific — a named file on a forbidden list, a merge-order rule, a review-ranking rule — not a vague habit. Chapter 04's §"The fix" bullets map most cases; chapter 02's §"File-ownership partitioning" §"Merge choreography" and §"Review-queue ordering" are the clause banks you are drawing from.

Write each fix as a one-line clause you could paste into the next sprint's contract template.

**Checkpoint:** At least one clause should name a specific shared-by-default file (dependency manifest from chapter 02's categories). If no fix names a specific file, the clause-level discipline is not yet loaded — reread chapter 02 §"File-ownership partitioning" and chapter 04 §"1. Silent merge conflicts" §"The fix."

### Step 3 — Apply the chapter 05 throughput check (10 min)

Chapter 05 §"When concurrency is paying off" lists four conditions that, together, mean the parallel run beat the serial baseline. Score the supplied sprint on each:

- **Wall-clock elapsed** consistently below the serial baseline?
- **Review burden** growing sub-linearly with agent count?
- **Rework count** no worse than the serial equivalent?
- **Cost** bounded at roughly N× the serial cost for N agents?

For each, give the specific number from the log and the verdict (**pass** / **flipped**). Then apply chapter 05 §"When to stop": would this sprint, repeated under the same shape, be a signal to drop back to sequential? (Chapter 05's threshold is "three consecutive sprints where parallel elapsed > serial baseline" — one sprint is not enough on its own, but the pattern is readable.)

**Checkpoint:** At least two of the four chapter-05 conditions should score **flipped** on this sprint. If every condition passes, you are reading the numbers too kindly — the wall-clock is explicitly 1h 35m *slower* than the baseline, and the cost is 2.6× rather than ~3× (actually bounded, but the shape is worth naming).

### Step 4 — Write the retrospective entry (10 min)

Draft a replacement for the "failure modes" section of the log using the chapter-04 self-audit shape. Keep it under ten lines. The entry must:

- State one sentence per failure mode (hit / nearly / did not, with specificity).
- Name one concrete line to add to the contract template for next time, for each failure mode that fired. Vague advice ("be more careful with dependencies") does not meet the bar; a forbidden-list entry or a review-ordering rule does.
- Name one open question about the sprint that the log does not answer — the thing you would want to measure next time.

Keep the whole audit entry in the style of chapter 05 §"A simple sprint log": brief, specific, readable six months later.

**Checkpoint:** Compare the entry against chapter 04 §"Spotting these on your own runs" and chapter 05 §"A simple sprint log". Every sentence should pass the chapter-04 specificity rule. If any sentence could be transplanted into a different sprint's audit unchanged, it is not specific enough.

### Step 5 — Compare against the worked audit (5 min)

Open the "Worked audit" section below only after step 4. Compare mode by mode.

For any disagreement, decide — before changing your audit — whether yours is a defensible call. Failure mode 1 is the one every auditor should catch (the narrative names it directly); failure mode 2 is the one to catch in the review-order inversion and the fatigue note; failure mode 3 is the judgement call — the shared-context pre-digest from chapter 04 §3 is missing, which the harness-telemetry note confirms, but the cost ended up at 2.6× rather than 3.2× or more, so this is a `Nearly hit it` rather than a clean `Hit it`.

## Worked audit

Do not read this until you have finished step 4.

### Failure mode 1 — Silent merge conflicts

**Verdict:** **Hit it, here's how:** both A and B bumped/added lines in `package.json` (A upgraded a types package, B added a new PDF renderer). The two branches merged textually clean; the type-check on `main` broke after the second merge. This is chapter 04 §1's canonical example verbatim.

**Contract clause missing (from chapter 02 §"File-ownership partitioning"):**

```
Forbidden for both:
- package.json, package-lock.json / pnpm-lock.yaml
- Any new dependency add/bump — if either agent needs a new dependency,
  stop the parallel block and serialise that edit.
```

**Second missing clause (from chapter 02 §"Merge choreography"):**

```
Integration test on main after the last merge — `pnpm test && pnpm typecheck`.
The last agent to land runs it. Per-branch green CI is not sufficient.
```

Chapter 04 §1 §"The fix" is explicit that this failure takes all three layers — forbidden-file list, post-merge integration run, and the hard rule for migrations/dependencies/schemas (one branch at a time). The log has none of them.

### Failure mode 2 — Duplicated review burden

**Verdict:** **Hit it, here's how:** review was 2h 10m across three diffs (40 + 55 + 35), reviewed in **arrival order** (C first, then B, then A) rather than in a pre-planned order. The log explicitly notes "I skimmed C after an hour straight" and that reviewing C first happened because "it was in front of me," which is chapter 04 §2's "shallow review under pressure" shape. The cognitive-switching tax compounded the problem.

**Contract clause missing (from chapter 02 §"Review-queue ordering"):**

```
Review queue:
- Rank by blast radius first (feat/billing-refund touches billing code
  paths — highest radius), then by expiry; smaller diff as the tiebreaker.
- Expected order: B → A → C. If a diff arrives out of order, queue it in
  rank, not in arrival.
```

**Second missing clause (from chapter 04 §2 §"The fix"):**

```
Parallel degree: 2. Three agents in flight requires a pre-scheduled
review block *before* launch; without one, back off to two.
```

The sprint had three agents without a scheduled review block, and the review ran 2h 10m — more than the entire original per-task estimate for a single sequential task. This is chapter 04 §2's **bandwidth over-commitment** sub-variant.

### Failure mode 3 — Cost blow-up from overlapping scopes

**Verdict:** **Nearly hit it, caught it because:** the log notes "no shared pre-digest for src/shared/**" and the harness telemetry shows "~40% of the token spend was in those reads." Cost landed at 2.6× serial — within the chapter 05 §"When concurrency is paying off" "roughly N× for N agents" band, but the shape of the overspend is exactly chapter 04 §3's "two agents reading the same files in the first N minutes." The failure was mild this time because the scopes themselves were narrow and did not overlap by design, but the shared-context tax fired.

**Contract clause missing (from chapter 04 §3 §"The fix"):**

```
Pre-digest: write a one-page `src/shared/**` orientation note and include
it verbatim in all three briefs. Do not pay the model to re-read that
tree three times.
```

If the sprint is repeated as-is, this is the mode most likely to tip from `Nearly hit` to `Hit` — the more agents in flight, the larger the duplicated discovery tax.

### Chapter 05 throughput check

- **Wall-clock elapsed:** 4h 35m vs. 3h 00m baseline — **flipped** (1h 35m slower).
- **Review burden:** 2h 10m for three agents vs. ~20 min/task sequential baseline (~1h for three sequential reviews, roughly, with the no-context-switching discount). More than 2× sequential review time — **flipped**.
- **Rework count:** 1 follow-up brief + 1 rollback — the log's baseline-sprint template has 10 min rework per task (~30 min for three); 55 min of actual rework is somewhat worse but not catastrophic. Call this **borderline flipped**.
- **Cost:** 2.6× serial for 3 agents — **passes** the chapter 05 §"When concurrency is paying off" band (≈N× for N agents), though it is on the high side of the band.

**When to stop (chapter 05):** This one sprint is not, on its own, the drop-back-to-sequential signal. Chapter 05 §"When to stop" requires three consecutive flipped sprints. But the pattern across three of four metrics being flipped is exactly the shape chapter 05 is trying to make visible. The honest read: the next sprint runs with a fixed contract (forbidden list + review-queue rule + pre-digest), and if a second parallel sprint also goes over baseline after those fixes, drop to two agents. A third over-baseline sprint under those conditions is the drop-back trigger.

### A retrospective entry you could file

```
failure modes (chapter 04):
- silent conflicts:   HIT. Both A and B edited package.json. Per-branch CI
                      green; main broke on typecheck after B merged.
                      Fix next time: forbid package.json + lockfile for all
                      agents; dep bumps go in a serialising step.
- review burden:      HIT. Reviewed in arrival order (C first) instead of
                      blast-radius order; skimmed C after an hour.
                      Fix next time: set review ranking at contract time,
                      and cap at two agents without a scheduled review block.
- scope cost blow-up: NEARLY HIT. 40% of tokens in src/shared/** reads;
                      no pre-digest. Cost 2.6x serial, inside the band but
                      trending.
                      Fix next time: write a one-page shared-context note
                      and paste it into every brief.

open question: what is my actual per-diff review time on a well-scoped
diff on this repo? Baseline estimate used ~20 min; actuals here were
35-55 min each, and I do not know which of (fatigue, scope, missing
context) owns the gap.
```

If your draft is in this shape — one sentence per mode, a concrete clause per fix, one named open question — the entry is doing the work chapter 05 asks of it. If your draft has sentences like "we need to be more careful with package.json next time," reread chapter 04 §"Spotting these on your own runs" and tighten the specificity.

## Expected output

A `lab-03-audit.md` file with:

- The three-sentence self-audit, one line per failure mode, with specificity that would survive six months.
- Per fired failure mode: a one-line contract clause (paste-ready) that would have prevented it, with chapter-02 citations.
- The chapter 05 throughput check (four conditions, four verdicts) with the specific numbers from the log.
- A short retrospective entry you could file against this sprint's log in the chapter 05 template shape.

Keep the whole file under one page. The audit's compactness is what makes it believable — specificity, not length.

## Final checkpoint

Answer at the bottom of `lab-03-audit.md`:

1. Of the three failure modes, which one is the **easiest** to miss on your own sprints — the one where the log evidence is softest and the pull to say "did not hit it" is strongest? (On this lab, that's failure mode 3; many sprints bury it in "cost looked fine." On your own sprints, it may be a different one; name the one you suspect and why.)
2. The log's narrative mentioned "every agent's brief mentioned 'if you need to add a dependency, go ahead' — both A and B took the opening." Which specific habit in **brief-writing** (not in the contract) would have made the parallel block safer, even with the rest of the contract unchanged?

If you can answer both without reopening the chapter, the chapter 04 and 05 reflexes are wiring. If you had to reopen, reread chapter 04 §"Spotting these on your own runs" and redo step 1 against the supplied log — that is the step this lab is built around.

## Why this works

End-of-sprint audits are where chapter 04's failure modes compound or get fixed. Teams that skip the audit — because the sprint "went fine" or "we'll remember" — hit the same failure mode three sprints in a row and attribute it to "concurrency" in general, which chapter 04 §"Why this matters" names as the exact bad outcome the taxonomy is written to prevent. Practising the audit on a supplied log, with the right answers visible only after you commit, builds the "name the mode, name the clause" reflex that chapter 05 depends on for honest measurement over time. By the time you have run three real parallel sprints with chapter-04 audits attached, you have the evidence base chapter 05 §"When to stop" needs to make the keyboard-back move with confidence rather than with resignation.
