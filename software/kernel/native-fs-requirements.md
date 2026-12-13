# What a native file system must implement: the page cache, mapping and exec path

The implementation contract for a native IRIX file system: a new copy-on-write design, a ZFS port and an adapter for a Linux file system all meet the same interfaces. A stacked file system such as `lofs` (or a union file system built the same way) works by handing every file operation to a lower XFS vnode, which owns the pages. A native file system has no lower vnode, so it has to do those jobs itself. This page pins what "those jobs" are, what `efs` and `xfs` prove is sufficient, how a new type gets into the kernel, and (section 6) which kernel services a file system calls for buffers, pages, threads, memory pressure and allocation.

Companion pages: [native-fs-flush-and-loading.md](native-fs-flush-and-loading.md) (the disk write-cache gap, the write-fault hook, chunk binding and run-time loading), [vfs-layering.md](vfs-layering.md) (the 56-slot table, `lofs`, the type switch, what an XFS vnode requires), [network-dataplane-and-vfs.md](network-dataplane-and-vfs.md) section 3, [kernel-tracing-and-modules.md](kernel-tracing-and-modules.md) (module loader), [module-interfaces.md](module-interfaces.md) (symbols a module can call, interrupt stack). This page does not repeat them.

## 0. Evidence and grades

Grades are those of [AGENTS.md](../../AGENTS.md): Established = read in the named routine, table or file; Inferred = a reasoned reading, with the reasoning; Unknown = not settled, with what would settle it. Nothing was run. No guest was started; every statement about run time is a reading of code.

**Which kernel.** The routines below were read in the 6.5.30 IP35 kernel that ships on the maintenance-overlay media as the miniroot kernel (`boot/6.5.30/unix.IP35`, 14,238,624 bytes, SHA-256 starting 8404e226). It is not the installed-system kernel that [vfs-layering.md](vfs-layering.md) cites: that file hashes differently (412a1aae) and every address differs (for example this kernel puts `xfs_vnodeops` at 0xc000000001665e00 and `efs_vnodeops` at 0xc000000001667290). Both are 6.5.30 builds with the same 56-slot vnode table and the same shape of switch; section 9 compares them directly and reads the installed one, and finds every layout on this page identical in both. Addresses on this page are for the miniroot kernel unless a sentence says otherwise. Names of file-local routines (`efs_strategy`, `chunkread` internals) come from the symbol tables of the archive members on the same media (`efs.a`, `xfs.a`, `os.a`, `kernel.o` under the IP35 boot directory), placed in the kernel by matching one exported symbol per member; the kernel's own debug records are in an older DWARF form that `dwarfdump` reads (the first draft did not decode them; section 9 does). The member names (`efs_vnodeops`, `fault`, `getpages`) are object names, not source paths. The IP30 kernel is not held in the media extract, so IP30 statements are Unknown unless stated. IP27 was spot-checked in one place (section 6.3).

Names of the public vnode interface (argument names, `B_READ`, `VOP_READ`) are hints. Register positions, offsets and numeric values are read.

## 1. The answer in one table

The VM never asks a file system for "a page". It asks for a **read**, and the file system answers by filling the shared page cache through the generic chunk layer, which in turn calls the file system's **bmap** and **strategy**. A native file system must therefore implement the following itself. Everything not listed can be a generic `fs_*` default, as `efs` shows.

| Slot | Must a native file system fill it? | Why (the VM caller) | Grade |
|---|---|---|---|
| read (+24) | **Yes, with a page-fault mode.** A read whose uio has segment flag -1 must populate the cache and copy nothing. | The page-fault handler calls it on a cache miss | Established (call, flag value, no-copy in `uiomove`, `xfs_read` branch); that the retry then hits is Inferred |
| bmap (+240) | **Yes**, if it uses the generic chunk layer (the only layer `efs` and `xfs` use) | The chunk layer, `pdremove`, `swapadd` call it | Established (sites, registers); record layout Established by offset, names Unknown |
| strategy (+248) | **Yes** | The chunk layer, `clusterwrite`, `bwrite` call it with a buf | Established |
| write (+32) | **Yes** (dirty data enters the cache through the same layer) | `vn_rdwr`, `write(2)`; mapped pages are turned into cache chunks by the VM (section 3.6) | Established for `efs`/`xfs`; the VM side Inferred |
| getattr (+56) | **Yes** (size at least) | The fault handler asks for the size to zero-fill past end of file; exec asks for mode and size | Established (calls); purpose Inferred |
| map (+256) | **Yes, but it may be trivial**: return 0 (`xfs`) or range-check (`efs`) | `execmap`, `mmap`, `swapctl` | Established |
| rwlock/rwunlock (+192/+200) | **Yes** | The fault handler wraps the whole file-backed fault in `rwlock(vp, 1)` ... `rwunlock(vp, 1)` | Established (call, constant 1 as mode); meaning of 1 Inferred |
| open, close, access, inactive, reclaim, lookup, directory slots, attributes, fid | Yes for a usable file system (ordinary VFS duties, [vfs-layering.md](vfs-layering.md) section 3.4); not specific to paging | | Established for `efs`/`xfs` |
| allocstore (+304) | **Optional, page-flag-gated**: called on a write fault only for a page whose descriptor word (+0x10) has bit 0x1000, which the chunk layer sets for pages over a hole or delayed-allocation `bmap` record | `pas_pfault` | Call Established; gate is a **page** flag, not a vnode flag (correction, see [native-fs-flush-and-loading.md](native-fs-flush-and-loading.md) 2); setter `vnode_pages_sethole` via `delalloc_found` Established |
| addmap (+264), delmap (+272) | **No** (`fs_noerr`) | One `delmap` call in `freepreg`; no `addmap` caller found | Established for the tables; "no addmap caller" is Unknown (see 7) |
| tosspages, flushinval_pages, flush_pages, invalfree_pages, pages_sethole (+384..+416) | **No**, use the generic `fs_*` routines, **provided pages live in the vnode page cache** | `fs_*` call `vnode_*` page-cache routines and the chunk layer | Established |
| commit (+424), readbuf (+432) | No (NFS-client and `xfs` extras) | `chunkcommit` and the chunk shake routines call `commit`; `readbuf` only `xfs` | Established |
| fcntl (+312) | Return an error for command 0x33 | `mmap` and exec ask a data-migration question with it; a nonzero reply means "not migrated" | Established for the call; meaning Inferred |
| realvp, dump, poll, cover, vnode_change, link_removed, strgetmsg, strputmsg | No (`fs_*` defaults) | | Established |

What the filesystem does not have to implement is the thing the question asked about: **there is no `getpage` or `putpage` slot in this release**. The 56 slots contain nothing of that name, and no routine in the kernel calls a page-in or page-out slot of the file system. Page-in is read-with-a-flag; page-out is `strategy` on buffers that the VM first moved into the chunk cache. Established (slot list; call-site scans in section 2).

## 2. Where the VM calls into a file system

The scan looked for the instruction shape every dispatch in this kernel has: load the behavior chain head at +0x60 of the vnode, the operations table at +0x10 of that descriptor, the slot, then `jalr`. Sites were then placed in routines using the member symbol tables. A call made through another instruction shape would be missed (grade the negative results Inferred).

| Slot | Callers found | What they are | Grade |
|---|---|---|---|
| read | `pas_vfault` (one site, 0xc00000000031d75c); `vn_rdwr` | page-fault fill; kernel reads (exec header, module loader) | Established |
| bmap | the chunk layer (static code between `fetch_chunk_lpage_scan` and `chunkread`, site 0xc000000000207e68); `pdremove` (0xc00000000020aa20); `swapadd` (0xc0000000002cf080) | map a cache chunk or swap-file block to disk | Established |
| strategy | `bwrite`, `clusterwrite`, `chunkhold`, `chunkread` (two sites), `chunkreread` (two sites), the chunk layer, and file systems' own forwarders (`efs_strategy`, `diostrat`, `udf_strategy`) | all block I/O on cached data | Established |
| map | `execmap` (0xc000000000312648), `mmap` internals (0xc0000000002af2b0), `swapctl` (0xc0000000002ce57c) | creating a mapping | Established |
| delmap | `freepreg` (0xc0000000002b241c) | unmapping a region | Established |
| allocstore | `pas_pfault` (0xc00000000031b06c) | write fault on a file page | Established |
| rwlock | `pas_vfault` (0xc00000000031dc24, mode argument 1), with 16 `rwunlock` sites on its exits | the fault holds the file lock for its duration | Established |
| getattr | `pas_vfault` (0xc00000000031d8e8: a mask word 0x80 on the stack, flag argument 0x280); `execmap` (three sites); `pas_addmmap`; `mmap` | size and mode | Established |
| setattr | `pas_vfault` (two sites, mask word 0x10000 at one of them); `pas_pfault` | probably an access-time update after a page-in | Call Established; purpose Unknown |
| fcntl | `mmap` internals (0xc0000000002af27c) and `check_dmapi_file` (0xc0000000003130bc), command 0x33, a 16-byte request {2, 0, flags 0x10} | data-migration state check; error return means "carry on" | Established for the call and the error-means-carry-on branch (0x3130d0); purpose Inferred from the routine name |
| tosspages, flushinval_pages, flush_pages, pages_sethole | file systems (`xfs_itruncate_start`, `xfs_fsync`, `xfs_reclaim`, `efs_fsync`, `efs_reclaim`, `efs_readi`) and `vn_reclaim` | the file system calls the page cache, not the reverse | Established |
| commit | `bdflush_wake_proc`, `chunkcommit`, `chunk_pshake`, `chunk_vshake` | write-back finishing for file systems that defer | Established |

Nothing in the page-fault routines (`pas_vfault`, `pas_pfault`) calls bmap or strategy directly. They reach the file system through `read`.

## 3. The contracts

### 3.1 Page-in is a read with segment flag -1

On a miss in the page cache `pas_vfault` drops its region locks, builds a uio on its own stack and calls the vnode's read slot. Read at 0xc00000000031d6c4 to 0xc00000000031d75c (Established): the iovec has one entry whose length is 0x4000 (one 16 KB base page, `_PAGESZ=16384` on this kernel); the uio's resid is 0x4000; its offset is the file offset of the faulting page; its segment-flag halfword (+0x18) is **-1** (0xffff), a value outside the 0, 1, 2 the other callers use (compare [vfs-layering.md](vfs-layering.md) section 3.2). The arguments after the uio are an I/O flag word, the credential from `get_current_cred`, and a last word (flid) from the stack. The flag word is built from a base value with 0x800 added when a region lock is held and 0x10000 added when a per-thread flag is set (section 9.4).

