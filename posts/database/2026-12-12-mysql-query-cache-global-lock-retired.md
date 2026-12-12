---
date: 2026-12-12
company: MySQL (query cache, retired in 8.0)
topic: The MySQL query cache stored result packets keyed on the exact query bytes (binary-collation hash of query text + current db + session flags) and was checked in send_result_to_client() before parsing. Every lookup, store and invalidation serialized on one cache-wide lock (structure_guard_mutex + m_cache_lock_status); lookups/stores used try_lock(TRUE) with a 50 ms timed wait and skipped the cache on timeout, while table invalidation used lock() with no timeout. Any write to a table freed every cached query that read it, under that lock. Threads waiting showed the stage "Waiting for query cache lock". Defaults: 5.5 type ON / size 0; 5.6.8 type OFF / size 1 MB; 5.7.20 variables marked deprecated; sql_cache.cc absent from mysql-8.0.3.
category: database
post_type: confessional
opening_style: cold_fact
slug: mysql-query-cache-global-lock-retired
---

## Sources

- MySQL source, 5.7 branch, [`sql/sql_cache.cc`](https://github.com/mysql/mysql-server/blob/5.7/sql/sql_cache.cc). Primary. Header comment: `Query_cache::send_result_to_client` is "Called before parsing and used to match a statement with the stored queries hash"; "For quick invalidation of queries all query are linked in lists on used database tables basis (when table will be changed (insert/delete/...) this queries will be removed from cache)". `Query_cache::try_lock()`: "Serialize access to the query cache"; "To prevent send_result_to_client() and query_cache_insert() from blocking execution for too long a timeout is put on the lock"; `set_timespec_nsec(&waittime, 50000000UL); /* Wait for 50 msec */`, on `ETIMEDOUT` the caller skips the cache. `store_query()` and `send_result_to_client()` call `try_lock(TRUE)`. `invalidate_table()`: "Lock the query cache and queue all invalidation attempts to avoid the risk of a race between invalidation, cache inserts and flushes" then `lock()` (no timeout). `store_query()` also calls `ha_release_temporary_latches(thd)` "Make InnoDB to release the adaptive hash index latch before acquiring the query cache mutex". `my_hash_init(&queries, &my_charset_bin, ...)`, key built by `make_cache_key(thd, thd->query(), &flags, ...)` ("Key is query + database + flag").
- MySQL source, 5.7, [`sql/mysqld.cc`](https://github.com/mysql/mysql-server/blob/5.7/sql/mysqld.cc). Primary. `stage_waiting_for_query_cache_lock= { 0, "Waiting for query cache lock", 0}`.
- MySQL source, `sql/sys_vars.cc` at tags [mysql-5.5.62](https://github.com/mysql/mysql-server/blob/mysql-5.5.62/sql/sys_vars.cc), [mysql-5.6.7](https://github.com/mysql/mysql-server/blob/mysql-5.6.7/sql/sys_vars.cc), [mysql-5.6.8](https://github.com/mysql/mysql-server/blob/mysql-5.6.8/sql/sys_vars.cc), [mysql-5.7.19](https://github.com/mysql/mysql-server/blob/mysql-5.7.19/sql/sys_vars.cc), [mysql-5.7.20](https://github.com/mysql/mysql-server/blob/mysql-5.7.20/sql/sys_vars.cc). Primary. `query_cache_type` DEFAULT(1) and `query_cache_size` DEFAULT(0) in 5.5.62 and 5.6.7; DEFAULT(0) and DEFAULT(1024U*1024U) from 5.6.8. In 5.7.20 the query cache variables gain "This variable is deprecated and will be removed in a future release." (absent in 5.7.19).
- MySQL source tree at tags mysql-8.0.2 vs [mysql-8.0.3](https://github.com/mysql/mysql-server/tree/mysql-8.0.3/sql). Primary. `sql/sql_cache.cc` exists at 8.0.2 and returns 404 at 8.0.3.
- Context, via web search results only (dev.mysql.com and theregister.com were not reachable from this run, so nothing is quoted verbatim): MySQL Server Blog, "MySQL 8.0: Retiring Support for the Query Cache" (May 2017, https://dev.mysql.com/blog-archive/mysql-8-0-retiring-support-for-the-query-cache/) gives the reason as not scaling with high-throughput workloads on multi-core machines, notes that even a scalable cache only helps queries that hit it (so it doesn't make performance predictable), and points users to ProxySQL or Query Rewrite; WL#10824 "Remove query cache" (https://dev.mysql.com/worklog/task/?id=10824).

**Key primary-source detail:** the lookup timeout. Reads didn't just contend on the global lock, they were *designed* to give up after 50 ms and run the query uncached, while invalidation from writes waited with no timeout. And the cache had to ask InnoDB to drop its adaptive hash index latch before touching the query cache mutex, two global-ish locks negotiating with each other on every cacheable SELECT.

Derived/interpretive (the author's reading, not stated by a source): "fine on a 2-core box", "on a write-heavy table the cache is pure overhead", and the closing reflection about in-database vs external caches. No throughput numbers are claimed.

## LinkedIn Post

MySQL once shipped a cache that could answer a repeated SELECT without parsing it, planning it, or opening a single table. In 2017 the MySQL team announced they were deleting it.

The query cache made sense for the web it was built for. Read-heavy pages, the same query thousands of times, a couple of CPU cores. Hash the query text, keep the result packets, replay them on the next match. The lookup ran before the parser. A hit was almost free.

Two choices that were completely reasonable then aged badly.

One lock for the whole cache. In sql_cache.cc every lookup, every store, every invalidation goes through the same cache-wide lock. On a dual-core box, nobody notices. On a 32-core box, every cacheable SELECT lines up at one door, and SHOW PROCESSLIST fills with "Waiting for query cache lock."

The code knew. Lookups get a hard-coded 50 ms wait "to prevent send_result_to_client() and query_cache_insert() from blocking execution for too long." After 50 ms the query gives up on the cache and runs normally. A cache with a built-in escape hatch from itself.

Invalidation by table. The cache linked every query to the tables it read. Any INSERT, UPDATE or DELETE threw away every cached result for that table, under the same lock, with no timeout. On a busy OLTP table, each write paid to purge entries that might have been hit once.

And the key was the exact bytes of the query, binary-hashed. One extra space, a different comment, a new literal: a new entry.

MySQL didn't rip it out in one go. 5.6.8 flipped query_cache_type from ON to OFF by default. 5.7.20 marked it deprecated. In 8.0.3, sql_cache.cc is simply gone. The team's reasoning: it doesn't scale on multi-core machines, and even a scalable version would only make the queries that hit faster, not performance more predictable.

Nobody got this wrong in 2001. A cache inside the database knows the exact moment data changes, which is what made it correct. It's also what made it slow: every write paid for that correctness, in line, behind one mutex.

Caches outside the database have to guess about staleness. The industry quietly decided that guessing was cheaper.

#MySQL #Databases #Caching #SystemDesign

## Twitter Version

1/ MySQL had a cache that answered repeated SELECTs before the parser even ran. MySQL 8.0 deleted it. The reason is one lock.

2/ Every lookup, store and invalidation in sql_cache.cc went through one cache-wide lock. Fine on 2 cores. On 32, every cacheable SELECT queued at one door: "Waiting for query cache lock."

3/ The code hard-coded an escape hatch: lookups wait 50 ms, then give up on the cache and just run the query.

4/ Writes were worse. Any INSERT/UPDATE/DELETE purged every cached result for that table, under the same lock, no timeout. On hot OLTP tables the cache was pure overhead.

5/ The retirement took years: OFF by default in 5.6.8, deprecated in 5.7.20, sql_cache.cc gone in 8.0.3.

6/ A cache inside the database always knows when data changes. That's what made it correct, and what made it slow.
