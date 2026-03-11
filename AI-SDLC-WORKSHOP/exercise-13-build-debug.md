# Exercise 13 — Build & Debug

**Duration**: 5 minutes  
**Copilot Feature**: Local Agent + Terminal  
**Goal**: Use the Copilot local agent to run the full application, identify any runtime errors, and debug them interactively with Copilot's help.

---

## Background

Code that passes unit tests can still fail at runtime — missing imports, configuration issues, database initialization errors, or port conflicts. This exercise walks you through a complete build-run-debug cycle with Copilot as your debugging pair.

---

## Prerequisites

- [ ] Exercise 08 completed — all source files exist in `src/smartcafe/`
- [ ] Exercise 11 completed — tests pass
- [ ] Exercise 12 completed — security fixes applied

---

## Step 1 — Install All Dependencies

In the VS Code terminal:

```bash
# Make sure you are in the workspace root
cd c:\Users\kavyashrias\AI-In-SDLC-Workshop

# Activate virtual environment (if not already active)
.\venv\Scripts\Activate.ps1   # Windows
# or: source venv/bin/activate  # macOS/Linux

# Install dependencies
pip install -r src/requirements.txt
```

If you see errors, paste them into Copilot Chat:

```text
I got this error installing dependencies: [paste error]
Fix requirements.txt to resolve this.
```

---

## Step 2 — Create Environment Configuration

```bash
# Copy the example env file
cp src/.env.example src/.env
```

Edit `src/.env` with these values:
```
API_KEY=dev-key-workshop-2026
DATABASE_URL=sqlite:///smartcafe.db
DEBUG=true
PORT=5000
```

---

## Step 3 — Start the Application

```bash
cd src
python -m smartcafe.app
```

Expected output:
```
* Running on http://127.0.0.1:5000
* Database initialized: smartcafe.db
* SmartCafé BrewMaster API ready
```

If you see an error, copy the full traceback and ask Copilot:

```text
The app fails to start with this error: [paste traceback]
The relevant file is: [file path]
Fix the error.
```

---

## Step 4 — Run the End-to-End Smoke Test

Open a new terminal while the server runs:

```bash
# 1. Add a coffee bean
curl -X POST http://localhost:5000/api/v1/inventory \
  -H "Content-Type: application/json" \
  -H "X-API-Key: dev-key-workshop-2026" \
  -d '{"name": "Colombian Supremo", "quantity_kg": 5.0, "unit_cost": 9.75}'

# 2. List all inventory
curl http://localhost:5000/api/v1/inventory \
  -H "X-API-Key: dev-key-workshop-2026"

# 3. Get one item (use the id from step 1)
curl http://localhost:5000/api/v1/inventory/1 \
  -H "X-API-Key: dev-key-workshop-2026"

# 4. Update quantity
curl -X PUT http://localhost:5000/api/v1/inventory/1 \
  -H "Content-Type: application/json" \
  -H "X-API-Key: dev-key-workshop-2026" \
  -d '{"quantity_kg": 3.5}'

# 5. Try without API key — should get 401
curl http://localhost:5000/api/v1/inventory

# 6. Try duplicate name — should get 409
curl -X POST http://localhost:5000/api/v1/inventory \
  -H "Content-Type: application/json" \
  -H "X-API-Key: dev-key-workshop-2026" \
  -d '{"name": "Colombian Supremo", "quantity_kg": 2.0, "unit_cost": 9.75}'
```

---

## Step 5 — Debug Any Failures

If a request returns an unexpected response, ask Copilot:

```text
This API call returns [actual response] but I expected [expected response].

Request: [paste the curl command]
Relevant code: src/smartcafe/api/inventory.py

Debug and fix the issue.
```

---

## Step 6 — Final Test Run

Run the full test suite one more time to confirm everything still passes:

```bash
cd src
pytest ../tests/ -v --cov=smartcafe --cov-report=term-missing
```

All tests must pass before proceeding.

---

## Completion Checklist

- [ ] Application starts without errors
- [ ] All 5 inventory endpoints respond correctly
- [ ] Authentication (X-API-Key) is enforced
- [ ] Duplicate item creation returns 409
- [ ] Non-existent item returns 404
- [ ] All unit and functional tests pass
- [ ] Coverage ≥ 60%

---

## Key Takeaway

> Build-run-debug is a fast feedback loop that Copilot accelerates. Instead of reading documentation to figure out error causes, you paste the traceback and get a targeted fix. The terminal integration means Copilot sees the same error output you do.

---

> 🎉 **You have completed the Mandatory Track!**
> 
> You built a production-quality REST API from a requirement document using GitHub Copilot at every SDLC phase.

---

**Optional**: [Exercise 14 — CI/CD Pipeline →](./exercise-14-cicd.md)
