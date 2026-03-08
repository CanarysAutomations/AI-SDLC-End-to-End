# Exercise 3: Alerts Testing with Test Skill (SDLC Testing Phase)

This exercise demonstrates the **Testing Phase** in AI-powered SDLC by creating comprehensive tests for an existing Alerts System.

---

## Objective

Learn how to:
- Use **Custom Test Skill** to generate comprehensive test suites
- Apply testing strategies for existing code (alerts logic)
- Run tests via CLI and analyze results
- Follow SDLC testing best practices with AI assistance

**Scenario**: The SmartCafé BrewMaster repo already has alerts code implemented. Your job is to create tests for it.

---

## Prerequisites

- ✅ VS Code with GitHub Copilot enabled
- ✅ Python 3.8+ installed
- ✅ Git installed
- ✅ No prior exercises required (this is independent)

---

### Clone and Setup the SmartCafé BrewMaster Repo

https://github.com/CanarysPlayground/AI-In-SDLC-Workshop.git

**Open terminal in VS Code and run:**

# Navigate to workshop folder
cd C:\Users\<username>\AI-In-SDLC-Workshop

###  How to Run This Code

### **Step 1: Setup Environment**
```bash
cd c:\Users\<username>\AI-In-SDLC-Workshop

# Create virtual environment
python -m venv venv

# Activate it
venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

### **Step 2: Initialize Database**
```bash
python -m smartcafe_brewmaster.api.cli init-db
```

### **Step 3: Run Commands**
```bash

#Check what is there in the inventory
python -m smartcafe_brewmaster.api.cli inventory-list


# # Add inventory Use a unique SKU each time (any one insertion)
python -m smartcafe_brewmaster.api.cli inventory-add "BEAN-001" "Ethiopian Beans" 500 grams 100

python -m smartcafe_brewmaster.api.cli inventory-add "BEAN-002" "Ethiopian Beans" 500 grams 100

python -m smartcafe_brewmaster.api.cli inventory-add "BEAN-003" "Kenyan Beans" 400 grams 80

python -m smartcafe_brewmaster.api.cli inventory-add "BEAN-004" "Colombian Beans" 600 grams 120

# Schedule a brew
python -m smartcafe_brewmaster.api.cli schedule-brew "Espresso" 92.5 3

# Check alerts
python -m smartcafe_brewmaster.api.cli check-alerts


```
### Step 4: Create Test Skill in VS Code

1. **Open Copilot Chat** in VS Code
2. Go to **Settings** → **Skills**
3. Click **"Create Skill"**
4. Fill in:
   - Name: `AlertTestSkill`
   - Description: Generates comprehensive tests for SmartCafé alerts system

### Generate Test Skill Instructions (Ctrl+Shift+I)

In the skill instructions editor, paste this prompt:

### Prompt:
Create comprehensive instructions for a Copilot Skill named AlertTestSkill.

Purpose: Generate production-quality tests for SmartCafé BrewMaster alerts system.

Context sources:
- REQUIREMENT_DOCS/SMARTCAFE_BREWMASTER_REQUIREMENTS.md
- smartcafe_brewmaster/services/alerts/ (existing alert logic)
- Any existing tests in smartcafe_brewmaster/tests/

Skill capabilities:
1. Generate unit tests for alert domain logic
2. Generate integration tests for alert workflows
3. Generate edge case and boundary tests
4. Generate test fixtures and mocks
5. Identify missing test coverage
6. Suggest improvements for existing tests

Testing standards:
- Use pytest framework
- Use pytest-mock for mocking
- Follow AAA pattern (Arrange, Act, Assert)
- Include docstrings for test functions
- Test file naming: test_<module>.py
- Target >80% code coverage
- Test both happy paths and error cases

Test categories to generate:
1. Unit tests: validation, business rules, state transitions
2. Integration tests: alert detection end-to-end
3. Edge cases: boundary values, concurrency, idempotency
4. Error cases: invalid inputs, missing data, system failures

Output format:
- Complete test files with imports
- Clear test function names (test_<scenario>_<expected_result>)
- Fixture definitions where needed
- CLI commands to run tests

Constraints:
- Keep tests isolated and independent
- Use mocks for external dependencies
- Keep test functions focused (one assertion per test when possible)
- Include coverage analysis commands

Save the skill
```
```
### Step 5: using Background Agents** to generate and validate tests:
````
1. Open **Copilot Chat**
2. Click the **agent icon** (bottom of chat)
3. Select **"Background Agent"**
````
---

### **Step 6: Assign Test Generation Task to Background Agent**

**Paste this prompt in Background Agent:**

```markdown
Generate comprehensive pytest tests for SmartCafé BrewMaster alerts implementation.

