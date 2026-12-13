# IP27 per-processor data page: the wired TLB entry at 0xffffffffffffc000, its EntryLo and FrameMask

Answers, for the IRIX 6.5.30 and 6.5.22 IP27 kernels (Origin 200/2000, Onyx2): what maps the per-processor data area (PDA) at the ckseg3 address `0xffffffffffffc000`, where its page frame comes from, why its EntryLo carries software bits above bit 32 (the "node bits 0xc0" a TLB model sees), what the kernel does so that real hardware ignores them, and a few neighbouring questions. Address constants the questions used: `0xffffffffffffc000`, `0xffffffffffff8000` (the VPN2 of the pair), `0xffffffffffffc538`, the PFN-mapping routine at `0xc0000000001f692c`, EPC `0xc0000000001f6a58`, the call at `0xc000000000204478` (`mlsetup`+240), `pte_cachebits` at `0xc000000000029c58`, `tlbwired` at `0xc000000000019b04`, `get_nasid` at `0xc00000000001d664` (global at gp-24224), the literal at `0xc0000000015607f0` (gp-22144, value `0xffffffff0000003f`), EntryLo `0x1f0001972f`, node bits `0xc0`, and for the Linux table `0xa800000000bc40b0`. Grades follow [AGENTS.md](../../AGENTS.md). Siblings: [numa-text-replication.md](numa-text-replication.md) (wired entry 1, kernel text), [the R10000 TLB page](../../formats/r10k_tlb/README.md) (the 6.5.7 reading of the same registers), [klconfig.md](../../formats/klconfig/README.md) (`get_nasid`).

## Which kernel the addresses belong to

The addresses in the questions are those of the 6.5.30 IP27 kernel on the install media (the kernel that the network-boot miniroot loads; 12,111,512 bytes, SHA-256 `cbdb02ea5d334ecac949a6524a363e6c945f94baf438d41e8d9248eda0377bdf`). That file is not in the held set (`root/6.5.30/unix.IP27` is the installed kernel, a different link), so this page read it separately; every miniroot address below was read from it. The two share the start of the image and differ after it:

| Item | Install-media kernel (questions) | Held 6.5.30 `unix.IP27` | Held 6.5.22 `unix.IP27` |
|---|---|---|---|
| `start` | 0xc00000000001a750 | 0xc00000000001a750 | 0xc00000000001a520 |
| `tlbwired` | 0xc000000000019b04 | 0xc000000000019b04 | 0xc0000000000198d4 |
| `get_nasid` | 0xc00000000001d664 | 0xc00000000001d664 | 0xc00000000001d434 |
| `pte_cachebits` | 0xc000000000029c58 | 0xc000000000029c58 | 0xc0000000000299a4 |
| PFN-mapping routine `wirepda` (308 bytes) | 0xc0000000001f692c | 0xc0000000001e44ac | 0xc0000000001e06f8 |
| `alloc_cpupda` / `initmasterpda` | 0x1f6268 / 0x1f6754 | 0x1e3de8 / 0x1e42d4 | not listed |
| `mlsetup` | 0xc000000000204388 | 0xc0000000001f1f08 | 0xc0000000001edcec |
| global pointer | 0xc000000001565e70 | 0xc0000000014d2170 | 0xc0000000014d0ef0 |
| literal `~NPFNMASK` (value `0xffffffff0000003f`) | 0xc0000000015607f0 (gp-22144) | 0xc0000000014cc9f0 (gp-22400) | 0xc0000000014cb710 (gp-22496) |
| `get_nasid` pointer slot (value `0x9200000001600000`) | 0xc00000000155ffd0 (gp-24224) | 0xc0000000014cc1a0 (gp-24528) | |

Established for every cell (symbol table, disassembly and the section bytes). A fact read from one kernel is stated for the others only where the same instruction sequence was found; the routine bodies below are identical in all three except where a difference is named.

## Short answers

