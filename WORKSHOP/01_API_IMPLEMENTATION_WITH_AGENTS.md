# API Implementation Workshop: Using Agents for BRD → FRD → Plan

This guide provides **prompts** and step-by-step instructions for creating a REST API layer for **SmartCafé BrewMaster** existing features (Inventory Tracking & Brew Scheduling) using GitHub Copilot custom agents.

---

## Prerequisites

- ✅ VS Code with GitHub Copilot Chat enabled
- ✅ `AI-In-SDLC-Workshop` project open
- ✅ Read `.github/agents/` directory files (agent examples)
- ✅ Familiarity with SmartCafé features from `DEVELOPMENT.md` and `README.md`

---

## Step 1: Create Custom Agents in VS Code

1. In VS Code, Click the **⚙️ Settings icon** in the top-right corner of the Chat panel, Select **"Agents"** → **"Create Agent"**

2. Create Agent: **BRD Writer Agent**

Use these values:
- Name: `BRDWriterAgent`
- Description: Writes business-focused requirement docs without implementation detail.
- Tools: default workspace tools.
- Instructions :  .
- To generate instructions use this prompt in the same agent file click on Ctrl+Shift+I and write a prompt there.
- **BRD Agent Prompt** :
```text
Generate BRD Writer agent instructions for SmartCafé BrewMaster Inventory REST API only.

Scope: inventory tracking (check stock, add/update items, query by SKU, list low-stock). No brew, alerts, IoT.

Must read: copilot-instructions.md 

BRD must include: problem, stakeholders, objectives, MVP scope, use cases, success metrics, constraints.

**Output location: docs/BRD.md**

Generate complete step-by-step instructions this agent should follow.
```

3. Create Agent: **TRD Writer**

Use these values:
- Name: `TRDWriterAgent`
- Description: Converts approved BRD into technical requirements for implementation teams.
- Tools: default workspace tools.
- Instructions :  .
- To generate instructions use this prompt in the agent file click on Ctrl+Shift+I and write  aprompt there.

- **TRD Agent Prompt**:
```text
Generate TRD Writer agent instructions for Inventory REST API only.

Must read: copilot-instructions.md 

TRD must define: API architecture approach, components, data flow, constraints (schema as contract), logging, error handling, auth (X-API-Key), rate limits, and non-functional requirements (latency, uptime).

**Output location: docs/TRD.md**

Generate complete step-by-step instructions this agent should follow..
```


4. Create Agent: **FRD Agent** 

Use these values:
- Name: `FRDWriterAgent`
- Description: Produces a complete Functional Requirements Document (FRD) from the approved BRD, defining exact API behavior, endpoint list, schemas, validation, error model, and acceptance criteria for developers.
- Tools: default workspace tools.
- Instructions :  .
- To generate instructions use this prompt in the agent file click on Ctrl+Shift+I and write a prompt there.

- **FRD Agent Prompt**:
```text
Generate FRD Writer agent instructions for Inventory REST API only.

Must read: docs/01_BRD.md and copilot-instructions.md

Define 6 endpoints: list, get by SKU, create, update, delete, low-stock.
Include: request/response schemas, validation rules, status codes, error format, pagination, examples.
Auth: X-API-Key. Timestamps UTC ISO8601.

**Output location: docs/FRD.md**

Generate complete step-by-step instructions this agent should follow.
```

5. Create Agent: **Plan Agent** 

Use these values:
- Name: `ImplementationPlannerAgent`
- Description: Converts approved FRD into an actionable, phased implementation plan with tasks, files, estimates, risks, and quality gates.
- Tools: default workspace tools.
- Instructions :  .
- To generate instructions use this prompt in the agent file click on Ctrl+Shift+I and write  aprompt there.
- **Plan Agent Prompt**:
```text
Generate Implementation Planner agent instructions for Inventory REST API only.

Must read: docs/03_FRD.md and copilot-instructions.md 

Plan must include phases, tasks, files, dependencies, estimates, risks, quality gates, testing strategy.
Endpoints: inventory list/get/create/update/delete/low-stock.

**Output location: docs/plan.md**

Generate complete step-by-step instructions this agent should follow.
```

# ✅ Implementation Steps (Inventory API + Swagger)

## 2) Generate Docs with Agents  
1. In Copilot Chat: `@BRDWriterAgent` → generate **BRD**.  
2. `@TRDWriterAgent`
    **Type this prompt:**
    ```text
    @TRDWriterAgent
    Create Technical Requirements Document for Inventory REST API based on:
    - REQUIREMENT_DOCS/SMARTCAFE_BREWMASTER_REQUIREMENTS.md
    - docs/01_BRD.md
    I will specify my programming language when prompted.
    ```

3. `@FRDWriterAgent` → generate **FRD**.  
4. `@ImplementationPlannerAgent` → generate **Plan**.  
5. Review & approve.

---
## 3. **steps to create copilot-instructions.md using  BRD, FRD and TRD** 

