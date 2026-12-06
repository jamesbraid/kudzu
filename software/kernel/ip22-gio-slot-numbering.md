# GIO slot numbering in the IP22 kernel (Indy and Indigo2)

Question: what does IRIX itself call the GIO slot at each address (the names EXP0, EXP1 and GFX), in `hinv`, `ioconfig` or the
GIO probe? Read from the 6.5.22 IP22 boot kernel object (`6.5.22/usr/cpu/sysgen/IP22boot/kernel.o`; no linked IP22 kernel is
held and the 6.5.30 IP22 directory has one file) and from the IRIX source and installed headers.

## Answer

IRIX numbers the slots **0, 1 and 2** and names them only in source and headers: slot 0, slot 1 and the graphics slot
(`GIO_SLOT_0` = 0, `GIO_SLOT_1` = 1, `GIO_SLOT_GFX` = 2 in the installed `sys/giobus.h` and `sys/IP22.h`). The names EXP0 and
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

What shows no slot name: `hinv` (6.5.30) has no GIO string (its slot strings are for PCI, XIO and the Ebus only); `ioconfig`
(6.5.30) has none; the kernel's hardware-graph lookup `gio_hwgraph_lookup` (0x2105c) was not read, so whether a GIO board's
hardware-graph vertex is named by slot number is unknown.

Source facts are from the IRIX 6.5.7 public source; only installed header names are given.
