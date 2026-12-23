---
date: 2026-12-23
company: PostgreSQL (asynchronous I/O, io_method)
topic: Postgres 18 (2025-09-25) added AIO with io_method=worker as the default (3 worker processes doing synchronous reads from a shared-memory queue), not io_uring. io_uring needs a liburing build, creates one ring (one fd) per possible process in the postmaster at startup (hint - ulimit -n >= procs + max_files_per_process, default 1,000), and is blocked by Docker 25 / containerd 2.0 default seccomp (EPERM, while Postgres' hint points at io_uring_disabled). The deeper reason - Postgres uses buffered I/O, io_uring executes it in process context so the page-cache copy happens on the issuing backend's core, while workers parallelize the copy. PG 19 (2026-11-19) sets IOSQE_ASYNC for buffered reads with >4 in flight or >= 4 blocks, and autoscales workers 2-8; worker stays default.
category: databases
post_type: contrarian
opening_style: challenge_assumption
slug: postgres-18-aio-worker-default-over-io-uring
---

## Sources

- PostgreSQL 18 docs, `config.sgml` ([REL_18_STABLE](https://raw.githubusercontent.com/postgres/postgres/REL_18_STABLE/doc/src/sgml/config.sgml)). Primary. `io_method`: worker / io_uring ("requires a build with --with-liburing") / sync, "The default is worker." `io_workers` default 3. `io_max_concurrency` -1, capped at 64. `max_files_per_process` default "one thousand files".
- PostgreSQL 18 `postgresql.conf.sample` ([REL_18_STABLE](https://raw.githubusercontent.com/postgres/postgres/REL_18_STABLE/src/backend/utils/misc/postgresql.conf.sample)). Primary. `effective_io_concurrency = 16`, `io_method = worker`, `io_workers = 3`.
- PostgreSQL release notes, `release-18.sgml` ([REL_18_STABLE](https://raw.githubusercontent.com/postgres/postgres/REL_18_STABLE/doc/src/sgml/release-18.sgml)). Primary. Release 18 dated 2025-09-25; AIO subsystem by Andres Freund, Thomas Munro, Nazir Bilal Yavuz, Melanie Plageman (commits 247ce06b8 "aio: Add io_method=worker" 2025-03-18, c325a7633 "aio: Add io_method=io_uring" 2025-03-26). Release 18.7 (2026-11-12): fix io_uring resource leakage across crash restarts, eventually "too many open files"; "only an issue when using io_method=io_uring, which is not the default."
- `src/backend/storage/aio/method_worker.c` ([REL_18_STABLE](https://raw.githubusercontent.com/postgres/postgres/REL_18_STABLE/src/backend/storage/aio/method_worker.c)). Primary. "IO workers consume IOs from a shared memory submission queue, run traditional synchronous system calls, and perform the shared completion handling immediately." "available in all builds on all operating systems, and is the default." Wakeup fan-out of 2.
- `src/backend/storage/aio/method_io_uring.c` ([REL_18_STABLE](https://raw.githubusercontent.com/postgres/postgres/REL_18_STABLE/src/backend/storage/aio/method_io_uring.c)). Primary. "one io_uring instance for each backend ... created in postmaster, during startup, to allow other backends to process IO completions". RLIMIT_NOFILE comment. Error hints: EPERM, "Check if io_uring is disabled via /proc/sys/kernel/io_uring_disabled."; EMFILE, "Consider increasing \"ulimit -n\" to at least %d." with TotalProcs + max_files_per_process.
- `src/backend/storage/aio/README.md` ([REL_18_STABLE](https://raw.githubusercontent.com/postgres/postgres/REL_18_STABLE/src/backend/storage/aio/README.md)). Primary. Buffered I/O is "bottlenecked by the operating system having to copy data from the kernel's page cache to postgres buffer pool using the CPU"; bufmgr completion callback "needs to verify the page looks valid".
- `debug_io_direct` in PG 19 `config.sgml` ([REL_19_STABLE](https://raw.githubusercontent.com/postgres/postgres/REL_19_STABLE/doc/src/sgml/config.sgml)). Primary. Default empty; "Currently this feature reduces performance, and is intended for developer testing only." Also `io_min_workers` default 2, `io_max_workers` default 8.
- `method_io_uring.c` ([REL_19_STABLE](https://raw.githubusercontent.com/postgres/postgres/REL_19_STABLE/src/backend/storage/aio/method_io_uring.c)), `pgaio_uring_should_use_async()`. Primary. "io_uring executes IO in process context if possible ... copying between page cache and userspace memory happens in the foreground ... When executing a lot of buffered IO this causes io_uring to be slower than worker mode, as worker mode parallelizes the copying." Sets IOSQE_ASYNC for buffered reads when more than 4 IOs are in flight or io_size >= BLCKSZ * 4; never for direct I/O ("io_uring will never execute direct IO synchronously during submission"); not for writes.
- `release-19.sgml` ([REL_19_STABLE](https://raw.githubusercontent.com/postgres/postgres/REL_19_STABLE/doc/src/sgml/release-19.sgml)). Primary. Release date 2026-11-19. a9ee66881 "aio: io_uring: Trigger async processing for large IOs" (Andres Freund); d1c01b79d worker autoscaling (Thomas Munro): io_min_workers, io_max_workers, io_worker_idle_timeout, io_worker_launch_interval.
- Linux `Documentation/admin-guide/sysctl/kernel.rst` ([master](https://raw.githubusercontent.com/torvalds/linux/master/Documentation/admin-guide/sysctl/kernel.rst)). Primary. `io_uring_disabled`: 0 is the default; 1/2 make io_uring_setup() fail with -EPERM.
- Moby default seccomp profile, [v24.0.9](https://raw.githubusercontent.com/moby/moby/v24.0.9/profiles/seccomp/default.json) lists io_uring_enter/register/setup; [v25.0.0](https://raw.githubusercontent.com/moby/moby/v25.0.0/profiles/seccomp/default.json) does not; `defaultAction: SCMP_ACT_ERRNO`, `defaultErrnoRet: 1` (EPERM). Primary.
- containerd `contrib/seccomp/seccomp_default.go`, [v1.7.27](https://raw.githubusercontent.com/containerd/containerd/v1.7.27/contrib/seccomp/seccomp_default.go) lists io_uring syscalls, [v2.0.0](https://raw.githubusercontent.com/containerd/containerd/v2.0.0/contrib/seccomp/seccomp_default.go) does not. Primary.

**Key primary-source detail:** the Postgres 19 source admits in a comment that, for buffered I/O, io_uring is slower than worker mode because io_uring performs the page-cache copy in the submitting process while workers parallelize it; the fix is to force io_uring onto its own kernel worker threads (IOSQE_ASYNC).

Derived/interpretive (author's): "32kB" assumes the default 8kB BLCKSZ. "Almost every read is a copy" assumes default settings (no debug_io_direct). The containerd/Docker seccomp only applies when the runtime-default profile is in effect (Kubernetes pods are Unconfined unless RuntimeDefault is set). "A 2005 answer to a 2019 kernel feature" is the author's framing (io_uring landed in Linux 5.1). Not benchmarked in this session; the performance claim is from the Postgres source comment and the linked hackers benchmarking.

## LinkedIn Post

Postgres finally got async I/O in version 18. You would expect io_uring to be the default. It isn't, and the source code makes a good case that it shouldn't be.

The default is io_method=worker: three background processes that pull read requests off a shared-memory queue and run plain, synchronous reads. It looks like a 2005 answer to a 2019 kernel feature.

io_uring is there, but only if your build was compiled with liburing. Then the practical problems show up.

Postgres creates one ring for every possible process, all of them in the postmaster at startup, so any backend can collect completions when the one that asked is busy. Every ring is a file descriptor. The error hint tells you to raise ulimit -n to at least your process count plus 1,000.

Then containers. Docker 25 dropped io_uring_setup, io_uring_enter and io_uring_register from its default seccomp profile, and containerd 2.0 did the same. The blocked call fails with EPERM, and Postgres' hint for EPERM points you at /proc/sys/kernel/io_uring_disabled, which defaults to 0.

But the deeper reason is a memcpy.

Postgres uses buffered I/O. Direct I/O exists as debug_io_direct, and the docs say it "reduces performance, and is intended for developer testing only." So almost every read is a CPU copying 8kB pages from the kernel page cache into shared_buffers.

io_uring runs I/O inside the calling process when it can. For buffered reads, that means the backend that asked does the copy itself, on its own core. In worker mode, the workers do the copies in parallel and run the completion work, like page verification, too. A comment in the Postgres 19 source says it plainly: with lots of buffered I/O, io_uring is "slower than worker mode, as worker mode parallelizes the copying."

The fix in 19 says a lot. For buffered reads with more than 4 I/Os in flight, or 32kB and up, Postgres now sets IOSQE_ASYNC, which hands the read to io_uring's own kernel worker threads. The modern path got faster by turning into a worker pool.

Postgres 19 shipped on November 19 with worker mode still the default, now scaling itself between 2 and 8 processes.

We reach for the newest kernel interface because we assume syscalls are the cost. Here the cost was the copy, and the boring design already spread it across cores.

#PostgreSQL #Databases #Linux #io_uring

## Twitter Version

1/ Postgres 18 shipped async I/O. The default isn't io_uring. It's 3 worker processes doing plain synchronous reads. That's not timidity, it's a memcpy.

2/ Postgres uses buffered I/O (direct I/O is "intended for developer testing only"). So every read is a CPU copying 8kB from the page cache into shared_buffers.

3/ io_uring runs that I/O inside the calling process. One backend, one core, doing all its own copies. Workers do the copies in parallel.

4/ Postgres 19's source says it outright: with lots of buffered I/O, io_uring is "slower than worker mode, as worker mode parallelizes the copying."

5/ The fix: past 4 in-flight reads or 32kB, set IOSQE_ASYNC and let io_uring's kernel threads do it. The fast path became a worker pool.

6/ Plus: one ring (one fd) per possible process, and Docker 25 / containerd 2.0 block io_uring by default. Worker is still the default in 19.
