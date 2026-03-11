# SmartCafé BrewMaster — Project Requirement

**Version**: 1.0 | **Date**: March 2026 |

---

## Overview

**SmartCafé BrewMaster** is a greenfield café operations management system to be built from scratch.  
You are the development team. GitHub Copilot is your AI pair programmer.  
Your goal: take this requirement through every phase of the SDLC in 75 minutes.

---

## Business Context

A growing café chain currently manages operations manually:

| Problem | Impact |
|---------|--------|
| Coffee bean inventory tracked on paper/spreadsheets | Frequent stock-outs, wasted orders |
| Brew schedules written on whiteboards | Staff confusion, missed batches |
| No real-time status visibility | Manager must physically check |

**Solution**: A REST API-based system that digitizes inventory tracking and brew scheduling.

---

## Core Features (MVP)

### Feature 1 — Inventory Management

The system must allow staff to:

1. **Add** a new coffee bean item (name, quantity in kg, unit cost)
2. **View** a specific item by name or ID
3. **List** all inventory items with current stock
4. **Update** quantity when beans are used or restocked
5. **Delete** an item from inventory
6. **Low-stock alert**: flag items below a configurable threshold (default: 1 kg)

### Feature 2 — Brew Scheduling

The system must allow staff to:

1. **Schedule** a new brew (recipe name, start time, duration in minutes, assigned barista)
2. **View** a specific brew schedule by ID
3. **List** all brew schedules (filter by status: pending / in-progress / completed / cancelled)
4. **Start** a brew (change status to in-progress)
5. **Complete** a brew (change status to completed, record actual end time)
6. **Cancel** a brew schedule

---

## Data Model (High-Level)

### CoffeeBean
- `id` — unique identifier
- `name` — coffee bean variety (unique)
- `quantity_kg` — current stock in kilograms (≥ 0)
- `unit_cost` — cost per kg
- `low_stock_threshold_kg` — alert threshold (default 1.0)
- `updated_at` — last modified timestamp

### BrewSchedule
- `id` — unique identifier
- `recipe_name` — name of the coffee recipe
- `scheduled_at` — planned start datetime (UTC)
- `duration_minutes` — planned brew duration (> 0)
- `assigned_barista` — name of responsible barista
- `status` — one of: `pending`, `in_progress`, `completed`, `cancelled`
- `started_at` — actual start time (set when started)
- `completed_at` — actual end time (set when completed)
- `created_at` — creation timestamp

---

## Interface

- **REST API** (JSON over HTTP)
- Base URL: `/api/v1`
- Authentication: API Key via `X-API-Key` header
- Standard HTTP status codes

---

## Validation Rules

| Rule | Detail |
|------|--------|
| `quantity_kg` | Must be ≥ 0 |
| `duration_minutes` | Must be > 0 |
| `name` (CoffeeBean) | Must be unique; max 100 characters |
| `recipe_name` | Required; max 150 characters |
| `status` transitions | `pending → in_progress → completed`; `pending/in_progress → cancelled` |
| Duplicate item names | Rejected with 409 Conflict |

---

## Non-Functional Requirements

| Requirement | Target |
|-------------|--------|
| Language | Python (Flask or FastAPI) |
| Database | SQLite (for workshop simplicity) |
| Test coverage | ≥ 60% on business logic |
| Response time | < 200ms for all endpoints |
| Documentation | README with run instructions and API examples |

---

## Acceptance Criteria

The workshop submission is accepted when:

- [ ] Inventory API is functional (all 5 endpoints working)
- [ ] Brew Scheduling API is functional (all 6 endpoints working)
- [ ] Data persists in SQLite database
- [ ] Input validation enforced
- [ ] Unit tests pass with ≥ 60% coverage
- [ ] BRD, TSD, and FRD documents are generated
- [ ] Implementation plan created with Copilot Plan Mode
- [ ] Application builds and runs without errors

---

*This is your single source of truth. Everything Copilot generates traces back to this document.*
