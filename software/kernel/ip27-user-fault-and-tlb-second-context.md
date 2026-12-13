# IP27 user page faults, the page-table window and the "second context" TLB slots

How the IRIX IP27 (R10000) kernel turns a user TLB miss into a mapping or a SIGSEGV: the linear page-table window at 0xc0000fc000000000 (`KPTEBASE`), the three-level software page table that backs it, the five wired "second-context" TLB entries that cache page-table pages, how `resume` saves and replays them across a context switch, what `invaltlb` (tlbwi at 0x19af0) and the replay loop in `resume` (0x19fc4 / 0x19fc8) do, the order of checks in `pas_vfault`, and what the per-node data in the fault path is. Kernels read: `6.5.30/unix.IP27` (addresses below are 6.5.30 unless marked) and `6.5.22/unix.IP27` (same code, shifted addresses, given where read). Structure and names are confirmed in the IRIX 6.5.7 source (`utlbmiss`, `kmiss`, `tfault_longway`, `vfault`, `pas_vfault`, `trilevel_pte`, `pmap_pte`, `resume`, `invaltlb`, `tlbpid_use`, `setup_wired_tlb`). Grades: **established** = read in full at the address or function named, **software expectation** = what the kernel code relies on, **inferred** = reasoned from what was read. The R10000 TLB hardware itself is in [R10000 TLB](../../formats/r10k_tlb/README.md). The panic that follows an unhandled user fault in init is in [init died panic](init-died-panic.md).

## Short answers

| Question | Answer | Grade |
|---|---|---|
| Is 0xc0000fc000000000 a recursive page-directory self-map? | No. It is the first byte of a linear 512 MB window of 8-byte page-table entries (PTEs) for the user address space. The PTE for user address v is at 0xc0000fc000000000 + (v >> 11), so this address holds the pair of entries for user pages 0 and 1 (virtual 0 and 0x4000). A fault there is the symptom of a user jump or load at address 0 (null pointer). The 64-bit kernel never walks page tables through this window itself; it reaches page-table pages directly through cached physical aliases (0xa8...). | Established |
| What happens when the page-table-window read misses (empty first-level slot)? | Not fatal. The nested miss goes to `kmiss`, which walks the software table. A zero slot means no page-table page exists for that 32 MB range; `kmiss` then leaves the page-table-page cache for that address as an invalid pair and returns. The retried access takes a TLB-invalid fault, which reaches C `vfault` and `pas_vfault`, which decide mapped or SEGV from the region list, not from the empty slot. Repeated faults at the same PC with blank (0, 0) installs are therefore normal. | Established |
| What are the "second-context" slots and where are they saved? | TLB indices 2 to 6 (the wired count is 7). They hold page-table-page mappings for the running thread. Each thread keeps a software shadow of them (entry values and virtual addresses); `resume` replays the shadow into the TLB for the incoming thread. The live TLB is never read at switch-out. | Established |
| Who clears the TLB with `tlbwi` at 0x19af0? | `invaltlb` (one index in a0): writes an unmatchable entry (EntryHi 0xa800000000000000, both EntryLo 0) at that index. Called by the periodic clock sweep (indices 7 to 63), by `tlbpid_use`, and by `setup_wired_tlb` (indices 2 to 6). | Established |
| Is 0x19fc4 an invalidation sweep? | No. It is the `addi t3,t3,1` just before the `tlbwi` at 0x19fc8 in the replay loop of `resume`; the loop writes indices 2 to 6 from the thread's shadow. | Established |
| Can the sweep race with `resume`? | No. Both run on the same CPU with interrupts masked, and the sweep never touches 2 to 6. | Established for the index ranges and masking; the "no interlock needed" conclusion is inferred |

## The window and the table behind it

`KPTEBASE` = 0xc0000fc000000000 is the base of a window of size 0x20000000 (512 MB) in kernel mapped space. Entries are 8 bytes (`PTE_64BIT`), pages are 16 KB, so one PTE covers 16 KB and the entry for user virtual address v is at KPTEBASE + (v >> 11). A second window just below it (`KPTE_SHDUBASE` = KPTEBASE - 0x20000000) is used for processes with shared address spaces, where the shared segment table is used instead of the process's own.

`utlbmiss` (0xc00000000004d180, the fast user-TLB-miss vector) takes the BadVAddr-derived XContext, shifts it left by 4, ORs in 0xc000000000000000 to get the PTE-pair address inside the window, loads 16 bytes (the even and odd PTE of a page pair) and writes them with `tlbwr`. That load can itself miss; being nested (EXL set) it goes to `kmiss` (0x3d550; 6.5.22 0x3d030).

