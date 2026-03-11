# Exercise 02 — Generate BRD

**Duration**: 4 minutes  
**Copilot Feature**: BRD Custom Agent  
**Goal**: Use the BRD Author agent to generate a complete Business Requirements Document from `requirement.md`.

---

## Background

The BRD (Business Requirements Document) is the first formal artifact in the SDLC. It captures business objectives, stakeholders, and requirements in business language — without implementation details. It serves as the **contract between business and the development team**.

---

## Prerequisites

- [ ] Exercise 01 completed — BRD Author agent exists in `.github/agents/brd.agent.md`
- [ ] `requirement.md` is open and readable

---

## Step 1 — Open Copilot Chat with BRD Agent

1. Open Copilot Chat (`Ctrl+Alt+I`)
2. Click the **agent selector** at the bottom of the chat panel
3. Select **BRD Author** from the list

> You should see a new chat session with the BRD Author persona active.

---

## Step 2 — Send the Generation Prompt

Paste this prompt into the chat and press Enter:

```text
Read requirement.md and generate a complete BRD for the SmartCafé BrewMaster system.

Cover both features completely:
1. Inventory Management (add, view, update, delete coffee bean stock, low-stock alerts)
2. Brew Scheduling (schedule, start, complete, cancel brews)

Follow your instructions exactly. Save the output to doc/brd.md.
```

> Copilot will read `requirement.md`, identify all business requirements, and create `doc/brd.md` with full structured content.

---

## Step 3 — Review the Output

Open `doc/brd.md` and verify it contains:

- [ ] Executive Summary mentioning the café inventory and brew scheduling problems
- [ ] At least 8 functional requirements (BR-F-001 through BR-F-008 or more)
- [ ] MoSCoW priorities assigned to each requirement
- [ ] Stakeholder table with Barista, Café Manager, and System Admin
- [ ] Business rules covering quantity validation and status transitions
- [ ] Risk table with at least 3 risks
- [ ] Acceptance criteria section

> **If anything is missing**: In the same chat session, ask the BRD Author agent: `Add the missing [section] to doc/brd.md.`

---

## Key Takeaway

> The BRD separates **what** from **how**. Every technical decision in later exercises (TSD, FRD, code) must trace back to a numbered BRD requirement. This traceability is what makes AI-generated documents production-quality.

---

**Next**: [Exercise 03 — Generate TSD →](./exercise-03-generate-tsd.md)
