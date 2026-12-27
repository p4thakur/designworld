---
date: 2026-12-27
company: Otter (Go cache) and Caffeine (S3-FIFO vs adaptive W-TinyLFU)
topic: Otter v1 (1.0.0, Jan 2024) used S3-FIFO; Otter v2 (2.0.0, June 2025) replaced it with adaptive W-TinyLFU "enabling Otter to achieve one of the highest hit rates across all workloads". On Zipf both beat LRU (67% vs 60%). On a synthetic read-after-write trace (every key written once, read once 1,000-4,000 new keys later, 10,000-entry cache) LRU and S3-FIFO hit 50% (the maximum) while Otter v2 and Caffeine 3.2.3 hit ~1%. Mechanism: W-TinyLFU's window starts at 1% (PERCENT_MAIN = 0.99); window victims need a strictly higher sketch frequency than main's victim (ties reject; random admission only at frequency >= 6); the hill climber's initial step is negative (-6.25% of maximum) and it keeps its direction whenever hitRateChange >= 0, so a flat hit rate walks the window down (windowMaximum = 1 after the run). S3-FIFO survives because its "10%" small queue is not a cap: main is evicted only when it exceeds 90% (libCacheSim) / small is evicted only when small.cost >= maxCost/10 (Otter v1), and main fills only via ghost hits or keys hit twice in small, so small grows into the whole cache and acts as FIFO. On an alternating Zipf / read-after-write trace, LRU 54.8% beats S3-FIFO 33.7%, Otter v2 32.8-48.4%, Caffeine 32.6%.
category: caching
post_type: contrarian
opening_style: challenge_assumption
slug: otter-s3fifo-to-wtinylfu-hill-climber-flat-trace
---

## Sources