---

### **1) Create the file**
- Create folder .github if it doesn’t exist.
- Create file: copilot-instructions.md

**Terminal (Windows):**
````bat
mkdir .github
type nul > .github\copilot-instructions.md
````

---

### **2) Open the file in VS Code**
Open copilot-instructions.md in the editor.

---

### **3) Use Ctrl+I (Inline Chat)**
Place the cursor in the empty file and press **Ctrl+I**.

---

### **4) Paste this prompt (uses BRD/FRD/TRD only)**

````markdown
Generate copilot-instructions.md for SmartCafé BrewMaster using ONLY these documents:
- #file:docs/01_BRD.md
- #file:docs/02_TRD.md
- #file:docs/03_FRD.md

Include sections:
1) Project Mission & Scope (from BRD)
2) Architecture Guardrails (from TRD)
3) Data Contracts (exact SQL DDL from FRD; state schema is fixed once created)
4) API Contracts (from FRD endpoints/schemas)
5) Coding Standards (from TRD stack; e.g., PEP 8 if Python)
6) Testing Standards (from TRD; unit + integration, coverage target)
7) Observability (from TRD; correlation fields from FRD)
8) Security & Ops (from TRD)
9) Backward Compatibility Promise (from BRD/TRD/FRD)

Critical requirements:
- Section 3 MUST include exact CREATE TABLE + CREATE INDEX statements from FRD
- All timestamps must be UTC ISO8601
- No breaking changes allowed to schema or API contracts
- Use the tech stack specified in TRD to define standards/tools

Format: Markdown with headers, bullet lists, and SQL code blocks.
Output: .github/copilot-instructions.md
````
---


## 4. Implement Inventory API (Cloud Agent)
1. Open Copilot Chat and use **cloud agent**.  
2. Ask for **API setup + inventory routes only** based on Plan/FRD.  
3. **Prompt:**
    ```bash
    Implement Inventory REST API using the **approved TRD/FRD/Plan**, not a fixed stack.

    Read:
    - docs/02_TRD.md (source of tech stack + architecture)
    - docs/03_FRD.md (endpoint specs, schemas, validation)
    - docs/04_PLAN.md (tasks, files, sequencing)
    - REQUIREMENT_DOCS/SMARTCAFE_BREWMASTER_REQUIREMENTS.md (scope guardrails)
    - copilot-instructions.md ()

    Scope: Inventory only
    - list (pagination + filters)
    - get by SKU
    - create
    - update quantity/reorder_level
    - delete (soft delete if TRD specifies)
    - low-stock list

    Constraints:
    - Follow TRD tech stack decisions
    - Preserve schema contract from TRD/FRD
    - UTC ISO8601 timestamps
    - Standard error format (as FRD/TRD specifies)
    - Auth header and rate limits per TRD

    Deliverables:
    - Implement API per TRD stack
    - Swagger/OpenAPI enabled if TRD specifies
    - Provide exact run command and curl tests matching TRD stack

    If any ambiguity exists, ask for clarification before coding.
    ```
---

## **4. Observe PR Raised by Cloud Agent**

GitHub Copilot (cloud agent) will:
1. **Generate code changes** across multiple files.
2. **Create a Pull Request (PR)** automatically 

**Steps to observe PR:**

1. **Check Copilot Chat** for PR link:
   ```
   ✅ Cloud Agent: I've created PR #123 with inventory API implementation.
   View PR: https://github.com/your-org/AI-In-SDLC-Workshop/pull/123
   ```

2. **Open the PR in GitHub**:
   - Click the link or go to **GitHub → Pull Requests tab**.

3. **Review PR contents**:
   - **Files changed**: Check all modified/added files (routes, schemas, tests, config).
   - **Commit messages**: Should follow conventional commits per copilot-instructions.md
   - **PR description**: Should include summary, scope, risks, schema changes (if any), tests included.

4. **Approve PR** once checklist passes:
   - Click **Review changes** → **Approve** → **Merge pull request**.

---

5. **Verify server is running:**
```text
INFO:      http://0.0.0.0:8000 (Press CTRL+C to quit)
INFO:     Started reloader process
```

---

6. **Verify Implementation in Swagger**

1. **Open Swagger UI** in browser:
   ```
   http://localhost:8000/docs
   ```

2. **Verify all 6 inventory endpoints are present**:
   - `GET /api/v1/inventory` (list with pagination)
   - `GET /api/v1/inventory/{sku}` (get by SKU)
   - `POST /api/v1/inventory` (create)
   - `PATCH /api/v1/inventory/{sku}` (update quantity/reorder_level)
   - `DELETE /api/v1/inventory/{sku}` (delete)
   - `GET /api/v1/inventory/low-stock` (low-stock filter)


**Time Estimate**: BRD + FRD + Plan with agents = **25-40 minutes**  
**Manual Implementation**: Per plan (typically 4-6 hours)