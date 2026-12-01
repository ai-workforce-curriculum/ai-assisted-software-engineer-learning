# 05 — Measuring Throughput Honestly

Running two agents is faster — on the agents' clocks. What matters to you is whether the *end-to-end* cycle, from "I started briefing" to "merged clean diff on `main`," came down. A lot of concurrent-agent setups feel faster and are not. This chapter names what to measure, what it tells you, and when to stop parallelising.

## Why this matters

The naive measurement — "I had two agents running, so I'm 2× as fast" — confuses the agents' parallelism with yours. The honest measurement counts everything the parallel run costs *you*: the extra briefing, the merge step, the review burden, the rework from any conflict, the fraction of a second agent's work you threw away. When you add all of these, the gain is almost never 2×; sometimes it is 1.4×, often 1.1×, occasionally negative.

Measuring honestly is what lets you say "concurrency is paying off here" and "concurrency is paying us back in review tax" and know which one you are in.

## The right metric: elapsed to clean merge

Measure wall-clock time from the moment you started writing the first brief to the moment the last branch landed clean on `main` with the integration test green. That number is the only one that compares to the serial baseline on equal terms.

Not these, no matter how satisfying they are:

- **Agent runtime.** The agent finished in six minutes; your review started an hour later. The six minutes is not the win.
- **PR-opened time.** The branch is up but the review hasn't started. You are measuring the easy half of the cycle.
- **"It feels faster."** The parallel sprint feels fast because you were busier. Busy is not faster.

Pair the elapsed-time number with three secondary measurements to interpret it:

- **Review burden.** Minutes you spent reading diffs, writing review notes, and running tests in your own checkout. Separate from agent runtime.
- **Rework count.** Number of follow-up briefs or hand-fixes issued after the agent's first delivery.
- **Cost.** Tokens, dollars, or whatever your harness exposes. Useful mostly as a cross-check against failure mode 3 in chapter 04.

## The baseline you need

A measurement in isolation is a number, not a signal. You need a *comparable serial sprint* to tell you whether the parallel one beat it.

Workable baseline shapes:

- **The same tasks you ran last week, in series.** If you kept any log of time or merge cadence, that is your prior. Compare your parallel week to it.
- **Two matched tasks run serial-then-parallel.** On a sprint where this is affordable, run tasks A and B in series the first week and tasks C and D (similar in size and risk) in parallel the next. Compare totals.
- **An explicit null hypothesis.** "If this parallel sprint elapses in less than X hours end-to-end, concurrency helped; otherwise it did not." Pick X *before* the sprint, from your rough serial pace.

Without a baseline, you are measuring one half of a comparison. The temptation is to skip the baseline because "of course parallel is faster"; the whole point of the discipline is that "of course" is where the mismeasurement comes from.

## A worked example

Imagine four small, independent tasks of roughly equal size.

**Serial run.** Each takes ~1 hour end-to-end: 10 minutes brief, 20 minutes agent runtime, 20 minutes review and merge, 10 minutes rework. Four tasks × 1 hour = **4 hours.** One review at a time; no merge conflicts.

**Naive parallel run (two at a time, carelessly briefed, shared `package.json`).**

- Brief two at once: 15 minutes (each brief suffers from "write two briefs at once" context switching).
- Agents run in parallel: 20 minutes.
- Both land, you review back-to-back: 45 minutes (review-two is slower than two × review-one because of fatigue).
- Silent `package.json` conflict shows up at merge: 30 minutes to untangle, re-run tests, redo one of the diffs.
- Next pair: ~1h20m under the same pattern.
- Total: **~3h30m.**

That is a gain, but much smaller than "two agents, so 2×." If any of the four had been a design-ambiguous task that produced throwaway work, the parallel run is slower than the serial one.

**Disciplined parallel run.**

- Write the coordination contract: 10 minutes.
- Brief two at once, under the contract, scoped so neither touches `package.json`: 15 minutes.
- Agents run in parallel: 20 minutes.
- Review in ordered order: 35 minutes (smaller-and-safer first).
- Clean merge; no integration failure.
- Next pair: ~1h under the same pattern.
- Total: **~2h40m.**

