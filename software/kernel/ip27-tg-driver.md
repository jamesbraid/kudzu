# IP27: the gigabit Ethernet driver (`tg`, Broadcom BCM5701 / BCM5704 / BCM5788) on Origin 200 and Origin 2000 kernels

Scope. IRIX 6.5.30 `usr/cpu/sysgen/IP27boot/if_tg.o` and the same code linked into `unix.IP27` (kernel address =
object offset + 0xc0000000000cf9a0 for this object). Names for this page: `tg`, `if_tg`, `tg_recv`, `tg_init_card`,
`tg_reset_card`, Tigon3, BCM570x, PCI 0x14e4 with device 0x1645, 0x1648 or 0x16a8, firmware progress register 0x5034,
mailbox 0xb49a89ab, panic PC 0xc0000000000dc57c, bad address 0xc0000fc000000000. The IP35 build of the same driver is read
in [the IP35 tg page](ip35-tg-driver.md); offsets below are IP27-object offsets and do not match that page's. Each fact
says which release it was read in. "Model" means an emulator run, which shows model behaviour, not hardware.

## Is it in the Origin 200 kernel, and what does it match

- Established (6.5.30 and 6.5.22 build trees, linked kernel): the Origin 200 / 2000 class (`IP27boot`) holds `if_tg.o`
  and `if_eg.o` and `unix.IP27` links both. The device table `tg_devids` (.data +0x170, five rows) is byte-identical
  to the IP35 table: vendor 0x14e4 with device 0x1645 / 0x1645 / 0x1645 / 0x1648 / 0x16a8, subsystem vendor 0x10a9
  (SGI) with subsystem device 0x8010 / 0x8011 / 0x8012 / 0x8013 / 0x8014.
- Established: `if_tginit` (0x8e68) registers each distinct vendor/device pair (0x14e4:0x1645, 0x14e4:0x1648,
  0x14e4:0x16a8) with the PCI layer under the driver prefix `if_tg`. `if_tgattach` (0x910c; kernel 0xc0000000000d8aac)
  then walks all five rows and needs the subsystem pair as well; for a card with another subsystem it prints
  "Ignoring unsupported sub_vendor_id=0x%x sub_device_id=0x%x" and does not attach. A generic Broadcom board therefore
  does not attach even though the kernel's PCI layer routes it to the driver.
- Established: the interface is named `tg%d`; the hardware-graph node for the character device is `/hw/net/tg%d`
  ("Could not create /hw/net/%s" when it fails). Options come from the `tg_parms` table (.data +0x300) and from
  `TGIOC_*` ioctls (for example ignore-link-change). There is no separate configuration program for `tg`; the card
  needs no firmware download (contrast `eg`, see [network adapter drivers by platform](network-adapter-drivers-by-platform.md)).
  No setup is needed to bring the interface up. Read from the 6.5.30 install media: the driver's `master.d` entry
  (flag `cs`, prefix `if_tg`, depends on `bsd`, no tunables) is selected by `USE: if_tg` in the generic kernel
  system file, which has no IP27-specific variant, so it is in the Origin 200 kernel (inferred from the absence of
  a variant; the IP30 and IP35 variants carry the same line). Tunables live in `/etc/config/tgconfig.options`
  (interrupt coalescing mode and counts, MAC-address override mask and value, broadcast accept, hardware checksum
  on receive and transmit, interrupt CPU, send queue size, autonegotiation, link preference, flow control, IP
  fragmentation and TCP segmentation offload; all have defaults). The network start-up script finds the interface
  from the list `ifconfig -a` prints (`tg0` is chosen as the primary interface only when no other family is
  present), and when the options file is non-empty and `/hw/net/if_tg` exists runs `tgconfig -s`, a shell wrapper that runs the
  device-configuration tool on `/hw/net/if_tg` with that file. Established (shipped files); not run.

## Station address (accepts an all-zero address)

- Established (6.5.30 IP27): `tg_get_macaddr` (0xc678) copies 8 bytes from BAR + 0x410 (address slot 0, high then low),
  optionally merges a configuration override (value and mask in the driver record: `(reg & ~mask) | (override & mask)`)
  and keeps 6 bytes. Neither it, `tg_open` (0x9840) nor `tg_init_card` tests the result for zero. A zero or
  all-ones address goes straight to `ether_attach`. The driver does not read the EEPROM for it. `tg_setmacaddr`
  (0xc76c) later writes the address into the four slots at BAR + 0x410 and seeds the transmit back-off register at
  0x438 with the sum of the six bytes.