- Otter CHANGELOG, [main](https://raw.githubusercontent.com/maypok86/otter/main/CHANGELOG.md). Primary. `## 2.0.0 - 2025-06-18`: "Replaced eviction policy with adaptive W-TinyLFU, enabling Otter to achieve one of the highest hit rates across **all** workloads." and "Replaced `S3-FIFO` with adaptive `W-TinyLFU`". `## 1.0.0 - 2024-01-26`: "O(1) worst case time complexity for S3-FIFO instead of O(n)".
- Otter v1.2.4 README, [tag](https://raw.githubusercontent.com/maypok86/otter/v1.2.4/README.md). Primary. "Great hit ratio: New S3-FIFO algorithm is used"; related works list BP-Wrapper and the S3-FIFO paper.
- Otter v1.2.4 source (Go module cache, `github.com/maypok86/otter@v1.2.4`). Primary. `internal/s3fifo/policy.go`: `evict()` evicts from small `if p.small.cost >= p.maxCost/10`, otherwise from main; ghost hits go straight to main. `internal/s3fifo/small.go`: promote to main only `if n.Frequency() > 1`, else insert into ghost. `internal/s3fifo/main.go`: `const maxReinsertions = 20` ("to avoid the worst case O(n), we remove the 20th reinserted consecutive element"). `internal/s3fifo/ghost.go`: ghost holds up to `small.length() + main.length()` key hashes. `internal/core/cache.go`: every `Get` is recorded in a striped read buffer and replayed under `evictionMutex` (BP-Wrapper style).
- libCacheSim `S3FIFO.c`, [develop](https://raw.githubusercontent.com/cacheMon/libCacheSim/develop/libCacheSim/cache/eviction/S3FIFO.c) and the [SOSP'23 artifact snapshot](https://raw.githubusercontent.com/Thesys-lab/sosp23-s3fifo/main/libCacheSim/libCacheSim/cache/eviction/S3FIFO.c). Primary. `DEFAULT_CACHE_PARAMS = "fifo-size-ratio=0.10,ghost-size-ratio=0.90,move-to-main-threshold=2"`; `S3FIFO_evict()` evicts main only `if (main occupied > main->cache_size || fifo occupied == 0)`, otherwise evicts the small FIFO; main reinsertion uses a 2-bit counter `MIN(freq, 3) - 1`.
- S3-FIFO artifact README, [Thesys-lab/sosp23-s3fifo](https://raw.githubusercontent.com/Thesys-lab/sosp23-s3fifo/main/README.md). Primary (abstract): 6,594 traces from 14 datasets; "6× higher throughput compared to optimized LRU at 16 threads"; "most objects in Zipf workloads will only be accessed once in a short window". The paper PDF host (jasony.me, usenix.org) was not reachable from this session.
- Otter v2.4.0 source (`github.com/maypok86/otter/v2@v2.4.0`). Primary. `policy.go`: `percentMain = 0.99`, `hillClimberRestartThreshold = 0.05`, `hillClimberStepPercent = 0.0625`, `admitHashdosThreshold = 6`; `setMaximumSize` sets `p.stepSize = -hillClimberStepPercent * float64(maximum)`; `admit()` returns true only `if candidateFreq > victimFreq`, random 1/128 admission only `if candidateFreq >= admitHashdosThreshold`; climber uses `amount := p.stepSize; if hitRateChange < 0 { amount = -p.stepSize }`.
- Caffeine `BoundedLocalCache.java`, [v3.2.3](https://raw.githubusercontent.com/ben-manes/caffeine/v3.2.3/caffeine/src/main/java/com/github/benmanes/caffeine/cache/BoundedLocalCache.java). Primary. `PERCENT_MAIN = 0.99d`, `HILL_CLIMBER_STEP_PERCENT = 0.0625d`, `HILL_CLIMBER_STEP_DECAY_RATE = 0.98d`, `ADMIT_HASHDOS_THRESHOLD = 6`; `setMaximumSize` calls `setStepSize(-HILL_CLIMBER_STEP_PERCENT * max)`; `determineAdjustment()`: `double amount = (hitRateChange >= 0) ? stepSize() : -stepSize();`; `admit()`: `if (candidateFreq > victimFreq) return true; else if (candidateFreq >= ADMIT_HASHDOS_THRESHOLD) ... (random & 127) == 0`.
- Otter docs, [hit-ratio.md](https://raw.githubusercontent.com/maypok86/otter/main/docs/performance/hit-ratio.md) and [design.md](https://raw.githubusercontent.com/maypok86/otter/main/docs/performance/design.md). Primary. Published traces: Zipf, S3, DS1, P8, Glimpse, OLTP, Scarab, Mixed (Corda + LIRS LOOP). Conclusion: "Otter's `W-TinyLFU` provides a top-tier hit rate in all workloads... does not require non-resident entries".
- Local reproduction (this session, 4 CPUs, Go 1.27.5, OpenJDK 21). Single goroutine/thread, get-then-put-on-miss, maximum size 10,000 entries, 4M requests per trace. Otter v2 and Caffeine built with a synchronous executor (`Executor: func(fn func()) { fn() }` / `executor(Runnable::run)`). LRU baseline is `container/list` (Go) and an access-ordered `LinkedHashMap` (Java).
  - Zipf s=1.01 over 1M keys: LRU 60.36%, Otter v1.2.4 (S3-FIFO) 67.51%, Otter v2.4.0 (W-TinyLFU) 66.97-67.61% over four runs, Caffeine 3.2.3 66.95%.
  - Read-after-write (each key requested at creation and once more after d new keys, d uniform 1,000-4,000): LRU 49.97%, Otter v1 49.97%, Otter v2 1.03-1.06%, Caffeine 1.05%. 50% is the ceiling (each key's first request is a compulsory miss).
  - Caffeine gap sweep, read via reflection on `windowMaximum` after the run: gap 10-50 → 48.82% (window 3,228); 100-400 → 47.65% (3,002); 500-1,000 → 45.61% (6,289); 1,000-4,000 → 1.05% (window 1); 3,000-4,000 → 1.03% (662). LRU 49.96-50.00% throughout. At 20M requests the 1,000-4,000 case was still 0.72%.
  - Mixed (alternating 500k-request phases of the two traces above): LRU 54.79%, Otter v1 33.68-33.73%, Otter v2 32.84-48.38% over four runs (climber path differs run to run), Caffeine 32.64%.
  - Synthetic traces only; no production trace was replayed.

**Key primary-source detail:** S3-FIFO's "10%" small queue is a floor for main's eviction, not a ceiling on small. Both libCacheSim (`S3FIFO_evict`: evict main only once it exceeds its 90% share) and Otter v1 (`small.cost >= maxCost/10`) let the small FIFO occupy whatever main doesn't use, and main only fills through ghost hits or keys hit twice while in small. And in both Caffeine and Otter v2 the hill climber's first step is negative and `hitRateChange >= 0` keeps the direction, so a flat hit rate shrinks the window toward its minimum.

Derived/interpretive (author's): "Think session created then fetched, message posted then delivered" is the author's illustration of the trace shape, not a measured production workload; "LRU can't lose this badly" refers to this class of trace (LRU's hit ratio here depends only on reuse distance vs capacity); the closing advice is the author's. "Last month" refers to this repo's 2026-11-27 Caffeine post.

## LinkedIn Post

Every modern cache library tells the same story: LRU is the policy you outgrow. I built a workload where the two policies that replaced it scored 50% and 1%.

Go's Otter cache is a clean test case. v1 (Jan 2024) shipped S3-FIFO, the SOSP '23 design. v2 (June 2025) swapped it for adaptive W-TinyLFU, Caffeine's policy, for "one of the highest hit rates across all workloads."

On Zipf, both earn the hype. 4M requests, 10,000-entry cache, 1M keys: LRU 60.4%, Otter v1 67.5%, Otter v2 67.3%.

Then a read-after-write trace. Every key is written once and read once more, 1,000 to 4,000 new keys later. Think session created then fetched, message posted then delivered. The reuse distance fits a 10k cache with room to spare.

LRU: 50.0%, the ceiling.
Otter v1 (S3-FIFO): 50.0%.
Otter v2 (W-TinyLFU): 1.0%.
Caffeine 3.2.3: 1.05%.

The 1% comes from constants both codebases share. New keys land in a window sized at 1% of capacity. To leave it, a key needs a strictly higher sketch frequency than main's victim. Here every candidate has been seen once. Ties lose, and random admission only kicks in at frequency 6.

The hill climber is supposed to rescue this by growing the window. Its first step is negative: setStepSize(-HILL_CLIMBER_STEP_PERCENT * max). And it keeps its direction whenever hitRateChange >= 0. A flat 1% counts as "not worse", so it keeps shrinking. After the run, windowMaximum was 1. With 500-1,000 key gaps it finds a slope: window 6,289, hit rate 45.6%.

S3-FIFO survives for a reason you only see in code. Its "10%" small queue isn't a cap. libCacheSim evicts main only once main passes 90%. Main fills only through ghost hits or keys hit twice while in small. This trace has neither, so small grows into the whole cache and acts like plain FIFO.

Its weak spot is the reverse. Alternate 500k-request phases of Zipf and read-after-write. Once Zipf fills main, small really is 10%. LRU 54.8%, S3-FIFO 33.7%, Caffeine 32.6%, Otter v2 between 32.8% and 48.4% depending on the climber's path.

Last month I wrote that the climber grows the window for recency-heavy workloads. It does, when the hit rate gives it a slope to climb.

"Best across all workloads" means best across the traces someone replayed. Mine are synthetic. They prove a policy can fail, not that yours will. LRU makes the dumbest bet, and it's the hardest one to lose this badly. Replay a day of your own keys before you swap it out.

#Caching #SystemDesign #Golang #Java

## Twitter Version

1/ Otter (Go) replaced S3-FIFO with adaptive W-TinyLFU in v2 for "one of the highest hit rates across all workloads." On Zipf, true: 67% vs LRU's 60%.

2/ Then I replayed a read-after-write trace: each key written, then read once 1k-4k keys later. 10k cache. LRU 50% (the max). S3-FIFO 50%. Otter v2 1.0%. Caffeine 1.05%.

3/ Why: new keys enter a 1% window and need a strictly higher frequency than main's victim. Seen-once keys tie and lose. The hill climber's first step is negative, and a flat hit rate counts as "not worse". The window ends at 1 entry.

4/ S3-FIFO's 10% small queue isn't a cap. It borrows whatever main doesn't use, so here it's plain FIFO. Flip it: alternate Zipf and read-after-write phases, main fills, and S3-FIFO drops to 33.7% vs LRU's 54.8%.

5/ Every smart policy is a bet on which keys come back. Replay your own trace before you trust a README chart.
