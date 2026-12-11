---
date: 2026-12-11
company: PostgreSQL (LISTEN/NOTIFY global commit lock)
topic: Every transaction that calls NOTIFY takes AccessExclusiveLock on a shared object for "database 0" in PreCommit_Notify(), i.e. one lock for the whole Postgres instance, held "till after commit". In xact.c, PreCommit_Notify() runs before RecordTransactionCommit() (the commit WAL flush) and locks are released after it, so NOTIFYing transactions commit strictly one at a time, each holding the lock through its own flush. The lock exists to keep the single pg_notify queue in commit order. It has been there since the 9.0 queue rewrite (2010) and is still in master (the "as of v19" model). Through v18 there was also "no central knowledge of which backend listens on which channel", so every NOTIFY signaled every listener in the database; v19 adds a shared dshash channel table so only interested listeners are woken, but leaves the commit lock alone. The NOTIFY reference page does not mention the lock.
category: messaging
post_type: contrarian
opening_style: challenge_assumption
slug: postgres-listen-notify-global-commit-lock
---

## Sources

- PostgreSQL source, master, [`src/backend/commands/async.c`](https://github.com/postgres/postgres/blob/master/src/backend/commands/async.c). Primary. Header "Async Notification Model as of v19": "one central queue in disk-based storage (directory pg_notify/)... The single queue allows us to guarantee that notifications are received in commit order"; item 8: "all writers serialize on a cluster-wide heavyweight lock". In `PreCommit_Notify()`: "Serialize writers by acquiring a special lock that we hold till after commit. This ensures that queue entries appear in commit order, and in particular that there are never uncommitted queue entries ahead of committed ones"; "The lock is on 'database 0', which is pretty ugly but it doesn't seem worth inventing a special locktag category just for this"; `LockSharedObject(DatabaseRelationId, InvalidOid, 0, AccessExclusiveLock);`; "if the heavyweight lock were ever removed for scalability reasons, we could achieve the same guarantee by holding NotifyQueueLock in EXCLUSIVE mode". Shared `globalChannelTable` (dshash) mapping channels to listening backends; `max_notify_queue_pages = 1048576`.
- PostgreSQL source, master, [`src/backend/access/transam/xact.c`](https://github.com/postgres/postgres/blob/master/src/backend/access/transam/xact.c). Primary. In `CommitTransaction()`: `PreCommit_Notify()` is called, then `RecordTransactionCommit()`, then `ResourceOwnerRelease(... RESOURCE_RELEASE_LOCKS ...)`, then `AtCommit_Notify()`. So the lock is held across the commit record's WAL flush.
- PostgreSQL source, [`REL9_0_STABLE async.c`](https://github.com/postgres/postgres/blob/REL9_0_STABLE/src/backend/commands/async.c), [`REL_17_STABLE`](https://github.com/postgres/postgres/blob/REL_17_STABLE/src/backend/commands/async.c) and [`REL_18_STABLE`](https://github.com/postgres/postgres/blob/REL_18_STABLE/src/backend/commands/async.c). Primary. The same `LockSharedObject(... AccessExclusiveLock)` call appears in 9.0, 17 and 18. 9.0 header: "There is no central knowledge of which backend listens on which channel; every backend has its own list of interesting channels." 17's `SignalBackends()`: "Always signal listeners in our own database, unless they're already caught up."
- PostgreSQL docs source, [`doc/src/sgml/ref/notify.sgml`](https://github.com/postgres/postgres/blob/master/doc/src/sgml/ref/notify.sgml) (master and REL_18_STABLE). Primary. Recommends putting NOTIFY "in a statement trigger"; guarantees delivery "in the order in which the transactions committed"; queue "is quite large (8GB in a standard installation)". No mention of the lock (grep for "lock" returns nothing).
- Context only, not reachable from this run's network, so no figures from them are used: Recall.ai, ["Postgres LISTEN/NOTIFY does not scale"](https://recall.ai/blog/postgres-listen-notify-does-not-scale) (July 2025), which traced a production incident to this lock; the pgsql-docs report ["the docs for NOTIFY do not mention the global lock that NOTIFY takes"](https://www.postgresql.org/message-id/175222328116.3157497.2260121997954044239@wrigleys.postgresql.org); DBOS, ["Postgres LISTEN/NOTIFY Can Actually Scale"](https://dbos.dev/blog/postgres-listen-notify-scalability), which argues for batching NOTIFYs. Their existence and headline claims were confirmed via web search results only.

**Key primary-source detail:** the lock is an `AccessExclusiveLock` on a fake shared object for "database 0", chosen because "it doesn't seem worth inventing a special locktag category just for this", and it is taken *before* `RecordTransactionCommit()` and released *after* it. The lock therefore covers the fsync. And the brand-new v19 comment already sketches how the lock could be removed "for scalability reasons", while leaving it in place.

Derived/interpretive (the author's reading, not stated by a source): "NOTIFY is a write to a globally ordered log", "the group-commit trick can't help them" (follows from the lock spanning RecordTransactionCommit, not measured here), "one notify per batch, not per row" as the workaround, and the closing line are opinion. No throughput or latency numbers are claimed.

## LinkedIn Post

"Just use Postgres" is great advice. Right up until Postgres becomes your message bus.

LISTEN/NOTIFY looks like the perfect fit. It's transactional, ordered, and already in your stack. The docs even suggest putting NOTIFY in a trigger so every change announces itself.

Here's what the NOTIFY docs don't mention.

When a transaction that called NOTIFY commits, PreCommit_Notify() runs this line from async.c:

LockSharedObject(DatabaseRelationId, InvalidOid, 0, AccessExclusiveLock);

That's an exclusive lock on "database 0". Not your database. A fake object standing in for the whole instance. The comment says the lock is held "till after commit," and xact.c confirms it: the lock is taken before RecordTransactionCommit(), the step that flushes the commit to WAL, and released after.

So every NOTIFYing transaction on the server commits one at a time, and each one holds the lock through its own disk flush. Normally, concurrent commits pile into one shared WAL flush. These can't. Ten writers in parallel become ten fsyncs in a row.

It isn't a bug. There is one notification queue (pg_notify) for the whole cluster, and Postgres guarantees delivery in commit order. To make sure "there are never uncommitted queue entries ahead of committed ones," writers have to go single-file. Global order costs a global lock.

The lock dates back to the 9.0 rewrite in 2010. It's still in master today.

There was a second cost too. Through Postgres 18, there was "no central knowledge of which backend listens on which channel," so every NOTIFY woke every listener in the database, and each one scanned the queue to find out it didn't care. Postgres 19 adds a shared channel table, so only interested listeners get woken.

That fixes the fan-out. The commit lock stays. The new comment even sketches how to remove it "if the heavyweight lock were ever removed for scalability reasons." Not yet.

Why do we keep reaching for it? Because we picture NOTIFY as a cheap side signal. It's actually an insert into a single, globally ordered log, from inside your commit.

At low write concurrency you'll never notice. With a trigger firing NOTIFY on a hot table, your commit throughput is bounded by how fast one disk can fsync, serially.

The boring fix works: write the change to a table, and send one NOTIFY per batch, not one per row. Or read changes from the WAL, which is already in commit order.

NOTIFY isn't slow. It's ordered. You don't see the cost of that ordering until you have a lot of writers.

#PostgreSQL #DistributedSystems #SystemDesign #Databases

## Twitter Version

1/ "Just use Postgres" for pub/sub? Read this line from async.c first:

LockSharedObject(DatabaseRelationId, InvalidOid, 0, AccessExclusiveLock);

Every transaction that called NOTIFY takes it at commit.

2/ It's an exclusive lock on "database 0", a stand-in for the whole instance. It's taken before RecordTransactionCommit() and released after, so it's held through the WAL flush.

3/ Result: NOTIFYing transactions commit single-file, one fsync each. They can't share a flush with each other the way concurrent commits normally do.

4/ Why: one pg_notify queue for the cluster, delivered in commit order, never an uncommitted entry ahead of a committed one. Global order needs a global lock. It's been there since 9.0.

5/ Postgres 19 stops waking every listener on every NOTIFY (a new shared channel table). The commit lock is still there. The NOTIFY docs still don't mention it.

6/ NOTIFY per batch, not per row. Or read the WAL. NOTIFY isn't slow, it's ordered.
