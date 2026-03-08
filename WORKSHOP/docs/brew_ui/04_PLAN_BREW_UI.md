# Implementation Plan: Brew Bean Scheduling UI (Workshop Exercise 2)

## Phase 1 — Setup
- Choose stack (framework/language/testing)
- Initialize project scaffold
- Create base folders: `src/components`, `src/domain`, `src/state`, `tests`

## Phase 2 — Domain Logic
- Implement `BrewItem` type/model
- Implement validation functions
- Implement status transition function with guard rules
- Add unit tests for domain logic

## Phase 3 — UI Implementation
- Build create form UI
- Build brew list UI
- Build row action controls (start/complete/cancel)
- Wire in-memory state updates
- Show validation and transition errors

## Phase 4 — Testing
- Add component/integration tests for:
  - create flow
  - status transition flow
  - invalid transition case
- Run tests and fix failures

## Phase 5 — Demo Readiness
- Verify UI runs locally
- Verify in-memory behavior (reload resets data)
- Validate acceptance criteria from FRD

## Deliverables
- Working UI app (no API)
- Tests passing
- Requirements docs updated if needed
