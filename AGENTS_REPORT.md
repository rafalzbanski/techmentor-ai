# AI-Assisted Development Report

This report documents meaningful AI contributions to TechMentor AI. Entries are organized chronologically and describe outcomes rather than individual prompts.

## AI Usage History

| Date | Area | Tool | Contribution | Verification / Manual Adjustments |
|---|---|---|---|---|
| 2026-12-11 | Requirements | ChatGPT | Assisted in defining and refining the MVP requirements, emphasizing practical GenAI functionality. | Requirements were manually reviewed, simplified, and approved. |
| 2026-12-11 | Architecture | ChatGPT | Supported architectural design, including agent responsibilities, RAG, structured outputs, and workflow orchestration. | Refined the design through several iterations, including clarification of PostgreSQL and pgvector integration. |
| 2026-12-12 | Codex configuration (TMAI-00003) | ChatGPT, Codex | ChatGPT helped draft `AGENTS.md` and design `create-issue`, `review-changes`, and `document-ai-usage`. Codex reviewed the configuration, corrected two skill YAML headers, documented manual verification, and used the drafting skills to prepare TMAI-00006 and this entry. | **Adjusted:** The user changed “significant changes” to “any changes” in `AGENTS.md`, chose `create-issue` over `implement-issue`, and refined the issue-drafting and reporting skills through several rounds of testing until their outputs matched the intended formats.<br>**Verified:** The user tested `create-issue` by generating and reviewing the TMAI-00006 adaptive interview workflow draft. All three headers passed a local metadata check before the revisions. A later check found a leading blank line in both revised skills. |

## Reporting Principles

- Record significant AI contributions, not individual prompts.
- Group related activities into concise entries.
- Include meaningful corrections and verification.
- Never report unverified work as completed.
