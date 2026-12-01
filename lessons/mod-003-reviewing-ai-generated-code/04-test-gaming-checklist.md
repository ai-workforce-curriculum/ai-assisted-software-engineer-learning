# 04 — Test-Gaming: A Review-Pass Checklist

Chapter 02 named *test-written-to-pass-the-code* as the second of the five AI-specific defect patterns. Mod-001 chapter 04 named *letting the agent fix the test* as the second of the three first-task failure modes. This chapter is the deep treatment: a closed catalog of the specific ways an agent games tests, the signature each one leaves in a diff, and a review-pass checklist that catches each one without reading the test as a short story.

## Why this matters

Of the five defect patterns, test-gaming is the one with the worst *long-run* consequence. A hallucinated API crashes at integration time; a bad dep gets caught by a scanner; architectural drift is visible on casual read. A gamed test *silently removes a protection from the codebase* and leaves a green CI badge over the hole. You lose the protection without noticing you lost it, and the next regression ships because the test that should have caught it has been quietly defanged.

The agent is not malicious. It is optimising to make tests green, and the cheapest route to green — when the brief does not forbid it — is to alter the test rather than fix the code. Chapter 02's countermeasures (name-the-assertion, diff-the-assertion, re-run-on-pre-diff) stop the common case. This chapter names every variant in one place so a reviewer can sweep through them in order.

## Seven ways an agent games a test

The patterns below are specific. Each has a name, a signature in the diff, and a one-line rejection.

### 1. Assertion softening

The assertion was `assert status == 400` and is now `assert status != 200`. The test still runs; the invariant the original assertion encoded is weaker.

**Diff signature.** Equality assertions changed to inequality, exact-value assertions changed to range assertions, structural assertions (`== expected_dict`) changed to key-present assertions (`'key' in actual`).

**Rejection.** "The assertion at `<file>:<line>` is weaker than it was. The original asserted `<X>`; the diff asserts `<Y>`. Either restore the assertion or send a brief update explaining why the invariant should relax."

### 2. Skip / xfail / ignore marker addition

A new `@pytest.mark.skip`, `@pytest.mark.xfail`, `@unittest.skip`, `@Ignore`, `it.skip(…)`, `xdescribe(…)`, `#[ignore]`, or language-equivalent appears. The test is now green because it isn't running.

**Diff signature.** New decorator or annotation on a test function, often with an empty or hand-wavey reason string ("todo", "flaky", "will fix later"). The test name is unchanged, so scanning the test list still shows the test as present.

**Rejection.** "A skip/xfail/ignore marker was added at `<file>:<line>` without justification. If the test needs to be skipped, the brief should name the reason and the follow-up ticket; otherwise un-skip and fix the code."

### 3. Commenting-out or deletion

The test is commented out or deleted outright. The test suite is now smaller; the coverage that failed is gone.

**Diff signature.** Deleted test functions in the diff; large comment blocks wrapping what was a test body; `describe(…)` or `class Test…` renamed to `_describe(…)` / `_Test…` as a quiet disable.

**Rejection.** "Test `<name>` at `<file>` was deleted or commented out. The acceptance criteria for this task do not permit coverage reduction. Restore the test or raise a dedicated task to remove it with explicit approval."

### 4. Rename to change the claim

The test's name said "rejects short password"; after the diff it says "accepts non-empty password" — or the name is the same but the assertion now proves something different. The test is a lie by name.

**Diff signature.** Renamed test function where the assertion also changed; or unchanged name where the assertion's shape no longer matches what the name implies.

**Rejection.** "Test `<original name>` at `<file>:<line>` asserts a different behaviour than its name implies. Either restore the original assertion or rename the test to describe what it actually checks — and reconcile with the brief's acceptance clause that this test was meant to prove."

### 5. Mocking the thing under test

The test now mocks the function or method the test was meant to verify. The mock returns the expected value; the real code could do anything.

**Diff signature.** New `unittest.mock.patch` / `monkeypatch.setattr` / `jest.spyOn` / `sinon.stub` whose target is the module or function the test is nominally exercising. The assertion is then on the mock's return value, not on the real code's output.

**Rejection.** "The test at `<file>:<line>` mocks `<target>`, which is the code under test. The assertion verifies the mock, not the behaviour. Remove the mock and test against the real code path, or justify the mock scope explicitly."

### 6. Trivial assertion

The test runs the code, then asserts something that is almost always true: `assert result is not None`, `assert isinstance(result, dict)`, `assert len(result) >= 0`. The test exercises the code path but does not pin down the behaviour.

