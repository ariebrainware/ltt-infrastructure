# LTT Backlog

Feature backlog for the LTT integrated system. Items are grouped by service. Status values: `Todo`, `Discussion` (decision needed first), `In progress`, `Done`.

## Planned new microservices

Detailed specs for each item live in [`docs/specs/`](docs/specs/README.md).

### 1. ltt-chat-db (MongoDB)
Status: Todo

- Stand up a MongoDB-based datastore for chat data.
- Collections to cover: chat threads/messages, sessions, media paths (references to files stored by `ltt-file-service`), and related metadata.
- Integrate with `basis-data-ltt` (Go API backend) and `basis-data-ltt-db` (core DB deployment scripts).
- Add a Dockerfile and compose entry in the root `docker-compose.yml`, following the pattern of `basis-data-ltt-db/`.

### 2. ltt-chat (chat service)
Status: Discussion

- Choose the implementation language first: **Node.js vs Go**. Decision to be made in a dedicated discussion before any scaffolding.
- Evaluation points for the discussion:
  - Team familiarity and existing code (`basis-data-ltt` is Go; `basis-data-ltt-fe` is Next.js).
  - Realtime connection handling (WebSocket/SSE) and concurrency needs.
  - gRPC support and library maturity for both options.
  - Operational footprint (container image size, memory use per connection).
- Must connect to `ltt-chat-db` and expose gRPC to other new services.

### 3. ltt-notification (notification service)
Status: Discussion

- Handles user notifications and consumes events from `ltt-queue`.
- Tech stack to be decided in a dedicated discussion. Candidates to compare: Node.js, Go.
- Channels to scope during the discussion (for example in-app, email, push). Not yet decided.
- Integrates with `ltt-queue` (RabbitMQ) and exposes gRPC to other new services.

### 4. ltt-queue (RabbitMQ)
Status: Todo

- Deploy RabbitMQ as the message broker for the LTT stack.
- Phase 1: queues for chat messages (if needed) and notifications.
- Phase 2 (later): event-driven features. Define event names, payload schema, and ownership per event before adding producers or consumers.
- Add a Dockerfile/compose entry and management UI access for local development.

### 5. gRPC between new microservices
Status: Todo

- Define `.proto` contracts in a shared location (decision needed: a dedicated `ltt-proto` repo or a `proto/` folder in this repo).
- Services in scope: `ltt-chat`, `ltt-chat-db` (access layer if one is needed), `ltt-notification`, `ltt-queue` consumers/producers.
- Set up code generation for each target language and a versioning policy for contracts.

## Core services

### basis-data-ltt (Go backend)
Status: Todo

- Add integration points for chat data via `ltt-chat-db` and gRPC clients for the new services.
- Document new endpoints in `basis-data-ltt/API_OVERVIEW.md` as they are added.

### basis-data-ltt-fe (Next.js frontend)
Status: Todo

- Chat UI and realtime updates once `ltt-chat` is in place.
- Notification UI (list, read/unread state) once `ltt-notification` is in place.

## Open decisions

| # | Topic | Options | Status |
|---|-------|---------|--------|
| 1 | Language for `ltt-chat` | Node.js, Go | Discussion |
| 2 | Tech stack for `ltt-notification` | Node.js, Go, other | Discussion |
| 3 | Where `.proto` contracts live | Separate repo, or `proto/` in this repo | Open |
| 4 | Notification channels in scope for v1 | In-app, email, push | Open |
