---
date: 2026-11-30
company: OpenJDK HotSpot (biased locking, JEP 374)
topic: HotSpot's biased locking let the first thread that synchronized on an object write its JavaThread* into the object's mark word, after which that thread could lock and unlock with no atomic instruction. The bias had to be revoked the moment another thread touched the lock, or the moment anyone called identityHashCode(), because the 31-bit identity hash and the 54-bit thread pointer occupy the same header bits. Revocation needed a safepoint in JDK 8 (VM_RevokeBias) and later a per-thread handshake. JDK 8 delayed enabling biasing by 4,000 ms (BiasedLockingStartupDelay) as a workaround for startup regressions from bias-revocation safepoints. Per-class heuristics: bulk rebias after 20 revocations, permanent bulk revoke after 40, decay 25,000 ms. JEP 374 disabled it by default in JDK 15; JDK 18 obsoleted the flags (JDK-8256425) and deleted the 995-line biasedLocking.cpp.
category: performance
post_type: confessional
opening_style: cold_fact
slug: hotspot-biased-locking-jep374-removal
---

## Sources

- OpenJDK HotSpot source, tag jdk-17+35, [src/hotspot/share/oops/markWord.hpp](https://github.com/openjdk/jdk/blob/jdk-17%2B35/src/hotspot/share/oops/markWord.hpp). Primary.
  - 64-bit header layout: `unused:25 hash:31 -->| unused_gap:1 age:4 biased_lock:1 lock:2 (normal object)` vs `JavaThread*:54 epoch:2 unused_gap:1 age:4 biased_lock:1 lock:2 (biased object)`. The thread pointer and the identity hash share the same bits.
  - "When the lock is biased toward a given thread, locking and unlocking can be performed by that thread without using atomic operations."
  - "Large increases in scavenge times were seen when these bits were absent and an arbitrary age assigned to all biased objects... The runtime system aligns all JavaThread* pointers to a very large value (currently 128 bytes (32bVM) or 256 bytes (64bVM)) to make room for the age bits & the epoch bits."
- OpenJDK HotSpot source, jdk-17+35, [src/hotspot/share/runtime/biasedLocking.cpp](https://github.com/openjdk/jdk/blob/jdk-17%2B35/src/hotspot/share/runtime/biasedLocking.cpp) (995 lines). Primary.
  - `BiasedLocking::init()`: "This could be a workaround for startup time regressions due to large number of safepoints being taken during VM startup for bias revocation."
  - `revoke()`: "We are probably trying to revoke the bias of this object due to an identity hash code computation." Single revokes go through `single_revoke_with_handshake`; bulk rebias/revoke run as `VM_BulkRevokeBias` at a safepoint (`assert(SafepointSynchronize::is_at_safepoint(), "must be done at safepoint")`), bumping the class's bias epoch and walking every thread's stack.
- OpenJDK 8u source, [hotspot/src/share/vm/runtime/biasedLocking.cpp](https://github.com/openjdk/jdk8u/blob/master/hotspot/src/share/vm/runtime/biasedLocking.cpp) and [globals.hpp](https://github.com/openjdk/jdk8u/blob/master/hotspot/src/share/vm/runtime/globals.hpp). Primary. In JDK 8, revocation is `class VM_RevokeBias : public VM_Operation` ("Revoking bias with global safepoint"). `UseBiasedLocking` default `true`, `BiasedLockingStartupDelay` default `4000`, `BiasedLockingBulkRebiasThreshold 20`, `BiasedLockingBulkRevokeThreshold 40`, `BiasedLockingDecayTime 25000`.
- OpenJDK jdk-11+28 [globals.hpp](https://github.com/openjdk/jdk/blob/jdk-11%2B28/src/hotspot/share/runtime/globals.hpp): `UseBiasedLocking` true, `BiasedLockingStartupDelay` 0. jdk-17+35 globals.hpp: `UseBiasedLocking` false, "(Deprecated) Enable biased locking in JVM". Primary.
- openjdk/jdk commit [398a2b3c](https://github.com/openjdk/jdk/commit/398a2b3c37236c0cd1b5258b517adf9edaf0b044) "8231264: Implementation of JEP 374: Disable biased-locking and deprecate all flags related to biased-locking. Changed default value of UseBiasedLocking to false and deprecated related flags." Primary.
- openjdk/jdk commit [2fd7943e](https://github.com/openjdk/jdk/commit/2fd7943ec191559bfb2778305daf82bcc4422028) "8256425: Obsolete Biased Locking in JDK 18". jdk-18+36 arguments.cpp lists `UseBiasedLocking` as deprecated in 15, obsolete in 18, expired in 19; `runtime/biasedLocking.cpp` returns 404 at the jdk-18+36 tag. Primary.
- JEP 374 wording ("legacy synchronization optimization of biased locking, which is costly to maintain"; "The performance gains seen in the past are far less evident today") was seen only in search-result excerpts of the JEP/JBS page. openjdk.org, bugs.openjdk.org and mail.openjdk.org were blocked by this session's network settings, so the JEP page itself was not read. The post paraphrases the JEP's position and does not quote it.
- Quarkus blog, Max Andersen, [Biased locking removed from Java - does it affect you?](https://quarkus.io/blog/biased-locking-help/), 2020-09-30 ([source](https://github.com/quarkusio/quarkusio.github.io/blob/main/content/posts/2020/2020-09-30-biased-locking-help.adoc)). Secondary background on the mechanism; no number from it appears in the post.

**Key primary-source detail:** the identity hash and the owning thread pointer live in the same bits of the mark word. A biased object has nowhere to store its hash, so the first `System.identityHashCode()` (or default `Object.hashCode()`) on it forces a revocation. The source comments name hash computation as the probable reason for a revocation twice. Second detail: JDK 8 shipped with a 4-second delay before biasing turned on at all, and the source calls that a workaround for startup regressions caused by revocation safepoints.

Derived/interpretive (the author's reading, not stated verbatim by a source): the claim that modern code uses fewer synchronized collections (HashMap, ArrayList, java.util.concurrent) reflects the JEP's stated motivation as summarised in secondary sources; the "bet" framing and the closing reflection are the author's.

---

## LinkedIn Post

For 4 seconds after every JDK 8 startup, one of HotSpot's best-known locking optimizations was switched off on purpose. The JVM was hiding from its own optimization.

Biased locking made a bet: most locks are only ever taken by one thread. So the first thread to synchronize on an object wrote its own thread pointer into the object's header. After that, it could lock and unlock with no atomic instruction at all. Just a read and a compare. For 2000s Java, full of synchronized collections used by one thread, it paid off constantly.

The trouble was what happened when the bet lost.

If a second thread wanted the lock, the bias had to be revoked, and revoking it meant inspecting the owner's stack. In JDK 8 that was a VM operation at a global safepoint: every Java thread stops so one object's header can be rewritten. Revoke enough objects of the same class and the heuristics kick in. 20 revocations trigger a bulk rebias of the whole class. 40 revoke biasing for that class permanently. Both run at a safepoint and walk every thread's stack.

Startup is where this hurt most, because objects get shared constantly. So JDK 8 set BiasedLockingStartupDelay to 4000 ms. The source comment calls it a workaround for "startup time regressions due to large number of safepoints being taken during VM startup for bias revocation."

The part almost nobody knew: on 64-bit HotSpot, the 31-bit identity hash and the 54-bit thread pointer occupy the same header bits. A biased object has nowhere to put its hash. Call System.identityHashCode() on it, or the default hashCode(), and the bias has to go. The revocation code says it twice: "probably... due to an identity hash code computation."

Engineers kept improving it. By JDK 11 the delay was 0, and single revocations later moved to per-thread handshakes instead of stopping the world.

But the workload had moved on. Code shifted to HashMap, ArrayList and java.util.concurrent, which don't lock on every call. Less for the bet to win, same upkeep. JEP 374 turned it off by default in JDK 15. JDK 18 obsoleted the flags and deleted biasedLocking.cpp, all 995 lines.

Nobody got it wrong. It was a good bet that stopped being worth its upkeep, and the hardest part was admitting that the workload, not the code, had changed.

#Java #JVM #Performance #SystemDesign

---

## Twitter Version

JDK 8 waited 4 seconds after startup before turning biased locking on. The JVM was dodging its own optimization.

The bet: most locks are only taken by one thread. The first thread writes its pointer into the object header, then locks and unlocks with no atomic instruction.

When the bet lost, revocation meant a safepoint. 20 revocations per class triggered a bulk rebias, 40 a permanent revoke. Startup shared so many objects that the 4,000 ms delay was the workaround.

Hidden cost: the identity hash and the thread pointer share the same header bits. Call identityHashCode() on a biased object and the bias dies.

Modern Java stopped locking on every collection call. JDK 15 disabled it. JDK 18 deleted all 995 lines.

A good bet that outlived its workload.
