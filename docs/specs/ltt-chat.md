# Spec: ltt-chat

## Purpose

Realtime chat service between patients and therapists. It accepts client connections, delivers messages in order, stores them through `ltt-chat-db`, and publishes events to `ltt-queue` for notifications.

## Status

**Decision pending.** The implementation language (Node.js or Go) is to be chosen in a dedicated discussion. This spec covers requirements that apply to either option. Language-specific design choices are listed at the end.

## Scope

In scope:
- Realtime transport to web clients (WebSocket, with SSE as a fallback if needed).
- Thread join and leave, presence, and typing indicators.
- Message send with acknowledgement, delivery, and read receipts.
- Session resume after reconnect (replay of missed messages).
- gRPC client to `ltt-chat-db` for persistence, and to `ltt-notification` or `ltt-queue` for events.

Out of scope:
- Video or voice calls.
- Push notifications to mobile devices (handled by `ltt-notification`).

## Functional requirements

- FR-1: Authenticate each connection using the existing session token from `basis-data-ltt`. Reject unauthenticated connections.
- FR-2: Allow a user to join only threads they participate in.
- FR-3: Accept a message, persist it, acknowledge the sender with the stored id, and fan out to online participants.
- FR-4: Deliver messages in order per thread.
- FR-5: On reconnect, replay messages after the client's last acknowledged id.
- FR-6: Send delivery and read receipts.
- FR-7: Publish a `message.created` event to `ltt-queue` for each stored message.
- FR-8: Report presence (online, offline) for participants of a thread.

## Non-functional requirements

- Support a target number of concurrent connections to be set during discussion (sizing needed).
- Message send-to-ack latency under 200 ms at p95, excluding client network time.
- Horizontal scaling: any instance can serve any connection. Cross-instance fan-out goes through `ltt-queue` or a pub/sub channel, to be decided.
- Structured logs with a correlation id per message.
- Health endpoint for container orchestration.

## Interfaces

- Client protocol: WebSocket, JSON frames with `type`, `thread_id`, `client_msg_id`, and `payload`.
- Internal: gRPC calls to `ltt-chat-db` (see [grpc-contracts.md](grpc-contracts.md)).

## Language decision inputs

Points to weigh in the discussion, without a recommendation yet:

- Existing team experience: the core backend is Go, and the frontend is Next.js.
- Realtime libraries and maturity: both options have WebSocket and gRPC libraries, so compare their operational track record.
- Concurrency model and memory cost per connection under expected load.
- Build, test, and deployment consistency with the other services.
- Hiring and maintenance for the chosen stack.

## Open questions

- Which language?
- WebSocket only, or SSE as a fallback for restrictive networks?
- Cross-instance fan-out: Redis pub/sub (already in the stack via `basis-redis`) or RabbitMQ via `ltt-queue`?
- Maximum message size and attachment handling (media is by reference only).
