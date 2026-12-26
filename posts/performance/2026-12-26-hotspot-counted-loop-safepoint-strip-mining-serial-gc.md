---
date: 2026-12-26
company: OpenJDK HotSpot (C2 counted loops, safepoints, GC ergonomics)
topic: HotSpot C2 treats an int-indexed loop with a known bound as a counted loop and, when LoopStripMiningIter == 0, removes its safepoint poll (loopnode.cpp: "Indicate we do not need a safepoint here"). A thread inside a long counted loop delays every stop-the-world operation, since all other threads are already parked (time-to-safepoint). JDK 10 (JDK-8186027, Nov 2017) added loop strip mining: an inner loop of LoopStripMiningIter iterations with no poll inside an outer loop that polls. UseCountedLoopSafepoints defaults to false in c2_globals.hpp; only G1, ZGC and Shenandoah set it to true with LoopStripMiningIter=1000. Serial and Parallel leave it off. Through JDK 26, ergonomics picks Serial when the machine is not server class (<2 active CPUs or < 2 GB - 256 MB RAM), so a 1-CPU container silently loses strip mining. JDK 27 (JEP 523, commit May 2026) makes G1 the default in all environments. JDK 8 has UseCountedLoopSafepoints but no strip mining. Local repro on JDK 21: Serial young GC 1.96 ms but 1.70 s to reach the safepoint, 1,704 ms worst gap for a 1 ms ticker; G1 0.13 ms to safepoint, 5 ms worst gap.
category: performance
post_type: narrative
opening_style: specific_number_doesnt_add_up
slug: hotspot-counted-loop-safepoint-strip-mining-serial-gc
---

## Sources

