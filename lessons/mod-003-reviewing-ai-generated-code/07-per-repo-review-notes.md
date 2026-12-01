# 07 — Per-Repo Review Notes

The six chapters so far describe a review *practice*. This final chapter is about the *artifact* the practice produces: a per-repo file that records the lessons from each review in a form the next session — yours or someone else's — can reuse. Without this artifact, every reviewer re-learns the same lessons; with it, a quarter of review experience compounds into a shorter review for every subsequent task.

## Why this matters

A review that catches a defect has two outcomes: the defect is fixed, and *the reviewer now knows something about this repo*. If that second outcome is written down nowhere, the knowledge decays. The next task in the same repo — maybe by you a month later, maybe by a teammate — starts from zero on the lesson that was just learned.

Chapter 03 named three layers a correction can live at: the diff, the brief, and the repo. Review notes are the layer-and-a-half — in-repo, next to the code, readable by both humans and agents, cheaper than a lint rule when the pattern is still being characterised, more durable than a per-task comment.

The per-repo review notes file is what makes the review practice *stateful*. Each review adds or amends an entry; each future review starts with the current notes in mind. Over time the notes become the accumulated judgment of the team on how to review *this* codebase specifically.

## What the notes are, and are not

**They are.**

- A record of defect patterns observed in this repo, with specific examples the reviewer can point at.
- A list of brief-layer rules (chapter 03) that haven't yet graduated to repo-layer automation.
- Repo-specific context a reviewer needs that a general-purpose checklist won't name: "`app/legacy/` is intentionally not type-checked; don't ask agents to add types there."
- Explicitly-accepted defects with the reason, so the next reviewer doesn't re-flag what was already triaged.

**They are not.**

- The brief template. Briefs are per-task; the notes are per-repo.
- The context package from mod-002 chapter 02. That is for the agent's consumption; these notes are for the reviewer's.
- CLAUDE.md / AGENTS.md / `.cursor/rules/`. Those are repo-level instructions to the agent; these notes are repo-level instructions to the *reviewer*.
- A design doc. Specs live in `docs/specs/`; design decisions live where the repo tracks them. Review notes are about the review practice, not the design.

The distinction matters because conflating any two produces bloat. Brief templates grow. Context packs become unreadable. The reviewer's notes have a different reader and a different cadence; keep them separate.

## File shape

Treat the review notes as a small, flat markdown file in the repo. `REVIEW_NOTES.md` at the root is the simplest choice; `docs/review-notes.md` works when the repo convention is `docs/`-first. The exact path matters less than the three properties:

- **In-repo.** Versioned with the code. A note at HEAD describes the review practice at HEAD. A note on a branch describes the review that branch's PR expects.
- **Flat.** One file, not a folder. When there is enough content to split, the content has usually matured past notes — graduate the stable entries to lint rules (chapter 05) and keep the notes tight.
- **Structured.** Four sections, every time. Readers scan them the same way every time.

A workable skeleton:

```markdown
# Review notes — <repo-name>

> Per-repo guidance for reviewing AI-generated diffs in this repository.
> Refer to the mod-003 chapters for the general discipline; this file
> captures the local variants.

## Context the reviewer needs
- …

## Standing brief-layer rules (not yet in lint / CI)
- …

## Defect patterns observed in this repo
### <pattern name>
- Where it has surfaced: <files, dates>
- Rejection template: <paste-ready note>

## Accepted defects (deliberate exceptions)
- <defect>, accepted on <date>, reason: <…>, follow-up: <ticket/none>

## Changelog
- <date> — <what changed>
```

Five sections. The changelog section is load-bearing — it is how the next reviewer knows the notes have been maintained recently, which is the signal that the notes are still trustworthy.

## Writing the first entry

Every entry in the notes starts from a specific review. The flow:

1. A review surfaces a defect or a convention violation.
2. Chapter 03's routing rules decide the layer: diff, brief, or repo.
3. If the pattern is new and the layer is brief-or-repo, it becomes a note entry.
4. The entry gets committed in the same PR as the diff-level correction (or the next PR, if the correction is urgent).

The entry should be **specific enough to be useful** and **short enough to be read**. The failure mode is the four-page entry that no one reads. A one-paragraph entry with a paste-ready rejection note is more useful than a three-page essay on the pattern's history.

### A worked first entry

A review catches a pattern-4 (architectural drift) defect: the agent wrote a new route that uses `flask.jsonify(…)` where every other route in the codebase uses the project's `api_response(…)` helper. The reviewer corrects the diff, and the note gets added:

```markdown
### Pattern 4 — Architectural drift: bypassing `api_response` helper

Where it has surfaced:
- `app/routes/exports.py` (2026-11-20, PR #412)

Why it matters:
- `api_response` enforces the schema in `app/schemas/response.py` and
  adds the X-Request-ID header. Direct `jsonify` bypasses both.

Rejection template:
> This endpoint uses `flask.jsonify`; every other route in this repo
> uses `api_response` from `app/utils/response.py`. Please route the
> response through `api_response(...)` and verify the X-Request-ID
> header is present in the test.

Candidate graduation:
- Lint rule forbidding `from flask import jsonify` outside tests.
  Owner: @reviewer, target: next quarter.
```

