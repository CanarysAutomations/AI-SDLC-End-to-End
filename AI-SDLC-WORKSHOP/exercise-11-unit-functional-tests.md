# Exercise 11 — Unit & Functional Tests

**Duration**: 6 minutes  
**Copilot Feature**: Local Agent + Prompt File  
**Goal**: Generate comprehensive unit tests for the domain logic and functional tests for all Inventory API endpoints using the prompt file from Exercise 10.

---

## Background

With the test generation prompt file and FRD acceptance criteria already defined, Copilot can generate precise, specification-driven tests — not generic ones. Each test traces back to a specific acceptance criterion in the FRD.

---

## Prerequisites

- [ ] Exercise 08 completed — Inventory API is implemented
- [ ] Exercise 10 completed — `test-inventory-api.prompt.md` exists
- [ ] pytest and pytest-cov installed

---

## Step 1 — Generate Tests Using the Prompt File

Open Copilot Chat in Agent Mode and send:

```text
#test-inventory-api.prompt.md

Generate all tests as specified. Create the conftest.py first, then the unit tests, then the functional tests.

Important:
- Use in-memory SQLite for all tests (do not write to disk)
- All tests must be independent (no shared state between tests)
- Use the fixtures defined in conftest.py
- Include at least 15 tests total (minimum coverage for 60% target)
```

> Copilot will read the FRD acceptance criteria and generate tests that match exactly.

---

## Step 2 — Review Generated Tests

Open `tests/unit/test_domain_logic.py` and verify:

- [ ] Tests for `validate_coffee_bean()` — valid and invalid cases
- [ ] Tests for `validate_brew_schedule()` — valid and invalid cases
- [ ] Tests for `is_valid_status_transition()` — all valid and invalid transitions
- [ ] Tests for `is_low_stock()` — at threshold, below threshold, above threshold

Open `tests/functional/test_inventory_api.py` and verify:

- [ ] Each API endpoint has at least 3 tests (happy path + 2 edge cases)
- [ ] Test for 409 Conflict on duplicate item name
- [ ] Test for 404 on non-existent item
- [ ] Test for 422 on negative quantity
- [ ] Test for authentication failure (missing `X-API-Key` → 401)
- [ ] List endpoint returns empty array (not 404) for empty inventory

---

## Step 3 — Run the Tests

In the terminal:

```bash
cd src
pytest ../tests/ -v
```

Expected output:
```
tests/unit/test_domain_logic.py ........ 8 passed
tests/functional/test_inventory_api.py ......... 9 passed
17 passed in X.XXs
```

If any tests fail, in Copilot Chat:

```text
The following test is failing: [paste test name and error]
Fix the implementation in src/smartcafe/ to make the test pass.
Do not change the test itself.
```

---

## Step 4 — Check Coverage

```bash
cd src
pytest ../tests/ --cov=smartcafe --cov-report=term-missing
```

Look for the coverage percentage. Target: **≥ 60%**.

If below 60%, ask Copilot:

```text
My test coverage is XX%. The following lines are uncovered: [paste output].
Add tests for the most critical uncovered paths.
```

---

## Step 5 — Invoke the Test Runner Skill

In Copilot Chat:

```text
Run the test runner skill to give me a full summary of test results and coverage.
```

Copilot will execute the full workflow from `test-runner.skill.md` and produce a formatted summary.

---

## Key Takeaway

> Specification-driven test generation (FRD → tests) produces tests that actually verify requirements — not just code shape. When requirements change, re-run the prompt and Copilot updates the tests accordingly.

---

**Next**: [Exercise 12 — Security Review →](./exercise-12-security-review.md)
