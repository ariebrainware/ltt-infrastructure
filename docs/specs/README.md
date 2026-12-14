# Specs: new LTT microservices

Specifications for the four planned microservices and the gRPC contract between them. Each spec lists requirements, technical design, and open questions. Items marked **Decision pending** are not settled and must be agreed before implementation starts.

| Spec | Service | Status |
|------|---------|--------|
| [ltt-chat-db.md](ltt-chat-db.md) | MongoDB store for chat, sessions, media paths | Draft, ready for review |
| [ltt-chat.md](ltt-chat.md) | Realtime chat service | Discussion (language pending) |
| [ltt-queue.md](ltt-queue.md) | RabbitMQ broker for chat and notifications | Draft, ready for review |
| [ltt-notification.md](ltt-notification.md) | Notification service | Discussion (stack pending) |
| [grpc-contracts.md](grpc-contracts.md) | gRPC conventions between services | Draft, ready for review |

## Shared context

- `basis-data-ltt` (Go) is the core API. It owns patient, therapist, treatment, and session data.
- `basis-data-ltt-fe` (Next.js) is the web frontend.
- `ltt-file-service` stores uploaded files. Chat media is referenced by path, not stored in chat-db.
- `basis-redis` is used for sessions and caching today.
