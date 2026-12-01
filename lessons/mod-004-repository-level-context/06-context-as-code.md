# 06 — Context as Code

Repo context — `CLAUDE.md`, skills, hooks, slash commands — is not configuration you drop in once and forget. It is source. Treat it like source. Version it, review it, measure whether it did its job, and delete it when it stops doing it.

## Why this matters

Context that nobody owns rots the same way comments do. A CLAUDE.md line that was true six months ago but false today is worse than nothing: the agent reads it, trusts it, and confidently produces work that matches a world that has moved on. You will not notice at brief time. You will notice at review time, or — more expensively — at production time. The only defense is the same discipline you apply to code: put it under git, review it when it changes, and prune it when it goes stale.

The first three chapters of this module taught you *what* to put in repo context. This chapter is about keeping it honest over time.

## Versioning

Context files live in the repo they govern. Not in a wiki. Not in a shared doc. Not in someone's dotfiles. **In the repo, next to the code they describe, on the same branch, in the same commit.**

The rule that follows from this is simple: a change to `CLAUDE.md` that lands without the code change it describes is as bad as a lying comment. If you rename the service layer and forget to update the "the service layer lives in `app/services/`" line, you have not kept your context current — you have poisoned it. The next session will read the old line, look in the old place, fail to find anything, and improvise. Improvisation is what repo context exists to prevent.

Practical consequences:

- **Branch with the code.** If a feature branch changes behaviour that `CLAUDE.md` describes, the branch updates `CLAUDE.md` too. Same PR. Same review.
- **No out-of-band edits.** "I'll just tweak the skill really quick on main" is how skills drift from the code they wrap. Open a PR.
- **Diff review covers context.** When you review a PR, the context files in the diff are part of the review surface, not a footnote.

The test for whether your team treats context as code is whether a `CLAUDE.md`-only PR feels normal or weird. It should feel normal.

## Reviewing

The first time a piece of repo context is introduced is the moment it most needs review. After that, it accretes authority — people stop questioning it because it has been there a while. If it was wrong on day one, it will be wrong, trusted, for months.

A reviewer looking at new context should ask three questions:

- **Is this real?** Does the rule describe the repo as it actually is, or as someone thinks it should be? "We always use `X`" and "we mostly use `X` and also `Y` in two places" are different claims, and the agent will act on the first one.
- **Is this current?** Will this line still be true after the next refactor you can see coming? If the thing it describes is about to change, don't write the rule yet; write it after.
- **Is this helpful for the next session?** A rule that an experienced engineer would never need, and that a new agent session would never violate, is noise. Noise crowds out signal in a finite context window.

For hooks and slash commands, add a fourth question: **what does this do when it fails?** A hook that blocks a commit and prints nothing useful is worse than no hook. A slash command that silently produces the wrong output is worse than a handwritten note.

## Measuring whether it worked

Context changes are easy to add and hard to evaluate. The trap is assuming that because you wrote a rule, the next session is better. You need signal that the rule fired, that it fired on the right thing, and that it prevented what it was supposed to prevent.

**Hard signals** are the ones to trust:

- Did the agent still ask the question `CLAUDE.md` was supposed to preempt? If so, the rule is in the file but not in the agent's attention — it is probably buried, poorly phrased, or at the wrong altitude.
- Did the hook block the thing it was supposed to block? Check the logs. If it never fires, either the condition is wrong or the thing it guards against never happens.
- Did the slash command produce output that still needed the same edits every time? Then the command's template is wrong and you have been patching it by hand instead of fixing it.

**Soft signals** are tempting and unreliable:

- "The session felt faster." Maybe it did. Confirmation bias is strong here — you wrote the rule, you want it to help, you remember the hits and forget the misses. Treat subjective speed as a hypothesis, not a result.

The cheapest way to make hard signals accumulate is to write them down. Keep a short log in the repo — call it `docs/context-log.md` or similar — and when a context change lands, note what you expected it to change and, a week later, what actually changed. Over a few months this becomes the most useful document in the module.

A log entry does not need to be long. Three or four lines is enough:

```
2026-11-18  Added CLAUDE.md note about running migrations in a tx.
Expected:   Agents stop asking "should I wrap this in a transaction?" on DB changes.
Observed:   Two subsequent sessions did not ask. One session (payments) still asked;
            that file is far from where the rule sits. Moving the rule closer.
```

That entry is worth more than a paragraph of theory. It tells the next person which context change produced which observable difference, and it leaves a record when a rule needs to move.

## Deprecating stale context

A rule that no longer fires is worse than a missing rule. The agent trusts it anyway. You have to actively look for the dead rules — nothing will remove them for you.

Three concrete heuristics:

- **A skill that has not been invoked in two months should be reread or deleted.** If it is still accurate, fine — leave it and note the review date. If it describes something that no longer exists, delete it today.
- **A hook that fires on everything should be narrowed or removed.** A hook that blocks 90% of what it sees is training everyone to `--no-verify` their way around it, which is strictly worse than not having the hook at all.
- **A `CLAUDE.md` section nobody edits for six months in an actively changing part of the repo is suspicious**, not venerable. Check whether the code it describes has moved out from under it.

Deprecation should be a normal PR, with the same review discipline as addition. "Remove rule X, it no longer applies because Y" is a complete and acceptable PR description.

## The analogy that keeps this honest

Context is a kind of test fixture for agent work. Like a fixture, it sets up a known starting state before the real work begins. Like a fixture, it drifts if nobody owns it — the thing it models changes, and the fixture doesn't. Like a fixture, it compounds in value when it is maintained: the more accurate it is, the less work each individual test (or each individual task) has to do.

And like fixtures, bad ones are costly in a particular way: they don't just fail to help, they actively mislead. A green test with a broken fixture is a worse signal than no test at all. A session that reads a confident-sounding but stale `CLAUDE.md` is a worse starting point than a session that reads nothing.

Own the fixtures. The agent cannot.

## Summary

- Repo context lives in git, branches with the code it describes, and is reviewed in the same PR. An out-of-date rule is a lying comment.
- The time to review a context rule is when it is first added — once it has sat there a while, nobody will question it.
- Measure with hard signals: did the question stop being asked, did the hook fire, did the command produce clean output? Treat "it felt faster" as a hypothesis.
- Prune aggressively. A skill unused for two months, a hook that fires on everything, and a stale `CLAUDE.md` section are all liabilities.
- Context is a test fixture for agent work: compounds when maintained, poisons when neglected.
