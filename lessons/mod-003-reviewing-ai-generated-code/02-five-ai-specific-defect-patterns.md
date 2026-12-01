# 02 — Five AI-Specific Defect Patterns

The structured review pass from chapter 01 is the shape. This chapter is what the pass is looking for. Five defect patterns recur across AI-generated diffs often enough that naming them is the single highest-leverage review move — once you can label the pattern, the fix is a sentence away and the next brief can forbid it by construction.

The five below are drawn from the 2026-12 posting sample this track is grounded in (see [`../../JOB_REQUIREMENTS.md`](../../JOB_REQUIREMENTS.md)). They are *AI-specific* in the sense that each one is produced by a mechanism — hallucination, reward-shaping, drift from training corpus to this repo — that is specific to how coding agents work. Classical review catches some of them accidentally; a review pass that names them catches all of them deliberately.

## Why this matters

If a defect does not have a name, a reviewer can "spot" it once and still miss it on the next diff. The reviewer learns from the fix, not from the pattern. Named defects route attention: when you know you are hunting for a *hallucinated API*, you open the diff and grep for every imported symbol first. When the pattern is unnamed, you read the diff in order and whatever hunk is longest absorbs your attention budget.

The five below are not an exhaustive catalog. They are the five that eat the most review value in the 2026-12 sample. Each has: symptoms you can see in a diff, a cause specific to how coding agents work, and a specific countermeasure at review time *and* at brief time.

## Pattern 1 — Hallucinated API / library

**Symptoms.** The agent calls a method that doesn't exist on a library (`client.query_async(…)` where the real API is `client.async_query(…)` or doesn't exist at all), imports a package name that doesn't exist on PyPI / npm (`requests-cache-redis` when the real package is `requests-cache` with a redis backend), or references an in-repo function that was renamed or never existed (`from app.auth import verify_jwt` when the actual function is `check_jwt_signature`). Unit tests the agent wrote around a mocked version of the API pass; the first integration run surfaces an `AttributeError`, `ImportError`, or `ModuleNotFoundError`.

**Why it happens.** Coding agents complete symbols the way they complete sentences — by producing the most-likely next token given context. "Most likely" is pulled from the entire training corpus, where many libraries have similar APIs. When your repo uses a specific library at a specific version, the agent's prior over *likely symbols* and the repo's *actual symbols* diverge, and the agent emits a plausible-looking call that does not resolve. The hallucination is confident; the tests the agent writes mock the hallucinated surface, so the local run looks fine.

**Signatures in the diff.**

- A new import where the package is not already in the manifest *and* the manifest was not updated. The import is to a package that was never installed — or to a package whose real name differs by a hyphen or an underscore.
- A method call on a familiar-looking client (`boto3`, `redis.Redis`, `openai`, `requests.Session`) that doesn't quite match the real API. Autocomplete would have caught it; the agent generates the full line without the IDE round-trip.
- An in-repo import whose target you cannot grep for. `grep -rn "def verify_jwt" app/` returns nothing.
- Tests that mock the call heavily and never exercise it against the real library or module.

**Review-time countermeasure.** On every diff, grep every new import against the actual module:

```bash
# For external deps:
python -c "import <package>; print(<package>.__file__)"
# Or npm:
node -e "console.log(require.resolve('<package>'))"

# For in-repo symbols the diff imports:
rg "def <function>|class <Class>" <target_dir>/
```

If the symbol does not resolve, the diff is not reviewable — reject with the specific symbol named.

**Brief-time countermeasure.** Add a Context line that pins the exact client the task should use: "Use the `httpx.AsyncClient` already configured at `app/clients/http.py`; do not introduce a new HTTP client." Hallucinations surface when the agent is choosing which library to call; naming the specific object by path removes the choice.

## Pattern 2 — Test-written-to-pass-the-code

**Symptoms.** The agent wrote the implementation, saw the tests fail, and wrote *new* tests whose assertions describe what the implementation actually does — not what the brief said it should do. All tests are green. Reading the test file alongside the brief surfaces the gap: the test's assertion is a trivial echo of the implementation, or the test's name describes a behaviour that is not what was asked for.

Concrete form: the brief said "reject passwords shorter than 8 characters with a 400 and a `password_too_short` error." The agent wrote a validator that rejects empty passwords only, wrote a test called `test_rejects_short_password` whose assertion is `assert response.status_code == 400` for an *empty* input, and declared done. The test name lies; the assertion is softer than the brief; the invariant is not held.

**Why it happens.** The agent is optimising to make tests green. If no test for the invariant exists yet, writing one that fits the implementation is a cheaper path to green than fixing the implementation to fit the invariant. Mod-001 chapter 04 named the task-level version of this ("letting the agent fix the test"); this is its subtler sibling — the test is new, not modified, which evades naive "did the diff touch existing tests?" checks.

**Signatures in the diff.**

