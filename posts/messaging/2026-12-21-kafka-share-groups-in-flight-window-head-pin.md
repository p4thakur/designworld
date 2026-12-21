---
date: 2026-12-21
company: Apache Kafka (share groups, KIP-932 "Queues for Kafka")
topic: Share groups let more consumers than partitions read one topic. Each fetch acquires records under a 30s acquisition lock; consumers ACCEPT / RELEASE / REJECT / RENEW; delivery count limit 5, then archived (DLQ in 4.4). Broker tracks state in a window from the Share-Partition Start Offset to the end offset, stored per batch in a skip-list keyed by first offset, exploded to per-offset state only when acks diverge; persisted to __share_group_state (snapshot every 500 updates). group.share.partition.max.record.locks (default 2,000) is computed as endOffset - startOffset + 1, so it caps window width, not lock count. The start offset only advances over a contiguous run of ACKNOWLEDGED/ARCHIVED records, so one poison record pins the head for up to 5 x 30s = 150s and the partition stops handing out new records once the window is 2,000 wide.
category: messaging
post_type: structured
opening_style: shared_pain_point
slug: kafka-share-groups-in-flight-window-head-pin
---

## Sources

- Apache Kafka docs, design section "The Share Consumer", [raw](https://raw.githubusercontent.com/apache/kafka/trunk/docs/design/design.md). Primary. "The number of consumers in a share group can exceed the number of partitions in a topic." "By default, the lock duration is 30 seconds... `share.record.lock.duration.ms`." The five ways to handle a record (acknowledge, release, reject, renew, do nothing). The record lock limit is `group.share.partition.max.record.locks`, and once it is reached "fetching operations will temporarily yield no further records".
- Apache Kafka upgrade notes, [raw](https://raw.githubusercontent.com/apache/kafka/trunk/docs/getting-started/upgrade.md). Primary. 4.1 shipped a preview. "Queues for Kafka (KIP-932) is production-ready in Apache Kafka 4.2." "Use share groups in cases where records are processed one at a time, rather than as part of an ordered stream." 4.4: share group DLQ (KIP-1191) for records "released (beyond max delivery count) or rejected". `__share_group_state` internal topic, 3 replicas by default.
- `ShareGroupConfig.java`, [raw](https://raw.githubusercontent.com/apache/kafka/trunk/group-coordinator/src/main/java/org/apache/kafka/coordinator/group/modern/share/ShareGroupConfig.java). Primary. Defaults: partition max record locks 2,000 (group-level max 4,000, min 100), delivery count limit 5 (max 10, min 2), record lock duration 30,000 ms (group-level min 15,000, max 60,000).
- `SharePartition.java`, [raw](https://raw.githubusercontent.com/apache/kafka/trunk/core/src/main/java/kafka/server/share/SharePartition.java). Primary. `cachedState` is a `NavigableMap<Long, InFlightBatch>` that "holds data against the first offset of the in-flight batch". `numInFlightRecords()` returns `endOffset - startOffset + 1`; `canAcquireRecords()` compares that against `maxInFlightRecords()`. `canMoveStartOffset()` requires the record at the start offset to be in a terminal state (ACKNOWLEDGED or ARCHIVED). ACK type map: ACCEPT -> ACKNOWLEDGED, RELEASE -> AVAILABLE, REJECT -> ARCHIVED.
- `InFlightBatch.java`, [raw](https://raw.githubusercontent.com/apache/kafka/trunk/server/src/main/java/org/apache/kafka/server/share/fetch/InFlightBatch.java). Primary. The per-offset state map "is only required when the state of the offsets within same batch are different"; `maybeInitializeOffsetStateUpdate` converts batch state into a `ConcurrentSkipListMap` of per-offset states.
- `InFlightState.java`, [raw](https://raw.githubusercontent.com/apache/kafka/trunk/server/src/main/java/org/apache/kafka/server/share/fetch/InFlightState.java). Primary. Going back to AVAILABLE once `deliveryCount >= maxDeliveryCount` turns into ARCHIVED (or ARCHIVING when DLQ is enabled).
- `ShareCoordinatorConfig.java`, [raw](https://raw.githubusercontent.com/apache/kafka/trunk/share-coordinator/src/main/java/org/apache/kafka/coordinator/share/ShareCoordinatorConfig.java). Primary. `share.coordinator.snapshot.update.records.per.snapshot` default 500; state topic 50 partitions.

**Key primary-source detail:** the "record lock" limit is not a lock count. In `SharePartition.numInFlightRecords()` it is `endOffset - startOffset + 1`, the width of the window. Combined with `canMoveStartOffset()` (the head only moves over terminal records), one unfinished record at the head caps the partition even when every record behind it is acknowledged. The docs describe it as a limit on "records... acquired", which doesn't make this clear.

Derived/interpretive (author's): 150s = 5 deliveries x 30s lock, assuming each attempt runs to lock expiry, renew isn't used, and release backoff is off (its default). "About 13 per second" = 2,000 / 150. "The ceiling moved" framing is the author's. Defaults are read from current trunk; earlier releases may differ, and no claim is made about what they were. cwiki.apache.org (KIP text) was not reachable from this session; the KIP is cited only through the in-repo docs.

## LinkedIn Post

Every Kafka team hits the same wall: a consumer group can't use more consumers than the topic has partitions. Consumer #13 on a 12-partition topic just sits idle.

For years the fix was "add partitions" or "run RabbitMQ next to it." Kafka 4.2 made a different one production-ready: share groups (KIP-932, "Queues for Kafka").

The model: many consumers read the same partition. A fetch acquires records under a time-limited lock, 30 seconds by default. The consumer accepts, releases, rejects or renews each record. If it does nothing, the lock expires and the record goes back. Every delivery is counted, and after 5 attempts the record is archived (or, since 4.4, sent to a DLQ).

The interesting part is how the broker tracks per-record state without a per-record table. It keeps a window from the Share-Partition Start Offset to the last offset it has fetched. Inside that window, state lives per batch in a skip-list keyed by the batch's first offset. A batch only gets split into per-offset entries when acks inside it disagree. Everything below the start offset is done by definition. Durable state goes to an internal topic, __share_group_state, with a snapshot every 500 updates.

Now the detail that's easy to miss. group.share.partition.max.record.locks (default 2,000) reads like "how many records can be locked at once." In the code it's endOffset − startOffset + 1. It limits the window's width, not the number of locks.

The start offset only moves past a contiguous run of accepted or archived records. So one record that keeps crashing its consumer holds the head for 5 deliveries × 30s = 150 seconds. The 1,999 records behind it can all be acknowledged and the window still fills. Once it's 2,000 offsets wide, that partition stops handing out new records. Over those 150 seconds it can deliver roughly 2,000 records, about 13 per second, no matter how many consumers are waiting.

So the partition ceiling didn't disappear. It moved. Throughput per partition is now window width divided by how long your slowest record takes to resolve, not consumer count.

Kafka's own docs are clear about the fit: share groups are for cases "where records are processed one at a time, rather than as part of an ordered stream." For job and task queues, that's a real queue inside Kafka. Size the lock duration and delivery limit for your worst record, not your average one.

#ApacheKafka #DistributedSystems #Messaging #SystemDesign

## Twitter Version

1/ Kafka's oldest limit: a consumer group can't use more consumers than partitions. Share groups (KIP-932, production-ready in 4.2) remove it. Many consumers, one partition, per-record acks.

2/ Mechanics: records are acquired under a 30s lock. Accept, release, reject, renew, or let it expire. 5 delivery attempts, then archived (DLQ since 4.4).

3/ The broker doesn't keep a per-record table. It keeps a window [start offset, end offset], with state per batch in a skip-list, split per offset only when acks disagree.

4/ The catch: max.record.locks = 2,000 is endOffset − startOffset + 1. It's window width, not lock count. The start offset only moves over a contiguous done prefix.

5/ One poison record at the head: 5 × 30s = 150s pinned. Everything behind it acked, window full, partition stalls at ~13 records/s.

6/ The partition ceiling didn't go away. It became "window ÷ slowest record." Tune for your worst message, not your average one.
