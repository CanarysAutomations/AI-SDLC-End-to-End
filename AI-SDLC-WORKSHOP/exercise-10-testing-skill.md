# Exercise 10 — Testing Skill & Prompt File

**Duration**: 5 minutes  
**Copilot Feature**: Skills (`.skill.md`) + Prompt Files  
**Goal**: Create a reusable test-runner skill and a test generation prompt file that teams can invoke to run tests and generate new test cases consistently.

---

## Background

A **Skill** in GitHub Copilot is a named workflow bundle stored in a `.skill.md` file. Unlike one-off prompts, skills are invoked by name and execute a repeatable, multi-step workflow — like "run all tests and summarize results."

A **Prompt File** (`.prompt.md`) is a reusable prompt template. Your test generation prompt captures the exact test strategy you want Copilot to follow — so any team member can generate consistent tests.

---

## Prerequisites

- [ ] Exercise 08 completed — Inventory API implemented in `src/smartcafe/`
- [ ] Exercise 05 completed — `.github/copilot-instructions.md` exists

---

## Step 1 — Create the Test Runner Skill

Create `.github/skills/test-runner.skill.md` with this content:

```markdown
# Test Runner Skill

## Description
Run all tests for SmartCafé BrewMaster, generate a coverage report, and summarize results.

## When to Use
Invoke this skill when you want to:
- Verify all tests pass after code changes
- Check current test coverage
- Get a summary of failing tests with actionable fixes

## Workflow

### Step 1 — Install Dependencies
```bash
pip install -r requirements.txt
pip install pytest pytest-cov
```

### Step 2 — Run Tests with Coverage
```bash
cd src
pytest ../tests/ -v --cov=smartcafe --cov-report=term-missing --cov-report=html:../coverage_report
```

### Step 3 — Analyze Results
After running, provide:
1. Total tests run / passed / failed / skipped
2. Coverage percentage per module
3. For each failing test: the test name, error message, and a suggested fix
4. List of uncovered lines that are high-risk (validation logic, error handlers)

### Step 4 — Coverage Gate
If coverage is below 60%, identify the top 3 most impactful tests to add and show the test code.

## Output Format
```
## Test Results
✅ X passed | ❌ Y failed | ⏭ Z skipped
Coverage: XX% (target: 60%)

### Failing Tests
| Test | Error | Suggested Fix |
|------|-------|---------------|

### Coverage Gaps (High Priority)
| Module | Uncovered Lines | Risk |
|--------|----------------|------|
```
```

---

## Step 2 — Create the Test Generation Prompt File

Create `.github/prompts/test-inventory-api.prompt.md`:

```markdown
---
mode: agent
tools: [vscode, read, edit, search]
description: Generate comprehensive unit and functional tests for the Inventory Management API.
---

Read the following files before generating tests:
- doc/frd.md (acceptance criteria and validation rules)
- src/smartcafe/domain/models.py
- src/smartcafe/domain/logic.py
- src/smartcafe/api/inventory.py
- src/smartcafe/adapters/db.py
- .github/copilot-instructions.md

Generate tests following these requirements:

## Test Organization
Place tests in:
- tests/unit/test_domain_logic.py     ← Pure function tests
- tests/unit/test_models.py           ← Model validation tests
- tests/functional/test_inventory_api.py  ← API endpoint tests

## Test Naming Convention
test_[action]_[scenario]_[expected_result]
Examples: test_add_coffee_bean_valid_data_returns_201
          test_add_coffee_bean_negative_quantity_returns_422
          test_get_inventory_item_nonexistent_id_returns_404

## Coverage Requirements
For EACH inventory endpoint, generate:
1. Happy path test (valid input → success response)
2. Validation failure test (invalid input → 400/422)
3. Edge case test (boundary values, duplicates)

## Required Test Scenarios
### POST /api/v1/inventory
- Valid coffee bean added → 201 with full object
- Duplicate name → 409 Conflict
- Negative quantity → 422
- Missing required field → 422
- Empty name → 422

### GET /api/v1/inventory/{id}
- Existing ID → 200 with data
- Non-existent ID → 404
- Invalid ID format → 400

### PUT /api/v1/inventory/{id}
- Valid update → 200 with updated data
- Update non-existent item → 404
- Set quantity to negative → 422

### DELETE /api/v1/inventory/{id}
- Existing item deleted → 200
- Non-existent ID → 404

### GET /api/v1/inventory (list)
- Returns all items with correct structure → 200
- Filter by low_stock=true returns only low-stock items → 200
- Empty inventory returns empty list (not 404) → 200

## Fixtures Required
Create conftest.py with:
- app fixture (Flask test client, isolated SQLite in-memory DB)
- auth_headers fixture ({"X-API-Key": "test-key-123"})
- sample_coffee_bean fixture (pre-inserted test record)
```

---

## Step 3 — Verify the Files Exist

Check that both files are created:
```
.github/
├── skills/
│   └── test-runner.skill.md
└── prompts/
    └── test-inventory-api.prompt.md
```

---

## Key Takeaway

> Skills make workflows repeatable across a team. Instead of each developer remembering the right pytest flags and coverage commands, the skill defines the workflow once. Prompt files ensure test generation follows a consistent strategy — not random test output.

---

**Next**: [Exercise 11 — Unit & Functional Tests →](./exercise-11-unit-functional-tests.md)
