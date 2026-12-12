
---
name: create-issue
description: Draft concise, implementation-ready GitHub Issues for TechMentor AI using established project conventions.
---

# Create Issue

Create clear, concise, and actionable GitHub Issues following TechMentor AI conventions.

## 1. Context

1. Read `AGENTS.md`, `docs/requirements.md`, and `docs/architecture.md`.
2. Consider the relevant milestone and existing implementation.
3. Use the user's task description as the primary source of scope.

## 2. Issue Title

Format:

`[TMAI - 00000] - Short action-oriented title`

- Use the ticket number provided by the user.
- Prefer verbs such as Define, Configure, Implement, or Add.
- Do not assume the ticket number matches the GitHub Issue number.

## 3. Issue Description

Use the following structure:

### Description

Summarize the task and its objective in one or two short sentences.

### Scope

List the main deliverables or changes required.

### Acceptance Criteria

Provide a checklist of observable, verifiable outcomes.

## 4. Writing Rules

- Use short, direct sentences and action-oriented bullet points.
- Prefer one clear requirement per bullet.
- Focus on expected outcomes rather than implementation details.
- Avoid lengthy explanations, repetition, and unnecessary technical details.
- Keep acceptance criteria specific and testable.
- Include only information necessary to define the task.
- Follow the approved architecture and project conventions.
- Do not invent requirements or expand the task scope.
- Keep documentation and implementation Issues consistent in style.

## 5. Output

Provide:

1. **Title:** Ready to copy into GitHub.
2. **Description:** A single Markdown block ready to paste.
3. **Suggested metadata:** Milestone, Issue Type, and Priority when known.

Do not create GitHub Issues or modify repository files.
