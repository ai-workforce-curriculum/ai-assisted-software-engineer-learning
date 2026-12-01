# 07 — The Repo-Context Ownership Model

Context is cheap to write and expensive to maintain. The reason mature AI-assisted teams keep their context clean is not discipline — it is that they agree, in advance, on *who owns which layer*. When a rule drifts into the wrong layer, the system still works, but every team pays a small tax forever. This chapter names the three layers and gives you one question to ask before you add anything.

## Why this matters

Anyone can write a CLAUDE.md line, a skill, a hook, or a slash command. That is the point of this stack — it is open at every layer. But "anyone can write it" is not the same as "anyone should write it." A rule written at the wrong layer has three failure modes: it does not apply widely enough, it drifts out of sync with the layer that should have owned it, or it makes a taste call on behalf of people who did not agree. The fix is not more review. The fix is knowing the layer before you start typing.

## The three layers

Every piece of agent-facing context in a real organization lives in one of three places. The names vary; the layers do not.

### Individual engineer

**What it owns.** Your personal preferences, your local-only hooks, scratch slash commands you have written for yourself but not yet proposed for the team, your personal notes file, your keybindings, your dotfile-style tweaks. This is the layer where you experiment.

**Where it lives.** In your home directory under `~/.claude/` or the equivalent for your harness, or inside a gitignored path in the repo (for example `.claude/local/`). Nothing here is committed. Nothing here is reviewed. Nothing here applies to anyone but you.

**Example.** You prefer the agent to always summarize its plan before editing. You add that instruction to your personal notes. That is an individual-layer rule — until you can show it helps enough people that the team should adopt it.

### Team (the codebase owners)

**What it owns.** `CLAUDE.md`, shared skills, shared slash commands, repo-level hooks, security gates specific to this codebase, the test-run command, the deploy command, the names of the production branches, the deprecations in flight, the review conventions.

**Where it lives.** In the repo, under version control, modified through pull requests, reviewed by the same people who review code. If a new teammate clones the repo, this layer shows up on their disk automatically.

**Example.** "Database migrations must include a rollback script, and the review gate checks for the file." That is a team rule. It applies to every engineer on this codebase and to every agent run against it.

### Platform team

**What it owns.** The harness configuration itself; default skills shipped to every repo in the org; organization-wide pre-tool-use policies; secret-scanning hooks; the slash-command catalog surfaced to every engineer; defaults that enforce legal, security, or compliance posture.

**Where it lives.** In a platform-controlled repo, deployed through the harness distribution — typically a settings file the harness reads before it reads the repo. Individual teams do not edit this layer directly. They request changes, or they are overridden by it.

**Example.** A pre-tool-use hook that blocks any shell command containing a plausible AWS secret-access-key pattern. Every engineer, every repo, every run — one implementation, owned centrally.

Not every organization has a platform team yet. If yours does not, the top two layers are the whole picture, and the moment a platform-shaped rule appears, that is a signal to start one — not to keep stuffing it into individual repos.

## Why the distinction matters

Each misplacement has a specific failure mode. Learn to recognize them.

**Individual rule that should be a team rule.** You keep correcting the agent to use the repo's internal logger instead of `print`. The correction is in your personal notes, so it works for you. Half the team's pull requests still land with `print` calls, and reviewers catch some and miss others. The rule needed to be in `CLAUDE.md`. By keeping it personal you paid the cost of being right without giving anyone else the benefit.

**Team rule that should be a platform rule.** Three teams each write their own secret-scanning hook. Two of them handle AWS keys. One of them also handles Stripe keys. None of them handle the new token format your security team rolled out last month. A platform hook would have covered all of them with one implementation and one update path. By keeping it at the team layer, every codebase now has subtly different security posture, and the gaps are invisible until an incident surfaces them.

**Platform rule that should be a team rule.** The platform team ships a default skill that dictates test file naming — `test_foo.py` for every repo. One team's convention is `foo_test.py`. They now either rename every file in their codebase to match a stranger's taste, or they file a bug against the platform team to opt out, or they ignore the skill and their agent starts producing mismatched filenames. None of those outcomes are good, and all of them were caused by a taste call being made at the wrong altitude.

The pattern: **rules get worse the farther they sit from the people who feel their consequences.** A security rule felt by the whole org belongs at the platform layer. A convention felt by one codebase belongs at the team layer. A preference felt by one engineer belongs at the individual layer. The cost of putting a rule one layer too high is friction. The cost of putting it one layer too low is drift.

## The promotion path

The layers are not fixed. A rule earns its place by proving itself first at a narrower scope.

The usual direction is upward:

1. You add a personal correction. The agent keeps missing a convention and you stop retyping the fix.
2. Over a few weeks you notice teammates making the same correction. You propose it as a `CLAUDE.md` line in a pull request. The team debates and merges it.
3. The rule turns out to apply to every codebase in the org — maybe it is a logging standard, maybe a compliance requirement. The platform team picks it up and ships it as a default.

Each move earns broader scope by proving it in practice first. Nothing about this is theoretical: an unproven rule promoted straight to the top is how platform teams end up owning rules no one wanted.

The reverse direction is real too and worth watching for. If a platform default is being quietly ignored by every team — if people are writing workaround skills, or the hook is disabled in half the repos, or the catalog entry has no callers — that default is wrong. It belongs lower. Sometimes it belongs nowhere. Treat *silent non-compliance* as data, not as a discipline problem.

## The question to ask

When you catch yourself about to add a line of context — a `CLAUDE.md` entry, a skill, a hook, a slash command — stop and ask:

> **At what layer does this belong?**

Answer before you write the file. Three sub-questions help:

- **Who feels the consequences if this rule is wrong?** Me alone? One team? Everyone? That is your layer.
- **Who should be able to change this rule later?** Me alone? A pull request reviewer? A platform team ticket? That is also your layer.
- **Have I seen this problem more than once, outside my own work?** If no, start at the individual layer. Promote only after you have evidence.

The question costs ten seconds. The cleanup for a misplaced rule — a `CLAUDE.md` bloated with personal preferences, a platform default no one follows, a security hook duplicated across five repos — costs weeks.

## Summary

- Context lives in three layers: **individual engineer**, **team** (the codebase owners), and **platform team** (if your org has one). Each layer owns a different scope of concern.
- Rules placed too high make taste calls for people who did not agree; rules placed too low fail to apply widely enough and drift over time.
- The promotion path is upward: personal correction, then team rule, then platform default — each step earned by proving it in practice first.
- Silent non-compliance with a higher-layer rule is a signal that the rule belongs lower, not that the team lacks discipline.
- Before you write any piece of context, ask one question: **"At what layer does this belong?"** Answer it before you touch the file.