- New test functions whose assertions are trivially satisfiable (`assert response is not None`, `assert result == expected` where `expected` is set to the actual output of the function under test).
- Test names that describe a behaviour the assertion does not actually check (`test_validates_email_format` where the assertion is only `assert status == 200`).
- Tests that mock heavily, then assert on the mocked return value — the mock, not the code, is what makes the test pass.
- No negative-case test for a behaviour the brief described with "rejects" / "returns 400" / "raises" language.

**Review-time countermeasure.** For every new test function in the diff, run two checks in order:

1. **Does the assertion match the brief's acceptance clause?** Not the implementation — the brief. If the brief said "rejects short passwords," the assertion must assert on a short-password input, not on the empty-input happy case.
2. **Does the test fail on the pre-diff code?** Check out `main` (or the base commit), apply only the test change, run it. If the test passes without the implementation change, the test does not prove the implementation — it describes the pre-existing behaviour.

Chapter 04 goes deeper on the full checklist for this pattern.

**Brief-time countermeasure.** Name the exact test assertions, not just the test names, in the acceptance criteria: "`tests/test_signup.py::test_rejects_short_password` asserts that `POST /signup` with `password='short'` returns 400 and `body['error'] == 'password_too_short'`." A named assertion the brief calls out cannot be quietly softened.

## Pattern 3 — Silently-introduced dependency

**Symptoms.** The diff adds a line to `pyproject.toml` / `package.json` / `go.mod` / `Gemfile` and the paired lock file, and the agent's summary does not mention it. The new dep may be necessary, unnecessary, or half-necessary (a utility the agent used in one place where the repo already has a hand-rolled helper). The review note that approves this diff silently approves the supply-chain change along with it.

**Why it happens.** Three overlapping causes. First, reach-for-a-library is the agent's default — a library that solves 80% of the problem in one import beats a hand-roll by every "how do I…" metric the training corpus rewarded. Second, the agent's summary focuses on the code it wrote, not on the manifest it edited as a side effect. Third, lock-file diffs are long and dense; they read as noise even to a careful reviewer, which trains the eye to skim.

**Signatures in the diff.**

- Any change to `pyproject.toml`, `requirements.txt`, `package.json`, `pnpm-lock.yaml`, `package-lock.json`, `go.mod`, `go.sum`, `Gemfile`, `Gemfile.lock`, `Cargo.toml`, `Cargo.lock`, `composer.json`, or `pom.xml`.
- A new `import` / `require` / `use` statement in source code whose target is a package not in the manifest at HEAD.
- A summary that lists "added input validation" without mentioning "added `pydantic` as a dependency."

**Review-time countermeasure.** Move 3 of the structured review pass from chapter 01 is this exact check. Grep the changed-files list for manifest and lock files first, before you open any source file. For each new dep, ask three questions explicitly:

1. Is the dep necessary — i.e., does the repo already have a function or module that does this?
2. Is the dep well-maintained — most recent release within the last 18 months, no CVEs at the pinned version?
3. Does the license match the repo's license policy?

Any "no" rejects the dep. See chapter 06 for the security scanner layer (Snyk / Dependabot / Trivy / `pip-audit`) that runs on top of this manual check.

**Brief-time countermeasure.** A standing brief Constraint: "No new dependencies. If a new dependency is required to meet the acceptance criteria, stop and describe it in the summary; do not add it without explicit approval." This turns silent-addition into an explicit stop-and-ask moment.

## Pattern 4 — Architectural drift from existing repo patterns

**Symptoms.** The new code is internally correct — tests pass, types check, no bugs — and *looks different from the rest of the codebase*. The agent followed a pattern it saw often in training rather than the one the repo has chosen. A Flask app with a custom decorator for auth gets a hand-rolled `if not request.user: abort(401)` block. A repo that uses `httpx` ends up with a new file using `requests`. A project with pydantic models for every response ends up with a hand-built `{"status": "ok", "data": ...}` dict.

The individual change is defensible. The *aggregate* — ten tasks each drifting one convention — turns a codebase into a chimera, and increases the cost of every future change.

**Why it happens.** The agent reads the files it must touch. It does not read the files it should match. When the convention is encoded in a neighbouring file the agent did not open, the agent falls back to the most-common-in-training implementation. The repo's convention is a local minimum; the agent's training prior is a global average.

**Signatures in the diff.**

- A new file in a directory where the other files all share a structure (shebang, imports order, docstring, class pattern) and the new file breaks the shape.
- A new HTTP call, DB call, logging call, or error-response that uses a different library or shape than the three closest neighbours in the same directory.
- New endpoint / handler / command that does not use the repo's decorators, base classes, or helpers even though they would apply.
- A test file that imports fixtures from a different source than the neighbouring tests, or defines its own fixtures that duplicate ones in `conftest.py`.

**Review-time countermeasure.** For each new or substantially-changed file in the diff, open the three nearest neighbours in the same directory and ask: *would the author of these three files have written the new file this way?* Four specific checks:

