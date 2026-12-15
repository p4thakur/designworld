---
date: 2026-12-15
company: Linux ext4 (delayed allocation + auto_da_alloc heuristic)
topic: write-temp-then-rename is atomic but not durable. ext4 delayed allocation defers block allocation until writeback (dirty pages eligible after dirty_expire_centisecs = 3000, i.e. 30s) while the journal commits metadata at least every 5s (commit= default), so a rename can be committed before the new file's data has blocks, and a crash leaves a zero-length file. The ext4 docs call such apps "broken" yet ship auto_da_alloc (on by default), which detects replace-via-rename and replace-via-truncate and forces allocation so data=ordered writes the data before the rename commits. The code shows the edges. The rename check is `if (new.inode && ...)`, so it only fires when the target already exists. ext4_alloc_da_blocks() is filemap_flush(), which starts I/O without waiting. The guarantee holds only for data=ordered. The correct pattern is fsync(tmp), rename, fsync(dir).
category: storage
post_type: contrarian
opening_style: challenge_assumption
slug: ext4-delalloc-auto-da-alloc-rename-heuristic
---

## Sources

- Linux kernel, [`Documentation/admin-guide/ext4.rst`](https://raw.githubusercontent.com/torvalds/linux/master/Documentation/admin-guide/ext4.rst). Primary. `auto_da_alloc(*)`, where (*) marks the default: "Many broken applications don't use fsync() when replacing existing files via patterns such as fd = open("foo.new")/write(fd,..)/close(fd)/rename("foo.new", "foo"), or worse yet, fd = open("foo", O_TRUNC)/write(fd,..)/close(fd). If auto_da_alloc is enabled, ext4 will detect the replace-via-rename and replace-via-truncate patterns and force that any delayed allocation blocks are allocated such that at the next journal commit, in the default data=ordered mode, the data blocks of the new file are forced to disk before the rename() operation is committed. This provides roughly the same level of guarantees as ext3, and avoids the "zero-length" problem." `commit=nrsec`: "maximum age of the running transaction ... The default value is 5 seconds ... Note that due to delayed allocation even older data can be lost on power failure since writeback of those data begins only after time set in /proc/sys/vm/dirty_expire_centisecs." `delalloc(*)`: "Defer block allocation until just before ext4 writes out the block(s)." data=ordered: "All data are forced directly out to the main file system prior to its metadata being committed to the journal."
- Linux kernel, [`fs/ext4/namei.c`](https://raw.githubusercontent.com/torvalds/linux/master/fs/ext4/namei.c), `ext4_rename()`. Primary. `if (new.inode && !test_opt(new.dir->i_sb, NO_AUTO_DA_ALLOC)) ext4_alloc_da_blocks(old.inode);`, called before `ext4_journal_start()` for the rename.
- Linux kernel, [`fs/ext4/inode.c`](https://raw.githubusercontent.com/torvalds/linux/master/fs/ext4/inode.c). Primary. `ext4_alloc_da_blocks()`: "For now, though, we'll cheat by calling filemap_flush(), which will map the blocks, and start the I/O, but not actually wait for the I/O to complete." Truncate path: `if (inode->i_size == 0 && !test_opt(..., NO_AUTO_DA_ALLOC)) ext4_set_inode_state(inode, EXT4_STATE_DA_ALLOC_CLOSE);`
- Linux kernel, [`fs/ext4/file.c`](https://raw.githubusercontent.com/torvalds/linux/master/fs/ext4/file.c), `ext4_release_file()`. Primary. Calls `ext4_alloc_da_blocks(inode)` when `EXT4_STATE_DA_ALLOC_CLOSE` is set.
- Linux kernel, [`mm/page-writeback.c`](https://raw.githubusercontent.com/torvalds/linux/master/mm/page-writeback.c). Primary. `dirty_writeback_interval = 5 * 100`, `dirty_expire_interval = 30 * 100` (centiseconds).
- Linux man-pages, [`fsync(2)`](https://raw.githubusercontent.com/mkerrisk/man-pages/master/man/man2/fsync.2). Primary. "Calling fsync() does not necessarily ensure that the entry in the directory containing the file has also reached disk. For that an explicit fsync() on a file descriptor for the directory is also needed."
- Background only, not quoted in the post: Ubuntu Launchpad bug 317781, "Ext4 data loss" (2009). Kernel bugzilla 103111 (2015 reports of zero-length files despite auto_da_alloc). These came up in web search results. The hosts weren't reachable from this session, so no claims in the post rely on them.

**Key primary-source detail:** the rename heuristic is a single condition, `if (new.inode && ...)`. It only fires when the rename *replaces* an existing file, so writing to a fresh name gets no protection. Its "force allocation" is `filemap_flush()`, which the source comment admits is a "cheat" that starts I/O but doesn't wait. The docs promise ordering only "in the default data=ordered mode."

Derived/interpretive (the author's reading, not stated verbatim by a source): the crash window combines the 5s commit maximum with the 30s dirty-expire default. The claims that "the heuristic made the wrong code pass more often" and that correctness "depends on which guess it makes" are the author's framing. The four-call pattern (write, fsync file, rename, fsync dir) is the standard conclusion from fsync(2) plus the ext4 docs.

## LinkedIn Post

rename() is atomic. That's why write-to-temp-then-rename is the "safe" way to update a file.

Atomic isn't durable. On ext4, the gap between the two is wide enough to leave you with a zero-length file.

The mechanism is delayed allocation. write() copies data into the page cache, but ext4 picks no disk blocks until writeback. Dirty pages only become eligible for writeback after 30s (dirty_expire_centisecs = 3000). The journal commits metadata at least every 5s.

So: write foo.new, close it, rename it over foo. Within 5 seconds the rename is committed. The new data may still have no blocks. Crash in that window and foo is empty. The old contents are gone and the new ones never landed.

POSIX never promised otherwise. The contract is fsync(). The fsync(2) man page goes further: syncing the file doesn't guarantee the directory entry reached disk. That needs an fsync on the directory too.

The ext4 docs are blunt about whose fault this is. The mount option's description opens with: "Many broken applications don't use fsync() when replacing existing files."

Then ext4 fixed it for them anyway.

auto_da_alloc is on by default and detects two patterns. Rename over an existing file: ext4_rename() calls ext4_alloc_da_blocks() on the source before the rename is journaled. Truncate to zero, then close: the inode gets flagged and its blocks are allocated on release. In data=ordered mode, the data then goes to disk before the rename commits. "Roughly the same level of guarantees as ext3," per the docs.

Read the code and the edges show up. The rename check is if (new.inode && ...), so it fires only when the target already exists. Writing to a fresh name gets no help. ext4_alloc_da_blocks() is filemap_flush(), which starts the I/O but doesn't wait for it. And the ordering promise applies only to data=ordered. Mount with data=writeback or noauto_da_alloc and the zero-length problem is back.

Why do we keep writing rename-without-fsync? Because it works. On your laptop and in CI, nothing crashes inside a 5-second window. The heuristic made the wrong code pass more often, and that made it harder to see as wrong.

The real cost: your filesystem now pattern-matches syscall sequences to guess what you meant. Your correctness depends on which guess it makes.

The boring version is the right one: write tmp, fsync(tmp), rename, fsync(dir). Four calls. Anything shorter is a bet on someone else's heuristic.

#Linux #Storage #SystemsProgramming #DistributedSystems

## Twitter Version

1/ rename() is atomic. People hear "atomic" and assume "crash-safe." On ext4 those aren't the same thing.

2/ Delayed allocation: write() lands in page cache and no blocks get picked. Dirty data waits up to 30s for writeback. The journal commits the rename within 5s. Crash in between and you get a zero-length file.

3/ ext4's own docs: "Many broken applications don't use fsync() when replacing existing files." Then it ships auto_da_alloc, on by default, to cover for them.

4/ Read ext4_rename(): `if (new.inode && ...)`. It only fires when you overwrite an existing file. A fresh name gets nothing. And the "force" is filemap_flush(): start I/O, don't wait. Only data=ordered gets the guarantee.

5/ The heuristic made broken code pass more often, which made it harder to see that it's broken.

6/ write tmp → fsync(tmp) → rename → fsync(dir). Four calls. Anything shorter is a bet on someone else's guess.
