# IRIX 6.5.30 on IP32: how the kernel treats the R10000 family

Question: does the shipped O2 kernel treat an R12000 revision 2.x (270 and 300 MHz parts, 1 MB secondary cache)
differently from a 3.x (400 MHz, 2 MB)?

Answer: **no, except through the secondary-cache size field of Config.** Every CPU-type decision the kernel
makes tests the PRId implementation byte only, and the single place that reads a revision field for an R10000
family part keys on implementation 0x09 (R10000). Established for the direct PRId reads and the call sites
listed below; inferred that no other site tests a revision, because the call sites were found by pattern, not
by tracing every use of the saved PRId word.

Evidence base. No linked `unix.IP32` is held ([references/irix-files.md](../../references/irix-files.md)), so
this page reads the 6.5.30 IP32 boot objects directly: `usr/cpu/sysgen/IP32boot/kernel.o` and the members of
`os.a`. All offsets are file offsets inside the named object (relocations unresolved; names come from the
objects' own symbol tables). Nothing was run. 6.5.22 was not read for this page.

## What reads PRId

* There are 22 `mfc0 ..., PRId` instructions in the whole IP32 boot set, all in `kernel.o`. The accessor
  `get_cpu_irr` (0x13610) is the one read that returns the register to callers; the others sit in the cache and
  idle routines (`config_cache` 0x73a4 to 0x7728, `size_2nd_cache` 0x77f4, `_r4600sc_*` 0x5ba8 to 0x62d0,
  `wait_for_interrupt` 0x1534, `start` 0x1abc) and each isolates bits 15:8 (`andi 0xff00`) and compares them with
  implementation numbers.
* 241 calls to `get_cpu_irr` were found across `kernel.o`, `os.a` and the other archives. In each, the next ten
  instructions either shift right by 8 (implementation byte; mostly `sra 8` then `slti 35`, "implementation below
  0x23", which separates R10000-family parts from the R5000 and RM7000 families) or do not use the value as a
  CPU identity. None extracts the revision nibbles.
* The saved copy of PRId is stored at `os.a` `machdep.o` 0xb8 (in `coproc_find`) into a fixed low-memory word,
  and read back in `kernel.o` at 0x81f0 (`add_cpuboard`, the inventory record), 0x1d9fc
  (`hwperf_overflowed_intr`), 0x1f688 (`r1nk_perf_start_counters`), 0x1fa34 (`r1nk_perf_architecture`) and in
  `os.a` `syssgi.o` 0x70. All but the inventory record and `syssgi.o` take the implementation byte only.
* Revision-level compares that exist: `handle_ii` in `kernel.o` 0x1fdf0 (mask 0xfff0, an R5000 revision test),
  the `_r4600sc_*` routines (implementation 0x20/0x21/0x04, R4600-family, R4700, R4400), and the one below.
  None is reachable on an R12000.

## The one revision-keyed R10000-family site

`r1nk_perf_architecture` (`kernel.o` 0x1fa34) picks the performance-counter layout:

| Implementation | Revision major | Layout returned |
|---|---|---|
| 0x09 (R10000) | below 3 | 1 |
| 0x09 | 3 or more | 2 |
| 0x0e (R12000) | any | 4 |
| 0x0f (R14000, R16000) | any | 4 |
| other | | error message |

(The major nibble is `PRId >> 4 & 0xf`; `sltiu ..., 3` at 0x1fa6c.) So R12000 2.x and 3.x get the same layout.
Established.

## Config and the secondary cache

* `mlsetup` (`os.a` `startup.o` 0x0) calls `config_cache`, then `get_cpu_irr`; if the implementation is below
  0x23 it calls `getcachesz` (`kernel.o` 0x1494) and stores the result as the boot secondary cache size
  (`boot_sidcache_size`, `startup.o` 0x260).
* `getcachesz` takes Config bits 18:16 (SS) and returns `1 << (SS + 19)`, so 512 KB shifted left by SS. An
  R12000 with a 1 MB cache must read SS = 1, and one with a 2 MB cache SS = 2; there is no revision-dependent
  size path, and the line size field SB is not read here.
* `config_cache` (`kernel.o` 0x737c) takes the primary cache sizes for the R10000 family from Config bits 31:29
  (instruction, `1 << (IC + 12)`, 0x73e4 to 0x73f8) and 28:26 (data, 0x7410 to 0x7420); both read 3 for 32 KB. The
  R5000-family arm (0x7424) reads other bit positions instead.
* `mlsetup` also assumes 64 TLB entries (`ntlbentries`) and 54 random entries (`nrandomentries`) for every
  implementation below 0x23 (`startup.o` 0x12c to 0x134), and `start` (`kernel.o` 0x1b24) writes Wired as 10.
  Not revision-keyed.
* Whether the kernel rewrites Config.K0 for R10000-family parts was not traced on this pass.

## What the kernel therefore sees of an R12000

The difference between a 2.3 part and a 3.5 part is the printed PRId word (`hinv` prints the revision from the
saved word) and the Config SS value, never a code path. Whether the emulator hits the O2 double panic for another
reason is outside this page; the binary gives no revision branch to blame.

## Not read

* Linked-kernel behaviour: `unix.IP32` is not held, so a link-time difference from the objects is unobserved.
* The IP28 kernel and 6.5.22 IP32 objects.
* Uses of the saved PRId word reached through a copy (a register or a global other than the one above) were not
  searched; that is why "no revision-keyed site" is inferred, not established, beyond the sites listed.
