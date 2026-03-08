# SmartCafé BrewMaster - Customer Requirements (2-Hour Workshop Edition)

**Version**: 1.0  
**Date**: March 2026  
**Status**: Customer Approved for 2-Hour Workshop

**⏱️ Scope**: 2 hours of implementation  
**📚 Goal**: Demonstrate complete SDLC (Requirements → BRD → FRD → Plan → Code → Test)

---

## 1. Executive Summary

**Project Name**: SmartCafé BrewMaster (MVP - 2 Hour Workshop)  
**Project Type**: Greenfield Application (Build from Scratch)  
**Business Domain**: Café Operations Management  
**Target Users**: Café staff (baristas and managers)

SmartCafé BrewMaster is a **minimal viable product (MVP)** that manages core café operations: tracking coffee bean inventory and scheduling brew batches. The system demonstrates the complete software development lifecycle through a small but functional application that can be built, tested, and documented within 2 hours.

---

## 2. Business Context

### 2.1 Current Problem

The café currently operates with:
- **Manual inventory tracking**: Spreadsheets, inconsistent updates, stock-outs
- **Paper-based brew schedules**: No visibility, confusion about what's brewing
- **No quick lookup**: Staff waste time finding inventory info or brew status

### 2.2 Stakeholders

| Role | Needs |
|------|-------|
| **Barista** | Check brew schedule, start/complete brews |
| **Café Manager** | View inventory levels, check stock status |

---

## 3. High-Level Goals

### 3.1 Functional Goals (MVP Only)

1. **Inventory Management**
   - View all coffee bean items (name, quantity in kg)
   - Add new coffee bean to inventory
   - Update quantity when beans used or restocked
   - Query current quantity of specific bean

2. **Brew Scheduling**
   - Schedule a new brew (recipe name, time, duration in minutes)
   - View all scheduled brews
   - Mark brew as completed
   - Cancel brew if needed

### 3.2 Non-Functional Goals

- **Simplicity**: Single interface (CLI or API, team chooses)
- **Testability**: Core operations covered by unit tests
- **Documentation**: API/CLI documented with examples
- **Code Quality**: Clean, readable code with comments

---

## 4. Scope Definition

### 4.1 In Scope (2-Hour MVP)

**Core Features**
- [ ] Inventory model: coffee bean name, quantity (kg)
- [ ] Inventory operations: add item, view item, update quantity, list all
- [ ] Brew schedule model: recipe name, start time, duration (minutes), status
- [ ] Brew operations: schedule brew, view brew, mark complete, cancel
- [ ] Single interface: CLI OR REST API (team chooses)
- [ ] Basic data validation (quantity ≥ 0, duration > 0)
- [ ] In-memory or simple persistent database
- [ ] Unit tests for core operations (target >60% coverage)

**Testing**
- [ ] Unit tests for business logic
- [ ] Happy path and error case tests
- [ ] Test coverage report

---

## 5. Functional Requirement Summary (High-Level)

The solution must support two capabilities only:

1. **Inventory Tracking**
   - Add coffee bean item
   - View one item
   - View all items
   - Update quantity

2. **Brew Scheduling**
   - Create brew schedule
   - View one brew
   - View all brews
   - Update brew status (start/complete/cancel)

**Validation rules (high-level):**
- Quantity cannot be negative
- Duration must be greater than zero
- Duplicate item names are not allowed
- Invalid status transitions are rejected

---

## 6. Data Requirement Summary (High-Level)

The system stores only two business entities:
- **CoffeeBean** (name, quantity, updated time)
- **BrewSchedule** (recipe, schedule time, duration, status)

Implementation details (schema, fields, storage type) are intentionally deferred to FRD/TRD.

---

## 7. Interface Requirement Summary

Teams must implement **one interface** for workshop delivery:
- REST API

Interface contract details (commands, endpoints, payloads, response format) must be defined in FRD.

---

## 8. Quality Requirement Summary

For workshop acceptance:
- Application runs end-to-end for both features
- Core validations are enforced
- Unit tests exist for happy path and key failures
- Basic documentation is available (run steps + feature usage)

Target quality bar for 2-hour scope:
- Clear code structure
- Meaningful tests
- Demonstrable feature flow

---

## 10. SDLC Deliverables for Workshop

This requirement document is brief. So generate the following artifacts:

1. **BRD** from this requirement file
2. **TRD** (optional if facilitator asks)
3. **FRD** with functional details
4. **Implementation Plan** with phases/tasks
5. **Work Items** (GitHub Issues / ADO / Jira)
6. **Code Implementation**
7. **Test Cases and Results**

---

## 11. Workshop Timeline (2 Hours)

- **0:00-0:20** Requirements → BRD
- **0:20-0:40** BRD → FRD (and TSD if needed)
- **0:40-1:00** FRD → Implementation Plan + Work Items
- **1:00-1:40** Implement MVP scope
- **1:40-2:00** Tests + demo + wrap-up

---

## 12. Acceptance Criteria (Workshop)

The submission is accepted when:
- Inventory feature works end-to-end
- Brew scheduling feature works end-to-end
- At least one interface is working (CLI or API)
- Unit tests are present and passing
- BRD, FRD, and Plan are created from this requirement file
- Work items/tickets are created from the implementation plan

---

---

## 14. Document History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | Mar 2026 | Customer | Initial requirements |
| 1.1 | Mar 2026 | Workshop Team | Condensed to 2-hour high-level brief |