`uiomove` (0xc0000000002fa574): for segment 0 it uses `copyout`/`copyin`, for 2 the same, for 1 `memcpy`; **for any other value it advances the iovec, offset and resid without copying** (the branch at 0xc0000000002fa648 jumps straight to the bookkeeping). Established. So a file system that feeds its read data to `uiomove` or `biomove` copies nothing when asked with -1, and the cache is populated as a side effect.

`xfs_read` tests the same halfword against -1 (0xc0000000003baa94) and, when it is -1 and an I/O flag bit (0x10000) is set, takes the inode lock with `xfs_ilock_nowait` instead of waiting, returning 11 (EAGAIN) when it cannot; otherwise `xfs_rwlockf`. Established for the branches; the reason (a write whose user buffer is a mapping of the same file faults while its own iolock is held) is Inferred, and agrees with `xfs_enable_nested_locking`, which `xfs_write` and `xfs_mapped_biomove` call and which sets a flag in the current thread (section 6.5). `efs_read` has no such branch. Established (the halfword is not tested anywhere in `efs`).

What a native read slot has to do on this path, from `efs_readi` (0xc00000000040e738, 1136 bytes) and `xfs_read_file`: (1) check the file lock and size; (2) call its own bmap for the range with flags 1 and room for four records; (3) store the uio's 8-byte word at +0x30 into each returned record at +0x10; (4) call `chunkread(vp, records, count, cred)`, which returns a buf; (5) if the buf's flag word (+0x10) has bit 2 set, return the buf's error (+0x54) after `brelse`; (6) otherwise `biomove(buf, offset, length, rw=0, uio)`; (7) `brelse`. Established for `efs`; `xfs_read_file` has the same call list (`chunkread`, `biomove`, `brelse`, `geterror`, `xfs_iomap_read`). The +0x30 word of the uio is `uio_pmp`, a memory-placement policy pointer, and +0x10 of the record is `pmp` (section 9.3); the meaning of the policy itself is Unknown. Whether `chunkread` ever returns a short buffer that the loop must retry (the code tests a word at +0x6c of the buf) is Unknown.

After a page-in the handler calls the page cache again (`vnode_pfind`, 0xc00000000031d864) with the file's page index, tests two flag bits of the page it finds (mask 0xa must equal 8, at 0xc00000000031d888), asks for the size with getattr, and zeroes the part of the page beyond the end of file with `page_zero`. Established for the sequence; that this is the retry of the faulted lookup is Inferred. The same handler skips the cache lookup and goes straight to the read call when the vnode flag word (+0x10) has bit 0x100 set (0xc00000000031d848). Established; the flag's name and who sets it is Unknown.

### 3.2 bmap

Call shape (0xc000000000207e5c to 0xc000000000207e68 in the chunk layer; 0xc00000000020aa14 in `pdremove`; 0xc0000000002cf078 in `swapadd`): `bmap(descriptor, offset, count, flags, cred, records, &count)` with offset in a1, count a2, flags a3, credential t0, record array t1 and a count pointer t2; the callers pass flags 1 and initialise the count word to 2 or 4 (room for that many records). Established. `efs_bmap` (0xc000000000417078, 376 bytes) and `xfs_bmap` (440 bytes) have this shape; `efs_bmap` locks the inode, picks the extent or logical-block routine by an inode flag, zeroes the +0x10 word of every returned record, and unlocks. The chunk layer calls it with the byte offset equal to a 512-byte block number shifted left 9 (`dsll a1, s4, 9`), so offsets are in bytes. Established.

A record is **48 bytes** (0x30; `chunkread` steps by 0x30). `efs_bmapExtent` (0xc0000000004171f0, 992 bytes) writes: +0x00 (8 bytes), +0x08 (8), +0x18 (4), +0x1c (4), +0x20 (4), +0x24 (4), +0x28 (4), and the caller later fills +0x10 (8). Established by offset. The public interface calls the record a bmapval (disk block, file offset, length, buffer size and so on); the names and roles are settled in section 9.3 (the kernel's own debug records name the 48-byte structure and the chunk layer's use confirms the units).

### 3.3 strategy and the buf

`efs_strategy` (0xc000000000411618, 188 bytes) is the whole contract for a file system that sits on a block device: the descriptor's private pointer is the inode; the mount record's device vnode is two loads down the mount structure; if the buf's flag bit 0 is set (a read, `B_READ` Inferred) and 512 times the word at +0x58 (the buf's file offset in 512-byte units, see the table below) is not below the 64-bit word at +0xa0 of the file's inode record (read the same way by `efs_readi`; the file size, Inferred), it counts a statistic and calls `iodone(buf)` with no transfer; otherwise it calls **the device vnode's strategy slot with the same buf**. Established. `xfs_strategy` (32 bytes) enters `xfs_strat_core`, which converts delayed allocations and issues the I/O itself.

Buf fields read from `geterror`, `bioerror`, `biodone`, `bp_mapin`, `bp_mapout`, `biowait`, `efs_strategy`, `chunkread`'s callers. Offsets and values Established; the names are those of the kernel's own debug record of the buffer structure (section 9.2), with one correction to the first reading of this page, which took +0x58 for the block number: +0x58 is the file offset `b_offset` and the disk block is the separate `b_blkno` at +0x90 (the disk driver and the chunk layer read below):

| Offset | Size | Use |
|---|---|---|
| +0x10 | 8 | flag word. Bit 0x1 read; 0x2 done (set by `biodone`); 0x4 error; 0x40 cleared by `biodone` before it wakes the waiter; 0x200 asynchronous (release the buf on completion); 0x4000 and 0x8000: page-list data, and "mapped into kernel space" (`bp_mapin` requires 0x4000 set and 0x8000 clear, then sets 0x8000); bit 34 (1<<34): rate-guarantee path (`biodone` calls `grio2_iodone` or `grio_iodone`) |
| +0x54 | 4 | error number. `bioerror(buf, e)` sets it and the error flag (or clears the flag for 0); `geterror(buf)` returns it, or 5 if the flag is set and it is 0 |
| +0x58 | 8 | `b_offset`: the file offset in 512-byte units, the cache key of the chunk layer (`findchunk` compares it with the request range, together with the byte count at +0x68); `efs_strategy` shifts it left 9 to compare with the file size |
| +0x90 | 8 | `b_blkno`: the disk block, negative while none is assigned; the disk driver's strategy routine reads the block from here (and the byte count from +0x68), adds the partition start into +0x78 and writes the error to +0x54 and the residual to +0x6c |
| +0x74 | 4 | buffer size in bytes (`bp_mapin` divides by 16384 to count pages) |
| +0x80 | 8 | kernel virtual address of the data once mapped (`bp_mapin` stores it; `bp_mapout` reads it) |
| +0xa0 | 8 | the page list (`bp_mapin` and `biomove` walk it) |
| +0xb8 | semaphore | waited on by `biowait` (`psema`), released by `biodone` (`vsema`) |
| +0xc8 | 8 | completion callback: if nonzero `biodone` calls it with the buf and does **not** run the default completion (flag 0x2 is stored first) |

Completion contract (`biodone`, 0xc0000000002011b4): when the I/O finishes the strategy code calls `iodone(buf)` (a tail call of `biodone`) after setting the error with `bioerror` if needed; `biodone` runs the callback if there is one, else sets done, then if the asynchronous flag is set releases the buf (`brelse`), else clears the 0x40 flag and signals the semaphore so a `biowait` returns. Established. Allocation: `getrbuf` and `freerbuf` (raw bufs, used by `clusterwrite` and `xfs_strat_read`), `bp_mapin` and `bp_mapout`, and `ngeteblk` exist. Established as symbols; their argument lists were not read in full.

A strategy routine also has to deal with buffers whose data is a **page list** (flag 0x4000): `xfs_strat_read` calls `bp_mapin` before touching the data and `bp_mapout` after. Established. Whether disk drivers further down (`bdstrat`) accept a page list directly (it calls `bp_dcache_wbinval`) was not read.

The structure is 296 bytes (0x128), the word at +0x68 is the byte count `b_bcount`, +0x6c is the residual `b_resid`, +0x70 `b_remain`, and the device number is `b_edev` at +0x50 (section 9.2). Still Unknown: the full flag list (the debug records carry no macro values) and how `b_resid` is used by every driver. (`bdstrat`'s +0x3e0 spin-lock word is not in the buffer; it is in a different object.)

### 3.4 map and exec

`execmap` (0xc000000000312514, 876 bytes) calls the vnode's map slot with: a1 the file offset rounded down to a 16 KB boundary, a2 the length extended by the rounding, a3 the protection byte, t0 a flag word (the caller's flags ORed with 0x10, plus 2 or 0x201 depending on the vnode type and writability), t1 the credential, t2 a pointer to a vnode pointer pre-set to the file's vnode (the new-vnode out argument). Established. `mmap` (call at 0xc0000000002af2b0) uses the same registers. The routine proceeds with whatever vnode ends up in the out word (so a map slot may substitute a vnode that owns the pages, which is how `lofs_map` works). Established.

On a regular file (type 1) `execmap` then builds a 0x48-byte request on its stack (kind 6, base, length, protection, flag word, offset, the vnode) and calls slot +0x38 of the address-space object's operations (not a vnode operation) to attach the file as the region's backing vnode; the tail of the last page beyond the file is zeroed with `uzero`. Established for the shape. The vnode keeps its pages itself; after the attach the file system is not called again until a fault.

The map slots: `xfs_map` is `fs_noerr` (returns 0, the out word keeps the original vnode); `efs_map` (0xc0000000004116d4, 36 bytes) fails with 22 if offset plus length is above 0x7fffffff, otherwise returns 0 and leaves the out word alone. Established. **Minimum for a native file system: return 0.** Range-check if the file system has a size limit.

Exec itself needs only what a read-only mapped file needs, plus the header read: `exrdhead` reads the first bytes with `vn_rdwr` (the read slot, segment 1, no 0x800), so read must also serve kernel-space uios. Established for `vn_rdwr`; `exrdhead` found as a caller by [vfs-layering.md](vfs-layering.md). Exec's access, getattr, open and the text-busy question are read in section 9.4: the file system is asked for getattr, access, open with read mode and the header read, and no text-busy test exists in the kernel's exec or open paths.

### 3.5 Locking in the fault

