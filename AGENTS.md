# TechMentor AI – Agent Instructions

## Project Context

TechMentor AI is an adaptive technical interview and personalized learning platform for Junior Java Backend Developers.

Read `docs/requirements.md` and `docs/architecture.md` before implementing any changes.

## Architecture

- Frontend: React and TypeScript.
- Backend: Python, FastAPI, and LangGraph.
- Database: PostgreSQL with pgvector.
- AI: Interviewer, Evaluator, and Tutor agents, supported by RAG, structured outputs, and tool calling.
- Observability: Langfuse.

Follow a modular monolithic architecture. Keep AI orchestration separate from application logic and persistence.

The backend controls validation, application rules, and persistent state. AI agents generate content and assessments within these boundaries.

## Development Principles

- Prefer simple, maintainable solutions over unnecessary abstractions.
- Follow existing project conventions.
- Keep changes focused on the assigned GitHub Issue.
- Never introduce unrelated features or infrastructure.
- Use type hints and clear naming.
- Avoid hardcoded secrets and credentials.
- Add meaningful tests for new behavior.
- Do not claim tests passed unless they were executed.

## Current Verification

For the Codex setup, manually review `AGENTS.md` and the skill files against the issue requirements. In a Codex session opened from the repository root, confirm that both project skills are discoverable and invoke each one to verify its intended workflow. Record the checks performed, their outcomes, and any limitations in `AGENTS_REPORT.md`.

## Git Workflow

- Create a dedicated branch for each Issue.
- Follow the branch convention: `users/razb/<type>/tmai-<number>-<description>`.
- Use commit messages: `[TMAI - 00000] - Description`.
- Keep commits focused and Pull Requests concise.
- Do not commit or push changes unless explicitly requested.

## AI Usage and Review

- Use the `review-changes` skill when reviewing implementations.
- Use the `document-ai-usage` skill to document meaningful AI contributions.
- Never invent AI usage, manual verification, or test results.
- Keep documentation concise and accurate.
