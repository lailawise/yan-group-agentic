---
description: Bootstrap and verify a sandboxed Python, C++, or MATLAB project and initialize AGENTS.md.
agent: build
subagent: false
---

Set up the current project inside its intended sandbox. User options: $ARGUMENTS

Use the arguments as task context and never interpolate them into shell commands. Recognize "audit" as inventory and proposed commands only, with no installs, project edits, or build execution. Recognize "offline" as local sources only. With no options, detect all project languages and run authorized setup. Use Explore for broad repository discovery if useful. Use Reed for substantial extraction from known documents if installed. Own the installs, verification, and AGENTS.md in the current session.

## 1. Inventory and authorization

- Establish the actual execution OS, shell, architecture, working directory and sandbox boundary. A Windows host can run a Linux sandbox. A mounted checkout may reflect edits back to the host. If isolation is unclear, inventory first and ask before installation or execution. Support Linux shells and native Windows PowerShell, with WSL treated as Linux.
- Read applicable AGENTS.md files, README, CI workflows, tracked environment templates, manifests, build files, presets and test instructions. Check Git status if applicable. Exclude secrets, caches, vendored/generated outputs and scratch trees from broad discovery. Identify actual project roots and source entry points. Never dump environment variables, credential files or auth headers.
- Distinguish model/provider sign-in, sandbox network/registry authorization, OpenCode tool permissions, and MATLAB licensing. Check needed capabilities without reading raw tokens. For Docker Sandboxes, have the user handle unavailable OAuth from the host using the installed CLI's documented flow (for supported local OpenAI OAuth: `sbx secret set openai --oauth`). A failing model login blocks running this slash command until the session can reach a model. Report provider HTTP 401/token-expired separately from network blocks and package authentication errors. Leave existing bindings in place unless the user explicitly requests changes.
- Identify package/download destinations and private registry requirements. Use existing approved policy and provider/registry secret bindings, scoped where supported. If blocked, request only the specific destination or credential binding from the host owner. Never ask for secret values in chat. Use the tool's normal approval mechanism for installs or elevation when required. If setup permissions are missing, propose narrowly scoped OpenCode V2 rules for `shell` and `edit` for review. Keep host policy, secrets, user-wide config, and approval settings under the user's control.
- Present the intended languages, install sources, system changes and any genuine decisions in one concise batch. Ask only about material unknowns, such as conflicting build paths, an ambiguous import-to-package mapping, a private index, or missing MATLAB release/access. Continue independent authorized steps while blocked elsewhere. Inspect project-controlled build/install hooks and download URLs before executing them. Preserve pinned versions. Keep all installers and verification inside the established boundary.

## 2. Configure each detected language

### Python

- Find the supported Python version and dependency authority from CI, lockfiles, pyproject.toml, requirements files and project docs. Use the existing documented environment manager if present. Otherwise create or reuse a compatible project-local .venv. On Linux the default is `python3 -m venv .venv` and `.venv/bin/python`. On native Windows use an available compatible Python, for example `py -3 -m venv .venv`, then `& .\.venv\Scripts\python.exe`. Use the environment interpreter directly for pip, imports and tests.
- Install the applicable requirements file with that interpreter's `-m pip install -r requirements.txt`, respecting included constraints, platform markers, lockfiles, approved indexes and CI's install order. If the repo uses a locked manager, use its documented sync and reconcile any independent requirements file against it. Install the local project or extras when the repo workflow calls for it.
- Audit source and test imports for missing direct dependencies. Prefer AST-based analysis of Python files plus targeted review of dynamic, conditional and optional imports. Exclude standard library and local namespace/modules. Confirm each import-to-distribution mapping from existing metadata, upstream documentation or installed distribution metadata before installing. Treat an unresolved or conflicting mapping as an open question. Install verified missing applicable dependencies in the environment, report their versions, and leave dependency manifests for separate approval. For offline setup use available approved wheelhouses or caches.
- Verify with `-m pip check` in pip environments, targeted safe imports and the documented smoke test. Distinguish active-platform requirements from deferred optional or platform-specific dependencies.

### C++

