# Origin 200 PCI slot map (IP29 base I/O, `sn00_vmc`): which device number is what, which are option slots

Names for this page: Origin 200, SN00, IP29, IO board, PCI slot, device 0 to 7, `pcibr_hints_dualslot`, host/guest pair,
`sn00_rrb_alloc`, `ql`, QLogic, IOC3, option slots 5 6 7. Read in IRIX 6.5.7 source (`sn00_vmc`, `sn00_rrb_alloc`) and the
6.5.30 `unix.IP27` binary (addresses below).

- Established (source, confirmed in 6.5.30): the Origin 200 base I/O uses the Bridge's eight device numbers as follows.
  Devices 0 and 1 are the two QLogic SCSI controllers, 2 is the IOC3 (serial, Ethernet, real-time clock), 3 is
  the IOC3's guest slot, 4 is unused, and 5, 6 and 7 are the three PCI option slots.
- Established: `sn00_vmc` (a local function, reached from the SN00 board init) calls `pcibr_hints_dualslot(bridge, 2, 3)`
  at 0xc0000000000259e0 and then `pcibr_hints_subdevs(bridge, 2, 0xff)`. A dual slot ties a host device (2) to a guest (3)
  so that both share request, grant and interrupt lines; the hardware graph gets `.host` and `.guest` edges. This is the
  only pair on the base board; a device at 3 or 4 in a test setup is not an option slot, and device 4 has no pairing.
  The board registers part numbers SN00, SN00A, SN00B, SN00C and SN00D and the inventory entry for the Origin 200
  I/O board (class value 3).
- Established: `sn00_rrb_alloc` (0xc000000000025794) divides the Bridge's read response buffers among the option slots
  5, 6 and 7 from the vendor ids recorded for them: slot 6 draws on the even buffers, slots 5 and 7 on the odd ones.
- Established: other boards use other pairings. The Origin 2000 `IO6` board pairs 2 with 4
  (`pcibr_hints_dualslot` at 0xc000000000089ff8); the four-IOC3 `MENET` card pairs (0,4), (1,5), (2,6), (3,7)
  (calls at 0xc00000000008a104 to 0xc00000000008a134). Those are not the Origin 200 map.
- Inferred: a PCI card placed in an option slot appears at device number 5, 6 or 7 on that machine's Bridge; the
  physical connector labels were not read.
