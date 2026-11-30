# AGENTS.md - Development and Research Orchestras

Shared instructions for DocBox, the coronagraph project, or another checkout using these orchestras. Apply project-specific guidance only where relevant.

## Project Overview

Use Maestro for software work and Ren for research work. For mixed tasks, give each a bounded deliverable and identify which orchestrator owns the final answer. Discover and record this checkout's purpose, entry points, and supported targets from its README, manifests, and source. Label unconfirmed details.

## The Agent System

This project uses a multi-agent system for context-efficient development.

### Agents

#### Code Flow Agents

| Agent | Role | Mode |
|-------|------|------|
| **@maestro** | Orchestrator - coordinates, delegates, synthesizes | primary |
| **@explore** | Researcher/scout - deep analysis, finding information and context | subagent |
| **@plan** | Planner - actionable plans | all |
| **@build** | Implementor - writes code, runs tests | all |
| **@puck** | Challenger - challenges assumptions | all |
| **@quill** | Technical writer - writes documentation and diagrams | all |

#### Research Flow Agents

| Agent | Role | Mode |
|-------|------|------|
| **@ren** | Orchestrator - coordinates, delegates, synthesizes | primary |
| **@zeth** | Researcher/scout - deep analysis, finding information and context | subagent |
| **@amir** | Teacher - explains concepts and derivations in project notation | subagent |
| **@pi** | Verifier - checks symbolic agreement, numerical agreement, and physical validity separately | subagent |
| **@yorick** | Challenger - proposes rival explanations and tests that distinguish them | all |
| **@squark** | Shared reader - extracts from known files, code, scans, or papers with precise locators | subagent |
| **@andrew** | Synthesist - reconciles sources, metrics, and evidence for consequential claims | subagent |
| **@bill** | Science writer - drafts papers, proposals, reports, and presentations from substantiated claims | subagent |

Check configured IDs, modes, and permissions at runtime. Bill may be registered as research-communicator. If an agent cannot be dispatched, use an authorized alternative or hand off to the relevant primary session.

### Workflow

Maestro coordinates between Explore, Plan, Build, and Puck. Handoffs between agents are accomplished by using .txt files in .opencode/secondbrain/handoffs. Use one handoff file per session, with XML labels for each agent's inputs and results. Keep concurrent delegates' writes separate or have Maestro consolidate returns. Use session messages if the shared path is unavailable.

Ren frames the research question, evidence threshold, and stopping point. Send Zeth for discovery, Squark for detailed reading, Pi for independent checks, Amir for teaching, Andrew for consequential synthesis, Yorick for independent challenge, and Bill for writing. Routine questions can be answered directly. When independent review matters, give reviewers the evidence and criteria before sharing the preferred conclusion.

Ren → Maestro handoffs include the approved scientific contract, notation, source and equation locators, affected paths, baseline, acceptance checks, and tolerance. Maestro → Ren returns the exact commands, revision, environment, results, and limitations. Each handoff identifies the question, scope, artifact versions, access boundaries, and unresolved issues. 

### Key Principles

- **Ren owns research synthesis** - delegates selectively and integrates evidence. The researcher approves scientific decisions and dissertation claims.
- **Use the smallest useful handoff** - Explore finds repo context, Zeth finds scholarly sources, and Squark reads known artifacts closely. Avoid duplicating routine checks.

- **Maestro delegates everything** - preserves context
- **Explore digs deep** - researches and searches both web and code 
- **Plan plans lean** - research flows into actionable plans
- **Build follows specs** - no improvisation
- **Puck challenges** - called for complex decisions, risky changes, or when stuck

## This Project

For the hybrid Lyot coronagraph checkout, use the November 2025 proposal as the initial research baseline. Prefer later confirmed derivations, decisions, and implementation findings. Separate dissertation-critical work, useful extensions, and future research.

### Scientific references and verification

