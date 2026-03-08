# Exercise 4: Reporting System with MCP (Model Context Protocol)

This exercise demonstrates **Model Context Protocol (MCP)** for external data integration and reporting following the complete SDLC flow.

---

## What You'll Learn

- Use **MCP** to connect Copilot with external data sources
- Integrate external APIs, databases, and file systems via MCP servers
- Apply MCP throughout SDLC for context-aware requirements and implementation
- Build a reporting system that aggregates data from multiple sources
x
---

## Prerequisites

- ✅ Completed Exercise 1 (Inventory API), Exercise 2 (Brew Scheduling API), Exercise 3 (Alerts System)
- ✅ `.github/copilot-instructions.md` exists
- ✅ VS Code with GitHub Copilot enabled
- ✅ MCP feature enabled in Copilot settings
- ✅ All APIs (Inventory, Brew, Alerts) working

---

## What is MCP?

**Model Context Protocol (MCP)** allows Copilot to:
- Connect to **external data sources** (databases, APIs, file systems)
- Fetch **real-time context** from your infrastructure
- Access **historical data** for analysis
- Integrate with **third-party tools** (monitoring, analytics, documentation systems)

**Use cases:**
- Generate reports from live database data
- Analyze logs and metrics from monitoring systems
- Create documentation from API responses
- Build features that integrate multiple data sources

---

## SDLC Phase 1: Requirements with MCP Context

### Step 1: Configure MCP Server for Database Access

**Create MCP configuration** (`.vscode/mcp-settings.json`):

```json
{
  "mcpServers": {
    "smartcafe-db": {
      "command": "mcp-sqlite",
      "args": ["smartcafe.db"],
      "env": {
        "READONLY": "true"
      }
    },
    "smartcafe-filesystem": {
      "command": "mcp-filesystem",
      "args": ["/data/reports"],
      "env": {
        "ALLOW_WRITE": "true"
      }
    }
  }
}
```

**This enables Copilot to:**
- Query SmartCafé database directly
- Read/write files in `/data/reports` folder

---

### Step 2: Generate Requirements Using MCP Context

**Invoke Copilot with MCP:**

```text
@mcp smartcafe-db

Analyze the current SmartCafé database schema and data to generate requirements for a Reporting System.

Query database via MCP:
1. SELECT * FROM inventory LIMIT 5 (understand inventory data)
2. SELECT * FROM brew_schedule LIMIT 5 (understand brew data)
3. SELECT * FROM alerts LIMIT 5 (understand alert data)

Read:
- .github/copilot-instructions.md section 6 (Reports requirements)

Based on actual data structure, generate:
- docs/reports/01_BRD_REPORTS.md (business requirements for reporting)

Include:
- Current data available (from database queries)
- Stakeholder needs (managers need inventory snapshots, brew summaries, alert analytics)
- Report types: daily inventory snapshot, weekly brew performance, monthly alert summary
- Output format: CSV files to /data/reports/ folder per copilot-instructions.md section 6
- Success metrics: reports generated daily, <5 seconds execution time, 100% accuracy

Wait for my approval before creating file.
```

**MCP will:**
1. Connect to SmartCafé database
2. Query actual data
3. Analyze schema and content
4. Generate BRD based on **real data context**

**Review BRD** → Approve.

---

### Step 3: Generate TRD/FRD/Plan with MCP

**Invoke Copilot with MCP:**

```text
@mcp smartcafe-db

Generate TRD, FRD, and Implementation Plan for Reporting System using database context.

Query via MCP:
1. PRAGMA table_info(inventory) (get inventory schema)
2. PRAGMA table_info(brew_schedule) (get brew schema)
3. PRAGMA table_info(alerts) (get alerts schema)
4. SELECT COUNT(*) FROM inventory (data volume)
5. SELECT COUNT(*) FROM brew_schedule (data volume)
6. SELECT COUNT(*) FROM alerts (data volume)

Read:
- docs/reports/01_BRD_REPORTS.md
- .github/copilot-instructions.md sections 6, 7, 8, 9

Generate:
1. docs/reports/02_TRD_REPORTS.md (technical requirements)
   - Report generation architecture
   - Data aggregation strategy
   - CSV format per copilot-instructions.md section 6
   - Scheduling strategy (cron or on-demand)

2. docs/reports/03_FRD_REPORTS.md (functional requirements)
   - Report types with exact SQL queries (based on actual schema)
   - CSV column specifications
   - API endpoints: generate report, list reports, download report

3. docs/reports/04_PLAN_REPORTS.md (implementation plan)
   - Task breakdown
   - File structure
   - Testing strategy

Use actual schema from MCP queries to define exact reports.
Wait for my approval before creating files.
```

**Review all 3 docs** → Approve.

---

## SDLC Phase 2: Implementation with MCP

