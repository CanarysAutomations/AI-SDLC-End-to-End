# FRD: Brew Bean Scheduling UI (Workshop Exercise 2)

## 1. Functional Features

### F1. Create Brew Schedule
User enters recipe name, start time, and duration; system creates a new in-memory brew record with status `scheduled`.

### F2. View Brew List
User sees all brew records with status and key metadata.

### F3. Update Brew Status
User can progress lifecycle using allowed transitions only.

### F4. Cancel Brew
User can cancel a `scheduled` or `brewing` brew.

### F5. Client-Side Validation
UI blocks invalid input and displays actionable errors.

## 2. UI Requirements
Required UI elements:
1. Create form:
   - Recipe name input
   - Start time input
   - Duration input
   - Submit button
2. Brew list/table/cards:
   - ID, recipe, start time, duration, status
3. Row actions:
   - Start (`scheduled -> brewing`)
   - Complete (`brewing -> done`)
   - Cancel (`scheduled|brewing -> canceled`)
4. Filter controls:
   - Optional status filter (All/scheduled/brewing/done/canceled)

## 3. Acceptance Criteria

### AC1 Create
- Valid form submission adds one brew item
- New item appears immediately in list
- Defaults to `scheduled`

### AC2 Validation
- Empty recipe blocked
- Non-positive duration blocked
- Invalid start time blocked

### AC3 Transitions
- Valid transitions succeed
- Invalid transitions are blocked with message

### AC4 Cancel
- Cancel works only for `scheduled` and `brewing`
- Canceled items remain visible with `canceled` status

### AC5 In-Memory Only
- No API calls are made
- Data resets on app refresh/reload

### AC6 Basic Test Coverage
- Validation and transition logic tested
- At least one UI flow test for create + transition
