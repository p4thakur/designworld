---
date: 2026-12-18
company: Redis / Valkey (full-sync replication, rdb channel / dual-channel)
topic: In classic Redis full sync, the primary holds new writes in the replica's output buffer until RDB delivery completes; the default client-output-buffer-limit replica 256mb 64mb 60 disconnects the replica, PSYNC then misses the 1MB backlog, and the replica re-forks into the same failure (full-sync loop). Valkey 8.0 (dual-channel, #60) and Redis 8.0 (rdb channel, #13732) open a second connection so the forked child streams RDB directly while the main channel, attached to the backlog before the fork, carries live writes that the replica buffers locally. The buffer moved rather than vanished: replica-full-sync-buffer-limit 0 inherits the 256MB hard limit, after which the primary accumulates again. Redis enables it by default as a hidden config; Valkey ships it off, with a 10MB backlog default; Valkey 8.0.14 (Dec 2026) still fixes a dual-channel dead-link case.
category: caching
post_type: narrative
opening_style: mid_scene
slug: redis-full-sync-loop-rdb-channel-replica-buffer
---

## Sources

- Redis `redis.conf` (unstable), [raw](https://raw.githubusercontent.com/redis/redis/unstable/redis.conf). Primary. `client-output-buffer-limit replica 256mb 64mb 60`; "A client is immediately disconnected once the hard limit is reached, or if the soft limit is reached and remains reached for the specified number of seconds (continuously)." `# repl-backlog-size 1mb`. `replica-full-sync-buffer-limit 0`: "This approach shifts the responsibility of buffering the replication stream to the replica during the fullsync process... When the replica reaches this limit, it will stop accumulating further data. At this point, additional data accumulation may occur on the master side... A value of 0 means replica inherits hard limit of 'client-output-buffer-limit <replica>'". `repl-diskless-sync yes` is the default.
- Redis `src/replication.c` (unstable), [raw](https://raw.githubusercontent.com/redis/redis/unstable/src/replication.c), block comment "Rdb channel for full sync". Primary. "incoming write commands are kept in a replication buffer in order to be sent to the replica once RDB delivery is completed... once a replica connection accumulates replication data which is larger than output buffer limits, master will kill replica connection." "Prior to forking, master attaches the replica's main channel to the replication backlog to deliver replication stream starting at the snapshot end offset." "Before this change, due to TLS connection restriction, the bgsave process was writing RDB bytes to a pipe and the main process was forwarding it to the replica."
- Redis `src/config.c` (unstable), [raw](https://raw.githubusercontent.com/redis/redis/unstable/src/config.c). Primary. `createBoolConfig("repl-rdb-channel", NULL, MODIFIABLE_CONFIG | HIDDEN_CONFIG, server.repl_rdb_channel, 1, ...)` (on by default, hidden). `repl-backlog-size` default `1024*1024`.
- Redis 8.0 release notes, [raw](https://raw.githubusercontent.com/redis/redis/8.0/00-RELEASENOTES). Primary. 8.0-M03: "#13732 New replication mechanism"; 8.0-M03 config: "`replica-full-sync-buffer-limit` - maximum size of accumulated replication stream data on the replica side"; "#13895 RDB Channel replication - replica is online after BGSAVE is done".
- Valkey `valkey.conf` and `src/config.c` (unstable), [conf](https://raw.githubusercontent.com/valkey-io/valkey/unstable/valkey.conf), [config.c](https://raw.githubusercontent.com/valkey-io/valkey/unstable/src/config.c). Primary. `dual-channel-replication-enabled no`; "it shifts the burden of storing the replication buffer to the replica"; requires `repl-diskless-sync`; replica-side buffer "limited by the hard limit of the replica client output buffer on the replica side". `repl-backlog-size` default `10 * 1024 * 1024`.
- Valkey 8.0 release notes, [raw](https://raw.githubusercontent.com/valkey-io/valkey/8.0/00-RELEASENOTES). Primary. 8.0.0 RC1 (1 Aug 2024): "Introduce dual channel for more efficient full sync replication. (#60)". 8.0.14 (9 Dec 2026): "Fix dual-channel replication so a replica aborts and resyncs when the primary link breaks while it applies its local buffer, instead of reporting a successful sync on a dead link (#5417)".

**Key primary-source detail:** the TLS pipe hop. Before the rdb channel, the bgsave child couldn't write to a TLS socket itself, so it wrote RDB bytes into a pipe and the primary's main thread forwarded them. Only stated in the `replication.c` comment. Also only in source: the main channel is attached to the backlog *before* the fork, and Redis ships the feature as a hidden, default-on config.

Derived/interpretive (author's): 256MB / 5 MB/s ≈ 51 s is illustrative arithmetic, not a measured incident. "Raise the limits and hope" as the usual workaround is the author's characterization. GitHub API (PR bodies for redis#13732 and valkey#60) was not reachable from this session; claims rely on code comments, configs and release notes instead.

## LinkedIn Post

The replica asked for a full sync. The primary forked, started streaming the snapshot, and about a minute later dropped the connection. The replica reconnected and asked for a full sync again. Then again.

Nothing was down. Redis was doing what it was designed to do.

During a classic full sync, the primary can't send new writes until the RDB delivery finishes, so it holds them in that replica's output buffer. The default cap is in redis.conf: client-output-buffer-limit replica 256mb 64mb 60. Hit 256MB, or stay above 64MB for 60 seconds, and the replica gets disconnected.

At 5 MB/s of writes, 256MB fills in about 51 seconds. If the snapshot takes longer than that to deliver, the sync fails. The replica reconnects and tries PSYNC, but the offset it needs fell out of a 1MB backlog long ago. So it starts another full sync, with a fresh fork, under the same write rate. Each attempt fails for the same reason the last one did.

The usual fix was to raise the limits and hope. That only moved the problem around. Every byte of headroom was RAM on the primary, the one machine you least want under memory pressure.

Valkey 8.0 (2024) and Redis 8.0 (2025) shipped the same structural fix under different names: dual-channel replication in Valkey, rdb channel in Redis. The replica opens a second connection. The forked child streams the RDB straight down that one. Before forking, the primary attaches the replica's main connection to the replication backlog, so live writes flow down it in parallel. The replica buffers them locally and applies them once the load finishes.

There's a detail in Redis's replication.c that I didn't expect. Before this change, because of TLS, the bgsave child wrote RDB bytes into a pipe and the main process forwarded them to the socket. The new channel removes that hop too.

But the buffer didn't disappear. It moved. Redis's new replica-full-sync-buffer-limit defaults to 0, which means "inherit the replica's 256MB hard limit." When the replica fills up, it stops reading, and the buffer starts building on the primary again. Valkey's config says it plainly: the approach "shifts the burden of storing the replication buffer to the replica."

The defaults also split. Redis turned the channel on by default and left it as a hidden config. Valkey shipped it off by default and raised its backlog from 1MB to 10MB. And Valkey 8.0.14, released this month, still fixes a case where a replica reported a successful sync on a link that had already died.

No one got this wrong. Someone always has to hold the writes while the snapshot is in flight.

#Redis #Valkey #DistributedSystems #SystemDesign

## Twitter Version

1/ The replica asks for a full sync. The primary forks, streams the snapshot, and about a minute later drops the connection. The replica reconnects and asks again. Forever.

2/ Why: during a classic Redis full sync, new writes wait in the primary's per-replica output buffer until the RDB is delivered. Default cap: 256mb hard, 64mb for 60s soft.

3/ At 5 MB/s of writes that's ~51 seconds. Snapshot slower than that? Disconnect. PSYNC misses the 1MB backlog. Fork again. Same math, same result.

4/ Valkey 8 (dual-channel) and Redis 8 (rdb channel): a second connection. The forked child streams RDB directly; live writes flow on the main channel and the replica buffers them itself.

5/ Bonus from replication.c: before this, TLS meant the child wrote RDB into a pipe and the main thread forwarded every byte.

6/ But the buffer only moved. Replica limit 0 = inherit 256MB, then the primary buffers again. Valkey 8.0.14, this month, still fixing a dead-link edge case. Someone always holds the writes.
