# Exercise 2: Brew Bean Scheduling UI with Copilot Skills + UI Agent (Independent)

This exercise is fully standalone and uses only:
- `REQUIREMENT_DOCS/SMARTCAFE_BREWMASTER_REQUIREMENTS.md`
- `WORKSHOP/docs/brew_ui/01_BRD_BREW_UI.md`

---

## Objective

Build a working **Brew Scheduling UI** using:
- **Custom Skill** (UI Skill)
- **Custom Agent** (UI Agent)

Flow to follow end-to-end:
**BRD → TRD → FRD → Plan → Implement UI → Test UI**

Important constraints:
- No backend API
- No database
- In-memory data only
- UI must be runnable and functional

---

## References to Use

- Agents reference: https://github.com/github/awesome-copilot/tree/main/agents
- Skills reference: https://github.com/github/awesome-copilot/tree/main/skills

Use these repositories as patterns for writing your custom agent and skill instructions.

---

## Prerequisites

- ✅ VS Code with GitHub Copilot Chat enabled
- ✅ Workspace opened: `AI-In-SDLC-Workshop`
- ✅ Requirement file available: `REQUIREMENT_DOCS/SMARTCAFE_BREWMASTER_REQUIREMENTS.md`
- ✅ No starter code required
- ✅ Decide a UI stack in 2 minutes (pick one and proceed)

---

## 20-Minute Fast Track (Recommended)

This version is designed to finish in 20 minutes.

### Fast Track Steps

1) **Scan requirements** (2 min)
- Read only section 3.1 and 5 in `REQUIREMENT_DOCS/SMARTCAFE_BREWMASTER_REQUIREMENTS.md`.

2) **Confirm docs** (2 min)
- Open `WORKSHOP/docs/brew_ui/01_BRD_BREW_UI.md` through `04_PLAN_BREW_UI.md` and skim headings only.
- In `02_TRD_BREW_UI.md`, fill the stack fields quickly.

3) **Create Skill + Agent** (4 min)
- Create `BrewUISkill` and `BrewUIAgent` using the prompts below.

4) **Implement UI** (8 min)
- Invoke `@BrewUIAgent` for scaffold + UI.
- Invoke `/BrewUISkill` once for quick UX improvements.

5) **Quick validation** (4 min)
- Run app and verify create → start → complete → cancel flows.


---

## Phase 0: Prepare SDLC Docs (Already Created for You)

The required docs for this exercise are already present:

- `WORKSHOP/docs/brew_ui/01_BRD_BREW_UI.md`
- `WORKSHOP/docs/brew_ui/02_TRD_BREW_UI.md`
- `WORKSHOP/docs/brew_ui/03_FRD_BREW_UI.md`
- `WORKSHOP/docs/brew_ui/04_PLAN_BREW_UI.md`

### Step 1: Review and finalize docs (Fast skim)

1. Skim BRD, TRD, FRD, and Plan headings only.
2. Ensure these are aligned to the requirements file only.
3. In `02_TRD_BREW_UI.md`, fill the “Participant-Selected Tech Stack” section.

Suggested participant choices (examples only):
- React + TypeScript + Vite + Vitest + Testing Library
- Vue + TypeScript + Vite + Vitest
- Angular + TypeScript + Jasmine/Karma
- Svelte + TypeScript + Vitest

Participants decide the final stack.

---

## Phase 1: Create a Custom UI Skill

### Step 2: Create the Skill

1. Open Copilot Chat settings.
2. Go to Skills and create a new skill.
3. Name: `BrewUISkill`
4. Description: Builds and improves a brew scheduling UI using in-memory state only.
5. Use the awesome-copilot skills examples as structure guidance.

### Step 3: Generate Skill Instructions (Ctrl+Shift+I)

In the skill instructions editor, use:

```text
Create production-ready instructions for a custom Copilot skill named BrewUISkill.

Context source:
- REQUIREMENT_DOCS/SMARTCAFE_BREWMASTER_REQUIREMENTS.md
- WORKSHOP/docs/brew_ui/01_BRD_BREW_UI.md
- WORKSHOP/docs/brew_ui/02_TRD_BREW_UI.md
- WORKSHOP/docs/brew_ui/03_FRD_BREW_UI.md
- WORKSHOP/docs/brew_ui/04_PLAN_BREW_UI.md

Skill mission:
- Build and refine a standalone brew scheduling UI.
- No API calls and no database usage.
- Use in-memory state only.

Must enforce:
- Validation rules from FRD
- Allowed status transitions only
- UTC ISO8601 timestamps for display/storage fields
- Clean component boundaries
- Test generation for domain logic + UI flows

Output style:
- Step-by-step edits
- Minimal, clear code changes
- Include tests and run instructions based on selected stack
```

