# 01 — What a Coding Agent Is

Before you can brief one, you need to know which shape of tool you're talking to. The word "AI" covers four different work shapes, and the one this module is about is not the one most people type into first.

## Why this matters

If you treat a coding agent like autocomplete, you'll babysit every token and lose the benefit. If you treat it like a chat window, you'll paste snippets by hand and lose the benefit. If you treat it like an autonomous engineer, you'll skip the review and get bitten. Each shape wants a different habit from you; picking the wrong habit is what makes a first task feel useless.

## Definition

A **coding agent** is a tool that reads an instruction in natural language, executes a chain of actions in a code environment (reading files, running commands, editing files, running tests), and returns a change set — usually a diff, sometimes a draft commit or pull request. It runs **in turns**: you brief, it acts, you review, you correct.

Three properties are load-bearing:

- **It takes actions, not just suggestions.** The output is a changed working tree, not a snippet in a sidebar.
- **It runs more than one step per turn.** Reading a file, editing another, running a test — all inside one turn, without your input.
- **It stops and waits for you.** Between turns, you review and decide. The agent is not trying to finish the job alone.

That third property is the one that separates "coding agent" from the aspirational "autonomous engineer". You are still in the loop. The agent is a colleague with uneven skills — fast, tireless, often right, sometimes confidently wrong — and your job is the judgment around it.

## The four shapes, side by side

| Tool shape | What it does | Who drives | Where you spend your attention |
|---|---|---|---|
| **Autocomplete** (inline suggestions) | Predicts the next few tokens as you type. | You, continuously. | Reading each suggestion before pressing Tab. |
| **Chat completion** (answer in a sidebar) | Returns a text answer and snippets you paste in by hand. | You, with the model as reference. | Deciding what to paste where, adapting the snippet. |
| **Coding agent** (this module) | Takes multi-step actions in your repo on its own. | You, in turns — the model drives between your turns. | Writing the brief and reviewing the diff. |
| **Autonomous engineer** (aspirational) | Takes a goal, works to completion, reports back. | The model, with you reviewing at the end. | Review and acceptance, if you trust it. |

The jump that matters for this role is the one from chat-completion to coding-agent. In chat-completion mode, the model's output becomes code only after you move it; the correctness check is your copy-paste. In coding-agent mode, the model's output is already code, already in your tree. The correctness check moves from your hand to your eyes — and if your eyes don't read every line, nothing else will.

## Mainstream products that implement this shape

Products that implement the coding-agent shape today include, among others:

- Anthropic's **[Claude Code](https://docs.claude.com/en/docs/claude-code/overview)** — terminal-first; reads and edits your local working tree.
- GitHub's **[Copilot coding agent](https://docs.github.com/en/copilot/concepts/agents/about-coding-agent)** — runs against a repo on GitHub, delivers a pull request.
- **Cursor**'s agent mode — IDE-integrated; drives edits across files in a session.
- OpenAI's **Codex CLI** — command-line agent that operates on a local repo.
- **Aider** — pair-programming CLI that commits changes in-place.

<!-- needs-research: confirm current canonical product-page URLs for Cursor agent mode, Codex CLI, and Aider, and cite the sections where each defines its agent/task loop. Product doc paths move frequently. -->

The product names change. The loop — brief, run, review, correct — does not. A brief written for one of these will work, with small adjustments, in any of the others. **Switching tools is cheap; switching briefing habits is expensive.** Invest in the habits.

## What a coding agent is *not*

Three common confusions, worth naming explicitly so your mental model doesn't drift:

- **It is not autocomplete with a bigger buffer.** Autocomplete is token-level; a coding agent takes planned actions over seconds to minutes. The failure modes are different (a bad token vs. a wrong plan), and so are the corrections.
- **It is not a chat window that can also code.** A chat window returns text for you to interpret; an agent returns a diff for you to accept or reject. You spend less time typing and more time reviewing — a *different* job, not a smaller one.
- **It is not an autonomous engineer.** If you treat it as one and skip the review, you will ship bugs that an attentive reviewer would have caught in thirty seconds. The craft of this role is the review, not the brief.

## What this means for you

The remaining chapters in this module teach the habits that make this loop work in practice: how to write the brief (chapter 02), how to run and review a single task (chapter 03), and the three failure modes that eat first-task value (chapter 04). If, while reading them, you catch yourself thinking "but that's just how I'd write a code comment" — good. The brief is a comment that asks for a diff instead of describing one.

## Summary

- A coding agent reads an instruction, takes multi-step actions in your code, and returns a change set — then waits.
- It is distinct from autocomplete, chat completion, and (today) autonomous engineering. The attention cost is different; the review cost is where this role lives.
- Mainstream products — Claude Code, Copilot coding agent, Cursor agent, Codex CLI, Aider — all implement the same loop. Learn the loop; swap the product when the market gives you a reason.
