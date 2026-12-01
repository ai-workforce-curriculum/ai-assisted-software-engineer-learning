# 02 — The Coordination Contract

When you run more than one agent, you are the architect of their collaboration, even though they will never talk to each other. The contract between them lives entirely in the briefs, the branches, and the merge order. This chapter is the shape of that contract.

## Why this matters

Two agents given overlapping scopes do not negotiate. They do not notice each other. Each one will confidently finish its task, and at merge time you will hold two diffs that assume the other does not exist. Every concurrency failure mode in chapter 04 is some variant of "the contract was missing the clause that would have prevented this."

A written contract — even a three-line one — prevents more problems than any clever merge tool. The investment is five minutes. The payoff is every shared-file conflict you did not have to untangle.

## Four parts of the contract

A coordination contract has four parts. Write all four before the first agent starts. Anything missing is a hole the work will leak through.

1. **Branch strategy** — where each agent commits.
2. **File-ownership partitioning** — what each agent is allowed to touch.
3. **Merge choreography** — what order the branches land and who rebases on whom.
4. **Review-queue ordering** — what order *you* read the diffs in.

Each is a one- or two-sentence decision. Together they are the contract.

## Branch strategy

Decide, before you brief: **one branch per agent, always.** Never let two agents commit to the same branch, even sequentially, without a merge in between. If they share a branch, they share a diff, and the review-time-per-defect model falls apart.

Three workable branch layouts:

- **Feature branches off the same base.** Each agent gets a branch (`feat/pricing`, `feat/billing`) cut from the latest `main`. Simple; works when the subsystems really are independent. Merge each into `main` as its review clears.
- **Git worktrees, same repo on disk.** Use `git worktree add ../repo-pricing feat/pricing` to create a second working tree on the same clone, pointing at a separate branch. The agent in each worktree sees a clean, independent checkout; no ping-ponging of files on your filesystem. Standard Git; see `git-worktree(1)`. Especially well-suited to local-filesystem agents like Claude Code and Codex CLI, where a single process would otherwise race on the same directory.
- **Separate clones per agent.** Heavier than worktrees — a full clone per agent — but the right choice when agents run on different machines (background / hosted agents) or when your harness insists on owning the entire checkout.

Three choices to avoid:

- **Shared branch for two agents.** Guaranteed to produce commits each agent did not know were there. Breaks every downstream contract.
- **Long-lived integration branch** that both agents merge into before `main`. Looks tidy; actually just defers the conflict and doubles the merge count.
- **"We'll just let one agent go first and then the other"** — this is sequential, not parallel. It is fine; just call it what it is and stop pretending you have a contract.

## File-ownership partitioning

Every file in the repo has, during this run, exactly one owner — one agent — or it is shared, in which case it is owned by *no* agent and must only be edited sequentially outside the parallel block.

Make the partition explicit in each agent's brief:

```
Context — files in scope: src/pricing/**, tests/pricing/**
Constraints — do not touch: src/billing/**, src/api/schema.graphql,
              migrations/**, package.json, any file under shared/**
```

The constraint is the important half. "In scope" tells the agent where to work; "do not touch" is the binding promise that lets agent B assume agent A's diff won't appear under its feet.

Flag these as high-risk shared files up front, and put them on the forbidden list for everyone in the parallel block:

- **Dependency manifests.** `package.json`, `pyproject.toml`, `go.mod`, `Cargo.toml`, `requirements.txt`. A silent two-sided edit is chapter 04's failure mode 1 in its most common form.
- **Schema / contract files.** OpenAPI specs, GraphQL schemas, Protobuf definitions, database migrations, generated client code.
- **Build / CI config.** `Makefile`, `pyproject.toml`, `tsconfig.json`, `Dockerfile`, workflow YAML files.
- **Barrel / index files.** `__init__.py`, `mod.rs`, `index.ts` — anything that re-exports siblings. An embarrassingly-parallel refactor (chapter 01, case 4) can rip through 20 files without conflict and still deadlock on the one `__init__.py` that imports them all.
- **Root-level configuration.** `.env.example`, `settings.py`, `config/default.yaml`.