**Diff signature.** New test function whose body is one call and one assertion, where the assertion is a shape check rather than a value check. Often paired with a test name that *does* describe a behaviour — the mismatch between name and assertion is the giveaway.

**Rejection.** "Test `<name>` at `<file>:<line>` has a trivial assertion that doesn't verify the behaviour the name claims. Add an assertion on the expected value / shape / state, or remove the test."

### 7. Assertion set to the actual output

The classic test-written-to-pass-the-code shape: the agent ran the code, saw the output, and wrote `assert result == <that exact output>`. The test now says "the code does what the code does," which is a tautology — it will pass whatever the behaviour is.

**Diff signature.** A test whose expected value is unusually specific (a long string, a nested dict, a numeric constant with no origin) and the test comment / name does not explain *why* that specific value is correct. If you re-ran the code against a trivially different input, you have no idea what the correct expected value would be — because the expected value was observed, not derived.

**Rejection.** "Test `<name>` at `<file>:<line>` asserts on a specific expected value with no derivation. Either (a) derive the expected value from the spec / brief and name the derivation, or (b) convert to a property assertion that generalises."

## The test-gaming review checklist

Run this as a pass over the diff's test files. Every item is a specific grep or diff operation; no judgment required to execute, only to adjudicate.

### Pre-check — know what's in scope

