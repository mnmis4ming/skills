---
name: write-a-skill
description: Create, review, and maintain agent skills with proper structure, progressive disclosure, bundled resources, verification, and lifecycle boundaries. Use when user wants to create, write, build, modify, review, merge, deprecate, or document methodology for managing skills.
---

# Writing and Managing Skills

## Process

1. **Gather requirements** - ask only for missing decisions: domain, use cases, scripts vs instructions, reference materials, and whether this is new work or maintenance.

2. **Check existing context** before editing:
   - Read nearby repo instructions (`AGENTS.md`, `CLAUDE.md`, or equivalent).
   - Inspect existing skills for overlapping triggers or reusable patterns.
   - Respect the repo's naming, test, docs, and PR conventions.

3. **Draft the skill** - create concise `SKILL.md`, references for rare details, scripts for deterministic work, and templates/assets only when the workflow uses them.

4. **Review with user or maintainer** - present the behavioral surface:
   - Does this cover your use cases?
   - Anything missing or unclear?
   - Should any section be more/less detailed?
   - Did any trigger, fallback, or verification behavior change?

5. **Verify** - prove the skill can be used:
   - Check frontmatter and trigger wording.
   - Confirm references are linked one level deep from `SKILL.md`.
   - Run any helper scripts or repo tests that validate skill packaging.
   - For behavior changes, include before/after notes in the review.

## When to Read the Handbook

For full lifecycle guidance, read [SKILL-MANAGEMENT-HANDBOOK.md](./SKILL-MANAGEMENT-HANDBOOK.md) when:

- The user asks for a methodology, handbook, field manual, policy, or review rubric for skills.
- You are designing trigger boundaries, lifecycle policy, fallback behavior, or verification criteria.
- You are merging, splitting, deprecating, or auditing multiple overlapping skills.

Do not load the handbook for a simple one-off skill draft unless the task needs those details.

## Skill Structure

```
skill-name/
├── SKILL.md           # Main instructions (required)
├── REFERENCE.md       # Detailed docs or examples (if needed)
└── scripts/           # Utility scripts (if needed)
```

## SKILL.md Template

```md
---
name: skill-name
description: Does one clear capability. Use when [specific triggers].
---
# Skill Name
## When to Use
## When NOT to Use
## Quick Start
## Workflow
## Context Loading
## Fallback
## Verification
```

## Description Requirements

The description is the main trigger surface. It should be max 1024 chars, third person, and specific enough to distinguish this skill from adjacent skills.

Good:

```
Extract text and tables from PDF files, fill forms, merge documents. Use when working with PDF files or when user mentions PDFs, forms, or document extraction.
```

Bad: `Helps with documents.`

## Resource Rules

- Add scripts for deterministic validation, formatting, repeated commands, or error-prone operations.
- Split files when `SKILL.md` exceeds 100 lines, content has distinct domains, or advanced branches are rarely needed.
- Keep references one level deep from `SKILL.md`.

## Review Checklist

- [ ] Description includes triggers ("Use when...")
- [ ] SKILL.md under 100 lines
- [ ] No time-sensitive info unless the workflow says how to refresh it
- [ ] Consistent terminology
- [ ] Concrete examples included
- [ ] References one level deep
- [ ] Fallback behavior is explicit
- [ ] Verification path is explicit
- [ ] Changes do not duplicate repo/user instructions
