# 03 — Skills Encode Workflows, Not Prompts

A **skill** (sometimes called a custom agent, a command, or a recipe, depending on the tool) is a reusable unit of behaviour you teach your agent. The temptation is to treat it as a saved prompt — paste in your favourite instructions, give them a name, done. That is not what a skill is for. A skill encodes a **workflow**: an ordered series of steps, often with tool calls, that the agent follows the same way every time.

## Why this matters

The brief you write by hand is one-shot. You wrote it, the agent ran it, and the context evaporated. The tenth time you write the same brief for the same procedure, you are paying the cost of re-remembering, re-typing, and re-reviewing a thing you already know works. Worse, each hand-written copy drifts — a step gets dropped, an acceptance criterion gets softened — and you end up debugging the brief instead of the code. A skill fixes that by moving the procedure out of your head and into the repo, where it can be read, reviewed, and improved like any other asset.

## The tool landscape

The design shape is the same across products; the invocation syntax differs. The three worth knowing by name:

- **Claude Code skills** — markdown-defined procedures the agent can invoke during a session, usually alongside optional helper scripts. <!-- needs-research: confirm the canonical skills directory, frontmatter schema, and invocation syntax for Claude Code. -->
- **GitHub Copilot Custom Agents** — named agents with their own instructions and tool permissions, invokable by name inside a Copilot session. <!-- needs-research: confirm the current configuration path and schema for Copilot Custom Agents. -->
- **Cursor custom agents** — editor-side agents with pinned instructions and tool access, scoped to the workspace. <!-- needs-research: confirm Cursor's current custom-agent configuration file and schema. -->

Codex CLI and Aider expose similar ideas under different names (reusable commands, scripted modes). The exact filename, frontmatter, and invocation differ. The design question — *what workflow am I encoding, and in what order?* — does not.

A useful working definition: **a skill is a markdown file plus optional scripts** that the agent reads when invoked, and that tells it how to do one specific job.

## When a workflow is a good candidate for a skill

Three honest tests. If a workflow fails any of them, it is not ready to be a skill yet.

- **You have briefed the same multi-step procedure three or more times.** Twice is a coincidence. Three times is a pattern. Before that, you do not know the shape well enough to write it down well.
- **The procedure is deterministic enough that a checklist would cover it.** If the right next step depends on judgment the agent cannot make, a skill will make the wrong call confidently. Workflows with branches are fine; workflows with "it depends on the situation" are not.
- **The output of each step is reviewable before the next step runs.** The engineer must be able to stop the skill partway through and look at what it produced. A skill that runs end-to-end and only surfaces a final diff is just a bigger, slower brief.

If a candidate workflow passes all three, write the skill. If not, keep briefing it by hand — the cost of a premature skill is higher than the cost of a tenth brief.

## The anatomy of a well-designed skill

Five parts, in order:

1. **A name that describes the workflow, not the topic.** `release-note-draft` is a workflow. `release-notes` is a topic. The first tells the agent and the reader what will happen; the second only hints.
2. **A short description of when to invoke it.** One or two sentences. This is what the agent (and your teammate) reads to decide whether this skill is the right one for the current task.
3. **The steps, explicit and in order.** Numbered. Each step is one verb and one object. "Read the changelog since the last tag." "Group commits by subsystem." Not "handle the changelog".
4. **Any scripts or tool calls it is allowed to make.** If the skill shells out to `git log` or a custom script in `scripts/`, name it. Allow-listing the tools is part of the design, not an afterthought.
5. **Inputs it needs and outputs it produces.** What must the engineer supply when invoking? What file, diff, or text does the skill leave behind? If the output is "a draft file at `docs/releases/DRAFT.md`", say so.

A sketch, generic enough to port between products:

```markdown
---
name: release-note-draft
description: Draft release notes between the last tag and HEAD. Stops for review before posting.
---

1. Run `git log <last-tag>..HEAD --no-merges` and read the result.
2. Group commits by subsystem using the path prefixes in `docs/subsystems.md`.
3. Draft prose for each group in `docs/releases/DRAFT.md`.
4. Stop. Print the path to the draft and wait for the engineer.
```

<!-- needs-research: confirm frontmatter keys and whether a `tools:` allow-list is standard in the target skill format. -->

Three things to notice. The name is a workflow (`release-note-draft`), not a topic (`releases`). Step four is an explicit stop — the skill hands control back before anything leaves the repo. And the inputs (last tag, subsystem map) and output (a draft file at a known path) are named.

## Design pitfalls

Four failure modes to watch for. The first three are the ones most teams hit on their first skill; the fourth is subtler.

- **Prompt-in-a-file.** You paste a long paragraph of instructions, add a name, and ship it. There are no numbered steps, no named inputs, no named outputs. The agent still has to interpret the paragraph from scratch each time, and the drift you were trying to prevent comes back inside the skill itself. If the body of your skill reads like a brief, it is one.
- **Too general to ever fire.** A `refactor-anything` skill sounds powerful and will be invoked approximately once per quarter, and when it is, it will add no value over a hand-written brief. Skills earn their keep by being specific. Prefer `extract-handler-into-service` over `refactor`.
- **Hiding the review step.** A skill that reads, edits, tests, commits, and pushes in one invocation is not a workflow — it is an autopilot. The whole point of this chapter is that the engineer can still see each step. Put the stop in. Make the skill explicitly pause before anything irreversible.
- **The living-document trap.** A skill is code. It needs the same review and the same change log as any other repo asset. A skill nobody has updated in six months, that references a build step that no longer exists, is worse than no skill at all — because the agent will follow it confidently.

## A worked example in prose

Take the `release-note-draft` sketch above. The first time you cut a release, you brief by hand: "Read the git log since v1.3.0. Group by subsystem — we have `api/`, `worker/`, and `web/`. Draft one paragraph per subsystem. Don't post anything; leave me a draft." The agent does it, you review, you ship.

The second release, you write a shorter brief that leans on the first. By the third, you notice you are copy-pasting the subsystem list. That is the signal. Promote the procedure to a skill, add the subsystem list to a file the skill can read, and invoke it by name next time. The skill does not replace your review — it replaces the re-briefing. The review is still yours.

## Summary

- A skill encodes a workflow — an ordered procedure — not a saved prompt. If the body reads like a paragraph, it is not a skill yet.
- Promote a workflow to a skill only after you have briefed it three times, it is checklist-shaped, and each step is reviewable.
- A well-designed skill has a workflow-shaped name, a one-sentence trigger description, explicit ordered steps, an allow-list of tools, and named inputs and outputs.
- The review step belongs in the engineer's hands, not inside the skill. A skill that runs end-to-end with no stop is autopilot, not workflow.
- Skills are code. Review them, update them, and delete the ones that stop firing.
