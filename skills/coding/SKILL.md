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

- **Atomic CLs:** Keep each change small (~100–200 prod lines max) and focused on one logical unit plus its tests; never mix refactors with new features.
- **SRP modules:** Give every class and module one clear responsibility; split only along genuine boundaries.
- **Focused methods:** Keep functions short, single-purpose, and low in nesting; use early returns to flatten control flow.
- **Story-like flow:** Organize code top-down (public API and high-level orchestration first, lower-level helpers below) with expressive names so it reads like a story.
- **Prefer composition:** Favor small pure functions and composition over deep inheritance hierarchies or hidden mutable state.
- **Explicit types:** Use strict type annotations and explicit interfaces/protocols (`Protocol`, dataclasses, typed schemas in Python) at every boundary.
- **Immutability default:** Prefer immutable data structures (`frozen=True` dataclasses, tuples) for domain models and DTOs to avoid accidental mutation.
- **Minimal dependencies:** Keep external dependencies lean and inject dependencies explicitly rather than hardcoding globals or singletons.
- **Named constants:** Replace non-obvious magic literals and thresholds with clearly named constants at module or config boundaries.
- **Separate static data:** Store static seed catalogs, fixtures, and lookup tables in data files (JSON/YAML/CSV) rather than hardcoding large literals in code.
- **Fail fast:** Validate inputs at boundaries and raise clear, contextual errors; never silently swallow exceptions or return ambiguous fallbacks.
- **Why-only comments:** Keep comments minimal — explain *why* a non-obvious constraint or trade-off exists, never narrate *what* the code does.
- **Respect tooling:** Follow the repository's configured formatter and linter (e.g., `ruff` for Python) instead of hand-formatting style.
- **No dead code:** Remove unused imports, variables, commented-out blocks, and speculative abstractions (YAGNI).

## Workflow

1. **Scope the CL:** Define the single logical unit to implement and its exact public interface before writing code.
2. **Design boundaries:** Identify types/protocols, injected dependencies, and failure modes so modules stay decoupled and testable.
3. **Implement top-down:** Write high-level orchestration first, then small focused helpers beneath it, keeping functions short and readable.
4. **Self-audit:** Review the diff for long functions, deep nesting, hidden dependencies, silent error catches, or unnecessary comments.
5. **Verify:** Run tests and linters/type checks before proposing a commit via the `commit` skill.
