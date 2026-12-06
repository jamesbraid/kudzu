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
