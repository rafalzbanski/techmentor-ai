# ADR-001 – Separate Interview Logic from Communication Channels

**Status:** Accepted
**Related Issue:** TMAI-00002

## Context

TechMentor AI initially supports text-based technical interviews. Voice-based interviews are planned as a future extension.

Directly coupling the interview engine to a text-based interface would increase the cost of adding voice functionality.

## Decision

The system will separate interview business logic from communication technologies.

The Interview Engine will process normalized interview turns independently of whether candidate responses originate from text input or speech transcription.

Communication adapters will handle input and output, while the shared application layer will manage evaluation, interview progress, persistence, and learning recommendations.

Realtime voice interaction may require a dedicated dialogue controller.

## Consequences

**Benefits:**
- Shared assessment logic for text and voice interviews.
- Improved testability.
- Reduced duplication.
- Easier integration of additional communication channels.

**Trade-offs:**
- Requires clearly defined communication contracts.
- Realtime voice support will still introduce additional integration complexity.

## Scope

Only text communication will be implemented in the MVP. Voice adapters and audio infrastructure will be added when needed.