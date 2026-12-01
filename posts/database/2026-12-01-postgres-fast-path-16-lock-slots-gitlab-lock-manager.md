---
date: 2026-12-01
company: GitLab / PostgreSQL (fast-path locking, LWLock:LockManager)
topic: Every PostgreSQL query takes a heavyweight AccessShareLock on every table and every index it might touch. Through PostgreSQL 17, each backend could record only 16 of those locks in its private fast-path array (FP_LOCK_SLOTS_PER_BACKEND = 16). Lock number 17 onward goes to the shared lock table, which is split into 16 partitions (NUM_LOCK_PARTITIONS = 1 << 4), each guarded by a lock_manager LWLock taken in exclusive mode. On 2023-04-05 GitLab cut client-facing main replicas from 8 to 6; at about 60K queries/s per replica, hundreds of backends stalled on lock_manager for hours. A survey found ~70% of heavyweight locks took the slow path; the projects table alone had 57 indexes (58 locks per query) and 17 tables had more than 16 indexes. PostgreSQL 18 (commit c4d5cb71d2, Tomas Vondra, Sept 2024) sizes fast-path slots from max_locks_per_transaction in groups of 16 (default 64 -> 64 slots, cap 1024 groups); the REL_19_STABLE branch raises the max_locks_per_transaction default to 128.
category: database
post_type: structured
opening_style: specific_number
slug: postgres-fast-path-16-lock-slots-gitlab
---

## Sources