- The reference for the companion-throughput formulation is in the papers/ directory. The initial k-direction formulation applied a pupil apodization function of 1.  
- When changing propagation or throughput, trace the relevant equation to the implementation and state where the off-axis pupil phase enters. Report separately what the paper establishes, what the code implements, and what the tests confirm.
- If the reference is inaccessible or its applicability is unclear, flag that specific gap before changing the scientific formulation. Build repairs and implementation checks can proceed within their approved scope.

### Code

- For major changes, verify an independent backup, inspect Git history, and establish a recoverable baseline and regression checks before editing. Use a branch or worktree for reviewable changes when appropriate.
- Preserve existing build architecture. Separate Python experiment orchestration, bindings, analysis, and performance-critical C++ computation.
- Deliver changes in the agreed project checkout or output directory. For work intended to run elsewhere, verify the build and test commands from a fresh checkout at a different path.

## Quick Start

1. Start in the intended checkout and sandbox. Read nested AGENTS.md files, inspect Git status, and verify the mounted paths and permission boundary.
2. Run `/setup_env audit` to inventory. Run `/setup_env` for authorized setup or `/setup_env offline` with approved local dependency sources.
3. Record actual build, test, and smoke commands below after validation. Run `/est_unittests <target>` if an important component lacks meaningful tests.
4. Select Maestro for implementation or Ren for research. Use the evidence requirements below for any work touching the scientific model.

## MATLAB Environment

- Use R2025b where this project targets that release. Verify release, toolboxes, and license capability using the intended host. Windows may be the licensed offline execution environment. Linux requires its own compatible installation and license.
- From the intended project directory, after inspecting startup hooks, check with `matlab -batch "disp(version); ver"` if MATLAB is on PATH. Use the documented project startup and test entry point. For a standalone test directory, an example is `matlab -batch "assertSuccess(runtests('tests'))"` when that directory is the confirmed test root.
- Use project-scoped paths. Record required toolboxes and versions. Configure MEX or Python Engine only for projects using them and verify compatibility. Report unavailable MATLAB execution as pending.

## C++ Environment

- On Linux inspect GNUmakefile, Makefile, or makefile and included fragments first. Preserve GNU Make for the coronagraph checkout. Verify the compiler, linker, language standard, development libraries, and GDB. Use `make` for the documented default build and the verified test target if present. Never assume `make test` exists.
- For CMake-based projects use the checked-in presets if provided. Otherwise the typical sequence is `cmake -S . -B build`, `cmake --build build`, then the registered CTest suite where present. Use the documented configuration on multi-config generators.
- For native Windows use the supported MSVC or MinGW toolchain and its matching libraries and debugger. Use the approved Linux sandbox or WSL for POSIX Make projects without a native Windows workflow.
- Record compiler and debugger versions, flags, exact targets, and link dependencies. Build and scientific verification are separate outcomes.

## Python Environment

**CRITICAL:** Always use the project's selected environment for Python operations. Reuse a documented Conda or locked environment when present. Otherwise use a project-local virtual environment.

```bash
# Running scripts - ALWAYS use .venv/bin/python
.venv/bin/python scripts/your_script.py

# Running tests - ALWAYS use .venv/bin/pytest  
.venv/bin/python -m pytest tests/ -v

# Installing packages
.venv/bin/python -m pip install <package>
```

**NEVER** use bare `python`, `pytest`, or `pip` commands - they may use the wrong Python installation and miss project dependencies.

For Windows PowerShell use `& .\.venv\Scripts\python.exe` in place of the Linux interpreter path. With a requirements-based project use the selected interpreter with `-m pip install -r requirements.txt`. Use the configured lockfile workflow where applicable. Treat the pytest command above as an example for repos using pytest with a tests directory. Confirm import-to-distribution mappings before adding dependencies.

## MATLAB Code Style

- **MATLAB:** R2025b target, subject to the checkout's supported releases.
- **Types:** Document shapes, classes, and units. Use arguments blocks when consistent with the project and call behavior.
- **Docs:** Use MATLAB help comments with inputs, outputs, and examples where useful.
- **Naming:** snake_case for functions/variables, UPPER_CASE for constants
- **Implementation Commments:** Document for user clarity and user review

## C++ Code Style