---

## Phase 2: Create a Custom UI Agent

### Step 4: Create the Agent

1. In Copilot Chat, open Agents.
2. Create Agent.
3. Name: `BrewUIAgent`
4. Description: Implements and validates brew scheduling UI from BRD/TRD/FRD/Plan.
5. Tools: default workspace tools.
6. Use awesome-copilot agents examples as guidance.

### Step 5: Generate Agent Instructions (Ctrl+Shift+I)

In the agent instructions file, use:

```text
Generate complete instructions for BrewUIAgent.

Inputs to always read:
- REQUIREMENT_DOCS/SMARTCAFE_BREWMASTER_REQUIREMENTS.md
- WORKSHOP/docs/brew_ui/01_BRD_BREW_UI.md
- WORKSHOP/docs/brew_ui/02_TRD_BREW_UI.md
- WORKSHOP/docs/brew_ui/03_FRD_BREW_UI.md
- WORKSHOP/docs/brew_ui/04_PLAN_BREW_UI.md

Goals:
1) Implement a standalone Brew Scheduling UI (in-memory only)
2) Follow participant-selected stack from TRD
3) Implement required flows: create, list, status transitions, cancel
4) Add tests for validation and key UI flows
5) Provide run and test commands

Constraints:
- No API/client calls
- No persistence layer
- Keep architecture simple and workshop-friendly
- Ask for clarification only if requirements conflict
```

---

## Phase 3: Implement UI Using Skill + Agent

### Step 6: Invoke UI Agent for scaffold and implementation

In Copilot Chat:

```text
@BrewUIAgent

Implement Exercise 2 Brew Scheduling UI end-to-end using the selected stack in TRD.

Read:
- REQUIREMENT_DOCS/SMARTCAFE_BREWMASTER_REQUIREMENTS.md
- WORKSHOP/docs/brew_ui/01_BRD_BREW_UI.md
- WORKSHOP/docs/brew_ui/02_TRD_BREW_UI.md
- WORKSHOP/docs/brew_ui/03_FRD_BREW_UI.md
- WORKSHOP/docs/brew_ui/04_PLAN_BREW_UI.md

Implement now:
1) Project scaffold (if not present)
2) In-memory brew state model
3) Create form (recipe, start time, duration)
4) Brew list view
5) Actions: start, complete, cancel
6) Validation and transition guard errors
7) Basic UI styling for readability

Do not add API code.
Do not add database code.
```

### Step 7: Invoke UI Skill for focused enhancement

After initial implementation, use the skill:

```text
/BrewUISkill

Improve this UI for workshop demo quality.

Tasks:
1) Improve form validation UX messages
2) Improve list readability and status badges
3) Ensure transition buttons are enabled/disabled correctly
4) Keep logic simple and in-memory only
5) Keep all changes aligned with FRD acceptance criteria
```

---

---

## Phase 4: Demo Validation (UI Must Work)

### Step 10: Manual validation checklist

Verify in running UI:

1. Create a brew with valid input → appears in list as `scheduled`
2. Invalid duration (`0` or negative) shows validation error
3. Start action changes status `scheduled -> brewing`
4. Complete action changes status `brewing -> done`
5. Cancel action works only for `scheduled` and `brewing`
6. Invalid transitions are blocked with clear error message
7. Page reload resets data (proves in-memory behavior)

---

## Deliverables for Participants

1. Working standalone brew scheduling UI
2. BRD/TRD/FRD/Plan reviewed and used
3. Custom Skill: `BrewUISkill`
4. Custom Agent: `BrewUIAgent`
5. Tests passing for core logic and UI flows

---

**Time Estimate**: 20 minutes  
**Key Learning**: Teams can run a fast end-to-end SDLC with Copilot Skills + Agent to deliver a functional UI from requirements, even with no initial codebase.
