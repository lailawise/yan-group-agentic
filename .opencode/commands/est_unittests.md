---
description: Establish or extend unit tests for an under-tested Python, C++, or MATLAB project or target.
agent: build
subagent: false
---

Find consequential unit-test gaps, add focused tests, and run them. User scope and priorities: $ARGUMENTS

Treat arguments as task context, never as shell code. If a file, module, or behavior is given, scope changes to its tests and their wiring. With no argument, pick one high-risk, reasonably isolated component. With the standalone option `--audit`, inspect and report gaps without editing or executing builds or tests. Use the current sandbox and documented project environment.

## Baseline and scope

- Read applicable AGENTS.md, nearby tests, CI, manifests and test commands. Inspect the worktree and preserve existing edits. Follow applicable backup, history and recoverable-baseline requirements before major changes.
- Read contracts and relevant callers. Identify behaviors without meaningful assertions, particularly numerical logic, boundaries, specified error paths and known regressions. Use existing coverage reports to locate gaps when available. Prioritize consequence and confidence in expected behavior.
- Run the smallest relevant existing test target and record pre-existing failures. If there is no suite, record that. If the environment is missing, identify the blocker and use the documented environment or /setup_env instructions as appropriate. Continue independent work.

## Design and write

- Exercise observable behavior with deterministic, small cases and descriptive failures. Derive expected values from contracts, analytic cases, independently computed references or verified fixtures. For characterization tests, label the observed behavior and confirm that preserving it is appropriate. Ask a focused question when ambiguity could change an expectation and continue unambiguous cases.
- For scientific code, document the assumptions, units, applicable limits and justified absolute or relative tolerances. A unity mask or zero-tilt limit can help when the specific optical unit and conventions permit it. Track off-axis phase and normalization. Never adopt known-wrong or unexplained output as a trusted reference. Ask Pi for an independent numerical expectation if available and warranted.
- Match the existing framework, environment and build entry point. In Python, use the project interpreter and existing pytest or unittest setup. In C++, preserve GNU Make or established CMake and use the existing harness. In MATLAB, follow existing matlab.unittest conventions and documented batch invocation. With no harness, start with unittest in Python, a small test executable wired into the existing C++ build with checks active in release mode, or function-based MATLAB tests. Prefer existing dependencies and request authorization if a new one is needed.
- Edit tests and minimal test wiring. Keep production behavior intact. If a supported test exposes a real defect, report the failure and location instead of weakening the test. Use temporary fixtures and mock external boundaries where useful.
- Load verification-before-completion if installed. Use test-driven-development when the user explicitly requests a production bug fix or behavior change. Tests for already-correct behavior can pass on the first run. If an assertion's sensitivity is unclear, use a safe isolated negative control where practical.

## Verify and report

Run the added tests through the regular entry point and confirm they actually executed. Then run the nearest relevant suite where feasible. Review the diff. Report behaviors covered, file locations, exact commands and outcomes, and the highest-priority uncovered or blocked case. If the scoped behavior already has sufficient tests, report the evidence and skip redundant changes.
