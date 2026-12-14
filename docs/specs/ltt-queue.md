# Spec: ltt-queue

## Purpose

RabbitMQ message broker for the LTT stack. Phase 1 carries chat fan-out work (if needed) and notification jobs. Phase 2 adds event-driven features across services.

## Scope

In scope:
- Deploy RabbitMQ with a management UI for local and staging environments.
- Exchanges, queues, and bindings for notifications and optional chat work.
- Dead-letter handling and retry policy.
- Event naming and schema conventions for later phases.

Out of scope:
- Storing business data in the broker.
- Replacing the chat transport (WebSocket in `ltt-chat`).

## Topology (Phase 1 draft)

```
exchange: ltt.notifications (direct)
  queue: notification.email      routing key: email
  queue: notification.inapp      routing key: inapp
  queue: notification.push       routing key: push      (optional)

exchange: ltt.chat (topic)       (optional, only if fan-out is needed)
  queue: chat.fanout             routing key: chat.message.*

dead-letter exchange: ltt.dlx
  queue: *.dlq                   one per work queue
```

## Functional requirements

- FR-1: Publish a notification job with recipient, channel, template id, and payload.
- FR-2: Consumers acknowledge only after successful processing.
- FR-3: Failed messages retry a bounded number of times with backoff, then move to the dead-letter queue.
- FR-4: Persistent messages and durable queues for notification jobs.
- FR-5: Event envelope convention for Phase 2: `event_id`, `event_type`, `occurred_at`, `source`, `version`, `data`.
- FR-6: Management UI is reachable only from the internal network in non-local environments.

## Non-functional requirements

- No message loss for notification jobs once published with confirms enabled.
- Queue depth and consumer count exposed to monitoring.
- Credentials per service (separate users with minimal permissions), not a shared admin account.
- Broker is not exposed publicly.

## Deployment

- Add a `ltt-queue/` folder with a Dockerfile or the official image, and a definitions file (`definitions.json`) that declares the exchanges, queues, and bindings.
- Add the service to the root `docker-compose.yml` with a volume for persistence.

## Open questions

- Do we need chat fan-out through RabbitMQ at all, or is `basis-redis` pub/sub enough for Phase 1?
- Retry count and backoff values.
- Who owns the event schema registry for Phase 2?
