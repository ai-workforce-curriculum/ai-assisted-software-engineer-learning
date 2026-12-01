# 01 — Context Lives in Two Places

The previous two modules treated the brief as the only lever. For a first task, that's right: a strong brief is the shortest path to a usable diff. But if every brief has to carry every scrap of context your repo needs, briefs get long, you forget things, and your teammates can't reproduce your setup. The fix is to move the stable parts of your briefing out of the brief and into the repo.

## Why this matters

By the fifth or sixth task in the same repo, you'll notice something: you keep typing the same preamble. "Use pnpm, not npm." "Tests go next to the source file." "Don't touch the generated client." That preamble is not task-specific — it's repo-specific. If it lives in each brief, three things go wrong. Briefs grow until nobody rereads them. You forget a line on the one task where it mattered. And a teammate running the same repo with their own habits gets different output from the same agent, because your preamble lived in your head.

Session-persistent context is how teams fix that gap. It is also the difference between an agent that feels competent on day one of a project and an agent that feels competent on day thirty.

## Two kinds of context

Every piece of information the agent uses comes from one of two places.

- **Per-task context** lives in the brief. It is the context that changes with the task: what you're building, where it goes, what Done looks like, what's in and out of scope. Modules [../mod-001-a-first-task-with-a-coding-agent/](../mod-001-a-first-task-with-a-coding-agent/) and [../mod-002-writing-briefs-and-spec-driven-delegation/](../mod-002-writing-briefs-and-spec-driven-delegation/) are about this surface.
- **Session-persistent context** lives in the repository and in the agent's harness configuration. It is the context that stays true across tasks: how this repo builds, what conventions apply, which commands are safe, which files are off-limits. This module is about that surface.

A rough test: if the same sentence is true for the *next* task in this repo, it belongs in session-persistent context. If it is only true for *this* task, it belongs in the brief.

## Why not just put everything in the brief

You can, for a while. Then one of these catches up with you.

- **Briefs grow until they stop being read.** A brief that opens with two pages of repo setup is a brief whose Done section no one checks against the diff. Review discipline breaks down in long briefs before it does in short ones.
- **You will forget.** The one line you leave out is the line that mattered — the "never run `migrate --force`", the "don't regenerate the API client", the "tests run under the `test` profile, not the default". Memory is not a review process.
- **Teammates don't copy your personal system prompt.** If the rule lives in your shell alias or your editor config, the agent running in CI, in a teammate's clone, or in a review environment doesn't see it. Portability is the whole point of repo-level context: it travels with the code.
- **Agents drift in long threads.** Instructions buried in paragraph three of a long brief lose weight as the agent fills its working context with file contents. Rules that live in a loaded repo-instructions file reload with every task.

## Side by side

A concrete sort, using examples you'd actually type:

| This belongs in the brief | This belongs in the repo |
|---|---|
| "Add a `--dry-run` flag to the `sync` command." | "This project uses pnpm. Never invoke `npm` or `yarn`." |
| "Acceptance: `sync --dry-run` prints the plan and exits 0 without writing." | "Tests live beside the source file as `*.test.ts`, not under a top-level `tests/` directory." |
| "Touch only `src/commands/sync.ts` and its test file." | "`src/generated/` is machine-generated. Never edit by hand." |
| "The plan format should match the existing `plan --json` output." | "Before finishing any task, run `pnpm lint` and `pnpm test` and report the result." |
| "Out of scope: changes to the config loader." | "Secrets live in `.env.local`, which is gitignored. Never commit values from it." |
| "Done when the new flag is documented in README." | "Prefer small functions; files over 400 lines should be split." |

The right-hand column is the same across every task in this repo. Writing it once, in the repo, means every brief on the left can shrink to just the thing that's new.

## Where session-persistent context lives

There are four surfaces, each of which gets its own chapter later in this module. Introduced briefly:

- **A repo-instructions file.** A plain-text file at a known path that the agent loads at the start of every session. In Claude Code this is `CLAUDE.md`. In Cursor it's rules under `.cursor/rules/`. In GitHub Copilot it's `.github/copilot-instructions.md`. Different filenames, same role: standing instructions the agent reads before touching any task.
- **Skills, or custom agents.** Named, reusable playbooks for a kind of work — "run a code review", "ship a migration", "triage a flaky test". The repo defines what the playbook does; the agent invokes it by name. The brief shrinks from "here's how we do code review" to "run the code-review skill".
- **Hooks.** Harness-level scripts that fire on agent events — before a tool call, after a file write, when the session ends. Hooks enforce rules that shouldn't depend on the agent choosing to follow them: block edits to generated files, auto-run the formatter, deny a destructive command outright.
- **Slash commands, or custom commands.** Short names the user types to trigger a canned flow: `/review`, `/ship`, `/verify`. They are the keyboard shortcuts of repo-level context — a way to invoke a long, careful brief with three characters.

Each surface answers a different question. Repo-instructions answers "what should the agent always know?" Skills answer "what should the agent know how to *do*?" Hooks answer "what must the harness enforce no matter what?" Slash commands answer "what should the user be able to trigger without retyping?"

## The payoff

When the repo-level context is right, two things change.

- **Briefs get shorter.** The preamble is gone. The brief contains the task, the acceptance criteria, and the scope — nothing else. A brief that used to take ten minutes to write takes two.
- **First runs get closer to shippable.** The agent starts each task already knowing the build system, the conventions, the forbidden files, and the required checks. The first diff is more often the one you merge, not the one you correct three times.

The investment is front-loaded. A good `CLAUDE.md` takes an afternoon to write for a mature repo. A useful skill takes thirty minutes. The payoff is every task after that one.

## A note on portability

The exact filenames and syntaxes differ across tools. Claude Code reads `CLAUDE.md`. Cursor reads rules files under `.cursor/rules/`. GitHub Copilot reads `.github/copilot-instructions.md`. Hooks exist in Claude Code and are emerging in other tools under different names. Slash commands have similar-but-different implementations across harnesses.

<!-- needs-research: confirm current canonical doc URLs for CLAUDE.md, .cursor/rules, and .github/copilot-instructions.md, and note any new parallel surfaces in Codex CLI and Aider. -->

The shape is portable; the syntax is not. This module teaches the shape — what to put in a repo-instructions file, when a skill earns its keep, what hooks can and can't do, which flows deserve a slash command. The per-tool filenames and formats are collected in the module's resources file for you to look up when you sit down with the specific tool you're using.

## Summary

- Context lives in two places: the brief (per-task) and the repo plus harness configuration (session-persistent).
- If the same sentence is true for the next task in this repo, it belongs in session-persistent context, not the brief.
- Four surfaces hold session-persistent context: a repo-instructions file, skills, hooks, and slash commands. Each later chapter in this module takes one.
- The payoff is shorter briefs and first diffs closer to shippable. The investment is front-loaded; the return compounds per task.
- The shape is portable across Claude Code, Cursor, Copilot, Codex CLI, and Aider. The filenames are not. Learn the shape; look up the syntax.
