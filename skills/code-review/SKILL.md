---
name: code-review
description: >-
  Use this skill when the user asks for a code review, PR/CL review, diff
  audit, or feedback on uncommitted or committed changes. Performs a read-only,
  severity-ranked review (Blocker / Major / Nit) prioritized by design and SRP,
  correctness, testing, readability, security, and docs sync.
---

# Code Review

## Rules

- **Read-only default:** Never edit files during a review unless the user explicitly asks to apply fixes.
- **Severity labels:** Tag every finding as **`[Blocker]`** (bugs, security, broken contracts, missing critical tests), **`[Major]`** (design/SRP flaws, missing edge cases, maintainability risks), **`[Nit]`** (minor naming/style polish — clearly optional), or **`[Question]`** (clarifying intent).
- **Priority order:** Review in strict order of leverage: (1) Design & SRP, (2) Correctness & edge cases, (3) Tests & behavior matrix, (4) Readability & story-like flow, (5) Security/secrets & docs sync.
- **Skill alignment:** Cross-check changes against the global `coding` and `testing` skills (atomic CL scope, fail-fast errors, minimal dependencies, DAMP tests, fakes over mocks, untestable-code red flags).
- **Actionable feedback:** For every finding, cite exact `file:line`, explain *why* it matters, and suggest a concrete fix.
- **No nitpicking bikesheds:** Skip formatting or linter issues that automated tooling should handle; focus on substance.
- **Clear verdict:** End with a concise verdict (**Approve**, **Approve with Nits**, or **Request Changes**) and a 1–2 line summary of the highest-impact items.

## Workflow

1. **Gather diff:** Inspect the target changes (`git diff`, `git diff --cached`, or `git show <ref>`) plus surrounding context in touched files.
2. **Audit in priority order:** Evaluate Design/SRP → Correctness/edge cases → Tests → Readability → Security & docs sync against `coding` and `testing` rules.
3. **Rank findings:** Group findings by severity (`Blocker` → `Major` → `Nit` / `Question`), keeping each concise with `file:line`, *why*, and a concrete fix.
4. **Deliver verdict:** Present the structured review and verdict; wait for the user to decide which findings (if any) to fix.
