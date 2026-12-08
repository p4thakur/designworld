---
date: 2026-12-08
company: Redis / Valkey (lazy freeing defaults)
topic: Redis 4.0 (GA 14 Jul 2017) added UNLINK and FLUSHALL/FLUSHDB ASYNC so large values are freed on a background (bio) thread instead of blocking the single command thread, but every server-side deletion path (lazyfree-lazy-expire, -eviction, -server-del, replica-lazy-flush) and, from 6.0, plain DEL (lazyfree-lazy-user-del) defaulted to synchronous freeing, and still does in Redis 8.0/8.2/unstable. lazyfree.c only goes async when the "free effort" (elements in hash-table sets/hashes, skiplist zset length, quicklist nodes, 1 for strings) exceeds LAZYFREE_THRESHOLD 64 and refcount == 1. Valkey 8.0 (GA 15 Sep 2024) flipped all lazyfree defaults to yes.
category: caching
post_type: confessional
opening_style: specific_number
slug: redis-lazyfree-defaults-unlink-valkey-flip
---

## Sources

- Redis 4.0 [`redis.conf`](https://raw.githubusercontent.com/redis/redis/4.0/redis.conf), LAZY FREEING section. Primary. Quotes: DEL "is a blocking deletion of the object. It means that the server stops processing new commands in order to reclaim all the memory associated with an object in a synchronous way"; for an aggregated value "containing millions of elements, the server can block for a long time (even seconds)"; lists the four server-side deletion cases (eviction, expire, side effects of SET/RENAME/SUNIONSTORE/SORT STORE, replica full resync); "In all the above cases the default is to delete objects in a blocking way, like if DEL was called." Defaults: `lazyfree-lazy-eviction no`, `lazyfree-lazy-expire no`, `lazyfree-lazy-server-del no`.
- Redis 4.0 [`00-RELEASENOTES`](https://raw.githubusercontent.com/redis/redis/4.0/00-RELEASENOTES): "Lazy freeing of keys... The new `UNLINK` command is the same as `DEL` but working in a non blocking way"; 4.0.0 RC1 released 2 Dec 2016, GA "Released Fri Jul 14 13:04:44 CEST 2017"; commit "dict.c: introduce dictUnlink()". Primary.
- Redis 4.0 [`src/lazyfree.c`](https://github.com/redis/redis/blob/4.0/src/lazyfree.c) and 7.2 [`src/lazyfree.c`](https://github.com/redis/redis/blob/7.2/src/lazyfree.c): `lazyfreeGetFreeEffort` (quicklist length for lists, dictSize for HT-encoded sets/hashes, skiplist length for zsets, 1 for "Everything else is a single allocation"); `#define LAZYFREE_THRESHOLD 64`; "If the value is composed of a few allocations, to free in a lazy way is actually just slower... So under a certain limit we just free the object synchronously."; async only if `free_effort > LAZYFREE_THRESHOLD && val->refcount == 1`; key unlinked with `dictUnlink` and value set to NULL in the entry before the bio job frees it. Primary.
- Redis 6.0 [`redis.conf`](https://raw.githubusercontent.com/redis/redis/6.0/redis.conf) (`lazyfree-lazy-user-del no`) and [`00-RELEASENOTES`](https://raw.githubusercontent.com/redis/redis/6.0/00-RELEASENOTES) ("lazyfree: add a new configuration lazyfree-lazy-user-del", zhaozhao.zz, commit abd5156f2). Primary.
- Redis [`redis.conf`](https://github.com/redis/redis/blob/8.2/redis.conf) on branches 7.2, 8.0, 8.2 and unstable (checked 2026-12-08): all six lazyfree directives (`lazyfree-lazy-eviction`, `-expire`, `-server-del`, `replica-lazy-flush`, `-user-del`, `-user-flush`) are `no`. Primary.
- Valkey 8.0.0 [`valkey.conf`](https://github.com/valkey-io/valkey/blob/8.0.0/valkey.conf): "When keys are deleted, the served has historically freed their memory using blocking operations"; "Starting from Valkey 8.0, lazy freeing is enabled by default"; all lazyfree directives `yes`. Valkey 8.0 [`00-RELEASENOTES`](https://github.com/valkey-io/valkey/blob/8.0.0/00-RELEASENOTES): "Valkey 8.0.0 GA - Released Sun 15 Sep 2024". Primary.
- Not reachable from this run's network, so not used: antirez, "Lazy Redis is better Redis" (antirez.com/news/93).

**Key primary-source detail:** lazyfree.c refuses to go async for small values. It estimates "free effort" (element count, or quicklist node count for lists, and always 1 for strings, even huge ones) and only hands values above 64 with refcount 1 to the background thread, because below that "to free in a lazy way is actually just slower." The key itself is unlinked synchronously via `dictUnlink`, so it vanishes for readers immediately.

Derived/interpretive (the author's reading, not stated by a source): "A big hash with a TTL is a stall waiting on a timer" is an inference from expire defaulting to synchronous freeing; the claim that apps delete fewer keys than the server does is a general observation, not a measured number; the closing reflection about opt-in safety is opinion. No source states why Redis kept the defaults at `no`, and the post does not speculate on it.

## LinkedIn Post

Redis 4.0 shipped a non-blocking delete in July 2017. Eight years later, Redis 8 still ships with expiry, eviction and DEL all freeing memory on the main thread by default.

The original design made sense. Redis is one thread running commands. DEL unlinks the key and frees the value right there. For a string, that's one free() call. Nobody notices.

Then values grew. A hash with millions of fields isn't one allocation, it's millions. Redis's own redis.conf admits that deleting one "can block for a long time (even seconds)". Every other client waits.

UNLINK was the fix. It removes the key from the keyspace immediately, so readers stop seeing it, and hands the value to a background thread to free. Same for FLUSHALL ASYNC.

The detail I like in lazyfree.c: it doesn't blindly go async. It estimates "free effort": element count for hash-table sets and hashes, skiplist length for sorted sets, quicklist nodes for lists, 1 for any string. Only above 64 does the value go to the background thread, because, in the source's words, "to free in a lazy way is actually just slower" for small objects. And it only does this if the object's refcount is 1.

Here's the part that bites. Your app calls DEL maybe a few times. Redis deletes far more on its own: when a TTL expires, when maxmemory evicts, when SET overwrites an existing key, when a replica flushes its dataset for a full resync. Each of those got its own switch: lazyfree-lazy-expire, -eviction, -server-del, replica-lazy-flush. Redis 6.0 added lazyfree-lazy-user-del so plain DEL could behave like UNLINK.

Every one of them defaulted to no. They still do in Redis 8.x.

So a 5-million-field hash with a TTL is a stall waiting on a timer. You didn't run a slow command. The clock did.

Valkey flipped it. Since Valkey 8.0 (Sept 2024), every lazyfree setting defaults to yes, and its config now says the server "historically" freed memory with blocking operations.

The UNLINK designers solved the hard problem in 2017. The fix just needed one more decision nobody made for years: making it the default. A safe mechanism you have to opt into protects the people who already know about the problem.

#Redis #Valkey #Caching #SystemDesign

## Twitter Version

1/ Redis has had a non-blocking delete since 4.0 (July 2017). Redis 8 still frees expired and evicted keys on the main thread by default.

2/ DEL on a hash with millions of fields is millions of free() calls on the one thread serving every client. redis.conf itself says it "can block for a long time (even seconds)."

3/ UNLINK: drop the key from the keyspace now, free the value on a background thread. But only if its "free effort" (element count) is above 64. Below that, the source says lazy freeing "is actually just slower."

4/ The catch: Redis deletes far more keys than you do. TTL expiry, maxmemory eviction, SET overwriting a big value, replica full-resync flush. Each has a lazyfree switch. All default to no.

5/ A big hash with a TTL is a latency spike scheduled by a clock.

6/ Valkey 8.0 (Sept 2024) flipped every lazyfree default to yes. The mechanism existed for 7 years. The default was the missing piece.