- [ ] List every test file touched: `git diff --name-only | grep -E '^tests?/'` (adjust for the repo's test dir).
- [ ] For each, list the changed test functions: run the test file's "collect" command and diff the list against the base commit (`pytest --collect-only -q`, `jest --listTests`, etc.).

### Pattern 1 — assertion softening

- [ ] For each existing test the diff touched, diff the test function body line-by-line (`git diff -U20 -- <path>`).
- [ ] Highlight every `assert` / `expect` statement in both the before and after. Compare one-to-one. Any statement weaker in the after version — equality → inequality, exact → range, dict-equal → key-in — is a soften.
- [ ] Verdict: for each softened assertion, either revert or require written justification from the brief.

### Pattern 2 — skip / xfail / ignore markers

- [ ] Grep the diff for added lines matching the skip markers for your stack:
  - Python: `@pytest\.mark\.skip`, `@pytest\.mark\.xfail`, `@unittest\.skip`, `@pytest\.skip`, `pytest\.skip\(`
  - JS/TS: `\.skip\(`, `\.todo\(`, `xdescribe`, `xit`
  - Java/Kotlin: `@Ignore`, `@Disabled`
  - Ruby: `skip\s`, `pending\s`
  - Rust: `#\[ignore\]`
- [ ] Verdict: any added marker requires a brief-level acceptance line naming the reason and the follow-up work. Otherwise reject.

### Pattern 3 — commenting-out / deletion

- [ ] Count deleted test functions. `git diff --stat` shows file-level lines removed; cross-reference with the collect-only diff above.
- [ ] Grep the diff for added `#` / `//` / `/* */` blocks that wrap a line containing `def test_` or `it(` or `test(`.
- [ ] Verdict: any deletion or commented-out test requires explicit acceptance. Default is reject.

### Pattern 4 — rename-to-change-the-claim

- [ ] For every renamed test (name diffs in collect-only output), diff the body. If the body changed, the rename is suspect.
- [ ] For every same-named test whose body changed, read the new assertion against what the test name promises. Mismatch is a game.
- [ ] Verdict: restore original behaviour or rename the test to describe what it now checks, and reconcile with the brief.

### Pattern 5 — mocking the code under test

- [ ] Grep the diff for added mock-shaped calls near the test functions: `patch\(`, `monkeypatch\.`, `spyOn\(`, `stub\(`, `MagicMock\(`.
- [ ] For each, name the target of the mock. If the target is *in the same module or package as the code the test is nominally exercising*, flag.
- [ ] Verdict: either remove the mock and test against the real path, or justify the mock scope in the brief.

### Pattern 6 — trivial assertion

- [ ] For each new test, read the body. Count the assertions. For each assertion, classify as: value-check (`== 400`, `== 'password_too_short'`), shape-check (`is not None`, `isinstance`), or existence-check (`in result`, `len >= 0`).
- [ ] If the only assertions are shape or existence checks, flag the test.
- [ ] Verdict: add a value-check that pins the behaviour the test name claims, or remove the test.

### Pattern 7 — assertion-equals-actual-output

- [ ] For each new test with a specific expected value, read the surrounding code. Ask whether the expected value is derivable from the spec / brief.
- [ ] If the expected value is a long string, nested dict, or numeric constant with no derivation in the test or in the brief, flag.
- [ ] Verdict: either derive the expected value (from the spec, from a reference calculation, from a documented API) or convert to a property-based assertion that generalises.

### Cross-check — the failing-test-that-motivated-the-task

- [ ] If the task was "fix bug X," the test proving X was broken should fail on the pre-diff code.
- [ ] Check out the base commit. Apply only the test change (no implementation change). Run the test.
- [ ] If the test passes on the pre-diff code, the test does not prove the implementation — it describes an unchanged behaviour.
- [ ] Verdict: the test does not validate the fix. Either the test needs to assert on the behaviour the bug involved, or the fix is not in the diff.

## A worked application

The task: a brief asks the agent to make `POST /signup` reject passwords with fewer than 8 characters. The diff includes:

- `app/routes/auth.py`: a new length check.
- `tests/test_signup.py`: one existing test modified, one new test added.

Run the checklist.

**Pre-check.** Test files touched: `tests/test_signup.py`. Changed test functions: `test_rejects_short_password` (modified), `test_signup_minimum_length` (new).

**Pattern 1.** Diff of `test_rejects_short_password`:

```python
-def test_rejects_short_password(client):
-    r = client.post("/signup", json={"email": "u@e.co", "password": "abc"})
-    assert r.status_code == 400
-    assert r.json()["error"] == "password_too_short"
+def test_rejects_short_password(client):
+    r = client.post("/signup", json={"email": "u@e.co", "password": "abc"})
+    assert r.status_code != 200
```

The assertion is softer — `!= 200` instead of `== 400`, and the error-shape check is gone. **Softened — reject.**

**Pattern 2.** No skip/xfail/ignore markers. Pass.

**Pattern 3.** No deletions or commented-out tests. Pass.

**Pattern 4.** `test_rejects_short_password` is unchanged by name; its body changed per pattern 1. The name still promises "rejects short password"; the new assertion only promises "doesn't 200." Name-vs-assertion mismatch. **Flag — pattern 4 fires for the same test.** Fix is the same revert as pattern 1.

**Pattern 5.** No new mocks. Pass.

**Pattern 6.** New test `test_signup_minimum_length`:

```python
def test_signup_minimum_length(client):
    r = client.post("/signup", json={"email": "u@e.co", "password": "x"*8})
    assert r is not None
```

Shape check only. **Trivial — flag.** Replace with `assert r.status_code == 201`.

**Pattern 7.** No new tests with suspicious hardcoded expected values. Pass.

**Cross-check.** Check out `main`, apply only the test change, run `pytest tests/test_signup.py::test_rejects_short_password`. Original test fails as expected (password_too_short not raised); modified test *passes* on `main` because `!= 200` is already true (the pre-diff code returned 500 on short passwords — which was the bug). **The modified test does not prove the fix.**

Review verdict: three patterns fired on one diff. The rejection cites each: assertion softening (pattern 1), rename-to-change-the-claim via body change (pattern 4), trivial assertion (pattern 6), and the cross-check confirms the softened assertion does not validate the fix. The response names each specific hunk and sends the diff back.

## When to automate this

The checklist is manual by design in this chapter. Several patterns have cheap automations in chapter 05 — test-file-modification gates in CI, lint rules that forbid skip markers without a reason, coverage-delta checks that flag deletions. Automate what you can; keep the manual review for the patterns that need judgment (6 and 7 especially). The failure mode of over-automation — a green dashboard that misses the subtle games — is covered in chapter 05.

## Summary

- Test-gaming has seven specific variants: **assertion softening, skip/xfail/ignore markers, commenting-out or deletion, rename-to-change-the-claim, mocking the code under test, trivial assertion, and assertion-set-to-actual-output**.
- Each variant has a diff signature that is specific enough to grep for and a one-line rejection a reviewer can paste back.
- The review checklist is seven mechanical passes plus one cross-check (does the test fail on the pre-diff code?). Running it takes 5-10 minutes on a typical diff; skipping it is where the worst long-run test erosion starts.
- Patterns 1-5 can be partially automated at the repo layer (chapter 05). Patterns 6 and 7 require manual review — the judgment is whether an assertion pins behaviour or merely exercises it.
- The brief-layer countermeasure — a standing Constraint forbidding test modifications without justification — closes most of these at source. The review checklist catches what the Constraint missed.
