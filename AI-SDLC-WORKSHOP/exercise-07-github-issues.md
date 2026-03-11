# Exercise 07 — Create GitHub Issues via MCP _(Optional)_

**Duration**: 5 minutes  
**Copilot Feature**: GitHub MCP (Model Context Protocol)  
**Goal**: Use Copilot with the GitHub MCP server to automatically create GitHub Issues from the implementation plan.

---

## Background

**GitHub MCP** is a Model Context Protocol server that gives Copilot direct access to your GitHub repository — it can read, create, and manage GitHub Issues, PRs, and more without you leaving VS Code.

Instead of manually copying tasks from your implementation plan into GitHub Issues, Copilot creates them all at once.

---

## Prerequisites

- [ ] Exercise 06 completed — `doc/implementation-plan.md` exists
- [ ] A GitHub repository created for this workshop project
- [ ] GitHub MCP server configured in VS Code
- [ ] Personal Access Token with `repo` and `issues` scopes set as `GITHUB_TOKEN` environment variable

> **Skip this exercise** if GitHub MCP is not configured. The implementation exercises do not depend on it.

---

## Step 1 — Verify GitHub MCP is Active

1. Open Copilot Chat (`Ctrl+Alt+I`)
2. In Agent Mode, look for GitHub tools in the available tools list
3. If not available, follow the [GitHub MCP Setup Guide](https://github.com/github/github-mcp-server)

---

## Step 2 — Create the GitHub Issues Prompt File

Create `.github/prompts/github-issues.prompt.md`:

```markdown
---
mode: agent
tools: [github, vscode, read]
description: Create GitHub Issues from the SmartCafé BrewMaster implementation plan.
---

Read doc/implementation-plan.md.

Create GitHub Issues in the current repository for all implementation tasks.

For each task:
- **Title**: Task ID and description (e.g., "T-001: Setup Python project structure")
- **Body**: Include the task description, acceptance criteria, and phase it belongs to
- **Labels**: Create and apply labels: `backend`, `phase-1`, `phase-2`, etc. (matching the phase)
- **Milestone**: Create a milestone called "SmartCafé BrewMaster MVP"

Group the issues by phase:
- Phase 1 tasks get label `setup`
- Phase 2 tasks get label `domain`
- Phase 3 tasks get label `database`
- Phase 4 tasks get label `api`
- Phase 5 tasks get label `testing`
- Phase 6 tasks get label `docs-security`

After creating all issues, provide a summary table of issue numbers and titles.
```

---

## Step 3 — Run the Prompt

1. Open Copilot Chat in Agent Mode
2. Type:

```text
#github-issues.prompt.md

Create all GitHub Issues for the SmartCafé BrewMaster implementation plan in this repository.
Repository: [your-org/your-repo-name]
```

3. Review what Copilot plans to create
4. Confirm to proceed

---

## Step 4 — Verify in GitHub

1. Open your GitHub repository in a browser
2. Go to the **Issues** tab
3. Verify issues are created with correct labels and milestone
4. Optionally assign issues to team members

---

## Key Takeaway

> GitHub MCP eliminates the "copy-paste to GitHub" step that wastes 15-20 minutes in every planning session. With one prompt, your implementation plan becomes a full issue backlog — traceable from requirement → plan → issue → code.

---

**Next**: [Exercise 08 — Implement Inventory API →](./exercise-08-implement-inventory.md)
