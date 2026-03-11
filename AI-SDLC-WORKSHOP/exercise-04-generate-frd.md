# Exercise 04 — Generate FRD

**Duration**: 4 minutes  
**Copilot Feature**: FRD Custom Agent  
**Goal**: Use the FRD Author agent to generate a Functional Requirements Document with use cases, user stories, and testable acceptance criteria.

---

## Background

The FRD (Functional Requirements Document) is the developer's implementation guide. It defines observable behavior: use cases, user stories, acceptance criteria in Gherkin format, and validation rules. It is the **primary input for test case creation**.

---

## Prerequisites

- [ ] Exercise 03 completed — `doc/tsd.md` exists and is reviewed
- [ ] FRD Author agent exists in `.github/agents/frd.agent.md`

---

## Step 1 — Open Copilot Chat with FRD Agent

1. Open Copilot Chat (`Ctrl+Alt+I`)
2. Select the **FRD Author** agent from the agent selector

---

## Step 2 — Send the Generation Prompt

```text
Read doc/brd.md, doc/tsd.md, and requirement.md.
Generate a complete FRD for SmartCafé BrewMaster.

Include:
- Use cases for all inventory operations (UC-INV-001 through UC-INV-005)
- Use cases for all brew scheduling operations (UC-BREW-001 through UC-BREW-006)
- User stories with Given/When/Then acceptance criteria for each use case
- Functional requirements catalogue (FR-001 onwards)
- Data validation requirements per endpoint
- Error handling requirements (400, 404, 409, 422, 500 scenarios)

Save output to doc/frd.md.
```

---

## Step 3 — Review the Output

Open `doc/frd.md` and verify:

- [ ] Use cases exist for all inventory operations with normal and alternative flows
- [ ] Use cases exist for all brew scheduling operations including status transitions
- [ ] Every user story has Given/When/Then acceptance criteria
- [ ] Validation rules match `requirement.md` (quantity ≥ 0, duration > 0, unique names, etc.)
- [ ] Error scenarios defined for duplicate item creation and invalid status transitions
- [ ] FR catalogue lists all functional requirements with priority and BRD reference

---

## Step 4 — Document Checkpoint

At this point you should have:

```
doc/
├── brd.md    ← Business requirements (Exercise 02)
├── tsd.md    ← Technical architecture (Exercise 03)
└── frd.md    ← Functional specification (this exercise)
```

These three documents form your complete specification. Every line of code generated in later exercises traces back to a requirement in one of these files.

---

## Key Takeaway

> The FRD's Given/When/Then acceptance criteria directly become unit and functional test cases in Exercise 11. Writing them now means Copilot can auto-generate precise tests later — not generic ones.

---

**Next**: [Exercise 05 — Custom Instructions →](./exercise-05-custom-instructions.md)
