---
date: 2026-12-28
company: Ceph (FileStore to BlueStore, Pacific deferred-write regression)
topic: FileStore stored RADOS objects as files on XFS; without btrfs checkpoints it required a write-ahead journal, so every write went to the journal and then to the file. Objects were hashed into nested directories that split at (filestore_split_multiple 2 × |filestore_merge_threshold| 10 + rand() % filestore_split_rand_factor 20) × 16 = 320-624 objects; the random factor exists "to avoid too many (expensive) Filestore splits occurring at once". Luminous 12.2.0 (2017-08-01) made BlueStore (raw block device, RocksDB metadata) the default; Quincy deprecated FileStore; Reef 18.2.0 (2023-08-07) does not support it. BlueStore keeps a deliberate double write for small HDD writes (deferred writes via the RocksDB WAL, bluestore_prefer_deferred_size_hdd). Pacific 16.2.0 (2021-03-31) changed three HDD defaults to fix RGW small-object space amplification: min_alloc_size_hdd 64K -> 4K, max_blob_size_hdd 512K -> 64K, prefer_deferred_size_hdd 32K -> 64K. _do_write_big caps blobs at max_bsize and _do_alloc_write deferred when l->length() <= prefer_deferred_size, so every HDD write was deferred. 16.2.6 (2021-09-16, pr#42773) changed it to < and added a has_chunk2defer check on allocated extent size.
category: storage
post_type: confessional
opening_style: cold_fact
slug: ceph-filestore-to-bluestore-deferred-write-regression
---

## Sources

- Ceph `src/os/filestore/FileStore.cc`, [v17.2.0](https://raw.githubusercontent.com/ceph/ceph/v17.2.0/src/os/filestore/FileStore.cc). Primary. Mount check: `if (!backend->can_checkpoint()) { if (!journal || !m_filestore_journal_writeahead)` prints "WARNING: no btrfs AND (no journal OR journal not in writeahead mode) ... For non-btrfs volumes, a writeahead journal is required to maintain on-disk consistency in the event of a crash." Journal mode selection: "enabling WRITEAHEAD journal mode: checkpoint is not enabled".
- Ceph `src/os/filestore/HashIndex.cc` and `HashIndex.h`, [v17.2.0](https://raw.githubusercontent.com/ceph/ceph/v17.2.0/src/os/filestore/HashIndex.cc). Primary. `must_split()`: `info.objs > ((unsigned)(abs(merge_threshold) * split_multiplier + settings.split_rand_factor) * 16)`; `settings.split_rand_factor = rand() % cct->_conf->filestore_split_rand_factor`.
- Ceph `doc/rados/configuration/filestore-config-ref.rst`, [v17.2.0](https://raw.githubusercontent.com/ceph/ceph/v17.2.0/doc/rados/configuration/filestore-config-ref.rst). Primary. `filestore_split_multiple` default 2, `filestore_merge_threshold` default -10 ("A negative value means to disable subdir merging"), `filestore_split_rand_factor` default 20: "A random factor added to the split threshold to avoid too many (expensive) Filestore splits occurring at once."
- Ceph `src/common/options.cc` at [v12.2.0](https://raw.githubusercontent.com/ceph/ceph/v12.2.0/src/common/options.cc), [v15.2.0](https://raw.githubusercontent.com/ceph/ceph/v15.2.0/src/common/options.cc), [v16.2.0](https://raw.githubusercontent.com/ceph/ceph/v16.2.0/src/common/options.cc). Primary. HDD defaults: `bluestore_min_alloc_size_hdd` 64K (12.2.0, 15.2.0) -> 4K (16.2.0); `bluestore_max_blob_size_hdd` 512K (12.2.0, 15.2.0) -> 64K (16.2.0); `bluestore_prefer_deferred_size_hdd` 32768 (12.2.0, 15.2.0) -> 64K (16.2.0). `filestore_merge_threshold` 10 in 12.2.0, -10 in 15.2.0.
- Ceph `src/common/options/global.yaml.in`, [main](https://raw.githubusercontent.com/ceph/ceph/main/src/common/options/global.yaml.in). Primary. `bluestore_prefer_deferred_size`: "Writes smaller than this size will be written to the WAL and then asynchronously written to the block (slow) device. This can be beneficial when using rotational media where seeks are expensive". FileStore options now marked "Deprecated".
- Ceph `src/os/bluestore/BlueStore.cc`, [v16.2.0](https://raw.githubusercontent.com/ceph/ceph/v16.2.0/src/os/bluestore/BlueStore.cc) vs [v16.2.6](https://raw.githubusercontent.com/ceph/ceph/v16.2.6/src/os/bluestore/BlueStore.cc). Primary. `_do_write_big`: `auto max_bsize = std::max(wctx->target_blob_size, min_alloc_size); ... uint32_t l = std::min(max_bsize, length);`. v16.2.0 `_do_alloc_write`: `if (l->length() <= prefer_deferred_size.load())` -> "write via deferred". v16.2.6: `has_chunk2defer |= (prealloc_pos_length < prefer_deferred_size_snapshot);` and `if (has_chunk2defer && l->length() < prefer_deferred_size_snapshot)`.
- Ceph Pacific release notes, [doc/releases/pacific.rst](https://raw.githubusercontent.com/ceph/ceph/main/doc/releases/pacific.rst). Primary. v16.2.6: "a fix for the deferred write regression, which led to excessive RocksDB flushes and compactions. Previously, when `bluestore_prefer_deferred_size_hdd` was equal to or more than `bluestore_max_blob_size_hdd` (both set to 64K), all the data was deferred..."; changelog "os/bluestore: make deferred writes less aggressive for large writes (pr#42773, Igor Fedotov, Adam Kupczyk)".
- Ceph BlueStore config reference, [main](https://raw.githubusercontent.com/ceph/ceph/main/doc/rados/configuration/bluestore-config-ref.rst). Primary. "In Mimic and earlier releases, the default values were 64KB for rotational media (HDD) and 16KB for non-rotational media (SSD). The Octopus release changed the default value for non-rotational media (SSD) to 4KB, and the Pacific release changed the default value for rotational media (HDD) to 4KB. These changes were driven by space amplification that was experienced by Ceph RADOS Gateway (RGW) deployments that hosted large numbers of small files". Also: min_alloc_size "is the least amount of capacity that even a tiny RADOS object can consume", and amplification applies per replica.
- Luminous, Quincy, Reef release notes and `doc/releases/releases.yml` ([main](https://raw.githubusercontent.com/ceph/ceph/main/doc/releases/releases.yml)). Primary. Luminous: "The new *BlueStore* backend for *ceph-osd* is now stable and the new default for newly created OSDs ... without the use of an intervening file system like XFS." Quincy: "Filestore has been deprecated in Quincy." Reef: "FileStore is not supported in Reef." Dates: 12.2.0 2017-08-01, 16.2.0 2021-03-31, 16.2.6 2021-09-16, 18.2.0 2023-08-07.
- Not reachable from this session: the SOSP '19 paper "File Systems Unfit as Distributed Storage Backends: Lessons from 10 Years of Ceph Evolution" (pdl.cmu.edu, arxiv.org, acm.org blocked by network policy). No numbers from it are used.
- No local reproduction: Ceph was not built or run in this session. The 4 MB example is arithmetic from the v16.2.0 code (4 MB / 64K max_bsize = 64 blobs, each <= 64K prefer_deferred_size).

**Key primary-source detail:** Pacific 16.2.0 changed `bluestore_max_blob_size_hdd` from 512K to 64K in the same release that raised `bluestore_prefer_deferred_size_hdd` from 32K to 64K. Because `_do_write_big` caps every blob at `max_bsize` and v16.2.0 deferred on `<=`, the two equal values made every HDD write go through the RocksDB WAL until 16.2.6 changed the comparison to `<`.

Derived/interpretive (author's): "Hashing fills every directory at the same rate" is the author's reading of why splits clustered (the docs only say the random factor avoids splits "occurring at once"). "Five and a half months" is 2021-03-31 to 2021-09-16. "A 1 KB S3 object took 64 KB on each of 3 replicas" follows the docs' min_alloc_size explanation applied to the old 64 KB default. The closing reflection is the author's.

## LinkedIn Post

Until August 2017, Ceph stored every object as a file on a local filesystem. On XFS, every write was written twice.

Building on a filesystem was the sensible call. XFS was mature, fast, and someone else's problem. FileStore only had to map objects to files.

The cracks were in what POSIX doesn't give you. No multi-operation transactions, so anything but btrfs needed a write-ahead journal. FileStore's own mount warning says it: "For non-btrfs volumes, a writeahead journal is required to maintain on-disk consistency." Data went to the journal, then to the file.

No cheap sorted listing either, so objects were hashed into nested directories. A directory split once it held more than (2 × 10 + rand() % 20) × 16 objects: somewhere between 320 and 624. The random term exists, per the docs, "to avoid too many (expensive) Filestore splits occurring at once." Hashing fills every directory at the same rate.

Luminous (12.2.0, August 2017) made BlueStore the default: raw block device, metadata in RocksDB, no filesystem in between. Quincy deprecated FileStore. Reef (2023) dropped it.

Here's the part I respect. BlueStore kept a double write, on purpose. On HDDs, writes smaller than bluestore_prefer_deferred_size go to the RocksDB WAL first and reach the disk later, because a seek costs more than the bytes.

Then Pacific 16.2.0 (March 2021) fixed a space problem. With 64 KB HDD allocation units, a 1 KB S3 object took 64 KB on each of 3 replicas. Pacific changed three HDD defaults together: min_alloc_size 64K → 4K, max_blob_size 512K → 64K, prefer_deferred_size 32K → 64K.

The write path cuts big writes into blobs of at most max_blob_size, then defers a blob if length <= prefer_deferred_size. With both at 64K, every HDD write qualified. A 4 MB write became 64 deferred chunks: all 4 MB into RocksDB, then all 4 MB again to disk.

16.2.6 (September 2021) changed <= to < and gated deferral on the allocation actually being small. Five and a half months.

FileStore's double write was never really the mistake. Having no say in it was. BlueStore turned it into a dial, and three reasonable defaults, changed in one release, turned it all the way up.

#Ceph #Storage #SystemDesign #DistributedSystems

## Twitter Version

1/ Until 2017, Ceph stored every object as a file on XFS. POSIX has no multi-op transactions, so FileStore needed a write-ahead journal: every write landed twice.

2/ Directories split at (2×10 + rand()%20)×16 objects, 320-624. The rand() is there "to avoid too many (expensive) Filestore splits occurring at once."

3/ BlueStore (default since Luminous) skips the filesystem: raw disk, RocksDB metadata. But it keeps a double write on purpose: small HDD writes go to the WAL first, because seeks cost more than bytes.

4/ Pacific 16.2.0 set max_blob_size_hdd and prefer_deferred_size_hdd both to 64K. Code: defer if length <= prefer_deferred_size. Every HDD write qualified.

5/ 16.2.6 changed <= to <. Five and a half months. The double write was never the mistake. Losing control of it was.