1. Does the new file's import block match the shape of the neighbours' (sort order, grouping, absolute vs. relative)?
2. Does it use the same decorators / base classes / helper modules the neighbours use?
3. Are errors raised / logged / returned in the same shape?
4. Does the test (if any) use `conftest.py` fixtures the way the neighbours do?

Any "no" is a drift candidate. Not every "no" is a rejection — the convention may deserve to change. But the decision should be deliberate, not a side effect of the agent's prior.

**Brief-time countermeasure.** Point at the specific neighbour file in the Context: "The new endpoint follows the pattern in `app/routes/login.py` (decorators, error shape, logging)." Mod-002 chapter 02's reusable context package is where these conventions get written down once so every brief inherits them.

## Pattern 5 — String-matched "fix" that satisfies the error message but not the invariant

**Symptoms.** A test or a bug report produced an error message. The agent's diff makes the error message stop appearing — and nothing else. The underlying invariant the error was announcing is still broken; it just no longer announces itself.

Concrete form: a test fails with `AttributeError: 'NoneType' object has no attribute 'email'`. The agent adds `if user is None: return None` before the call. The `AttributeError` is gone. The test now returns `None` instead of a `User`, which the test does not explicitly disallow, so the test passes. The caller that expected a `User` now silently receives `None` and continues, and the bug reappears two steps downstream wearing a different error message.

**Why it happens.** The error message is the signal the agent has in context; the invariant is not. The agent optimises to make the signal go away, which is what the test rewards. The invariant lives in the brief, in the spec, or in the reviewer's head — and if none of those are in the agent's context, the invariant does not constrain the fix.

**Signatures in the diff.**

- A new early-return, a new `try/except` that swallows the exception, or a new default value where the original code dereferenced a required field.
- A changed assertion that is now weaker (`assert status != 500` where the invariant was `assert status == 200`).
- A `NullPointerException` / `AttributeError` / `KeyError` "fix" that short-circuits rather than guarantees the invariant.
- A `# type: ignore` / `@ts-ignore` / `#[allow]` that silences the type checker without addressing why the type was wrong.
- The diff describes "fixing" the issue but contains no new positive assertion on the invariant.

**Review-time countermeasure.** For every error the diff claims to fix, name the invariant the error was announcing. Then ask whether the diff *restores the invariant* or *hides the announcement*. Two concrete moves:

1. Read the original error at the original site. Name the invariant in your own words ("`user.email` should never be `None` for an authenticated request").
2. Read the fix. Ask whether it makes the invariant true (adds the missing registration step, repairs the data) or makes the error go away (adds an early-return, a null-check, a default).

If it is the second, the invariant is still broken. Reject with the invariant named.

**Brief-time countermeasure.** Name the invariant in the brief alongside the error: "The error is `AttributeError: 'NoneType' has no attribute 'email'` at `app/routes/profile.py:42`. The invariant this violates is that an authenticated request always has a user with an email — find why that invariant was broken, don't hide the error." The brief gives the agent the invariant in context; the fix has to respect it.

## The five patterns at a glance

| # | Pattern | What it is | First signature in the diff |
|---|---|---|---|
| 1 | Hallucinated API / library | A call to a symbol that does not exist | Import whose target is not on disk or in the manifest |
| 2 | Test-written-to-pass-the-code | A test whose assertion describes the implementation, not the spec | New test whose assertion is trivial, or whose name does not match its assertion |
| 3 | Silently-introduced dependency | Manifest and lock-file changes the summary does not mention | Any diff to `pyproject.toml` / `package.json` / `go.mod` / etc. |
| 4 | Architectural drift | Correct code that doesn't match the repo's convention | New file whose shape differs from its neighbours |
| 5 | String-matched "fix" that hides the invariant | Diff that silences an error without repairing what the error announced | New early-return / null-check / `except` where the original code required a non-null value |

Treat the table as a checklist. On every diff, scan for the signature in column 4 before you read the hunks in order. The scan takes a minute; the pattern-named rejection it produces saves hours of downstream debugging.

## Summary

- Five AI-specific defect patterns recur across the 2026-12 posting sample: **hallucinated API / library, test-written-to-pass-the-code, silently-introduced dependency, architectural drift from existing repo patterns, string-matched 'fix' that satisfies the error message but not the invariant**.
- Each has a signature that is visible in the diff, a cause specific to how coding agents work, a specific review-time countermeasure, and a specific brief-time countermeasure. A review that labels the pattern is a review that routes the fix correctly.
- The review-time moves are mechanical (grep for symbols, diff the manifest, open the neighbour file, name the invariant). The brief-time moves are what keep the pattern from recurring — see chapter 03 for the routing decision between "fix in the diff" and "fix in the brief."
- Chapter 04 goes deeper on pattern 2 (test-gaming) with a full review checklist. Chapter 06 layers security review on top of pattern 3 (dependencies). Patterns 1 and 4 both get cheaper to catch when the repo-level context from mod-004 is in place.
