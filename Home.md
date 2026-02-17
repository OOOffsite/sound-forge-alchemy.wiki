# Sound Forge Alchemy

Sound Forge Alchemy (SFA) is an audio stem separation and analysis platform built with Phoenix 1.8 and LiveView on the BEAM virtual machine. It is a port of the original Node.js/TypeScript application, rewritten in Elixir/OTP to gain the reliability, fault tolerance, and concurrency guarantees that are essential for managing long-running audio processing pipelines.

The core workflow: a user pastes a Spotify URL, the system fetches track metadata from the Spotify Web API, downloads the audio, separates it into individual stems (vocals, drums, bass, other) using Demucs, analyzes audio features (tempo, key, energy, spectral characteristics) using librosa, and displays all results in a real-time LiveView dashboard.

The system replaces the original Express.js + Redis + BullMQ + Socket.IO + React stack with a single OTP release. Phoenix LiveView handles real-time UI over a single WebSocket, Oban on PostgreSQL replaces Redis-backed job queues, and Erlang Ports provide process-isolated communication with Python for heavy audio computation.

---

## Quick Links

| Section | Pages |
|---------|-------|
| **Getting Started** | [[Handoff Guide]] |
| **Architecture** | See below |
| **Decisions** | See below |
| **Guardrails** | See below |

---

## Architecture

Detailed technical documentation of the system design and internals.

- [[System Overview]] -- High-level architecture, component map, data flow, technology justifications, and supervision tree
- [[Domain Model]] -- Ecto schemas, relationships, and field definitions
- [[Data Layer]] -- Repo configuration, migrations, query patterns, and PostgreSQL usage
- [[Functional Core]] -- Pure function modules, context boundaries, and business logic
- [[Boundaries]] -- Web layer, API controllers, LiveView, channels, and external service interfaces
- [[Lifecycle]] -- Track lifecycle from Spotify URL through download, processing, analysis, and display
- [[Workers]] -- Oban workers, queue configuration, retry policies, and GenServer port wrappers
- [[Integration Patterns]] -- Erlang Ports to Python, Spotify OAuth, PubSub broadcasting, and behaviour-based mocking

---

## Decisions

Architectural Decision Records documenting key technical choices.

- [[ADR 001 Framework Choice]] -- Why Phoenix 1.8 and LiveView over Express.js and React
- [[ADR 002 Python Integration]] -- Why Erlang Ports over NIFs or HTTP microservices
- [[ADR 003 Job Architecture]] -- Why Oban on PostgreSQL over Redis and BullMQ

---

## Guardrails

Standards, roles, and review criteria for contributors and AI agents.

- [[Always Do]] -- Required practices for all contributions
- [[Never Do]] -- Prohibited patterns and anti-patterns
- [[Code Review Checklist]] -- What to verify before merging
- [[Director Role]] -- Responsibilities and authority of the directing agent
- [[Implementor Role]] -- Responsibilities and constraints of the implementing agent

---

## Tech Stack

| Layer | Technology |
|-------|------------|
| Language | Elixir 1.15+ |
| Web Framework | Phoenix 1.8 |
| Real-Time UI | LiveView 1.1 |
| Database | PostgreSQL via Ecto 3.13 |
| Background Jobs | Oban 2.18 |
| HTTP Client | Req |
| Python Interop | Erlang Ports (GenServer wrappers) |
| Stem Separation | Demucs (Python) |
| Audio Analysis | librosa (Python) |
| CSS | Tailwind CSS v4 |