Shared-file edits become a serializing step owned by one agent (or you) *after* the parallel block completes. The partition is "in exchange for forbidding X for both of you, I promise it is edited by a single hand at the end."

## Merge choreography

Decide the order the branches land in `main` and who rebases on whom. "We'll see when they come back" is not an answer; it is an admission that you are going to hand-patch a conflict.

A workable default: **smallest diff first, riskiest last.** The small, obvious diff clears review quickly and goes in. The big, risky diff rebases on the just-updated `main`, which is a cheaper rebase than the other direction and gives you one fewer thing to hold in your head.

Record it as a one-line plan:

```
Merge order: 1) feat/pricing  2) feat/billing  (billing rebases on main after pricing lands)
```

If three agents are in flight, write a three-line plan. If the plan runs out of hands because every branch is risky, you have too many concurrent agents — back off to two.

Two specific choreography rules worth internalising:

- **Rebase, do not merge back and forth.** A `merge main into feat/billing` commit on each sync adds noise and makes the history hard to review. Rebase feature branches on `main` as `main` advances.
- **The last agent to land does the integration test run.** Only after both branches are in `main` do you know the real behaviour. Schedule one more test run after the last merge as part of the contract; do not treat each per-branch green CI as sufficient.

## Review-queue ordering

Your review is serial (chapter 01). Decide the order you read diffs in before the agents hand them to you, so you are not making the decision while they idle.

Rank by two things, in order:

- **Blast radius.** A diff that touches a shared or core file reviews first, even if it arrived second. The longer it waits, the more likely the other diff has to be re-rebased.
- **Expiry.** A diff from an agent whose context will roll off a cache window, or whose session you will lose if you don't continue it soon, reviews first.

If both diffs are equally urgent, review the *smaller* one first. A small diff clears or rejects quickly and frees you to concentrate on the big one; the reverse order means the small one stales while you grind through the big one.

A note on fairness: the agents do not care what order they get reviewed in. Review-queue ordering is for you and the merge plan, not for the agents.

## Writing the contract down

Three to seven lines, in a file, before you spawn the second agent. One concrete template:

```
# Parallel run 2026-12-02 — pricing + billing

Agents:
- A: branch feat/pricing  — worktree ../repo-pricing — scope: src/pricing/**, tests/pricing/**
- B: branch feat/billing  — worktree ../repo-billing — scope: src/billing/**, tests/billing/**

Forbidden for both:
- src/api/schema.graphql, migrations/**, package.json, shared/**

Merge order:
1. feat/pricing (smaller, lands first)
2. feat/billing (rebases on main after #1)

Review queue:
- Whichever arrives first; if both arrive together, feat/pricing first.

Integration test:
- `make test` on main after step 2.
```

Keep this file alongside the briefs — it is part of the run's record, not scratch work. When a conflict happens anyway, you will read it back and see the clause you did not write.

## When the contract says "stop"

Writing the contract is also the check that catches runs that should not run. If, while writing it, you find:

- the forbidden list covers more than half the repo,
- you cannot cleanly describe each agent's scope without three sub-clauses,
- the merge order has a cycle (each branch rebases on the other),
- the review queue is already longer than two,

— the run does not fit a parallel shape yet. Either narrow the scopes, go sequential, or decompose further (mod-005). The cheapest moment to notice is before you spawn anything.

## Summary

- Four parts: **branch strategy, file-ownership partitioning, merge choreography, review-queue ordering.** Write all four before the first agent starts.
- One branch per agent, cut from the latest base. Worktrees or separate clones for the filesystem side.
- Every file has one owner, or is shared and forbidden to everyone in the parallel block. Dependency, schema, build, barrel, and config files are shared by default.
- Merge smallest-and-safest first; rebase, do not criss-cross merges; run one integration test pass after the last merge.
- Review order is yours, not the agents'. Rank by blast radius, then by expiry.
- If writing the contract is hard, the run is not shaped right. Narrow, serialise, or decompose.
