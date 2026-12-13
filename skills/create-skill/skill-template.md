# Skill Template

```markdown
---
name: <lowercase-hyphenated-name>
description: >-
  Use this skill when the user asks to <trigger condition>. <One-sentence
  summary of what the skill enforces or produces.>
---

# <Skill Title>

## Rules

- **<Two words>:** <Single atomic rule or constraint.>
- **<Two words>:** <Single atomic rule or constraint.>

## Workflow

1. **<Step title>:** <Brief action referencing rules or sibling files.>
2. **<Step title>:** <Brief action.>
3. **<Step title>:** <Verification or handoff step.>
```

## Example

```markdown
---
name: pr-description
description: >-
  Use this skill when the user asks to draft or update a pull request
  description. Summarizes motivation, key changes, testing evidence, and
  rollout risks using the sibling template.
---

# PR Description

## Rules

- **Why first:** Open with the user-facing or engineering motivation before listing changes.
- **No code-walkthrough:** Summarize behavioral changes at a high level; never narrate diffs line by line.
- **Explicit testing:** List automated tests run and any manual verification performed.
- **Risk callout:** Include a short rollback or migration note when touching schemas, flags, or APIs.

## Workflow

1. **Inspect branch:** Run `git log main..HEAD --oneline` and `git diff main...HEAD --stat`.
2. **Draft description:** Read [pr-template.md](./pr-template.md) and fill in every applicable section.
3. **Review with user:** Present the draft and adjust before copying or opening a PR.
```