### Step 4: Implement Report Generation Service

**Invoke Copilot with MCP:**

```text
@mcp smartcafe-db @mcp smartcafe-filesystem

Implement Reporting System based on approved requirements.

Read from MCP:
1. Database schema (inventory, brew_schedule, alerts tables)
2. Sample data (5 rows from each table)
3. File system permissions for /data/reports/

Read:
- docs/reports/03_FRD_REPORTS.md
- docs/reports/04_PLAN_REPORTS.md
- .github/copilot-instructions.md sections 6, 7, 9, 11

Implement:
1. Report generation service:
   - services/reports/report_generator.py
   - Generate inventory snapshot CSV
   - Generate brew performance CSV
   - Generate alert summary CSV

2. Report queries:
   - services/reports/queries.py
   - SQL queries based on actual schema from MCP
   - Aggregation logic for summaries

3. CSV writer:
   - services/reports/csv_writer.py
   - Write CSVs to /data/reports/ via MCP filesystem
   - Follow format from copilot-instructions.md section 6

4. API routes:
   - api/routes/reports.py
   - POST /api/v1/reports/generate (generate report)
   - GET /api/v1/reports (list available reports)
   - GET /api/v1/reports/{filename} (download report)

Follow:
- Coding standards from copilot-instructions.md section 7
- Dependency injection from section 9
- Logging with correlation fields from section 11
- Reproducibility requirement from section 6 (pure reads, no mutations)

Generate implementation plan before making changes.
Wait for my approval before implementing.
```

**Background process:**
1. MCP queries database to understand exact schema
2. Generates SQL queries that match **actual table structure**
3. Plans file operations via MCP filesystem
4. Creates implementation plan

**Review plan** → Approve → Copilot implements.

---

## SDLC Phase 3: Testing with MCP

### Step 5: Generate Tests Using Live Data

**Invoke Copilot with MCP:**

```text
@mcp smartcafe-db

Generate comprehensive test suite for Reporting System using actual database data.

Query via MCP:
1. SELECT * FROM inventory WHERE quantity <= reorder_level (low-stock items)
2. SELECT * FROM brew_schedule WHERE status = 'done' (completed brews)
3. SELECT * FROM alerts WHERE severity = 'error' (critical alerts)

Read:
- services/reports/ (report generation logic)
- api/routes/reports.py (report API)
- docs/reports/03_FRD_REPORTS.md (acceptance criteria)
- .github/copilot-instructions.md section 8 (testing standards)

Generate tests:
1. Unit tests:
   - tests/services/reports/test_report_generator.py
   - Test query logic with sample data from MCP
   - Test CSV formatting
   - Test reproducibility (same input → same output)

2. Integration tests:
   - tests/api/routes/test_reports_routes.py
   - Test all 3 report API endpoints
   - Test file generation via MCP filesystem
   - Test report download

3. Data validation tests:
   - Verify CSV columns match FRD specification
   - Verify data accuracy against source tables
   - Verify UTC ISO8601 timestamps
   - Verify no data mutations (pure reads)

Use actual data from MCP for realistic test cases.
Target >80% coverage per copilot-instructions.md section 8.

Wait for my approval before creating files.
```

**MCP benefits:**
- Tests use **real data patterns** from your database
- Test cases are **context-aware** (based on actual low-stock items, completed brews, etc.)
- More realistic than mock data

**Review test plan** → Approve → Run tests:

```bash
pytest tests/services/reports/ tests/api/routes/test_reports_routes.py -v
```

---

## SDLC Phase 4: Validation with MCP

### Step 6: Validate Report Accuracy

**Invoke Copilot with MCP:**

```text
@mcp smartcafe-db @mcp smartcafe-filesystem

Validate generated reports against source database.

1. Generate inventory snapshot report via API:
   POST http://localhost:8000/api/v1/reports/generate
   Body: {"report_type": "inventory_snapshot"}

2. Read generated CSV via MCP filesystem:
   /data/reports/inventory_snapshot_YYYYMMDD.csv

3. Query source data via MCP database:
   SELECT * FROM inventory ORDER BY item_sku

4. Compare:
   - Row count matches
   - All columns present per copilot-instructions.md section 6
   - Data values match exactly
   - Timestamps are UTC ISO8601

Generate validation report:
- docs/reports/05_VALIDATION_REPORT.md
- Include: pass/fail for each report type, discrepancies found, accuracy metrics

Wait for my approval.
```

**Manual verification** (if MCP validation passes):

1. Generate reports via Swagger:
```
http://localhost:8000/docs
POST /api/v1/reports/generate
```

2. Check `/data/reports/` folder:
```bash
ls -la /data/reports/
```

Expected files:
- `inventory_snapshot_20260307.csv`
- `brew_performance_20260307.csv`
- `alert_summary_20260307.csv`

