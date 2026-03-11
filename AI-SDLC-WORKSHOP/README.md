# E2E AI-Assisted SDLC with GitHub Copilot — Workshop

> **Audience**: Developers, Tech Leads, Architects  
> **Total Duration**: ~55 min mandatory + ~20 min optional  
> **Pre-requisites**: See [Prerequisites](#prerequisites) section below

---

## What You Will Build

**SmartCafé BrewMaster** — a greenfield REST API application for café operations management.

You start from a single requirement document and use GitHub Copilot at every SDLC phase to produce professional documentation, working code, tests, and a security review — all within 75 minutes.

| Feature | Description |
|---------|-------------|
| Inventory Management | Add, view, update, and delete coffee bean stock |
| Brew Scheduling | Schedule, start, complete, and cancel brew batches |

> The requirement is already in [`requirement.md`](./requirement.md). You do not write the application yourself — Copilot does the heavy lifting. Your job is to learn how to **direct Copilot effectively** through each SDLC phase.

---

## Prerequisites

Set up the following **before** the workshop starts:

- [ ] [VS Code](https://code.visualstudio.com/download) installed
- [ ] **GitHub Copilot** extension installed and signed in (`ms-vscode.copilot`)
- [ ] **GitHub Copilot Chat** extension installed (`ms-vscode.copilot-chat`)
- [ ] [Git CLI](https://git-scm.com/downloads) installed
- [ ] A GitHub account with a repository (for Exercise 07 — optional)
- [ ] [GitHub MCP Server](https://github.com/github/github-mcp-server) configured (for Exercise 07 — optional)
- [ ] [Mermaid Preview](https://marketplace.visualstudio.com/items?itemName=MermaidChart.vscode-mermaid-chart) VS Code extension (recommended)

> **Tested models**: `Claude Sonnet 4.6`. Results may vary with other models.

---

## Workshop Map

### 🔵 Mandatory Track (~55 minutes)

Complete these exercises **in order**. Each artifact feeds the next.

| # | Exercise | Copilot Feature | Time |
|---|----------|----------------|------|
| 01 | [Setup Custom Agents](./exercise-01-setup-agents.md) | Custom Agents (`.agent.md`) | 6 min |
| 02 | [Generate BRD](./exercise-02-generate-brd.md) | BRD Custom Agent | 4 min |
| 03 | [Generate TSD](./exercise-03-generate-tsd.md) | TSD Custom Agent | 4 min |
| 04 | [Generate FRD](./exercise-04-generate-frd.md) | FRD Custom Agent | 4 min |
| 05 | [Custom Instructions](./exercise-05-custom-instructions.md) | `.github/copilot-instructions.md` | 3 min |
| 06 | [Plan Mode — Implementation Plan](./exercise-06-plan-mode.md) | Plan Mode | 5 min |
| 08 | [Implement Inventory API](./exercise-08-implement-inventory.md) | Local Agent | 8 min |
| 10 | [Testing Skill & Prompt File](./exercise-10-testing-skill.md) | Skills (`.skill.md`) + Prompt Files | 5 min |
| 11 | [Unit & Functional Tests](./exercise-11-unit-functional-tests.md) | Local Agent + Prompt File | 6 min |
| 12 | [Security Review](./exercise-12-security-review.md) | Security Prompt File | 5 min |
| 13 | [Build & Debug](./exercise-13-build-debug.md) | Local Agent + Terminal | 5 min |

> These 11 exercises cover every key Copilot feature: **Custom Agents → Prompt Files → Plan Mode → Local Agent → Skills → Testing → Security** — mirroring a real SDLC from requirements to a running, tested application.

---

### 🟡 Optional Track (~20 minutes — pick any, in any order)

Self-contained exercises. No mandatory exercise depends on them.

| # | Exercise | Copilot Feature | Time | Prerequisite |
|---|----------|----------------|------|-------------|
| 07 | [Create GitHub Issues via MCP](./exercise-07-github-issues.md) | GitHub MCP | 5 min | Ex 06 + GitHub repo |
| 09 | [Database & SQL](./exercise-09-database.md) | Local Agent + Instructions | 5 min | Ex 08 |
| 14 | [CI/CD Pipeline](./exercise-14-cicd.md) | Custom Agent + Prompt File | 10 min | Ex 13 |

> **Note on Ex 07**: Requires a GitHub repository and a Personal Access Token with `repo` and `issues` scopes. Skip if GitHub MCP is not pre-configured.  
> **Note on Ex 09**: Adds database migration scripts to the existing implementation.  
> **Note on Ex 14**: Generates a complete GitHub Actions CI/CD pipeline.

---

## Workspace Structure After Workshop

```
AI-SDLC-WORKSHOP/
├── requirement.md                      ← Starting requirement (provided)
├── doc/
│   ├── brd.md                          ← Generated in Exercise 02
│   ├── tsd.md                          ← Generated in Exercise 03
│   └── frd.md                          ← Generated in Exercise 04
├── .github/
│   ├── copilot-instructions.md         ← Created in Exercise 05
│   ├── agents/
│   │   ├── brd.agent.md                ← Created in Exercise 01
│   │   ├── tsd.agent.md                ← Created in Exercise 01
│   │   ├── frd.agent.md                ← Created in Exercise 01
│   │   └── devops.agent.md             ← Created in Exercise 14 
│   ├── prompts/
│   │   ├── implementation-plan.prompt.md  ← Created in Exercise 06
│   │   ├── github-issues.prompt.md        ← Created in Exercise 07
│   │   ├── test-inventory-api.prompt.md   ← Created in Exercise 10
│   │   └── security-review.prompt.md      ← Created in Exercise 12
│   └── skills/
│       └── test-runner.skill.md           ← Created in Exercise 10
├── src/
│   └── smartcafe/                      ← API code created in Exercise 08+
├── tests/                              ← Tests created in Exercise 11
├── db/                                 ← SQL scripts created in Exercise 09 (optional)
└── .github/workflows/                  ← CI/CD created in Exercise 14 (optional)
```

---

## Key GitHub Copilot Features Covered

| Feature | Description |
|---------|-------------|
| Custom Agents | Scoped AI personas with domain instructions and tool access |
| Plan Mode | Pre-execution planning before Copilot takes action |
| Local Agent | Default interactive coding agent in VS Code |
| Prompt Files | Reusable, parameterized prompt templates (`.prompt.md`) |
| Instructions | Always-on context injected into every Copilot conversation |
| Skills | On-demand workflow bundles loaded from `.skill.md` |
| GitHub MCP | Model Context Protocol server for GitHub integration |

---

## Getting Started

1. Clone or open this workspace in VS Code
2. Open [`requirement.md`](./requirement.md) — read it in its entirety (2 minutes)
3. Open Copilot Chat (`Ctrl+Alt+I`)
4. Start with **[Exercise 01 →](./exercise-01-setup-agents.md)**

---

> **Instructor Note**: Each exercise has a `> Instructor Guide` section visible only in the markdown source. Attendees copy prompts and let Copilot generate output — no manual code writing required.
