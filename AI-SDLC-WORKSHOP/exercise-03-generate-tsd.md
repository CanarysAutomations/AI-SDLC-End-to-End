# Exercise 03 — Generate TSD

**Duration**: 4 minutes  
**Copilot Feature**: TSD Custom Agent  
**Goal**: Use the TSD Author agent to generate a Technical Specification Document from the BRD, defining the system architecture, data models, and API contracts.

---

## Background

The TSD (Technical Specification Document) bridges the gap between business requirements (BRD) and implementation. It defines *how* the system will be built: architecture style, technology stack, data models, and API design — without writing any code.

---

## Prerequisites

- [ ] Exercise 02 completed — `doc/brd.md` exists and is reviewed
- [ ] TSD Author agent exists in `.github/agents/tsd.agent.md`

---

## Step 1 — Open Copilot Chat with TSD Agent

1. Open Copilot Chat (`Ctrl+Alt+I`)
2. Select the **TSD Author** agent from the agent selector

---

## Step 2 — Send the Generation Prompt

```text
Read doc/brd.md and requirement.md. Generate a complete TSD for SmartCafé BrewMaster.

The TSD must cover:
- Architecture: Python + Flask/FastAPI, SQLite, layered structure (api / domain / adapters)
- Include Mermaid component diagram and ER diagram for CoffeeBean and BrewSchedule entities
- Full API endpoint catalogue for both Inventory Management and Brew Scheduling
- Authentication: X-API-Key header
- All validation rules from requirement.md
- NFR traceability back to BRD

Save output to doc/tsd.md.
```

---

## Step 3 — Review the Output

Open `doc/tsd.md` and verify:

- [ ] Mermaid `graph TD` or `C4Context` architecture diagram is present
- [ ] Mermaid `erDiagram` shows CoffeeBean and BrewSchedule with all fields
- [ ] API endpoint table covers all 11 endpoints (5 Inventory + 6 Brew)
- [ ] Technology stack table with Python, Flask/FastAPI, SQLite, pytest
- [ ] Security section mentions X-API-Key and OWASP mitigations
- [ ] NFR traceability table references BRD requirement IDs (BR-NF-001…)

> **Tip**: If Mermaid diagrams don't render, install the [Mermaid Preview extension](https://marketplace.visualstudio.com/items?itemName=MermaidChart.vscode-mermaid-chart) in VS Code.

---

## Key Takeaway

> The TSD is the technical contract. Every code implementation in Exercise 08 and database setup in Exercise 09 follows the structures defined here. Generating it with the TSD Agent ensures consistency between documentation and implementation.

---

**Next**: [Exercise 04 — Generate FRD →](./exercise-04-generate-frd.md)
