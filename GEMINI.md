# Global Agent Guidelines

- **Continuous guideline refinement:** Whenever the user gives live feedback, corrections, or workflow/style preferences that generalize beyond the current task, proactively propose updating the relevant global skill, template, or rule in `~/.gemini/config/` — and wait for user approval before editing it.
- **Code-review-fix loop:** For every code CL, run an independent read-only review subagent (`code-review` + `coding` + `testing` skills), fix all `[Blocker]` and `[Major]` findings, and re-review until no significant findings remain (max 3 rounds) before asking the user to review and commit.
