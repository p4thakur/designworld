---
date: 2026-12-07
company: HikariCP / Oracle Real-World Performance / PostgreSQL (connection pool sizing)
topic: Bigger database connection pools make latency worse, not better. HikariCP's "About Pool Sizing" cites the Oracle Real-World Performance demo where cutting the pool from 2048 to 96 connections, with no other change, took response times from ~100ms to ~2ms, and repeats the PostgreSQL project's starting formula connections = (core_count * 2) + effective_spindle_count. Mechanism in Postgres: every MVCC snapshot (GetSnapshotData) takes ProcArrayLock and loops over every connected backend (numProcs), idle ones included; 9.2 packed PGXACT for cache lines, and Postgres 14 (Andres Freund) added a dense xids array plus snapshot reuse via xactCompletionCount for "many CPUs and high session counts".
category: database
post_type: contrarian
opening_style: challenge_assumption
slug: connection-pool-sizing-smaller-is-faster
---

## Sources

- HikariCP wiki, [About Pool Sizing](https://github.com/brettwooldridge/HikariCP/wiki/About-Pool-Sizing) (raw: `raw.githubusercontent.com/wiki/brettwooldridge/HikariCP/About-Pool-Sizing.md`). Primary for the pool-sizing claims:
  - "reducing the connection pool size alone, in the absence of any other change, decreased the response times of the application from ~100ms to ~2ms -- over 50x improvement" (describing the Oracle Real-World Performance group video, https://www.youtube.com/watch?v=_C77sBcAtSQ).
  - "in Oracle's video above they showed dropping the connections from 2048 down to just 96. We would say that even 96 is probably too high, unless you're looking at a 16 or 32-core box."
  - Formula "provided by the PostgreSQL project as a starting point": `connections = ((core_count * 2) + effective_spindle_count)`; core count excludes HT threads; effective spindle count is zero if the active data set is fully cached; quoted text ends "There hasn't been any analysis so far regarding how well the formula works with SSDs."
  - "Don't be tricked into thinking, 'SSDs are faster and therefore I can have more threads'. That is exactly 180 degrees backwards."
  - "Axiom: You want a small pool, saturated with threads waiting for connections."
  - Pool-locking minimum: pool size = Tn x (Cm - 1) + 1.
- PostgreSQL REL_13_STABLE [`src/backend/storage/ipc/procarray.c`](https://github.com/postgres/postgres/blob/REL_13_STABLE/src/backend/storage/ipc/procarray.c), `GetSnapshotData`: `LWLockAcquire(ProcArrayLock, LW_SHARED)`, then "Spin over procArray checking xid, xmin, and subxids", `for (index = 0; index < numProcs; index++)`. Primary.
- PostgreSQL REL_13_STABLE [`src/include/storage/proc.h`](https://github.com/postgres/postgres/blob/REL_13_STABLE/src/include/storage/proc.h): "Prior to PostgreSQL 9.2, the fields below were stored as part of the PGPROC. However, benchmarking revealed that packing these particular members into a separate array as tightly as possible sped up GetSnapshotData considerably on systems with many CPU cores, by reducing the number of cache lines needing to be fetched." Primary.
- PostgreSQL REL_14_STABLE `procarray.c` / `proc.h`: snapshot loop now reads the dense `ProcGlobal->xids` array; `GetSnapshotDataReuse` returns the previous snapshot if `xactCompletionCount` hasn't changed. Primary.
- PostgreSQL [14 release notes source](https://github.com/postgres/postgres/blob/REL_14_STABLE/doc/src/sgml/release-14.sgml): "Improve the speed of computing MVCC visibility snapshots on systems with many CPUs and high session counts (Andres Freund)", commits dc7420c2c, 1f51c17c6, 941697c3c, 5788e258b, 73487a60f, 623a9ba79. Primary.
- PostgreSQL `guc.c` (REL_14_STABLE): `max_connections` default 100. Primary.
- Not reachable from this run's network (claims not used beyond what the sources above state): wiki.postgresql.org "Number Of Database Connections", Andres Freund's "Analyzing the limits of connection scalability in Postgres" (Microsoft Tech Community, 2020).

**Key primary-source detail:** In Postgres 13 and earlier, `GetSnapshotData` walks the full proc array, one entry per connected backend, including connections that are sitting idle in a pool, every time a snapshot is built. The data was already packed into PGXACT in 9.2 purely to cut cache-line fetches in that loop, and Postgres 14 needed a dense xids array plus snapshot reuse to make "high session counts" cheaper.

Derived/interpretive (the author's reading, not stated verbatim by a source): "every statement" assumes the default READ COMMITTED isolation (a new snapshot per statement); the queueing argument ("a wait in the pool replaces a wait inside the database") and the closing line are opinion. The Oracle numbers are as reported by the HikariCP wiki's description of the video.

## LinkedIn Post

When the database gets slow, the first instinct is to raise the connection pool. 50 becomes 200. 200 becomes 1,000. It almost always makes things worse.

The cleanest demonstration comes from Oracle's Real-World Performance group, as written up on the HikariCP wiki. Same app, same hardware, same load. The only change: the pool went from 2,048 connections down to 96. Response times went from about 100ms to about 2ms.

The obvious model is "more connections = more work in parallel." But a database server has a fixed number of cores. Once active queries outnumber them, the extra ones don't run. They time-slice, context-switch, and fight over the same locks and cache lines. The queue didn't go away. It moved from your app's pool, where waiting is cheap and visible, into the database, where waiting costs everyone.

Postgres shows the hidden cost in its source. Every MVCC snapshot is built by GetSnapshotData, and under the default isolation level that's every statement. Through Postgres 13, it took ProcArrayLock and looped over every connected backend. Not every busy one. Every connected one. Your 900 idle pooled connections are scanned by every query the other 100 run.

The Postgres team knew. In 9.2 they packed the per-backend transaction fields into a tight array just to cut cache-line fetches in that loop. Postgres 14 (Andres Freund's snapshot-scalability work) went further: a dense xid array, and reusing the last snapshot if no transaction has committed since. The release note says it plainly: built for "many CPUs and high session counts."

The starting formula the Postgres project offers: connections = (cores × 2) + effective spindles. Spindles drop to zero when your working set is cached. A 4-core box lands around 10.

And the SSD trap: faster disks mean less time blocked on I/O, which means you need fewer connections, not more. The HikariCP wiki calls the opposite intuition "180 degrees backwards."

Their axiom is worth pinning to the wall: you want a small pool, saturated with threads waiting for connections.

A pool isn't capacity. It's an admission limit. Set it to what the database can actually execute at once, and let everything else wait where it's cheap.

#Databases #PostgreSQL #Performance #SystemDesign

## Twitter Version

1/ Raising your DB connection pool from 200 to 1,000 doesn't add capacity. It moves the queue into the database, where waiting is expensive.

2/ Oracle's Real-World Performance demo (via the HikariCP wiki): 2,048 connections → 96. Nothing else changed. ~100ms → ~2ms.

3/ The hidden cost in Postgres ≤13: every snapshot (every statement, in READ COMMITTED) loops over every connected backend under ProcArrayLock. Idle pooled connections included.

4/ Postgres 14 rebuilt that path for "many CPUs and high session counts": dense xid array, reuse the snapshot if nothing committed.

5/ Starting point: connections = cores × 2 + effective spindles. 4 cores, cached data → ~10. SSDs push it down, not up.

6/ Small pool, lots of threads waiting on it. That's the goal, not the failure.
