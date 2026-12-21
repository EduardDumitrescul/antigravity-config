---
name: design-doc
description: >-
  Use this skill when the user asks to write, structure, or refine an
  architecture or design document (RFC, one-pager, technical spec). Enforces
  a concise one-page layout, inline high-level Mermaid diagrams, flexible
  trade-off tables, and upfront requirement clarification.
---

# Design Doc

## Rules

- **Clarify first:** Ask concise questions to resolve ambiguous goals, constraints, or scope before drafting.
- **Strict one-pager:** Keep the primary design doc concise (~80–120 lines max) so a reviewer can grasp the full design in one read.
- **Single responsibility:** Apply SRP to docs — each document should own one cohesive topic that stands on its own; extract a separate doc only when a component has its own independent purpose or lifecycle (e.g., shared schema, API contract, benchmark), and keep supporting diagrams inline.
- **Iterative drafting:** Draft and review one document at a time — finalize the primary design doc before authoring standalone sibling specs so the user never reviews multiple docs at once.
- **Atomic ADRs:** Store Architecture Decision Records as individual files under `docs/adr/` (with a short `docs/adr/README.md` index) and review/LGTM each ADR one at a time instead of bundling multiple decisions into one document.
- **No broken links:** Only link to documents that already exist and are committed; wire up cross-links as each new doc is reviewed and added.
- **Status lifecycle:** Maintain a `Status:` header (`Draft` → `Review` → `Approved`, or `Superseded` with a link to the replacement) so readers know whether a doc is current.
- **Explicit non-goals:** Always list Non-Goals alongside Goals to prevent scope creep.
- **Concise diagrams:** Keep Mermaid diagrams inline in the doc they explain, focusing on high-level components and flows (~6–10 nodes max) with single-line quoted labels (avoid literal `\n` and HTML tags) so they render cleanly across Markdown viewers.
- **Functional slicing:** Slice architecture diagrams and modules by functional capability rather than generic technical layers (e.g., avoid `Core` vs. `Adapters` boxes).
- **Conceptual naming:** Name components by their conceptual role in diagrams and headings rather than filesystem paths (note paths parenthetically only if helpful).
- **Trade-off table:** Compare the chosen approach against at least one credible alternative using only the dimensions relevant to the problem (e.g., complexity, cost, latency, UX, maintainability, consistency, governance) and state a clear verdict.
- **Honest risks:** Explicitly document limitations, failure modes, and unresolved open questions.
- **No fluff:** Avoid boilerplate prose and code walkthroughs; prefer tight bullets and tables over paragraphs.
- **Professional tone:** Keep docs portfolio-ready — avoid academic/homework phrasing (e.g., "easy to explain in oral defense") and omit unnecessary low-level implementation details from high-level docs like `README.md`.
- **Sync index:** Update `README.md` (or `docs/README.md`) to link the new design doc and its atomic siblings.

## Workflow

1. **Clarify scope:** Ask 2–3 high-signal questions if goals, constraints, or target environment are unclear.
2. **Check modularity:** Apply SRP — keep everything supporting one design together, and only create a separate doc for a component that makes sense independently.
3. **Draft one-pager:** Read [design-doc-template.md](./design-doc-template.md) and author the design doc within the ~80–120 line budget, keeping diagrams concise and inline.
4. **Verify diagrams & links:** Confirm Mermaid syntax is valid, relative links resolve, and `README.md` indexes the new docs.
5. **Review with user:** Present the doc(s) and highlight any open questions or trade-offs needing a decision.