Read:
- #file:smartcafe_brewmaster/services/alerts.py 
- #file:.github/copilot-instructions.md 

Analyse services/alerts.py and identify:
- All functions and methods
- Alert types
- Thresholds 
- Edge cases 
Generate tests/test_alerts.py with:
**Unit Tests:**
**Integration Tests:**
Use pytest mocks for DB and clocks
Save to: tests/test_alerts.py


**Background Agent starts working autonomously.**

---
```
### **Step 7: Observe Background Agent Progress**

**Watch the agent working in Copilot Chat:**

```
🤖 Background Agent: Reading smartcafe_brewmaster/services/alerts.py...
🤖 Background Agent: Reading .github/copilot-instructions.md sections 3, 5, 7, 8, 9...
🤖 Background Agent: Analysing alert functions and thresholds...
🤖 Background Agent: Generating unit tests for burn detection...
🤖 Background Agent: Generating unit tests for overbrew detection...
🤖 Background Agent: Generating idempotency tests...
🤖 Background Agent: Generating integration tests for DB schema...
🤖 Background Agent: Writing tests/services/test_alerts.py...
✅ Background Agent: Done. tests/services/test_alerts.py created.
```

> **Note:** You can continue working while the agent runs in the background.

---

### **Step 8: Review Generated Tests**

Once agent completes, open `tests/services/test_alerts.py` and verify the tests generated
---

### **Step 9: Assign to Background Agent to Validate the tests**

**Open a new Background Agent task and paste:**

```markdown
Validate generated tests for SmartCafé BrewMaster alerts.

Read:
- #file:tests/services/test_alerts.py (generated tests)
- #file:smartcafe_brewmaster/services/alerts.py (implementation)
- #file:.github/copilot-instructions.md 

Perform these validation checks:

1. **Coverage Check:**

2. **Test Quality:**

3. **Gap Analysis:**

Report: List all tests added, gaps found and fixed.
```

**Background Agent validates and fills gaps autonomously.**

---

### **Step 10: Observe Validation Progress**

```
🤖 Background Agent: Checking test coverage against services/alerts.py...
🤖 Background Agent: Validating burn threshold tests (98°C per Section 5)...
🤖 Background Agent: Validating overbrew grace period tests (10% per Section 5)...
🤖 Background Agent: Checking schema field validation (Section 3)...
🤖 Background Agent: Gap found: missing test for system alert type...
🤖 Background Agent: Adding test_system_alert_created()...
🤖 Background Agent: Validating UTC ISO8601 timestamp tests...
✅ Background Agent: Validation complete. 2 gaps found and fixed.
```

---

## Phase 4: Run Tests in CLI

### **Step 11: Run All Alert Tests**

```powershell
# Run all alert tests
pytest tests/services/test_alerts.py -v
```

**Expected output:**
```
tests/services/test_alerts.py::test_burn_alert_detected_above_threshold PASSED
tests/services/test_alerts.py::test_burn_alert_not_triggered_below_threshold PASSED
tests/services/test_alerts.py::test_burn_alert_at_exact_threshold PASSED
tests/services/test_alerts.py::test_overbrew_alert_beyond_grace_period PASSED
tests/services/test_alerts.py::test_overbrew_alert_within_grace_period PASSED
tests/services/test_alerts.py::test_alert_idempotency PASSED
tests/services/test_alerts.py::test_alert_persisted_to_db PASSED
tests/services/test_alerts.py::test_alert_fields_match_schema PASSED
tests/services/test_alerts.py::test_alert_timestamp_is_utc_iso8601 PASSED
tests/services/test_alerts.py::test_system_alert_created PASSED

========== 10 passed in 0.45s ==========
```