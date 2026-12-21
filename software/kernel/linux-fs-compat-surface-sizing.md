# Sizing the Linux file system API surface against IRIX 6.5.30

Can a Linux file system (btrfs, bcachefs) run on IRIX 6.5.30 behind a compatibility layer? The usual answer, "it is married to Linux, so no", is a verdict. This note replaces it with a measurement: how many Linux kernel interfaces a real file system touches, and for each, whether IRIX already has the thing (native), whether a small adapter closes the gap (shallow) or whether a whole subsystem has to be built (deep). Nothing here was built or run on IRIX. The Linux numbers are measured; the IRIX side is read from this repository's notes and graded as those notes grade it.

## 1. Answer

btrfs, as built for Linux 7.2, imports 630 distinct kernel symbols and fills 78 callbacks in the file system operation tables (134 slots exist). That is 641 interface points once the 67 symbols that are only compiler and tracing hooks are set aside.

| Grade | Meaning | Imports | Callbacks | Total | Share |
|---|---|---:|---:|---:|---:|
| Portable | Linux's own C, compiled in unchanged (string, bitmap, rbtree, xarray, checksums, compression, ACL logic) | 116 | 0 | 116 | 18% |
| Native | IRIX has a same-job kernel service or vnode/vfs slot; a rename or wrapper | 44 | 26 | 70 | 11% |
| Shallow | An adapter of tens of lines each, no new long-lived state | 254 | 30 | 284 | 44% |
| Deep | A subsystem with its own data structures and lifetime rules | 149 | 9 | 158 | 25% |
| Not needed | No IRIX consumer (splice, io_uring, reflink-by-syscall, sysfs-style hot-unplug) | 0 | 13 | 13 | 2% |

The 158 deep points fall into three subsystems, not 158 separate problems: the page cache with folios, writeback and mmap (67 imports plus 9 callbacks), the inode, dentry and superblock object model with the locking the Linux VFS does on the file system's behalf (45 imports), and the bio-based block I/O layer (37 imports). Everything else, 483 of 641 points, is native, portable or shallow.

So the gap is not "Linux-married". It is 641 points, 70 native, 116 portable, 284 shallow and three deep subsystems, plus a set of IRIX unknowns that were open when the note was written and have mostly been read since (section 6). The three deep subsystems are also what the precedents split on (section 2): LinuxKPI skips them because graphics drivers never touch them, and rump and LKL avoid writing them by carrying the donor kernel's own versions.

Grades for the 78 callbacks and the groupings of the 630 imports are judgement calls from the evidence cited below. The symbol counts are mechanical (section 7); the grades are not. The per-symbol grades are in [linux-fs-compat-btrfs-symbol-grades.tsv](linux-fs-compat-btrfs-symbol-grades.tsv) so anyone can disagree one symbol at a time. The import columns of the table match that file's 630 rows (shallow 254, deep 149, portable 116, native 44, and the 67 compiler and tracing hooks set aside); the callback columns are not in the file.

## 2. Precedent

### 2.1 FreeBSD LinuxKPI