## Reset, and what register 0x5034 has to do (`tg_reset_card`, 0x9f10)

- Established: after setting GRC_MISC_CFG (BAR + 0x6804) bit 0 (core clock reset), with a 100 microsecond delay and a
  400 microsecond wait for the bit to clear ("TG3_GLOBAL_RESET bit did not clear" otherwise), and 0x4000 |= 2, the
  driver writes the magic 0x4b657654 to the firmware mailbox (BAR + 0x8b50, that is SRAM offset 0xb50).
- Established, wait loop (up to 750 passes of 1 ms): read the progress register at BAR + 0x5034. Keep the last value
  seen, starting at -1. If the value equals the last one, do nothing. If it changed, it must be one of 1, 5, 0x15
  or 0x1d; any other new value prints "Firmware load failed. Progress code=0x%x" and the reset returns an error. After
  that check the mailbox: reaching 0xb49a89ab (the complement of the magic) is the success test. Timeout prints
  "Firmware did not initialize".
- Established: there is no special case for 0xffffffff. It is simply one value: from the start state (-1 as 32 bits)
  it counts as "unchanged" and is ignored; after any earlier value it counts as a new non-milestone code and aborts.
  A model must therefore either keep 0x5034 at one of the four milestones (or unchanged) until it writes the
  complemented magic, or leave it constant. Completion is signalled only by the mailbox, never by 0x5034.

## Initialisation order (`tg_init_card`, 0xaa34 to 0xb76c; `tg_init`, 0x8898)

`tg_init` sets the interface state to coming-up, runs `tg_reset_card`, rebuilds buffers and calls `tg_init_card`.
If that returns nonzero the state goes back to down and the error is returned; on success it fills the receive rings and
the state becomes up. Order inside `tg_init_card`:

1. PCI configuration dword 0x6c write, then GRC mode (BAR + 0x6800) bits 0x00020000, 0x10000000, 0x00010000 set one
   after another; GRC_MISC_CFG (0x6804) low byte cleared then set to 0x84.
2. Buffer-manager filter registers 0x4408 to 0x4430; BUFMGR_MODE (0x4400) |= 6, then wait for bit 1 to clear,
   10 tries of 1 ms. Failure prints "TG3_BM_ENA bit did not clear" and returns an error.
3. Ring control blocks: standard ring at 0x2440 to 0x2450 and the others at 0x2458 to 0x246c, each with a 64-bit bus
   address from `pciio_dmatrans_addr`; the 16-entry block tables in controller SRAM (BAR + 0x8100, 0x8200, ...) are zeroed.
4. `tg_setmacaddr`, then writes to 0x43c, 0x464, 0x500, 0x2010, 0x2014, 0x2018, 0xc08, 0xc0c.
5. Host coalescing: write 0 to HOSTCC_MODE (0x3c00) and wait for it to read zero, 20 tries of 1 ms; failure prints
   "Host Coalescing Mode Rgtr did not clear" and returns an error. Then `tg_set_coal`, 0x3c18 to 0x3c24 cleared, the status
   block bus address at 0x3c38 and statistics block at 0x3c30, 0x3c28 = 0xf4240, 0x3c40 = 0x300, 0x3c44 = 0xb00,
   HOSTCC_MODE = 0x402 (with 0x100 added except on chips whose id byte is 0x70 or 0x71).
6. Engine enables: 0x3000, 0x2000, 0x3400, MAC_MODE (0x400) = 0x00e00000 then |= 0xd800, 0x6808 |= 0x9008, 0x204 = 0,
   0x6400, write DMA (0x4c00) = 0x3fe, read DMA (0x4800) = 0x3fe, 0x2800, 0x3800, 0x1000, 0x1c00, 0x2c00, 0x2400 = 0x12,
   0xc00, 0x1800, 0x1400, then 0x45c, 0x468, 0x454, 0x40c, 0x450.
7. A 10 microsecond delay, link state record cleared, PHY mode word set to 1, then `tg_init_phy`; a nonzero return prints
   "Could not initialize PHY; rc=%d" and fails. After it: `tg_init_promisc`, `tg_init_multicast`, `tg_enable_intrs`.

