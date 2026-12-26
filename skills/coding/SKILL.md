---
name: coding
description: >-
  Use this skill when writing, refactoring, or scaffolding application code.
  Enforces clean, modular, language-agnostic engineering standards (with
  Python-friendly defaults): small atomic CLs, SRP classes and focused methods,
  top-down story-like readability, strict types, minimal dependencies, and
  fail-fast error handling.
---

# Clean Coding

## Rules

- **Atomic CLs:** Slice work vertically into end-to-end CLs targeting **~50 prod lines max** (one small behavior + tests); never mix refactors with new features, and never pre-declare speculative configs, schemas, or unused dependencies before the vertical slice that uses them.
- **Skeleton first, then TODOs:** Wire the thin end-to-end pipeline skeleton with explicit `TODO`s first, then tackle one `TODO` per small CL instead of building isolated helpers or bundling multiple implementations up front.
- **SRP modules:** Give every class and module one clear responsibility; split only along genuine boundaries.
- **Separate contracts:** Keep interfaces and shared data types in their own contract file, separate from the implementations that use them.
- **No sibling coupling:** Place helpers shared across sibling modules in a neutral shared module rather than importing from another sibling.
- **Focused methods:** Keep functions short, single-purpose, and low in nesting; use early returns to flatten control flow, and avoid bundling validation with I/O (e.g., prefer separate `count_*` and `save_*` helpers over `save_*_if_valid`).
- **Story-like flow:** Organize code top-down (public API and high-level orchestration first, lower-level helpers below) with expressive names so it reads like a story.
- **Prefer composition:** Favor small pure functions and composition over deep inheritance hierarchies or hidden mutable state.
- **Explicit types:** Use strict type annotations and explicit interfaces/protocols (`Protocol`, dataclasses, typed schemas in Python) at every boundary.
- **Immutability default:** Prefer immutable data structures (`frozen=True` dataclasses, tuples) for domain models and DTOs to avoid accidental mutation.
- **Minimal dependencies:** Keep external dependencies lean and inject dependencies explicitly rather than hardcoding globals or singletons.
- **Named constants:** Replace non-obvious magic literals and thresholds with clearly named constants at module or config boundaries.
- **Separate static data:** Store static seed catalogs, fixtures, and lookup tables in data files (JSON/YAML/CSV) rather than hardcoding large literals in code.
- **Fail fast:** Validate inputs at boundaries and raise clear, contextual errors; never silently swallow exceptions or return ambiguous fallbacks.
- **Docstrings:** Always add concise docstrings on public classes, functions, and methods, and on non-trivial private methods/helpers explaining both **what** they do and **why** (skip only truly trivial one-liners).
- **Why-only comments:** Keep inline comments minimal — explain *why* a non-obvious constraint or trade-off exists, never narrate *what* the code does.
- **Respect tooling:** Follow the repository's configured formatter and linter (e.g., `ruff` for Python) instead of hand-formatting style.
- **No dead code:** Remove unused imports, variables, commented-out blocks, and speculative abstractions (YAGNI).

- **Review-fix loop:** Before presenting a code CL to the user, run an independent read-only review (via a fresh subagent using `code-review`, `coding`, and `testing` skills), fix all `[Blocker]` and `[Major]` findings, and re-review until no significant findings remain (up to 3 rounds).

## Workflow

1. **Scope the CL:** Define the single vertical slice (~50 prod lines max) and its exact public interface before writing code; use explicit `TODO`s in an end-to-end skeleton for follow-up slices.
2. **Design boundaries:** Identify types/protocols, injected dependencies, and failure modes so modules stay decoupled and testable.
3. **Implement top-down:** Write high-level orchestration first, then small focused helpers beneath it, plus behavior-matrix tests via the `testing` skill.
4. **Verify tooling:** Run tests (`pytest`) and linters/formatters (`ruff`) until green.
5. **Independent review loop:** Invoke a fresh read-only reviewer subagent (`code-review` + `coding` + `testing` skills); fix any `[Blocker]` / `[Major]` findings, re-run tests/lint, and repeat until zero significant comments remain (max 3 rounds).
6. **Handoff for commit:** Present the pre-reviewed CL and proposed commit message via the `commit` skill and wait for explicit user approval.
