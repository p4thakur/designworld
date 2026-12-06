---
date: 2026-12-06
company: Apache Kafka — KIP-101 (leader epoch replaces high-watermark truncation)
topic: Before Kafka 0.11, a broker becoming a follower truncated its log to its own high watermark (ReplicaManager.makeFollowers -> truncateTo(highWatermark)). Followers learn the HW one fetch late (followerHW = min(LEO, leaderHW) from the fetch response), so a follower that restarts in that gap deletes an acked message; if the leader then fails, the follower is elected cleanly from the ISR and the old leader truncates on OffsetOutOfRange, losing the acked message on every replica. KIP-101 (0.11) stamps every batch with a 4-byte PartitionLeaderEpoch, keeps a leader-epoch-checkpoint file of (epoch, startOffset), and has followers ask OffsetsForLeaderEpoch and truncate to the leader's end offset for their latest epoch. Fallback to HW remains for undefined offsets and IBP < 0.11.0-IV2; KIP-279 (2.0) fixed remaining divergence after fast leader failovers.
category: messaging
post_type: narrative
opening_style: mid_scene
slug: kafka-kip101-high-watermark-truncation-leader-epoch
---

## Sources

- Kafka 0.10.2 [`core/src/main/scala/kafka/server/ReplicaManager.scala`](https://github.com/apache/kafka/blob/0.10.2/core/src/main/scala/kafka/server/ReplicaManager.scala) (`makeFollowers`, line ~854). Primary. `logManager.truncateTo(partitionsToMakeFollower.map { partition => (partition.topicPartition, partition.getOrCreateReplica().highWatermark.messageOffset) }.toMap)`. This call is gone from the 0.11.0 `ReplicaManager.scala`.
- Kafka 0.10.2 [`core/src/main/scala/kafka/server/ReplicaFetcherThread.scala`](https://github.com/apache/kafka/blob/0.10.2/core/src/main/scala/kafka/server/ReplicaFetcherThread.scala). Primary.
  - `processPartitionData`: `val followerHighWatermark = replica.logEndOffset.messageOffset.min(partitionData.highWatermark)`. The follower's HW comes from the leader's HW in the fetch response.
  - `handleOffsetOutOfRange`: if the leader's end offset is below the follower's LEO, "truncate the current follower's log to the current leader's end offset and continue fetching. There is a potential for a mismatch between the logs of the two replicas here. We don't fix this mismatch as of now." (If unclean election is disabled for the topic, the broker instead logs fatal and `System.exit(1)`.)
- Kafka 0.11.0 [`ReplicaFetcherThread.scala`](https://github.com/apache/kafka/blob/0.11.0/core/src/main/scala/kafka/server/ReplicaFetcherThread.scala). Primary. `maybeTruncate`: truncation offset = HW if the leader returns `UNDEFINED_EPOCH_OFFSET`; follower LEO if leader end offset >= follower LEO; otherwise the leader's end offset. `shouldSendLeaderEpochRequest = interBrokerProtocolVersion >= KAFKA_0_11_0_IV2`; otherwise it fakes an undefined response "so that we can fall back to truncating using high watermark".
- Kafka 0.11.0 [`server/epoch/LeaderEpochFileCache.scala`](https://github.com/apache/kafka/blob/0.11.0/core/src/main/scala/kafka/server/epoch/LeaderEpochFileCache.scala). Primary. Cache of (LeaderEpoch => first offset in that epoch); `endOffsetFor(epoch)` = start offset of the next larger epoch, or LEO if it is the latest epoch. Persisted by [`LeaderEpochCheckpointFile.scala`](https://github.com/apache/kafka/blob/0.11.0/core/src/main/scala/kafka/server/checkpoints/LeaderEpochCheckpointFile.scala) to a file named `leader-epoch-checkpoint`.
- Kafka 0.11.0 [`DefaultRecordBatch.java`](https://github.com/apache/kafka/blob/0.11.0/clients/src/main/java/org/apache/kafka/common/record/DefaultRecordBatch.java). Primary. Batch header: `PartitionLeaderEpoch => Int32`, before `Magic` and `CRC`.
- Kafka [0.11.0 upgrade notes](https://github.com/apache/kafka/blob/0.11.0/docs/upgrade.html): the new message format supports "improved replication fault tolerance (see KIP-101)". [2.0 upgrade notes](https://github.com/apache/kafka/blob/2.0/docs/upgrade.html): "KIP-279: Fix log divergence between leader and follower after fast leader fail over". Primary.
- KIP-101 wiki page: https://cwiki.apache.org/confluence/display/KAFKA/KIP-101+-+Alter+Replication+Protocol+to+use+Leader+Epoch+rather+than+High+Watermark+for+Truncation (not reachable from this run's network; all claims above were checked against the source code instead).

**Key primary-source detail:** In 0.10.2, `makeFollowers` truncates every new follower to its own high watermark, and that HW is `min(LEO, leaderHW)` copied from the previous fetch response, so it is always at least one fetch round behind the leader's. The 0.11 fetcher keeps the HW path as a fallback whenever the leader returns `UNDEFINED_EPOCH_OFFSET` or the inter-broker protocol is below 0.11.0-IV2.

Derived/interpretive (the author's reading, not stated verbatim by a source): the step-by-step two-broker scenario with offsets 1 and 2 is a walkthrough constructed from the code paths above (it matches the data-loss scenario KIP-101 was written for, but the KIP page itself could not be fetched in this run); "seconds later" is illustrative; the Raft comparison and the closing line are opinion.

## LinkedIn Post

The producer got its ack. Two replicas had the message. Then a follower restarted, and seconds later the message existed on neither broker.

This wasn't a misconfiguration. Before Kafka 0.11, it was the replication protocol doing exactly what it was written to do.

Every Kafka partition has a high watermark (HW): the offset up to which all in-sync replicas hold the data. It's how the leader decides a write is committed. Followers learn it secondhand, in the response to their next fetch, and set their own copy to min(their log end, the leader's HW).

That "next fetch" is the whole story.

Follower B fetches message m at offset 1. Leader A only learns that B has it when B's following fetch asks for offset 2. Now A moves its HW to 2 and acks the producer. B's HW still says 1. It will hear about 2 in the reply.

B restarts inside that gap. In 0.10.x, a broker becoming a follower ran truncateTo(highWatermark) on its log. B's HW says 1, so B deletes m, its own perfectly good copy.

Then A dies. B is still in the ISR, so it's elected leader cleanly, with a log that ends at offset 1. A comes back as a follower, asks for offset 2, gets OffsetOutOfRange and truncates to the new leader's end. The acked message is gone from both. No unclean election anywhere.

The HW wasn't wrong. It was the wrong question to ask after a restart. "What was committed?" has a lagging, secondhand answer. A recovering replica needs something else: "where does my log stop agreeing with the leader's?"

KIP-101 (Kafka 0.11) answers that one. Every record batch now carries a 4-byte PartitionLeaderEpoch in its header, and each replica keeps a leader-epoch-checkpoint file mapping each epoch to the first offset written in it. A recovering follower sends OffsetsForLeaderEpoch with its latest epoch. The leader replies with where that epoch ends in its own log, and the follower truncates there, not at its HW. Replay the story: A answers "epoch 0 runs to offset 2", and B keeps m.

The old path is still in the code. If the leader returns an undefined offset, or inter.broker.protocol.version is below 0.11.0-IV2, the follower falls back to truncating at the HW. And KIP-279 in 2.0 still had to fix logs that diverged after fast back-to-back leader failovers.

Raft put a term on every log entry from day one. Kafka added it once it learned what a log without one forgets.

#Kafka #DistributedSystems #Replication #SystemDesign

## Twitter Version

1/ Kafka, pre-0.11: the producer gets its ack, two replicas have the message, and a few seconds later neither does. No unclean election. No misconfig.

2/ Followers learn the high watermark one fetch late. Leader A acks m at offset 1 once follower B's next fetch asks for offset 2. B's own HW still says 1.

3/ B restarts in that gap. In 0.10.x, becoming a follower meant truncateTo(highWatermark). B deletes its good copy of m.

4/ A dies. B is in the ISR, so it's a clean election. A returns, hits OffsetOutOfRange, truncates to B's end. The acked write is gone everywhere.

5/ KIP-101 (0.11): every batch carries a 4-byte PartitionLeaderEpoch. Followers ask the leader "where did my epoch end?" (OffsetsForLeaderEpoch) and truncate there, not at the HW.

6/ The HW answers "what's committed?". A recovering replica needs "where do our logs stop agreeing?". Different question, different number.
