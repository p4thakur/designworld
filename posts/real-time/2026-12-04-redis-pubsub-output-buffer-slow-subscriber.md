---
date: 2026-12-04
company: Redis (Pub/Sub, client-output-buffer-limit, Streams)
topic: Redis Pub/Sub has no message store. PUBLISH walks the channel's subscriber dict and appends the message to each subscriber's client reply buffer, so the only place an undelivered message lives is that output buffer. Because subscribers receive pushed data they never asked for, Redis 2.6 added per-class output buffer limits; the shipped default is "client-output-buffer-limit pubsub 32mb 8mb 60" (hard 32MB = close immediately; soft 8MB held continuously for more than 60s = close). The client is freed asynchronously and its whole backlog is discarded. While a client is flagged CLIENT_CLOSE_ASAP nothing more is appended to it, yet PUBLISH still increments its receiver count. On reconnect there is no offset to resume from: at-most-once. Redis 5.0 added Streams (persisted log, consumer groups, acks) for the other trade-off.
category: real-time
post_type: confessional
opening_style: cold_fact
slug: redis-pubsub-output-buffer-slow-subscriber
---

## Sources

- Redis [`redis.conf`](https://github.com/redis/redis/blob/unstable/redis.conf) (unstable branch). Primary.
  - "The client output buffer limits can be used to force disconnection of clients that are not reading data from the server fast enough for some reason (a common reason is that a Pub/Sub client can't consume messages as fast as the publisher can produce them)."
  - "pubsub -> clients subscribed to at least one pubsub channel or pattern"
  - "A client is immediately disconnected once the hard limit is reached, or if the soft limit is reached and remains reached for the specified number of seconds (continuously)."
  - "By default normal clients are not limited because they don't receive data without asking (in a push way), but just after a request ... Instead there is a default limit for pubsub and replica clients, since subscribers and replicas receive data in a push fashion."
  - Defaults: `client-output-buffer-limit normal 0 0 0`, `replica 256mb 64mb 60`, `pubsub 32mb 8mb 60`.
- Redis [`src/config.c`](https://github.com/redis/redis/blob/unstable/src/config.c): `clientBufferLimitsDefaults` = `{1024*1024*32, 1024*1024*8, 60} /* pubsub */`. Primary.
- Redis [`src/networking.c`](https://github.com/redis/redis/blob/unstable/src/networking.c). Primary.
  - `checkClientOutputBufferLimits()`: on first crossing of the soft limit it records `obuf_soft_limit_reached_time = server.unixtime` and returns not-reached; it only trips when `elapsed > soft_limit_seconds`; the timer is reset to 0 whenever the buffer is back under the soft limit. Unauthenticated clients are capped at 1,024 bytes.
  - `closeClientOnOutputBufferLimitReached()`: calls `freeClientAsync(c)` and logs "Client %s scheduled to be closed ASAP for overcoming of output buffer limits."; increments `stat_client_outbuf_limit_disconnections` (exposed in INFO as `client_output_buffer_limit_disconnections`).
  - `_prepareClientToWrite()`: "If CLIENT_CLOSE_ASAP flag is set, we need not write anything." returns `C_ERR`.
  - The limit uses `getClientOutputBufferLogicalSize()`, which adds `reply_bytes_shared`, so bytes referenced rather than copied (newer copy-avoidance path) still count toward the limit.
- Redis [`src/pubsub.c`](https://github.com/redis/redis/blob/unstable/src/pubsub.c). Primary.
  - `pubsubPublishMessageInternal()`: iterates the channel's client dict, calls `addReplyPubsubMessage(c, channel, message, ...)` for each, then `receivers++` unconditionally; pattern subscribers are matched by iterating `server.pubsub_patterns` with `stringmatchlen`.
  - `addReplyPubsubMessage()` writes a 3-element array (`message`, channel, payload) into the client's ordinary reply buffer via `addReply`/`addReplyBulk`.
- Redis docs, [Pub/Sub, "Delivery semantics"](https://github.com/redis/docs/blob/main/content/develop/pubsub/_index.md): "Redis' Pub/Sub exhibits _at-most-once_ message delivery semantics ... If the subscriber is unable to handle the message (for example, due to an error or a network disconnect) the message is forever lost." Points to Streams for stronger guarantees. Primary.
- Redis docs, [PUBLISH](https://github.com/redis/docs/blob/main/content/commands/publish.md): `since: 2.0.0`; returns "the number of clients that the message was sent to." Primary.
- Release notes: [Redis 2.6 `00-RELEASENOTES`](https://github.com/redis/redis/blob/2.6/00-RELEASENOTES) "Clients max output buffer soft and hard limits. You can specifiy different limits for different classes of clients (normal,pubsub,slave)."; [Redis 5.0 `00-RELEASENOTES`](https://github.com/redis/redis/blob/5.0/00-RELEASENOTES) "The new Stream data type." Primary.

**Key primary-source detail:** In `pubsubPublishMessageInternal()`, `receivers++` runs after `addReplyPubsubMessage()` whether or not anything was appended. Once a subscriber has been flagged `CLIENT_CLOSE_ASAP` (between hitting the limit and actually being freed), `_prepareClientToWrite()` refuses every write, yet PUBLISH still counts it. The return value is "subscribers attempted", not "subscribers that will get it". Second detail: the soft limit is evaluated against `server.unixtime` and only trips when elapsed is strictly greater than 60, and the clock resets the moment the buffer dips under 8MB, so a subscriber that oscillates around 8MB can sit there indefinitely.

Derived/interpretive (the author's reading, not stated verbatim by a source): the diagram's two scenarios are arithmetic on the default limits, assuming 1KB payloads and ignoring per-message RESP framing (array header, "message" bulk, channel name): (A) a fully stalled subscriber at 1,000 msg/s fills ~1MB/s and hits the 32MB hard limit at ~33s, before the 60s soft window could ever matter, discarding ~32,800 messages; (B) a subscriber draining 900 of 1,000 msg/s grows ~100KB/s, crosses 8MB at ~82s and is closed at ~142s with ~14,200 messages in the buffer. "Doorbell vs mailbox" and "whose side Redis is on" are opinion.

---

## LinkedIn Post

Redis Pub/Sub has no queue. An undelivered message lives in exactly one place: the subscriber's output buffer. By default Redis lets that buffer reach 32MB, or sit above 8MB for over 60 seconds, and then hangs up.

PUBLISH shipped in Redis 2.0 and it was lovely. No logs to trim, no consumer groups, no acks. PUBLISH walks the channel's subscriber list and appends the message to each client's reply buffer, the same buffer that holds a GET response. If subscribers read fast, it feels like a message bus.

The trouble is the subscriber that doesn't. A GC pause, a slow handler, a congested link. A normal client can't fall behind Redis, because it only gets bytes after it asks for them. A subscriber gets bytes pushed whether it asked or not. Nothing pushes back on the publisher, so the backlog grows inside Redis's own memory.

Redis 2.6 answered with client-output-buffer-limit, and redis.conf still ships "pubsub 32mb 8mb 60". The soft timer starts the first time the buffer crosses 8MB and resets if it drops back under. Hit either limit and the client is scheduled to close. Everything in its buffer goes with it.

Two things in the source surprised me. First, once a client is marked for closing, Redis stops writing to it, but PUBLISH still counts it as a receiver. The return value means "subscribers I tried", not "subscribers who'll get it". Second, a reconnecting subscriber has no offset to resume from. Whatever was published in the gap is gone. The docs say it plainly: at-most-once, and an unhandled message "is forever lost."

The realization isn't that the limit is a bug. It's that the limit shows whose side Redis is on. Between protecting its own memory and protecting your message, it protects its memory. For a server holding everyone's data in RAM, that's the right call.

Redis 5.0 added Streams for the other call: messages kept in a log, consumer groups, explicit acks, and a reader that can come back and ask for what it missed.

Pub/Sub was never broken. It's a doorbell. A lot of us wired it up as a mailbox, and learned the difference the day a consumer paused for a minute.

#Redis #RealTime #DistributedSystems #SystemDesign

---

## Twitter Version

Redis Pub/Sub has no queue.

PUBLISH appends the message to each subscriber's reply buffer. That buffer is the only copy. Default cap: 32MB, or 8MB for more than 60s. Cross it and Redis drops the connection, and the backlog with it.

Stalled subscriber at 1,000 msg/s of 1KB? Gone in ~33s.

Fun detail from pubsub.c: a subscriber already marked for closing still counts in PUBLISH's return value.

No offsets, no replay. At-most-once by design.

Need a mailbox, not a doorbell? That's what Streams are for.
