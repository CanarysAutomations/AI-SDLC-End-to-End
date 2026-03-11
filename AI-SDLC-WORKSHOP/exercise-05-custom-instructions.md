# Exercise 05 — Custom Instructions

**Duration**: 3 minutes  
**Copilot Feature**: `.github/copilot-instructions.md`  
**Goal**: Create a custom instructions file that injects always-on project context into every Copilot conversation — coding style, architecture decisions, and project conventions.

---

## Background

The `copilot-instructions.md` file is automatically read by GitHub Copilot for every conversation in this workspace. It acts as a **persistent system prompt** — you define it once and Copilot follows it without you repeating yourself.

Without instructions, Copilot guesses at your conventions. With them, it consistently uses the right patterns.

---

## Prerequisites

- [ ] Exercises 01–04 completed — you understand the project architecture from the docs

---

## Step 1 — Open a New Copilot Chat Session

1. Open Copilot Chat (`Ctrl+Alt+I`)
2. Ensure you are using the **default agent** (not one of the custom agents)

---

## Step 2 — Generate the Instructions File

Paste this prompt:

```text
Read doc/brd.md, doc/tsd.md, doc/frd.md, and requirement.md.

Generate a .github/copilot-instructions.md file for the SmartCafé BrewMaster project.

The instructions file must define:

1. Project context: Python REST API for café inventory and brew scheduling
2. Architecture: layered structure — src/smartcafe/api/, src/smartcafe/domain/, src/smartcafe/adapters/
3. Technology stack: Python 3.10+, Flask or FastAPI, SQLite via SQLAlchemy, pytest
4. Coding conventions:
   - Type hints on all function signatures
   - Docstrings on all public functions and classes
   - Snake_case for variables and functions, PascalCase for classes
   - Maximum function length: 30 lines
5. API conventions:
   - All routes prefixed with /api/v1
   - JSON responses always include: data, message, status_code fields
   - Authentication via X-API-Key header
   - HTTP status codes: 200 OK, 201 Created, 400 Bad Request, 404 Not Found, 409 Conflict, 422 Unprocessable Entity
6. Testing conventions:
   - Test files in tests/ directory mirroring src/ structure
   - Use pytest fixtures for test setup
   - Test function names: test_[action]_[scenario]_[expected_result]
7. Error handling: never expose stack traces in API responses; log internally
8. Security: validate and sanitize all inputs; never log sensitive data

Save as .github/copilot-instructions.md.
```

---

## Step 3 — Review and Customize

Open `.github/copilot-instructions.md` and check:

- [ ] Project context section mentions both features (inventory + brew scheduling)
- [ ] Directory structure matches the layered architecture in the TSD
- [ ] Coding conventions match your team's standards
- [ ] API response format is consistent (data, message, status_code)

> **Customize it**: Add any team-specific conventions that Copilot should always follow (e.g., framework choice — Flask vs FastAPI, ORM preference, etc.)

---

## Step 4 — Verify Instructions Are Active

Start a new Copilot Chat and ask:

```text
What is the API authentication method for this project?
```

Copilot should answer **X-API-Key header** without you providing any context — it reads the instructions file automatically.

---

## Key Takeaway

> Custom instructions are a force multiplier. Every exercise from this point forward — implementation, tests, security review — benefits from the context defined here. Copilot will consistently follow your conventions without you repeating them.

---

**Next**: [Exercise 06 — Plan Mode →](./exercise-06-plan-mode.md)
