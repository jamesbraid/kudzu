# R10000 TLB as IRIX 6.5.7 uses it on IP27

This page records how the IRIX 6.5.7 kernel drives the R10000 translation buffer on IP27 (Origin 200 and 2000): which entries it wires, how it refills and probes, and how it flushes. The configuration is the 64-bit kernel with a 16 KB base page.

**Release and grade.** IRIX 6.5.7 is not one of this repository's releases (6.5.30 and 6.5.22). Nothing here is evidence about those kernels, and a fact from one release does not fill a gap in another. Every fact is graded **inferred** except the two marked **observed**, which are observations on an emulator model running the shipped PROM and kernel, not on hardware. The basis is a reading of the 6.5.7 kernel's translation and fault code in source form, not a shipped binary of a covered release. The R10000 architecture points (entry count, ASID width, the global-bit AND, PageMask loaded by `tlbr`, the extended-context pointer) are checked against the MIPS R10000 Microprocessor User's Manual, version 2.0 of 10 October 1996, and cited below. The kernel facts marked "checked" were compared with the IRIX 6.5.30 IP27 kernel (`root/6.5.30/unix.IP27`) in a later verification pass, at the addresses given in the next section. Facts without a "checked" note are still only the reading of the 6.5.7 kernel. No fact here is graded established. Each one needs a 6.5.30 or 6.5.22 binary, read in full, before it can be.

## What was checked

R10000 User's Manual, version 2.0 (PDF page numbers):

- PDF page 49: the TLB has 64 entries, each translating two pages, with page sizes from 4 KB to 16 MB in powers of 4.
- PDF page 275: the ASID is an 8-bit field of EntryHi.
- PDF page 269: the Global bit, when set in both EntryLo0 and EntryLo1, makes the processor ignore the ASID in the lookup. That is the AND the kernel relies on below.
- PDF page 328: `tlbr` writes the entry's mask into PageMask, which is why the drop-in routine restores 16 KB afterwards.
- PDF page 289: XContext holds a pointer into the kernel page-table window in 64-bit addressing mode.

IRIX 6.5.30 IP27 kernel, read in full:

- `bootstrap` (`0xc0000000000437b4`) and `start` (`0xc00000000001a8dc`) write PageMask 0x6000 (16 KB) and Wired 7.
- `mapped_kernel_setup_tlb` (`0xc000000000043808`) writes index 1 with a 16 MB mask (0x1ffe000) and an entry that has the Global bit set.
- `tlbdropin` (`0xc000000000019b6c`) probes with `tlbp` under the current ASID. On a hit it does `tlbr` and `tlbwi`. On a miss it does `tlbwr`. It writes PageMask 0x6000 before the write.
- `utlbmiss` (`0xc00000000004d180`) loads the even and odd entries and executes `tlbwr`. It writes nothing else. The large-page variant `lpg_utlbmiss` (`0xc00000000004d1a8`) writes PageMask around the refill and restores 0x6000.
- `set_tlbpid` (`0xc000000000019d68`) re-stamps the ASID into indices 6 down to 2 with `tlbr`, an EntryHi rewrite and `tlbwi`.
- `flush_tlb` (`0xc000000000019d20`) writes an invalid entry at every index from its argument up to 63.

Changes from the verification pass: the count of wired entries on an unmapped build and the clock-pacing default were regraded to unknown (see below), and the invalid-entry address was corrected.

How the IP27 kernel uses the wired entries 2 to 6 for page-table pages, saves and replays them in `resume`, and sweeps the random area with `tlbwi`, is in [IP27 user faults and the second-context TLB slots](../../software/kernel/ip27-user-fault-and-tlb-second-context.md).

Constants are in [formats/r10k_tlb/format.toml](format.toml) and the generated page is in `formats/r10k_tlb/format.md`. The entry count and ASID width of the R10000 itself moved to the chips repository's `r10000_cp0` unit (both graded inferred there as here).

## Configuration