`kmiss` finds the page-table page by a software walk, with `UTAS_SEGFLAGS` bit 2 meaning "trilevel":

1. Base table: 16-byte entries, indexed by (window offset >> 20), i.e. user address >> 31 (2 GB per entry). Held per address space at `UTAS_SEGTBL` (uthread + 0x570); the shared one is `UTAS_SHRDSEGTBL` (+0x578).
2. Segment table: 64 pointers, indexed by (window offset >> 14) & 63, i.e. (user address >> 25) & 63 (32 MB per entry). Read at 0x3d614 (`ld k0,0(k0)`).
3. Page-table page: 16 KB, 2048 PTEs, 32 MB of address space. The slot holds a cached physical alias (0xa800...). `kmiss` converts it to EntryLo (physical address >> 6, flags 0x2b, global bit cleared), choosing the even or odd half by BadVAddr bit 14.

A zero segment slot at 0x3d618 branches to 0x3d7c0 (try the shared table) and then to `tfault_longway` (0x3d7d8). `tfault_longway` installs an invalid first-level entry (EntryLo0 = EntryLo1 = 0, with `tlbwr` if the probe missed, `tlbwi` if it hit) and returns, so the retry takes the TLB-invalid fault into C: `tlbmiss` then `vfault` then `pas_vfault`. In the build with the fast-locore fault path, `tlbmiss` itself sends a user reference above the user segment limit to SEGV (with a warning), and panics on a kernel-mode one unless a `k_nofault` handler is set.

## Wired slots and the per-thread shadow

TLB layout under `Wired = 7`:

| Index | Content |
|---|---|
| 0 | per-CPU data page and the incoming thread's kernel stack (replaced by `resume`) |
| 1 | mapped kernel text/data, 16 MB |
| 2 to 6 | per-thread "second context": page-table pages |
| 7 to 63 | random area (`tlbwr`) |

The shadow is in the thread's exception structure (pointer at uthread + 1000, 0x3e8): `u_ubptbl` at +720 (0x2d0), 16 bytes per slot, EntryLo0 then EntryLo1; `u_tlbhi_tbl` at +800 (0x320), 8 bytes per slot, EntryHi without the ASID; `u_nexttlb` at +840 (0x348), a byte count of slots used.

When `kmiss` drops in a page-table page it uses wired index `nexttlb + 2` while `nexttlb < 5` (`tlbwi`, then increments `nexttlb` and copies EntryLo0/1 and EntryHi into the shadow). Once five slots are used it falls back to `tlbwr` at a random index, so those later page-table pages are not saved or replayed. If the probe finds the entry already present, it rewrites in place with `tlbwi` and, if the index is below 7, updates the shadow too.

The clock routine resets the count: when `u_nexttlb` is 5 or more it counts ticks in the uthread (+1412, compared with a global limit), and at the limit calls `new_tlbpid` with the byte at +840 stored as 0 in the call's delay slot (`clock` at 0x1b2600 to 0x1b2920). New ASID plus empty shadow means the stale slot entries are dead and the next misses refill 2 to 6 from scratch. Established in 6.5.30.

`setup_wired_tlb` (0x23c1c0) clears slots 2 to 6 in both the TLB (through `invaltlb`) and the shadow (EntryHi shadow = 0xa800000000000000, EntryLo = 0, `nexttlb` = 0). It is called from `newptes`, `flushtlb_current`, `prepare_share`, `remove_proc` and `segcommon_lclsetup`. This is why a trace sees the lowest index touched by invalidation as 2 to 5: those are the per-slot calls from this routine, not part of the random-area sweep.

## `resume`, `save` and the replay loop

`save` stores only the callee-saved registers and Status; it reads no TLB. `resume` (0x19f3c; 6.5.22 0x19d0c) runs with interrupts masked (Status 0xa0): it writes index 0 (kernel stack and per-CPU page), then loops over indices 2 to 6, loading EntryLo0/1 from the incoming thread's +720 table and EntryHi from the +800 table ORed with the new ASID (a2), and executing `tlbwi` at 0x19fc8 (6.5.22: 0x19d98). 0x19fc4 is the loop's index increment. The only `tlbr` users in the 6.5.30 kernel are `_baduk`, `tlbdropin`, `set_tlbpid`, `tlbfind`, `tlbgetent`, `tlb_probe` and `kmiss`; none runs at switch-out, which is why the saved set is the shadow and not a read of the live TLB. A thread's first run after exec has an empty shadow, so `resume` replays null placeholders: normal.

