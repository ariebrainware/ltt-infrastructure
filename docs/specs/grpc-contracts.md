# Spec: gRPC contracts between LTT microservices

## Purpose

Defines how the new microservices call each other over gRPC: where the contracts live, how they are versioned, and what each service exposes. It applies to `ltt-chat`, `ltt-chat-db` (if it has a service layer), `ltt-notification`, and consumers and producers on `ltt-queue`. It also covers `basis-data-ltt` when it calls chat data.

## Contract location

**Decision pending.** Options:
- A separate `ltt-proto` repository, versioned with tags.
- A `proto/` folder in `ltt-infrastructure`, versioned with the stack.

Recommendation for discussion: a `proto/` folder first, split out later if more teams need it. This is a suggestion only.

## Conventions

- Package names: `ltt.<service>.v1` (for example `ltt.notification.v1`).
- One `.proto` file per service. Shared types go in `ltt.common.v1`.
- Breaking changes create a new version (`v2`). Additive changes are allowed within a version.
- Field numbers are never reused.
- Every RPC takes a request message and returns a response message. No bare scalar parameters.
- Errors use standard gRPC status codes. Include a machine-readable reason in the status details.
- Timestamps use `google.protobuf.Timestamp`. IDs are strings.
- Deadlines are required on client calls. Services set a default deadline if the caller does not.

## Authentication

- Service-to-service calls use mutual TLS in non-local environments, or a shared token in local development (to be decided).
- The calling service identity is checked on each RPC.
- End-user identity is passed as metadata, verified by the service that owns the data.

## Planned services and RPCs (draft)

`ltt.chat.v1` (exposed by `ltt-chat` to internal callers)
- `GetThreadSummary`
- `ListThreadsForUser`

`ltt.chatdb.v1` (only if a service layer is added in front of MongoDB)
- `CreateThread`, `AppendMessage`, `ListMessages`, `UpdateReceipts`, `CreateSession`, `EndSession`

`ltt.notification.v1` (exposed by `ltt-notification`)
- `ListNotifications`
- `MarkNotificationRead`
- `CreateNotification` (for internal callers that skip the queue; use sparingly)

## Code generation

- Generate code from the `.proto` files with `buf` (preferred) or `protoc`, for each target language.
- Commit generated code or generate in CI. Pick one approach and apply it to all services.

## Open questions

- Where do the `.proto` files live? (see Contract location)
- mTLS or shared token for local development?
- Does `ltt-chat-db` need its own gRPC service, or is direct driver access from `ltt-chat` enough?
- Which language is used for code generation tooling once `ltt-chat` and `ltt-notification` stacks are chosen?
