# Module 004: Repository-Level Context — CLAUDE.md, Skills, Hooks, and Custom Commands

> **Role:** AI-Assisted Software Engineer · **Level:** L20 · **Estimated effort:** ~16 hours (reading + exercises)

Mod-001 through mod-003 taught you to run, brief, and review a single task. This module moves the stable parts of that work out of the brief and into the repository. When session-persistent context is right, briefs get shorter and first diffs get closer to shippable.

## Learning objectives

By the end of this module you will be able to:

- Distinguish per-task context (what lives in each brief) from session-persistent context (what lives in the repo and the agent harness configuration).
- Author a living CLAUDE.md (or equivalent repo-instructions file) for a real repo: architecture tour, conventions, test commands, security boundaries, non-goals, taste calls.
- Design and ship a repository skill or custom agent that encodes a repeated repo workflow — a workflow, not a prompt.
- Design and wire hooks (pre-commit, pre-tool-use, stop, notification) that encode team norms the agent would otherwise need to be reminded of every session.
- Design slash commands that collapse a common five-step task into a one-shot invocation.
- Treat context as code: version it, review it, and measure whether the next session is actually better than the one before.
- Carve a repo-context ownership model between individual engineer, team, and platform team.

## Chapters

Read in order. Each takes 10–20 minutes.

1. [**01 — Context Lives in Two Places**](01-context-lives-in-two-places.md) — per-task context versus session-persistent context, the four surfaces where repo-level context lives, and the payoff for the investment.
2. [**02 — Authoring a Living CLAUDE.md**](02-authoring-a-living-claudemd.md) — the six sections that earn their space, a skeleton to start from, and the onboarding-prose anti-pattern.
3. [**03 — Skills Encode Workflows, Not Prompts**](03-skills-encode-workflows-not-prompts.md) — when a workflow earns a skill, the anatomy of a well-designed one, and a worked release-notes sketch.
4. [**04 — Hooks as Team Norms**](04-hooks-as-team-norms.md) — pre-tool-use, pre-commit, stop, and notification hooks; when to fail-closed and when the hook forest kills itself.
5. [**05 — Slash Commands as One-Shots**](05-slash-commands-as-one-shots.md) — when to collapse a repeated prompt into a command, how skills and commands differ, and a worked scaffold-endpoint-test sketch.
6. [**06 — Context as Code**](06-context-as-code.md) — versioning, reviewing, measuring, and retiring stale context before it starts lying.
7. [**07 — The Repo-Context Ownership Model**](07-the-repo-context-ownership-model.md) — what the engineer owns, what the team owns, what the platform team owns, and the promotion path between them.

## Exercises

Do them in order. Each exercise lands one artifact in a real repo. The point is the artifact plus a short write-up, not just the artifact.

- [**Exercise 01 — Write a CLAUDE.md**](exercises/exercise-01-exercise-01-write-a-claudemd.md) — author a one-page repo-instructions file and run one task with it and one without. 3 hours. Output: a committed CLAUDE.md plus a before/after comparison.
- [**Exercise 02 — Encode a Repeated Correction as a Skill**](exercises/exercise-02-exercise-02-encode-a-repeated-correction-as-a-skill.md) — turn a correction you've issued three times into a committed skill. 3 hours. Output: a committed skill file plus a before/after write-up.
- [**Exercise 03 — Wire a Stop Hook**](exercises/exercise-03-exercise-03-wire-a-stop-hook.md) — a session-end hook that produces one useful artifact every time. 2 hours. Output: a committed hook script plus one recorded artifact.
- [**Exercise 04 — Design a Slash Command**](exercises/exercise-04-exercise-04-design-a-slash-command.md) — collapse a 3–5-turn repeated task into one invocation. 2 hours. Output: a committed command plus three recorded invocations.

## Resources

- [`resources.md`](resources.md) — primary documentation for each tool's repo-instructions file, skill system, hook system, and slash-command system, plus git-hooks references and pointers to other modules in this track.

## Before you move on

- Keep each committed artifact (CLAUDE.md, skill, hook, slash command) under version control in the repo it governs. Context that isn't committed isn't shared.
- Review your context files the way you'd review product code: diff them, ask whether each line is current, and delete anything that no longer fires. A stale rule is worse than a missing rule.
- Return to [`CURRICULUM.md`](../../CURRICULUM.md) for the next module.