## Invalidation (tlbwi at 0x19af0)

`invaltlb` (0x19ac8; 6.5.22 0x19898, tlbwi at 0x198c0) sets Status 0xa0, saves EntryHi, writes EntryHi = 0xa800000000000000, EntryLo0 = EntryLo1 = 0, Index = a0, runs `tlbwi` (0x19af0), restores EntryHi and Status. Callers: `tlb_tick_actions`, `tlbpid_use`, `setup_wired_tlb`.

`tlb_tick_actions` (0x1b58b8; 6.5.22 0x1d7568) is called from `tick_actions` (0x461e0), from `clock`. Per CPU it has a countdown (reset to 8 ticks), a sweep index (initial 7, advancing by one, wrapping from 63 back to 7) and counters. So each CPU invalidates one random-area entry every 8 ticks, round-robin over 7 to 63 (57 entries); the wrap lower bound is the constant 7 and the position is per CPU. `tlbpid_use` (0x1b5a98, from `new_tlbpid`, `swtch` and `presume`) performs the same sweep step once its counter reaches its threshold.

## `pas_vfault` order of checks

`vfault` passes the access as write for a write miss, execute if the address equals the faulting PC, otherwise read. `pas_vfault` (0x24ef9c; call sites `mraccessf` 0x24f120, `findpreg` 0x24f140, `findattr` 0x24f1b4, `pmap_pte` 0x24f1e0, `vnode_pfind` 0x2508ec, indirect `VOP_GETATTR` 0x2501a0):

1. Optional throttle for processes using too much memory.
2. Address-space lock `mraccessf`.
3. `initsegtbl` if the segment flags are zero.
4. `findpreg(vaddr)`. No region: SEGV (EFAULT), except that the process-data-area address 0x200000 creates that area and retries.
5. Region lock.
6. `findattr`. If the attribute lacks read permission: EACCES then SEGV.
7. `pmap_pte(..., VM_NOSLEEP)`. A NULL return means retry after `setsxbrk`; it is not SEGV.
8. Page-size and large-page handling.
9. Physical-address region: call the region's fault callback; failure is SEGV.
10. Watchpoints.
11. PTE-state and sentinel waits.
12. Zero-fill when there is no vnode or the file offset is at or past the region's maximum file size.
13. `vnode_pfind`; check the page is done and not bad; size check by `VOP_GETATTR` (zero beyond end of file).
14. Otherwise `VOP_READ`; an I/O error or end of file gives SIGBUS, not SEGV.

Other SEGV sources: memory-accounting failure (ENOMEM) and a page-locked truncated mapped file (EBUSY). A wrong vnode size or maximum file size gives a silent zero page, not SEGV. All established from the 6.5.7 source and the call sites above.

## Page-table slots: filling and loss

`pmap_pte` calls `trilevel_pte` (also `pmap_ptes`, `segcommon_setup`), called from `pas_vfault` and others. It allocates a zeroed page-table page from `ptpool_alloc` (a pool per cache colour, global not per node, falling back to `kvpalloc`) and lazily allocates the 64-pointer segment table. Under the segment lock it re-checks, installs the pointer and bumps the segment count; if another thread installed one first it frees its own. Failure paths free what they allocated and return NULL with nothing half set, which makes `vfault` retry. The only clearing outside destroy is `segcommon_trim` (via `pmap_trim`), which frees all-zero page-table pages under the address-space update lock. `pmap_reserve` / `segcommon_reserve` is memory accounting done when the region is attached, not at fault time. So a legitimately empty slot means: nothing mapped in that 32 MB, an allocation that failed and will be retried, or a trimmed empty page. (Established from the 6.5.7 source; 6.5.30 binary function names present.)

## Per-node and per-CPU structures read in the fault path

- The per-CPU data page at its fixed virtual address (wired index 0): current thread, node id.
- `kvpalloc` allocates on the current node first (`p_nodeid`), then round-robin.
- The page-frame arrays are per node, found from the node bits of the frame number.
- Per-node copies of kernel text and vector handlers: see [NUMA text replication](numa-text-replication.md).
- Replicated vnode pages (`repl_pfind`) exist in the 6.5.7 source; disabled in 6.5.22 and removed in 6.5.23.

Validation itself reads only per-process structures (region list, attributes, page-table tables). A bad per-node structure would show as a crash in the allocators, not as a SEGV from validation.

## Unknown or not read

- 6.5.21f was not available, so the facts above are from 6.5.22, 6.5.30 and 6.5.7 source only.
- Indirect calls (function pointers) were not followed in the reach claims here or in the kernel call-graph analyses in related pages.
