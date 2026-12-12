---
name: review-changes
description: Review TechMentor AI changes for correctness, architecture compliance, security, and testing gaps.
---

# Review Changes

Review code and documentation changes without modifying files.

## Review Process

1. Identify the scope of the changes.
2. Read the relevant requirements and architecture documentation.
3. Inspect the changes for:
   - Functional correctness and potential bugs.
   - Architectural consistency.
   - Security and input validation.
   - Missing or inadequate tests.
   - Unnecessary complexity or unrelated changes.
4. Run relevant checks when feasible.
5. Report actionable findings.

## Output Format

For each finding, provide:

- **Severity:** Critical, High, Medium, or Low.
- **Location:** File and line number.
- **Issue:** What is wrong and why it matters.
- **Recommendation:** A specific corrective action.

If no issues are found, explicitly state this and mention any verification limitations.

## Rules

- Prioritize actual defects over stylistic preferences.
- Do not modify files during review.
- Do not invent test results.
- Keep findings concise and actionable.
