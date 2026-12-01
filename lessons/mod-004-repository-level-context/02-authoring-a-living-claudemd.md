# 02 — Authoring a Living CLAUDE.md

A repository-instructions file is the single highest-leverage artifact in agent-assisted work. It is the context the agent loads before it reads your brief. Get it right once, and every task in the repo gets cheaper.

This chapter uses **CLAUDE.md** as the running example because it's the Claude Code convention, but the file-name varies across tools. Cursor reads `.cursor/rules`. GitHub Copilot's coding agent reads `.github/copilot-instructions.md`. A growing cross-tool convention is `AGENTS.md`. The shape is portable; the file-name is not. Pick the one your tool reads, or keep the content in one place and symlink.

## Why this matters

Every brief you write without a repo-instructions file is carrying context across the gap by hand. You re-explain the test command. You re-explain the naming convention. You re-explain the one directory the agent shouldn't touch. Four tasks in, you have written the same five sentences four times, and the fifth time you'll forget one of them and the agent will "helpfully" add a dependency your team removed last quarter.

The repo-instructions file moves that context out of your head and into the repository, where every agent in every future task can read it without you being in the room. It is the difference between delegating and babysitting.

## What belongs in the file

A good repo-instructions file is dense, specific, and agent-shaped. Six sections earn their space.

### Architecture tour

A short map of the repo. Top-level directories, what each one owns, where the seams between them live. Three sentences per directory is often enough. The agent is not reading this to understand your architecture in depth; it is reading it to know which folder to open when the brief says "add a handler for X."

If your repo has a non-obvious seam — a code generator, a vendored fork, a module that's loaded dynamically — name it here. The agent will not infer it from file layout.

### Conventions the team enforces in review

The rules that come up in pull-request comments. Naming (snake_case or camelCase, where). Error handling (do you return errors, raise, or wrap?). Where types live (co-located with the code, or in a `types/` module?). Logging style. Import ordering. If your team has ever asked for a change on these in review, write it down.

The heuristic: if you've made the same review comment twice, it belongs in CLAUDE.md. The agent cannot absorb a convention by osmosis.

### Test commands

Exact commands. Not "run the tests" — the literal invocation.

Include two paths:

- **The fast path.** The command the agent should run on every change. Unit tests, lint, type-check. Seconds to a minute.
- **The full path.** The command to run before a diff is considered done. Integration tests, slower suites, anything that touches a network or a fixture.

If the fast path has flags the agent should use — a parallel flag, a watch-off flag, a focused-test pattern — write them in. The agent will not guess your flags.

### Security boundaries

What the agent must not touch. Where secrets live (and that they are not to be read, copied into logs, or hard-coded). Which config files are injected at deploy time rather than edited in-repo. Which directories contain generated code that should not be hand-edited. Which third-party vendored trees are off-limits.

This section is a safety rail. The agent will read any file in the repo that isn't explicitly out of bounds; being explicit is cheaper than a close call.

### Non-goals

What this repo deliberately *doesn't* do. A one-line list of patterns the team has considered and rejected: "we do not use an ORM here," "we do not add runtime dependencies without a team discussion," "this service does not own user data — it reads from the user service."

Non-goals exist because agents are helpful by default. Without this section, an agent asked to "clean up the data layer" may volunteer an ORM you removed deliberately two quarters ago. Writing down the rejections closes the door.

### Taste calls

The small arbitrary decisions that aren't universal truths. "We use tabs." "We do not use the Options pattern here, we pass structs." "We prefer explicit returns over named ones." These are the places a reasonable agent, trained on a world of reasonable code, will disagree with you — and will keep disagreeing every task until you write the call down.

Flag them as taste, not as dogma. The agent doesn't need the justification; it needs the rule.

## A skeleton to start from

Keep it short. One page beats ten pages of aspirational prose. A workable starting shape:

```markdown
# CLAUDE.md

## Architecture
- `<path/to/api>/` — HTTP handlers; one file per route group.
- `<path/to/domain>/` — business logic; no I/O here.
- `<path/to/store>/` — database access; all SQL lives here.
- Seam: <describe the one non-obvious seam>.

## Conventions
- Naming: <rule>.
- Errors: <rule>.
- Types live in <location>.

## Test commands
- Fast: `<exact command>`
- Full: `<exact command>`

## Security
- Secrets: <where they live, and that they are read-only>.
- Do not edit: `<path>`, `<path>`.

## Non-goals
- <thing this repo deliberately does not do>.

## Taste calls
- <small arbitrary decision>.
```

That skeleton is fifteen lines of real content. It is enough to start. Grow it from there, one review comment at a time.

## How to author one

**Start small.** A one-page file that is accurate beats a ten-page file that is half-stale. The agent reads the whole thing; every line costs attention and risks contradiction with another line.

**Write it from the agent's point of view.** If the agent could ask one question before starting, what would it ask? "Where do handlers live?" "What's the test command?" "Can I add a dependency?" Each answered question is a candidate section. You are not writing onboarding for a human; you are writing the context a competent-but-amnesiac colleague needs on turn one.

**Harvest it from review comments.** The best source of CLAUDE.md content is the comments you've left on pull requests. Any comment you have written twice is a convention; any convention is a line in the file. This also keeps the file grounded in what your team actually enforces, not what you wish you enforced.

**Treat it as living.** When a convention changes, the file changes in the same commit. A stale line is worse than a missing line, because the agent will trust it and act on it. Review the file the way you review a dependency manifest: periodically, with intent, and whenever it bites you.

## The anti-pattern

The most common failure is a wall of text copied out of the team's onboarding doc. Onboarding docs are written for humans learning a codebase over weeks. They include history, rationale, team culture, and "here's who to ask about X." None of that helps an agent produce a correct diff on turn one.

The repo-instructions file is not onboarding. It is the operating manual for the one colleague who reads the whole thing every time, remembers it perfectly for the duration of a task, and forgets it entirely when the task ends. Write for that colleague. Dense, actionable, specific.

If a section reads like it belongs in a wiki, it probably does — move it there and link it only if an agent would need it. Prose that is not actionable in an agent turn is noise in this file.

## Summary

- The file-name varies across tools (CLAUDE.md, `.cursor/rules`, `.github/copilot-instructions.md`, AGENTS.md); the shape is portable.
- Six sections earn their space: architecture tour, conventions, test commands, security boundaries, non-goals, and taste calls.
- Start small, write for the agent, harvest from repeated review comments, and keep it living — stale lines are worse than missing ones.
- The anti-pattern is pasting onboarding prose. The file is an operating manual, not a welcome packet.
- One accurate page beats ten aspirational ones; every line costs the agent attention.
