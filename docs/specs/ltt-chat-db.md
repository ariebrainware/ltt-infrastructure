# Spec: ltt-chat-db

## Purpose

MongoDB-backed data store for chat threads, messages, chat sessions, and references to media files. It is the persistence layer for `ltt-chat`, and it is read and written by `basis-data-ltt` where core data must be linked to chat.

## Scope

In scope:
- Chat threads (one-to-one and group conversations between patients and therapists).
- Messages, with delivery and read state.
- Chat session records (connection or presence metadata needed for resume).
- Media references (path or object key pointing at `ltt-file-service`, plus MIME type, size, and owner).

Out of scope:
- Storing binary media. Files stay in `ltt-file-service`.
- Patient, therapist, and treatment master data. These stay in the core database managed by `basis-data-ltt-db`.

## Functional requirements

- FR-1: Create and list threads for a given participant pair.
- FR-2: Append a message to a thread and return its id and timestamp.
- FR-3: List messages in a thread with cursor pagination, newest first.
- FR-4: Mark messages as delivered and read per participant.
- FR-5: Create, update, and expire chat session records.
- FR-6: Attach a media reference to a message. A reference must include the file path, MIME type, size, and uploader id.
- FR-7: Enforce that only participants of a thread can read or write its messages (enforced by the calling service, verified against the thread record).

## Non-functional requirements

- Message writes complete within 50 ms at p95 under expected load (to be confirmed against load targets).
- Indexes on `thread_id + created_at` for message listing, and on `participant_ids` for thread lookup.
- Retention policy for messages is open (see open questions).
- Backups: daily snapshot, plus point-in-time recovery if the hosting tier supports it.

## Data model (draft)

```
threads
  _id, participant_ids[], type (direct|group), created_at, last_message_at

messages
  _id, thread_id, sender_id, body, media_refs[], created_at,
  delivered_to[], read_by[]

sessions
  _id, user_id, connection_id, status, started_at, expires_at

media_refs (embedded in messages.media_refs)
  path, mime_type, size_bytes, uploaded_by, uploaded_at
```

## Integration

- `ltt-chat` is the primary writer and reader. It talks to this service through its own data access layer, not directly from the browser.
- `basis-data-ltt` links chat threads to core records by storing ids only (for example `therapist_id`, `patient_id`). It does not copy patient data into MongoDB.
- Access from other services is through gRPC (see [grpc-contracts.md](grpc-contracts.md)) rather than shared database credentials.

## Deployment

- MongoDB runs as a container in the root `docker-compose.yml`, with a volume for data and credentials from `.env`.
- Add a `ltt-chat-db/` folder in this repo with a Dockerfile and init script for indexes and schema validation.

## Open questions

- Message retention: keep forever, or expire after N months?
- Single MongoDB instance shared by `ltt-chat` only, or separate databases per service?
- Does `ltt-chat-db` need a gRPC front of its own, or is direct driver access from `ltt-chat` enough? Current assumption: `ltt-chat` uses the driver directly, and `basis-data-ltt` uses gRPC to reach chat data.
- Expected message volume per day, to size indexes and the replica set.
