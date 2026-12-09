---
date: 2026-12-09
company: Go runtime (GOMEMLIMIT soft memory limit)
topic: Go 1.19 (2022) added a soft memory limit (GOMEMLIMIT / runtime/debug.SetMemoryLimit) covering all runtime-managed memory (MemStats.Sys - HeapReleased). Before it, GOGC was the only GC knob, so transient heap spikes OOM-killed containers and users resorted to low GOGC, heap ballasts and periodic FreeOSMemory. The limit is deliberately soft: a leaky-bucket GC CPU limiter (inspired by Netflix jvmquake; fills with GC CPU time, drains with mutator time, capacity 1 CPU-second per GOMAXPROCS, never negative) caps GC at ~50% and lets memory exceed the limit rather than death-spiral, bounding a misconfigured limit to at most a 2x slowdown. Predecessor SetMaxHeap was trialed inside Google for nearly 4 years.
category: stability
post_type: structured
opening_style: shared_pain_point
slug: go-gomemlimit-soft-limit-gc-cpu-cap
---

## Sources

- Michael Knyszek, [Proposal: Soft memory limit (design doc 48409)](https://github.com/golang/proposal/blob/master/design/48409-soft-memory-limit.md), 15 Sep 2021. Primary. GOGC as the single knob; heap ballast and `debug.FreeOSMemory` ("much more dangerous, because calling it too frequently can lead a process to entirely freeze up"); limit defined as `MemStats.Sys - MemStats.HeapReleased`; death spirals; 50% GC CPU fraction; leaky bucket "inspired by a tool called `jvmquake` developed by Netflix"; "prevent user goroutines from assisting the garbage collector"; capacity "1 CPU-second per `GOMAXPROCS`"; scavenger becomes PI-controlled toward the limit; SetMaxHeap trialed "for nearly 4 years" within Google, heap-bytes only, no scavenging policy change, 10% minimum runway; lesson "Without a memory return policy, its usefulness for OOM avoidance is limited."
- Go runtime [`src/runtime/mgclimit.go`](https://github.com/golang/go/blob/release-branch.go1.19/src/runtime/mgclimit.go) (Go 1.19). Primary. Bucket "fills with GC CPU time and drains with mutator time... effectively sets a very conservative limit of 50%"; "the bucket in the leaky bucket mechanism can never go negative... an application that stays idle for, say, an entire day, could build up enough credit to fail to prevent a death spiral the following day"; `const capacityPerProc = 1e9 // 1 second in nanoseconds`.
- [Go 1.19 Release Notes](https://github.com/golang/website/blob/master/_content/doc/go1.19.md). Primary. Soft memory limit, respected even with `GOGC=off`; GC CPU limited to 50% "excluding idle time, choosing to use more memory over preventing application progress"; metric `/gc/limiter/last-enabled:gc-cycle`; limits of tens of MB less likely to be respected (issue 52433).
- [A Guide to the Go Garbage Collector](https://github.com/golang/website/blob/master/_content/doc/gc-guide.html). Primary. "In many cases, an indefinite stall is worse than an out-of-memory condition"; limit "roughly 50%, with a 2 * GOMAXPROCS CPU-second window"; misconfigured limit slows the program "at most by 2x"; "leave an additional 5-10% of headroom"; don't use it when already close to the environment's limit.
- Not reachable from this run's network, so not used: Twitch "Go memory ballast" blog post (no Twitch numbers are cited).

**Key primary-source detail:** the leaky bucket in `mgclimit.go` can never go negative, explicitly so an application idle for a whole day can't bank enough credit to defeat the death-spiral guard the next day. Also only in the design doc: the mechanism was modeled on Netflix's jvmquake, and Google's internal predecessor SetMaxHeap ran for nearly four years with a fixed 10% runway.

Derived/interpretive (the author's reading, not stated by a source): "roughly 2x the live data" at GOGC=100 is a simplification of the heap-goal formula (which also counts GC roots); "teams responded with folklore" and "paid in CPU all day" paraphrase the design doc's motivation; the closing line is opinion.

## LinkedIn Post

Every Go service in a container has the same problem: the garbage collector has no idea how much memory the container has.

For years Go had one GC knob, GOGC. At the default of 100, the heap can grow to roughly 2x the live data before the next collection. That's a CPU-vs-memory dial, and it says nothing about a hard limit.

So a transient spike in live heap would double past the container limit and get OOM-killed. Teams responded with folklore. Some kept GOGC low and paid in CPU all day to survive a spike that came once a week. Some allocated a huge never-touched "heap ballast" array to trick the pacer. Some called debug.FreeOSMemory on a timer, which the Go design doc calls "much more dangerous" because it can freeze a process in constant GC.

Go 1.19 (2022) added GOMEMLIMIT. It counts all memory the runtime manages, not just heap objects: roughly MemStats.Sys minus HeapReleased. The GC triggers earlier as you approach it, and the scavenger returns pages to the OS more aggressively.

Here's the decision I find most interesting. The limit is deliberately soft.

A hard limit creates a death spiral. Live heap creeps toward the limit, the GC runs more often, then constantly, and the program stops making progress. The GC guide is blunt: "an indefinite stall is worse than an out-of-memory condition."

So the runtime caps GC CPU at roughly 50%. The mechanism is a leaky bucket, borrowed in spirit from Netflix's jvmquake: GC CPU time fills it, application CPU time drains it, capacity is 1 CPU-second per GOMAXPROCS. When it overflows, goroutines stop being forced to assist the GC, and memory is allowed to blow past your limit.

Two details from the runtime source worth knowing. The bucket can never go negative, so a service idle all day can't bank credit and lose the guard tomorrow. And the 50% is a ceiling on damage: set the limit badly wrong and the program slows down by at most 2x instead of hanging.

Google trialed a predecessor, SetMaxHeap, internally for nearly four years. It counted only heap bytes, never returned memory to the OS, and guarded spirals with a fixed 10% runway. Without a return-to-OS policy, it barely helped against OOMs.

The guidance is honest too: leave 5-10% headroom for memory Go can't see (cgo, kernel), and don't use it to rescue a program already living at its limit. That trades an OOM for a slowdown.

A limit that can't bend becomes the outage. The best safety mechanisms know exactly when to give up.

#Golang #SystemDesign #Kubernetes #SRE

## Twitter Version

1/ For a decade, Go's GC had one knob: GOGC. It trades CPU for memory. It has no idea your container has a 2 GiB limit.

2/ So a heap spike doubled past the limit and got OOM-killed. The workarounds were folklore: low GOGC forever, a giant unused "ballast" array, FreeOSMemory on a timer.

3/ Go 1.19 added GOMEMLIMIT. It counts all runtime memory (Sys - HeapReleased), not just heap objects, and returns pages to the OS harder as you approach it.

4/ The clever part: it's soft. A hard limit means GC runs nonstop and the service hangs. Go's own guide: "an indefinite stall is worse than an out-of-memory condition."

5/ A leaky bucket (modeled on Netflix's jvmquake) caps GC at ~50% CPU. Past that, memory is allowed over the limit. Worst case for a bad limit: 2x slower, never frozen.

6/ And the bucket can't go negative, so a service idle all day can't bank credit and lose the guard tomorrow. Leave 5-10% headroom for memory Go can't see.
