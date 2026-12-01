# 03 — Background and Async Agents

So far this module has assumed you watch each agent while it runs. A background agent is one you brief and then stop watching — it runs on its own, somewhere else, and returns a diff, a PR, or a change-request when it's done. The product category is small, the pitfalls are specific, and the main one is not technical: it is losing track of what you set in motion.

## Why this matters

Foreground agents give you continuous feedback — the terminal is right there. Background agents are out of sight until they ping you with a result. If you have three foreground sessions, you know where you are. If you have three background sessions and one is on a laptop, one is on GitHub, and one is in a cloud sandbox, you will miss at least one of them, and the one you miss is the one that quietly burned budget on an overlapping scope.

This chapter is about keeping that from happening.

## Foreground vs. background, operationally

**Foreground agent.** Runs in a terminal or IDE pane you can see. You brief it, watch it work, intervene if it is about to do something off-track, and review the diff in the same session. Example: `claude` in a terminal, Cursor's in-IDE agent panel, Aider in a pair-programming loop.

**Background / asynchronous agent.** Runs elsewhere — a cloud sandbox, a remote VM, a GitHub-hosted runner. You submit a brief; some time later a PR or change-request appears in a review surface (a pull-request page, an IDE notification, a chat ping). You never watched a single step.

The loop from mod-001 — brief, run, review, correct — is the same. What changes is that **"watch for off-track actions during the run"** stops working: there is no window to watch. The off-track detection has to move into the brief (constraints are tighter, scope is narrower) and into the review (you are reading a finished diff cold).

## Three products that implement this shape

The three products named in this module's learning objectives, with the shape of each. Product surfaces move; verify against the live docs before relying on specifics.

- **Cursor Background Agents** — launched from the Cursor IDE, run in a cloud sandbox, deliver a branch / PR you can pull locally.
- **Claude Code background sessions** — Claude Code sessions that run asynchronously rather than foreground in your terminal, e.g. kicked off with the harness's background-run facility and later resumed in a surface such as the web app or IDE extension.
- **GitHub Copilot coding agent, async tasks** — assigned via a GitHub issue or PR; the agent opens its own PR as the deliverable, from a hosted environment outside your checkout.

<!-- needs-research: cite the canonical product-doc section for each of (a) Cursor Background Agents' launch/review workflow, (b) Claude Code's background session / headless invocation mode, (c) GitHub Copilot coding agent's async-task issue-assignment flow. Product paths change; verify each URL still resolves to the primary doc before relying on it. -->

Other products in the market implement similar flows — Codex CLI's hosted tasks, Devin-style delivery-by-PR agents, various MCP-hosted runners. The *shape* — brief here, result there — is portable; the product name is not. Treat the discipline below as product-agnostic.

## The failure mode: losing track

The single most common background-agent incident is not a bad diff. It is an agent you forgot was running:

- You briefed a Copilot task from a GitHub issue on Monday, then went on vacation. On Thursday the PR appears, but you have long since rewritten the file by hand.
- You launched a Cursor Background Agent at 4:55 PM on Friday. On Monday the sandbox has expired and the branch has rolled off.
- You have three Claude Code background sessions in flight and cannot remember what any of them is working on. You brief a fourth, overlapping the first, and both come back changing the same file.

Every one of these is a coordination failure, not a model failure. The fix is a ledger.

## The running-agent ledger

A plain-text file (or a scratch pad, or an issue, or a sticky note — the medium matters less than that it exists). One row per currently-running agent. Write to it when you launch; mark it done when you merge or discard; never delete rows without closing them.

A workable column set:

```
id | started           | agent / surface         | branch              | scope summary                  | expected back  | state
---+-------------------+-------------------------+---------------------+--------------------------------+----------------+--------
A1 | 2026-12-02 10:14  | Claude Code bg (local)  | feat/pricing        | add price-tier config endpoint | <20 min        | running
A2 | 2026-12-02 10:18  | Copilot coding agent    | copilot/issue-423   | fix login 500 on empty POST    | <2h            | running
A3 | 2026-12-02 10:30  | Cursor Background       | cursor/rename-ssm   | rename SSM -> ParamStore (12f) | <1h            | running
---+-------------------+-------------------------+---------------------+--------------------------------+----------------+--------
P1 | 2026-12-01 16:02  | Copilot coding agent    | copilot/issue-410   | retry job on 429               | overnight      | DONE — merged
```

