---
name: commit
description: >-
  Use this skill when the user asks to commit changes, create a git commit,
  or save their work to git. Reviews changes, drafts a commit message using
  the template, asks for user confirmation before committing, and never pushes
  unless explicitly requested.
---

# Git Commit 

## Rules

- **Subject line:** Use a capitalized imperative verb (e.g., `Add`, `Update`, `Fix`, `Remove`, `Refactor`), max 72 characters, no trailing period, followed by an empty line.
- **Line wrapping:** Wrap body paragraphs at 72 characters (links and URLs may exceed 72 characters).
- **Why paragraph:** Required; explain motivation and context for the change.
- **Final-state description:** Describe the final state of the change itself — never narrate review-comment history or back-and-forth edits.
- **How paragraph:** Optional; briefly describe the high-level approach without explaining code line by line.
- **Quirks paragraph:** Optional; concisely note caveats, trade-offs, or edge cases if any exist.
- **Testing section:** Under `Testing:`, list added or touched test methods tagged in square brackets with `[added]`, `[modified]`, `[parameterized]`, and/or `[removed]`; if no tests were touched, write `N/A (<brief reason>)` or list manual verification.
- **Useful links:** Append links or paths only to high-level reference docs (design docs, architecture diagrams, ADRs) when applicable; never list the touched files themselves (git already tracks them).
- **No trailers:** Do not add `Co-authored-by` or other AI attribution trailers.
- **Docs sync:** Before proposing a commit, check whether any documentation (e.g., `README.md`, design docs, guides) should be updated to reflect the changes, and flag or update it first.
- **Branch check:** Warn the user before committing if on a detached `HEAD` or committing directly to `main`/`master` in a multi-branch repository.
- **Atomic commits:** Propose splitting unrelated changes in the working tree into separate logical commits.
- **Sensitive files:** Exclude `.env`, credentials, secrets, caches, build artifacts, logs, and unintended large binaries by default, and warn the user if present.
- **Diff hygiene:** Flag accidental hardcoded tokens/keys or leftover debug statements (`console.log`, `print`, temporary `TODO`s) before committing.
- **User confirmation:** Always present the exact file list and full proposed commit message and wait for approval before running `git commit`; when splitting into multiple commits, present the full batch together for single-reply approval.
- **Batch approval:** When proposing edits that require confirmation (e.g., flashcards, guideline updates, docs, notes), include the exact file list and proposed commit message in the same response so the user can approve both in one round-trip.
- **Explicit staging:** Stage only approved files explicitly (`git add <file1> <file2> ...`); avoid blind `git add -A`.
- **Safe multiline:** Pass multi-line messages via `git commit -F -` (stdin) or a temporary message file so shells (especially Windows PowerShell) do not expand `$variables` or mangle quotes/backticks.
- **No push:** Never run `git push` unless explicitly requested.
- **No shortcuts:** Never amend commits or bypass hooks (`--no-verify`) unless explicitly requested; if a hook fails, fix the issue and re-confirm.

## Workflow

1. **Inspect state:** Run `git branch --show-current`, `git status --short`, `git diff`, `git diff --cached`, and `git log -n 5 --oneline`. If there are no changes, inform the user and stop.
2. **Audit changes:** Check for sensitive/unintended files, diff hygiene issues, docs that need updating, and whether unrelated changes should be split into atomic commits.
3. **Draft message:** Read [commit-template.md](./commit-template.md) and draft the commit message following all rules above.
4. **Confirm commit:** Present the exact files to stage (noting any excluded files or proposed splits) and the full commit message; wait for user approval.
5. **Stage & commit:** Stage approved files explicitly and commit via `git commit -F -` (or a temporary file).
6. **Verify:** Run `git log -1 --stat` and `git status --short`, then report the commit hash and summary.
