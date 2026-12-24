---
date: 2026-12-24
company: OpenJDK (java.util.HashMap, hash flooding)
topic: After the December 2011 hash-flooding advisory (oCERT-2011-003), Java could not change String.hashCode because the formula s[0]*31^(n-1) + ... + s[n-1] is part of the Javadoc spec. JDK 7u6 added a second, seeded murmur3 hash (a new hash32 field on every String) that HashMap used above jdk.map.althashing.threshold, but the default threshold was Integer.MAX_VALUE, so it shipped switched off. Even so, from 7u6 through 7u25 every HashMap constructor eagerly pulled a seed from one static java.util.Random (a CAS loop on a single AtomicLong) shared by every thread. 7u40 made the seed lazy and moved it to ThreadLocalRandom. JDK 8 (JEP 180) removed alternative hashing and hash32, and instead turns a bin into a red-black tree at 8 nodes (once the table has at least 64 slots). Tree bins only order equal-hash keys by compareTo, so non-Comparable keys get no help. Measured on JDK 21, 65,536 strings that all share hash 2112 took 31 ms to insert, and the same keys in a non-Comparable wrapper took 73 seconds.
category: stability
post_type: confessional
opening_style: cold_fact
slug: java-hashmap-hash-flooding-althashing-to-tree-bins
---

## Sources