- **Inferred.** The TLB has 64 dual entries and an 8-bit ASID field (checked against the R10000 manual, PDF pages 49 and 275). The kernel uses 255 ASIDs and reserves ASID 0 for the kernel and system processes.
- **Inferred.** The 64-bit kernel's base page is 16 KB. The 4 KB page path belongs to the 32-bit kernel and is compiled out here.
- **Inferred.** The PageMask register is set to 16 KB at boot and stays there as the standing value.

## Wired entries

Seven entries are wired on the mapped kernel that IRIX ships for IP27 (checked: the 6.5.30 boot code writes Wired 7 on both of its paths). Unknown: how many an unmapped build wires. The 6.5.7 reading gave six, but no shipped IP27 kernel is an unmapped build and the 6.5.30 kernel has no path that writes a smaller value. Route: a shipped unmapped kernel, if one turns up.

- **Index 0.** The per-CPU data area together with the running thread's user page and kernel stack. It is global, 16 KB, and rewritten at every context switch to point at the incoming thread's kernel stack. **Inferred.**
- **Index 1, mapped kernel only.** Kernel text and data as one global 16 MB entry, installed once at boot. **Inferred.** (Checked: `mapped_kernel_setup_tlb`.)
- **Indices 2 to 6.** Per-process second-level user mappings, 16 KB each and tagged with the ASID. The fast fault handler uses them as rotating drop-in slots. The kernel keeps a shadow of them in the thread's user area and replays it on the return path. **Inferred.**

**Mapped or unmapped kernel.** The shipping IP27 product kernel is built with mapped text and data (the product build defines the flag), so it installs the 16 MB global entry at index 1 and wires seven entries. A bare simulator configuration can leave the kernel unmapped, with kernel text in the unmapped 64-bit segment, no TLB entry for it and six wired. Which one a guest is can be told by whether it installs a 16 MB global kernel-text entry at boot. Neither changes the page-size floor, the refill shape or the ASID results. **Inferred** (6.5.7 reading; see the unknown above for the unmapped count).

These are not segment-table entries. The 64-bit kernel reaches its page tables through the unmapped kernel segments and wires no segment table. **Inferred.**

## Refill and probe

- **Ordinary refill.** The handler reads the even and odd page-table entries for the faulting page from the page-table self-map window. The hardware places that window's address in the extended-context register. It writes EntryLo0 and EntryLo1 and installs the entry with tlbwr (write random). It does not write EntryHi, PageMask, Index or Random, so the ASID is not rewritten on a refill. **Inferred.**
- **Second-level miss.** A miss on a page-table page or an I/O-map page runs a separate locore handler that probes the TLB (two probe sites; on a hit in a global entry it reads the entry with the current ASID saved and restored around the read) before the second-level entry is dropped in. **Inferred.**
- The one probe inside the base refill handler is a workaround for the R4000 and the IP19 board and is compiled out for the R10000. **Inferred.**
- **Real fault completion.** A demand page, copy-on-write, first write or protection change installs through the drop-in routine. That routine probes with tlbp under the current ASID. On a hit it reads the entry with tlbr and rewrites it with tlbwi. On a miss it uses tlbwr. Afterwards it forces PageMask back to 16 KB, because tlbr can load a large-page mask. **Inferred.**
- An ordinary refill of a resident page therefore does no probe, and every real fault completion does. **Inferred.**

## Page sizes

