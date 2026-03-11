# Exercise 06 — Plan Mode: Implementation Plan

**Duration**: 5 minutes  
**Copilot Feature**: Plan Mode + Prompt Files  
**Goal**: Use Copilot's Plan Mode to generate a structured implementation plan, then save it as a reusable prompt file.

---

## Background

**Plan Mode** in GitHub Copilot (Agent Mode with planning) makes Copilot describe *what it will do and why* before taking any action. This gives you a checkpoint to review and redirect before any files are changed.

A **Prompt File** (`.prompt.md`) is a reusable, parameterized chat template. You save a prompt once and invoke it with `#` references or the prompt picker — no re-typing.

---

## Prerequisites

- [ ] Exercise 04 completed — all three docs exist in `doc/`
- [ ] Exercise 05 completed — `.github/copilot-instructions.md` exists

---

## Step 1 — Create the Implementation Plan Prompt File

Create `.github/prompts/implementation-plan.prompt.md` with this content:

```markdown
---
mode: agent
tools: [vscode, read, edit, search, todo]
description: Generate a phased implementation plan for SmartCafé BrewMaster based on the SDLC documents.
---

Read the following files:
- requirement.md
- doc/brd.md
- doc/tsd.md
- doc/frd.md

Generate a detailed, phased implementation plan for the SmartCafé BrewMaster REST API.

The plan must include:

## Phase 1 — Project Setup (Day 1)
- Directory structure creation
- Python virtual environment setup
- Dependency list (requirements.txt)
- SQLite database initialization

## Phase 2 — Domain Layer (Day 1)
- CoffeeBean model with all fields from TSD
- BrewSchedule model with all fields and status enum
- Business logic functions (validation, status transitions)
- Domain-level unit tests

## Phase 3 — Data Layer (Day 1-2)
- SQLAlchemy ORM setup with SQLite
- Repository pattern for CoffeeBean CRUD operations
- Repository pattern for BrewSchedule CRUD operations
- Database session management

## Phase 4 — API Layer (Day 2)
- Flask/FastAPI application setup
- Inventory Management endpoints (5 routes)
- Brew Scheduling endpoints (6 routes)
- X-API-Key authentication middleware
- Global error handling

## Phase 5 — Testing (Day 2)
- Unit tests for business logic (≥ 60% coverage)
- Functional tests for all API endpoints
- Edge case tests for validation rules

## Phase 6 — Documentation & Security (Day 2)
- README with setup and run instructions
- API usage examples
- Security review checklist

For each phase, list:
- Tasks (numbered T-001, T-002…)
- Estimated effort in hours
- Dependencies (which tasks must complete first)
- Acceptance criteria

Save the plan as doc/implementation-plan.md.
```

---

## Step 2 — Invoke Plan Mode

1. Open Copilot Chat (`Ctrl+Alt+I`)
2. Switch to **Agent Mode** (click the mode selector near the bottom)
3. Type or attach the prompt file:

```text
#implementation-plan.prompt.md

Use Plan Mode: describe what you will do before creating any files. Wait for my approval before proceeding.
```

4. Review Copilot's plan description
5. If the plan looks correct, reply: `Proceed with the plan.`

---

## Step 3 — Review the Output

Open `doc/implementation-plan.md` and verify:

- [ ] All 6 phases are present
- [ ] Tasks are numbered (T-001, T-002…)
- [ ] Effort estimates are included
- [ ] Dependencies between tasks are defined
- [ ] Acceptance criteria per phase

---

## Key Takeaway

> Plan Mode is your safety net. For large code generation tasks, always use it first — see what Copilot intends to change before it touches your files. The prompt file makes this repeatable: any team member can run the same plan generation consistently.

---

**Next**: [Exercise 08 — Implement Inventory API →](./exercise-08-implement-inventory.md)

> **Optional**: If time allows, complete [Exercise 07 — GitHub Issues](./exercise-07-github-issues.md) before Exercise 08.
