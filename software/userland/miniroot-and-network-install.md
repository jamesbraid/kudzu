# Miniroot and network installation (RoboInst, inst, bootp and TFTP)

How an IRIX 6.5 network installation moves data and in what order the miniroot starts: the bootp and TFTP boot of `sash` and the miniroot, the miniroot's boot-time scripts (`mrinitrc`, `mrmountrc`, `mrnetrc`, `mrinstrc`), how `inst` picks a remote account and a transport for the software distribution, and how RoboInst (`mrconfig`, `roboinst_config`, the `.index` file) fetches its configuration over TFTP or `rcp`. Also the names people search for: netinstall, miniroot, `mrmode=custom`, `tapedevice=bootp()host:dir/sa(mr)`, `inst -f user@host:dir`, `.index`, `guest`.

Evidence: the 6.5.7 source of the miniroot scripts and of the stock `tftp` and `tftpd` programs, the 6.5.7 standalone bootp/TFTP client in the PROM library, the 6.5.7 text of the manual "IRIX Admin: Software Installation and Licensing", and the published `inst(1M)` page of 6.5.22. The 6.5.30 install media's `inst` program and its internal support library were also read (strings and imported names only, not disassembled), which settles the transport; the 6.5.7 manual text covers the account rules. Release: 6.5.7 for the scripts, 6.5.22 for the page; the scripts are shell text that shipped unchanged in structure, but the 6.5.22 and 6.5.30 copies were not diffed.

## 1. Order of events in the miniroot

Established (6.5.7 miniroot `inittab`; each entry runs at initstate 2, one after another):

| Order | Script | What it does |
|---|---|---|
| 1 | `mrinitrc` | Date banner, a swap file in `/usr/tmp`, optional test-mode shell. |
| 2 | `mrlogrc start` | Starts the install log. |
| 3 | `mrcustomrc start`, then `fx`, then `mkfs` | Custom (RoboInst) mode only: fetch configuration, partition, make file systems. |
| 4 | `mrmountrc mntlocal` | Mounts the system's normal root on `/root`, then the other xfs/efs entries of `/root/etc/fstab`. |
| 5 | `mrreorgrc reorg`, `mrlogrc move` | Optional disk reorganisation and log move. |
| 6 | `mrnetrc start` | Starts networking (section 3). |
| 7 | `mrinstrc` | Runs `inst -r /root`, the installer. |
| 8 | after-install entries | `mrcustomrc stop`, `mrnetrc stop`, `mrreorgrc cleanup`, `mrvolhdrrc bootnorm`, `mrlogrc stop`, `mrmountrc unmntlocal`, restart through `uadmin 2 1`. |

So the miniroot mounts the target's root first and runs the installer second (answers: is the miniroot supposed to mount root from the target disk before running the installer; yes, and the installer cannot start without it). The root it mounts is found without any name lookup: `mrmountrc` takes the device `/` is on (the miniroot lives in swap partition 1 of the boot disk), forces the last character of its name to `0`, and mounts that as `/root` (so the target disk must hold the normal root on partition 0 of the same disk the miniroot was loaded to). If that mount fails it runs `fsstat`, offers to make a file system (interactive mode) or logs the failure and stops (custom mode, where it cannot ask). Established, source.

## 2. What `inst` is told, and how it reaches the distribution