- **Inferred.** Every PageMask write in the 64-bit kernel is 16 KB or larger. The only 4 KB writer belongs to the 32-bit path. Checked against the shipped 6.5.30 and 6.5.22 IP27 kernels: all 17 PageMask write sites were read and none writes below 16 KB; the list, the large-page mask formulas and the FrameMask value `0xc000` written at boot are in [ip27-pda-mapping-and-entrylo.md](../../software/kernel/ip27-pda-mapping-and-entrylo.md#pagemask-values-q0635-q0660).
- **Inferred.** Entries larger than 16 KB are installed by raising PageMask, writing the entry, and restoring 16 KB. This covers large pages of 64 KB and up, the 16 MB I/O DMA-map entries and the 16 MB kernel text and data entry.
- **Inferred.** Large pages are on by default on this board. A tunable sets a coalescing target of about one fifth of memory in 64 KB pages. Sizes from 256 KB to 16 MB are off by default. Large-page formation starts at 64 KB.
- **Inferred.** I/O DMA-map misses on IP27 install 16 MB entries. The 4 MB size belongs to a different platform.
- **Inferred.** The large-page refill path hands the base 16 KB size to the ordinary fast path, so it cannot form an entry smaller than 64 KB.
- **Inferred, and not a fixed value.** A tlbr loads the probed entry's mask, which can be a large-page value. One diagnostic read-out leaves an unrelated value in PageMask because of a defect in the kernel source. So PageMask is not always 16 KB after a read, and code must not assume it is.

## Pre-kernel phases: the same 16 KB floor

Release 6.5.7 source reading. **Inferred**, except the last item.

- The standalone boot library (the one the first-stage loader runs through) writes PageMask in one live place, its I/O-mapping routine, which saves the current mask, writes a large I/O-map size and restores the saved value. It never writes below 16 KB.
- The same library has a 4 KB writer, a compatibility callback for a 64-bit kernel running over 32-bit firmware. Its build guard and its callers keep it off the IP27 board.
- The IP27 PROM and the I/O PROM each set one standing PageMask of 1 MB for their whole run (1 MB is at least 16 KB, so the floor holds).
- The I/O PROM writes the reserved low bits of PageMask along with the size, so a PageMask write must mask those bits.
- **Observed** (an instrumented boot of the emulator model, one processor, PROM through IRIX to the login prompt): every PageMask value written with a valid entry was 16 KB, 1 MB or 16 MB. The one 4 KB PageMask seen had neither entry half valid, so it was a clearing write that translates nothing. This corroborates the source reading for the path the boot took. It does not show that the shipped PROM binaries match their source on a path the boot never took (diagnostics, netboot, the installer). Unknown; would be settled by reading the shipped PROM images' PageMask writes.

## Foreign-ASID probes and shootdowns

Every maintenance primitive that probes or reads the TLB follows one shape: save EntryHi, write a page number and an ASID into EntryHi, probe or read, then restore EntryHi. The ASID is often the target process's, not the running one. **Inferred.**

- **Single-page unmap or shootdown.** Probe for the target page under the target's ASID. On a hit, write one invalid entry with tlbwi. Then restore EntryHi. **Inferred.**
- **Protection change or query.** Probe, read with tlbr, read EntryLo0, EntryLo1 and PageMask, then restore EntryHi. **Inferred.**
- **Fault completion.** The probe uses the running thread's ASID and changes only the faulting page. It is the most frequent of these probes. **Inferred.**
- **Shootdown cost.** For each process that shares the address space, a shootdown issues one probe and at most one indexed invalidate for the page. A broadcast full flush is used only when more than 16 processes share the address space. **Inferred.**

## Context switch

- **Inferred.** Index 0 is rewritten at every switch with one tlbwi. The wired drop-in entries at indices 2 to 6 are replayed from the shadow with one tlbwi each, and no tlbr is issued. Index 1 is constant and untouched. No full flush happens.
- **Inferred.** The read-modify-write loop that re-stamps the ASID into the wired entries (tlbr, rewrite, tlbwi) runs only when a fresh ASID is allocated, not on each switch.

## ASID lifecycle and flushes

- **Inferred.** ASIDs are handed out per CPU by a least-recently-used allocator over the 255 usable values.
- **Inferred.** An ASID wrap does not flush the whole TLB. The allocator invalidates one non-wired entry every 255 ÷ (number of non-wired entries) uses and cycles through the non-wired entries. With 57 non-wired entries on the mapped kernel that is about every 4.5 uses. By the time an ASID is reused, every entry that could hold it has been cleared.
- **Inferred.** To flush an address space running on this CPU, the kernel writes invalid entries from the first non-wired index to the end, leaving the wired region alone. A space that is not running is flushed lazily: its ASID is marked stale on every CPU, so it gets a fresh ASID next time it runs, and no entry is touched.
- **Inferred.** A true broadcast full flush across CPUs happens only for an address space shared by more than 16 processes.

## Clock-paced recycle of the drop-in slots

- **Unknown.** The 6.5.7 reading described a clock-tick recycle of the drop-in slots, paced by a tunable that defaulted to 100 ticks, with an upper bound of about one flush per second. The 6.5.30 IP27 kernel's tick routine (`tlb_tick_actions`, `0xc0000000001b58b8`) is different: it counts down from 8, steps a cursor up to 0x3f and then reloads it with 7. The 6.5.7 reading's conditions were: the drop-in cursor has reached the end of the five slots and a per-address-space counter, advanced only on a clock tick taken in user mode with the cursor already exhausted, has reached the tunable; the handler then resets both and allocates a fresh ASID with the invalidate flag set, which discards the running thread's non-wired translations as a side effect. At a 100 Hz clock that read as at most one such flush a second, and only for a thread that stays CPU bound in user mode with exhausted slots. Nothing read in 6.5.30 shows a tunable or a default of 100, so the pacing figure and the rate bound derived from it are withdrawn. Route: read `tlb_tick_actions` and its caller in full and say what the cursor and the 8-tick counter drive.

## Invalidation idioms

- **Inferred.** To kill one translation, probe for the page and ASID. On a hit, write an invalid entry with tlbwi. An invalid entry carries an EntryHi of 0xa800000000000000 and a zero EntryLo. That address is in the unmapped 64-bit physical-window segment, so no translated access can match it (checked: `invaltlb` at `0xc000000000019ac8`, `flush_tlb` and `unmaptlb` build it with the same shift). The 6.5.7 reading called it a kseg0 page number, which the shipped code does not support.
- **Inferred.** To kill an entry by index, write an invalid entry at that index with tlbwi, with no probe. The ASID recycle scrub uses this form.
- **Inferred.** To flush a range, write invalid entries with tlbwi from a start index to the end. Boot and the non-wired region use this form (checked: `flush_tlb` loops from its argument to index 63).
- **Inferred.** Many invalid entries carry the same unmappable address. The kernel keeps only valid translations unique.

## Global bit

- **Inferred.** Mappings marked global: the kernel dynamic heap, the per-CPU data entry, the kernel stack page, mapped kernel text and data, the fork user area and the crash-dump maps.
- **Inferred (kernel use).** The effective global status of an entry is the hardware AND of the two halves' global bits (checked against the R10000 manual, PDF page 269). The kernel relies on that AND. When only one half of a pair is present, the fault drop-in copies that half's global bit into the empty half, so the AND gives the intended result.

## Kernel reads through ASID-tagged mappings

- **Inferred.** The kernel reads ASID-tagged mapped memory. The per-process page tables are reached through the self-map window, and the drop-in slots at indices 2 to 6 are ASID-tagged. A flush on an ASID change therefore cannot be narrowed to user-mode translations alone without losing mappings the kernel reads.

## R10000 interrupt-path probe

- **Inferred.** An interrupt taken in user mode, while the thread owns the floating-point unit and the page holding the faulting instruction is resident, triggers a workaround for an R10000 integer multiply and divide erratum. The handler re-reads the faulting instruction. It probes for that page under the current ASID with tlbp, reads the entry with tlbr, and restores PageMask to 16 KB. If the two instructions it re-reads straddle a page boundary, it does this for the adjacent page too.
- **Inferred.** The workaround is gated on processor revision. It is armed only on the original R10000, and the kernel turns it off at run time on the R12000 and later.

## Observed guest behaviour: Status segment-enable writes

**Observed** (emulator model, an idle IRIX guest; not measured on hardware): the guest writes the CP0 Status register's 64-bit segment-enable bits often enough that about one Status write in thirty toggles one. Software that models the TLB must treat that toggle as a mode change of its own and not as a TLB idiom; a count of whole-TLB flushes that does not separate this source from the ASID-change flushes above overstates the guest's flush rate. An earlier reading that the workload produced no full flushes came from a counter that booked a flush as full only when every address-space index was dirty. It was an artifact and is not evidence either way.

## What this page does not settle

No rate on this page is a measurement. This page does not say how often whole-TLB flushes happen on a running system. The flush cost depends on paths outside the TLB routines described here, and nothing in this import quantifies them.