Real and in production. `sys/compat/linuxkpi` is a kernel module that lets Linux kernel code compile on FreeBSD with little or no change; its manual page names the graphics driver port (drm-kmod) and the wireless driver layer (`linuxkpi_wlan`) as the main consumers, and says it is not the Linux binary compatibility layer (`linux(4)`). Source: [linuxkpi(4)](https://man.freebsd.org/cgi/man.cgi?query=linuxkpi&sektion=4&format=html).

What it emulates, measured on freebsd-src `main` (commit 22b4975d5a71, 2026-11-08): 251 headers (about 920 KB) and 51 source files (about 870 KB, much of it 802.11, USB, PCI, I2C and HDMI glue a file system never needs). The pieces a file system would use are small and mostly one file each:

| Linux API | LinuxKPI source | Size (bytes) | How it maps (workqueue read; the others are inferred from the file's role, not read) |
|---|---|---:|---|
| spinlock, mutex, rwsem, completion, wait queues | `linux_lock.c`, `linux_schedule.c`, headers | 4655, 10081 | FreeBSD mutexes, sx locks, sleep queues |
| workqueue | `linux_work.c` | 22569 | each `workqueue_struct` wraps a FreeBSD `taskqueue`; `flush_workqueue` becomes a taskqueue drain ([header](https://raw.githubusercontent.com/freebsd/freebsd-src/main/sys/compat/linuxkpi/common/include/linux/workqueue.h)) |
| RCU | `linux_rcu.c` | 11344 | emulated in the shim |
| kthread, hrtimer | `linux_kthread.c`, `linux_hrtimer.c` | 4557, 4113 | FreeBSD kernel threads and callouts |
| slab | `linux_slab.c` | 9562 | UMA zones |
| radix tree, xarray | `linux_radix.c`, `linux_xarray.c` | 13424, 10599 | Linux's own algorithms re-implemented |
| shrinker, kobject, seq_file | `linux_shrinker.c`, `linux_kobject.c`, `linux_seq_file.c` | 4061, 7152, 7222 | small adapters |
| struct page, folio | `linux_page.c`, `linux_folio.c` | 19807, 2080 | over BSD `vm_page` |

The relevant files sum to about 212 KB including the 73 KB `linux_compat.c`.

Limits, which matter more than the successes for this question:

- It is not a file system layer. `fs.h` is 444 lines and models `struct file` and `file_operations` for character devices; `dcache.h` is 45 lines; `pagemap.h` is 49 lines and maps `invalidate_mapping_pages` onto a BSD VM object. There is no `bio.h`, `blkdev.h`, `writeback.h` or `namei.h` in the header list. `fs.h` defines no `super_block` or `address_space`; `struct inode` appears only as a parameter type (with small `igrab`, `iput` and `i_size_write` helpers over the character-device case), never as an object the shim manages.
- Its pages work because the BSD VM has an object-keyed page cache the shim can lean on (`mapping` is simply a `vm_object_t`). That points at the IRIX question in section 6: does the IRIX vnode page cache offer the same?
- It has known fit problems at the edges of the lock and context model: a Linux spinlock is not always a FreeBSD spin mutex, and an `irq_work` implementation had to move to a fast taskqueue to stop a sleep-lock-under-spinlock panic ([D27171](https://reviews.freebsd.org/D27171)). Expect the same class of bug for IRIX spin locks, which raise the interrupt level (section 5).

What it proves: foreign kernel code of real size (a GPU driver stack) runs against a shim in production, and the lock, allocator, work, timer, RCU, xarray and kobject groups (our "memory and concurrency primitives" and part of "portable") are tractable. What it does not prove: anything about the VFS, page cache writeback or block layers.

### 2.2 NetBSD rump kernels and the anykernel

Real. Kantee's design factors kernel drivers into environment-independent code, linked unchanged, and environment-dependent code, replaced per host. Source: [Rump File Systems: Kernel Code Reborn, USENIX ATC 2009](https://www.usenix.org/legacy/event/usenix09/tech/full_papers/kantee/kantee_html/index.html) and [rumpuser(3)](https://man.netbsd.org/rumpuser.3).

How a file system runs under it:

- The NetBSD VFS, vnode layer, name lookup and buffer cache access paths are the real kernel code, compiled in. The paper counts 27137 lines of "standard kernel" reused against 491 lines of host glue (`rumpuser`) and 3552 lines of re-implemented kernel parts (2009 figures, so they will have moved).
- The one subsystem rump re-implemented rather than reused is the VM: "tens of thousands of lines" of UVM became "just hundreds", because a rump file system needs only a private page cache and none of real memory management.
- The host supplies a hypercall interface. Today's `rumpuser(3)` has about fifty calls: memory (2), files and block I/O (7, with `rumpuser_bio` for asynchronous block I/O), clocks (2), threads (about 6), mutexes (7), rwlocks (8), condition variables (8), plus console, random, parameters and exit.
- File systems run: cd9660, EFS, ext2fs, FFS, HFS+, LFS, MSDOSFS, NFS client, NTFS, puffs, SysVBFS, tmpfs, UDF, and the Linux jffs2 on NetBSD through a prototype ("lump"). So the reverse direction, a Linux file system on a non-Linux kernel through emulation, was demonstrated once, for one small flash file system.

Limits stated by the author: corner cases of timing and flushing differ from the in-kernel behaviour, ABI details such as `off_t` and `time_t` widths need care, and unbuffered performance suffers.

What it proves: a file system can be run against a host that provides only about fifty primitives, if the donor kernel's own VFS, name cache and buffer paths come along. It proves the "bring the donor's core" route. It does not show a file system plugged into a different kernel's native VFS.

### 2.3 Linux Kernel Library (not asked for, but it decides the answer)

LKL builds Linux itself as a library through an `arch/lkl` port, so the real btrfs, ext4 and XFS code serves a host that has none of them. FreeBSD has a port, `fusefs-lkl`, that mounts btrfs, ext4 and XFS read-write through FUSE ([FreshPorts](https://www.freshports.org/sysutils/fusefs-lkl)). The host interface in `arch/lkl/include/uapi/asm/host_ops.h` is `struct lkl_host_operations`: I count 40 function pointers (print, panic, 4 semaphore, 4 mutex, 7 thread, 4 thread-local, 4 memory, time, 3 timer, 2 iomem, 2 jump-buffer, 3 memcpy-family, 2 mmap, 2 shared memory) plus a 2-callback block device interface. `arch/lkl/Kconfig` has a `CPU_BIG_ENDIAN` option; the host-detection makefile has no MIPS host, so a port to IRIX would have to add one. I did not check whether the big-endian option is exercised.

What it proves: the whole Linux VFS, page cache and block layer can be carried along, shrinking the host-side gap from 641 interface points to 40. The cost is that the donor runs as a library with its own page cache beside the host's.

## 3. The Linux surface a file system touches

Measured on btrfs 7.2.11 (Debian `linux-image-7.2.11+deb14-amd64`, its `/lib/modules/.../kernel/fs/btrfs/btrfs.ko.xz`): 630 undefined symbols from `nm -u`, 5970 defined functions, 5.7 MB unstripped. Operation-table counts are from the `v7.2` tag of the Linux source, matching the module.

### (a) Entry points a file system implements

| Table | Slots | btrfs fills | Notes |
|---|---:|---:|---|
| `address_space_operations` | 19 | 11 | read_folio, readahead, writepages, dirty_folio, invalidate_folio, release_folio, migrate_folio, launder_folio, error_remove_folio, swap_activate and swap_deactivate |
| `file_operations` | 33 | 18 | open, release, read_iter, write_iter, iterate_shared, llseek, fsync, ioctl and compat_ioctl, fallocate, mmap_prepare, splice and uring and lease hooks |
| `inode_operations` | 26 | 21 | lookup, create, mknod, link, unlink, rename, mkdir, rmdir, symlink, get_link, getattr, setattr, permission, ACL, listxattr, fileattr, fiemap, tmpfile, update_time |
| `super_operations` | 27 | 17 | inode alloc and free, evict and drop, statfs, sync_fs, put_super, freeze, shrinker count and scan, show_* |
| `dentry_operations` | 15 | 1 | d_delete only |
| `export_operations` | 8 | 5 | NFS file handle encode and decode |
| `fs_context_operations` | 6 | 5 | mount option parse, get_tree, reconfigure |
| Total | 134 | 78 | |

### (b) Kernel services a file system calls (630 imports)

Grouped by what the call does, with a grade each. The grouping and grades come from ordered name patterns (section 7); the TSV lists every symbol.

| Group | Imports | Portable | Native | Shallow | Deep |
|---|---:|---:|---:|---:|---:|
| Compiler, tracing, arch and debug hooks | 67 | not counted | | | |
| Pure libraries (string, bitmap, sort, rbtree, radix tree, xarray, crc32c, sha256, blake2b, xxhash, zlib, zstd, lzo, raid6, xor, uuid) | 109 | 109 | | | |
| ACL and xattr name logic | 7 | 7 | | | |
| Allocation (kmalloc, zones, vmalloc, mempool, percpu counters) | 33 | | 18 | 15 | |
| Locks, waits, threads, timers, time (spin, mutex, semaphore, rwsem, RCU, completion, wait bits, workqueue, kthread, timers) | 92 | | 26 | 66 | |
| Block layer: bio, bioset, submit, bdev open and limits, plugging | 37 | | | | 37 |
| Block layer: cgroup, zoned, discard, direct I/O | 16 | | | 16 | |
| Page cache, folios, writeback, truncate, readahead, mmap fault | 67 | | | | 67 |
| Page allocation, shrinker, pressure stall, huge page stubs | 19 | | | 19 | |
| Inode, dentry, superblock lifecycle and VFS-side locking | 45 | | | | 45 |
| Inode field helpers and generic VFS helpers | 65 | | | 65 | |
| User copy and iov_iter | 18 | | | 18 | |
| Mount option parse and filesystem registration | 10 | | | 10 | |
| Feature hooks (fsnotify, fscrypt, fsverity, io_uring, audit, security, seq_file, kobject and sysfs, misc devices) | 45 | | | 45 | |
| Total | 630 | 116 | 44 | 254 | 149 |

The other two examples, same method on the same build: ext4 imports 633 symbols, XFS 555. The btrfs/ext4 overlap is 319 symbols and the btrfs/XFS overlap 331; the union of all three is 1109. So a shim built for one carries a lot of the next. ext4 additionally needs the journal module (jbd2, 53 imports of its own), the quota layer (31) and the `block_*` buffer-head helpers (7 imports in the ungraded set); XFS needs iomap (about 30 imports), list_lru, rhashtable and DAX hooks. By import count btrfs is the lightest of the three to carry, since it brings its own extent buffers, checksums and transaction code and uses neither buffer heads nor a separate journal. (That ranking is a reading of the import lists, not a measurement of effort.)

### (c) What the symbol count leaves out

`nm -u` sees functions. A Linux file system also uses the data layouts directly: `struct inode`, `struct folio`, `struct bio`, `struct dentry`, `struct super_block` fields are read and written through inline functions and macros that expand in the module. A shim therefore has to ship Linux's own headers (or exact equivalents) and implement the functions behind them. The portable and shallow grades therefore assume the headers come from Linux. LinuxKPI instead writes its own headers for the subset it supports, which is part of why it stops short of the file system surface. Using Linux's headers also makes the result GPL-2.0-only code.

bcachefs is not measured. It was merged in October 2023, marked externally maintained in 6.17 and removed from mainline in 6.18, about 117,000 lines at removal; it now ships only as an out-of-tree DKMS module that tracks recent kernels ([LWN](https://lwn.net/Articles/1040120/), [Phoronix](https://www.phoronix.com/news/Bcachefs-Removed-Linux-6.18)). I have no built `bcachefs.ko` here, so there is no import list. Expectation, labelled as extrapolation: the same three deep subsystems, a larger shallow group (it is heavy on kernel threads, per-CPU state and its own closure and btree machinery), and a moving target because the module follows kernel API changes. Measuring it needs a DKMS build and `nm -u` on the result.

## 4. IRIX side

Evidence is [vfs-layering.md](vfs-layering.md), [network-dataplane-and-vfs.md](network-dataplane-and-vfs.md), [module-interfaces.md](module-interfaces.md), [kernel-tracing-and-modules.md](kernel-tracing-and-modules.md) and [page-migration.md](page-migration.md). Grades below use their grades: Established means read in a 6.5.30 binary, Inferred means reasoned, Unknown means not read. **Observed** and **software expectation** are as in [AGENTS.md](../../AGENTS.md), and so is **approximation**.

### 4.1 Entry points

| Linux table | IRIX counterpart | Fit | Grade |
|---|---|---|---|
| `inode_operations` and `file_operations` namespace and data ops | The 56-slot vnode operation table: open, close, read, write, ioctl, getattr, setattr, access, lookup, create, remove, link, rename, mkdir, rmdir, readdir, symlink, readlink, fsync, inactive, fid, seek, attr_get, attr_set, attr_remove, attr_list (Established, [network-dataplane-and-vfs.md](network-dataplane-and-vfs.md) section 3.3) | Same jobs. The calling convention differs: IRIX passes a name string and a behavior descriptor, Linux passes `dentry` and `inode`. | Native slot, shallow adapter (the dentry part is deep, below) |
| `super_operations`, `export_operations`, `fs_context_operations` | The 152-byte vfs operation table (13 operation slots): mount, mntupdate, unmount, root, statvfs, sync, vget, plus a fid slot on the vnode (Established, [vfs-layering.md](vfs-layering.md) 1.8); the mount call hands the file system an argument block with a data pointer and length (Established, section 2.4) | Mount options arrive as one data block rather than a parsed `fs_context`. No freeze slot was seen in the vfs table; XFS tests a frozen state itself (`xfs_check_frozen` in `xfs_write`, Established). | Native for 3 slots, shallow for the rest |
| Registration | The module loader's file system kind: an object that defines `init`, `vfsops`, `vnodeops` and optionally `unload`; five free slots in the 21-entry switch (Established, section 2.3) | A loadable module is possible without relinking the kernel. | Native |
| `address_space_operations` | None as such. The IRIX file system side of caching is `bmap` and `strategy` plus the generic `fs_tosspages`, `fs_flushinval_pages`, `fs_flush_pages`, `fs_invalfree_pages` and `fs_pages_sethole` slots, which call vnode page routines; pages are found by (vnode, offset) with `vnode_pfind`, `vnode_pinsert`, `vnode_premove` (names Established in the symbol table, behavior Inferred; the page descriptor layout was not read) | The models differ. Linux asks the file system to fill and write whole folios; IRIX asks it where blocks are and issues the I/O itself. | Deep (D1) |

### 4.2 Services

| Linux group | IRIX counterpart | Grade | Notes |
|---|---|---|---|
| Allocation | `kmem_alloc`, `kmem_zalloc`, `kmem_free`, zones (`kmem_zone_*`), `kmem_contig_alloc` (Established present, [module-interfaces.md](module-interfaces.md)); `kmem_alloc` reads size and flags and calls the heap zone code (Established) | Native, with mempool and per-CPU counters as shallow | The no-sleep flag matters: Linux `GFP_NOFS` exists to stop reclaim recursing into the file system. IRIX's equivalent behaviour was not read (section 6). |
| Spin lock, mutex, semaphore | `mutex_spinlock` (raises the interrupt level and returns the old status, which `mutex_spinunlock` takes back), `mutex_lock` (a compare-and-swap with a sleeping slow path), `psema`/`vsema` (Established) | Native | The spin lock returns a value the caller must hand back, so `spin_lock_irqsave` fits and a plain `spin_lock` needs the shim to stash the value per lock or per CPU. |
| rwsem | `mrlock` family: `mraccess`, `mrupdate`, `mrunlock`, `mrfree` (names present) | Shallow | Linux needs trylock, downgrade and interruptible waits; no such names were listed for `mrlock`. |
| Completion, wait queue, wait bit | Synchronisation variables: `sv_wait`, `sv_signal`, `sv_broadcast`, `sv_timedwait` (Established) | Shallow | |
| Work queue, timers, kernel threads | `timeout` family, `xthread_create`/`sthread_create` (names present, [page-migration.md](page-migration.md)); no queue-of-work-items primitive was found | Shallow | LinuxKPI did the same on taskqueues (about 23 KB). A pool of threads and a list is the whole job. |
| RCU | No RCU names appear in anything read | Shallow | `call_rcu`, `synchronize_rcu`, `rcu_barrier` are three imports. A correct small emulation exists (reader counts or epochs); LinuxKPI has one (`linux_rcu.c`, 11 KB). Whether IRIX has an equivalent was not looked for. |
| Time | The kernel clock and nanosecond time routines were not read in this repository | Native, Unknown (presumed) | |
| User copy | `copyin`, `copyout`, `uiomove` over a 0x40-byte `uio` with a kernel/user flag (Established, [vfs-layering.md](vfs-layering.md) 3.2) | Shallow | An `iov_iter` over a `uio` is a small adapter. |
| Credentials, capability | `cap_able_cred`, `get_current_cred` (Established) | Native | |
| Name cache | `dnlc_lookup_fast`, `dnlc_enter_fast`, `dnlc_remove`, used by XFS (Established); whether it takes a negative entry is open | Part of D2 | |
| Block I/O | `bmap`/`strategy` slots, `buf` strategy on devices, specfs vnodes for devices (slots Established; the `buf` structure was not read) | Deep (D3), see below | |
| Page frames | Page descriptor and vnode page cache routines exist (names); migration code moves a 16 KiB page between frames (Established) | Deep (D1) | |
| Memory pressure | The kernel trims its buffer cache when memory is short (Established, [klconfig.md](../../formats/klconfig/README.md)); no shrinker registration interface was found | Shallow, Unknown | |
| sysfs, kobject, seq_file | No counterpart; hardware graph is unrelated | Shallow (stub) | A refcounted object with a release callback is enough for btrfs; the 23 sysfs entries can be no-ops. |

### 4.3 The three deep subsystems

D1, page cache, folios, writeback and mmap (67 imports, 9 callbacks for btrfs). Linux code takes a folio lock, marks it dirty, starts and ends writeback, tags pages for a write pass, and expects `truncate` and `invalidate` to interlock with in-flight I/O. btrfs additionally builds its metadata cache (`extent_buffer`) on folios of the btree inode. Two ways to build it:

1. Private cache: the shim keeps its own folio set per inode (an xarray, which is portable) and moves data to and from the IRIX side with `uiomove`. No IRIX VM integration, so `mmap` of a file on this file system is either refused or coherent only by copying. This is rump's route (UVM down to "hundreds of lines") and LKL's route (carries Linux's own).
2. Native cache: back folios with IRIX pages on the vnode and implement dirty tracking and writeback through the IRIX flush slots and `strategy`. This gives coherent `mmap` and a single cache. It needs the page descriptor layout, dirty bookkeeping and a path from a page fault to `bmap`, none of which this repository has read.

D2, inode, dentry and superblock lifecycle (45 imports). Linux calls `lookup` with a `dentry` it created, expects the file system to `d_splice_alias` or `d_instantiate` an inode into it, and takes the directory's `i_rwsem` (and two-directory rename ordering) before it calls create, unlink and rename. IRIX passes a name and calls the file system with no caller-held lock: "None of these asks the caller to hold `rwlock`" for create, mkdir, remove, link, rename, setattr in XFS (Established, [vfs-layering.md](vfs-layering.md) 3.4). So the shim must take the locks Linux would have taken and fabricate a short-lived dentry per call, and must keep an inode hash keyed by (superblock, number), with the Linux inode and IRIX vnode and behavior descriptor in one allocation, as XFS lays out its inode at a fixed offset from the descriptor (Established). That is a mini VFS, not a rename. Reference counting needs care: IRIX `inactive` may keep a vnode cached with no hold (the `lofs` case, Established), where Linux `iput` at zero count evicts.

D3, block I/O (37 imports). A `bio` is a vector of (page, offset, length) segments with an end-I/O callback, chained, split and cloned. IRIX issues I/O with a `buf` through a device's strategy routine (slot Established; structure not read), so each bio becomes one or more bufs or a bounce copy, with completion running back through the bio chain. btrfs also opens block devices by path with a holder and exclusivity, reads the same device range through several users, and does its own RAID-style splitting.

### 4.4 Big-endian, 64-bit, compiler

- Endianness: not a blocker. Linux file systems store on-disk fields with explicit `cpu_to_le`/`le_to_cpu`, and mainline Linux supports big-endian and MIPS64 targets, including SGI IP27, IP30 and IP32 boards (this repository carries `linux-ip30` as a public source). btrfs is supported on big-endian hosts. That IRIX on these boards is big-endian MIPS is a hardware fact I did not re-derive here, and the mainline board support and btrfs big-endian claims are from general knowledge of Linux, not re-checked; no big-endian btrfs was built or run.
- 64-bit: IRIX 6.5 IP27 and IP35 kernels are 64-bit with kernel addresses at 0xc000..., the same LP64 model Linux/MIPS64 uses.
- Page size: 16 KiB base pages (Established, [page-migration.md](page-migration.md)) against btrfs's 4 KiB sector. Linux btrfs supports a sector size smaller than the page size, so it has to be exercised, but the shim's folio size must be one the code expects. Inferred.
- Module format and compiler: the loader accepts only non-position-independent 64-bit objects built from the high, higher, high and low absolute address sequence with calls through a register, and rejects global-pointer-relative and call16 relocations with error 76 (Established, [module-interfaces.md](module-interfaces.md)). GCC for `mips64` with `-mabi=64 -mno-abicalls -fno-pic -mlong-calls -G0` is the matching shape. Inferred: no object was compiled or loaded. Linux code depends on GNU C extensions (statement expressions, `typeof`, `asm goto`, section attributes), so MIPSpro cannot build it; `gcc` and `binutils-gdb` are already submodules here.
- Stack: the interrupt stack is 16 KB (Established). The size of an ordinary kernel thread stack is not known. btrfs write paths are deep; this needs measuring, not assuming.
- Licence: Linux code is GPL-2.0-only, loaded into a proprietary kernel. Fine for private use; distribution is a separate question not examined here.

## 5. Where the IRIX lock model bites

Two semantic mismatches are not countable symbols but decide whether the shallow grades hold: IRIX spin locks return and require the old interrupt state (section 4.2) and raise the interrupt level, while Linux spin locks taken in process context do not; and Linux file system code assumes a sleeping allocation may be told "no file system recursion" through `GFP_NOFS` or `memalloc_nofs_save`. Both are shim-internal, but a mistake in either is a deadlock rather than a compile error. LinuxKPI's own history ([D27171](https://reviews.freebsd.org/D27171)) is a case of the first.

## 6. What was not read when this note was written, and what has been since

These are the inputs that would turn Inferred grades above into Established or into a different grade. Most were read after the first draft of this note, in [native-fs-requirements.md](native-fs-requirements.md) and [native-fs-flush-and-loading.md](native-fs-flush-and-loading.md); the grades in sections 1 to 5 were not re-derived from them.

- The `buf` structure and the device strategy path (D3): read. The layout is in native-fs-requirements.md 3.3 and 9.2 (296 bytes, named fields, disk block at +0x90, file offset at +0x58); the disk driver's strategy routine and the absence of any flush command are in native-fs-flush-and-loading.md 1.
- The page descriptor, dirty-page bookkeeping, how the flush slots and `vnode_*` find and write pages, and whether a page fault reaches the file system through `bmap`/`strategy` (D1, native-cache route): read. A fault is a read with a no-copy segment flag, dirty state lives on the chunk buffer rather than the page, and the chunk layer calls the file system's `bmap` and `strategy` (native-fs-requirements.md 3 and 6.2; the chunk binding in native-fs-flush-and-loading.md 3).
- Kernel thread stack size, and whether sleeping primitives refuse or panic at interrupt level: stack sizes read (native-fs-requirements.md 6.3); sleeping at interrupt level is still open in [module-interfaces.md](module-interfaces.md).
- Whether any RCU, work-queue or shrinker-like facility exists under another name: read (native-fs-requirements.md 6.3 and 6.4). No RCU and no generic work queue; a shrinker registry exists.
- How the kernel reclaims memory when a file system needs pages (the `GFP_NOFS` equivalent): read (native-fs-requirements.md 6.5); allocation does not re-enter the file system.
- Whether `addmap` and `delmap` are called by the generic mapping code: read. Region copy at fork, region teardown and the device-mapping path call them; `mmap` itself does not ([vfs-layering.md](vfs-layering.md)).

## 7. Method

All counts are reproducible with tools on any Linux host.

- Imports: `xz -dc /lib/modules/$(uname -r)/kernel/fs/{btrfs/btrfs,ext4/ext4,xfs/xfs}.ko.xz > X.ko; nm -u X.ko`. Results: btrfs 630, ext4 633, XFS 555; overlaps from `comm` on the sorted lists. This build is the Debian 7.2.11 configuration: other configurations (no fscrypt, fsverity, tracing, cgroup or zoned support) would shrink the compiler-hook and feature-stub groups and leave the three deep subsystems as they are.
- Operation tables: function-pointer members counted in `struct address_space_operations`, `file_operations`, `inode_operations`, `super_operations` (in `include/linux/fs/super_types.h` at this tag), `dentry_operations`, `export_operations` and `fs_context_operations` at tag `v7.2`; the filled callbacks are the union of designated initializers in `fs/btrfs/*.c` over all tables of each type, minus `owner` and `fop_flags`.
- Grades: ordered name-pattern rules, first match wins, then hand-checked against the unclassified remainder (zero left for btrfs). The rules encode the judgement above, so the totals are only as good as the grouping. For ext4 and XFS the same rules leave 217 and 155 symbols ungraded (jbd2, quota, iomap, DAX, list_lru, rhashtable, buffer head and procfs imports), which is why only their raw counts are given.
- LinuxKPI sizes: GitHub contents API on `sys/compat/linuxkpi/common/{src,include/linux}` at the commit named in 2.1; presence or absence of headers checked against that listing.
- LKL: counts from `struct lkl_host_operations` in `arch/lkl/include/uapi/asm/host_ops.h` on the default branch.

Not measured: bcachefs imports, Linux source line counts for the deep subsystems, any effort estimate, and anything that runs on IRIX.

## 8. Settling the btrfs and bcachefs question

btrfs on IRIX is feasible as an engineering problem and the obstacle is not the Linux marriage. The coupling is to an interface of 641 points, of which 70 map straight onto IRIX, 116 are Linux's own portable code, 284 are small adapters of the kind LinuxKPI already ships, and 158 sit in three subsystems. Those three, the page cache, the inode and dentry object model, and the block I/O layer, are the only places a compatibility layer has to be designed rather than ported, and they are exactly where LinuxKPI stops. They have two ways out: write thin IRIX-integrated versions, or carry Linux's own, as rump carries NetBSD's and LKL carries Linux's, and let the host side shrink to LKL's 40 or rump's 50 primitives.

Which way to take is a decision the IRIX unknowns in section 6 should drive, and the measurement gives an order: the IRIX `buf` and page cache layouts and the thread and memory-pressure rules have since been read (section 6); they decide whether the native-kernel route's D1 and D3 are tens or thousands of lines. If they prove expensive, the carry-the-donor route runs btrfs with no new IRIX kernel code at all: LKL needs the 40 host primitives (none of which is exotic: threads, semaphores, mutexes, a timer, memory, a block device) in a user process, and a front end that is not yet written (a user-level NFS server on loopback is the existing route, with the limits listed in [network-dataplane-and-vfs.md](network-dataplane-and-vfs.md) 4.3; a kernel module that forwards to a daemon is the other). It gives up coherent `mmap` and shares the host's memory with a second page cache. That recommendation is a reading of the evidence, not a result: nothing was built.

bcachefs: same structure, larger and unmeasured, plus a moving upstream (out of tree since 6.18). Do btrfs first; measure bcachefs from a DKMS build before committing to it.
