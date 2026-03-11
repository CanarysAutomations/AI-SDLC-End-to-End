# Exercise 09 — Database & SQL _(Optional)_

**Duration**: 5 minutes  
**Copilot Feature**: Local Agent + Custom Instructions  
**Goal**: Generate database schema, migration scripts, and seed data for SmartCafé BrewMaster using the TSD data model.

---

## Background

While Exercise 08 uses SQLAlchemy's auto-create feature, production systems need proper migration management. This exercise creates:
- A `db/schema.sql` with the explicit CREATE TABLE statements
- A `db/seed.sql` with sample data for testing
- An `alembic` migration setup (optional)

---

## Prerequisites

- [ ] Exercise 08 completed — `src/smartcafe/adapters/db.py` exists with SQLAlchemy models

---

## Step 1 — Generate the Database Schema

Open Copilot Chat (default agent) and send:

```text
Read doc/tsd.md (ER diagram section) and src/smartcafe/adapters/db.py.

Generate a complete SQL schema file at db/schema.sql that:

1. Creates the coffee_beans table:
   - id INTEGER PRIMARY KEY AUTOINCREMENT
   - name TEXT NOT NULL UNIQUE (max 100 chars)
   - quantity_kg REAL NOT NULL CHECK (quantity_kg >= 0)
   - unit_cost REAL NOT NULL CHECK (unit_cost >= 0)
   - low_stock_threshold_kg REAL NOT NULL DEFAULT 1.0
   - updated_at TEXT NOT NULL (ISO 8601 datetime)

2. Creates the brew_schedules table:
   - id INTEGER PRIMARY KEY AUTOINCREMENT
   - recipe_name TEXT NOT NULL (max 150 chars)
   - scheduled_at TEXT NOT NULL (ISO 8601 datetime)
   - duration_minutes INTEGER NOT NULL CHECK (duration_minutes > 0)
   - assigned_barista TEXT NOT NULL
   - status TEXT NOT NULL DEFAULT 'pending' CHECK (status IN ('pending','in_progress','completed','cancelled'))
   - started_at TEXT (nullable)
   - completed_at TEXT (nullable)
   - created_at TEXT NOT NULL

3. Add indexes:
   - coffee_beans(name) for quick lookup
   - brew_schedules(status) for filtered queries
   - brew_schedules(scheduled_at) for time-range queries

4. Add a CHECK constraint: completed_at must be NULL when status is not 'completed'

Use SQLite-compatible syntax. Add comments explaining each design decision.
```

---

## Step 2 — Generate Seed Data

```text
Create db/seed.sql with realistic sample data for SmartCafé BrewMaster.

Insert 5 coffee bean records:
- Ethiopian Yirgacheffe: 8.5 kg, £12.50/kg
- Colombian Supremo: 3.2 kg, £9.75/kg (below threshold — triggers low stock)
- Brazilian Santos: 0.5 kg, £8.00/kg (below threshold — triggers low stock)
- Kenyan AA: 12.0 kg, £15.00/kg
- Sumatra Mandheling: 6.3 kg, £11.25/kg

Insert 4 brew schedules:
- One completed brew (with started_at and completed_at set)
- Two pending brews (scheduled for today)
- One cancelled brew

Make sure the data tests all the status values and includes at least 2 low-stock items.
```

---

## Step 3 — Update the App to Use Schema

```text
Update src/smartcafe/adapters/db.py to:
1. Add a function init_db(app) that reads and executes db/schema.sql on startup if tables don't exist
2. Add a function seed_db(app) that reads and executes db/seed.sql (only if the coffee_beans table is empty)
3. Update create_app() in app.py to call init_db() on startup

Do not change any existing API endpoint logic.
```

---

## Step 4 — Verify

```bash
# Remove existing database if present
rm -f smartcafe.db

# Start the app (should auto-initialize the DB)
python -m smartcafe.app

# Verify tables created
sqlite3 smartcafe.db ".tables"
# Expected: brew_schedules  coffee_beans

# Verify seed data
sqlite3 smartcafe.db "SELECT name, quantity_kg FROM coffee_beans;"
```

---

## Key Takeaway

> Separating schema SQL from application code enables database versioning, review, and migration tooling. Copilot generates it consistently from the ER diagram in your TSD — the documentation-to-code traceability is direct.

---

**Next**: [Exercise 10 — Testing Skill & Prompt File →](./exercise-10-testing-skill.md)