The gain over serial — 4h vs. 2h40m — is real. The gain over careless-parallel — 3h30m vs. 2h40m — is where the chapter 02 and 04 disciplines paid.

(The numbers above are illustrative, not measurements. The point is the *shape* of the three timelines, not the specific minutes. Your own measurements go where these numbers are — chapter 05's whole premise is that you have to collect your own.)

## A simple sprint log

A one-screen log is enough. Keep it per sprint; append over time to see your own trend.

```
sprint: 2026-12-02 pricing+billing (parallel, 2 agents)
baseline-serial-estimate: 2h (two tasks, ~1h each)

briefing:           25 min      (contract 5 + 2 briefs 20)
agent runtime:      22 min      (parallel; A finished at 18, B at 22)
review:             52 min      (A 24 + B 28, ordered A then B)
rework:              8 min      (one follow-up on B)
merge + integration: 7 min
----------------------------------------------------
elapsed wall clock: 1h54m
vs. serial baseline: 2h00m -> ~6 min saved
cost:  tokens/dollars per harness telemetry

failure modes (chapter 04):
- silent conflicts:   did not hit, package.json was on forbidden list
- review burden:      noticed fatigue on diff B; stopped for 5 min and resumed
- scope cost blow-up: shared context pre-digest avoided re-reading; cost ~1.85x serial
```

The number that makes this log useful is the last bullet in each failure-mode row: it names whether the failure happened, nearly happened, or didn't, in words you can believe six months later. Chapter 04's self-audit lives here.

## When concurrency is paying off

Over three to five sprints of logging, concurrency is paying off when:

- Wall-clock elapsed is consistently below your serial baseline by more than the measurement noise.
- Review burden is growing slower than agent count (sub-linearly). Two agents should not take two × the review time; the briefings share a mental mode.
- Rework count per sprint is not worse than the serial equivalent.
- Cost is bounded — roughly N× the serial cost for N agents, not much more.

If any of these flip, the gain is being paid back somewhere else — usually in review burden (failure mode 2) or in rework from silent conflicts (failure mode 1).

## When to stop

Clear signs the concurrency experiment is not paying off, and it is time to drop back to one agent at a time:

- **Three consecutive sprints where parallel elapsed > serial baseline.** Not noise; a trend.
- **Review burden consistently > N × the single-agent review time.** You are not getting review parallelism out of the setup; you are getting cognitive-switching tax.
- **Integration failures outnumber clean merges.** The contract is not holding. Either tighten it or step back to serial until you've shipped three clean parallel sprints in a row.
- **Rework rate rises.** More follow-up briefs per sprint than the serial baseline means the concurrency is making your briefs worse (because you wrote them in a hurry) or your reviews worse (because you skimmed). Either way, fewer agents is the correction.

Dropping back to sequential is not a defeat. It is the same shape of move as "take the keyboard back" in mod-001 chapter 04 — choosing the cheaper path. The AI-assisted software engineer compounds by making this call honestly, not by running as many agents as the tool allows.

## Honesty is the discipline

The single most common pattern in self-reported concurrency gains is *selective remembering*: the parallel sprints that went well are vivid; the ones that produced silent conflicts and three-hour reviews are "unusual" and forgotten. A sprint log cures this by making the median run visible. Keep the log boring; believe the median.

A useful sanity check at the end of a long parallel week: open the ledger from chapter 03 and the sprint log, and count the agents that produced throwaway work (prototyping-case runs you didn't pick, scope-creep diffs you reverted, duplicate-discovery sessions you ended). If the throwaway count is noticeable, your effective parallelism is lower than your nominal parallelism, and the serial baseline is closer than the nominal numbers suggest.

## Summary

- The only metric that compares to serial on equal terms is **elapsed wall-clock from first brief to last clean merge.** Everything else flatters you.
- Pair it with review burden, rework count, and cost to interpret the headline.
- Without a baseline, you are measuring one half of a comparison. Record a baseline before you claim a gain.
- Keep a one-screen sprint log per parallel run; include a chapter-04 self-audit each time.
- Concurrency is paying off when the elapsed time, review burden, rework, and cost all behave sub-linearly in agent count. When any flips, concurrency is costing you.
- Three consecutive sprints of flipped metrics is the signal to drop back to sequential — the keyboard-back move for parallel, not giving up.
