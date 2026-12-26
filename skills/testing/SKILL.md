---
name: testing
description: >-
  Use this skill when writing, updating, or reviewing unit and integration
  tests. Enforces language-agnostic testing standards (with pytest defaults):
  testing public behavior over internals, full behavior-matrix coverage with
  parameterized cases, DAMP over DRY readability, fakes over mocks,
  determinism, and flagging hard-to-test code as a design smell.
---

# Testing

## Rules

- **Test behavior:** Assert observable outputs and public contracts, never private methods or internal implementation details.
- **Mirror layout:** Mirror the `src/` package layout 1-to-1 under `tests/` (e.g., `src/pkg/mod/foo.py` ↔ `tests/mod/test_foo.py`).
- **Stable test names:** Name test files after the module under test (e.g., `test_cli.py`), never temporary suffixes like `test_cli_skeleton.py`.
- **Behavior matrix:** Systematically cover the full input/state matrix — happy paths, boundaries, empty/null inputs, concurrency/state transitions, and failure paths.
- **Parameterized cases:** Use parameterized tests (`@pytest.mark.parametrize` in Python) for table-driven variations and boundary conditions instead of copy-pasting near-identical tests.
- **DAMP over DRY:** Favor *Descriptive And Meaningful Phrases* over clever abstractions — each test must read cleanly top-to-bottom without jumping through shared helper indirection.
- **Data builders:** Use small factory helpers with sensible defaults (e.g., `make_incident(severity="P1")`) so each test specifies only the fields relevant to its scenario.
- **No test logic:** Avoid `if`/`for` conditionals or loops inside test bodies; use parameterized cases instead.
- **Fakes over mocks:** Prefer real implementations or lightweight in-memory fakes over heavy mocking of internals; mock only external I/O boundaries when unavoidable.
- **Clear structure:** Follow Arrange–Act–Assert (Given–When–Then) with expressive test names describing the scenario and expected outcome (e.g., `test_update_incident_rejects_stale_etag`).
- **Deterministic isolation:** Inject clocks, RNG seeds, and external clients; never rely on wall-clock sleeps, live network calls, or shared mutable state across tests.
- **Bug-first regression:** When fixing a bug, write a failing test reproducing it before implementing the fix.
- **Flag untestable code:** If a class requires complex mocks, private-state access, or fragile setup to test, stop and flag it as a design/coupling red flag in the implementation rather than hacking around it.
- **One assertion theme:** Focus each test on one behavior or failure mode so failures pinpoint the exact root cause.

## Workflow

1. **Map behavior matrix:** List the public contract's happy paths, boundary cases, and error paths before writing test code.
2. **Assess testability:** If the target code is hard to test cleanly, flag the design smell and propose refactoring boundaries first.
3. **Write DAMP tests:** Implement isolated, deterministic tests using AAA structure, fakes for external boundaries, and parameterized cases for matrix variations.
4. **Run & verify:** Execute the full test suite (`pytest`) and confirm all new and existing tests pass cleanly without warnings or flakiness.
5. **Report for commit:** Record added, modified, parameterized, or removed test method names for the `Testing:` block in the `commit` skill.
