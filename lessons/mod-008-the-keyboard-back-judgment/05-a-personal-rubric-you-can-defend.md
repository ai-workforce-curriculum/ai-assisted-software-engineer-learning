# 05 — A Personal Rubric You Can Defend

You need a scorecard. Not a dashboard, not a productivity-theatre metric, not something your manager reads — a small, honest, personal record that answers one question across a quarter: *was my last agent task a net win or a net loss?* A rubric you can defend is the one that survives you lying to yourself.

## Why this matters

Without a rubric, your sense of whether delegation is paying off is set by whichever task you remember most clearly — usually the last one, usually either an unusually good one or an unusually bad one. Neither is representative. Over a quarter, your intuition drifts; without a record, the drift goes unchecked, and the answer to "am I delegating well?" becomes the answer to "do I feel like I am?"

Four metrics, tracked lightly, make the question answerable. You don't need to automate them. You need to write them down.

## The four metrics

Each is a lagging indicator; you fill it in *after* the task, not during. Each takes under a minute per task if you capture it as you close the task out.

### 1. Rework rate

**Definition.** The ratio of agent runs that produced a mergeable diff on the first attempt to those that required re-briefing, mid-task switching, or restarting from scratch.

A workable scale per task:

- `one-pass` — brief, review, merge. One agent run.
- `one-correction` — brief, review, one follow-up brief, merge.
- `multi-correction` — more than one follow-up; still salvaged.
- `switched` — abandoned the agent and finished hands-on.
- `reverted` — threw the diff away entirely, no net progress.

Why it matters: a stable rework rate tells you whether your briefs are getting better over time. If 70% of your tasks were `one-pass` three months ago and 40% are now, something has regressed — usually in the context pack or in the task shapes you're taking on, not in the model.

A high rework rate isn't inherently bad on new repos or new domains — exploration costs reworks. What matters is the *trend* in a given repo over a given time window, and the trend-of-trends across repos.

### 2. Review time

**Definition.** How long the review step took, from "agent returned a diff" to "I was ready to merge or reject." Measured in minutes, honestly.

Record it as a number. If you review in distracted passes, record the total focused minutes, not the wall-clock. The point is the honest effort it took, not what your calendar says.

Why it matters: review time is where the "verifying takes longer than writing" shape (chapter 02) becomes visible. If review time on a task shape is trending above estimated hands-on time, that shape is a candidate to stop delegating — or a candidate for a stronger pre-run verification layer (tests, linters, type checks) so review can be shorter.

Review time also calibrates the honesty of chapter 02's third test. Most people underestimate their own review time by a factor of two when deciding whether to delegate. A log corrects the estimate.

### 3. Defect-reopen rate

**Definition.** Of tasks you merged, how many came back — as a bug report, a hotfix, a reverted commit, or a quiet rework on the same area within two weeks.

Why two weeks: short enough that the cause is still legible; long enough that most "it worked in review" bugs have surfaced. Adjust the window to match your team's deployment cadence — a monthly-release repo probably wants four weeks.

Why it matters: this is the single number that catches anti-pattern 2 from [chapter 03](03-two-anti-patterns.md). Shaky diffs accepted under sunk-cost pressure reopen at a higher rate than diffs accepted cleanly. If your rate is creeping up, your acceptance bar is dropping.

Keep it as a running fraction: "3 reopens in the last 10 merged agent-tasks." Not as a percentage you optimise for. The number is a diagnostic, not a target.

### 4. The honest counterfactual

**Definition.** For each task, answer one question: **would I have done it faster myself?** Scale:

- `much faster` — I lost time on this; hands-on would have been clearly better.
- `slightly faster` — close call, nominally a loss.
- `about the same` — a wash.
- `slightly slower` — agent won modestly.
- `much slower` — agent clearly won.

Why "honest" is in the definition: this metric is the one most prone to motivated reasoning. The two directions are:

- **Pro-agent bias.** "Well, I didn't *just* get the diff, I also learned to brief better." That's true and still not what the question asks.
- **Anti-agent bias.** "I could have typed it in five minutes." Yes, after you'd done the thinking the agent did for you. Count the thinking.