- GitLab, [Investigate intermittent saturation of lock_manager lwlocks in main db replicas](https://gitlab.com/gitlab-com/gl-infra/scalability/-/issues/2301) (gl-infra/scalability#2301), follow-up to incident production#8673 on 2023-04-05. Primary.
  - Trigger: active client-facing `main` replicas reduced from 8 to 6, "expected to be safe". Several hours of severe query slowdown, pgbouncer backend pools saturated, apdex/error SLO violations.
  - Peak ~60K queries/second per active replica, "not unprecedented". Wait-event sampling showed hundreds of backends stalled on `lock_manager`.
  - 2-hour locking survey on read-only replicas: nearly 70% of heavyweight locks used the slow path, affecting nearly 60% of transactions.
  - "Currently 17 tables have more than 16 indexes." The `projects` table has 57 indexes, so a query on it needs 58 locks.
  - Mitigations: add a replica, treat lock_manager waits as a saturation signal, run hot queries in their own transactions, join fewer tables, drop unneeded indexes, always filter partitioned tables on the partition key.
- PostgreSQL source, REL_17_STABLE, [src/include/storage/proc.h](https://github.com/postgres/postgres/blob/REL_17_STABLE/src/include/storage/proc.h): `#define FP_LOCK_SLOTS_PER_BACKEND 16`; `Oid fpRelId[FP_LOCK_SLOTS_PER_BACKEND]` and `uint64 fpLockBits` in PGPROC. Primary.
- PostgreSQL source, REL_17_STABLE, [src/backend/storage/lmgr/lock.c](https://github.com/postgres/postgres/blob/REL_17_STABLE/src/backend/storage/lmgr/lock.c): fast path is attempted only `if (EligibleForRelationFastPath(locktag, lockmode) && FastPathLocalUseCount < FP_LOCK_SLOTS_PER_BACKEND)`; otherwise "we've got to mess with the shared lock table": `LWLockAcquire(partitionLock, LW_EXCLUSIVE)`. Also: "if we remember having filled up the fast path array, we don't attempt to make any further use of it until we release some locks." Primary.
- PostgreSQL source, [src/include/storage/lwlock.h](https://github.com/postgres/postgres/blob/REL_17_STABLE/src/include/storage/lwlock.h): `LOG2_NUM_LOCK_PARTITIONS 4`, `NUM_LOCK_PARTITIONS (1 << LOG2_NUM_LOCK_PARTITIONS)`. Primary.
- PostgreSQL [src/backend/storage/lmgr/README](https://github.com/postgres/postgres/blob/REL_17_STABLE/src/backend/storage/lmgr/README), "Fast Path Locking": "SELECT, INSERT, UPDATE, and DELETE must acquire a lock on every relation they operate on"; only weak modes (AccessShareLock, RowShareLock, RowExclusiveLock) are eligible; a strong locker bumps a per-partition counter and transfers fast-path locks to the main table. Primary.
- PostgreSQL source, REL_18_STABLE, [proc.h](https://github.com/postgres/postgres/blob/REL_18_STABLE/src/include/storage/proc.h) and [postinit.c](https://github.com/postgres/postgres/blob/REL_18_STABLE/src/backend/utils/init/postinit.c): `FP_LOCK_SLOTS_PER_GROUP 16 /* don't change */`, `FP_LOCK_GROUPS_PER_BACKEND_MAX 1024`; `InitializeFastPathLocks()` sets groups = next_pow2(max_locks_per_transaction) / 16, "The default max_locks_per_transaction = 64 means 4 groups by default." Primary.
- Commit c4d5cb71d2 "Increase the number of fast-path lock slots" (Tomas Vondra, announced on pgsql-committers 2024-09-21), seen via [mirror](https://forger.sitiv.fr/open-dsi/postgres/commit/c4d5cb71d2) and search excerpts; postgresql.org was not reachable from this session, so the commit message was not read in full. The post relies on the source code, not the message.
- PostgreSQL REL_19_STABLE [postgresql.conf.sample](https://github.com/postgres/postgres/blob/REL_19_STABLE/src/backend/utils/misc/postgresql.conf.sample): `#max_locks_per_transaction = 128` (64 in REL_17/REL_18). Primary.

**Key primary-source detail:** an index counts as a relation. A plain SELECT on GitLab's `projects` table needed 58 heavyweight locks (table + 57 indexes) because the planner locks every index it might use, so it blew through the 16 fast-path slots on its own, before any join. Second detail: once a backend fills its 16 slots, lock.c stops even trying the fast path until it releases locks, so every further lock in that transaction hits a shared partition LWLock in exclusive mode.

Derived/interpretive (the author's reading, not stated verbatim by a source): the "16 x 16" framing (16 slots per backend, 16 shared partitions) and the closing principle are the author's. GitLab's write-up attributes the tipping point to the replica reduction plus growth in locks per query; it does not claim a single root cause.

---

## LinkedIn Post

GitLab's projects table had 57 indexes. PostgreSQL gave each connection 16 cheap lock slots. One SELECT needed 58.

That gap stalled GitLab's main database replicas for hours in April 2023.

The problem. Every Postgres query takes the weakest table lock (AccessShareLock) on every relation it might touch, and an index is a relation. Through PG17, each backend stored its first 16 such locks in a private array in its PGPROC. No shared state, almost free.

Lock 17 onward goes to the shared lock table. That table is split into just 16 partitions, each guarded by a lock_manager LWLock taken in exclusive mode. Once a backend fills its 16 slots, lock.c stops trying the fast path at all until locks are released.

The trigger. GitLab cut client-facing replicas from 8 to 6, a change "expected to be safe." Each remaining replica peaked near 60K queries/s. Hundreds of backends piled up on lock_manager. A survey later found nearly 70% of heavyweight locks were taking the slow path, hitting almost 60% of transactions. 17 tables had more than 16 indexes.

The counterintuitive part: nothing was slow. No long transactions, no conflicting DDL. LWLocks are held for microseconds. But at 60K queries/s funnelled through 16 exclusive locks, microseconds queue. Once a holder stalls for even a fraction of a query's duration, every waiter stalls behind it.

The fix GitLab could ship: add a replica back, run hot queries in their own transactions, join fewer tables, drop indexes nobody used, and always filter partitioned tables on the partition key, since every unpruned partition plus its indexes is another lock.

The fix Postgres shipped: PG18 sizes the fast-path array from max_locks_per_transaction, in groups of 16. Default 64 gives 64 slots, up to 1024 groups. The PG19 branch doubles the default to 128.

Results: what used to be a hard-coded 16 is now a config knob.

The lesson: an index isn't free just because writes tolerate it. It's also one more lock on every read that might use it. On a hot table, index count is a concurrency budget.

#PostgreSQL #Databases #SystemDesign #Performance

---

## Twitter Version

GitLab's projects table: 57 indexes.
Postgres fast-path lock slots per connection: 16.
Locks one SELECT needed: 58.

Every index is a relation, and every query locks every relation it might touch. Locks past 16 go to a shared table guarded by 16 exclusive LWLocks.

April 2023: GitLab dropped from 8 replicas to 6. ~60K queries/s each. Hundreds of backends stalled on lock_manager. ~70% of locks were on the slow path.

Nothing was slow. Microsecond locks, just too many callers.

PG18 made the 16 configurable via max_locks_per_transaction. Index count is a read-concurrency budget.
