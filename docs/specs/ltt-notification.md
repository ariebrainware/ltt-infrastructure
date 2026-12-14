# Spec: ltt-notification

## Purpose

Delivers notifications to users. It consumes notification jobs from `ltt-queue`, renders templates, and sends them through the right channel. It also stores notification history so users can see what they received.

## Status

**Decision pending.** The tech stack (Node.js, Go, or another option) is to be chosen in a dedicated discussion. Channels for v1 are also open. This spec covers requirements that apply to any stack.

## Scope

In scope:
- Consumers for notification jobs from `ltt-queue`.
- Channel adapters: in-app (stored for the UI), email, and push (v1 scope to be decided).
- Template management (versioned, per channel).
- User preferences (opt in or out per channel and per event type).
- Notification history API for `basis-data-ltt-fe`.

Out of scope:
- Chat message delivery (handled by `ltt-chat`).
- Sending SMS or WhatsApp unless added to scope later.

## Functional requirements

- FR-1: Consume a notification job, check the recipient's preferences, and skip disabled channels.
- FR-2: Render the template for the target channel with the job payload.
- FR-3: Send through the channel adapter and record the outcome (sent, failed, skipped).
- FR-4: Store in-app notifications and mark them read or unread.
- FR-5: Expose a gRPC API for listing a user's notifications and marking them read (see [grpc-contracts.md](grpc-contracts.md)).
- FR-6: Retry failed sends according to the `ltt-queue` retry policy; dead-lettered jobs are visible to operators.
- FR-7: Respect idempotency: a job delivered twice must not send a notification twice (job id stored with outcome).

## Non-functional requirements

- Delivery latency for in-app notifications under 5 s from event publish, at normal load.
- Provider credentials (email, push) come from environment configuration, never from code.
- Notification content must not include sensitive health details in push or email bodies. Templates should reference a notification, and the user opens the app to see the detail. This needs confirmation from the product owner.
- Logs must not contain message bodies.

## Data model (draft)

```
notifications
  id, user_id, type, title, body, channel, status, created_at, read_at, job_id

preferences
  user_id, channel, event_type, enabled

templates
  id, channel, event_type, version, subject, body, created_at
```

## Integration

- Input: `ltt-queue` queues `notification.email`, `notification.inapp`, and `notification.push` (see [ltt-queue.md](ltt-queue.md)).
- Output: gRPC API for `basis-data-ltt` and `ltt-chat` to create or query notifications when needed.
- Storage: its own database. The stack choice for the database is open (for example PostgreSQL or MongoDB), to be decided with the stack.

## Open questions

- Stack: Node.js, Go, or another option?
- Channels for v1: in-app only, or in-app plus email?
- Push provider (for example FCM) if push is in scope.
- Notification database: a separate database, or the same MongoDB as `ltt-chat-db`?
- Who approves template wording, especially anything touching health information?