`pas_vfault` calls the vnode's rwlock slot with mode 1 (0xc00000000031dc24) once the region locks are released and the vnode is known, and calls rwunlock with 1 on every exit (16 sites). Established. `efs_rwlock` (52 bytes) is `ilock` on the inode; `xfs_rwlock` takes the iolock. So the file system's lock taken by `rwlock` must be one the fault can take while the same thread may be inside a `write` on the same file; this is the nested-locking problem `xfs` solves with a per-thread flag (section 6.5) and a no-wait lock in read. A native file system must either allow recursive read locking from a fault, or fail the faulting read with a retry. Inferred (from the `xfs` handling; no deadlock was observed).

### 3.6 Dirty pages, write-back and the page cache

How data becomes dirty and reaches the disk, from the routines' call lists (Established for each call; the overall flow is Inferred):

- `write(2)` through the file system: `efs_writei` / `xfs_write_file` get a cache chunk with `getchunk` (new data) or `chunkread` (partial overwrite), `biomove` the user data in, then `bdwrite` (delayed write; it calls `buf_dirty_mark`) or `bwrite` (synchronous), and `brelse`.
- Delayed writes are pushed by the buffer-flush daemon: `bdflush_wake_proc` calls `dchunkpush_aged`, `chunk_vflush` and `clusterwrite`; `clusterwrite` gathers neighbours with `getrbuf` and calls the vnode's **strategy**. Dirty chunks sit on lists unlinked with `dchunkunchain`. Tunables `bdflush_interval` (100) and `bdflushr` (5) are in the master tunables.
- A second daemon, `pdflushdaemon`, calls `vfs_syncall`, which syncs every mounted file system through the `sync` slot of `vfsops` (Inferred that `vfs_syncall` uses that slot; the call was not followed).
- **Mapped pages**: the VM, not the file system, turns dirty mapped pages into cache chunks. `pas_msync` calls `msync1`, which calls `getmpages`; `writechunk` (reached from the page-out path and unmapping) calls `pdinsert` to put the page into the chunk cache; from there it is written like any chunk by the flush daemon through strategy. Established for the calls; the dirty test uses the processor's modify state (`pmap_modify` exists) and was not read: Unknown.
- The page cache is keyed by (vnode, page index): `vnode_pfind`, `vnode_pinsert`, `vnode_premove` (in the per-vnode cache object). A file system that keeps its own pages elsewhere has no generic `getpage` to fall back on and would have to feed the cache or replace the fault path, which it cannot do from a module (section 5 gives the constraint). Established for the names and the lookup; Inferred for the consequence.
- The five page-maintenance slots (toss, flush-and-invalidate, flush, invalidate-and-free, set-hole) are the `fs_*` routines in both `efs` and `xfs`. `fs_flush_pages` calls `remapf` (drops mappings of the range) then `vnode_flush_pages`, which calls `chunkpush`; `fs_tosspages` calls `remapf` then `vnode_tosspages` (`chunktoss`, `page_zero`, `pagefree_size`, `pcache_remove`). So **a file system that uses the chunk layer gets all of them free**, and one that does not cannot use them. Established.

### 3.7 allocstore and the page flag

The write-fault routine `pas_pfault` calls the vnode's allocstore slot with offset = page index shifted left 14 and length 0x4000, only on the branch at 0xc00000000031afe0 where the **page frame descriptor's** flag word (+0x10) has bit 0x1000 set. A nonzero return fails the fault with that error and frees the page (0xc00000000031b090 to 0xc00000000031b09c). Established. An earlier reading of this section took the tested word for a vnode flag; the register is the descriptor returned by `pdetopfdat_hold`. The bit means the page has no allocated backing store (a hole or delayed allocation). It is set by `vnode_pages_sethole`, which the chunk layer's `delalloc_found` reaches through the `pages_sethole` slot when a `bmap` record the lookup consumed is flagged as a hole or delayed allocation, or has disk block -1. Full account, evidence and what a copy-on-write file system does with it: [native-fs-flush-and-loading.md](native-fs-flush-and-loading.md) 2. `xfs_allocstore` reserves delayed-allocation space for the page; `efs` leaves the slot `fs_nosys` and its `bmap` never reports delayed allocation. A native copy-on-write file system that can fail a write for space must reserve in this call, or the failure appears at write-back where nothing can report it.

Vnode flag bits seen in these paths (all Inferred names or Unknown): +0x10 bit 0x100 (fault goes straight to read), 0x100000 (root of a file system, [vfs-layering.md](vfs-layering.md)), 0x4000000 (weak reference by vnode map). The vnode word also has a bit 0x1000, set by autofs and (on a mount argument) the NFS client; it is not the page bit above and its meaning is Unknown.

### 3.8 The IRIX mechanism for each paging duty

For an implementer who thinks in the usual paging terms. Each row names what the file system supplies and what the kernel supplies.

| Duty | IRIX mechanism | File system supplies | Kernel supplies |
|---|---|---|---|
| Fill a page on fault (readpage) | `read` slot with a no-copy uio (3.1) | `read`, `bmap`, `strategy` | fault handler, `chunkread`, `vnode_pfind`/`pdinsert`, buf completion |
| Read-ahead | the read loop asks `bmap` for up to four records; chunk layer batches | nothing extra | `chunkread` over the record array |
| Mark dirty on write | `getchunk`/`chunkread`, `biomove`, `bdwrite` | the write routine | chunk buffers, dirty lists |
| Mark dirty through a mapping | VM converts the page with `writechunk` at msync, unmap or page-out | nothing | `getmpages`, `writechunk`, `pdinsert` |
| Write-back (writepage/writepages) | flush daemons call `clusterwrite` which calls `strategy` | `strategy` (and `bmap` for clustering) | `bdflush_wake_proc`, `pdflushdaemon`, `chunkpush` |
| Reserve space for a mapped write | `allocstore` on the write fault | `allocstore`, which the chunk layer reaches for a page it flagged as a hole or delayed allocation (3.7) | `pas_pfault` |
| Truncate and invalidate | `fs_tosspages`, `fs_flushinval_pages`, `fs_pages_sethole` | calls them from setattr/truncate/reclaim | `vnode_tosspages`, `chunktoss`, `remapf` |
| Sync a range | `fs_flush_pages` from `fsync` | `fsync` | `vnode_flush_pages`, `chunkpush` |
| mmap | `map` slot, then region attach by the VM | `map` (return 0) | `mmap`, `execmap`, region code |
| Block mapping (get_block) | `bmap` | `bmap` | chunk layer, swap |

Established for the named routines and call relations; the division is Inferred where a row spans several routines.

## 4. What `efs` and `xfs` prove

Both are real native file systems, neither forwards, and both leave the page work to the generic layers. Counts are of slots whose table entry is not a generic `fs_*` routine, from the tables at the addresses above (Established).

| | `efs` (simplest) | `xfs` |
|---|---|---|
| Own routines in the 56 slots | 33 | 37 |
| read, write | `efs_read`/`efs_write` over `efs_readi`/`efs_writei` | `xfs_read`/`xfs_write` over `xfs_read_file`/`xfs_write_file` |
| bmap, strategy | `efs_bmap` (376 bytes) and `efs_strategy` (188 bytes, forwards to the device vnode) | `xfs_bmap`, `xfs_strategy` (32 bytes over `xfs_strat_core`) |
| map, addmap, delmap | `efs_map` (range check), `fs_noerr`, `fs_noerr` | `fs_noerr` for all three |
| open | `fs_noerr` | `xfs_open` |
| allocstore | `fs_nosys` | `xfs_allocstore` |
| readbuf | `fs_nosys` | `xfs_vop_readbuf` |
| page slots (5) | `fs_*` | `fs_*` |
| rwlock/rwunlock | `efs_rwlock`/`efs_rwunlock` (inode lock) | `xfs_rwlock`/`xfs_rwunlock` (iolock) |
| attr_remove, attr_list, realvp, dump, commit, poll, cover | `fs_*` | `fs_*` for realvp, dump, commit, poll, cover; real for attr_* |

`efs` sufficiency is the minimal existence proof: **a type with 33 routines of its own, zero page-cache slots and no `getpage`/`putpage` is a complete, mountable, mappable, executable file system.** What it pays for that is the chunk layer: its read, write, truncate and fsync paths call `chunkread`, `getchunk`, `bread`, `bdwrite`, `bwrite`, `brelse`, `biomove`, `uiomove`, `fs_flush_pages`, `fs_flushinval_pages` (calls found in `efs_readi`, `efs_writei`, `efs_fsync`, `efs_reclaim`; Established). A native file system, a ZFS port and a Linux shim must either use that same layer (feed 512-byte-addressed bmap records and a strategy routine) or replace it (nothing shows how: Unknown); no replacement mechanism for the fault path was found, because the fault handler hard-codes the vnode page cache and `read`.

The `udf` type (31 own routines) is a third independent confirmation and reuses the same layer (`udf_strategy` calls the device strategy; `udf_readatoffset` and `udf_writei` call `chunkread`, `getchunk`). Established.

## 4A. Inode, vnode and superblock lifecycle, and who locks what

This section answers the question a Linux-minded implementer asks first: which locks does the VFS hold around a call, and which must the file system take itself. In this release the answer is almost always **the file system takes them**. There is no inode object, dentry object or superblock object in the VFS: the file system owns its inode, embeds the vnode and its behavior descriptor in it, and the VFS holds only reference counts and a name cache.

### 4A.1 Objects

| Linux notion | IRIX equivalent | Grade |
|---|---|---|
| super_block | the `vfs` record (184 bytes, behavior head at +104; covered vnode +16, flags +28, device +32, block size +48, type index +52, id +56) plus the file system's private mount record reached through the vfs's behavior descriptor | Established ([network-dataplane-and-vfs.md](network-dataplane-and-vfs.md) 3.2, [vfs-layering.md](vfs-layering.md) 1.8) |
| inode | the file system's own inode, containing a vnode (256 bytes) and its behavior descriptor. XFS finds its inode 0x30 bytes before the descriptor; EFS keeps the inode at the descriptor's private pointer. The VFS never sees the inode | Established |
| dentry | none. A name cache `dnlc` maps (directory vnode, name) to a vnode: `dnlc_enter`, `dnlc_enter_fast`, `dnlc_lookup`, `dnlc_lookup_fast`, `dnlc_remove`, `dnlc_remove_vp`, `dnlc_purge_vp`, `dnlc_purge_vfsp`. **The file system itself populates and invalidates it**: `efs_dirlookup` calls `dnlc_lookup_fast` and `dnlc_enter_fast`, `efs_rename` and `efs_reclaim` call `dnlc_purge_vp`, `xfs_rename` calls `dnlc_enter`, `dnlc_remove`, `dnlc_purge_vp`. `vn_free` also calls `dnlc_remove_vp`. Whether a negative entry is accepted is Unknown (open question) | Established for the calls |
| open file | `vfile` objects (`vfile_alloc`, `vfile_create`, `vfile_close`); the file system sees open and close slots only | Established as symbols |

