# GIO slot numbering in the IP22 kernel (Indy and Indigo2)

Question: what does IRIX itself call the GIO slot at each address (the names EXP0, EXP1 and GFX), in `hinv`, `ioconfig` or the
GIO probe? Read from the 6.5.22 IP22 boot kernel object (`6.5.22/usr/cpu/sysgen/IP22boot/kernel.o`; no linked IP22 kernel is
held and the 6.5.30 IP22 directory has one file) and from the IRIX source and installed headers.

## Answer

IRIX numbers the slots **0, 1 and 2** and names them only in source and headers: slot 0, slot 1 and the graphics slot
(`GIO_SLOT_0` = 0, `GIO_SLOT_1` = 1, `GIO_SLOT_GFX` = 2 in the public 6.5.7 kernel headers). The names EXP0 and
EXP1 are not IRIX names: no string `EXP0`, `EXP1` or any slot name exists in the IP22 kernel object, in `hinv` or in
`ioconfig` (6.5.30). Established for the strings (searched with a positive control: the same scan finds `setgiovector`,
`gio_err_stat` and `GIO slot number out of range` in the kernel object).

| IRIX slot | Source constant | Physical window (IP22) | Config register |
|---|---|---|---|
| 2 (graphics) | `GIO_SLOT_GFX`, window `GIO_SLOTGFX` | 0x1f000000 | none defined in the header |
| 0 | `GIO_SLOT_0`, `GIO_SLOT0` | 0x1f400000 | 0x1fa20000 |
| 1 (Indy only) | `GIO_SLOT_1`, `GIO_SLOT1` | 0x1f600000 | 0x1fa20004 |

Windows and register addresses are from the public 6.5.7 headers (established as source facts); the 6.5.22 binary agrees on
the numbering: `setgiovector` (`kernel.o` 0x4544) rejects a slot or level outside 0 to 2 (two `slti ...,3` tests at 0x4550 and
0x4578) and prints "GIO slot number out of range"; `setgiogfxvec` (0x7284) and `giogfx_intr` (0x71ec) are the graphics slot's
own vector routines, so the graphics slot is not one of the two numbered by the generic call (`giogfx_tbl`, 0x7b8).

**Mapping to the manual and Linux names.** Linux and NetBSD's EXP0 (0x1f400000) is IRIX slot 0 and EXP1 (0x1f600000) is IRIX slot 1; GFX (0x1f000000) is IRIX's graphics slot. Established from the addresses above (the three IRIX windows equal the three Linux addresses). Slot 1 exists on the Indy only (the IP22 kernel's own comment says "slot 0, slot 1 (IP22B/IP24 only), gfx"); the system file says the Indigo2 has three physical connectors but only two slots, graphics and slot 0, so the manuals' "logical slot 0 and 1" pairs on the Indigo2 share IRIX slot 0 (Inferred: the manual figures were not read here). Which manual slot (the Indy's "GIO slot 0" and "GIO slot 1") equals IRIX slot 0 and 1 is not stated in any shipped file; the equal numbering is Inferred, and the physical-connector order on the board is Unknown (settled by the Indy owner's guide figure or a board photograph with a board in each slot).

**What IRIX prints for a GIO option.** `hinv` has no GIO slot label for most boards: it names the option by its function (for example "GIO SCSI controller N", "IRIS GIO TokenRing controller gtrN", "GIO 100BaseTX Fast Ethernet: gfeN", "GIO Synchronous Communications board N") and only the Fore ATM GIO card prints a slot, as "GIO_slot S, unit U" with S the IRIX slot number above. The GIO probe identifies a board by the ID word read at the slot address (8-bit IDs below 0x80, 32-bit above): 0x01 low-cost FDDI (XPI), 0x02 token ring, 0x04 synchronous ISDN, 0x06 Canon interface, 0x08 and 0x09 JPEG, 0x0a and 0x0b XPI mezzanine FDDI devices 0 and 1, 0x0e 8-port Ethernet, 0x30 IVAS video, 0xb8 100BaseTX Ethernet (`gfe`); 32-bit 0x85 ATM, 0x87 16-bit SCSI card, 0x8c SMPTE 259M video, 0x8d a compression board. Established from the 6.5.7 kernel and `hinv` source and the system-file comments (the 6.5.30 IP22 kernel is not held, so the 6.5.22 object's strings are the only binary check, above). The Indy dual-head and Presenter guides were not available, so the name of the shared head on slot 1 is Unknown.

What shows no slot name: `hinv` (6.5.30) has no GIO string (its slot strings are for PCI, XIO and the Ebus only); `ioconfig`
(6.5.30) has none; the kernel's hardware-graph lookup `gio_hwgraph_lookup` (0x2105c) was not read, so whether a GIO board's
hardware-graph vertex is named by slot number is unknown.

Source facts are from the IRIX 6.5.7 public source; only installed header names are given.