Four fields: where, why, rejection, candidate graduation. The entry is short. The rejection template is paste-ready — the next reviewer catching the same pattern spends ten seconds, not ten minutes.

## When a note graduates

Chapter 03's graduation rule (diff → brief → repo) applies to the notes themselves. A note entry that has fired in a rejection template three times in a month is a signal to automate. The graduation is the PR that:

- Adds the lint rule, hook, or CI check that catches the pattern mechanically.
- Updates the note entry to say "graduated to <rule name> on <date>."
- Keeps the note entry (don't delete the history; delete only after a quarter of zero false positives).

The graduation produces three outputs: the mechanical check, the amended note, and a line in the changelog. The next review that would have caught the pattern manually now gets it from the check — and the reviewer's budget shifts to the next-tier pattern.

## When a note gets deleted

Delete a note when:

- The pattern it names has not fired in a quarter and the underlying code shape it protects against has been structurally prevented (e.g., the deprecated library is now impossible to install).
- The note was wrong — a pattern that read as recurring on two reviews was actually two different defects.
- The note has been superseded by a more specific one. The superseded entry gets deleted; the new one gets added; the changelog records both.

Deleted entries live in git history. The notes file itself stays lean.

## Shared notes across repos and sessions

Every repo gets its own notes. The temptation to factor out a shared `REVIEW_NOTES.md` for a group of related repos is almost always wrong — notes are local and specific; shared notes grow until they describe nothing. If a pattern applies to multiple repos, it belongs in the mod-003 curriculum level (this document), not in a shared notes file.

Across sessions (reviewer A today, reviewer B next week), the notes are the handoff. Two habits make the handoff cheap:

- **Read the notes before you review.** Three minutes at the start of a review shortens the review by more than the three minutes if any entry applies.
- **Update the notes after you review.** The entry you add today is the one reviewer B is going to find valuable next week. Non-trivial reviews leave non-trivial trails; the trail is the artifact.

## How the notes fit with other repo-level artifacts

This track puts several files at the repo level. Keep them distinct:

| File | Reader | Contents |
|---|---|---|
| `CLAUDE.md` / `AGENTS.md` / `.cursor/rules/` | The agent | Standing rules the agent follows on every task |
| `docs/specs/*.md` | Humans primarily, agent as reference | The contract each feature satisfies |
| Context package (mod-002 chapter 02) | The agent, cited by briefs | Architecture tour, conventions, test-runner contract |
| `REVIEW_NOTES.md` | Reviewers | The accumulated review practice for this repo |
| Lint config / CI config | The toolchain | Mechanical enforcement of the stable rules |

The notes file is the only one whose primary reader is the *reviewer*. The agent can read it if you want — in some cases pointing the agent at the notes is useful (the Where-it-has-surfaced history helps the agent avoid the same traps). But the notes are not written *for* the agent; they are written for the next human review.

Mod-004 covers the agent-facing files (`CLAUDE.md`, `AGENTS.md`, skills, hooks, slash commands) in full; the review notes sit alongside them, aimed at a different reader, serving a different purpose.

## The one-line rule

When review practice feels like repeating yourself across tasks, **write the one-line rule that would have caught it, in the notes, now**. Not the cross-repo wiki. Not the PR comment. The notes file in this repo. Commit it with the current PR.

The rule is: *every time a reviewer says "ah, I always forget to check for X" — the sentence gets written down before the review ends*. Over six months the notes become the single highest-leverage artifact in the repo's review practice, and the single cheapest way for a new teammate to become a competent reviewer of this codebase.

## Summary

- Per-repo review notes are the stateful artifact of the review practice. Without them, every reviewer re-learns the same lessons; with them, review experience compounds into shorter reviews.
- The notes are **in-repo, flat, structured** — one file, five sections (context, standing rules, defect patterns, accepted defects, changelog) — and distinct from the brief template, the context package, the spec, and the agent-facing rules.
- Each entry starts from a specific review and is specific enough to be useful and short enough to be read. A paste-ready rejection template is the single most valuable field.
- Notes graduate into lint rules and CI checks on the chapter-03 cadence (three fires in a month → automate). Entries get deleted when the pattern no longer applies.
- The one-line rule: when a reviewer feels like they're repeating themselves, the note gets written down before the review ends. The notes file is the lowest-friction version of chapter 03's "fix in the brief or the repo" — a halfway house that is cheaper than lint until the pattern is stable.
- Mod-004 is the repo-level treatment of the *agent-facing* files (`CLAUDE.md`, `AGENTS.md`, skills, hooks, slash commands). Review notes sit alongside them, with the reviewer as the primary reader.