- HotSpot `c2_globals.hpp`, [jdk-21-ga](https://raw.githubusercontent.com/openjdk/jdk/jdk-21-ga/src/hotspot/share/opto/c2_globals.hpp). Primary. `product(bool, UseCountedLoopSafepoints, false, "Force counted loops to keep a safepoint")`; `product(uintx, LoopStripMiningIter, 0, "Number of iterations in strip mined loop")`; `LoopStripMiningIterShortLoop, 0, "Loop with fewer iterations are not strip mined"`. Same flags in [jdk-10+46](https://raw.githubusercontent.com/openjdk/jdk/jdk-10%2B46/src/hotspot/share/opto/c2_globals.hpp); `LoopStripMiningIter` absent in [jdk-9+181](https://raw.githubusercontent.com/openjdk/jdk/jdk-9%2B181/hotspot/src/share/vm/opto/c2_globals.hpp) and in [jdk8u master](https://raw.githubusercontent.com/openjdk/jdk8u/master/hotspot/src/share/vm/opto/c2_globals.hpp) (which does have `UseCountedLoopSafepoints`).
- HotSpot `loopnode.cpp`, [jdk-21-ga](https://raw.githubusercontent.com/openjdk/jdk/jdk-21-ga/src/hotspot/share/opto/loopnode.cpp). Primary. In `IdealLoopTree` safepoint pass for counted loops: `if (LoopStripMiningIter == 0 || _head->as_CountedLoop()->is_strip_mined()) { // Indicate we do not need a safepoint here  _has_sfpt = 1; }` followed by `remove_safepoints(phase, keep_one_sfpt)`. When strip mining, the safepoint is cloned onto the outer loop's back-edge ("Polling load should be pinned outside inner loop").
- GC argument files, jdk-21-ga, primary: [g1Arguments.cpp](https://raw.githubusercontent.com/openjdk/jdk/jdk-21-ga/src/hotspot/share/gc/g1/g1Arguments.cpp) ("Enable loop strip mining to offer better pause time guarantees", sets `UseCountedLoopSafepoints=true`, `LoopStripMiningIter=1000`), [zArguments.cpp](https://raw.githubusercontent.com/openjdk/jdk/jdk-21-ga/src/hotspot/share/gc/z/zArguments.cpp) ("Enable loop strip mining by default"), [shenandoahArguments.cpp](https://raw.githubusercontent.com/openjdk/jdk/jdk-21-ga/src/hotspot/share/gc/shenandoah/shenandoahArguments.cpp) ("Shenandoah cares more about pause times, rather than raw throughput"). No such code in serialArguments.cpp or parallelArguments.cpp (jdk-21-ga and master).
- Loop strip mining commit: openjdk/jdk `386e258e20`, "8186027: C2: loop strip mining", 2017-11-28 (found via GitHub commit search). Shipped in JDK 10; the jdk-10+46 g1Arguments.cpp already sets it.
- HotSpot `gcConfig.cpp` and `os.cpp`, [jdk-21-ga](https://raw.githubusercontent.com/openjdk/jdk/jdk-21-ga/src/hotspot/share/runtime/os.cpp). Primary. `select_gc_ergonomically()`: G1 if `os::is_server_class_machine()` else Serial. `is_server_class_machine()`: `server_processors = 2`, `server_memory = 2UL * G`, `missing_memory = 256UL * M` ("We allow some part (1/8?) of the memory to be 'missing'"). Same logic in jdk-25-ga and jdk-26-ga.
- JEP 523, "Make G1 the Default Garbage Collector in All Environments": openjdk/jdk commit `86637704fd`, "8383856: Implement JEP 523", 2026-05-21. [jdk-27-ga gcConfig.cpp](https://raw.githubusercontent.com/openjdk/jdk/jdk-27-ga/src/hotspot/share/gc/shared/gcConfig.cpp) selects G1 unconditionally when built in. openjdk.org (JEP page) was not reachable from this session; JEP content checked via the commit title and source only.
- Local reproduction (this session, OpenJDK 21.0.13, 4 CPUs, 16 GB). Ergonomics: `-XX:ActiveProcessorCount=1` gives `UseSerialGC=true {ergonomic}`, `UseCountedLoopSafepoints=false`, `LoopStripMiningIter=0`; `=2` gives G1 with `true` / `1000`. Test: one daemon thread runs `for (int i = 0; i < Integer.MAX_VALUE; i++) { s = s * 31 + (i ^ (s >>> 7)); }` (C2-compiled), main thread allocates 64 KB and sleeps 1 ms in a loop for 6 s, recording the worst gap; `-Xmx64m -Xlog:gc,safepoint`. Serial (1 CPU): `Pause Young ... 1.962ms` while `Reaching safepoint: 1698342183 ns`; worst gap 1,704 ms (earlier run: 1.71 s / 1,714 ms). G1 (2 CPUs): max reaching safepoint 131,123 ns, worst gap 5 ms. Separate `System.gc()` test: Serial ~1.5-1.8 s per call, Parallel ~1.5-1.8 s, G1 4-5 ms, Serial with `-XX:+UseCountedLoopSafepoints -XX:LoopStripMiningIter=1000` 2 ms. Single runs each, synthetic loop.

**Key primary-source detail:** loop strip mining is not a C2 default. `UseCountedLoopSafepoints` is `false` in `c2_globals.hpp`, and only the three low-pause collectors flip it in their own argument files. Serial and Parallel never do, and through JDK 26 Serial is what ergonomics picks on fewer than 2 CPUs or under 1,792 MB, so a 1-CPU pod silently runs without strip mining.

Derived/interpretive (author's): "the GC log said 2 ms" refers to the reproduction's `Pause Young` line; "a common batch choice" for Parallel GC is the author's characterization; the closing reflection is the author's.

## LinkedIn Post

The GC log said the pause took 2 milliseconds. The thread stuck behind it waited 1.7 seconds. Both numbers were true.

The gap is time-to-safepoint. Before a stop-the-world collection, HotSpot asks every Java thread to park at a safepoint, a spot where the JIT knows where every object reference lives. Compiled code notices the request by polling, at method returns and at loop back-edges.

Except one kind of loop. A loop with an int counter and a known bound is a "counted loop", and C2 drops its poll. The comment in loopnode.cpp: "Indicate we do not need a safepoint here." Great for array code. But a thread inside a few billion iterations can't hear the request. Every other thread is already parked. The whole JVM waits for that one.

I reproduced it on JDK 21: one thread in a plain for (int i = 0; i < n; i++), another ticking every 1 ms. Serial GC: the young collection took 1.96 ms, reaching the safepoint took 1.70 s, and the ticker's worst gap was 1,704 ms. Parallel GC: same story.

JDK 10 shipped the fix (JDK-8186027, loop strip mining). C2 splits the loop into an inner run of 1,000 iterations with no poll and an outer loop that polls. Same repro on G1: 0.13 ms to safepoint, 5 ms worst gap.

The part that's only in the source: UseCountedLoopSafepoints defaults to false. It's switched on, with LoopStripMiningIter = 1000, in g1Arguments.cpp, zArguments.cpp and shenandoahArguments.cpp. Serial and Parallel never touch it.

And Serial is what the JVM picks by itself when the box isn't a "server class machine": fewer than 2 active CPUs, or less than 2 GB minus 256 MB of RAM. A pod with a 1-CPU limit qualifies. Same jar, -XX:ActiveProcessorCount=1 vs 2: Serial with no strip mining vs G1 with 1,000-iteration strips. Nobody chose that.

JDK 27 (Sept 2026) closes the default path. JEP 523 makes G1 the default everywhere. Everything else stays. JDK 8 never got strip mining. An explicit -XX:+UseParallelGC, still a common batch choice, keeps unpolled loops. So does JDK 21 or 25 in a small pod.

No one was wrong. C2 removed the poll for throughput, G1 put it back for pauses, ergonomics picked a collector by core count. The cost landed in a line most dashboards never graph: "Reaching safepoint" in -Xlog:safepoint, printed apart from the pause the GC log reports.

#Java #JVM #Performance #GarbageCollection

## Twitter Version

1/ GC log: pause 1.96 ms. The thread waiting on it: 1.7 seconds. Both true. The missing time is time-to-safepoint, and the GC log doesn't count it.

2/ Before stop-the-world, every Java thread must park. JIT code checks for that at returns and loop back-edges. But C2 drops the check in int-counted loops. One thread in a long loop, whole JVM waits.

3/ JDK 10 fixed it with loop strip mining: inner 1,000 iterations, poll on the outer loop. Repro on G1: 0.13 ms to safepoint.

4/ Catch: only G1, ZGC and Shenandoah turn it on. Serial and Parallel don't. And through JDK 26 the JVM picks Serial by itself on <2 CPUs or <1,792 MB. A 1-CPU pod gets no strip mining.

5/ JDK 27's JEP 523 makes G1 the default everywhere. JDK 8, explicit -XX:+UseParallelGC and small pods on 21/25 keep the old behaviour.

6/ Read "Reaching safepoint" in -Xlog:safepoint before tuning the collector.
