# TechMentor AI – System Architecture

**Version:** 1.1
**Related Issue:** TMAI-00002

## 1. Architecture Overview

TechMentor AI follows a **modular monolithic architecture**, separating the user interface, application logic, and AI workflows without introducing unnecessary infrastructure.

The technology stack consists of:

- **Frontend:** React and TypeScript.
- **Backend:** Python and FastAPI.
- **AI Engine:** LangGraph with LLM-powered agents.
- **Persistence:** PostgreSQL with pgvector for vector search.
- **Observability:** Langfuse for AI tracing and evaluation.

### System Architecture Diagram

```mermaid
flowchart TB
    UI["React + TypeScript<br/>Interview | Learning | Dashboard"]

    subgraph Backend["FastAPI Backend"]
        API["REST API & Application Services"]

        subgraph AI["LangGraph AI Engine"]
            ORCH["Orchestrator"]
            INT["Interviewer Agent"]
            EVAL["Evaluator Agent"]
            TUTOR["Tutor Agent"]
            ORCH --> INT
            ORCH --> EVAL
            ORCH --> TUTOR
        end

        API --> ORCH
    end

    LLM["LLM API"]
    DB[("PostgreSQL with pgvector")]

    UI --> API
    INT --> LLM
    EVAL --> LLM
    TUTOR --> LLM
    AI --> DB
    API --> DB
```

## 2. Component Responsibilities

| Component | Responsibility |
|---|---|
| Frontend | Provides interview, learning, and progress-tracking interfaces. |
| Backend | Manages sessions, validates AI outputs, enforces application rules, and persists results. |
| Interviewer Agent | Generates technical questions and context-aware follow-ups. |
| Evaluator Agent | Assesses answers against defined criteria and identifies knowledge gaps. |
| Tutor Agent | Explains concepts and supports personalized learning. |
| Orchestrator | Coordinates agent execution and interview state transitions. |
| Knowledge Base | Supplies verified technical content through RAG. |

AI agents handle language understanding, generation, and assessment. **The backend retains control of validation, persistence, execution limits, and progress calculations.**

## 3. GenAI Architecture

### Multi-Agent Orchestration

LangGraph coordinates specialized agents within controlled workflows.

The interview workflow follows this sequence:

1. The Interviewer generates or selects a technical question.
2. The candidate submits an answer.
3. The Evaluator assesses the response using reference knowledge.
4. The backend validates the structured assessment.
5. The Orchestrator determines whether to request a follow-up, continue, or finish the interview.
6. Validated results are persisted and used to update the knowledge profile.

The Tutor operates in a separate learning workflow while sharing knowledge retrieval and assessment history.

### Structured Outputs

Agent evaluations follow predefined Pydantic schemas containing scores, explanations, identified knowledge gaps, and suggested actions.

Invalid outputs are rejected or handled through controlled recovery.

### Retrieval-Augmented Generation

Verified learning materials are indexed using embeddings and stored in PostgreSQL with pgvector.

Relevant content is retrieved to support answer evaluation and AI tutoring. Source references are preserved for traceability.

### Tool Calling

Agents can request application tools such as:

- `search_knowledge_base`
- `get_relevant_questions`
- `get_user_weak_topics`
- `get_learning_materials`

**The LLM initiates tool calls; the backend validates arguments and executes authorized operations.**

### Memory and Personalization

Interview context is maintained throughout each session. Previous evaluations and learning results are stored separately to support personalized recommendations.

## 4. Data and API

The primary entities are `User`, `Topic`, `Question`, `InterviewSession`, `InterviewTurn`, `AnswerEvaluation`, `LearningMaterial`, `QuizAttempt`, and `SkillProgress`.

A single predefined user, **John Doe**, owns all interview and learning data.

REST endpoints are organized around interviews, learning, quizzes, progress, and application health. Detailed contracts will be defined during implementation.

## 5. Future Voice Integration

The Interview Engine processes normalized interview turns independently of the communication channel.

The MVP uses text-based REST interactions. Future voice adapters may convert speech into completed interview turns and reuse the existing assessment and persistence logic.

Realtime audio streaming and interruption handling may require a separate dialogue controller.

See `ADR-001-interview-engine.md` for the architectural decision.

## 6. Quality and Evaluation

- **Testing:** Unit, integration, and E2E tests, with mocked LLM calls where appropriate.
- **Code Quality:** Ruff, ESLint, Prettier, pre-commit hooks, and GitHub Actions.
- **Reliability:** Validated AI outputs, controlled retries, execution limits, and error handling.
- **Evaluation:** Langfuse traces and reproducible experiments comparing RAG, adaptive interviewing, and evaluation consistency.
- **Reproducibility:** Docker Compose, environment-based configuration, and documented setup instructions.

The architecture prioritizes **meaningful GenAI integration, testability, and maintainability** over infrastructure complexity.