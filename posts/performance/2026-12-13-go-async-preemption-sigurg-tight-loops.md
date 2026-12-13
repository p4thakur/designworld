---
date: 2026-12-13
company: Go runtime (non-cooperative goroutine preemption, Go 1.14)
topic: Through Go 1.13 goroutines could only be preempted at synchronous safe-points, implemented by overloading the stack-bound check in function prologues (the runtime poisons the stack guard with stackPreempt, 0xfffffade, so the next prologue check "fails" into the scheduler). Loops without calls (or with only inlined calls) never hit a prologue, which delayed STW for GC, delayed scheduling and stack scans, and in extreme cases hung programs (goroutine spinning on an atomic load). Cooperative loop preemption (#10958) was prototyped; the best variant, fault-based preemption (CL 43050), added one instruction per loop but cost a 7.8% geomean slowdown. Go 1.14 shipped signal-based asynchronous preemption: sysmon's retake() preempts a G that has run longer than forcePreemptNS (10 ms); the thread gets SIGURG; the handler checks for an async safe-point and rewrites the signal context to look like a call to asyncPreempt, which spills all registers and enters the scheduler; the innermost frame is scanned conservatively. Unsafe points (unsafe.Pointer-derived uintptr live, write barrier sequences) resume and retry. Release notes warn of more EINTR. GODEBUG=asyncpreemptoff=1 disables it.
category: performance
post_type: structured
opening_style: shared_pain_point
slug: go-async-preemption-sigurg-tight-loops
---

## Sources

- Austin Clements, "Proposal: Non-cooperative goroutine preemption", golang/proposal [`design/24543-non-cooperative-preemption.md`](https://github.com/golang/proposal/blob/master/design/24543-non-cooperative-preemption.md) (last updated 2019-01-18). Primary. Quotes used: "Go has used cooperative preemption with safe-points only at function calls (and even then, not if the function is small or gets inlined)"; "When it goes wrong, it goes spectacularly wrong, leading to mysterious system-wide latency issues and sometimes complete freezes"; problem 1 "delay STW operations, such as starting and ending a GC cycle ... on large core counts can significantly impact throughput (if, for example, most threads are stopped while the runtime waits on a straggler for a long time)"; problem 4 "a goroutine spinning on an atomic load starves out the goroutine responsible for setting that atomic" with eight linked issues (#543, #12553, #13546, #14561, #15442, #17174, #20793, #21053); fault-based loop preemption "adds a single instruction, no branches, and no register pressure to loops" yet "the geomean slow-down on a large suite of benchmarks is 7.8%, with a handful of significantly worse outliers"; it also "interferes with debuggers". Unsafe-points list: `uintptr` derived from `unsafe.Pointer`, and the write-barrier check-then-write sequence.
- Go runtime source, [`src/runtime/preempt.go`](https://github.com/golang/go/blob/master/src/runtime/preempt.go). Primary. Header comment: "Synchronous safe-points are implemented by overloading the stack bound check in function prologues ... the runtime poisons the goroutine's stack bound"; async preemption "adjusts the signal context to make it look like the signaled thread just called asyncPreempt ... asyncPreempt spills all registers and enters the scheduler"; async safe-points are where "a conservative stack and register scan can find stack roots"; why not preempt inside the handler: it "would consume an M for every preempted G, and the scheduler itself is not designed to run from a signal handler".
- Go runtime source, [`src/runtime/signal_unix.go`](https://github.com/golang/go/blob/master/src/runtime/signal_unix.go). Primary. `const sigPreempt = _SIGURG` with the four-heuristic comment: passed through by debuggers by default; not used internally by libc (e.g. SIGCANCEL, SIGSETXID); can happen spuriously without consequences (SIGALRM bad, "SIGUSR1 and SIGUSR2 are also bad because those are often used in meaningful ways by applications"); must work without real-time signals (macOS). SIGURG chosen because "out-of-band data is basically unused and because SIGURG doesn't report which socket has the condition, making it pretty useless".
- Go runtime source, [`src/runtime/proc.go`](https://github.com/golang/go/blob/master/src/runtime/proc.go): `const forcePreemptNS = 10 * 1000 * 1000 // 10ms`, used in `retake()` to call `preemptone(pp)`. [`src/runtime/stack.go`](https://github.com/golang/go/blob/master/src/runtime/stack.go): `stackPreempt = uintptrMask & -1314 // 0xfffffade`. [`src/runtime/extern.go`](https://github.com/golang/go/blob/master/src/runtime/extern.go): `asyncpreemptoff=1 disables signal-based asynchronous goroutine preemption`. Primary (current master; constants checked, not re-verified at the go1.14 tag).
- Go 1.14 release notes, [`doc/go1.14.html`](https://github.com/golang/go/blob/release-branch.go1.14/doc/go1.14.html). Primary. "Goroutines are now asynchronously preemptible. As a result, loops without function calls no longer potentially deadlock the scheduler or significantly delay garbage collection"; not supported on windows/arm, darwin/arm, js/wasm, plan9; "programs built with Go 1.14 will receive more signals ... will see more slow system calls fail with EINTR errors".

**Key primary-source detail:** the SIGURG rationale in `signal_unix.go`. The runtime picked the one signal that is "pretty useless" for its real job (TCP out-of-band data, and it doesn't even say which socket), so Go could fire it spuriously at any thread without breaking anything. And the design doc's number: even a one-instruction, branch-free loop check cost 7.8% geomean, which is why the fix had to come from outside the loop.

Derived/interpretive (the author's reading, not stated by a source): the "64-core box, 63 idle threads" illustration (the doc says "most threads are stopped while the runtime waits on a straggler"), and the closing principle. No latency numbers before/after are claimed.

## LinkedIn Post

Before Go 1.14, one loop with no function calls could stall an entire Go program. The runtime had no way to interrupt it.

Up to Go 1.13, a goroutine could only be paused at a function call. The trick was elegant: the compiler already put a stack-size check in every function prologue. To preempt a goroutine, the runtime poisoned its stack limit (0xfffffade), so the next check "failed" and fell into the scheduler. Zero extra instructions.

The catch: a tight loop with no calls, or only inlined ones, never runs a prologue. It never checks.

That hurts most during GC. Starting and ending a cycle needs a stop-the-world, and stop-the-world waits for every goroutine. On a big box, most threads sit parked while one loop finishes crunching a slice. The design doc links eight issues where programs outright froze: a goroutine spinning on an atomic load, starving the goroutine meant to set it.

The obvious fix is a check on every loop back-edge. The Go team built it. Their best version added one instruction, no branches, no register pressure. Geomean slowdown: 7.8%, with worse outliers. And tight loops are exactly where nobody accepts a tax.

So Go 1.14 did what operating systems do: interrupt from the outside.

The sysmon thread spots a goroutine that has run past its 10ms slice and signals its thread. The handler checks whether the current instruction is safe to stop at. If yes, it rewrites the signal context so the thread looks like it just called asyncPreempt, which spills every register and enters the scheduler. If not (mid write barrier, a uintptr from unsafe.Pointer still live), it resumes and retries later. GC scans the interrupted frame conservatively.

The signal is SIGURG, and the runtime comment explaining why is a small masterpiece. Debuggers pass it through by default. libc doesn't use it. macOS has no real-time signals. SIGUSR1/2 were out because apps actually use them. And SIGURG is "pretty useless" for its real job: TCP out-of-band data is basically dead, and the signal doesn't even say which socket. So it can fire spuriously and nothing breaks.

It wasn't free. The 1.14 release notes warn that programs will see more EINTR from slow syscalls, and GODEBUG=asyncpreemptoff=1 still exists for when it bites.

When a check on the hot path costs 8%, stop checking. Make the rare path do the work.

#golang #Performance #SystemDesign #DistributedSystems

## Twitter Version

1/ Before Go 1.14, `for { i++ }` could freeze a Go program. Not a bug in your code. A limit of the runtime.

2/ Goroutines could only be preempted at function calls. The runtime poisoned the stack limit so the next prologue check fell into the scheduler. Loops with no calls never checked.

3/ GC needs stop-the-world. Stop-the-world waits for everyone. One tight loop, every other thread parked.

4/ Fix #1: a check on every loop back-edge. One instruction, no branches. Still 7.8% geomean slowdown. Rejected.

5/ Fix #2 (shipped): after 10ms, signal the thread. If the instruction is safe, rewrite the context to "call" asyncPreempt. Zero cost in the loop.

6/ The signal is SIGURG, chosen because it's useless for its real job. Out-of-band TCP is dead, so it can fire spuriously and nothing breaks. The bill: more EINTR.