Keep it short; keep it current. The point is not bookkeeping; it is **remembering what you set in motion.** A one-line state (`running`, `review`, `merged`, `discarded`) is enough.

If you only remember one habit from this chapter: **write the row before you launch the agent, not after.** The row is the acknowledgement that you've committed to review it. If you can't be bothered to write the row, you should not launch the agent.

## Review without the run

When the diff lands and you did not watch the run, you lose two signals the foreground loop gave you for free:

- **The surprises during the run.** You never saw the agent read the wrong file first, decide to install a dependency, or spend ten minutes on a side quest. Those were the cues for failure modes 2 and 3 in chapter 04 of mod-001 (test-gaming, scope creep).
- **The implicit "it works on my machine."** You never ran the tests mid-session; you have only the harness's claim that they passed.

Compensate on the review side. For background-agent diffs:

- Read the diff with the brief next to it. For each hunk, ask: *is this change necessary to satisfy the brief, or is it adjacent?* Adjacent changes are scope creep; delete-and-request-re-run rather than accept.
- Re-run the test suite yourself in a fresh checkout — not the agent's harness log. The agent may well be correct that tests pass, but your copy has to pass too.
- Check the files-changed list against the coordination contract's forbidden list (chapter 02). Background agents are more likely to touch forbidden files silently because there was no in-the-moment "stop that."

## Notification and resumption

A background agent you cannot hear from is worse than a foreground one that got stuck. Three settings worth getting right before you rely on background runs:

- **A deliverable-visible surface.** PR, issue, pane — something you will see on the day the agent finishes. If the only indicator is a terminal you've closed, you will miss it.
- **A notification channel.** Email, chat, OS notification — *one* that matters to you. Two is better than three; three is clutter and gets muted.
- **A resumption path.** If an agent needs a follow-up ("ask me if constraint X is okay"), know how you will answer it. For hosted PR-delivery agents, the follow-up is a review comment. For local background sessions, it is reattaching the session.

Decide these once, write them down, and keep the decisions stable across runs. Choosing the notification channel while a run is live is choosing it badly.

## When *not* to go background

Background is not uniformly better than foreground. Cases where foreground beats background:

- **First task in a new repo.** You need the signal from the run itself — the files it read, the commands it chose — to tune the next brief.
- **Design-ambiguous tasks.** A foreground agent's mid-run question is cheap; a background agent's "I interpreted the ambiguity thus" is expensive to re-roll.
- **Short tasks (under ~15 minutes of agent time).** Setup cost of a background run is non-trivial; the overhead often eats the elapsed-time win.
- **Any task where losing the run is not acceptable** — e.g., a one-off production incident response. Background is for throughput, not for stakes.

## Composing background with parallel

Background runs compose with the coordination contract (chapter 02), not replace it. You still write one row per agent; the row just records "state = running in background" instead of "state = running in your terminal." The forbidden-file list still applies. The review-queue order still applies.

The one practical difference: background agents often deliver *close together in time*, because you launched them close together. If three background PRs land within the same hour, the review queue saturates. Stagger launches, or budget a review block the morning after.

## Summary

- Background agents extend the brief / run / review / correct loop across time and surface. The loop is the same; the *watch during run* signal is gone.
- The three mainstream background surfaces today are Cursor Background Agents, Claude Code background sessions, and GitHub Copilot's async task flow. Treat the shape as portable; verify product specifics against live docs.
- The main failure is losing track. Keep a running-agent ledger; write the row before you launch.
- Compensate on review: read the diff against the brief, re-run tests in your own checkout, verify the forbidden-file list.
- Decide the notification and resumption channels once, in advance. Choosing them live is choosing badly.
- Background wins on throughput, not on stakes. Use foreground for first tasks in a new repo, design-ambiguous work, and short tasks.
