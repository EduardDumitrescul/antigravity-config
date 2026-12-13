---
name: create-skill
description: >-
  Use this skill when the user asks to create, design, or scaffold a new
  Antigravity skill (global or workspace-scoped). Guides preference discovery,
  enforces atomic rules and a flat file layout, separates markdown templates,
  and suggests targeted improvements before finalizing.
---

# Create Skill

## Rules

- **Clarify scope:** Determine whether the skill is global (`~/.gemini/config/skills/<name>/`) or workspace-scoped (`.agents/skills/<name>/`); ask if unspecified.
- **Ask upfront:** Clarify key behavioral preferences (format, confirmation gates, safety boundaries) with concise questions before drafting.
- **Skill naming:** Use a short, lowercase, hyphenated directory and `name` field (e.g., `commit`, `create-skill`).
- **Trigger description:** Write the frontmatter `description` in third person, clearly stating both *what* the skill does and *when* the agent should activate it.
- **Top-level sections:** Structure `SKILL.md` with `## Rules` first, followed by `## Workflow`.
- **Atomic rules:** Format each rule as a concise ~2-word bold title followed by a single, direct rule (`- **Rule title:** ...`).
- **No duplication:** Keep `## Workflow` as short numbered steps that reference `## Rules` and sibling files without repeating them.
- **Flat layout:** Place supporting templates or references as sibling `.md` files next to `SKILL.md`; avoid unnecessary subdirectories (e.g., `resources/`) unless there are many files.
- **Markdown templates:** Author templates and reference docs in Markdown (`.md`) and include a concrete filled-in example (plus a short glossary if custom tags/codes are used).
- **Minimalist prose:** Omit generic advice the agent already knows; focus strictly on user preferences, guardrails, and repeatable steps.
- **Suggest improvements:** After the initial draft, propose a brief list of practical edge-case guardrails or refinements the user can opt into.
- **Offer commit:** For global skills under `~/.gemini/config/`, offer to commit the new skill using the `commit` skill once finalized.

## Workflow

1. **Gather requirements:** Confirm scope (global vs. workspace) and ask 2–3 high-signal questions about desired behavior, output format, and safety gates.
2. **Check existing skills:** Inspect the target `skills/` directory to avoid naming collisions and match existing conventions.
3. **Scaffold files:** Read [skill-template.md](./skill-template.md) and create `SKILL.md` (plus a sibling `<topic>-template.md` if the skill produces structured output).
4. **Propose refinements:** Present the created files and offer 3–5 concise, practical improvement ideas (edge cases, hygiene checks, examples).
5. **Iterate & finalize:** Apply requested adjustments and, if global, offer to commit the changes via the `commit` skill.