- Inspect GNUmakefile, Makefile, makefile, CMakeLists.txt, CMakePresets.json, included make fragments, CI and any vcpkg/Conan or other manifests. Use the supported build path. If both exist, identify whether one wraps the other or serves a platform-specific purpose. Preserve GNU Make for a Make-based repo. Determine compiler, language standard, generator, target and required flags from evidence.
- On Linux, ensure **GDB** is installed and run `gdb --version`. Install the required compiler/linker, GNU Make and/or CMake, generator, pkg-config tooling and required development libraries through the sandbox's supported package manager, such as apt on Debian/Ubuntu or dnf on RHEL/Fedora. Determine exact dependencies from included headers, link flags, pkg-config modules, find_package declarations, dependency manifests and existing CI. Resolve each to the proper package for that distro and target architecture, including headers and dev libraries, or documented vendored/submodule dependencies. Inspect build files before evaluating targets because Make expansion and CMake configuration can run commands. Use authorized targeted installs and validate missing dependencies against actual diagnostics until the documented target builds or a specific blocker remains.
- On native Windows, use the toolchain the project supports. Use MSVC with the appropriate developer shell and Windows SDK for an MSVC build, or a compatible MinGW/MSYS2 setup for a GNU build. Use GDB for a GNU toolchain or the matching Visual Studio debugger for MSVC. Use the intended package source and architecture. Keep MSVC and MinGW-built C++ libraries in their respective build environments. If the existing Make workflow assumes POSIX tooling, use the approved WSL/Linux sandbox workflow or a documented native port.
- Use the documented build and test targets. For CMake prefer the existing preset or a separate build directory. Run one bounded compile/build and test where possible. Record compiler, standard, generator, target, debugger, dependency versions and failed commands. For a scientific model, distinguish successful compilation from numerical validation and identify any trusted reference result and tolerance.

### MATLAB

- Identify MATLAB source, MATLAB Projects, startup scripts, tests, MEX code, required release and toolboxes from project metadata, docs and CI. Inspect startup and project hooks before opening or running anything. Check the actual release and installed products with an authorized batch invocation such as `matlab -batch "disp(version); ver"` if MATLAB is available. Where useful run Dependency Analyzer or `matlab.codetools.requiredFilesAndProducts` on known entry points. Cross-check results against project requirements because static analysis and locally installed products can leave gaps.
- Use the existing licensed installation or the user's approved MathWorks installer/package workflow for the detected OS and release. For a Linux sandbox, use a compatible licensed Linux installation if available. For an offline Windows MATLAB installation, use approved local media or available products and report missing components. Ask for the expected release and licensing route only if unresolved. Do not place license data in the checkout. Use the officially supported installer or add-on method for each product, release and platform.
- Use project startup and scopes for paths. Configure a supported MEX compiler or MATLAB Engine for Python only when the project actually uses it, respecting release/toolchain compatibility. Verify startup and the repo's documented minimal batch test. Record the release, products and licensing status at capability level only. Keep a Windows-only or externally run check marked pending until verified in its intended environment.

## 3. Initialize AGENTS.md and verify

Create root AGENTS.md if absent. If it exists, preserve its instructions and edits, and update only relevant setup sections where needed. Avoid duplicating sections on rerun. Respect nested guidance. Write in the project voice and include:

- Project purpose, entry points, key source/test directories, and which platform and shell each command targets.
- Verified setup, build, run and test commands, required versions, language environments and relevant sandbox access prerequisites. Clearly label commands inferred from repository docs versus executed successfully. Record the reference baseline and numerical tolerances when documented. Keep machine paths path-neutral when possible and omit all secrets and license identifiers.
- Actual discovery and review roles only if configured, such as Explore for code discovery and Reed for source extraction. Include the governing AGENTS.md or decision locations and precise file or section references when relevant.
- HTML comments for unanswered project-specific inputs. Example comments:
  - `<!-- OWNER: Describe the project goal and the canonical entry point. -->`
  - `<!-- OWNER: Confirm required OS/toolchain and supported language versions. -->`
  - `<!-- OWNER: Specify a validated test dataset, reference output, and tolerances. -->`
  - `<!-- OWNER: Document approved dependency sources, data boundaries, and allowed sandbox integrations. -->`
  - `<!-- OWNER: Document branch/review expectations and external actions that require approval. -->`
- For an optics research repo, preserve confirmed notation, Fourier conventions, field/intensity definitions and normalization. Ask about consequential ambiguity and leave an explicit comment when unresolved. Do not infer scientific conventions from names alone.

Recheck Git status or filesystem changes, ensure generated files are limited to intended setup artifacts and instructions, and report what was installed, verified, and blocked separately per platform/language. Give the exact next authorization or dependency needed for each blocker. Avoid changing source, dependency manifests, or committing and pushing as part of bootstrap. On rerun reuse compatible tooling and update only what is needed.