- `mrinstrc` reads the PROM variable `tapedevice`. For a network boot it has the form `bootp()server:dir/sa(mr)`; the script turns that into `inst -f server:dir` (for the CD-ROM case `inst -f /CDROM/dist`). It also fetches the miniroot kernel `unix.<machine type>` from the same server directory with the stock `tftp` client in binary mode (two tries), before `inst` starts. Established, source.
- Remote account. `inst(1M)` states: by default it uses the current user ID and, if the connection cannot be made, the user ID `guest`; either account must have no password or be listed in the server's `.rhosts`; `-f user@host:dir` or the `from` command picks another. The miniroot's shell runs as `root`, so a `-f host:dir` with no `user@` should try `root` first and then `guest` (Inferred: the miniroot's user ID was not read from a script). The documented behaviour is Established from the published page; the 6.5.30 `inst` support library carries the message "Opening remote connection: %s@%s" and a separate "Trying guest ..." message, which confirms a guest retry exists (established, strings); the order of attempts inside the code was not disassembled. A server with no `root` entry in `.rhosts` but a passwordless `guest` account therefore works only through the retry.
- Bulk transport. The 6.5.30 `inst` does not read the distribution over TFTP. Its support library has no TFTP code or string (no "tftp" anywhere in `inst` or the library); it has a remote-shell access method (a shell connection opened as `user@host`, with messages "Using rcmd for remote connection", "Using rexec for remote connection" and "Trying guest ..."), which lists, stats and reads the remote files by running commands on the server (a remote `ls`, an `echo` test and a `dd` read with a block-size and skip argument), a remote-tape method (the standard remote tape protocol over the same shell, `rmtopen` and `rmtread`), an HTTP method, and local CD-ROM and NFS-mounted paths. So the miniroot's TFTP carries only the boot images and the early RoboInst configuration copy; the bulk read is a remote-shell stream. This overrides the administration guide's sentence that `inst` uses TFTP during miniroot installations, which the shipped program does not bear out. Established (shipped 6.5.30 binaries, names and strings). Not decided: whether `rexec` or `rcmd` is tried first, and the `dd` block size (a run-time value); both would be settled by disassembling the connection-open routine or one packet capture.
- Block size. Every TFTP piece we hold uses 512-byte blocks and has no option negotiation. The published header defines only the five opcodes RRQ, WRQ, DATA, ACK and ERROR and a fixed 512-byte data segment; the stock `tftp` client and `tftpd` read and write exactly that segment (a block shorter than 512 ends the transfer) and send no option fields; the PROM's TFTP client (`SEGSIZE`, 30 s timeout, 4 tries) also asserts the 512-byte block. So a stock miniroot `tftp` never asks for a larger block, and a server that answers an option request with an option acknowledgement is not understood by the 6.5.7 clients. Established for the stock `tftp`, `tftpd` and PROM client (source). `inst`'s own transfer does not use TFTP (previous item).
- NFS. `inst` accepts a distribution that is already NFS-mounted on the target as a plain local path (`from /mountpoint`), but the default for `host:path` is the remote-shell stream described above. Established (manual).

## 3. Miniroot networking

`mrnetrc` chooses, in order: an extended BOOTP request seeded from the PROM `netaddr` variable (RFC 1533 options for netmask, gateways and routes); a DHCP request for address, hostname and netmask; the PROM `netaddr` and netmask as they stand. No name service exists in the miniroot: hostnames come from `/etc/hosts` and the boot server's name, so remote hosts in configuration files must be IP addresses. Established (manual, source).

## 4. RoboInst configuration fetch (`mrcustomrc`, `mrmode=custom`)

Custom mode is on when the PROM variable `mrmode` is `custom`, `debug`, `customdebug` or `test`. The configuration directory name comes (in order) from the PROM variable `mrconfig`, the DHCP vendor-extension file, the DHCP server's default directory, the BOOTP server's default directory, a host called `configserver`. Established, source.

- Transport order. For each candidate directory the script first copies it with the stock `tftp` client (`dircopy` with mode 0). If none of them works it prefixes `guest@` to any entry that has no `user@host:` form and tries again with `rcp` (mode 1). So the configuration can be fetched over `rcp` as `guest` (or any `user@`) when TFTP fails or is not enabled; the manual says the same ("or, if you prefer, you can use an open guest account instead of TFTP"). Established, source and manual.
- The `.index` file. `dircopy` is identical for both transports: it first fetches `<dir>/.index` and, if that fetch succeeds and the file is not empty, copies exactly the files the index lists (one line each: path, type, size, checksum, mode) and verifies size and checksum of each, failing the install on a mismatch. If the `.index` fetch fails or is empty, it falls back to copying the single file `mrconfig` only. Consequences: `rcp` does not remove the need for `.index`; a directory holding only `mrconfig` works without one over either transport; any additional script or file in the directory is copied only if it is listed in the index, which is why the guide requires `roboinst_config` to be run after any change, and says to run it even for an `mrconfig`-only directory so that the copy is verified. The guide states the requirement for TFTP only because TFTP cannot list a directory; the script itself reads an index the same way over `rcp`. Established, source. Answers: can RoboInst fetch configuration over `rcp` instead of TFTP (yes, as the fallback after TFTP, as `guest` unless `user@` is given); does that remove the need for `.index` (no).

## What the miniroot sees of its disks

The miniroot finds disks the way any kernel does: the SCSI controller driver scans each bus at attach and sends one
INQUIRY per target and LUN; a good answer from a direct-access device creates the `disk/partition/N/block` nodes
immediately, and nothing else is sent at that point. TEST UNIT READY, MODE SENSE, the READ of block 0 and READ CAPACITY
come only when `mrmountrc` first opens a node. A disk that fails the INQUIRY (error status, a zero-filled
reply, or a not-connected qualifier) is simply absent, and the miniroot reports "Unknown device name ... /disk/partition/0/block".
Details, commands and release addresses: [QLogic SCSI scan and disk open](../kernel/ql-scsi-probe-and-disk-open.md). Established (source and binary, 6.5.7 and 6.5.30).

## Unknown

- Which of `rexec` and `rcmd` `inst` tries first when `-f host:dir` has no `user@`, the `dd` block size it asks for, and the exact order of the current-user and `guest` attempts: would be settled by disassembling the connection-open routine in the internal support library or by capturing one miniroot session.
