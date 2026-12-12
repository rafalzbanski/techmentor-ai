
---
name: document-ai-usage
description: Maintain a concise, chronological record of meaningful AI contributions in AGENTS_REPORT.md.
---

# Document AI Usage

Maintain `AGENTS_REPORT.md` as an accurate, chronological record of AI-assisted development.

## 1. Workflow

1. Review relevant work, available context, and repository changes.
2. Identify meaningful AI contributions, decisions, and corrections.
3. Group related activities into high-level entries.
4. Propose entries for user review before updating the report.
5. Preserve existing entries, chronological order, and avoid duplicates.

## 2. Report Format

Maintain a Markdown table with these columns:

| Date | Area | Tool | Contribution | Verification / Manual Adjustments |
|---|---|---|---|---|

- **Date:** Actual activity date (YYYY-MM-DD).
- **Area:** Project planning, architecture, development, testing, etc.
- **Tool:** ChatGPT, Codex, or another AI tool.
- **Contribution:** What AI helped accomplish and why it mattered.
- **Verification / Manual Adjustments:** Human decisions, corrections, completed checks, or unresolved limitations.

## 3. Writing Rules

- Use short, direct sentences and concise descriptions.
- Document meaningful outcomes, not individual prompts or execution steps.
- Prefer one entry per related activity rather than per Issue or conversation.
- Avoid lengthy explanations, repetition, and technical execution logs.
- Distinguish AI contributions from human decisions and adjustments.
- Never invent AI usage, dates, reviews, corrections, or test results.



## 4. Verification Format

Use short labeled phrases when applicable:

- **Adjusted:** Meaningful changes or decisions made by the user.
- **Verified:** Reviews, tests, or checks actually performed.

Formatting rules:
- Place each label on a separate line using `<br>` within Markdown table cells.
- Include only applicable labels.
- Report completed activities, not planned or pending work.
- Do not claim verification without evidence.
- Keep descriptions concise and factual.


## 5. Boundaries

- Do not modify application code.
- Do not overwrite or remove existing report entries without approval.
- Request clarification when essential information is missing.
- Keep the report concise, factual, and consistent.