### 4A.2 The vnode's life, in the order the kernel drives it

1. **Create.** The file system allocates its inode and calls `vn_alloc(vfs, type, rdev)`, which allocates the vnode from a zone, initialises its locks and page cache (`vnode_pcache_init`, or `vnode_pcache_reinit` when recycling), and hashes it. The file system then installs its behavior as the first descriptor (`bhv_insert_initial`, as `lofs` does). Established.
2. **Lookup and hold.** `lookup` returns the vnode with one reference held; the caller owes `vn_rele`. `vn_hold` adds one. The count is a 32-bit signed field at +0x14 (`lw` in `vn_hold`; the first draft of this page said 16 bits) updated under the flag-word bit lock (bit 0x8 of the word at +0x10). A file system's own cache that holds a vnode without a reference revalidates it with `vn_get(vp, &map, flags)` using the epoch triple; `vn_purge` invalidates by the same triple. Established ([vfs-layering.md](vfs-layering.md) 1.2, 3.1).
3. **Last release.** `vn_rele` at zero calls the `inactive` slot (+168) with `(descriptor, credential)` (`vn_rele` at 0xc0000000002acde0, `vn_expunge` at 0xc0000000002acb48). The file system does its end-of-life work there: `iinactive` in EFS truncates and frees an unlinked inode (`efs_itrunc`, `efs_ifree`) or writes the inode (`efs_iupdat`). Its return value tells the VFS whether the vnode may stay cached (the vnode is revived by a later lookup) or must be torn down; the `lofs` routine returns 1 when it freed its node and 0 when it kept it. Which value the caller treats as which was not decoded: Unknown (settle by reading the branch at 0xc0000000002acde8).
4. **Reclaim.** `vn_reclaim` (0xc0000000002ab1b4; called from `vn_expunge`, `vn_purge`, `vn_free`, `vn_alloc`, and by `vn_shake` under memory pressure) calls the `reclaim` slot (+320) first; a nonzero return stops it. After the slot, if the vnode still has a behavior chain, it calls the `flushinval_pages` slot, unhashes the vnode and releases the page-cache object (`vnode_pcache_reclaim`). The file system's reclaim is therefore where it must tear down its inode, remove its behavior from the chain, purge name-cache entries (`efs_reclaim`: `dnlc_purge_vp`, `ireclaim`) and flush or toss its pages (`xfs_reclaim` calls `fs_tosspages` and `fs_flushinval_pages` itself, `efs_reclaim` calls `fs_flushinval_pages`). Established for the order of calls; that the chain is empty afterwards is Inferred (the call is skipped on a null chain).
5. **Free.** `vn_free` frees the vnode and its page-cache object and drops name-cache entries for it. Established.

Memory pressure reaches step 4 through the vnode cache's shake callback (`vn_shake`, class 1; section 6.4), so `reclaim` and `inactive` can run in the shake daemon's thread as well as the thread that dropped the last reference. Inferred.

### 4A.3 Mount, unmount and the vfs

- **Mount.** `fs_cover` (generic) serialises mounts on one covered vnode with a flag bit (0x200 in the flag word), refuses a busy or already-mounted vnode, allocates the vfs (`vfs_allocate`), and only then calls the file system's `mount` slot with `(vfs descriptor, covered vnode, arguments, attributes, credential)`. The file system fills the vfs identity (type index, device, block size, ids, behavior descriptor) and its own mount record, and returns the root through its `root` slot. The generic code links the vfs (`vfs_add`) after success; the file system must not. Established ([vfs-layering.md](vfs-layering.md) 2.4).
- **Block device handling is the file system's job.** `xfs_cmountfs`, `efs_statdevvp` and `udf_statdevvp` open and close the device vnode themselves with the `open` and `close` slots (call lists), and `devvptoxfs`/`devvptoefs` take its `rwlock`. Established.
- **Unmount.** `fs_dounmount` (generic): `vfs_lock_offline`, purge the name cache for the vfs (`dnlc_purge_vfsp`) and NFS caches, call the `sync` slot with flags 5, then the `unmount` slot, then `vfs_remove`. The file system's unmount must refuse while its vnodes are busy (return 16, as `lofs_unmount` does) and release its mount record. Established.
- **Lookup across a mount point** is done by the VFS (`traverse`): it follows the vfs mounted on a vnode and keeps the vfs busy with `vfs_busy`/`vfs_unbusy` (which sleep, interruptibly, while the vfs is being changed). The file system's `lookup` never sees the crossing, but its `root` slot must be callable at any time while the vfs is busy. Established for `traverse`'s calls.
- **Sync.** `vfs_syncall` (called by the `pdflushdaemon` thread and the `sync` system call) calls `bflush` and, for each busy-held vfs, the `sync` slot. A file system's sync slot must write its dirty state; the page cache's dirty chunks are pushed by the generic flush as well (3.6). Inferred for the slot call (`vfs_syncall` imports `bflush`, `vfs_busy` family, `get_current_cred`).

### 4A.4 What the VFS locks and what it does not

Read from the callers (call lists of `lookuppn`, `vn_create`, `vn_remove`, `vn_rename`, `vn_link`, `_read`, `_write`, `cgetdents`, `pas_vfault`) and from what the file systems do inside their own routines.

| Operation | What the VFS does before calling | What the file system must do | Grade |
|---|---|---|---|
| lookup | Nothing. `lookuppn` takes no directory lock; it holds a reference on each directory | Lock the directory itself for the scan (`efs_lookup`: `ilock`/`iunlock`; `xfs_lookup`: `xfs_ilock_map_shared`) and use the name cache | Established |
| create, mkdir, remove, rmdir, link, symlink | Nothing. `vn_create`, `vn_remove`, `vn_link` resolve the path with `lookuppn`, hold vnodes, call the slot; no directory lock, no per-superblock lock | Lock directory and target inodes, run its own transaction, update the name cache | Established (call lists contain no lock or `rwlock` call) |
| rename | Nothing beyond resolving both paths with `lookuppn`. **No VFS-wide rename lock, no cross-directory ordering, no ancestor check** | Lock both directories and the source and target in a consistent order and reject a move into a descendant: EFS has `efs_notancestor` and five `ilock` calls; XFS has `xfs_lock_for_rename`, `xfs_rename_ancestor_check`, `xfs_rename_compare_gencounts` | Established |
| read, write | Nothing. `_read`, `_write`, `rdwrv`, `vn_rdwr` call the slot with an I/O flag word and no lock | The file system takes the file's lock inside the slot: `efs_read` calls `efs_rwlock`/`efs_rwunlock`; `xfs_read` calls `xfs_rwlockf` unless the I/O flag bit 0x800 says the caller already holds it | Established |
| readdir | **Yes**: `cgetdents` calls `rwlock(vp, 1)`, then the readdir slot, then `rwunlock(vp, 1)` | Not lock again (EFS marks an inode flag 0x20 at `rwlock` time; whether `efs_readdir` tests it was not decoded), tolerate being called locked. `xfs_rwlock` on a directory is a no-op (type 2 returns at once) and `xfs_readdir` takes its own shared lock | Established for the VFS call; EFS/XFS detail partly Inferred |
| page fault (read) | `rwlock(vp, 1)` around the whole file-backed fault, then `rwunlock(vp, 1)` | Allow a read lock taken from a fault while the same thread is inside `write` (3.5) | Established |
| getattr, setattr, access | Nothing | Lock inside (`efs_getattr` `ilock`; `efs_setattr` `ilock` plus quota and capability checks with the credential given) | Established |
| fsync, flush pages | Nothing | Write the file's data and metadata (`efs_fsync`: `efs_iupdat` under `ilock`; page flush through `fs_flush_pages`) | Established |
| inactive, reclaim | Called with the vnode count at zero and not reachable by new lookups except through `vn_get` revalidation; no VFS lock beyond the vnode's own bit lock | Handle a concurrent `vn_get` (that is what the epoch triple is for) | Inferred |
| mount, unmount | The generic code serialises on the covered vnode (flag 0x200) and `vfs_lock_offline`; `vfs_busy` blocks lookups through the point during unmount | Refuse an unmount with busy vnodes | Established |
| frlock (byte-range locks) | The generic layer implements record locks (`reclock2`, `cleanlocks`, `fs_cleanlock`) and calls the slot's `vnode_change` hook to tell the file system lock state changed | Forward to the generic `fs_frlock`; `vnode_change` is `fs_vnode_change` for both EFS and XFS | Established for callers; behaviour Inferred |

The summary an implementer needs: **IRIX never serialises directory operations for you**. Everything Linux's VFS does with the parent directory's lock for create, unlink, rename and lookup, and with the inode lock for write and setattr, a native file system does inside its own slot. The one place the VFS takes a file-system lock for you is `rwlock`/`rwunlock`, around readdir and around a file-backed page fault (and `swapadd`, `reclockGet` and a few device paths), always through the file system's own slot.

### 4A.5 Credentials, errors and conventions a native file system meets

Credential: the slot receives a pointer; `get_current_cred` returns the caller's; permission checks are the file system's (`efs_iaccess`, `xfs_iaccess`, `cap_able_cred` for capability tests, [vfs-layering.md](vfs-layering.md) 3.3). Errors: returned as positive numbers; the shared defaults are `fs_nosys` (89) and `fs_noerr` (0); 16 is busy, 22 invalid, 5 I/O, 11 retry. Established. A file system must not assume a VFS-held credential outlives the call.

## 5. Registration: loadable module or relinked kernel

**Verdict.** Three paths, three statuses. **Loadable at run time with `ml ld -j`: works, for development and crash testing** (observed on an emulated 6.5.30 guest, where a loadable union file system, `ovlfs`, loaded as file system type 20, passed 85 checks and unloaded cleanly; reported by that experiment and not re-run here, so model behaviour, not hardware evidence; no shipped file system uses it). **Static link through the configuration program: the release path**, used by every shipped file system; it needs the kernel relinked and the object archive installed on the target. **Loading at boot or on demand (`ml reg`, `lboot` auto-register): refused by `lboot`, untried, unsupported.** A kernel-resident hook for the page-fault path does not exist, so a module cannot change section 3. Reconciliation of the "not supported" message with the working loader: [native-fs-flush-and-loading.md](native-fs-flush-and-loading.md) section 4.

### 5.1 The loadable path (kind 5)

