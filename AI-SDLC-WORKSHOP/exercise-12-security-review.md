# Exercise 12 — Security Review

**Duration**: 5 minutes  
**Copilot Feature**: Security Prompt File  
**Goal**: Use a security review prompt file to perform an automated OWASP-aligned security analysis of the Inventory API and get actionable remediation steps.

---

## Background

Security review is often skipped under time pressure. With a prompt file, it becomes a 5-minute step that runs consistently for every feature. Copilot acts as a security reviewer — identifying issues across authentication, input validation, injection risks, and data exposure.

---

## Prerequisites

- [ ] Exercise 08 completed — Inventory API is implemented
- [ ] Exercise 05 completed — `.github/copilot-instructions.md` exists

---

## Step 1 — Create the Security Review Prompt File

Create `.github/prompts/security-review.prompt.md`:

```markdown
---
mode: agent
tools: [vscode, read, edit, search]
description: Perform a security review of the SmartCafé BrewMaster Inventory API against OWASP Top 10.
---

Read the following files:
- src/smartcafe/api/inventory.py
- src/smartcafe/adapters/db.py
- src/smartcafe/domain/logic.py
- src/smartcafe/app.py
- .github/copilot-instructions.md

Perform a security review against the OWASP Top 10 (2021). For each category below, check the code and report:
- ✅ Compliant (with evidence)
- ⚠️ Partial (what's missing)
- ❌ Vulnerable (with code location and fix)

## Categories to Review

### A01 — Broken Access Control
- Is X-API-Key validated on every protected endpoint?
- Are there routes that bypass authentication?
- Is there any user ID enumeration risk?

### A02 — Cryptographic Failures
- Is the API key hardcoded or loaded from environment variables?
- Are any secrets visible in code or logs?

### A03 — Injection
- Are all SQL queries parameterized (no raw string concatenation)?
- Are user inputs sanitized before passing to the database?

### A04 — Insecure Design
- Are there rate limiting controls?
- Is the input validation comprehensive (all fields, all endpoints)?

### A05 — Security Misconfiguration
- Are debug mode and stack traces disabled in production config?
- Are HTTP error responses sanitized (no internal details exposed)?

### A06 — Vulnerable Components
- Are all dependencies in requirements.txt pinned to specific versions?
- Are there any known-vulnerable packages?

### A07 — Authentication Failures
- What happens with an empty or malformed X-API-Key?
- Is there brute-force protection?

### A09 — Security Logging & Monitoring
- Are authentication failures logged?
- Are critical operations (add, delete, update) audit-logged?
- Are any sensitive values (API keys, personal data) ever logged?

## Output Format
For each finding, provide:
1. Category and severity (Critical / High / Medium / Low / Info)
2. File and line number of the issue
3. Description of the vulnerability
4. Recommended fix with code example

At the end, provide:
- Total findings by severity
- Top 3 highest-priority fixes to implement now
- The updated code for the top 3 fixes (apply them directly)
```

---

## Step 2 — Run the Security Review

Open Copilot Chat in Agent Mode:

```text
#security-review.prompt.md

Perform a full security review of the SmartCafé BrewMaster Inventory API.
Apply the top 3 highest-priority fixes directly to the source files.
```

---

## Step 3 — Review Findings

After Copilot completes, check the findings:

**Common findings to expect:**

| Issue | Likely Severity | Quick Fix |
|-------|----------------|-----------|
| API key hardcoded in config.py | High | Move to environment variable |
| Debug mode enabled in app.py | Medium | Add production config |
| Missing rate limiting | Medium | Add Flask-Limiter |
| No audit logging on writes | Low | Add logging statements |
| Stack traces in 500 errors | Medium | Add global error handler |

---

## Step 4 — Verify Fixes Applied

After Copilot applies fixes:

1. Re-run the tests to confirm nothing broke:
```bash
cd src && pytest ../tests/ -v
```

2. Check that API key is now loaded from `.env`:
```bash
grep -n "API_KEY" src/smartcafe/config.py
# Should show: os.environ.get("API_KEY") — not a hardcoded string
```

---

## Key Takeaway

> Security reviews done manually take hours and are inconsistently applied. A prompt file turns it into a repeatable 5-minute step that any developer can run. By applying fixes immediately, you close vulnerabilities before they reach production.

---

**Next**: [Exercise 13 — Build & Debug →](./exercise-13-build-debug.md)
