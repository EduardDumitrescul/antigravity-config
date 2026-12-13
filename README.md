# Antigravity Global Config

Portable global customizations for Antigravity (`~/.gemini/config/`).

## Tracked Contents

This repository uses an allowlist `.gitignore` so only portable customizations are tracked (excluding machine-specific state, `config.json`, `mcp_config.json`, installed plugins/auth files, `projects/`, `sidecars/`, and `node_modules/`):

- `skills/` — Global skills available across all workspaces:
  - `skills/code-review/` — Severity-ranked, read-only CL/PR code review workflow
  - `skills/coding/` — Clean, modular coding standards & workflow
  - `skills/commit/` — Structured git commit workflow & template
  - `skills/create-skill/` — Skill scaffolding & refinement workflow
  - `skills/design-doc/` — One-page design doc workflow & template
  - `skills/flashcards/` — Obsidian `flashcards-obsidian` card creation workflow & template
  - `skills/testing/` — Behavior-driven, DAMP testing standards & workflow
- `rules/` — Global rules
- `GEMINI.md` — Global always-on agent guidelines (e.g., continuous guideline refinement from live user feedback)

## Usage on a New Machine

Clone or initialize inside `~/.gemini/config/`:

```powershell
cd "$HOME\.gemini\config"
git init
git remote add origin <your-repo-url>
git fetch origin
git checkout -b main origin/main
```