3. Open CSV and verify:
- ✅ Columns match FRD specification
- ✅ Data is accurate (spot-check against Swagger queries)
- ✅ Timestamps are UTC ISO8601
- ✅ No sensitive data leaked

---

## SDLC Phase 5: MCP-Powered Documentation

### Step 7: Generate Documentation from Live System

**Invoke Copilot with MCP:**

```text
@mcp smartcafe-db @mcp smartcafe-filesystem

Generate comprehensive reporting documentation using live system context.

Query via MCP:
1. SELECT report_type, COUNT(*) as total FROM (actual reports metadata if tracked)
2. List files in /data/reports/ via MCP filesystem

Read:
- api/routes/reports.py (API implementation)
- services/reports/ (report generation logic)
- docs/reports/03_FRD_REPORTS.md (requirements)

Generate:
- docs/reports/06_REPORTING_USER_GUIDE.md

Include:
1. Overview of available reports (with examples from actual generated files)
2. How to generate reports (API examples with real endpoints)
3. Report schemas (CSV columns with sample data from MCP filesystem)
4. Scheduling guide (if implemented)
5. Troubleshooting (common issues from logs)

Use actual file examples from MCP filesystem:
- Show real CSV content (first 3 rows)
- Show actual file sizes
- Show timestamp formats

Wait for my approval.
```

**Review user guide** → Approve.

---

## SDLC Phase 6: MCP-Powered Analytics

### Step 8: Generate Analytics Report

**Invoke Copilot with MCP:**

```text
@mcp smartcafe-db

Analyze SmartCafé usage patterns and generate insights report.

Query via MCP:
1. SELECT COUNT(*), AVG(quantity), SUM(quantity) FROM inventory
2. SELECT status, COUNT(*) FROM brew_schedule GROUP BY status
3. SELECT alert_type, severity, COUNT(*) FROM alerts GROUP BY alert_type, severity
4. SELECT DATE(start_time) as date, COUNT(*) as brews FROM brew_schedule GROUP BY date ORDER BY date DESC LIMIT 30
5. SELECT item_sku, quantity, reorder_level FROM inventory WHERE quantity <= reorder_level

Analyze:
- Inventory trends (avg stock levels, low-stock frequency)
- Brew performance (completion rate, cancellation rate)
- Alert patterns (most common alert types, severity distribution)
- Usage patterns (busiest days, trends)

Generate:
- docs/reports/07_ANALYTICS_INSIGHTS.md

Include:
- Summary statistics
- Trend analysis
- Recommendations (e.g., "Reorder coffee beans more frequently")
- Visualizations (ASCII charts or mermaid diagrams)

Wait for my approval.
```

**Review insights** → Use for business decisions.

---

## Summary: MCP Throughout SDLC

| SDLC Phase | MCP Usage | Benefit |
|------------|-----------|---------|
| **Requirements** | Query database for current state | Requirements based on **actual data** |
| **Design** | Analyze schema via MCP | Design matches **real structure** |
| **Implementation** | Generate queries from schema | SQL queries are **schema-accurate** |
| **Testing** | Use live data for test cases | Tests are **realistic** |
| **Validation** | Compare reports to source | Accuracy validation **automated** |
| **Documentation** | Generate docs from live system | Docs are **always up-to-date** |
| **Analytics** | Query for insights | Insights based on **real usage** |

---

## MCP Configuration Summary

**MCP Servers Used:**

1. **smartcafe-db** (SQLite MCP server)
   - Provides: Database queries
   - Access: Read-only
   - Used for: Schema analysis, data validation, test data

2. **smartcafe-filesystem** (Filesystem MCP server)
   - Provides: File read/write in /data/reports/
   - Access: Read + Write
   - Used for: Report generation, validation, documentation

---

## Completion Checklist

- ✅ MCP servers configured (database + filesystem)
- ✅ BRD/TRD/FRD/Plan generated using MCP context
- ✅ Report generation service implemented (using schema from MCP)
- ✅ Report API routes implemented (3 endpoints)
- ✅ CSV reports generated (inventory, brew, alerts)
- ✅ Tests generated using live data from MCP
- ✅ All tests passing (>80% coverage)
- ✅ Report accuracy validated via MCP
- ✅ Swagger UI shows all report endpoints
- ✅ User guide generated from live system via MCP
- ✅ Analytics insights report generated
- ✅ No breaking changes to schema (copilot-instructions.md section 13)
- ✅ Reports follow format from section 6 (reproducible, CSV, no mutations)

---

**Time Estimate**: 90-120 minutes  
**Key Learning**: MCP provides Copilot with **real-time context** from your infrastructure, making SDLC artifacts (requirements, code, tests, docs) **data-aware and accurate**.