Consequence. Between ring set-up and the first engine-enable write the only two exits are the buffer-manager wait and the
host-coalescing wait (items 2 and 5). An initialisation that stops with rings and filters written but never writes the
engine-enable block has failed in one of those two waits (or in an earlier register wait in the model); the cmn_err text
tells which. Which one a given trace hit is Unknown without that text or the full ordered register trace.

## Why the PHY is re-initialised about once a second (`tg_watchdog`, 0x81d8)

- Established (6.5.30 IP27): the watchdog runs only while the interface is up. It calls `tg_link_state_changed`
  (0xc88). The driver sets its PHY mode word to 1 in only one place, so only the MAC-status branch of that routine
  exists: it reads MAC_STATUS (BAR + 0x404) and masks 0x18 (bit 4 sync changed, bit 3 configuration changed), calls
  the fibre helper if the card is fibre, then writes 0x18 back to clear. A nonzero masked value (and for copper cards
  the "ignore link change events" flag clear) makes the watchdog call `tg_init_phy`, the full bring-up that prints
  "tg%d: Initting Phy...". The MII-interrupt branch (MAC_STATUS 0x00800000) is not compiled into any reachable path.
- Established consequence: if a model leaves bit 3 or 4 of MAC_STATUS set again after the driver clears them (sticky bits, or
  a link-change event raised each tick), the PHY is re-initialised every watchdog tick. The station address has no
  part in this. The copper bring-up (`tg_init_copper_phy`, 0x20e4) reads PHY register 0x1a twice, writes 0x18 = 2
  and 0x1b = 0xffff, reads BMSR (register 1) twice for the link bit, and waits 500 ms for the link to settle.

## Receive: status block and the 0xc0000000000dc57c fault

- Established: `tg_intr` (0xbd1c) reads these halfwords of the status block: +0x08 jumbo ring consumer, +0x0a standard
  ring consumer, +0x10 receive return-ring producer, +0x12 send consumer. It hands the return ring (from its shadow
  consumer to the +0x10 value) to `tg_recv` (0xc9ac).
- Established: a return descriptor is 32 bytes: +0 buffer bus address, +8 halfword ring index, +10 length, +12 type,
  +14 flags (0x20 jumbo ring, 0x400 error). `tg_recv` loads the mbuf pointer from a per-ring table indexed by that
  halfword, clears the slot, then reads the mbuf's data offset at mbuf + 8 (instruction `ld s2,8(s4)` at object
  offset 0xcbdc = kernel 0xc0000000000dc57c). The fault with bad address 0xc0000fc000000000 is that load with the table
  slot holding 0xc0000fbffffffff8, i.e. a descriptor index that was never posted (the slot is not an mbuf pointer).
  The PC lies in `tg_recv`, not in the generic Ethernet input path.
- Inferred: the cause seen in the model was a swapped pair: the send-consumer index written at status offset 0x10 and
  the receive producer at 0x12, so the driver walked a return descriptor that was never filled. Putting the receive
  producer at +0x10 and the send consumer at +0x12 removed the fault. The exact origin of the constant itself
  (zero descriptor index versus garbage) was not derived: Unknown, would be settled by dumping the return descriptor and
  the table slot at the fault.

## DMA mapping of buffers versus rings (what bus addresses to expect)

- Established (6.5.30 IP27): `if_tgattach` creates one map with `pciio_dmamap_alloc` (buffer size 4, flags = a per-chip
  virtual-channel word (0x02000000 on the 5701, depending on configuration dword 0x70 bit 2 and the function number on
  the 5704/5800) | 0x61, where 0x61 is "fixed", 64-bit capable, data). Transmit (`tg_send`) and receive refill
  (`tg_fill_common_internal`) convert each mbuf with `kvtophys` and `pciio_dmamap_addr`.
- Established: the status block, statistics block and the ring control blocks use `pciio_dmatrans_addr` with the same
  channel word | 0x50 (64-bit, command). On a Bridge the two come back as direct 64-bit PCI addresses with different
  attribute nibbles: command mappings start 0xa3 and data mappings 0xaa (target 0xa, then the attribute bits; see
  [pciio driver interface](pciio-driver-interface.md)). So a ring at 0xa3.... and a buffer at 0xaa.... are both the
  normal shapes and are not a mismatch. Why a frame read back as zeros from a data address cannot be told from the
  driver (it only hands the address to the controller): the controller's DMA path into guest memory is the place
  to look. Unknown, would be settled by comparing the address the model's DMA engine receives with the one the driver stored.