| Questions | Answer | Grade |
|---|---|---|
| q0487, q0489 (what programs the ckseg3 entry; where the PFN comes from) | `wirepda` (install media 0xc0000000001f692c, 6.5.30 0xc0000000001e44ac, 6.5.22 0xc0000000001e06f8) builds the entry and calls `tlbwired` (0xc000000000019b04) with index 0, virtual `0xffffffffffffc000`, page mask `0x6000` (16 KB). The kernel itself does it, after the PROM has handed over: no KLCONFIG field, GDA field or PROM TLB setup supplies the frame. The frame is the PDA page the kernel picked (below). | Established |
| q0510, q0511, q0512, q0518, q0520 | The kernel never computes node bits 0xc0. The frame it uses is on node 0 (NASID bits zero). The EntryLo it writes is `0x1f0001972f`: bits 5:0 = `0x2f`, frame field = `0x65c`, bits 36:32 = `0x1f`. Bits 36:32 are software PTE bits (valid, dirty, reference count) that `wirepda` ORs in from three constants. Bits 33:32 equal 0b11, which a TLB model that takes EntryLo[33:6] as the frame reads as physical bits 39:38, i.e. NASID 0xc0. The real R10000 masks exactly those two bits through FrameMask, which the kernel sets to `0xc000` before it maps anything. | Established |
| q0516, q0519 | The routine at 0xc000000000029c58 is `pte_cachebits`: `jr ra` with `li v0,40`. It returns the constant 40 (0x28) every time, with no argument, hub read or node input: the coherent-exclusive-on-write cache attribute in EntryLo bits 5:3. | Established |
| q0517, q0519, q0520, q0521, q0523, q0527, q0528, q0529 (the global at gp-22144) | No symbol and no debug entry names it. It is an anonymous 8-byte constant in the compiler literal pool (`.lit8`), the file bytes are `ff ff ff ff 00 00 00 3f` = `0xffffffff0000003f`, fixed when the kernel was linked. It is the complement of the page-number mask (`NPFNMASK` = `0xffffffc0` for the 26-bit frame field), used by the frame-set operation as an AND mask on a PTE whose high half is zero. It is not 0xc0, not a pointer and not a member of a structure; nothing derives it at boot. Its two neighbours in the pool are the PTE OR-masks below. | Established |
| q0524 | Nothing a real machine presents changes it: the constant is compile-time. What differs on hardware is that FrameMask (`0xc000`) strips EntryLo[33:32] before the TLB entry is written; a model that ignores FrameMask lets them through. | Established (kernel side); inferred for the hardware effect from the R10000 manual |
| q0485, q0486, q0488 (`0xffffffffffffc538`) | The doubleword at PDA offset 1336, `p_pdalo`: the EntryLo value of the PDA page itself. `wirepda` stores it in the delay slot of its final `jr ra`, and `resume` reloads it into EntryLo1 at every context switch. It resolves to the processor's own PDA page: physical `0x65c000` on node 0 in the traced boot. | Established |
| q0459 (EPC 0xc0000000001f6a58) | That is the `jr ra` that ends `wirepda`; the faulting store is its delay slot at 0x1f6a5c (the `p_pdalo` store above), so EPC names the branch (a delay-slot exception reports the branch address). It is a separate exception in the kernel, not the PCI configuration-space diagnostic: the PDA store faults when the mapped frame has no memory behind it. | Established |
| q0493 | Both are in the loaded IRIX kernel's text (the kernel `.text` runs 0xc000000000019180 to 0xc0000000004245c8 on the install-media kernel): 0x19b04 is `tlbwired` and 0x1f6a58 is inside `wirepda`. Neither is in a PROM image copy. | Established |
| q0498, q0507 | 0xc00000000001d664 is `get_nasid`; the slot at gp-24224 (install media; gp-24528 in held 6.5.30) holds the constant `0x9200000001600000`, the local hub's `NI_STATUS_REV_ID` (hub offset `0x600000`, window base `0x9200000001000000`); the function reads the doubleword and returns bits 16:8 sign-extended. | Established |
| q0513, q0514 | See [Where the frame and its node bits come from](#where-the-frame-and-its-node-bits-come-from). The first page is not from the page allocator and has no page descriptor yet; descriptors carry no NASID field. | Established |
| q0515 | See [Early reads of the node number](#early-reads-of-the-node-number). | Established |
| q0635, q0660 | No: see [PageMask values](#pagemask-values-q0635-q0660). | Established for the kernels; unknown for the PROM |
| q0879 | See [Reader-local low forms](#reader-local-low-forms-q0879). | Established (source); inferred (binary use) |
| q0463 | The table is Linux's, not IRIX's: see [The Linux table at 0xa800000000bc40b0](#the-linux-table-at-0xa800000000bc40b0-q0463). | Established |
| q0466 | Unknown: [see below](#q0466-the-0xc000000011c7cc88-storm). | Unknown |

## How the entry is built (`wirepda`)

`wirepda(a0)` takes the K0 (cached, `0xa8…`) address of a PDA page. In order (install-media addresses; the 6.5.30 and 6.5.22 bodies have the same operations):

1. Calls `pte_cachebits` (returns 40) and zero-extends it: the PTE starts as `0x28`.
2. Takes the frame number: `(a0 >> 14) & 0x3ffffff` (16 KB frames, 26 bits, covering address bits 39:14) shifted left by 8, so it sits in PTE bits 33:8 (an ordinary 4 KB-frame EntryLo field, bits 31:6, plus two bits that overlap the software bits when the NASID is 64 or more). It replaces the frame field of the PTE: an AND against the mask literal (`0xffffffff0000003f`, which keeps bits 63:32 and 5:0) and an OR of the shifted frame, as an atomic `lld`/`scd` update of a stack slot (the frame-set operation).
3. ORs in the literal `0x0000000200000004` (modified bit 2 and software dirty bit 33), then `0x0000001d00000002` (valid bit 1, software valid bit 32 and the software reference-count bits 36:34 in 6.5.30; the 6.5.22 literal is `0x0000000500000002`, bits 34 and 32 only), then the global bit 1.
4. Builds the even half as the global bit alone (EntryLo0 = 1, not valid).
5. Calls `tlbwired(index 0, asid 0, va 0xffffffffffffc000, EntryLo0, EntryLo1, pagemask 0x6000)`.
6. Stores the PTE at `0xffffffffffffc538` (`p_pdalo`) in the delay slot of its return.

`tlbwired` raises Status to 0xa0 (interrupts off, 64-bit kernel mode), masks the virtual address to 32 KB (so `0xffffffffffffc000` becomes VPN2 `0xffffffffffff8000`, the even page being the kernel-stack page and the odd page the PDA), loads PageMask, EntryHi, EntryLo0, EntryLo1 and Index, runs `tlbwi`, and restores EntryHi, PageMask and Status. `resume` (0xc000000000019f3c in the 6.5.30 held kernel) later rewrites entry 0 with the incoming thread's kernel-stack EntryLo (thread offset 1008, saved at `p_ukstklo`, PDA offset 1344) in EntryLo0 and `p_pdalo` in EntryLo1. Established.

The resulting EntryLo1 for the traced boot: low half `0x1972f` (frame field 0x65c, attribute 0x28, modified, valid, global) and high half `0x1f` (software bits 36:32) = `0x1f0001972f`, the value the questions measured. Established (arithmetic from the literals above matches the measured value).

## Why "0xc0" appears, and what the kernel does about it

- The kernel PTE keeps its software bits at 32 and above, directly above the 26-bit frame field. `tlbwired` and the refill handlers move PTEs into EntryLo without clearing them. Established.
- The R10000 EntryLo frame field is bits 33:6 (a 28-bit field for physical bits 39:12), so bits 33:32 are real frame bits in the hardware; bits 63:34 are reserved. FrameMask (CP0 register 21) exists to clear chosen EntryLo bits before a TLB write: bits 15:0 control EntryLo bits 33:18, a set bit forces zero. R10000 User's Manual v2.0, PDF page 269 to 270 (EntryLo) and 290 (FrameMask); software expectation for the hardware, from the manual. 
- Both kernel entry points write FrameMask `0xc000` (`li v0,0xc000; dmtc0 v0,$21`): `start` for the first processor (install media 0xc00000000001a928; 6.5.30 and 6.5.22 at 0x1a928 and 0x1a6f8) and `bootstrap` for every other processor (0xc0000000000437f8; 6.5.22 0xc000000000042f98), both before `mlsetup` or `cboot` and so before any `wirepda`. `0xc000` selects EntryLo bits 33:32, exactly the software valid and dirty bits. Established. The PROM wrote FrameMask three times, all zero, in the one traced boot (model run, not hardware evidence).
- Bits 36:34 (the reference-count bits in 6.5.30) are above the hardware frame field and reserved; the kernel writes them anyway. Whether the hardware discards them without effect is not stated by the manual beyond "reserved"; inferred that it ignores them, since every PDA entry of this kernel carries them and real machines boot.
- So the node bits 0xc0 are not produced by IRIX: they come from a TLB model that reads EntryLo[33:32] as physical address bits 39:38. This corrects the earlier reading that the real part "ignores" the bits (the correct mechanism is FrameMask) and that the frame field ends at bit 31 (the kernel's own frame field does; the hardware's extends to 33).

## Where the frame and its node bits come from

- First processor. `mlsetup` (install media 0xc000000000204388) takes the end of the kernel image from the variable `kend` (gp-26504; value 0xc00000000165aa58 on the install-media kernel, 0xc0000000015c6250 held 6.5.30, 0xc0000000015b1bc0 held 6.5.22), keeps its low 24 bits, adds the local NASID shifted left 32 (from `get_nasid`), rounds up to 16 KB, runs `pagecoloralign` on the resulting frame number and forms the PDA pointer `0xa8… | frame << 14`; it stores the pointer in the PDA table (`pdaindr` entry 0, offset 8), zeroes the page after the first 16 bytes and calls `wirepda` (call at 0xc000000000204478). On the traced boot that gives frame 0x197, physical `0x65c000`, NASID 0. There is no page descriptor at this point, so no `pfdattophys` is involved; the NASID comes from the hub register read by `get_nasid`. Established.
- Other processors. `alloc_cpupda` (0x1f6268) allocates the PDA page with `pagealloc_size_node` (16 KB, on the processor's own compact node) and forms the K0 pointer from the descriptor's own address: NASID = address bits 39:32 (masked to 8 bits, shifted down 14), frame within the node = (low 32 bits of the descriptor address minus 0x1800000, the 24 MB where each node's descriptor array starts) divided by 64 (the descriptor size). `cboot` (call 0x44890) and `cont_nmi_dump` (0x44db0) pass `pdaindr[cpu]`'s pointer to `wirepda` on the other processors. For the boot processor `alloc_cpupda` keeps the pointer `mlsetup` stored (it allocates only for other processors or a null pointer) and `initmasterpda` (call 0x1f680c) calls `wirepda` again. Established.
- `pfdattophys` (descriptor to physical address) is `pfdattopfn(pfd) << PNUMSHFT`; the frame number holds the NASID in its high bits (PFN_NASIDSHFT = NASID_SHFT minus the page shift, 32 - 14 = 18 for the 16 KB page in M mode). `pfn_nasid`, `local_pfdattonasid` and `mkpfn` take the NASID from the pfn, or from the descriptor's address, not from a stored field. The page descriptors of a node live in that node's own memory at a fixed offset (NODE_PFDAT_OFFSET, 24 MB for SN0, 32 MB for SN1 and SN0XXL). A KLCONFIG memory-bank field or the boot memory map decides how much memory a node has (so which descriptors are used), but is not where a descriptor's node comes from. IRIX 6.5.7 source (established for the macros), confirmed by the arithmetic in `alloc_cpupda` above.
- For a NASID of 0 the node bits of any frame are 0: the PDA of node 0 never carries 0xc0. In M mode the NASID is 8 bits at physical bits 39:32 (N mode: 9 bits at 39:31).

## Early reads of the node number

`start` (reads `0x9200000001600000` inline), `bootstrap`, `mlsetup` (call 0x2043d0), `cboot` and later `mlreset` all read the same local-hub register, `NI_STATUS_REV_ID`, through the same pointer; nothing in the kernel stores to it ([numa-text-replication.md](numa-text-replication.md#irix-6522)). `get_nasid` is not a cache of an earlier value: each call reads the register again. So early boot code sees the same value as later reads unless the PROM or hub changes the register in between (not shown by the kernels; the PROM images are not held). Established for the readers; inferred for "never changes".

## PageMask values (q0635, q0660)

Every write of CP0 PageMask in the IP27 kernels was enumerated (17 sites, the same in the held 6.5.30, held 6.5.22 and install-media kernels):

| Site (6.5.30 held) | Value written |
|---|---|
| `start` 0x1a90c, `bootstrap` 0x437dc | 0x6000 (16 KB), once per processor, with Wired = 7 |
| `mapped_kernel_setup_tlb` 0x43830 | 0x1ffe000 (16 MB) for wired entry 1 (kernel text and data) |
| `tlbwired` 0x19b40, saved and restored at 0x19b5c | the caller's argument: `wirepda` passes 0x6000; the only caller |
| `tlbdropin` 0x19bfc, `tlbfind` 0x19e08, `tlbgetent` 0x19e60, `tlb_probe` 0x19ee4, `_baduk` 0x4c6b8 and 0x4c7d8, `lpg_utlbmiss` 0x4d224 and `lpg_overlay_utlbmiss` 0x4d3c8 | restore 0x6000 after a read or a large-page write |
| `lpg_utlbmiss` 0x4d1e0, `lpg_overlay_utlbmiss` 0x4d384 | `((1 << k) - 1) << 13` with k = the 4-bit page-size field of the PTE (bits 59:56). A zero field takes the ordinary refill path and writes no mask. For the sizes `valid_page_size` allows the formula gives 0x1e000 (64 KB, k = 4), 0x7e000, 0x1fe000, 0x7fe000 and 0x1ffe000 (16 MB, k = 12); inferred that the field holds those k, since only they give valid R10000 masks |
| `tlbdropin_lpgs` 0x19cf0, restore 0x19d10 | `((size - 1) >> 12) << 13` from the byte size its only caller (`genphysfault`) passes; sizes are 16 KB multiples with 1, 4, 16, 64, 256 or 1024 base pages (`valid_page_size`), so 0x6000 up to 0x1ffe000 |

Answer: no site in the IP27 kernels writes a mask below 16 KB: no 4 KB mask (0), no device mapping, kernel-stack mapping or wired entry uses one (stacks and the PDA are 16 KB pages, text is 16 MB). Established for the kernels, from instructions and the size check in `valid_page_size`. Unknown for the PROM and standalone programs that precede the kernel: no PROM image is held; the kernel writes PageMask first in `start` before it touches the TLB, so entries the PROM left behind are not rewritten by the handoff. No boot log or run artifact enumerates the masks actually used on a booted guest; that would need a TLB-write trace of a boot (a model run, which is not hardware evidence). The 6.5.7 reading in [the R10000 TLB page](../../formats/r10k_tlb/README.md) agrees on the 16 KB floor.

## Reader-local low forms (q0879)

What IRIX addresses without a NASID, so that a processor on any node reaches its own node (established from the 6.5.7 address-map definitions; the binary uses are noted):

- Local hub registers through the window at `0x9200000001000000` (`IALIAS`, the widget-1 small window of the processor's own node): `0x9200000001000020` (`get_slice`, processor-interface CPU number), `0x9200000001600000` (`get_nasid`, `is_fine_dirmode`, `start`, `bootstrap`), and the rest of the local `PI` and `NI` blocks. The same offsets with the NASID in bits 39:32 are the remote forms (`REMOTE_HUB_*`, used for other nodes in `mlreset`). Established (binary: `get_nasid`, `get_slice`).
- `UALIAS`, 256 MB at `0x9000000000000000`: an uncached reference to the memory of the reader's own node, with the lowest 128 KB flipped by bit 0x10000 for the second processor of a node (so each of the two processors has its own uncached low area). IRIX uses it for the cache-error exception frame and stack pointer (`CACHE_ERR_EFRAME` 0x400, `CACHE_ERR_IBASE_PTR` 0xfd8, `CACHE_ERR_SP_PTR` 0xfe0) and the hub error spool, and the cache-error vector jumps through `UALIAS_BASE` to the node's own copy of the handler. Established (source).
- `CALIAS`: the first 8 KB of cached physical memory (`PI_CALIAS_SIZE` = 2, written for every node by `mlreset` and again for remote nodes at boot) aliases the reader's own node. Page 0 holds the exception vectors and page 1 the ARCS system parameter block; the source protects both from other nodes with the back-door protection entries. Node 0 is always put in every node's region mask so that these accesses do not fault. Established (source; the kernel stores the value 2 at hub offset 0x28, see [numa-text-replication.md](numa-text-replication.md)).
- Exception vectors. `_hook_exceptions` (6.5.30 held 0xc00000000004ccfc) writes the vector code through kseg1 (`lui 0xa000`) at offset 0 for the first processor of the node and 0x10000 for the second (selected by the byte at PDA offset 1312, `p_slice`): bare low addresses with no NASID, run on every processor on every node. Whether the hub resolves such a kseg1 address to the reader's node is the `UALIAS` flip rule above for the 0x10000 selection; the binary shows only the addresses. Established for the addresses; inferred for the resolution.
- Everything else the kernel reaches on other nodes uses a NASID-qualified form (`NODE_OFFSET_TO_K1`, `TO_NODE_UNCAC`, a frame number with NASID bits); KLCONFIG, the launch and NMI areas are found through the low-memory directory (node offset 0x2000) with a NASID-qualified address.

Unknown: what a miniroot or `init` on a node with nonzero ID reads through a low form beyond the items above (for example a user process's mappings never use them). Would be settled by a trace of physical addresses below the alias size from a node-1 processor during a boot.

## The Linux table at 0xa800000000bc40b0 (q0463)

Not an IRIX structure. In a Linux IP27 kernel, `0xa800000000bc40b0` is `sn_cpu_info`, the array of `struct cpuinfo_ip27` (one per possible CPU, six bytes each: `p_nasid` halfword at +0, `p_speed` halfword at +2, `p_slice` byte at +4). `cpu_node_probe` fills it once on the boot processor by walking each node's KLCONFIG processor components (`node_scan_cpus`: for every enabled processor, in discovery order, set `p_nasid`, `p_slice` and `p_speed`), before secondary processors start; `cputonasid` and `cputoslice` read it; the IPI sender indexes it by destination CPU to find the node and slice. Established (public Linux source, and the symbol `sn_cpu_info` at that address in the Linux kernel's symbol table). The IRIX equivalent is the per-processor PDA reached through `pdaindr`: `p_nodeid` (offset 1058), `p_nasid` (1060) and `p_slice` (1312), filled by `alloc_cpupda`.

## q0466: the 0xc000000011c7cc88 storm

The address is outside the kernel image of every IP27 kernel held (the image ends at `kend`, 0xc00000000165aa58 on the install-media kernel), so it is in memory allocated at run time, most likely a dynamically loaded kernel module (module code lives in heap pages, see [numa-text-replication.md](numa-text-replication.md#4-rewriting-executable-kernel-pages-after-mlreset)). No held binary says which module or routine sits there. Unknown: what the code at that address accesses; would be settled by the loaded-module list and base addresses from a run that reaches the fault. Whether the bus errors come from the model or the guest is a question about the emulator, not about IRIX.
