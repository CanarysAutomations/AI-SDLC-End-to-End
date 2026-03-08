# TRD: Brew Bean Scheduling UI (Workshop Exercise 2)

## 1. Technical Goal
Implement a standalone front-end application for brew scheduling using in-memory state and no API dependency.

## 2. Participant-Selected Tech Stack
Participants must choose the stack before implementation.

Fill this section during workshop:
- UI framework/library: ____________________
- Language: ____________________
- Styling approach: ____________________
- State strategy (local state/store): ____________________
- Test framework: ____________________
- Build/run tool: ____________________

## 3. Architecture (Generic)
Layers:
1. Presentation layer (UI components)
2. State/Domain layer (brew schedule state + validation + transition rules)
3. Utility layer (time formatting, ID generation)

No backend adapters are required.

## 4. Data Model (In-Memory)
`BrewItem`:
- `id: string`
- `recipeName: string`
- `startTimeIso: string` (UTC ISO8601)
- `durationMin: number`
- `status: "scheduled" | "brewing" | "done" | "canceled"`
- `createdAtIso: string`
- `updatedAtIso: string`

## 5. Validation Rules
- `recipeName` required, min length 2
- `durationMin > 0`
- `startTimeIso` must be valid ISO timestamp
- Allowed status transitions:
  - `scheduled -> brewing`
  - `brewing -> done`
  - `scheduled -> canceled`
  - `brewing -> canceled`
- No transition allowed from `done` or `canceled`

## 6. Non-Functional Requirements
- Readable component boundaries
- Predictable state updates
- Simple error messages in UI
- Unit tests for validation + status transitions
- Component/integration tests for key user flows

## 7. Risks
- Over-designing UI beyond workshop scope
- Mixed responsibilities between UI and domain logic
- Missing tests for transition edge cases
