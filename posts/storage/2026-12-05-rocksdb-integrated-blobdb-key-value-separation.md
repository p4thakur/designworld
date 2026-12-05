---
date: 2026-12-05
company: RocksDB (Meta) — Integrated BlobDB
topic: RocksDB rebuilt BlobDB (WiscKey-style key-value separation) inside the engine in 2020 (experimental in 6.18.0, 2021-02-19). Blob files are built by background flush/compaction jobs, tracked in the MANIFEST, covered by WAL/sync-write guarantees, and part of the Version. On a 1TB benchmark, overwrite write amp fell from 6.1-6.8 (leveled) to 1.4-1.7, throughput rose 2.1-3.5x and write stalls (~40-70% of the run for leveled/universal) disappeared except at 1MB values. Catch: blob GC is off by default and the forced-GC path is a no-op at the default force threshold of 1.0, so write amp is traded for space amp.
category: storage
post_type: structured
opening_style: the_decision
slug: rocksdb-integrated-blobdb-key-value-separation
---

## Sources

- RocksDB blog, ["Integrated BlobDB"](https://github.com/facebook/rocksdb/blob/main/docs/_posts/2021-05-26-integrated-blob-db.markdown) (Levi Tamasi, 2021-05-26; also at rocksdb.org/blog/2021/05/26/integrated-blob-db.html). Primary.
  - Legacy BlobDB "supported only FIFO and TTL based use cases that can tolerate some data loss", used a `StackableDB`-based interface (`rocksdb::blob_db::BlobDB`), and wrote blobs "*in the application thread*", requiring synchronization, foreground compression and "flushing the blob file after each blob". "In 2020, we decided to rearchitect BlobDB from the ground up."
  - New design offloads blob file building "to RocksDB's background jobs, i.e. flushes and compactions"; "any given blob file is now written by a single background thread"; blob files tracked in the MANIFEST; WAL/synchronous write options apply to blobs; Version generalized to include live blob files, keeping reads mostly lock-free.
  - Benchmark: 18-core Skylake DE @1.6GHz, 64GB RAM, 2x1.88TB M.2 SSD RAID0, RocksDB equivalent to 6.18.1, 1TB of raw values, six value sizes 1KB-1MB, 16 writer threads for overwrite.
  - Overwrite: BlobDB write amp 1.4-1.7, "75-78% lower" than leveled (6.1-6.8), "70-77% lower" than universal (5.7-6.2). Leveled and universal "stall between ~40% and ~70% of the time"; "BlobDB is stall-free except for the largest value size tested (1 MB)"; throughput "2.1x to 3.5x higher" than leveled, "1.6x to 3.0x higher" than universal.
  - Point lookup/write mix: BlobDB 1.4-1.8 vs leveled 10.8-12.5 ("83-88% lower"). Range scan/write mix: leveled 13.6-14.9 ("88-90% lower").
  - Initial load: full compaction "with 1 MB values, more than a hundred times faster"; initial load overall "2.3x to 4.7x faster"; write amp 1.0-1.02 vs 1.6.
  - Reads: "BlobDB meets or exceeds the read performance of leveled compaction, except for workloads involving range scans at the two smallest value sizes tested (1 KB and 4 KB)."
  - Legacy vs integrated (1KB values, single-threaded load): "4.6x faster" without WAL, "2.3x faster" with WAL.
  - `blob_garbage_collection_age_cutoff` default 0.25 = "blobs residing in the oldest 25% of blob files should be relocated by GC."
- RocksDB [`include/rocksdb/advanced_options.h`](https://github.com/facebook/rocksdb/blob/main/include/rocksdb/advanced_options.h). Primary. Defaults: `enable_blob_files = false`, `min_blob_size = 0` ("A value of zero for this option means that all values are stored in blob files"), `blob_file_size = 1ULL << 28` (256 MB), `blob_compression_type = kNoCompression`, `enable_blob_garbage_collection = false`, `blob_garbage_collection_age_cutoff = 0.25`, `blob_garbage_collection_force_threshold = 1.0`.
- RocksDB [`db/version_set.cc`](https://github.com/facebook/rocksdb/blob/main/db/version_set.cc), `VersionStorageInfo::ComputeFilesMarkedForForcedBlobGC()`: returns immediately unless `enable_blob_garbage_collection && blob_garbage_collection_age_cutoff > 0.0 && blob_garbage_collection_force_threshold < 1.0`. Primary.
- RocksDB [`HISTORY.md`](https://github.com/facebook/rocksdb/blob/main/HISTORY.md), 6.18.0 (2021-02-19): "A new, experimental version of BlobDB (key-value separation) is now available ... there is no support for migrating a database created by the old implementation." Primary.
- WiscKey: Lu et al., ["WiscKey: Separating Keys from Values in SSD-conscious Storage"](https://www.usenix.org/system/files/conference/fast16/fast16-papers-lu.pdf), FAST '16 (cited by the RocksDB post). Primary.

**Key primary-source detail:** With default options, the forced blob GC path in `ComputeFilesMarkedForForcedBlobGC()` is unreachable: it bails out unless `blob_garbage_collection_force_threshold < 1.0`, and the default is exactly 1.0 (and `enable_blob_garbage_collection` itself defaults to false). A blob file is only removed once it "contain[s] nothing but garbage", so with 256MB files a single live blob keeps the whole file on disk.

Derived/interpretive (the author's reading, not stated verbatim by a source): "one live value pins the whole file" is a consequence of the whole-file deletion rule plus the 256MB default size; "converts write amplification into space amplification" paraphrases the blog's description of age_cutoff as a write-amp vs space-amp trade-off; the 64KB value example and the "4 levels" in the diagram are illustrative, not from the benchmark; "it was never the sorting" is opinion.

---

## LinkedIn Post

RocksDB's team looked at large-value workloads and made a blunt call: stop sorting the values.

An LSM tree keeps data sorted by rewriting it. Every compaction reads files from one level, merge-sorts them, and writes them into the next. That's fine for a 100-byte value. At 64KB, the same payload gets dragged across the disk again and again just so its key stays in order.

They measured it. On an 18-core box with 1TB of raw values (1KB to 1MB each), a 16-thread overwrite workload hit write amplification of 6.1 to 6.8 with leveled compaction. Compactions couldn't keep up, so RocksDB throttled writers: leveled and universal both spent roughly 40-70% of the run in write stalls.

The idea wasn't new. WiscKey (FAST '16) proposed key-value separation: large values go into their own blob files, the LSM keeps only a small pointer. RocksDB even had a BlobDB. But it was bolted on top, with its own API, aimed at FIFO/TTL data that could tolerate loss, and it wrote blobs in the application thread, with locking, compression and a blob-file flush on every write.

So in 2020 they rebuilt it inside the engine. Blob files are now written by flush and compaction jobs, one background thread per file, tracked in the MANIFEST. WAL and sync-write guarantees now cover blobs. Blob files joined RocksDB's Version, so reads stay mostly lock-free.

Same benchmark, RocksDB ~6.18:
Overwrite write amp fell to 1.4-1.7, 75-78% below leveled. Throughput rose 2.1x to 3.5x, and BlobDB was stall-free at every value size except 1MB. With 1MB values, the initial-load compaction ran over 100x faster because it only sorted keys. Reads met or beat leveled, except range scans with 1KB and 4KB values.

The part that's easy to miss lives in advanced_options.h. enable_blob_files alone doesn't clean anything up. enable_blob_garbage_collection defaults to false. blob_garbage_collection_force_threshold defaults to 1.0, and the forced-GC code returns early unless it's below 1.0. Blob files are 256MB by default and get deleted only when every blob in them is garbage. One live value pins the whole file.

That's the real trade. Key-value separation doesn't remove write amplification. It converts it into space amplification and hands you the dial: which share of the oldest files to relocate (default 0.25) and how much garbage to tolerate before forcing it.

An LSM's cost was never the sorting. It was dragging bytes that didn't need sorting along for the ride.

#RocksDB #Storage #Databases #SystemDesign

---

## Twitter Version

RocksDB looked at large values in an LSM and decided: stop sorting them.

Leveled compaction rewrote 1KB-1MB values at every level. Overwrite write amp: 6.1-6.8. Writers stalled ~40-70% of the run.

Integrated BlobDB (2020 rebuild, WiscKey idea): values go to blob files once, at flush. The LSM only re-sorts keys + pointers.

Result: write amp 1.4-1.7, 2.1-3.5x throughput, no stalls below 1MB values.

The fine print: blob GC is off by default, and forced GC is a no-op at the default threshold of 1.0. You traded write amp for space amp. Tune the dial.
