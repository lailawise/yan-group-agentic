
# AGENTS.md - Multi-Agent Development for DocBox
<!--- Keep this under 200 lines --->

## Project Overview

<!-- TODO: Add project-specific content -->
<!-- Describe what your project does, its goals, and key features -->

## The Agent System

This project uses a multi-agent system for context-efficient development.

### Agents

#### Core Agents

| Agent | Role | Mode |
|-------|------|------|
| **@maestro** | Orchestrator - coordinates, delegates, synthesizes | primary |
| **@explore** | Researcher/scout - deep analysis, finding information and context | subagent |
| **@plan** | Planner - actionable plans | subagent |
| **@build** | Implementor - writes code, runs tests | subagent |
| **@puck** | Truth-Teller - challenges assumptions | all |

<!---
#### Jester Variants

| Agent | Model | Purpose |
|-------|-------|---------|
| **@jester** | Claude Opus | Default truth-teller |
| **@jester_opus** | Claude Opus | Explicit Opus variant |
| **@jester_qwen** | Qwen3 Coder | Code-focused analysis |
| **@jester_grok** | Grok | Alternative perspective |

--->

### Workflow

Maestro coordinates between Explore, Plan, Build, and Puck. This order is the default order, but does not have to be strictly followed depending on prompt. This applies especially to Puck who may be called at any step. 

### Key Principles

- **Maestro delegates everything** - preserves context
- **Explore digs deep** - researches and searches both web and code 
- **Plan plans lean** - research flows into actionable plans
- **Build follows specs** - no improvisation
- **Puck challenges** - called for complex decisions, risky changes, or when stuck

## Quick Start

<!-- TODO: Add project-specific content -->
<!-- Add setup instructions, common commands, and daily workflow -->

```bash
# Setup
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt

# Run tests
.venv/bin/pytest tests/ -v
```

## Python Environment

**CRITICAL:** Always use the project's virtual environment for ALL Python operations:

```bash
# Running scripts - ALWAYS use .venv/bin/python
.venv/bin/python scripts/your_script.py

# Running tests - ALWAYS use .venv/bin/pytest  
.venv/bin/pytest tests/ -v

# Installing packages
.venv/bin/pip install <package>
```

**NEVER** use bare `python`, `pytest`, or `pip` commands - they may use the wrong Python installation and miss project dependencies.

<!--
## Workflow Rules

<workflow>
### After Code Fixes
When `@ivan` completes a fix for a GitHub issue:
1. **Commit** with message format: `fix #<issue_number>: <short description>`
2. **Push** to remote immediately
3. **Close issue** with `gh issue close <number> --reason completed --comment "<summary of fix>"`
4. **Move to next** issue in priority order

### Commit Frequency
- **In branches:** Commit after EVERY meaningful change (don't batch)
- **Small, atomic commits** are preferred over large ones
- **Always push** after committing - don't let commits pile up locally

### Branch Workflow
When working in a feature branch:
1. Commit and push frequently (after each fix/change)
2. When all issues for the branch are complete:
   - Check if other branches exist: `git branch -a`
   - If **no other branches**: prepare PR and merge to main
   - If **other branches exist**: prepare PR but **do NOT merge** - ask user first
3. Always use `gh pr create` with clear summary

### Issue Management
- Close issues **immediately** after fix is verified (tests pass)
- Always include in close comment:
  - What was changed
  - Problems encountered during the work on this issue, and how you solved them
  - Which file(s) were modified
  - Commit hash if relevant
- Link related issues in comments when applicable

### Commit Message Format
```
<type> #<issue>: <description>

Types: fix, feat, refactor, docs, test, chore
```

Examples:
- `fix #42: handle null response from API`
- `feat #15: add user authentication`
- `refactor #30: extract validation logic`
</workflow>
-->
## Scripts

<!-- TODO: Add project-specific content -->
<!-- Document your project's scripts and their purposes -->

<!--
| Script | Purpose |
|--------|---------|
| `example.py` | Description of what it does |
-->

## Project Structure

<!-- TODO: Add project-specific content -->
<!-- Document your project's directory structure -->
<!--
```
your-project/
├── AGENTS.md                 # This file
├── requirements.txt          # Dependencies
├── src/                      # Source code
├── tests/                    # Unit tests
└── scripts/                  # Utility scripts
```
-->


## Architecture

<!-- TODO: Add project-specific content -->
<!-- Document key architectural patterns, abstractions, and design decisions -->

## Key Modules

<!-- TODO: Add project-specific content -->
<!-- Document the main modules and their responsibilities -->

<!--
| Module | Purpose |
|--------|---------|
| `module.py` | Description | 
-->

## Configuration

<!-- TODO: Add project-specific content -->
<!-- Document configuration files and environment variables -->

## Code Style

- **Python:** 3.12+
- **Types:** Type hints in all function signatures
- **Docs:** Google-style docstrings
- **Naming:** snake_case for functions/variables, UPPER_CASE for constants
- **Implementation Commments:** Document for user clarity and user review

<!-- TODO: Add project-specific code style rules if needed -->