Established in [vfs-layering.md](vfs-layering.md) section 2.3 and [kernel-tracing-and-modules.md](kernel-tracing-and-modules.md), re-read here in the miniroot kernel: `fsys_load` takes the module lock, `filesys_check` refuses an empty name (94) or one already registered (95) and finds a free switch slot (50 if none), `mloadfile` loads and relocates the ELF object, `filesys_init` runs `mversion_chk` (the module must carry the string "mload version 7.0"), looks up four names with `mfindname`, which builds the module's prefix followed by the name (`init`, `vfsops`, `vnodeops`, and `unload`, which is optional; the suffix strings are at 0xc000000000545620 plus 0x2b0, 0x4e0, 0x4e8 and 0x210 off the global pointer; the earlier draft of this page took them for bare names and missed that `mfindname` prepends the prefix, section 9.5), calls `init(&record, slot)` and copies the 48-byte record into the switch under `vfsswlock`. The record carries `dead_vnodeops` in its fifth field. An unload routine, if present, is called by `fsys_unload`, which also refuses while any vfs uses the type. Established.

Constraints:

- **Capacity is a tunable, default 5.** The switch has `vfsmax` records, the number of filled slots plus the tunable `vfssw_extra`. `mtune/kernel` gives default 5, minimum 0, no stated maximum; the miniroot kernel has `vfsmax` 14 (9 types plus 5 spares; its `vfssw_extra` variable holds 5; the switch table itself is larger, but `vfsinit` bounds the scan by `vfsmax`, Inferred from [vfs-layering.md](vfs-layering.md) section 2.2); the installed kernel the other pages read has 21 (16 plus 5). The values are generated into the kernel by the configuration program (it emits `int nfstype = %d; int vfsmax = %d;`, section 5.2), so more slots need a relink with a larger tunable. Established.
- **The kernel must have been started from a disk file** (it reads its own symbol table from `/unix`; a network-booted kernel registers no modules), the caller needs the capability the `mload` command uses, and the module must be non-position-independent 64-bit ELF using `jalr`, as [module-interfaces.md](module-interfaces.md) explains (a `jal` from a heap block to kernel text can be out of range). Established.
- **`ml ld -j` is the working front end; `lboot` refuses registration.** The `ml` command takes `ml ld -j module.o -p prefix [-a file_system_name]` and carries the file-system messages ("No filesystem name specified", "filesystem already exists in vfssw table", "No xxxvfsops found"). `lboot` prints "Dynamic filesystem loading not supported." from the routine that registers or unregisters a module, when the module's flag word says file system (branch at `lboot` 0x100166a4 to 0x100167c0, message block 0x100167d4, then exit status 1; the file-system bit is Inferred). That is a registration-time refusal, not a refusal of the kernel loader; `ml reg` has no `-j` form either. Established for the strings, synopsis and branch; the bit's meaning is Inferred. The earlier reading of the message as "the loader does not support file systems" is withdrawn.
- **Symbol spelling (settled, section 9.5).** There is no conflict: the kernel looks up `<prefix>init`, `<prefix>vfsops`, `<prefix>vnodeops` and optionally `<prefix>unload`, and `<prefix>mversion`, where the prefix is a non-empty string in the load request. The `lboot` message texts are the same names with a placeholder for the prefix. A module exports the prefixed symbols only.
- **Never exercised by shipped software, but exercised by the experiment.** The `d`-flagged master files on this media (`ecplp`, `ecpplp`, `hpc3plp`, `ptrmap`, `ts`) are drivers and a pointer-map object, none a file system (the 6.5.22 list in [kernel-tracing-and-modules.md](kernel-tracing-and-modules.md) is likewise all drivers), so `fsys_load` has no shipped caller. That a type loaded into a spare slot mounts is observed in the `ovlfs` experiment on an emulated guest (mount, copy-up, mmap, exec, chroot checks; not re-run here); that it is found by `sysfs` was not reported.

### 5.2 The static path

Each built-in type has a master file in the system configuration tree (`master.d/xfs`, `master.d/lofs`, `master.d/udf`; there is no `master.d/efs` entry on this media, `efs` being the one the system file marks `USE`). The first non-comment line is `FLAG PREFIX SOFT #DEV DEPENDENCIES`. For file systems: `xfs` and `udf` are `oxj` with prefix `xfs_` / `udf_` and dependencies `sgi,specfs[,io]`; `lofs` is `jns` (`j` = file system type, `n` = semaphored, `s` = software) with prefix `lofs_` and dependency `bsd`; `nfs`/`nfs3` are `jnsw`. The flag letters are in the README of the master directory; `d` (dynamically loadable), `R` (auto-register), `N` and `D` exist but no file system carries `d`. Established.

Below the first line a master file can list stub routines (a name and a return, for example `nfs_strategy(){nopkg}`) that are compiled in when the object is **absent**, and after a line of `$$$` code that is compiled into the kernel. Established. The configuration program (`lboot`, run at boot by the autoconfiguration step and by hand) reads the system file (`irix.sm`: `USE: efs, uds, udf`, `USE: autofs, lofs`, `USE: xfs`; the comment there says the `xfs` line must follow its dependents), selects the object archive for each named module from the architecture boot directory (`efs.a`, `lofs.a`, `xfs.a`, plus `efsstubs.a` and friends for the absent case), and **generates C source** with, for each file system, `extern struct vfsops <prefix>vfsops; extern struct vnodeops <prefix>vnodeops;`, a `vfssw[]` initialiser starting with the `BADFS` record, `vfssw_extra` empty records (`{ "", 0, 0, 0, 0, 0 }`) and `int nfstype`, `int vfsmax`. Established from the strings of `lboot`; the file's other output (the tables the kernel reads: `xthread_entry` table, `io_init`, device switches) is in the same generated text. The generated source is compiled and linked with the archives into the new kernel.

Prefix naming ties the symbols to the switch: the miniroot kernel's `vfssw` slot 1 is `xfs`, init `xfs_init`, vfsops `xfs_vfsops`, vnodeops `xfs_vnodeops`; slot 3 is `efs` with `efs_init`, `efs_vfsops`, `efs_vnodeops`. Established.

