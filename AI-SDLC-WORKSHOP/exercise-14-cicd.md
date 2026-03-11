# Exercise 14 — CI/CD Pipeline _(Optional)_

**Duration**: 10 minutes  
**Copilot Feature**: Custom Agent (DevOps) + Prompt File  
**Goal**: Use a DevOps agent to generate a complete GitHub Actions CI/CD pipeline that automatically tests, builds, and deploys the SmartCafé BrewMaster API.

---

## Background

A CI/CD pipeline automates the quality gates you ran manually in Exercises 11-13: run tests, check coverage, scan for security issues, build the application, and deploy it. With a DevOps agent, Copilot generates a complete, working pipeline in minutes.

---

## Prerequisites

- [ ] Exercise 13 completed — app builds and all tests pass
- [ ] A GitHub repository with the project code pushed
- [ ] Basic familiarity with GitHub Actions

---

## Step 1 — Create the DevOps Agent

Create `.github/agents/devops.agent.md`:

```markdown
---
name: DevOps Agent
description: "Use when you need to create CI/CD pipelines, Docker configurations, or deployment scripts. Triggered by: create CI/CD, generate GitHub Actions workflow, create Dockerfile, deployment pipeline."
tools: [vscode, read, edit, search, execute]
---

You are a **Senior DevOps Engineer** specializing in GitHub Actions, Docker, and Python application deployment.

## Your Role
Create production-ready CI/CD pipelines and infrastructure configurations based on the project's TSD and application code.

## Context to Read First
1. Read `doc/tsd.md` for technical architecture and non-functional requirements
2. Read `src/requirements.txt` for dependencies
3. Read `tests/` directory to understand the test structure

## What to Create

### CI Pipeline (`.github/workflows/ci.yml`)
Triggered on: every push and pull request to `main`

Jobs:
1. **lint** — Run flake8 and black --check
2. **test** — Run pytest with coverage; fail if coverage < 60%
3. **security-scan** — Run bandit (Python security linter) and safety (dependency vulnerabilities)

### CD Pipeline (`.github/workflows/cd.yml`)
Triggered on: push to `main` after CI passes

Jobs:
1. **build** — Build Docker image, tag with git SHA
2. **deploy-staging** — Deploy to staging (use environment variables for target)

### Dockerfile
- Multi-stage build: builder stage + minimal production stage
- Run as non-root user
- Health check endpoint

## Constraints
- Never hardcode secrets; use GitHub Secrets references
- CI must fail fast: stop on first job failure
- Coverage gate is non-negotiable: pipeline fails if < 60%
- Include `GITHUB_TOKEN` for all GitHub API calls
```

---

## Step 2 — Create the CI/CD Prompt File

Create `.github/prompts/cicd-pipeline.prompt.md`:

```markdown
---
mode: agent
tools: [vscode, read, edit, search]
description: Generate GitHub Actions CI/CD pipeline for SmartCafé BrewMaster.
---

Read doc/tsd.md, src/requirements.txt, and the test structure in tests/.

Generate a complete CI/CD setup:

1. `.github/workflows/ci.yml` — Continuous Integration
   - Trigger: push and pull_request on main branch
   - Python version matrix: 3.10, 3.11
   - Steps: checkout → setup Python → install deps → lint (flake8) → test (pytest with coverage) → security scan (bandit)
   - Fail the build if pytest coverage < 60%
   - Upload coverage report as artifact

2. `.github/workflows/cd.yml` — Continuous Deployment
   - Trigger: workflow_run ci.yml on success for main branch
   - Build Docker image → push to GitHub Container Registry (ghcr.io)
   - Deploy step (use a placeholder deploy script)

3. `Dockerfile` — Production container
   - Base: python:3.11-slim
   - Multi-stage: builder (install deps) + runtime (copy only what's needed)
   - Non-root user: appuser
   - HEALTHCHECK: GET /health endpoint
   - Expose port 5000

4. `.dockerignore`
   - Exclude: .git, .env, *.pyc, __pycache__, .pytest_cache, coverage_report, tests/

5. `.github/workflows/README.md`
   - Explain each pipeline, required secrets, and how to trigger deployments

Required GitHub Secrets to document:
- GHCR_TOKEN (GitHub Container Registry PAT)
- DEPLOY_HOST (staging server hostname — for future use)
```

---

## Step 3 — Generate the Pipeline

1. Open Copilot Chat in Agent Mode
2. Select the **DevOps Agent** from the agent selector
3. Send:

```text
#cicd-pipeline.prompt.md

Generate the complete CI/CD setup. 
After generating, validate that the YAML syntax in both workflow files is correct by listing all jobs and steps.
```

---

## Step 4 — Validate the Workflow Files

After generation, ask Copilot to validate:

```text
Review .github/workflows/ci.yml and .github/workflows/cd.yml.
Check:
1. All YAML indentation is correct
2. All referenced actions (actions/checkout, etc.) use pinned versions (not @main)
3. The coverage gate (fail if < 60%) is correctly implemented
4. No secrets are hardcoded
List any issues found and fix them.
```

---

## Step 5 — Commit and Push to Trigger CI

```bash
git add .github/workflows/ Dockerfile .dockerignore
git commit -m "feat: add CI/CD pipeline and Docker configuration"
git push origin main
```

Go to your GitHub repository → **Actions** tab → watch the CI pipeline run.

Expected: All jobs pass ✅

---

## Key Takeaway

> A CI/CD pipeline is the final guardian of code quality. With Copilot generating it from your TSD and test structure, it's configured correctly for your specific project — not from a generic template. Every future code change is automatically validated against your quality gates.

---

> 🎉 **Workshop Complete!**
> 
> You have implemented:
> - 3 SDLC documents (BRD, TSD, FRD) generated by custom agents
> - Project conventions enforced via custom instructions
> - Implementation plan created with Plan Mode
> - Working REST API built by the local agent
> - Tests generated from FRD acceptance criteria
> - Security review performed and vulnerabilities fixed
> - CI/CD pipeline configured automatically
> 
> **Total Copilot features used**: Custom Agents, Plan Mode, Prompt Files, Skills, Instructions, Local Agent, GitHub MCP (optional)

---

[← Back to Workshop README](./README.md)
