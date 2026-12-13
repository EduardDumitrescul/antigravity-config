# Antigravity Global Config

Portable global customizations for Antigravity (`~/.gemini/config/`).

## Tracked Contents

This repository uses an allowlist `.gitignore` so only portable customizations are tracked (excluding machine-specific state, `config.json`, `mcp_config.json`, installed plugins/auth files, `projects/`, `sidecars/`, and `node_modules/`):

- `skills/` — Global skills available across all workspaces (e.g., `skills/commit/SKILL.md`)
- `rules/` — Global rules
- `GEMINI.md` / `AGENTS.md` — Global instruction files (when present)

## Usage on a New Machine

Clone or initialize inside `~/.gemini/config/`:

```powershell
cd "$HOME\.gemini\config"
git init
git remote add origin <your-repo-url>
git fetch origin
git checkout -b main origin/main
```