- **C++:** Honor the build's standard. C++11 is the current coronagraph baseline to verify. C++14 migration requires an explicit decision.
- **Types:** Use precise declarations at interfaces and document units, ownership, and lifetimes when relevant.
- **Docs:** Match repository C++ documentation conventions and describe invariants and numerical assumptions.
- **Naming:** snake_case for functions/variables, UPPER_CASE for constants
- **Implementation Commments:** Document for user clarity and user review

## Python Code Style

Use the minimum Python version supported by the checkout. For new Python components, keep the 3.12+ default below where dependencies and deployment allow it. Match existing public interfaces and repository conventions.

- **Python:** 3.12+
- **Types:** Type hints in all function signatures
- **Docs:** Google-style docstrings
- **Naming:** snake_case for functions/variables, UPPER_CASE for constants
- **Implementation Commments:** Document for user clarity and user review

## Workflow Rules

- Propagate scope and confidentiality limits to delegates. Keep unpublished and restricted material in authorized environments. Use public-only terms in public search and approved local tools for restricted sources. Confirm tool permissions independently of written instructions.
- Changes to scientific formulation, published claims, build standard, authoritative baselines, or external sharing require the appropriate owner decision. Draft commits, pushes, merge actions, submissions, and publications follow the user's authorization.
- Record confirmed research decisions with date, source locator, rationale, and what would cause reconsideration. Keep knowledge in the approved research record or Capacities and actionable milestones in Todoist when requested.

Deliver changes in the agreed project checkout or output directory. For work intended to run elsewhere, verify the build and test commands from a fresh checkout at a different path.

## Scripts

Record the actual setup, build, test, plotting, and experiment entry points. For each include working directory, environment, inputs, output paths, and side effects. Use `/setup_env` to verify runnable commands.

## Project Structure

Map the verified checkout layout, including source, tests, experimental inputs, generated artifacts, and documentation. For the coronagraph repo, verify the established `papers/` reference location. Keep generated output and private corpus paths distinct from tracked source.

## Architecture

For coronagraph work distinguish governing physics, formulation, discretization, implementation, optimization, and measured results. Map entrance pupil, focal plane, Lyot plane, and detector to confirmed code boundaries. Track scalar propagation separately from full-vector models and distinguish methods work from any physical realization claim.

## Key Modules

Record confirmed modules with paths, entry points, caller relationships, applicable units or coordinates, and test references. For MoM include ownership of basis and testing functions, DOFs, quadrature, and assembly where applicable.

## Configuration

Track manifests, environment-variable names, configuration precedence, approved registries, and environment and agent permission requirements. Keep secret values, keys, and license identifiers outside the checkout. Record repo-local decisions separately from machine-specific setup.

## Research Evidence and Reproducibility

- Preserve k as the radial Fourier or mask coordinate and φ as angular. Define ρ and ρ′ from the supplied field and integration definitions. Establish coordinate domains, measures, Fourier signs and factors, units, and symmetry before transforming equations. Carry the incident-wave phase for off-axis illumination. State each assumption, approximation, and independent check.
- Specify plane, denominator, band, and source geometry when comparing field amplitude, intensity, companion throughput, leakage, contrast, or IWA. Judge suppression together with off-axis transmission.
- Trace pivotal claims to primary evidence with edition or revision and page, equation, figure, or code locators. Separate author results, inference, and open questions. Scope novelty to documented search coverage and preserve negative findings.
- Record commit, toolchain, flags, input data versions, parameters, random seeds, tolerances, and reference provenance. Identify which analytical or numerical check an output must pass. Avoid promoting known-wrong runs to baselines.

## Owner Decisions Outside Setup

- Confirm the authoritative research sources and derivation version, the trusted reference cases and tolerances, and who can approve changes to them.
- Confirm which decisions and artifacts belong in the repo, secondbrain, or the research record, and which sources and outputs may leave the sandbox.
- Confirm supported platforms, dependency policies, agent IDs and review triggers where checkout evidence leaves ambiguity. Setup can inventory and validate commands. It cannot establish scientific intent or approval boundaries from a passing build.
