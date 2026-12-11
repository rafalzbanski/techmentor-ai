# TechMentor AI – MVP Requirements

**Project:** TechMentor AI  
**Version:** 1.2  
**Related Issue:** TMAI-00001

## 1. Project Overview

TechMentor AI is an AI-powered platform designed to help software developers prepare for technical interviews and improve their programming knowledge.

The application combines three main functionalities:

- **Adaptive Technical Interviews** – AI conducts technical interviews, evaluates answers, and dynamically generates follow-up questions.
- **Personalized Learning** – users can study technical topics with the assistance of an AI Tutor, access learning materials, and complete quizzes.
- **Progress Tracking** – the system identifies knowledge gaps, tracks performance, and recommends areas for improvement.

The main objective is to demonstrate meaningful integration of generative AI technologies within a functional application.

## 2. MVP Scope

The initial version focuses on Junior Java Backend Developer interview preparation.

Supported topics:

- Java Fundamentals
- Object-Oriented Programming
- Collections and Data Structures
- SQL Fundamentals

The application uses a single predefined demonstration user, **John Doe**, with persistent interview history and learning progress.

Registration, authentication, and multi-user management are excluded.

The MVP uses text-based interviews. The architecture should allow future integration of voice-based conversations without redesigning the core interview and assessment logic.

## 3. Functional Requirements

### 3.1 Adaptive Technical Interviews

- Users can select a technical topic and start an interview.
- AI generates relevant technical questions.
- Candidate answers are evaluated against predefined criteria.
- AI generates context-aware follow-up questions based on previous answers.
- The system identifies correct concepts, mistakes, and knowledge gaps.
- Each interview produces a summary with scores, feedback, and recommendations.
- Interview sessions and results are stored for future reference.

### 3.2 Personalized Learning

- Users can browse supported technical topics and educational materials.
- An AI Tutor explains concepts, answers questions, and provides examples.
- Learning content is supported by a verified knowledge base.
- Users can complete quizzes to assess their understanding.
- The system recommends learning materials based on identified weaknesses.

### 3.3 Progress Tracking

- The application maintains a persistent knowledge profile.
- Interview and quiz results contribute to topic-level progress statistics.
- The dashboard displays historical performance and areas requiring improvement.
- Progress scores are calculated using deterministic application logic rather than arbitrary LLM-generated percentages.

## 4. Generative AI Requirements

Generative AI is the central component of TechMentor AI. The project shall demonstrate the following techniques:

| Technique | Application |
|---|---|
| **LLM Integration** | Generate interview questions, feedback, explanations, and quizzes. |
| **Prompt Engineering** | Dedicated instructions for different AI roles, with configurable model parameters. |
| **Structured Outputs** | Return validated and predictable evaluation results, including scores and identified knowledge gaps. |
| **RAG** | Retrieve relevant information from verified technical materials to support interviews and learning. |
| **Multi-Agent System** | Separate AI responsibilities between Interviewer, Evaluator, and Tutor agents. |
| **Tool Calling** | Allow agents to invoke application tools for knowledge retrieval, question selection, and progress lookup. |
| **Orchestration** | Coordinate agent execution, interview state, evaluation, and adaptive follow-up decisions. |
| **Conversation Memory** | Maintain interview context and use previous assessments for personalization. |
| **AI Evaluation** | Measure the effectiveness, consistency, and limitations of implemented AI techniques. |

Each technique should have a clear purpose and be demonstrable during the technical presentation.

### 4.1 Agent Responsibilities

**Interviewer Agent**
- Conducts technical interviews.
- Selects or generates questions.
- Adapts the conversation based on candidate responses.

**Evaluator Agent**
- Evaluates answers using predefined criteria and reference materials.
- Produces structured assessment results.
- Identifies strengths, mistakes, and missing concepts.

**Tutor Agent**
- Assists users with learning technical topics.
- Uses retrieved educational content to explain concepts.
- Supports personalized learning and quiz preparation.

Agents may use the same underlying LLM while maintaining separate responsibilities, instructions, and tools.

### 4.2 AI Quality and Reliability

- AI-generated structured data must be validated before use.
- Agents must operate within defined execution limits.
- Retrieved knowledge should be traceable to its source.
- External AI failures must be handled gracefully.
- AI-generated evaluations should be explainable and supported by assessment criteria.

## 5. AI Evaluation Strategy

The project shall include measurable experiments demonstrating whether the implemented AI techniques improve system performance.

Planned experiments:

| Experiment | Objective |
|---|---|
| **LLM vs. LLM + RAG** | Determine whether retrieved technical knowledge improves answer evaluation. |
| **Static vs. Adaptive Interview** | Assess the relevance and effectiveness of AI-generated follow-up questions. |
| **Evaluation Consistency** | Measure how consistently AI evaluates similar or repeated candidate answers. |

Experiments shall use a prepared evaluation dataset with reference answers and assessment criteria.

Results, execution traces, and identified limitations shall be documented using an observability/evaluation tool such as Langfuse.

## 6. Non-Functional Requirements

- The application shall have a modular architecture separating frontend, backend, and AI functionality.
- AI functionality shall be independently testable.
- External API credentials shall be stored securely outside the source code.
- Interview history and learning progress shall persist between application restarts.
- Core application logic shall remain independent of text or voice communication interfaces.
- The project shall include unit tests.
- Automated code quality checks shall run through pre-commit hooks and GitHub Actions.
- The application shall provide reproducible local setup instructions.

## 7. Development and Documentation Requirements

Development shall follow a traceable GitHub workflow:

**Issue → Branch → Commit → Pull Request → Review → Merge**

The repository shall include:

- README and architecture documentation.
- Meaningful commits following the agreed `[TMAI - XXXXX]` convention.
- GitHub Issues, milestones, and Pull Requests.
- Pre-commit hooks and GitHub Actions.
- Automated tests and AI evaluation results.

If AI coding agents such as Codex are used, the repository must additionally contain:

- `AGENTS.md` – project instructions and coding conventions.
- `.agents/skills/` – custom agent skills and configuration.
- `AGENTS_REPORT.md` – documentation of AI-assisted development, verification, limitations, and manual corrections.

## 8. Out of Scope

The following features are excluded from the MVP:

- User registration and authentication.
- Voice and video interviews.
- Execution of user-submitted programming code.
- GitHub repository analysis.
- Support for multiple programming specializations.
- Mobile applications and payment functionality.
- Production deployment infrastructure.

## 9. Definition of MVP Success

The MVP is considered successful when:

1. AI can conduct an adaptive technical interview with contextual follow-up questions.
2. Candidate answers are evaluated using structured outputs and relevant reference knowledge.
3. Users can study technical topics with an AI Tutor and complete quizzes.
4. Interview and learning results are persisted and reflected in a progress dashboard.
5. The system demonstrates working RAG, tool calling, multi-agent workflows, and orchestration.
6. AI performance is evaluated through documented experiments.
7. The application is tested, reproducible, and ready for a live technical demonstration.

The primary goal is a **functional, technically sound GenAI application**, with emphasis on meaningful AI integration rather than unnecessary infrastructure.