**What the static path costs.** (1) A master file for the type with flag `j`, an archive or object with `<prefix>init`, `<prefix>vfsops`, `<prefix>vnodeops`, installed in the boot directory for the target architecture and the master directory, and a `USE:` line. (2) A relink of the kernel on the target (or the host that can run the configuration program; the program is an ELF 64-bit MIPS executable on the media). The link step is the compiler driver's `ld` from the `LD:` line of the system file (section 9.6); a default install has `/usr/bin/ld` and `/usr/bin/cc` as links on the installed disk image read, but whether the underlying linker is complete there was not checked. (3) A reboot into the new kernel; the old kernel file is the fallback. (4) The new object must be built with the kernel's own compile flags and structure layouts (64-bit, MIPS IV, `-D_KERNEL` and the platform defines; the compile line is recorded in the kernel's debug information), because layouts are not exported ([kernel-tracing-and-modules.md](kernel-tracing-and-modules.md) "What a module can see"). No compiler is part of the shipped base; the object has to be produced elsewhere. Inferred (from the toolchain notes; no compiler was found on the media extract).

**Static versus loadable for the page path**: no difference, since both leave the fault handler fixed (3.1). The static path has the capacity (the switch size is a build-time value) and is the release path; the loadable path is the development and crash-test path (iteration without reboot, unload when unmounted). Use `ml ld -j` while developing and a relinked kernel for release. Boot-time loading stays untried.

## 6. Kernel services a file system calls

Grades as above. Facts only: what the kernel provides and what a file system has to supply or avoid.

### 6.1 The buf structure and the strategy contract

**Short answer to "which buffer lifecycle must a new module use to read a disk, and how do the chunk cache and the buffer cache differ?"** For raw block reads (superblock, metadata) use `bread(dev, block in 512-byte units, length in 512-byte units)`, which hashes on (device, block, length), returns a locked buf, issues the read through the device's block switch and waits (check `geterror` on the result), and give every buf back with `brelse`; `getblk` returns a locked buf with no read, `bwrite`/`bdwrite`/`bawrite` write it. The chunk cache is separate: it is per vnode, page-backed, keyed by file offset, filled by `chunkread`/`getchunk` through the file system's own `bmap` and `strategy` slots, and used for file data. A module that needs only raw device reads needs the buffer cache alone. Full call-by-call lifecycle with addresses and the buf layout: [xfs-mount-and-block-io.md](xfs-mount-and-block-io.md) section Q6 (6.1 to 6.5). Established (6.5.30 IP35 call bodies read there).

See 3.3 for the layout and completion contract (all Established by offset; names Inferred; total size and several fields Unknown). Block consumers use `getrbuf`/`freerbuf` (raw, caller-owned bufs), the cache (`getblk`, `bread`, `breada`, `bwrite`, `bdwrite`, `brelse`), `biowait`/`biodone`/`iodone`, `bioerror`/`geterror`, `bp_mapin`/`bp_mapout`, `biomove`, and device submission `bdstrat`. A bio-to-buf translator needs, per request: disk block at +0x90 and file offset in 512-byte units at +0x58, byte count (+0x68 for the transfer, +0x74 the buffer size), data (either a mapped address at +0x80 or a page list at +0xa0 with flag 0x4000), the read flag, a completion callback at +0xc8 (or the default semaphore completion), and it must call `iodone` exactly once, setting the error with `bioerror` first. Residual count: `b_resid` at +0x6c (section 9.2). Whether a driver may complete a buf from interrupt context: `biodone` takes no sleeping lock in the instructions read, but the wakeup it reaches (`vsema`, `brelse`) was not examined at that depth (Unknown; settle by reading `brelse` and `vsema`).

### 6.2 Page descriptors and dirty tracking

The cache and the VM share one per-page structure (the page frame descriptor). Its layout was **not** read in the first pass (Unknown there). The debug record of `pfdat` exists and is identical in both kernels (section 9.1); the fields seen in `pas_pfault` are a flag word at +0x10 (bit 0x1000 is the page flag of 3.7), a halfword at +0x14 that the failure path increments and the page index at +0x18. What was read is the behavior (3.1 and 3.6): lookup by (vnode, page index) with `vnode_pfind`, insertion with `vnode_pinsert`/`pdinsert`, removal with `vnode_premove`/`pdremove`, wait for I/O with `pagewait` and completion with `pagedone` (which broadcasts), error marking with `pagebad`, zero fill with `page_zero`. Dirty state for ordinary file I/O is **not on the page**: it is on the chunk buffer (`buf_dirty_mark`, the `dchunk` lists, `bdwrite`), and write-back finds it by the flush daemons walking those lists (`dchunkpush_aged`, `chunk_vflush`), not by scanning pages. Mapped pages are the exception: the VM converts them into chunks first (`writechunk`, `getmpages`). A file system marks data dirty by getting the chunk through the layer and releasing it with `bdwrite`; it never touches a page flag itself. Established for the calls; the page-flag semantics are Unknown. Settle by decoding the page structure from `pagedone`, `pageflagsinc`, `pdinsert` and the fault code that tests flag masks 0xa, 0x2, 0x4, 0x10 of the word at +0x10 / +0x1c.

### 6.3 Kernel-thread stack and thread creation

- **A kernel daemon's stack** is allocated by `kthread_init` with `kmem_zalloc(size, 0x100)`, size = a configured value plus the tunable `add_kthread_stack` (default 0; the master tunables comment says it adds bytes to a daemon stack). The configured value comes from `kt_getcfg(thread, 1, default)`: a per-thread override looked up **by thread name** in a configuration table, then a caller default; when the caller passes 0 the default is **0x2000 (8 KB)**. XFS's own daemons are created with an explicit stack size argument of **0x4000 (16 KB)**. Established (`kthread_init` at 0xc00000000030a4f0, `xfs_start_daemons` at 0xc0000000003bf7b0). The configuration table is `lxthread_table[32]` generated by the configuration program, entries {name[16], flags, stack, cpu[4], priority}: so a system administrator or a packaged system file can set a larger stack and a priority for a named daemon without code changes. Established from the generated text in `lboot`; the system-file syntax that fills it was not read (Unknown).
- **A user thread's kernel stack** is one 16 KB page (`kstack_page_alloc` calls `pagealloc_size` with size 0x4000, flag 0x80). Established for IP35; IP27 contains the same call shape in the matching routine (Inferred, names not matched); IP30 Unknown (no kernel held). That the stack and the per-thread area share the page, and so how much remains, is Unknown.
- **Interrupt stack**: 16,384 bytes ([module-interfaces.md](module-interfaces.md)).
- **Can a module ask for a bigger stack?** Yes for its own daemon: `sthread_create` takes the stack address (0 = kernel allocates) and size as its second and third arguments. Inferred from the argument registers and the `xfs_start_daemons` call, which passes {name, 0, 0x4000, 0, priority, 0x1000, entry, 0} and then three zero words; the argument roles beyond name, stack, size and entry are from register positions and from `sthread_create_thread`, which copies four start arguments into the thread record and the name (15 characters at +0x300), so the listing is: name, stack, stack size, a fourth value, priority, flags, entry, four arguments. Priority and flags semantics, and which values the kernel accepts, are Unknown.
- **Thread creation from a module**: `sthread_create` and `drv_thread_create` are exported kernel symbols; `drv_thread_create` is the driver-facing wrapper (it returns 22 if a priority-like argument is 0x100 or more and fills a two-word record before calling `sthread_create_thread`). The loader itself creates the `munldd` thread with `sthread_create` ([kernel-tracing-and-modules.md](kernel-tracing-and-modules.md)). Established that both symbols exist and are called by shipped objects (`xfs_start_daemons`, `bdflushinit`, `pager_init`, `kthread_reap_init`, `ls_attach`, `usb_hub_init`). The name is a free-form 15-character string and the tunable table can override stack, priority and CPU by it (above).
- **Pool or taskq**: no work-queue or thread-pool facility with a generic submit call was found. What exists: per-subsystem daemons (`async_daemon`, `bpqueuedaemon`, `xfs_start_daemons`'s two groups, `pdflushdaemon`), timeouts that run a function in a thread or at the clock interrupt (`timeout`, `timeout_pri`, `timeout_nothrd`, `itimeout`, `fast_timeout`; see module-interfaces) and `async_call_daemon`. Inferred from a symbol search (names containing `taskq`, `workq`, `pool` other than `vm_pool`); the symbol `xthread_periodic_timeout` suggests periodic daemons are supported. Unknown whether `timeout` callbacks may sleep; settle by reading `timeout_pri`'s dispatch.

### 6.4 RCU-like and shrinker-like facilities

- **No RCU.** No symbol or string names a read-copy-update, a grace period (except an NFS lockd recovery one, unrelated), or a deferred-free-after-readers facility. What exists instead: `vn_epoch` plus the vnode map triple used with `vn_get` to revalidate a vnode reference that was not held (used by `lofs`, see [vfs-layering.md](vfs-layering.md) 1.2); the reaper queues `kthread_reap`, `uthread_reap`, `pproc_reap` for deferred thread freeing; `if_delayed_free` for network interfaces; `cpuaction` and `nested_cpuaction` (run a function on other processors and wait), which can build a "wait until every CPU has passed" barrier. Established for the symbols; that none implements a general grace period is Inferred from not finding one (the callers of `cpuaction` were not enumerated).
- **A shrinker exists and a module can register.** `shake_register(class, callback)` (0xc0000000002536d8) adds a callback to the list for a class (growing the list with `kmem_realloc` under a write lock, deduplicating by class); `shake_shake(class, arg1, arg2)` (0xc0000000002537d0) calls every callback of the class as `callback(class, arg1, arg2)` and **sums their return values** (the callers use the sum as the amount freed). The daemon `shaked` (in the page-stealing object) loops: wait on a semaphore that the timer and the memory-low path signal (tunable `shaked_interval`, 1; priority `shaked_pri`, 98), build a 128-bit node bitmask of nodes short of memory, call `shake_shake(1, mask low word, mask high word)`. Established. Classes seen registered: 1 (general: the network interface layer, the buffer layer's start-up, the chunk cache, the mbuf pool, per-CPU callout memory, the page-table pool, the vnode cache, the page-stealing daemon, XFS quota), 2 (swap), 3 (the second chunk-cache hook), 0x18 (page-table pool). Established for the register sites and class constants; what each class means is Inferred. The per-zone variant is `kmem_zone_enable_shake` with `kmem_zone_shake`/`zone_shake`. `vn_shake` (vnode cache) frees idle vnodes through `vn_shake_freelist`, which reaches `VOP_RECLAIM` on them (Inferred; the reclaim call was not located). `shake_register` and `shake_shake` are exported symbols a module can bind to. Established; the callback's return unit (bytes or pages) is Unknown.

### 6.5 Allocation without reclaim recursion

- **Sleeping versus not**: the allocator's flag bit 0 (value 1) means "do not sleep" (`kvpalloc`, `kvpalloc_node`: with the bit clear a failed allocation calls `setsxbrk`, which wakes the page-stealing machinery (`vhand_router`) and sleeps on a semaphore; with it set the call returns NULL). `kmem_alloc(size, flags)`, `kmem_zalloc`, the `_node` forms and `kmem_zone_alloc(zone, flags)` pass flags down to it; `kern_malloc` passes 0 (always sleeps). Established for the allocator internals; the published interface names bit 1 `KM_NOSLEEP` (a hint that agrees). Other flag bits seen in the tests (0x1000: retry across nodes without sleeping first, 0x400, 0x80, 0x8100, 0x4081 combinations, 0x1000 also tested in `kmem_zone_alloc`) are Unknown by name.
- **No direct reclaim from the allocating thread.** The allocation call graph (`kmem_alloc` to `heapzone_malloc` to `kmem_zone_alloc` or `heap_mem_alloc` to `kvpalloc_node` to `pagealloc_size_node`) contains no call to `shake_shake` and no vnode operation; low memory ends in `setsxbrk`'s sleep. The shake callbacks run in the `shaked` thread (and in the page-stealing and cpuset daemons, `sptalloc` and `sm_alloc` also call `shake_shake` directly, both for virtual-space or swap-map exhaustion, not for ordinary allocation). So the Linux problem that reclaim re-enters the file system **cannot arise from an allocation call**; the corresponding IRIX hazard is the reverse one: a thread that **sleeps in the allocator while holding a file-system lock** that a reclaim callback (`vn_shake`, chunk shake, `xfs_qm_shake`) needs, which stalls until memory frees. Established for the call graph; the hazard is Inferred. The way to avoid it in this kernel is to allocate with the no-sleep bit when locks are held, or before taking them; nothing like a no-FS flag exists. Unknown: whether the shake daemon takes any lock a holder of a file-system lock could be waiting for beyond the chunk and vnode-cache locks read.
- **Per-thread "in a file system" marker**: not consulted by the allocator. `xfs` keeps its own: a halfword at +0x456 of the current thread record with bit 0x8000 set by `xfs_enable_nested_locking` (asserts it was zero first) and read by `xfs_is_nested_locking_enabled`, used to let a write that faults on the same file proceed (3.1). The current-thread pointer is the doubleword at absolute address 0xffffffffffffc018 (read as `-0x3fe8($zero)`). Established. A native file system can keep its own marker the same way, in a field the kernel gives it; whether a spare field exists in the thread record is Unknown.
- **Zone and arena allocators** for fixed-size objects: `kmem_zone_init`, `kmem_zone_alloc/zalloc/free`, `kmem_arena_*`, `kmem_contig_alloc`; `kmem_zone_enable_shake` makes a zone's idle memory visible to the shaker. Established as symbols.

## 7. What is still unknown, in order of importance

| Unknown | What would settle it |
|---|---|
| Whether `chunkread` can return a short buffer (names and roles of the 48-byte record are settled, section 9.3) | A run that reads past the end of a file system; or read `b_resid` consumers in `biomove` callers |
| The page descriptor layout and flag meanings; how a mapped page's dirty state is detected | Decode `pagedone`, `pageflagsinc`, `pdinsert`, `writechunk` and `getmpages` for the flag masks they test |
| Whether `mmap(2)` calls `addmap`; any `addmap` caller | The scan found none; read the address-space add routines (`pas_addmmap`, `pas_addspace`) end to end |
| Whether a `d`-flagged file system master file makes the configuration program load it at boot | Try one on a guest; read the letter-to-bit switch in `lboot` (0x10018c80) |
| Whether a loadable file system works on real hardware (the emulated-guest experiment loaded and mounted one) | Load a one-slot test module with a prefix on real hardware; `lboot` refuses the file-system kind, so call the load system call directly |
| The meaning of the individual ioflag bits other than 0x1, 0x800 and 0x10000, and the buf flag list | Gather every caller's constants; a macro table is not in the binaries |
| `shake_*` callback return unit and the class meanings | Read `chunk_pshake`, `vn_shake`, `m_shake` return values |
| Thread stack size on IP30; the user-thread page's remaining room; the system-file syntax for `lxthread_table` | Extract `unix.IP30`; read `kstack_page_alloc`'s callers; read the system-file parser |
| Whether `timeout` callbacks and shake callbacks may sleep | Read `timeout_pri` dispatch and `shaked`'s environment |
| Which return value of `inactive` means keep-cached versus tear-down; whether `efs_readdir` tests the lock-held flag; whether a negative name-cache entry is accepted | Read the branch after the `inactive` call in `vn_rele`; decode `efs_readdir`; read `dnlc_enter_fast` |
| Whether sleeping allocation at interrupt level is refused | Open question already in [questions/README.md](../../questions/README.md) |

## 8. How this was read

The miniroot kernel was disassembled linearly; dispatch sites were found by the load-chain pattern in section 2; callees were named with the kernel symbol table plus the symbol tables of the media archives (`efs.a`, `xfs.a`, `udf.a`, `os.a`, `kernel.o`, `io.a`) anchored by exported names. The master files, the system file and the strings of the `lboot` executable come from the same media. No leaked or published source tree was opened. The reasoning used the kudzu pages cited at the top; where this page contradicts one of them the sentence says so (the only correction: the installed kernel's address list is not valid for the miniroot kernel, and the switch capacity is a build-time value, not the constant 5 free slots).

## 9. Verification against the installed build

The page above was read in the maintenance-media miniroot kernel (SHA-256 8404e226). The older pages and the repository's measured tables use the installed kernel (`6.5.30/unix.IP35`, SHA-256 412a1aae553a348376bc30cacbaf65044de1745d30222f02ec5f88297dcb1dfa, recorded in `tools/config/inventory-root.sha256`). A static relink has to match the layouts of the kernel it joins, so this section compares the two builds.

### 9.1 Method and verdict

**Verdict: structure layouts and slot indices are build-stable between the two 6.5.30 IP35 builds. Established, by two independent comparisons, not inferred.** The earlier draft assumed the installed kernel was not at hand. It is: the installed Origin 300 root disk images the project keeps (two of them) hold `/unix` with the full SHA-256 above, and it can be copied out without booting. So the offsets below were read in the installed kernel itself, not only compared by invariance.

1. **Debug records.** Both kernels carry DWARF with structure definitions. Of the 667 named structures and unions defined in both, 667 have the same size, members, offsets, sizes and type spellings and none differ (the installed kernel defines 241 more and the miniroot kernel 56 more, which follows from different linked optional subsystems). Identical in both: the buffer (`buf`), the block-map record (`bmapval`), `vnode`, `vfs`, `vfsops`, `vfssw`, the behavior descriptor and head, `pfdat`, `cred`, `flid` and `kthread`. `uio` and `iovec` are complete only in the installed kernel's records; their offsets were checked through code instead (below).
2. **Code.** Every function name present in both kernels was disassembled and compared with the addresses the linker chose masked out (branch and call targets, global-pointer-relative and high-half address loads). Of 9,093 common names, 8,903 have the same length and 8,862 of those are instruction-for-instruction identical. The 41 same-length differences are cache-maintenance and exception-vector assembly, floating-point stubs, a few debug and NFS-version helpers, and `xfs_qm_dqid` (a quota build option); none is a routine this page relies on. The 186 length differences are optional subsystems (NFS, lock manager, quota, IPv6, volume managers, ACLs) that one kernel links as stubs and the other as real code, plus symbol-boundary artifacts. Every routine this page names compared identical: `biodone`, `biowait`, `bioerror`, `geterror`, `bp_mapin`, `bp_mapout`, `biomove`, `uiomove`, `bwrite`, `bdwrite`, `brelse`, `getrbuf`, `freerbuf`, `chunkread`, `getchunk`, `execmap`, `pas_vfault`, `pas_pfault`, `vn_rdwr`, `vn_rele`, `vn_alloc`, `fs_cover`, `fs_dounmount`, `vfsinit`, `vfs_getvfssw`, `xfs_read`, `xfs_write`, `xfs_bmap`, `xfs_strategy` and, found by body match in the installed kernel, `efs_strategy`, `efs_bmap`, `efs_bmapExtent`, `efs_readi`, `efs_map` and the six module-loader routines (`fsys_load`, `filesys_init`, `filesys_check`, `fsys_alloc`, `fsys_unload`, `filesys_insert`).

Overlapping facts, miniroot page against the installed-kernel pages and against the installed kernel read directly:

| Fact | This page (miniroot) | Older pages (installed) | Installed kernel read now | Result |
|---|---|---|---|---|
| vnodeops table | 56 slots, +24 read, +240 bmap, +248 strategy, +256 map, +192/+200 rwlock/rwunlock, +304 allocstore, +312 fcntl, +320 reclaim | 456 bytes, slots +8 to +448, same names | all 56 slots of the pass-through table, `xfs_vnodeops` and `efs_vnodeops` resolve to the same routines at the same slot in both kernels | match |
| vfsops table | 152 bytes | 152 bytes, mount +8 to quotactl, magic 0x18732739 | 14 routine slots resolve to the same body (or, for `xfs_quotactl`, the same name; the miniroot links the quota object as a stub) in both; position word, magic, version, flags equal | match |
| vfssw record | 48 bytes, fifth field `dead_vnodeops` | 48 bytes: name, init, vfsops, vnodeops, fill, flag | `vfssw` debug record identical; fill field points at `dead_vnodeops` in both | match |
| vfssw size and type indices | `vfsmax` 14 (9 types), `efs` index 3 | 21 (16 types), `efs` index 8 | 14 records against 21; `xfs` is 1 in both | **differ, by configuration, not layout.** Type indices and the slot count are link-time choices (the `USE:` lines and `vfssw_extra`); never hard-code a type index |
| vnode | behavior head +0x60, flag word +0x10 | 256 bytes, `v_bh` +96 | `vnode` record identical (`v_flag` +0x10, `v_count` +0x14, `v_type` +0x20, `v_vfsp` +0x30, `v_bh` +0x60) | match |
| behavior descriptor | operations table +0x10 | 32 bytes: private +0, object +8, ops +16, next +24 | `bhv_desc` identical | match |
| vfs | 184 bytes, behavior head +104, flag +28, type +52 | same | `vfs` identical (`vfs_flag` +0x1c, `vfs_fstype` +0x34) | match |
| uio | segment flag +0x18 (-1 = page-in), resid, offset | | offsets used by `vn_rdwr`, `uiomove`, `xfs_read` identical in both kernels; record read in the installed kernel | match |

**Buf and bmap offsets (flags +0x10, error +0x54, file offset +0x58, byte count +0x68, size +0x74, disk block +0x90, address +0x80, page list +0xa0, semaphore +0xb8, callback +0xc8, 48-byte record): Established, read in both builds (debug record and the code above).** They no longer rest on layout invariance.

### 9.2 The buffer, named

From the debug record of `buf` (identical in both kernels, 296 bytes). The names are the kernel's own; offsets that section 3.3 lists are marked.

| Offset | Size | Name | Section 3.3 |
|---:|---:|---|---|
| +0x00 | 16 | `b_lock` (semaphore) | |
| +0x10 | 8 | `b_flags` | flag word |
| +0x18 to +0x48 | 7 x 8 | free-list, hash and device-queue links (`b_forw`, `b_back`, `bd_forw`, `bd_back`, `bd_hash`, `av_forw`, `av_back`) | |
| +0x50 | 4 | `b_edev` | the device number (was Unknown) |
| +0x54 | 4 | `b_error` | error number |
| +0x58 | 8 | `b_offset` | the field first read as a block number; it is the file offset in 512-byte units |
| +0x60 | 8 | `b_target` | |
| +0x68 | 4 | `b_bcount` | byte count (was Unknown) |
| +0x6c | 4 | `b_resid` | residual count (was Unknown) |
| +0x70 | 4 | `b_remain` | |
| +0x74 | 4 | `b_bufsize` | buffer size |
| +0x78 | 8 | `b_sort` | |
| +0x80 | 8 | `b_un` (union; the data address) | mapped address |
| +0x88 | 8 | `b_vp` | |
| +0x90 | 8 | `b_blkno` | the disk block; what section 3.3 first called +0x58 |
| +0x98 | 4 | `b_start` | |
| +0xa0 | 8 | `b_pages` (page-frame list) | page list |
| +0xa8 | 8 | `b_alenlist` | |
| +0xb0 | 8 | `b_relse` (function) | |
| +0xb8 | 16 | `b_iodonesema` | completion semaphore |
| +0xc8 | 8 | `b_iodone` (function) | completion callback |
| +0xd0 | 8 | `b_bdstrat` (function) | |
| +0xd8 to +0xf0 | 4 x 8 | `b_private`, `b_fsprivate`, `b_fsprivate2`, `b_fsprivate3` (pointers a file system may use) | |
| +0xf8 to +0xff | 8 | `b_pincount`, `b_aflags`, `b_ref`, `b_balance`, `b_listid`, `b_bvtype` | |
| +0x100 to +0x120 | 5 x 8 | `b_dforw`, `b_dback`, `b_parent`, `b_gr` (union), `b_grio_list` | |

The correction to section 3.3: the word `efs_strategy` shifts left 9 is `b_offset`, a file offset in 512-byte units, and it compares it with a 64-bit word of the inode record (+0xa0), not with a device size; the disk block is the separate `b_blkno` at +0x90, which `dkscstrategy` (`dksc.o`, 0x1de8) reads, with the byte count at +0x68, and `delalloc_found` and `chunk_patch` (`chunkio.o` of `sgi.a`) read and advance; a negative block means none yet. `efs_strategy` passes the same buf on to the device vnode's strategy slot, so a native file system's strategy routine finds the disk block in +0x90, set by the chunk layer from the `bn` of the `bmap` record (section 9.3), and the file offset in +0x58. Established for the reads named; that the chunk layer stores `bn` into +0x90 is Inferred from the record and the field names. The chunk-read loop's test of +0x6c is a test of `b_resid`, so a short read is reported through the residual (Inferred; no run). The flag bits remain unnamed: the debug records hold no macro values.

### 9.3 The 48-byte block-map record, named

The debug record `bmapval` (48 bytes, identical in both kernels), checked against what `efs_bmapExtent` stores and what `chunkread` and its read-ahead helper consume (installed kernel, `chunkread` at 0xc0000000001e84dc).

| Offset | Size | Name | Role | Grade |
|---:|---:|---|---|---|
| +0x00 | 8 | `bn` | start disk block of the extent, 512-byte units (EFS stores the extent's block) | Established for EFS; the unit for other file systems is Inferred from `b_offset` being 512-byte units |
| +0x08 | 8 | `offset` | file position of the extent's start, in 512-byte units; the read-ahead helper requires it to be a multiple of 32 (16 KB) | Established |
| +0x10 | 8 | `pmp` | placement policy, filled by the caller from the uio's word at +0x30 (`uio_pmp`); the bmap routine zeroes it | Established |
| +0x18 | 4 | `length` | extent length in 512-byte units; offset plus length must also be a multiple of 32 for read-ahead | Established |
| +0x1c | 4 | `bsize` | buffer size in bytes (EFS: length shifted left 9) | Established for EFS |
| +0x20 | 4 | `pbsize` | bytes of this request the record covers (EFS: the smaller of the request, the rest of the extent, and for flag 1 the rest of the file); `chunkread` adds its 512-byte count to a statistics word | Established |
| +0x24 | 4 | `pboff` | byte offset of the request start inside the extent | Established |
| +0x28 | 4 | `pbdev` | device number (EFS copies a device number from its inode) | Established for EFS |
| +0x2c | 1 | `eof` | flag byte: the read-ahead helper skips a record with bit 0x20 set, and sets bit 0x10 on a record while it works | Established for the two bits; the name's meaning is Inferred |

The first read of a request goes through the first record; further records (up to the count the caller allowed, 2 or 4) are read-ahead. The 16 KB alignment tests in the helper explain why bmap should return page-aligned extents when it can. `+0x30` of the uio (`uio_pmp`, a pointer) is what section 3.1 left Unknown; what the policy module selects is still Unknown.

### 9.4 Exec, the text-busy question, and the ioflag

Read in the installed kernel (`gexec` 0xc0000000002f4894, `execpermissions` 0xc0000000002f43d4, `execopen` 0xc0000000002f5624, `exrdhead` 0xc0000000002f4b58, `vn_open` 0xc0000000002904f8, `vn_rdwr` 0xc000000000290378). Established unless marked.

- **What exec asks of the file system.** `execpermissions` calls getattr (flag argument 2), then access with mode 0x40 (execute); the file must be a regular file (`v_type` 1) with at least one execute bit (mask 0x49) or the call returns 13. Under conditions not decoded it also calls access with mode 0x100; purpose Unknown. `gexec` then opens the file with the open slot and mode 1 (read), reads the header through `exrdhead` (`vn_rdwr`, segment 1, ioflag 0) and calls `check_dmapi_file` (fcntl 0x33), then `execmap`. A file system needs getattr, access, open and read for kernel-space uios, close, and map (section 3.4).
- **Vfs flags exec reads.** Through the vnode's `v_vfsp` and the vfs's `vfs_flag`: bit 0x2 turns set-id handling off (no-suid). `vn_rdwr` refuses a write to a vfs with `vfs_flag` bit 0x1 set (error 30, read-only). Established.
- **Text-busy: no test exists in the exec or open paths.** No constant 26 (the errno for a busy text file) is loaded as an error result anywhere in `exec`, `gexec`, `execopen`, `execpermissions`, `execmap`, `elfexec`, `vn_open`, `vn_create`, the `pas_*` attach routines, `xfs_open` (which returns 5 when a mount flag, 0x10, is set and otherwise only reads directory blocks ahead), or the XFS and EFS routines; a scan of every instruction loading 26 into a register across the whole installed kernel finds none in a vnode, exec, mapping or file-system routine; the hits are other subsystems' arguments (sleep priorities, buffer sizes; Inferred). `vn_open` passes the caller's full open flags to the open slot and truncates with a setattr of the size; it does not consult how many processes map the file. So a native file system needs no text-busy logic, and the kernel does not stop a write to a file that is executing. Established for the negative scan; that no other mechanism (a mapping-count test in a path not read) blocks it is Unknown and needs a run.
- **The read and write slot arguments** are (behavior descriptor, uio, ioflag, credential, flid), in that order (`vn_rdwr`). It sets the uio's mode word +0xc to 1 for read and 2 for write, and passes its own segment argument in +0x18.
- **ioflag bits seen.** 0 is what every kernel-internal reader passes (`exrdhead`, `mreadelf`, `loadreg`, `handlepd`). Bit 0x1 means append: the accounting writers pass 1 and `xfs_write` then sets the uio offset to the inode size. Bit 0x800 means the caller already holds the file lock (`xfs_read` and `xfs_write` skip `rwlock`); `pas_vfault` ORs it into the page-in read when one of its locals is nonzero (what that local records was not decoded). Bit 0x10000, with segment flag -1, selects the no-wait lock in `xfs_read` and is ORed in by `pas_vfault` when bit 0x80 of a flag word reached through the current-thread record (+808, then +160) is set (the nested-locking case; that connection is Inferred). Bit 0x4 raises `xfs_write`'s write-through level from 2 to 3 (Inferred: synchronous); in `xfs_read` it gates a retry after error 16. Bits 0x20 and 0x80 are tested but their meaning is Unknown. The debug records do not carry the macro names, so these stay value-and-effect descriptions.

### 9.5 Loadable file system: the symbol names are prefixed

The earlier reading (four bare names, a conflict with `lboot`) is wrong. `mfindname` (0xc0000000002869ac) copies the prefix string from the load request (+32 of the 136-byte request record the load system call copies in), appends the name it was given and searches the module for the result. `filesys_init` gives it the suffixes `init`, `vfsops`, `vnodeops` and `unload`, and `mversion_chk` gives it `mversion`. The system call refuses a request whose prefix is empty (error 68, "No prefix sent in cfg information") and one with module-type byte (+96) zero or too large (69, 70). So a kind-5 module must define `<prefix>init`, `<prefix>vfsops`, `<prefix>vnodeops`, a string `<prefix>mversion` equal to "mload version 7.0", and optionally `<prefix>unload`; the prefix is whatever the caller of the load call puts in the request. Established in both kernels (the routines are identical in them). `lboot` turns the kernel's error numbers into text with a table indexed by error number (61 is "No xxxvfsops found", 62 "No xxxvnodops found", 63 "No xxxinit found", 60 "No xxxunload found", 50 "Switch table is full"): the same numbers `filesys_init` returns, with a placeholder for the prefix (and a misspelling of `vnodeops` in the text only). Established.

`lboot` itself never sends a file system module: its register path, on the branch for the master-file flag 0x400, prints "Dynamic filesystem loading not supported." and exits with status 1 (0x100167d4 to 0x100167f8; that 0x400 is the file-system flag letter is Inferred from the kind code 5 stored beside the message). The caller that works is `ml ld -j` (section 5.1), which issues the load request itself; `lboot` only refuses registration. Whether a loaded type then mounts is observed on an emulated guest (section 5.1) and unknown on hardware.

### 9.6 The static path: which tools lboot calls

`lboot` writes a generated C source, `/var/sysgen/master.c`, compiles it, and links the kernel. The generated file records the two commands it ran, as comments near its end, and they are on the installed disk image:

- compile: the `cc` named by the `CC:` line of the system file (`TOOLROOT= /var/sysgen/root /var/sysgen/root/usr/bin/cc`), with the configuration's option list (`CCOPTS:`), producing `/tmp/masterNNNN.o`;
- link: the `ld` named by the `LD:` line (`.../usr/bin/ld`), with `LDOPTS:` (`-non_shared -e start -64 -mips4 -nostdlib`, and for IP35 an `-elspec` file under the master directory), the objects `kernel.o` and the compiled master object, the output `/unix.install`, then every selected object and archive in dependency order with the stub archives (`efsstubs.a` and its kin) last. `lboot` reports "cc returned N--failed" or "ld returned N--failed" otherwise.

So a static relink needs **both** the compiler driver (to build the generated switch source) and `ld` under the tool root, not a linker alone. Established (the command text and the `lboot` strings; the generated source holds the `vfssw[]` initialiser, one `{ "efs", efs_init, &efs_vfsops, &efs_vnodeops, &dead_vnodeops, 0 }` line per type, `nfstype` and `vfsmax`). On the installed disk image `/usr/bin/cc`, `/usr/bin/ld` and `/var/sysgen/root` exist as links; whether a complete compiler sits behind them was not checked (the base media extract holds no compiler). The prefix in the master file gives the `extern` names the generated source expects (`<prefix>vfsops`, `<prefix>vnodeops`) and the record's `init` field (`<prefix>init`), matching section 9.5.

### 9.7 Installed-kernel addresses for the routines named above

Entry addresses in the installed kernel (`6.5.30/unix.IP35`, 412a1aae553a); miniroot addresses on this page do not apply to it. Layouts are identical, so every offset on this page applies unchanged.

| Routine | Installed | Routine | Installed |
|---|---|---|---|
| `biodone` | 0xc0000000001e24b4 | `execmap` | 0xc0000000002f4c10 |
| `biowait` | 0xc0000000001e2424 | `pas_vfault` | 0xc0000000002fedfc |
| `bioerror` | 0xc0000000001e4048 | `pas_pfault` | 0xc0000000002fd284 |
| `geterror` | 0xc0000000001e433c | `vn_rdwr` | 0xc000000000290378 |
| `bp_mapin` | 0xc0000000001e4380 | `vn_rele` | 0xc00000000028ffd8 |
| `bp_mapout` | 0xc0000000001e4534 | `xfs_read` | 0xc00000000037f694 |
| `chunkread` | 0xc0000000001e84dc | `xfs_write` | 0xc000000000381444 |
| `getchunk` | 0xc0000000001e8cb4 | `xfs_bmap` | 0xc000000000381ee0 |
| `uiomove` | 0xc0000000002dca04 | `xfs_strategy` | 0xc000000000384364 |
| `efs_strategy` | 0xc00000000041bb08 | `efs_bmap` | 0xc000000000421568 |
| `efs_bmapExtent` | 0xc0000000004216e0 | `efs_readi` | 0xc000000000418c28 |
| `efs_map` | 0xc00000000041bbc4 | `xfs_vnodeops` | 0xc0000000015ea818 |
| `efs_vnodeops` | 0xc0000000015ede80 | `vfssw` | 0xc00000000154a798 |

### 9.8 What this leaves open

- Whether `chunkread` can return a short buffer, and every consumer of `b_resid`: needs a run or a read of the drivers.
- The buf flag bit names and the meaning of ioflag bits 0x4, 0x20 and 0x80: the binaries carry no macro table.
- Whether a loadable file system mounts on real hardware (observed only on an emulated guest, section 5.1), and whether the compiler driver behind `/usr/bin/cc` is complete on an installed system: need a running system.
- Nothing in this section needs a kernel that is not on hand. The structure offsets, the 48-byte record and the loader symbol rules are read in both builds.
