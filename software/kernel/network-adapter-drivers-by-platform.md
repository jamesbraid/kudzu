# Which NIC drivers each IRIX 6.5 kernel class links: `tg`, `eg` and `xg` (Xframe) on Origin 200 / Origin 3000 / Octane

Names for this page: `xg`, `if_xg`, `xframe`, Neterion, S2io, Xframe II, 10 Gigabit Ethernet, PCI 0x17d5:0x5831 and
0x5731, subsystem 0x10a9:0x8020, `eg`, Tigon2 / Alteon AceNIC, `egconfig`, `tg`. Read in the 6.5.30 and 6.5.22 build
trees (linked `unix.IP27`, `unix.IP30`, `unix.IP35` and the relocatable driver objects of each `IPnnboot`).

## Presence by kernel class

| driver | IP27boot (Origin 200, 2000) | IP30boot (Octane) | IP35boot (Origin 300, 3000, Fuel) |
|---|---|---|---|
| `if_tg` | 6.5.30 and 6.5.22 | yes | yes |
| `if_eg` | yes | yes | yes |
| `if_xg` | no | no | 6.5.30 only |

Established. No linked `xframe` symbol exists in any 6.5.30 or 6.5.22 kernel (the one name containing the string,
`llc2_rxframe`, is unrelated), because a driver is linked into a kernel only when that class's boot directory holds its object. The Origin 200 kernel cannot contain `xg`: the object is absent from its boot directory (a
link-time exclusion, not a probe refusal). The 6.5.22 IP35 boot directory also lacks it.

## `xg` (Xframe 10 Gigabit, 6.5.30 IP35 only)

- Established: the match table `xframe_devids` has two rows of 0x80 bytes: 0x17d5:0x5731 and 0x17d5:0x5831 (both are
  accepted; which one a card shows in which mode was not read, Unknown), each with subsystem 0x10a9:0x8020. The match routine
  (`xframe_pci_cfg_rd_all`) compares only vendor and device; the subsystem fields are in the table but not compared.
  No match returns EINVAL. On a match it sets bits 0x140 (SERR and parity error enable) in the command register.
- Established: `if_xframeinit` registers each distinct vendor/device pair with the PCI layer under the driver prefix
  `if_xframe`. `if_xframeattach` allocates 0x1780 bytes of state, maps BAR window 0 (space 8, 0x3130 bytes) and window
  2 (space 10, 0x100000 bytes), allocates a 64-bit DMA map with flags 0x1061, names the interface `xg%d` and announces
  "10 Gigabit Ethernet: xg%d, module %s, %s %s bus %d slot %d". PCI-X speed strings ("66 MHz", "133 MHz") are reporting
  and tuning only, not gating.
- Established: the attach path has no platform check. All 97 external symbols of the object resolve in the Origin 200
  kernel as well as in IP35's, so the object itself is portable; only its absence from the boot directory keeps it out.
  Linking it into another class would be a configuration change, not a code change. Unknown whether it would run
  there (not tried).
- Unknown: the driver's tuning file (`master.d` entry) was not held; it would settle the tunables.

## `eg` (Tigon2, SGI device 0x10a9:0x0009)

- Established: `if_eginit` registers vendor 0x10a9 (SGI) device 9 under `if_eg`. The card has no firmware in ROM the
  driver can use: the userland tool `egconfig` carries a Tigon2 firmware image and loads it through an ioctl on the
  interface; until then `eg_init` fails with "eg%d: No Firmware found" and `ifconfig` is refused ("Please run egconfig eg%d
  before running ifconfig for this interface"). The network start script runs `egconfig` with the interface's options file
  before `ifconfig` for every `eg*` interface and prints "Downloading firmware for <interface>".
- Established (6.5.7 source; message text confirmed in 6.5.30 `if_eg.o`): the driver requires firmware major release 12
  ("egconfig driver mismatch, driver needs rev 12, egconfig is rev %d"). The 6.5.7 image is 12.4.3 with text at
  0x4000, length 0x117c0. Options: `-l` turns link negotiation off, `-r n` (2 to 6) sets the number of receive
  request buffers ("illegal RRB value, using 2" otherwise). The 6.5.30 `egconfig` binary was not held, so its image
  version is not verified. There is no separate firmware file or add-on package: the image is inside the tool.
