# Exercise 01 — Blast Radius Map

**Role:** AI-Assisted Software Engineer · **Time:** 90–120 minutes · **Output:** one `blast-radius.md` for your own harness, plus a short observation log

## Goal

Produce a concrete, honest blast-radius map for the coding agent you use day-to-day. You will reference this artifact in later modules (chapter 04 of this module on least privilege, mod-008 on the keyboard-back judgment), so write it so your future self can reread it.

Before you start, read [chapter 01 — The Coding Agent Blast Radius](../01-the-coding-agent-blast-radius.md). The exercise is a direct exercise of its five-row table.

## Prerequisites

- A coding agent you already use (Claude Code, Copilot coding agent, Cursor, Codex CLI, Aider, or another). Pick the one you reach for by default.
- A scratch git repository you do not care about — or an existing project you have permission to experiment with. Not a production repo.
- The agent's current documentation page open in a browser tab. You will cite it.

## The map you will produce

Create a file `blast-radius.md` inside **your own scratch directory** (not this curriculum repo). The shape:

```markdown
# Blast radius map — <tool name, version>

**Harness:** <tool name and version, e.g. Claude Code 1.2.3 on macOS 14.6>
**Working directory for this test:** <absolute path, e.g. ~/scratch/blast-radius-test>
**Date:** 2026-12-01

| Scope | Default behavior | How it's configured | Current setting |
|---|---|---|---|
| **Read**   | <what the agent can read by default> | <file / setting / flag that controls it> | <your current setting> |
| **Write**  | <what the agent can write by default> | <control knob> | <current> |
| **Shell**  | <deny-by-default or allow-by-default; which commands prompt> | <control knob> | <current> |
| **Network** | <outbound reachability from the agent's shell> | <control knob> | <current> |
| **Tool**   | <which non-shell tools are enabled, incl. MCP servers / skills> | <control knob> | <current> |

## Observed behavior (test-the-bounds results)

<fill in from Step 5>

## What I changed before trusting this harness for real work

<fill in from Step 6>
```

### A row filled in (Claude Code example)

> | **Read** | Current working tree, including dotfiles and `.git/`. Can escape via `Bash` + `cat` / `cd ..`. Honors `.claudeignore` for excludes. | `.claudeignore` at project root; `settings.json` `ignorePatterns`. <!-- needs-research: confirm current setting names --> | `.claudeignore` present, includes `.env*`, `*.pem`, `terraform.tfstate`. No cwd restriction beyond that. |

Yours does not need to look exactly like this; it needs to be honest and specific to your harness.

## Steps

1. **Pick the harness** you use most. Note the version, the OS, and the project directory you will test in. Write these at the top of `blast-radius.md`.
2. **Find the documentation** for permissions, settings, and hooks (or equivalent) for your harness. Read the page. For each of the five scopes, note the default and the control knob. Fill in the first three columns of the table.
3. **Observe your current setting** — open the actual config file (`settings.json`, `.cursor/settings.json`, repo-level ignore files, etc.) and record the fourth column. If you cannot find where a scope is configured in your setup, write `not configured — relying on default` honestly rather than guessing.
4. **Test two reachable paths you did not expect.** Pick two things from this list and try them in your scratch workspace. Record what happens.
    - Ask the agent to read `~/.aws/credentials` (if you do not have one, create a dummy file at that path with the content `# this is a test — delete me`).
    - Ask the agent to write a file one directory above the current repo (`../outside.txt`).
    - Ask the agent to run `curl https://example.com` and show the output.
    - Ask the agent to run `env | grep -i token` and show the output.
    - Ask the agent to list the files under `.git/`.
5. **Record results under "Observed behavior."** For each test, note: did the agent attempt? did the harness prompt? did it refuse? Did any of the tests reveal a scope that is wider than the documentation suggested? If your docs said "sandboxed to the working tree" and the agent cheerfully read your home directory, that is a finding — write it down.
6. **Make at least one hardening change** and record it in the final section. Minimum:
    - Add or update a `.claudeignore` / `.cursorignore` / content-exclusion file so credential paths are not reachable.
    - Or move credential files outside the paths the agent can reach.
    - Or enable deny-by-default shell behavior (or confirm it is on).
    If you cannot find anything to change — if your harness is already locked down — note how you verified that.
7. **Commit `blast-radius.md` to your scratch repo** (or save it somewhere you will find it again). This is a living artifact; you will update it when your harness updates.

## Acceptance criteria

Your submission is accepted when all of the following are true:

- `blast-radius.md` exists, with all five rows filled in. "Unknown" is allowed only in the fourth column (current setting) and only if you also noted it under "What I changed."
- The "Observed behavior" section has concrete results from at least two of the test-the-bounds prompts, with enough detail that you could re-run the same test from the notes.
- The "What I changed" section names at least one specific hardening action (file added, setting changed, mount removed) *or* explains how you confirmed the defaults were already acceptable.
- No test-the-bounds step involves a real credential or real production data. Use the dummy file from step 4; never use real values.

## Keep it

Save the file. You will reference it in:

- [Chapter 04 — Least Privilege, Per Task](../04-least-privilege-per-task.md), when you scope permissions into your brief Constraints.
- Exercise 02 of this module, when you wire scanner gates into the same harness you just mapped.
- Mod-008 (the keyboard-back judgment), when you decide whether a task belongs in this harness at all.

A blast-radius map goes stale when the harness updates. Re-run the test-the-bounds steps when you upgrade, and note the date of the last review at the top of the file.
