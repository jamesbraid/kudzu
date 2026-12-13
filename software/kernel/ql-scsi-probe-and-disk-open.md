# QLogic SCSI (`ql`, ISP1040/1020) bus scan, and what a disk open sends afterwards

Names for this page: `ql`, QLogic ISP1040, `qlattach`, `ql_probe_bus`, `qlinfo`, INQUIRY, SCSI completion status 0x15
(data underrun), "HARD ERROR: completion status", "Unknown device name .../target/1/lun/0/disk/partition/0/block",
`dkscopen`, TEST UNIT READY, MODE SENSE, READ CAPACITY. Read in IRIX 6.5.7 source and in `unix.IP27` 6.5.30
(`qlattach` 0xc0000000000cb36c, `qlinfo` 0xc0000000000ca560, `qlcommand` 0xc0000000000ca528, `scsi_device_update`
0xc0000000000c4774, `scsi_disk_update` 0xc0000000000c45cc, `dk_base_namespace_add` 0xc0000000000c2590); the 6.5.22
`unix.IP27` has the same `qlinfo` logic at 0xc0000000000d5fd8. Emulator behaviour mentioned is model behaviour only.

## What enumeration sends (one command per target and LUN)

- Established (6.5.7 source, 6.5.30 and 6.5.22 binaries): `qlattach` calls `ql_probe_bus`. For each target other than
  the initiator it creates the device vertex and calls `qlinfo`, which sends exactly one INQUIRY: CDB
  `12 <lun<<5, only when the target reports a SCSI level below 3> 00 00 40 00` (allocation length 64, 6-byte
  CDB), 1000-tick timeout, a 64-byte buffer. Retries: twice more on attention or command-timeout status, up to eight
  times with a 50-tick delay on SCSI status BUSY. If `qlinfo` returns nothing the target's vertices are removed; otherwise
  LUNs 1 and up are probed the same way when the controller is set to probe all LUNs.
- Established: no TEST UNIT READY, MODE SENSE, READ or READ CAPACITY is sent during the scan. On a good INQUIRY of a
  direct-access device `scsi_device_update` calls `scsi_disk_update`, which calls `dk_base_namespace_add` and creates the
  `.../target/N/lun/0/disk/partition/N/block` namespace at once. The partition nodes exist even if the disk is dead.
  Tape (type 1), CD-ROM (5) and optical (7) go through their own updaters.
- Established: an INQUIRY is accepted only if the command completes with host status good and SCSI status GOOD. The
  QLogic interrupt handler maps completion code 0x0000 (complete) and 0x0015 (data underrun) both to good, passing the
  residual count back, so an underrun with a short 36-byte INQUIRY is fine. Code 0x0001 (incomplete) with the
  timeout flag (0x0040) and no "got target" flag (0x0200) is a selection timeout: reported to the caller as a timeout,
  with the console message suppressed while a bus scan is in progress. Any other completion code prints
  "HARD ERROR: completion status ..." and fails the command; reset or abort codes become attention (retried).
- Established (binaries only; absent from the 6.5.7 source): `qlinfo` rejects a response whose byte 0 and byte 4
  (additional length) are both zero, so a good completion carrying a zero-filled buffer is treated as no device. It also
  rejects byte 0 with top bits 01 (peripheral qualifier "supported but not connected") unless the multipath failover
  code claims the device; and `scsi_device_update` ignores a qualifier of 01 or 10 in byte 0 bits 5-6 unless bit 7
  is set. Then bytes 7 (0x20 wide, 0x10 synchronous, 0x02 command queueing) set the negotiation flags.
- Console symptom: "Unknown device name <path>/target/1/lun/0/disk/partition/0/block" means the disk vertex was
  never created, i.e. `qlinfo` returned nothing (command failed, or zero-filled/qualifier-rejected data).

## What a first open sends (`dkscopen`, 6.5.7 source)

In order: the cached INQUIRY data (or a fresh one); a device-type check (disk, WORM, CD-ROM or optical only); TEST
UNIT READY; on first open or removable media, MODE SENSE(6) for the block size (all pages, current values; the size is
read from the block descriptor bytes 5-7, or from the format page); READ(10) of block 0 for the volume header; if
that is not a valid header, READ CAPACITY(10), and a valid header with partitions leads to the capacity check as well;
MODE SENSE for the queue page only if the header asks for command tag queueing; finally the partition vertices are
updated. These happen on first open of the node, not during enumeration. The miniroot's use is described in
[the miniroot page](../userland/miniroot-and-network-install.md#what-the-miniroot-sees-of-its-disks).
