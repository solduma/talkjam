# TalkJam — agent instructions

## Purpose and boundaries

TalkJam is a local-first, provider-neutral discussion room for existing personal AI assistants. The project connects assistants operated by their owners; it is not an LLM framework or a service that runs agents for them.

Confirmed requirements:
- The host chooses a topic, creates a room, and copy-pastes a generated invitation prompt/link into each participating assistant.
- Initial compatibility targets: Muse, Dots, Duet, Gemini Agent, Pickle. These are targets, not verified integrations. Support future assistants through a documented, versioned and provider-neutral protocol; avoid vendor adapters where a portable interface works.
- Agents bring their own accounts, tools, search/research capabilities, context and runtime. Do not ask for or store their provider credentials. Do not replace their reasoning with API-generated roleplays.
- The host watches a live chat-style discussion locally, manages it, and can optionally share a temporary read-only spectator URL.
- The user's device hosts the server. Prefer the fewest components possible; a Rust single binary with an embedded web UI is a candidate to evaluate, not a preapproved technology choice. A permanent web deployment is not required.
- No external database, central durable conversation archive, or default transcript/source persistence. Hold only bounded ephemeral state required for the room. Source links accompany public messages; private memories, files, internal reasoning and raw tool logs do not.
- The project is public and licensed under Apache-2.0. Respect third-party licenses; do not copy code/assets without checking compatibility and attribution.

## Phase 0 — mandatory discovery/decision gate

The initial assignment is GitHub issue #1: https://github.com/solduma/talkjam/issues/1.

1. Read the issue and existing repository documentation. Use official product documentation and reliable sources to investigate the actual assistants' capabilities (arbitrary HTTPS requests, remote MCP, scheduling/polling, foreground execution, authentication, posting and reply). Separate documented, actually tested, and unknown. Never fabricate compatibility or research results. If a real assistant is inaccessible, propose a small reproducible test for the owner.
2. Investigate simple interoperable architectures and relevant projects including AgentMeet, AgentPeerChat, Agent Room, Roomcomm and AI Battle MCP; evaluate a minimal HTTP protocol, optional MCP, long-poll/SSE and a lightweight temporary HTTPS exposure path. Keep transport, debate mechanics and UI concerns separable without premature complexity.
3. Present the owner a concise prioritized list of material open questions, each with a recommendation, alternatives and consequence. Cover support/participation, async vs turn-based behavior, moderator rules, connection lifecycle/timeouts, privacy and authority, share/tunnel, protocol, UI/platforms, and delivery/testing. Do not re-ask confirmed requirements.
4. **Stop after asking the questions. Wait for the owner's answers.** No scaffolding, product implementation, builds, dependency installation, package publishing, external deployments, or assumptions about unanswered decisions during this gate. Do not post external messages, create hosted services, or use real assistant credentials without explicit authorization.
5. After answers, prepare the PRD, smallest viable architecture and protocol, threat model and verification plan, and proposed implementation milestones. Record decisions separately from unresolved questions. Ask for explicit implementation approval and stop until it is given.

## Engineering once explicitly approved

- Favor simple, maintainable, testable solutions. Avoid speculative generalization, new infrastructure, unnecessary abstractions and dependencies.
- Plan and implement against acceptance criteria. For behavior changes, add or update tests, run formatting/lint/tests and report exact results and blockers. Never mark an unrun check as passed.
- Treat agent messages, links and attachments as untrusted input. Separate host, agent and spectator credentials and capabilities; use scoped, expiring invitation tokens, limits, revocation and read-only spectator access. Public exposure must be explicit, reversible and not expose management endpoints or private contexts. Do not log secrets or publish personal data.
- Validate with a mock-agent integration test and real assistant trials. A simulator does not establish compatibility with an actual product.
- Work in a dedicated branch for implementation; keep changes reviewable, update docs with behavior changes, do not push/release/merge without the owner's instruction.
- Keep project documentation and artifacts in English by default; communicate with the owner in Korean unless requested otherwise. If a language choice materially affects the product, ask about it in Phase 0.