- JDK 7u6 `java/util/HashMap.java` at tag [jdk7u6-b24](https://raw.githubusercontent.com/openjdk/jdk7u/jdk7u6-b24/jdk/src/share/classes/java/util/HashMap.java). Primary. `ALTERNATIVE_HASHING_THRESHOLD_DEFAULT = Integer.MAX_VALUE`; Javadoc: "Alternative hashing reduces the incidence of collisions due to weak hash code calculation for String keys", system property `jdk.map.althashing.threshold` (1 = always, -1 = never). Field initializer `transient final int hashSeed = sun.misc.Hashing.randomHashSeed(this);` runs in every constructor; `useAltHashing = sun.misc.VM.isBooted() && (capacity >= Holder.ALTERNATIVE_HASHING_THRESHOLD)`; `hash()` returns `sun.misc.Hashing.stringHash32((String) k)` for String keys when alt hashing is on.
- JDK 7u6 `sun/misc/Hashing.java` at [jdk7u6-b24](https://raw.githubusercontent.com/openjdk/jdk7u/jdk7u6-b24/jdk/src/share/classes/sun/misc/Hashing.java). Primary. `static final Random SEED_MAKER = new Random(...)`; `randomHashSeed()` returns `Holder.SEED_MAKER.nextInt()` once the VM is booted.
- JDK 7u6 `java/util/Random.java` at [jdk7u6-b24](https://raw.githubusercontent.com/openjdk/jdk7u/jdk7u6-b24/jdk/src/share/classes/java/util/Random.java). Primary. `next(int bits)` loops on `seed.compareAndSet(oldseed, nextseed)` on a single `AtomicLong`.
- Not present at [jdk7u6-b01](https://raw.githubusercontent.com/openjdk/jdk7u/jdk7u6-b01/jdk/src/share/classes/java/util/HashMap.java) / [jdk7u6-b10](https://raw.githubusercontent.com/openjdk/jdk7u/jdk7u6-b10/jdk/src/share/classes/java/util/HashMap.java) (no `althashing`). Eager `hashSeed` initializer confirmed at tags jdk7u7-b10, jdk7u9-b05, jdk7u10-b18, jdk7u11-b21, jdk7u13-b20, jdk7u15-b03, jdk7u17-b02, jdk7u21-b12, [jdk7u25-b30](https://raw.githubusercontent.com/openjdk/jdk7u/jdk7u25-b30/jdk/src/share/classes/java/util/HashMap.java). Primary.
- JDK 7u40 `HashMap.java` at [jdk7u40-b43](https://raw.githubusercontent.com/openjdk/jdk7u/jdk7u40-b43/jdk/src/share/classes/java/util/HashMap.java) and `Hashing.java` at [jdk7u40-b43](https://raw.githubusercontent.com/openjdk/jdk7u/jdk7u40-b43/jdk/src/share/classes/sun/misc/Hashing.java). Primary. `transient int hashSeed = 0;` set only in `initHashSeedAsNeeded(capacity)` when switching ("We defer initialization until we really need it"); `randomHashSeed()` uses `ThreadLocalRandom.current().nextInt()`. Default threshold still `Integer.MAX_VALUE` (also at jdk7u [master](https://raw.githubusercontent.com/openjdk/jdk7u/master/jdk/src/share/classes/java/util/HashMap.java)).
- JDK 7u `java/lang/String.java` ([master](https://raw.githubusercontent.com/openjdk/jdk7u/master/jdk/src/share/classes/java/lang/String.java)). Primary. `private transient int hash32 = 0;` "Cached value of the alternative hashing algorithm result"; `hash32()` = `sun.misc.Hashing.murmur3_32(HASHING_SEED, value, 0, value.length)`.
- JDK 8 GA `java/util/HashMap.java` at [jdk8-b132](https://raw.githubusercontent.com/openjdk/jdk8u/jdk8-b132/jdk/src/share/classes/java/util/HashMap.java) and [jdk8u master](https://raw.githubusercontent.com/openjdk/jdk8u/master/jdk/src/share/classes/java/util/HashMap.java). Primary. No `althashing`; `TREEIFY_THRESHOLD = 8`, `UNTREEIFY_THRESHOLD = 6`, `MIN_TREEIFY_CAPACITY = 64`. Implementation notes: tree bins give "worst-case O(log n) operations when keys either have distinct hashes or are orderable"; ties broken by compareTo only for "class C implements Comparable<C>" (`comparableClassFor`); `tieBreakOrder` uses class name then `System.identityHashCode`, "We don't require a total order, just a consistent insertion rule". `find()` descends both subtrees when hashes are equal and keys are not comparable. Poisson table: chance of a bin reaching 8 under random hashes is 0.00000006.
- JDK 8 `java/lang/String.java` at [jdk8-b132](https://raw.githubusercontent.com/openjdk/jdk8u/jdk8-b132/jdk/src/share/classes/java/lang/String.java). Primary. No `hash32`. `hashCode()` Javadoc specifies `s[0]*31^(n-1) + s[1]*31^(n-2) + ... + s[n-1]` using int arithmetic.
- JEP 180, "Handle Frequent HashMap Collisions with Balanced Trees" (openjdk.org/jeps/180; not reachable from this session, content confirmed via search snippets of the JEP page and Oracle's "Collections Framework Enhancements in Java SE 8" notes): alternative String hashing from 7u6 and `jdk.map.althashing.threshold` removed in JDK 8, including the private `hash32` field on String.
- oCERT-2011-003 "multiple implementations denial-of-service via hash algorithm collision": released 2011-12-28 after the 28C3 talk (timeline per [oss-security, Dec 29 2011](https://openwall.com/lists/oss-security/2011/12/29/4) and [seclists oss-sec 2011/q4/590](https://seclists.org/oss-sec/2011/q4/590)). Secondary/archival.
- Local reproduction (this session, OpenJDK 21.0.13): `"Aa".hashCode() == "BB".hashCode() == 2112`; 2^16 = 65,536 strings built from Aa/BB blocks, 1 distinct hash. Insert into `HashMap<String,Integer>`: 30.8 ms. Same strings in a wrapper class with identical `hashCode()`/`equals()` but not Comparable: 73,322 ms. (4,096 keys: 2.2 ms vs 47.8 ms; 16,384: 6.3 ms vs 1,842 ms.) Second run of each, single machine, not a rigorous benchmark.

**Key primary-source detail:** the 7u6 defense shipped disabled (threshold `Integer.MAX_VALUE`), yet the `hashSeed` field initializer still called `nextInt()` on one JVM-wide `java.util.Random` in every HashMap constructor for 7u6 through 7u25. Everyone paid for a feature almost nobody had turned on.

Derived/interpretive (author's): "a contended CAS on every `new HashMap()`" is inferred from the source (shared AtomicLong CAS loop); the size of the contention in real applications was not measured here. Release dates of individual 7u updates are omitted (not verified from a primary source). The closing framing is the author's.

## LinkedIn Post

In Java, "Aa" and "BB" have the same hashCode: 2112. Chain those two blocks together and you get 2^n different strings that all land in one HashMap bucket.

That stopped being trivia on December 28, 2011, when the hash-flooding advisory went public. Web frameworks put request parameters into hash tables. One POST with enough colliding keys turns every insert into a walk down one long list. Quadratic CPU from a single request.

Most runtimes fixed it by changing the hash function. Java couldn't. The String.hashCode formula, s[0]*31^(n-1) + ... + s[n-1], is written into the Javadoc. Code depends on it.

So JDK 7u6 added a second hash beside it: seeded murmur3, cached in a new hash32 field on every String, used by HashMap once capacity passed jdk.map.althashing.threshold.

The default threshold was Integer.MAX_VALUE. The defense shipped switched off.

It still cost something. The seed was a field initializer, so every HashMap constructor computed it, alt hashing or not, by calling nextInt() on one static java.util.Random shared by the whole JVM. That's a compare-and-swap loop on a single AtomicLong. Every new HashMap(), on every thread, from 7u6 through 7u25. 7u40 made the seed lazy and switched to ThreadLocalRandom.

JDK 8 removed all of it. JEP 180 fixed the data structure, not the hash: once a bin reaches 8 entries in a table of at least 64 slots, it becomes a red-black tree. hash32 and the system property were deleted.

The tree has a catch. When every key in a bin has the same hash, the only way left to order them is compareTo. String is Comparable, so it gets O(log n). A key class that isn't Comparable gets a tree it can't search, and the lookup walks both sides.

I ran it on JDK 21. 65,536 strings sharing one hash: 31 ms to insert. The same strings in a wrapper with the same hashCode, minus Comparable: 73 seconds.

None of the choices were careless. A specified hash can't change. A second hash cost memory on every String and a shared lock-free hotspot on every map. Trees protect only keys that can be ordered. Java ended up with the version where the leftover risk sits on the keys that rarely end up as attacker input.

#Java #JVM #Security #DataStructures

## Twitter Version

1/ "Aa".hashCode() == "BB".hashCode() == 2112 in Java. Chain them and you get 2^n strings in one HashMap bucket. In Dec 2011 that became a one-POST DoS.

2/ Java couldn't change String.hashCode. The formula is in the Javadoc. So 7u6 bolted on a second, seeded murmur3 hash, plus a hash32 field on every String.

3/ Default threshold to turn it on: Integer.MAX_VALUE. It shipped off.

4/ But every HashMap constructor still grabbed a seed from one JVM-wide java.util.Random, a CAS loop on a single AtomicLong. 7u6 through 7u25. 7u40 made it lazy.

5/ JDK 8 deleted it all and fixed the bucket instead: 8 entries (64+ slots) becomes a red-black tree.

6/ Catch: equal hashes can only be ordered by compareTo. On JDK 21, 65,536 colliding Strings insert in 31 ms. Same keys, not Comparable: 73 seconds.
