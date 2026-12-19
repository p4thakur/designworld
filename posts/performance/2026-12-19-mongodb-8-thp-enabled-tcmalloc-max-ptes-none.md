---
date: 2026-12-19
company: MongoDB 8.0 / Linux THP / Google TCMalloc (Temeraire)
topic: MongoDB 7.0 and earlier said disable Transparent Huge Pages; MongoDB 8.0 says enable them, because it ships the upgraded TCMalloc (per-CPU caches, hugepage-aware page heap). The flip only holds with the full service file, which copies TCMalloc's tuning guide (as of Feb 2020) - enabled=always, defrag=defer+madvise, khugepaged max_ptes_none=0 (kernel default HPAGE_PMD_NR-1 = 511), overcommit_memory=1. Per-CPU caches need rseq; if glibc registers rseq first, TCMalloc silently falls back to legacy per-thread caches (fix GLIBC_TUNABLES=glibc.pthread.rseq=0). MongoDB docs say THP can't be set per process; the kernel's prctl(PR_SET_THP_DISABLE) does that and Redis uses it by default (disable-thp yes).
category: performance
post_type: contrarian
opening_style: the_decision
slug: mongodb-8-thp-enabled-tcmalloc-max-ptes-none
---

## Sources

- MongoDB docs, "TCMalloc Performance Optimization for a Self-Managed Deployment" (`versionchanged:: 8.0`), [raw](https://raw.githubusercontent.com/mongodb/docs/master/source/administration/tcmalloc-performance.txt). Primary. "In MongoDB 8.0 and later, ensure that THP is enabled before mongod starts... If you are using MongoDB 7.0 or earlier, disable THP." Per-CPU caches: "The new TCMalloc requires Restartable Sequences (rseq)... If another application, such as the glibc library, registers an rseq structure before TCMalloc, TCMalloc can't use rseq. Without rseq, TCMalloc uses per-thread caches, which are used by the legacy TCMalloc version." Fix: `GLIBC_TUNABLES=glibc.pthread.rseq=0`; verify `tcmalloc.usingPerCPUCaches` is `true` and `tcmalloc.tcmalloc.cpu_free` > 0; requires Linux 4.18+. Legacy TCMalloc platforms (RHEL 8 PPC64LE/s390x, RHEL 9 PPC64LE, Windows) must still disable THP.
- MongoDB docs include `8.0-tcmalloc-intro.rst`, [raw](https://raw.githubusercontent.com/mongodb/docs/master/source/includes/8.0-tcmalloc-intro.rst): "uses per-CPU caches, instead of per-thread caches, to reduce memory fragmentation". `fact-thp-process-level.rst`: "You cannot enable or disable THP per-process level."
- MongoDB docs include `steps-enable-thp-systemd.rst`, [raw](https://raw.githubusercontent.com/mongodb/docs/master/source/includes/steps-enable-thp-systemd.rst). Primary. The service file writes `always` > enabled, `defer+madvise` > defrag, `0` > khugepaged/max_ptes_none, `1` > /proc/sys/vm/overcommit_memory.
- MongoDB docs, "Disable Transparent Hugepages (THP)", [raw](https://raw.githubusercontent.com/mongodb/docs/master/source/tutorial/disable-transparent-huge-pages.txt): "When running MongoDB 7.0 or earlier on Linux, THP should be disabled for best performance... because they often use non-contiguous, memory access patterns."
- Google TCMalloc tuning guide, [raw](https://raw.githubusercontent.com/google/tcmalloc/master/docs/tuning.md). Primary. "TCMalloc heavily relies on Transparent Huge Pages (THP). As of February 2020, we build and test with" `[always]`, `[defer+madvise]`, `max_ptes_none: 0`, `overcommit_memory: 1`. "Memory that is unmapped at small granularity will break up hugepages".
- Google TCMalloc Temeraire design doc, [raw](https://raw.githubusercontent.com/google/tcmalloc/master/docs/temeraire.md) (also OSDI 2021 paper "Beyond malloc efficiency to fleet efficiency"). Primary. The `madvise()` in `ReleaseMemoryToSystem` "in practice prevent[s] most fleet RAM from remaining as intact hugepages. Services have seen substantial performance gains from disabling release". Goal: "make our live allocations fit within the smallest set of hugepages possible, so that we can afford to keep all used hugepages fully backed (and aggressively free empty ones)"; heap ordered on longest free range.
- Linux `Documentation/admin-guide/mm/transhuge.rst`, [raw](https://raw.githubusercontent.com/torvalds/linux/master/Documentation/admin-guide/mm/transhuge.rst). Primary. TLB rationale; `defer+madvise` "will enter direct reclaim and compaction like always, but only for regions that have used madvise(MADV_HUGEPAGE); all other regions will wake kswapd... and kcompactd"; max_ptes_none "directly limits the number of empty pages allowed in the 2MB region"; `PR_SET_THP_DISABLE` prctl lets "a process... control its own THP behaviour".
- Linux `mm/khugepaged.c` v6.12, [raw](https://raw.githubusercontent.com/torvalds/linux/v6.12/mm/khugepaged.c). Primary. `khugepaged_max_ptes_none = HPAGE_PMD_NR - 1;` (511 with 4KB base pages / 2MB PMD).
- Redis `redis.conf` and `src/syscheck.c`, `src/server.c` (unstable), [conf](https://raw.githubusercontent.com/redis/redis/unstable/redis.conf), [syscheck.c](https://raw.githubusercontent.com/redis/redis/unstable/src/syscheck.c). Primary. `disable-thp yes` ("redis will attempt to disable it specifically for the redis process in order to avoid latency problems specifically with fork(2) and CoW"); `prctl(PR_SET_THP_DISABLE, 1, 0, 0, 0)`; check message "This will create latency and memory usage issues with Redis."

**Key primary-source detail:** the rseq trap. Following the THP advice is not enough: if glibc registers its rseq area before TCMalloc does, the "new" allocator silently runs with legacy per-thread caches. Only in MongoDB's self-managed tuning page. Second detail: MongoDB's service file is byte-for-byte TCMalloc's 2020 test configuration, including max_ptes_none=0 vs the kernel's 511.

Derived/interpretive (author's): "the allocator, not the hardware, was the problem" is the author's framing. Deliberately not claimed: that a COW fault on a THP copies 2MB. Current `mm/huge_memory.c` `do_huge_pmd_wp_page` falls back to `__split_huge_pmd` for non-reusable pages, so that folk explanation is out of date; the post quotes Redis's own wording instead. mongodb.com and research.google were not reachable from this session; MongoDB claims rely on the docs source repo; no OSDI paper numbers are quoted.

## LinkedIn Post

MongoDB 8.0 reversed one of the most copy-pasted lines in database ops. It now tells you to turn Transparent Huge Pages back on.

For years the advice went the other way. MongoDB 7.0 and earlier said disable THP. Redis still ships a startup check that calls THP=always a cause of "latency and memory usage issues." Most runbooks treat huge pages as something databases just hate.

But the hardware argument never changed. One 2MB page covers what 512 4KB pages do, so a single TLB entry maps 512x more memory and the CPU walks page tables less. That was always true.

The problem was the software around it, in two places.

The first was the allocator. A classic malloc returns memory to the kernel in small pieces with madvise. Each 4KB release punches a hole in a 2MB page and breaks it up. Google's TCMalloc design doc says this "in practice prevent[s] most fleet RAM from remaining as intact hugepages." Services saw big wins just from turning release off.

The second was the kernel's defaults. khugepaged will collapse a 2MB region into one huge page even if most of it is empty. The limit, max_ptes_none, defaults to 511. One touched 4KB page out of 512 is enough. RSS grows and nobody allocated anything.

MongoDB 8.0 fixed the first by shipping the newer TCMalloc: per-CPU caches, plus a page heap that packs live objects into as few 2MB pages as it can and frees empty ones whole.

It fixed the second in the setup script. Read the service file MongoDB tells you to install. It sets enabled=always, but also defrag=defer+madvise, so only madvised regions stall on compaction. It sets max_ptes_none=0, so khugepaged only collapses regions that are already full. And it sets overcommit_memory=1. Those are the same four values TCMalloc's tuning guide has listed since February 2020.

So "enable THP" really means "enable THP and turn off the two behaviors that made it dangerous." If you copy only the first line, you get the old problem back.

There's one more trap. Per-CPU caches need restartable sequences (rseq). If glibc registers rseq first, TCMalloc silently falls back to per-thread caches, which is the legacy mode. MongoDB's fix is GLIBC_TUNABLES=glibc.pthread.rseq=0, and then you check that tcmalloc.usingPerCPUCaches is true.

MongoDB's docs also say THP can't be set per process. The kernel documents a prctl, PR_SET_THP_DISABLE, that does exactly that, and Redis calls it by default. One box can satisfy both.

Huge pages were never the problem. Allocators that couldn't keep them intact were.

#Linux #MongoDB #PerformanceEngineering #SystemDesign

## Twitter Version

1/ MongoDB 8.0 flipped a decade of ops advice: enable Transparent Huge Pages. 7.0 and earlier said disable them.

2/ The TLB math never changed. One 2MB page = 512 4KB pages in a single TLB entry. What changed was the allocator.

3/ Old mallocs release memory at 4KB granularity, punching holes in huge pages. Google's TCMalloc doc says that kept "most fleet RAM" from staying as intact hugepages.

4/ And the kernel default max_ptes_none=511 lets khugepaged build a 2MB page from a region with one touched 4KB page. Free RSS growth.

5/ MongoDB's actual service file: enabled=always, defrag=defer+madvise, max_ptes_none=0, overcommit=1. Exactly TCMalloc's 2020 test config. Copy only "always" and you get the old pain back.

6/ Bonus trap: if glibc grabs rseq first, the new TCMalloc quietly runs legacy per-thread caches. Check tcmalloc.usingPerCPUCaches.