Score it against the version of yourself who knew what you now know after the task — not the version who started the task cold, and not the version who's good at everything. The honest "I" is the one who had the same context going in.

Why it matters: this is the subjective counterweight to the three objective metrics above. Rework rate and review time are visible in the record; this one is only visible in your head, and it tells you something the objective metrics can't: whether the loop was the right fit for *you* on this task, with your specific skill at this specific moment.

## What the four look like together

A single task's row might read:

> `2026-11-14` · add pagination to `/users` endpoint · `one-correction` · review 18min · reopened: no · counterfactual: `slightly slower` (I'd have been ~12min hands-on but wouldn't have added the integration test the agent included)

Over fifty tasks, patterns emerge:

- "My `one-pass` rate on CRUD tasks is 80%; on data-pipeline tasks it's 20%" — a signal to change how you brief data-pipeline tasks, or to stop delegating them until the context pack improves.
- "Review time on `multi-correction` tasks is bimodal — either fast because I abandoned, or long because I salvaged" — a signal that the switch-to-hands-on decision is paying off cleanly.
- "Defect-reopen rate is 10% overall but 30% on tasks where my counterfactual was `slightly slower`" — a signal that the tasks where the agent "just barely won" are also the tasks where I was over-approving under sunk-cost pressure.

The point is not the dashboard. The point is that over a quarter you have enough data to say something defensible about your own loop decisions, and to correct them where they've drifted.

## A workable storage shape

Don't build a tool. Use whatever you already use for notes:

- One line per task, in a plain text file or a per-repo scratchpad.
- Date, one-sentence task, rework label, review minutes, reopen (yes/no, filled in two weeks later), counterfactual label.
- Review the file monthly, not weekly. Patterns don't form inside a week.

If you want structure: a `rubric.md` per repo, or a shared one across repos. Version it in your personal notes, not in the repo — these are your signals, not the team's, and they should be honest in a way shared metrics usually aren't.

<!-- needs-research: once this module is run through with real learners, consider citing specific publications on self-tracked developer productivity measures (SPACE framework, DORA, DX surveys) as outside-view references for where this rubric fits in the broader measurement conversation. Keep the chapter focused on personal signals rather than team metrics. -->

## Defending the rubric

A rubric you can *defend* is one that would survive a skeptical colleague asking three questions:

1. **"How did you score this task?"** — you can point at the definitions above and explain the specific label.
2. **"Why that definition?"** — you can name the failure mode or anti-pattern it's measuring. Each of the four metrics above maps to a specific thing earlier chapters warned about.
3. **"What did you do differently this quarter based on the record?"** — you can name at least one concrete habit change. If you can't, the rubric is observational, not actionable.

If you can answer those three, the rubric is defensible. If the third is weak — and it will be, the first quarter you track — the output of this module isn't the rubric; it's the *habit of looking at it*.

## What the rubric is not

- It is **not a productivity metric your manager should see**. The moment anyone else's incentives land on it, the honesty drops out. This is a personal tool.
- It is **not a benchmark against other engineers**. Different repos, different task shapes, different context packs. Your rework rate vs. a colleague's is a comparison of unlike things.
- It is **not a replacement for team-level signals**. Code review turn-around, incident rates, cycle time — those are team metrics. The rubric is a lens on your own loop choices inside those metrics.

Mod-003 and project-101 will use the rubric as an input to retrospective write-ups. The portfolio-grade retrospectives those produce are the *outside* version of this rubric; the one in this module is the *inside* version. Both exist; they answer different questions.

## Summary

- Four metrics, each a lagging indicator, each under a minute per task to record: **rework rate**, **review time**, **defect-reopen rate**, **honest counterfactual**.
- The point isn't a dashboard; it's a record you can read monthly and say something defensible about.
- Each metric maps to a specific thing earlier chapters warned about — rework to brief quality, review time to the shape-3 trap, defect-reopen to the sunk-cost acceptance anti-pattern, counterfactual to the "was the loop right for me" lens.
- Defensibility test: could you answer "how did you score this, why that definition, what did you change?" The third question is where the habit has to live.
- Keep it personal. This isn't a manager-facing number; it's the signal you use to catch your own drift.
