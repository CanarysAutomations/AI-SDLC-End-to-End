# BRD: Brew Bean Scheduling UI (Workshop Exercise 2)

## 1. Business Problem
Café staff currently manage brew schedules manually (paper/spreadsheets), causing missed brews, unclear status, and poor shift handover visibility.

## 2. Objective
Build a simple, reliable UI for brew scheduling that allows staff to create, view, progress, and cancel brew jobs quickly during operations.

## 3. Scope (MVP)
In scope:
- Create brew schedule entries
- View all brew entries
- Update brew status (`scheduled` → `brewing` → `done`)
- Cancel brew
- Client-side validation
- In-memory data only (no API, no database)

## 4. Stakeholders
- Barista: create and update brew jobs during shift
- Café Manager: monitor active and completed brews

## 5. Success Criteria
- User can complete full brew lifecycle in UI within 30 seconds
- Validation prevents invalid duration and invalid status changes
- UI remains responsive with at least 100 in-memory records
- Basic tests pass for key user flows

## 6. Constraints
- Source of truth for requirements: `REQUIREMENT_DOCS/SMARTCAFE_BREWMASTER_REQUIREMENTS.md`
- No backend/API for this exercise
- Keep implementation generic and stack-agnostic
