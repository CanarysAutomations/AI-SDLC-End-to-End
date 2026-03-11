# Exercise 08 — Implement Inventory API

**Duration**: 8 minutes  
**Copilot Feature**: Local Agent (Default)  
**Goal**: Use the Copilot local agent to implement the complete Inventory Management REST API following the TSD and FRD specifications.

---

## Background

The **Local Agent** is the default Copilot agent in VS Code — it has full access to your workspace, can read and write files, run terminal commands, and make multi-file edits. It is the core implementation workhorse.

You have three specification documents. Now you direct the agent to build the code.

---

## Prerequisites

- [ ] Exercise 05 completed — `.github/copilot-instructions.md` exists
- [ ] Exercise 06 completed — `doc/implementation-plan.md` exists
- [ ] All three docs exist: `doc/brd.md`, `doc/tsd.md`, `doc/frd.md`

---

## Step 1 — Set Up the Project Structure

Open Copilot Chat in Agent Mode and send:

```text
Read doc/tsd.md, doc/frd.md, and .github/copilot-instructions.md.

Create the complete project structure for SmartCafé BrewMaster:

src/smartcafe/
├── __init__.py
├── app.py               ← Flask/FastAPI application factory
├── config.py            ← Configuration (API key, database URL)
├── api/
│   ├── __init__.py
│   └── inventory.py     ← Inventory route handlers
├── domain/
│   ├── __init__.py
│   ├── models.py        ← CoffeeBean and BrewSchedule domain models
│   └── logic.py         ← Business logic (validation, transitions)
└── adapters/
    ├── __init__.py
    └── db.py            ← SQLAlchemy models and database setup

Also create:
- requirements.txt (Flask or FastAPI, SQLAlchemy, pytest, pytest-cov)
- .env.example (API_KEY, DATABASE_URL)
- README.md with setup and run instructions

Follow conventions in .github/copilot-instructions.md exactly.
```

---

## Step 2 — Implement the Domain Layer

```text
Implement the domain layer for SmartCafé BrewMaster Inventory Management.

In src/smartcafe/domain/models.py:
- CoffeeBean dataclass with: id, name, quantity_kg, unit_cost, low_stock_threshold_kg, updated_at
- BrewSchedule dataclass with: id, recipe_name, scheduled_at, duration_minutes, assigned_barista, status, started_at, completed_at, created_at
- BrewStatus enum: PENDING, IN_PROGRESS, COMPLETED, CANCELLED

In src/smartcafe/domain/logic.py:
- validate_coffee_bean(name, quantity_kg, unit_cost) → raises ValueError for invalid input
- validate_brew_schedule(recipe_name, scheduled_at, duration_minutes) → raises ValueError for invalid input
- is_valid_status_transition(current: BrewStatus, next: BrewStatus) → bool
- is_low_stock(quantity_kg, threshold_kg) → bool

Add type hints and docstrings to all functions. Write pure functions with no database dependencies.
```

---

## Step 3 — Implement the Inventory API

```text
Implement the Inventory Management REST API using the FRD specification in doc/frd.md.

In src/smartcafe/adapters/db.py, create SQLAlchemy ORM models:
- CoffeeBeanORM mapped to table coffee_beans
- All fields from the domain model
- Database initialization function

In src/smartcafe/api/inventory.py, implement these 5 endpoints:

POST   /api/v1/inventory          → Add new coffee bean item
GET    /api/v1/inventory          → List all inventory items (with low_stock filter query param)
GET    /api/v1/inventory/{id}     → Get specific item by ID
PUT    /api/v1/inventory/{id}     → Update quantity (and optional fields)
DELETE /api/v1/inventory/{id}     → Delete item

Each endpoint must:
- Validate input using domain/logic.py functions
- Return JSON: {"data": ..., "message": "...", "status_code": ...}
- Use correct HTTP status codes: 201, 200, 400, 404, 409, 422
- Authenticate via X-API-Key header middleware

In src/smartcafe/app.py:
- Create the application factory function
- Register the inventory blueprint
- Add global error handlers (404, 422, 500)
- Add X-API-Key authentication middleware
```

---

## Step 4 — Quick Verification

After Copilot finishes, run in the terminal:

```bash
cd src
pip install -r ../requirements.txt
python -c "from smartcafe.app import create_app; app = create_app(); print('App created successfully')"
```

> If you see `App created successfully`, the project structure is correct.

---

## Step 5 — Test One Endpoint Manually

```bash
# Start the server
python -m smartcafe.app

# In a new terminal, test the POST endpoint
curl -X POST http://localhost:5000/api/v1/inventory \
  -H "Content-Type: application/json" \
  -H "X-API-Key: dev-key-123" \
  -d '{"name": "Ethiopian Yirgacheffe", "quantity_kg": 5.0, "unit_cost": 12.50}'
```

Expected response:
```json
{
  "data": {"id": 1, "name": "Ethiopian Yirgacheffe", "quantity_kg": 5.0, ...},
  "message": "Coffee bean added successfully",
  "status_code": 201
}
```

---

## Key Takeaway

> The local agent generates multi-file implementations that follow the architecture you defined. The quality of the output is directly proportional to the quality of your specifications (BRD, TSD, FRD) and instructions. Good docs → good code.

---

**Next**: [Exercise 10 — Testing Skill & Prompt File →](./exercise-10-testing-skill.md)

> **Optional**: Complete [Exercise 09 — Database](./exercise-09-database.md) to add database migrations and SQL scripts.
