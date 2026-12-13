# Fibre Channel driver objects in the 6.5.30 boot sets

Question: how does IRIX see the XIO Fibre Channel card: which driver (`ql` or `qlfc`), which `hinv` strings, which paths, which
kernel configuration, and which releases on which machines? Only the first part and the per-platform presence can be read from
the objects held; the rest is recorded as unknown below.

## Two driver families, not one

Read from the file lists of `usr/cpu/sysgen/IPnnboot/` in 6.5.30; the archive members were listed with `ar t` for the IP30 set only and are assumed the same elsewhere:

| Object | Members | Meaning | IP27 | IP30 | IP35 | IP32 |
|---|---|---|---|---|---|---|
| `fcadp.a` | `hwlip.o`, `hwutil.o`, `hwconfig.o`, `hwintr.o`, `hwtrans.o`, `ulmutil.o`, `fcadp.o` | the native host-adapter driver, with its loop (LIP) and transmit-control-block code | yes | yes | yes | no |
| `fcal.o`, `fcidbg.o` | the Fibre Channel arbitrated-loop layer and its debugger table | loop layer shared by both adapter families | yes (`fcal.o`) | yes | yes | `fcal.o` only |
| `ql.o`, `qlidbg.o` | | a QLogic driver by name; its role next to `qlfc.a` was not read | yes | yes | yes | no |
| `qlfc.a` | `qlfc.o`, `ql2100_fw.o`, `ql2200_fw.o`, `ql2300_fw.o` | QLogic ISP2100, 2200 and 2300 driver with the three firmware images | yes | yes | yes | yes (`qlfc.a` present with `qlfcstubs.a`) |

An XIO board can only sit in the XIO machines (Octane, Origin 2000, Origin 3000), so the driver for it is expected among the objects
present on IP27, IP30 and IP35 and absent from the O2 set; `fcadp.a` is the only family with that pattern. Inferred from the
presence pattern; no routine was read here that registers `fcadp` against an XIO widget part number.

## What `hinv` prints

`hinv` (6.5.30) has a table of PCI Fibre Channel names: "Fibre Channel QL2200A", "QL2300", "QL2310", "QL2340", "QL2342 Port 1/2",
"LS929X Port 0/1", "LS949X Port 0/1", "LS939X" and "Prisa PCI-64 Dual Fibre Channel". It has no Adaptec string, no `fcadp` string
and no XIO Fibre Channel text of its own. Established for the strings (positive control: the same scan finds the QLogic names);
what the XIO board's inventory line looks like is **unknown**.

## Not answered here

Hardware-graph paths for the board, the kernel configuration lines (`master.d` and `system` entries) for `fcadp`, and which
IRIX release first or last supports each machine: the installed configuration files are not held, and no per-release comparison
of `fcadp.a` was made (only 6.5.30 was listed). Routes: extract `master.d` and `system` from the installation media
(the IP27, IP30 and IP35 6.5.22 trees hold only the object archives), compare `fcadp.a` members across the 6.5.22 and 6.5.30
boot sets.

## Residual-info block and the untransferred count (XT-FC-2P, `fcadp`)

Search names: XT-FC-2P, `fcadp`, `sh_get_residual_length`, "residual mismatch", residual-info block at response offset 0x80, SG cache, `sg_cache_ptr` 0x8 (flat) and 0xb (list). Read from the 6.5.7 `fcadp` source and from the 6.5.30 IP27 `fcadp.a` (`hwutil.o` `sh_get_residual_length` 0x32f4, `fcadp.o` `fc_scsi_complete` 0x5438); the shipped routine has the same structure as the source. Established.

- **When it runs.** Only when a command ends with an FCP_RSP frame (`fc_scsi_complete`, call at `fcadp.o` 0x5504). The driver first takes `sr_resid` from the FCP_RSP: the residual count when the under-run flag is set; an over-run flag fails the command; with neither flag and no response or sense length valid the command is a hard error ("FCP_RSP_STATUS 0"); otherwise 0. It then asks the adapter-support routine for its own count and, **only when that count is non-zero and differs from `sr_resid`**, prints `cmd 0x%x - residual mismatch %d/%d` (FCP_RSP residual, then adapter count; compare at 0x5518) and fails the request as a hard error with the whole buffer untransferred. A block that yields 0 therefore never mismatches. Established.
- **Where the block is.** 16 bytes at offset 0x80 of the per-command response area (the FCP_RSP buffer). Layout, in memory order: bytes 0 to 7 a 64-bit little-endian bus address (next SG page); bytes 8 to 10 the residual of the current segment, 24-bit little-endian; byte 11 reserved; byte 12 the high nibble is the current SG index (low nibble unused). The routine clears the 16 bytes after use. Established.
- **No byte swapping on the machines this was read for.** The driver's control-structure swap routine (`fc_swapctl`, `fcadp.o` 0x780) is an empty routine in the 6.5.30 IP27 build (and the source builds it out), so memory holds the chip's little-endian image as written; a model should write the block exactly in the layout above, with no 8-byte reversal. Established for IP27 6.5.30 and 6.5.7 source; the IP30 and IP35 builds were not compared (Inferred the same).
- **The computation.** (1) residual = the 24-bit value at +8. (2) If the 8-byte pointer at +0 is **zero**, that is the answer. (3) If it is non-zero it is **dereferenced as an SG-list position**: `d = (pointer - 128 - bus address of the command's SG array) / 16 + index - 1` is the current descriptor's number in the SG array. If that descriptor's last-element flag (descriptor byte 11, the top byte of its length word) is clear, the routine adds the 24-bit length (descriptor bytes 8 to 10) of **every following descriptor, up to and including the one whose flag is set**. Descriptors are 16 bytes: 8-byte bus address, 32-bit length whose top byte is the last-element flag, 4 reserved. (4) The sum is returned. So it does dereference the pointer and sum descriptor lengths when the pointer is non-zero; it never sums anything when the pointer is zero. Established. That the pointer is the bus address of the SG page after the one the sequencer was reading (list base plus 128 times the page number, since the routine subtracts 128 from it) is Inferred from the arithmetic; real hardware's value in flat mode is Unknown (settled by a bus capture or a chip document).
- **Flat and list mode.** A single-page buffer uses the embedded address and length in the command block (`sg_cache_ptr` 0x8) and there is no SG array; a multi-page buffer builds an array of 16-byte descriptors, sets the last-element flag on the final one, and points the command at it (`sg_cache_ptr` 0xb). In flat mode the routine is still handed the command's (unused) SG-array buffer as its base, so a non-zero pointer sends it reading unrelated memory: with the model's pointer equal to the data buffer address this gives the reported 2208 and 3099431 and, with the halves reversed, a wild address. Established for the mechanism; the exact garbage sums are not reproduced.
- **What to put in the block for a 16-of-2056 short transfer in flat mode:** pointer 0, bytes 8 to 10 = the untransferred count 2040 (`f8 07 00`), the index nibble 0 (ignored when the pointer is zero). Then the adapter count equals the FCP_RSP residual 2040 and no mismatch is printed. For list mode: the residual of the descriptor being transferred when the transfer stopped, the pointer and index naming that descriptor as above, and later descriptors summing to the rest. Established for what the driver accepts; what a real chip writes is Unknown.
