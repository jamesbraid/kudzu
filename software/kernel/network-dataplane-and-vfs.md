# Network dataplane and virtual file system attachment points

Where a packet filter or a tun-style device could attach to the IRIX 6.5.30 network stack, how STREAMS modules are pushed, which network pseudo-interfaces the release carries, and what the virtual file system (VFS) layer looks like to someone judging a user-space file system layer. The IP35 kernel (`6.5.30/unix.IP35`, a linked 64-bit image with DWARF) was read first; section 5 says where the IP27 and IP30 kernels differ. The page reuses the behaviour-chain conventions of [syscalls.md](syscalls.md) and the loadable-module selector of [syssgi.md](syssgi.md) instead of repeating them. [network-and-snapshots.md](network-and-snapshots.md) has the filter matching rules, interface aliases and virtual-interface tunables, and [kernel-tracing-and-modules.md](kernel-tracing-and-modules.md) has the module loader; this page cites them where they settle a point and does not repeat their content.

Evidence is the three linked 6.5.30 kernels, the kernel object archives in `usr/cpu/sysgen/IP35boot` (`bsd.a`, `snif.a`, `ipv6.a`, `umfs.a`, `if_sl.o`, `if_ppp.o`, `ppp_fram.o`, `ipfilter.o`), the userland program `automount` in `usr/etc`, and the 6.5.22 IP35 system-generation files for configuration. No published manual page is cited: none was retrieved for this page, so every behaviour below is read from a binary and the public names (STREAMS command numbers, address families) are hints only. Routine names and sizes come from the kernel's own symbol and debug records. Grades follow [AGENTS.md](../../AGENTS.md): Established means read in the named routine or table, Inferred names its basis, Unknown names what would settle it. Nothing here was run: no IRIX guest, no packet, no mount was observed.

## 1. Network packet path

### 1.1 What the stack is

The IP35 kernel carries a BSD-style socket and protocol stack in the kernel proper (`socreate` at 0xc0000000001ae494, 768 bytes; `sosend` at 0xc0000000001af024, 1808 bytes; `soreceive` at 0xc0000000001af734, 3040 bytes), built from the archives `bsd.a` and `socket.a`. Interfaces are `ifnet` records, not STREAMS queues. STREAMS exists alongside it for terminals, pipes, the sockets-over-TLI helper `timod`, and a data-link provider driver (`snif`, section 1.5). The TLI-based socket drivers `tpitcp`, `tpiudp`, `tpirawip` and `tpiicmp` are not in the installed kernel: `tpisockd_init` (0xc00000000049759c) is an 8-byte stub, the form `tpisocketstubs.a` supplies. Established.

### 1.2 The interface record

`ifnet` is 240 bytes, identical in all three 6.5.30 kernels (debug record). Established.

| Offset | Size | Member | Note | Grade |
|---:|---:|---|---|---|
| 0 | 8 | `if_name` | pointer to the name string, for example "lo" | established |
| 8 | 8 | `if_next` | list of all interfaces; the list head is the global `ifnet` (0xc000000001646d10) | established |
| 16 | 8 | `in_ifaddr` | | established |
| 24 / 26 / 28 | 2 / 2 / 2 | `if_index`, `if_unit`, `if_timer` | `ifindex2ifnet` (0xc00000000163ce60) maps an index back | established |
| 32 | 4 | `if_flags` | | established |
| 36 | 68 | `if_data` | type byte at +0, header length +2, MTU +4, metric +8, speed +12, then counters: in/out packets, errors, collisions, bytes, multicasts, input queue drops, output drops, unknown-protocol drops, last change | established |
| 104 | 8 | `if_output` | transmit entry | established |
| 112 | 8 | `if_ioctl` | | established |
| 120 / 128 / 136 / 144 | 8 each | `if_reset`, `if_watchdog`, `if_rtrequest`, `if_findaddr` | | established |
| 152 | 32 | `if_snd` | an `ifqueue`: head, tail, length, maximum length, drops, lock | established |
| 184 | 8 | `if_sec` | security attributes | established |
| 192 / 200 | 8 each | `if_sendspace`, `if_recvspace` | | established |
| 208 | 16 | `if_mutex` | | established |
| 224 | 4 | `ipalias_count` | | established |
| 232 | 8 | `if_ext` | a 104-byte extension record with the IPv6 state | established |

Driver records embed the `ifnet` at offset 0 and are larger: `ether_attach` (0xc0000000001c2778, 432 bytes) writes the station address at +0xf0 to +0xf5 and two driver callbacks at +0x110 and +0x118 of the record it is given. Established for the stores; that +0x118 is the driver's transmit-start routine rests on `ether_output` calling through it (section 1.4). Inferred.

`if_attach` (0xc0000000001b1234, 364 bytes) initialises the send-queue lock (+0xb4) and the interface mutex (+0xd0), takes the interface-list update lock (`mrupdatef`), links the record into the global list (the walk tests flag bit 0x8 of each entry), and allocates the extension record (`kmem_zalloc`, stored at +0xe8 of the record, whose first fields get small constants including a hop limit of 0x40). Established. Where the interface index is assigned was not found in this routine.

The mbuf is 256 bytes: `m_next` +0, `m_off` +8 (the data address is the mbuf address plus `m_off`), `m_act` +16 (the packet-queue link), `m_len` +24, `m_flags` +26, `m_type` +27, `m_index` +28, then a 224-byte union. Established; the offsets come from the debug record and the data-address rule from `network_input` and `netproc` below.

### 1.3 Receive path

A driver interrupt reaches the stack through `ether_input` (0xc0000000001c29f8, 1136 bytes), called by the Ethernet drivers' receive routines (`ef_recv`, `ef_intr`, `eg_recv`, `tg_recv`, `xframe_receive_complete`, found by scanning every direct call in the kernel text). In order, `ether_input` does the following. Established for the calls and constants; the pairing of each Ethernet type with its queue is Inferred from the compares being adjacent.

1. Calls `snoop_input2` (twice, 0xc0000000001c2aac and 0xc0000000001c2c10) and `snoop_input` (0xc0000000001c2c80 and 0xc0000000001c2dac) with the interface's raw-interface record at +400 of the interface record: the raw-socket capture hook, section 1.5.
2. Calls `drain_input` (0xc0000000001a6540, 352 bytes) with the same record, which builds an address of family 0x12 on the stack and calls `raw_input`: the second raw-socket delivery.
3. Calls `dlsap_find` (0xc0000000001c3b88, 112 bytes) with a class of 1, 2 or 4 and, when it returns a record, calls the function pointer at +8 of that record: the DLPI upcall, section 1.5.
4. Compares the Ethernet type with 0x800, 0x806, 0x86dd and 0x8183 and hands the packet to `network_input` (0xc0000000001bfcf8, 340 bytes) with queue number 2 (type 0x800), 0x19 (0x806), 0x18 (0x86dd), or to `st_et_input` (0xc000000000496714, 28 bytes, the Scheduled Transfer entry, a stub in this kernel) for 0x8183.

`network_input(m, queue, flags)` does not run the protocol. It writes the queue number into the halfword at +10 of the mbuf's data area, picks the record of the receiving CPU from the table `netproc_data` (0xc000000001646d58) with the CPU number read from the per-CPU page, and under that record's spin lock appends the mbuf by its `m_act` link and counts it. It returns 132 and drops the packet when the count has reached the limit (that path also bumps the counter at +0x18 and runs the same semaphore sequence, `valusema`, `cvsema`, `vsema`), and otherwise wakes the CPU's protocol thread with a semaphore post unless bit 0x1000 of its third argument is set. Established for the calls; that the post wakes the thread is Inferred from the semaphore routine names.

The thread routine `netproc` (0xc0000000001bff44, 268 bytes) removes mbufs from its record, reads the queue number back from data+10, looks that number up in a table of handlers, and calls the handler as `handler(m, record + queue * 40 + 32)`. `network_input_unqueued` (0xc0000000001bfe4c, 108 bytes) makes the same call directly in the caller's context. `network_input_setup(n, handler)` (0xc0000000001bfc9c, 92 bytes) stores a handler for a queue number below 29 and prints a message for a larger one. `netisr_init` (0xc0000000001c011c, 344 bytes) allocates the per-thread records of 0x4b8 bytes and starts the threads; `max_netprocs` (0xc000000001646d60) bounds their number. Established; one thread per enabled CPU is Inferred from the `cpu_enabled` and `xthread_setup` calls in `netisr_init`.

The registered handlers in this kernel are, from the three callers of `network_input_setup`: `ip_init` (0xc0000000001bc3bc, 412 bytes) registers queue 2 with `ip_input`; `arp_init` (0xc0000000001ba5b8, 32 bytes) registers queue 0x19 with `netproc_arpinput` (0xc0000000001b9360, 40 bytes); `raw_init` (0xc0000000001ab244, 136 bytes) registers queue 0x12 with `raw_protocol_input` (0xc0000000001ab3ac, 792 bytes). Queue 0x18, which receives Ethernet type 0x86dd, has no registrar in the installed kernel; the IPv6 archive is not linked (section 1.7). Established for the absence, Inferred for the reason.

`ip_input` (0xc0000000001bc79c, 2740 bytes) receives the interface pointer as its first argument from the first doubleword of the mbuf's data area. `arpinput` takes its first argument the same way, from the call in `netproc_arpinput`. So a record that a driver queues starts with a small header that holds the interface pointer at +0 and, after `network_input`, the queue number at +10. Where the packet bytes begin after that header, and who removes the Ethernet header, was not followed. Established for the two loads, Unknown for the layout (section 6).

### 1.4 Transmit path

`ip_output` (0xc0000000001a2a54, 3664 bytes) reaches the interface by loading the pointer at +0x68 of the `ifnet` (the `if_output` slot) and calling it with the interface, the mbuf, the destination address and the route (the calls at 0xc0000000001a2e00 and 0xc0000000001a31b4 load the slot at 0xc0000000001a2df0 and 0xc0000000001a31a4; two further indirect calls, at 0xc0000000001a341c and 0xc0000000001a3690, were not traced). Established for the two traced calls.

For Ethernet, `ether_attach` stores `ether_output` (0xc0000000001c2e68, 1140 bytes) in `if_output` and `ether_ioctl` (0xc0000000001c33e4, 1028 bytes) in `if_ioctl`, sets the type byte to 6, the MTU to 0x5dc and ORs 0x400802 into `if_flags`. `ether_output` resolves the destination with `arpresolve` (0xc0000000001b8abc, 1560 bytes) for IPv4 or `ndp6_resolve` for IPv6, loops back frames for the local station with `looutput`, copies broadcast frames with `m_copy`, and finally calls through the pointer at +0x118 of the driver record (the call at 0xc0000000001c2fd4). The drivers call `ether_selfsnoop` (0xc0000000001c32dc, 264 bytes; from `eg_selfsnoop`, `tg_selfsnoop` and `xframe_selfsnoop`) so that the raw-socket hook also sees transmitted frames. Established.

The loopback interface `loif` (0xc00000000171a538, 240 bytes) is set up by `loattach` (0xc0000000001c2368, 148 bytes): `if_output` is `looutput` (0xc0000000001c23fc, 756 bytes), `if_ioctl` is `loioctl` (0xc0000000001c26f0, 136 bytes), the type byte is 0x18, `if_flags` gets 0x8001808, and it calls `if_attach` and `rawif_attach`. `looutput` calls `snoop_input`, `drain_input`, `m_datacopy` and `network_input`. Established.

### 1.5 Attachment points that already exist

There are four hooks, three of them for observing or filtering and one for adding an interface. Each is a bold paragraph below.

**Raw-socket capture (`rawif` and `snoop`).** `rawif_attach` (0xc0000000001a4b20, 328 bytes) is called by `ether_attach`, `loattach`, and the objects `if_sl.o`, `if_ppp.o` and `if_ptr.o` (it is an undefined symbol of each). It fills a record with the family value 0x12, the interface pointer and the interface name, links it into a list under a lock, and `rawif_lookup` (0xc0000000001a4e38, 128 bytes) finds it by name. `snoop_input` (0xc0000000001a5fe0, 44 bytes) takes and clears the word at +0x188 of the record it is given and passes it on to `snoop_input2` (0xc0000000001a600c, 1208 bytes), which matches listeners with `snoop_match` and the filter routine `sfmatch`, copies the packet with `m_copy`, and delivers it with `raw_input`; `snoop_drop` and `snoop_drop2` deliver a drop notice. So a driver that calls `rawif_attach` once and `snoop_input` on each receive and transmit becomes visible to the capture tools. Established. That the userland capture tool binds through this family is Inferred from the family value 0x12 matching the raw-socket queue registered by `raw_init`.

**DLPI service (`snif`, `llc2`).** `ether_input` looks up a registered data-link service access point with `dlsap_find` and calls the record's function at +8. `snif.o` (in `snif.a`) imports `register_dlsap` (0xc0000000001c3bf8, 84 bytes) and `unregister_dlsap`, `rawif_lookup`, `ifunit`, `mbuf_to_mblk` and `mblk_to_mbuf`: it converts between the two buffer kinds and exposes interfaces as STREAMS minors named by the table `iftab`. The IP35 kernel has `snif_devcnt` equal to 5; the 6.5.22 IP35 `master.d/snif` names the five as "fv0", "ef0", "rns0", "eg0" and "tg0", so the Xframe interface has no minor. Established for the imports and count, Inferred for the Xframe consequence (the 6.5.30 `master.d` is not held).

**IP packet filter (`ipfilter`).** The kernel calls `ipfilter_kernel` once, from `ip_input` at 0xc0000000001bc998, only when the word `ipfilterflag` (0xc000000001646d50) is nonzero and the packet's version nibble is 4; a result of 2 takes the drop path. No other direct call to it exists anywhere in the kernel text. The installed kernel links the stub (0xc000000000083e88, 8 bytes, returns 0); the real routine, the character device, the verdict cache and the packet queue are in `ipfilter.o`, and [network-and-snapshots.md](network-and-snapshots.md#packet-filtering) reads them: what the key is, what the verdict kinds return, the one ioctl request code, and that the daemon is not held. The output side has a separate optional hook: `ip_output` tests the pointer `ipf_process` (0xc000000001646c10) at 0xc0000000001a2dd4 and again at 0xc0000000001a31e4, and `ip_input` passes it to `ipfilter_kernel` as a trailing argument. `ip_init` sets it to zero and no shipped object other than the two IP routines names it (the symbol search is in that page), so on the shipped objects it stays unset. Established for the call sites and the pointer; what code a loaded module would put there is Unknown.
**A new interface.** Section 1.7.

### 1.6 STREAMS versus BSD network drivers

The cdevsw table (`cdevsw`, 0xc000000001542f78, 103 slots of 152 bytes, `d_str` at +128) separates the two kinds. Established.

| Driver | Kind | Evidence | Grade |
|---|---|---|---|
| `if_ef` (IOC3 Ethernet), `if_eg` (Gigabit), `if_tg` (Tigon), `if_xframe` (10 Gigabit) | BSD `ifnet`; character device with open routine, no stream table | slots 66, 65, 64, 63 have `d_str` zero and open routines `if_efopen`, `if_egopen`, `if_tgopen`, `if_xframeopen`; each attach calls `ether_attach` | established |
| `if_ptr` (token ring), `if_rns` (FDDI), `if_cl` (cluster link) | BSD `ifnet` | each of `if_ptr.o`, `if_rns.o` and `if_cl.o` imports `if_attach`, `rawif_attach` and `snoop_input`, and none imports a STREAMS routine | established |
| `snif`, `llc2` | STREAMS drivers (DLPI) | slots 53 and 52 point `d_str` at `snifinfo` and `llc2info` | established |
| `if_sl`, `if_ppp`, `ppp_fram` | STREAMS modules that also hold an `ifnet` (hybrid) | section 1.7 | established |
| `clone`, `pts`/`ptc`, `sad`, `log`, `tp` and similar | STREAMS, not network | slots 2, 3, 39, 50, 51, 70 | established |

`if_ptr.o` also imports `ipintrq` and `schednetisr`, which none of the three linked kernels defines; how that object resolves them was not followed. The three objects are not linked into the installed kernel.

### 1.7 Pseudo-interfaces and point-to-point links in 6.5.30

| Interface | Where | In the installed IP35 kernel? | Grade |
|---|---|---|---|
| `lo0` loopback | `if_loop.o` in `bsd.a` | yes | Established |
| `is` striping interface | `if_is.o` in `bsd.a` | yes (`is_add_stripe` 0xc0000000001c75a4, 512 bytes) | Established |
| `gif` generic tunnel | `if_gif.o`, `in_gif.o`, `in6_gif.o`, `ip_encap.o`, `if_sit6.o` in `ipv6.a` | no: `gifattach` (0xc000000000495e9c) and `ipip_input` are 8- and 28-byte stubs | Established |
| `sl` serial line IP | `if_sl.o` | no: no `sl_` symbol in any linked kernel | Established |
| `ppp` | `if_ppp.o` with `ppp_fram.o` | no: no `ppp` symbol in any linked kernel | Established |
| `sw` (swIPe) | named in the system file | no object ships; its master file is stubs only | Established |
| `tun`, `tap`, `bpf`, VLAN, bridge | none | no function or data symbol of that kind in any IP35 boot object or archive | Established |

The `is` interface is the one general-purpose pseudo-interface in the installed kernel. `is_add_stripe` allocates its record with `kmem_zalloc`, stores 0x5090 in `if_flags`, 0x18 in the type byte, 0x5bc in the MTU and a name pointer to the string "is", sets `if_output` to `is_output` (0xc0000000001c5260, 1576 bytes) and `if_ioctl` to `is_ioctl` (0xc0000000001c847c, 392 bytes), starts a reorder thread, and reserves a UDP port with `is_reserve_udp_port` (0xc0000000001c74d0, 212 bytes, which calls `vsocreate_internal`); its strings say that member links are striped. It calls `snoop_input` from `is_input_snoop` and `is_output_snoop`. That it aggregates member interfaces is Inferred from those strings and routine names; the ioctl protocol was not read.

The best structural template for a tun-style device is `if_gif.o`, read from the 6.5.30 object (`usr/cpu/sysgen/IP27boot/ipv6.a(if_gif.o)`, 12,948 bytes; the IP30 and IP35 archives hold an identical member, and the IP32 member is a separate n32 build that carries the same fourteen request codes and the same MTU bounds; its control flow was not compared line by line). `gifattach` (0x0) allocates the per-unit table (320-byte records, counted in `ngif`), sets the name and unit, the type byte 57 at +36, the MTU 1280 at +40, `if_flags` 0x8000010 at +32, `if_output` to `gif_output` and `if_ioctl` (the record's +112) to `gif_ioctl`, registers an encapsulation handler for address families 2 and 24 with `encap_attach_func`, and calls `if_attach`. The object imports `network_input` and `cap_able`. Whether bit 0x10 of the flags is the point-to-point flag is Inferred from the BSD flag value. Established for the sequence.

`gif_ioctl` (0x5bc, 1,736 bytes) is a switch over fourteen request codes (6.5.30 IP27 object; the codes are the immediates it compares). It stores the tunnel's two outer addresses as heap copies of the user's sockaddrs, at +240 (source) and +248 (destination) of the interface record. Established for the cases below; the request names are the ones `gifconfig` prints in its error strings where it prints one, and otherwise a description of the effect.

| Request | Effect | Grade |
|---|---|---|
| 0x80446982 | Set the outer addresses, IPv4 form (`gifconfig` prints it as `SIOCSIFPHYADDR`). Request block: name at +0, source sockaddr at +16, destination at +32. Needs capability bit 36 (`cap_able`, the same bit the `is` requests need), else returns 1. | Established |
| 0x8070698c | The same for IPv6; source at +16, destination at +48. | Established |
| 0x80206985 | Delete the outer addresses (`gifconfig`: `SIOCDIFPHYADDR`). Same capability test. Frees both copies and returns 0; the flags are left as they are. | Established |
| 0xc0206983, 0xc030698d | Get the source address: copy 16 (IPv4 request) or 32 (IPv6 request) bytes from the stored record to +16 of the request block. No capability test. Returns 126 when no address is set; the byte count follows the request code, not the stored family. | Established |
| 0xc0206984, 0xc030698e | The same for the destination address. | Established |
| 0x80206915 | Set the MTU: values from 1280 to 8192 inclusive are stored at +40 under the interface lock, anything else returns 22. No capability test here. | Established |
| 0x8020690c, 0x8020690e, 0x80206931, 0x80206932, 0x8020697a, 0xc0206916 | Return 0 and do nothing. The first two are the generic address and destination-address setters, `0x8020697a` is the flags setter and `0xc0206916` the MTU getter, so `ifioctl` serves them; the other two were not named. | Established for the no-op; Inferred for the roles |
| any other code | Returns 22. | Established |

The set requests check, in order: both sockaddrs carry the same family (else 22); the family is 2 for 0x80446982 and 24 for 0x8070698c (else 124); the length is the first byte of the sockaddr when it is nonzero, otherwise 16 for family 2 and 32 for family 24. They then compare the new pair with every other gif unit that has both addresses and the same two families, and refuse with 126 when that unit has the same source and destination, or when both destinations are the unspecified address (the word at +4 of an IPv4 sockaddr, the four words at +8 to +20 of an IPv6 one) whatever the sources. Otherwise they free the old copies (sized by the stored family), allocate and copy the new ones, and under the interface lock OR 0x41 into `if_flags` (BSD's up and running bits, Inferred from the values). Established for the sequence.

How a request reaches it: `ifioctl` (`bsd.a(if.o)`, 0x1dfc) has no case for these codes, and no other object of the IP27 `bsd.a` or `ipv6.a` tests them. Its default arm calls the socket's protocol-switch user-request routine (the record at +24 of the socket, entry at +56) with request code 11 (PRU_CONTROL, Inferred from the BSD numbering) and the command, data and interface; `in_control` calls the interface's `if_ioctl` (+112) for the codes it does not handle (calls at 0x1734 and four later sites). Established for the default arm and the calls; Inferred that `in_control` (and its IPv6 counterpart, not read) forwards these particular codes.

How `gifconfig` (`6.5.30/usr/etc/gifconfig`, n32, stripped, 69,332 bytes; the manual page is `gifconfig(1M)`, a KAME-derived tool) drives it: it opens a socket with type 1 and protocol 0 (call at 0x7fc01cec; the domain argument is the chosen family, `inet` by default, Inferred from the stored value), finds the interface by walking the routing-socket interface list (`sysctl` with the NET_RT_IFLIST request, the error strings name it) and refuses anything whose interface type byte is not 57 ("is not gif", matching `gifattach`). It reads the metric (0xc020691b, "SIOCGIFMETRIC") and the MTU (0xc0206916, "SIOCGIFMTU") for display, accepts the words `up`, `down` and `delete` and two positional addresses (source, then destination; naming only a source fails with "destination is not specified"), and issues one of: `up` and `down` read the flags with 0xc020697b ("SIOCGIFFLAGS") and write them back with 0x8020697a; `delete` sends 0x80206985; two addresses send the family's code, taken from a per-family table (0x80446982 with a 0x44-byte request block for `inet`, 0x8070698c with a 0x70-byte one for `inet6`). Display uses 0xc0206983 then 0xc0206984 for IPv4 and 0xc030698d then 0xc030698e for IPv6 and prints "physical address inet SRC --> DST". Established for the codes, the strings and the table (`gifconfig` 0x7fc01f74 `ifconfig`, 0x7fc02248 to 0x7fc02438, 0x7fc026c0 `phys_status`, table at 0x7fc403e8); not read: the address parsers beyond their names.

Not read here: `gif_output`, `gif_input`, the address parsers of `gifconfig` beyond their names, the 6.5.22 member, and how `gifattach` is called (the installed IP35 kernel carries only an 8-byte stub of it).

The serial-line objects show the STREAMS-plus-`ifnet` form: `if_sl.o` defines `sl_open`, `sl_wput`, `sl_rput`, `sl_wsrv`, `sl_rsrv`, `sl_output`, `sl_ioctl` and imports `if_attach`, `rawif_attach`, `snoop_input`, `network_input`, `in_rtinit`, `if_down` and `if_dropall` next to `putnext`, `qreply`, `allocb`, `canput`. `if_ppp.o` has the same shape plus `ppp_output4` and `ppp_output6` and imports `ndp6_ifinit`. A module of this kind creates its interface when it is opened on a stream and receives packets by calling `network_input`. Established for the symbols; the sequence is Inferred.

Why `if_sl` and `if_ppp` are absent from the installed kernels: the 6.5.22 IP35 system file lists `USE: if_sl` and `USE: if_ppp`, yet neither the 6.5.22 nor the 6.5.30 linked kernels contain their code, while the objects ship in the boot directory. The master files give both the flags `ofms` with no dynamic-load flag. The objects are in the optional subsystems `eoe.sw.slip` and `eoe.sw.ppp` of the base product (idb entries of the 6.5.30 media); the 6.5.30 IP35 `irix.sm` lists `USE: if_sl` at line 443 and `USE: if_ppp` at line 447, and a `USE`d module whose object is missing from the boot directory is skipped (the `lboot` strings; not disassembled). Inferred: those subsystems were not installed on the system the kernels were linked on. The `ofms` flags have no bearing.

### 1.8 How STREAMS modules are pushed

`fmodsw` (0xc00000000154a3b8, 992 bytes) is an array of 31 slots of 32 bytes: a 9-byte name, a pointer to a stream table (`streamtab`: read and write `qinit`, mux read and write `qinit`) and a pointer to a flag word. The global `fmodmax` is 31 and `fmodsw_extra` is 20: eleven slots are filled by the link step (`stty_ld`, `cn`, `alp`, `connld`, `pipemod`, `ptem`, `ldterm`, `tirdwr`, `timod`, `keyboard`, `mouse`) and twenty are free. A `qinit` is 56 bytes: put, service, open, close, admin routines, then `module_info` and `module_stat` pointers. Established.

`fmfind` (0xc000000000216978, 180 bytes) scans the `fmodmax` slots comparing names byte by byte, with reference counting through `fmhold` and `fmrele`. `strdrv_push` (0xc0000000002134c0, 264 bytes) calls `fmfind` and then `qattach` (0xc000000000213fb8, 756 bytes), which allocates a queue pair (`allocq`), initialises it (`setq`), and calls the module's open routine through the pointer at +16 of the queue's `qinit` (the load at 0xc000000000214144). `strioctl` (0xc00000000020c3f4, 21172 bytes) calls `fmfind` at 0xc00000000020f01c and 0xc00000000020f480 and `qattach` at 0xc000000000210c0c, and compares its command with 0x5302 at 0xc00000000020c850; the value matches the System V STREAMS push command as the author recalls the public numbering, but no manual page was retrieved for this page, so that the command is the push is Unknown; the path through `fmfind` and `qattach` is what is read. `strdrv_push` is also the in-kernel route used by the console (`cn_link`), pseudo-terminal (`pts_open`) and two other open routines (`sio_open`, `tp_open`). Established for the calls; the command name is Unknown.

STREAMS modules can also be loaded at run time: the loader has a STREAMS kind (kind 2, `str_load`, `str_reg`) reached through selector 69 ([kernel-tracing-and-modules.md](kernel-tracing-and-modules.md#module-kinds)), and the 6.5.22 master files give the dynamic-load flag to the STREAMS modules `kbd` and `ptrmap`. A loaded module fills a free `fmodsw` slot (twenty are free); that `str_reg` is what writes the slot was not read. Established for the kinds and flags, Inferred for the slot.

### 1.9 Raw-socket input and the connected-socket window during `sendto` (flood-ping loss)

Question answered: why `ping -f` loses replies in IRIX raw-socket input. Reason: a raw socket that was never connected is given a temporary peer address for the duration of each `sendto`, and the receive side drops a packet whose matching peer address changed between its two checks (established, 6.5.7 source; the re-check is confirmed in the 6.5.30 IP27 kernel).

- Send side (`raw_usrreq`, request `PRU_SEND`, with a destination address): the control block's peer address (`rcb_faddr`) is set to the destination, the protocol's output routine runs, and `rcb_faddr` is set back to zero afterwards. The socket lock is held throughout. A connected socket is refused with EISCONN here, so this window only exists for sockets used with `sendto`.
- Receive side (`rip_input` hands each packet to `raw_input`, which queues it for `raw_protocol_input`; the latter is a static routine placed right after `raw_input` in the kernel, 0xc00000000010f63c to 0xc00000000010f954 in 6.5.30 `unix.IP27`): it scans the raw control blocks under the list lock, filters by family, protocol, local and peer address, and reads `rcb_laddr` and `rcb_faddr` once into locals. It then drops the list lock and takes the socket lock, which blocks while `sendto` still holds it. After the lock is granted it compares the saved values with the control block again (0xc00000000010f7d4 to 0xc00000000010f7e4 in IP27 6.5.30: `rcb_laddr` and `rcb_faddr` against the saved copies). If either differs the copy is freed unqueued.
- The 6.5.7 source has two forms of the second check. The build with IPv6 (`INET6`) accepts a packet when `rcb_faddr` has gone back to zero. The build without it requires the pointers to be identical. The 6.5.30 IP27 kernel contains the plain identical-pointer form (two `bne` tests and no zero case), so the reply is lost.
- Consequence for ping: an echo reply that reaches `raw_protocol_input` while the request's `sendto` is still running matches the temporary peer address in the first pass, then fails the second check once `sendto` returns and `rcb_faddr` is zero. `icmp_input` has already counted the echo reply (it does no kernel processing for `ICMP_ECHOREPLY` and passes it on to `rip_input`), so the interface and ICMP counters rise while the ping program never sees the packet. A reply only races the send when it comes back before `sendto` returns, which a flood ping on a fast or loaded path makes common. This is IRIX behaviour, not a device fault.

Not read: the 6.5.30 IP30 and IP35 copies (same source, so expected identical) and `rip_output`.

### 1.10 `sendmsg` with an AF_UNIX SCM_RIGHTS control message shorter than one descriptor: kernel panic

Question answered: does stock 6.5.30 panic on an `SCM_RIGHTS` message with zero or one-to-three data bytes on an `AF_UNIX` socket, and where. **Yes, in `unp_internalize`** (`6.5.30/unix.IP35`, 0xc000000000417aa0; the message validated, the descriptor count `(data length) / 4` is computed, and the kernel allocates that many pointers). Established by reading the routine's entry, the 6.5.7 source of the same routine, and the console text.

- Count: the code takes the control-message length, subtracts the 16-byte header and shifts right by 2, giving the number of whole descriptors; 0 to 3 data bytes give 0. The header checks before it (length at least 16, level 0xffff, type 1 = `SCM_RIGHTS`) pass for such a message, so nothing rejects it. Established.
- Allocation: it calls `kern_malloc` with count times 8 bytes (0xc000000000417b3c) with no test for zero, keeps the result, then (zero iterations of the descriptor loop) builds the new control block with `sbcreatecontrol` of length 0 and finally calls `kern_free` on the saved array pointer (call at 0xc000000000417c7c). `kern_malloc` of size 0 is rejected by the allocator it wraps (0xc00000000022e1a4), which prints `kernel malloc: invalid size -- <size>, kthread id -- <id>` and returns null; `kern_free` of null prints and panics with `kernel heap allocator free routine got a NULL Pointer`. The 6.5.7 routine has the same shape in simpler form (allocate `length / sizeof(int)` pointers, no zero test, free at the end); the 6.5.30 routine differs in walking a chain of control messages. Established for the sequence, the call sites and the strings (present in the kernel image); the branch inside `kern_free` that raises the panic was not traced (Inferred from the string and the console text).
- The console shows the double panic in the hub register dump afterwards; this is a second fault while panicking and is not part of the cause.
- Workaround for a caller: never send an `SCM_RIGHTS` control message with less than four data bytes on an IRIX `AF_UNIX` socket. No IRIX release was checked for a later fix.

## 2. Judging a tun-style device

What the binaries support, and no more. No tun or tap device is linked in the shipped 6.5.30 kernels, but they link everything such a device is built from: an `ifnet` with `if_output` and `if_ioctl` slots, `if_attach`, an `rawif_attach` plus `snoop_input` pair for capture, a `network_input` entry that any driver may call, and two complete examples of pseudo-interfaces (`is` linked, `gif` shipped). None of these pieces is private to one driver: `ether_attach`, `loattach`, `is_add_stripe` and `gifattach` all use the same calls. A driver can be linked in through a `cdevsw` slot and a master file (103 slots, 80 in use, the rest zero) or loaded as a driver module (loader kind 1, [kernel-tracing-and-modules.md](kernel-tracing-and-modules.md#module-kinds)), which fills the `cdevsw` entry itself; either can call `if_attach` when it initialises. That a driver module can create an interface this way is Inferred: the driver loader and `if_attach` were both read, their combination was not.

The input contract is the part that would need more reading: the mbuf header that precedes the packet (section 1.3) is set by the driver and consumed by `ip_input`, and its exact layout is not yet documented.

## 3. File system type switch and the VFS tables

### 3.1 The switch

`vfssw` (0xc00000000154a798, 1008 bytes) is an array of 21 records of 48 bytes: name pointer, init routine, `vfsops` table, `vnodeops` table, a fill pointer and a flag. The global `nfstype` (0xc00000000163bdb4) is 16 in the file and `vfssw_extra` (0xc00000000163c378) is 5; `vfsinit` overwrites `nfstype` with `vfsmax` at boot, so it is 21 at run time ([vfs-layering.md](vfs-layering.md) section 2.2). Slot 0 is the placeholder "BADFS" (`vfs_strayops`, `dead_vnodeops`); slots 1 to 15 hold, in order, `xfs`, `umfs`, `lofs`, `autofs`, `nfs`, `nfs3`, `udf`, `efs`, `namefs`, `fd`, `hwgfs`, `fifofs`, `proc`, `pipefs` and `specfs`; slots 16 to 20 are empty. Established.

`vfs_getvfssw` (0xc00000000028c2f4, 276 bytes) finds a type by name: after a fixed-string check it scans the slots below `nfstype` under the lock `vfsswlock` (0xc000000001645cbc). The `sysfs` call (call 1084, [syscalls.md](syscalls.md)) returns the index for a name (function 1) and, as function 3, `nfstype` minus 1. `nfstype` is 16 in the file, the number of filled slots including slot 0, and 21 once `vfsinit` has run, so the scan covers the five spare slots too. Established.

A file system type can also be added at run time. The module loader has a file system kind (kind 5, [kernel-tracing-and-modules.md](kernel-tracing-and-modules.md#module-kinds)). `fsys_load` (0xc000000000284d70, 120 bytes) takes the loader lock, calls `filesys_check`, loads the object with `mloadfile` and calls `filesys_init` (0xc000000000284b6c, 280 bytes). `filesys_init` runs `mversion_chk`, copies the module's name into a 17-byte buffer, looks up four symbols in the module with `mfindname` ("init", "vfsops", "vnodeops" and "unload"), calls the module's init routine with a stack record, and calls `filesys_insert` (0xc000000000284adc, 144 bytes). `filesys_check` (0xc000000000284c84, 236 bytes) compares the new name with every filled slot (`strcmp`, up to the global `vfsmax`, 0xc00000000163bdb8, which is 21) and calls `fsys_alloc` (0xc0000000002849a8, 200 bytes), which scans `vfssw` under a spin lock for a free slot. `fsys_unload` (0xc000000000284de8, 184 bytes) refuses on a mounted file system (it reads the list `rootvfs`, calls `bhv_lookup_unlocked`) and calls `fsys_free`. So a file system module is a relocatable ELF object that defines `init`, `vfsops`, `vnodeops` and `unload` symbols, loaded through selector 69 into one of the five free slots (21 minus the 16 filled). What the module's `init` routine is called with, what `filesys_init` requires of the four symbols and how `fs_cover` then mounts a type are in [vfs-layering.md](vfs-layering.md) sections 2.3 and 2.4. The conditions from the loader apply: the kernel must have been booted from a disk kernel with a symbol table (not over the network), the caller needs the capability the selector checks, and the object must carry the matching `mversion` string. Established for the call structure and the capacity; that the record is copied into the free slot by `filesys_insert` is Inferred (the `bcopy` destination was not traced). The 6.5.22 master files (the nearest shipped configuration; no 6.5.30 master files are held) give the dynamic-load flag to no file system module, so none of the shipped file systems is loadable that way.

### 3.2 `vfsops`

`vfsops` is 152 bytes (debug record). Established.

| Offset | Slot | `xfs` | `nfs3` | `lofs` | `autofs` | Grade |
|---:|---|---|---|---|---|---|
| 0 | position record (4 bytes, padded) | 0x00040101 | 0x00000101 | 0x00000101 | 0x00000101 | established |
| 8 | `vfs_mount` | `xfs_vfsmount` | `nfs3_mount` | `lofs_mount` | `auto_vfsmount` | established |
| 16 | `vfs_rootinit` | `xfs_rootinit` | `fs_nosys` | `fs_nosys` | `fs_nosys` | established |
| 24 | `vfs_mntupdate` | `xfs_mntupdate` | `fs_nosys` | `fs_nosys` | `auto_mntupdate` | established |
| 32 | `vfs_dounmount` | `fs_dounmount` | `fs_dounmount` | `fs_dounmount` | `fs_dounmount` | established |
| 40 | `vfs_unmount` | `xfs_unmount` | `nfs3_unmount` | `lofs_unmount` | `auto_unmount` | established |
| 48 | `vfs_root` | `xfs_root` | `nfs3_root` | `lofs_root` | `auto_root` | established |
| 56 | `vfs_statvfs` | `xfs_statvfs` | `nfs3_statvfs` | `lofs_statvfs` | `auto_statvfs` | established |
| 64 | `vfs_sync` | `xfs_sync` | `nfs_sync` | `lofs_sync` | `fs_noerr` | established |
| 72 | `vfs_vget` | `xfs_vget` | `nfs3_vget` | `fs_nosys` | `fs_nosys` | established |
| 80 | `vfs_mountroot` | `xfs_vfsmountroot` | `fs_nosys` | `fs_nosys` | `fs_nosys` | established |
| 88 | `vfs_realvfsops` | `fs_realvfsops` | `fs_noerr` | `fs_noerr` | `fs_realvfsops` | established |
| 96 | `vfs_import` | `fs_noerr` | `fs_noerr` | `fs_noerr` | `fs_noerr` | established |
| 104 | `vfs_quotactl` | `xfs_quotactl` | `fs_noerr` | `fs_noerr` | `fs_noerr` | established |
| 112 | `vfs_force_pinned` | `xfs_force_pinned` | 0 | 0 | 0 | established |
| 120 | `vfs_ops_magic` (int) | 0x18732739 | 0 | 0 | 0 | established |
| 128 / 136 | `vfs_ops_version`, `vfs_ops_flags` | 1, 2 | 0 | 0 | 0 | established |
| 144 | `vfs_init_vnode` | 0 | 0 | 0 | 0 | established |

The first word reads as the `bhv_identity` record (a 2-byte id, a version byte and a position byte; id 4 for `xfs`, version 1, position 1). Inferred from the matching debug record. `vfs` itself is 184 bytes and carries a behaviour head (`vfs_bh`) at +104; the covered vnode is at +16, the flag word at +28, the device at +32, the block size at +48, the type index at +52 and the id at +56. Established.

### 3.3 `vnodeops`: 56 operations

The debug records declare `vnodeops` only as an incomplete type, so the layout is read from the tables themselves: every table is 456 bytes, a position word at +0 and 56 function pointers at +8 to +448. The order is that of the pass-through table `vn_passthru_ops` (0xc00000000158f898), whose entries are the 56 routines `vn_passthru_vop_NAME`; the `xfs_vnodeops` table (0xc0000000015ea818) agrees with the slots [syscalls.md](syscalls.md) names (+24 read, +32 write, +56 getattr, +72 access, +208 seek). Established; the slot names are the routine names.

| Slot | Operation | Slot | Operation | Slot | Operation | Grade |
|---:|---|---:|---|---:|---|---|
| +8 | open | +160 | fsync | +312 | fcntl | established |
| +16 | close | +168 | inactive | +320 | reclaim | established |
| +24 | read | +176 | fid | +328 | attr_get | established |
| +32 | write | +184 | fid2 | +336 | attr_set | established |
| +40 | ioctl | +192 | rwlock | +344 | attr_remove | established |
| +48 | setfl | +200 | rwunlock | +352 | attr_list | established |
| +56 | getattr | +208 | seek | +360 | cover | established |
| +64 | setattr | +216 | cmp | +368 | link removed | established |
| +72 | access | +224 | frlock | +376 | vnode change | established |
| +80 | lookup | +232 | realvp | +384 | tosspages | established |
| +88 | create | +240 | bmap | +392 | flushinval_pages | established |
| +96 | remove | +248 | strategy | +400 | flush_pages | established |
| +104 | link | +256 | map | +408 | invalfree_pages | established |
| +112 | rename | +264 | addmap | +416 | pages_sethole | established |
| +120 | mkdir | +272 | delmap | +424 | commit | established |
| +128 | rmdir | +280 | poll | +432 | readbuf | established |
| +136 | readdir | +288 | dump | +440 | strgetmsg | established |
| +144 | symlink | +296 | pathconf | +448 | strputmsg | established |
| +152 | readlink | +304 | allocstore | | | established |

The slot names are the pass-through routine names without their prefix ("link removed" and "vnode change" are spelled with underscores there). The tables of IP27 and IP30 have the same 56 routine names in the same order. Established.

Dispatch goes through the behaviour chain. The vnode is 256 bytes with the behaviour head `v_bh` at +96, whose first field points at the first behaviour descriptor; a descriptor is 32 bytes: private data +0, the object +8, the operation table +16, the next descriptor +24 (debug records). A pass-through stub such as `vn_passthru_vop_open` (0xc000000000287100, 68 bytes) loads the next descriptor from +24 of its argument, takes the table at +16 and the slot at +8, skips successors whose slot holds the value kept in the global area at gp-9368 (the pass-through marker), and calls the slot with that descriptor as first argument. Established for the code, Inferred for the marker's role.

### 3.4 Which operations a file system really fills

The shared default routines in the kernel are `fs_nosys` (0xc000000000289244, 8 bytes, returns the error 89), `fs_noerr` (0xc00000000028923c, returns 0), `fs_noval` (0xc000000000289254, returns without setting a value), `fs_nodev`, `fs_cmp`, `fs_poll`, `fs_cover`, `fs_vnode_change`, `fs_setfl`, `fs_frlock`, `fs_tosspages`, `fs_flushinval_pages`, `fs_flush_pages`, `fs_invalfree_pages`, `fs_pages_sethole`, `fs_strgetmsg` and `fs_strputmsg`. The tables fill unused slots with these. Established.

`autofs_vnodeops` fills open, close, getattr, access, lookup, create, remove, rename, mkdir, rmdir, readdir, symlink, readlink, fsync, inactive, rwlock, rwunlock, seek and the attr_get, attr_set and attr_list slots; it leaves read, write, ioctl, setattr, link, fid, bmap, map and the page slots at defaults. Counting the vnodeops slots that do not point at a default `fs_*` routine in `6.5.30/unix.IP35`, `autofs_vnodeops` has 21, against 9 for `fdfsvnodeops`, 13 for `hwgvnodeops`, 15 for `prvnodeops` and `pipe_vnodeops`, 36 for `nfs3_vnodeops` and 41 for `lofs_vnodeops`, so it is not the smallest; it is the smallest of the network and loopback ones. Its page slots hold `fs_noval`-type defaults where `lofs_vnodeops` and `nfs3_vnodeops` fill them with `fs_tosspages`-type routines. Established.

`lofs_vnodeops` fills every slot except addmap, delmap, allocstore, fcntl, commit and readbuf (`fs_nosys`), cover, link removed and the page-cache slots (defaults); its routines forward to the underlying vnode (Inferred from the names `lofs_*` and `lofs_realvp`). Established.

`nfs3_vnodeops` fills the page-cache-related slots too: bmap, strategy and `nfs3_async_commit` at commit, and takes the `fs_noerr` default for map, addmap and delmap. Established.

The set an implementation must supply to behave like a disk file system is therefore: lookup and the directory operations, getattr and setattr, open and close, read and write (or the page path: bmap, strategy, the page-flush slots), readdir, inactive and reclaim, rwlock and rwunlock, fid, and the vfs side mount, unmount, root, statvfs, sync, vget. Inferred from which slots `lofs_vnodeops` and `nfs3_vnodeops` fill (`lofs_vnodeops` fills reclaim); `autofs_vnodeops` leaves fid, fid2 and reclaim at `fs_nosys`, so those are not needed for a type like it. No operation was read in full beyond the stubs.

### 3.5 `umfs`

A file system type named `umfs`, whose master file calls it the User Mode File System, occupies slot 2 of `vfssw` in every kernel and registers a system call `umfscall` (call 1228, the entry in [inventory/syscalls.jsonl](../../generated/inventory/syscalls.jsonl)). It has no implementation. `umfs_vnodeops` (0xc0000000015eb538) points 47 of its slots at 8-byte routines, 41 of which return 89, five return 0 (rwlock, rwunlock, strategy, link removed and vnode change) and one (map) returns 19; the rest are `fs_*` defaults. `umfs_vfsops` (0xc0000000015eb700) points mount, rootinit, mntupdate, dounmount, unmount, root, statvfs, sync, vget, mountroot and quotactl at 8-byte routines that return 89; `umfs_init` returns 0. `umfscall` (0xc0000000003b64d0, 28 bytes) calls `nopkg`, which returns 65. `umfs.a` contains exactly these three objects (`umfs_entry.o`, `umfs_vfsops.o`, `umfs_vnodeops.o`) and the same code; `umfsstubs.a` is the build without the name. The facility is a reserved name with no behaviour in this release. Established. What it was meant to do is Unknown: no shipped software or published source depends on it, and no user-space part is held.

## 4. User-space file system routes

### 4.1 `automount`: a user-level NFS server that mounts itself

`usr/etc/automount` (N32, dynamically linked, symbols exported) carries an NFS version 2 server and a client for mounting. Its `main` (0x10006ae4, 2664 bytes in the file's virtual layout) does the following. Established.

1. `svcudp_create(-1)` makes a UDP RPC service on any socket and `svc_register(xprt, 100003, 2, nfs_program_2, 0)` registers it as the NFS program, version 2, with protocol 0, so it is not announced to the port mapper. The service functions are `nfsproc_getattr_2`, `setattr`, `lookup`, `readlink`, `read`, `write`, `create`, `remove`, `rename`, `link`, `symlink`, `mkdir`, `rmdir`, `readdir`, `statfs`, `root` and the write-cache procedure.
2. It looks up the file system type index with `sysfs` (function 1, the string "nfs"), forks, and then fills a 16-byte socket address at 0x10042370: family 2, the port from the transport (also saved in `myport`) and the address word 0x7f000001. A pointer to it goes into the argument block on the stack, together with the values 5, 0x4038 and 0x6038 and two timeouts.
3. It calls `mount` with the same path as the first two arguments, the flags value 5, the index as file system type, a data block of 0x84 (132) bytes and that length. The option text it records for the mount table is `ro,intr,port=%d,map=%s,%s`.

So the kernel NFS client (`nfs_vfsops`, version 2) mounts a directory from a server in a user process at the loopback address and an explicit port. The mount path in the kernel receives the 132-byte argument block the program passes (the copy lengths seen inside the kernel routines were not matched to 132; `nfs_mount`, 0xc0000000003caa3c, 652 bytes, calls `bsd_copyin`, `nfs_loadargs` and `nfs_processargs`; `nfs_loadargs` itself calls `bsd_copyin` three times and `copyinstr`). The per-name directories the program serves come from maps read by `loadmaster_file`, `loadmaster_yp`, `getmapent` and its host and password variants. For mounts of real remote servers the same program speaks the mount protocol with `clntudp_create` (programs 391004 and 100005) and `pingmount`, `nfs_cast` and `nfsmount`. The meaning of the flags value 5 (the mount call's flag bits) is Unknown: it matches a read-only bit plus a data-pointer bit of the public mount interface as the author recalls it, but no manual page was retrieved for this page; the data block's field layout was not read. That the mount succeeds at run time was not observed: the guarantee is only that the shipped program is built to do it.

`nfs_processargs` (0xc0000000003ca674, 968 bytes) calls `ifa_ifwithaddr` on the server address, so the client tests whether the server is one of the host's own addresses; one branch ORs bit 0x10000 into the word at +0x130 of the mount record when a fourth argument equals 0x801. The bit marks a mount whose server is this host. The test is: `nfs_processargs` copies the server's socket address (family 2, an IPv4 address from +4 of the argument; family 24 takes a separate branch that builds a 16-byte address) to the stack and calls `ifa_ifwithaddr` at 0xc0000000003ca6b4; when an interface owns the address and the fourth argument is exactly 2049 (0x801) it ORs 0x10000 into the word at +0x130 of the mount record (0xc0000000003ca9e8 to 0xc0000000003ca9f4). The bit has two readers, found by a scan of every load of that word followed by a test of bit 16: the version 3 direct-I/O strategy routine (`nfs3_diostrat`, test at 0xc0000000003e0280) and the matching routine of the original protocol version (unnamed, inside the range the symbol table gives to `nfsargs4dev`, test at 0xc0000000003cd160). Both react the same way: they OR 2 into the flag word they pass to the routine that issues the transfer (0xc0000000003e0d14 and 0xc0000000003cd170). So a mount from a client to its own server I/O is issued with one more request flag; what flag 2 selects in that routine (reading the pages in place rather than through the RPC path is the likely purpose, a guess) was not read. Established for the test, the stored bit and the two readers; the meaning of the value 0x801 (a mount-option word of the caller, not a pointer) and of request flag 2 is unknown, and is settled by reading the issuing routine at 0xc0000000003dfe8c and the callers of `nfs_processargs` that pass 0x801.

### 4.2 Other server-side and loopback pieces

The kernel NFS server is started by `nfs_svc` (call 1119) and the program `nfsd`; `exportfs` (call 1122) feeds the export list; `rpc.mountd`, `rpc.lockd` and `rpc.statd` are held in `usr/etc`. Established for presence; behaviour is in [syscalls.md](syscalls.md).

`lofs` is the kernel loopback file system: it mounts another path of the same host over a directory and forwards every operation to the underlying vnode. It is in the kernel (slot 3 of `vfssw`), is not a user-space server, and needs no daemon. Established.
`autofs` exists in the kernel (slot 4 of `vfssw`, section 3.4). The string "autofs" does not occur in the `automount` program above, but three programs that use it are now held: `6.5.30/usr/etc/autofsd` (an ONC RPC server: it imports `svc_register`, `svcudp_create` and `svc_run`, and has the procedure routines `autofs_mount_1`, `autofs_unmount_1` and `autofs_remount`; its messages say "No autofs filesystem in the kernel" and "There is no AutoFS interface in kernel", and it needs `CAP_MOUNT_MGT`), `6.5.30/usr/etc/autofs` (the command that reads `/etc/auto_master` and mounts the maps) and `6.5.30/usr/etc/mount_autofs`, which calls `sgi_eag_mount` with the file system type `autofs` and a 24-byte data block (call at 0x10001864, length at 0x10001858). Established for those names and calls; how the kernel reaches the daemon (an RPC call into the in-kernel client, which the server imports suggest) is Inferred, and the block is six words, stored at 0x1000171c to 0x10001740 in `mount_autofs`: word 0 is the address of a stack buffer that a call fills from an argument (0x100016c4 to 0x100016d4) and whose trailing space is cut (0x100016f8 to 0x10001714); word 1 is a gp-relative data address (0x10001494); word 2 is an argument-vector entry picked by a global index (0x10001640 to 0x10001654); word 3 is 300 and word 4 is 10 (0x100014a0, 0x1000173c); word 5 is zero. **Established** for the stores; what the fields mean is **inferred** (words 3 and 4 look like a time limit and a retry count). The kernel's reading of the block and the daemon's request layout were not read. No user-space code was found for `umfs`: none of the 70 files added in November 2026 contains `umfs` or `umfscall` (a `syscall` by number, 1228, from `libcpr.so` or another importer of `syscall` was not looked for).

### 4.3 What this means for a FUSE-like layer

One route works with the shipped kernel and a second needs code in the kernel, which the module loader can load without a relink (section 3.1).

**User-level NFS version 2 server on loopback (exists).** The `automount` pattern is built to work this way: a process serves version 2 over UDP, and `mount` with the `nfs` type to 127.0.0.1 and an explicit port attaches it. Limits that follow from the protocol and from the program, not from the kernel: version 2 handles of 32 bytes, 32-bit offsets and sizes, and the client's caching. Inferred; only the mount call and the server registration were read.

**Kernel file system module that forwards to a user daemon (needs new kernel code).** The 56-operation `vnodeops` table, the `vfsops` table (152 bytes: a position word, the operation pointers from `vfs_mount` to `vfs_quotactl`, then a pinning pointer, a magic number, a version, flags and `init_vnode`; the table in section 3 gives each offset) and the behaviour chain are what a type must supply, and the loader has a file system kind that takes an ELF object defining `init`, `vfsops`, `vnodeops` and `unload`, with five free `vfssw` slots (section 3.1). The new code forwards each operation to a daemon through a character device or a system call. `umfs` is an empty slot of that kind. Inferred; a module was not built or loaded.

**The page cache side.** The page slots (tosspages, flushinval_pages, flush_pages, invalfree_pages, pages_sethole, bmap, strategy, map, addmap, delmap) have `fs_*` defaults, so a file system that serves only name, attribute and read/write operations could leave them at defaults, as `autofs` does for all of them; memory-mapped files, block-mapped I/O and read-ahead would need real versions. `autofs_vnodeops` points the flush and toss slots at `fs_noval` and the others at `fs_nosys` or `fs_noval`, where `lofs_vnodeops` and `nfs3_vnodeops` name `fs_tosspages`, `fs_flushinval_pages`, `fs_flush_pages` and their siblings (read from the three tables). Inferred.

## 5. IP27 and IP30

The `ifnet`, `mbuf`, `vfs`, `vnode`, `vfsops`, `vfssw`, `fmodsw`, `streamtab` and `qinit` debug records are byte-identical in the three kernels. The sizes of `ip_output`, `network_input`, `netproc`, `ether_attach`, `if_attach`, `rawif_attach`, `snoop_input2`, `looutput`, `loattach`, `strdrv_push`, `fmfind`, `vfs_getvfssw`, `umfscall` and the stubs `ipfilter_kernel` and `gifattach` are equal in all three. `ether_input` has the same size (1136) on IP27 and IP30 as on IP35. Established.

IP27 has no Xframe driver (no `if_xframeopen` symbol and no `xframe_open` debug record); IP30 has none either. The cdevsw open routines `if_tgopen`, `if_egopen` and `if_efopen` are present on all three. Established.

IP27's `vfssw` has 18 slots (864 bytes) with `nfstype` 13: it lacks `lofs`, `autofs` and `nfs3`. IP30 has 21 slots, `nfstype` 16, and the list read from its table is the same as IP35's. `vfssw_extra` is 5 on all three, so IP27 has five spare slots too. Established.

`fmodsw` is identical in the three kernels (31 slots, 11 filled, `fmodsw_extra` 20). Established.
Address spaces differ: IP27 and IP35 kernels are at 0xc000... and IP30's at 0xa800.... The tables above are by name and offset.

## 6. Unknowns

Each is recorded in [open-questions.md](../../questions/README.md) with the route tried and the next route.

- Whether the system the shipped kernels were linked on had the optional subsystems for `if_sl`, `if_ppp`, `ppp_fram` and `ipfilter` (`eoe.sw.slip`, `eoe.sw.ppp`, `eoe.sw.ipgate`) installed; their software-version database is not held.
- The layout of the header a driver leaves in front of a packet before `network_input` and `ip_input`.
- The code a module would install in `ipf_process`, and the filter daemon's rule syntax (the latter is recorded in [network-and-snapshots.md](network-and-snapshots.md)).
- How a pseudo-interface is created from user space: `ifioctl` (0xc0000000001b2ac0) sends the two private requests 0x8020695a and 0x8020695b to `is_ioctl` (0xc0000000001c847c) after a `cap_able` test of capability bit 36 (0xc0000000001b2be0), so only a privileged caller reaches it. `is_ioctl` decodes: 0x8020695a creates a stripe interface (`is_add_stripe`, 0xc0000000001c75a4), 0x8020695b deletes one (`is_del_stripe`), 0x8020697a starts it (`is_stripe_start`) when bit 0 of the flags word at +16 is set and stops it (`is_stripe_stop`) otherwise, 0x8020690c and 0x8020690e (address and destination address set) call `is_got_address` with 1 and 2, 0x8034695d adds a link (`is_add_link`), 0xc034695c lists links (`is_list_link`), 0x8034695e deletes a link and then the interface when its link count (+244) is zero, and anything else returns 22. Established. The `gif_ioctl` cases are read ([section 1.7](#17-pseudo-interfaces-and-point-to-point-links-in-6530)); the remaining cases of `ifioctl` itself were not read.
- What the file system module's `init` routine is called with, and what `fsys_load` requires of the `vfsops` and `vnodeops` symbols: answered in [vfs-layering.md](vfs-layering.md) section 2.3 (`init(&record, index)`; `init`, `vfsops` and `vnodeops` are required, `unload` is optional).
- The effect of the local-server flag in `nfs_processargs`.
- The mount data block and kernel RPC path of `autofs` (the daemon is held), and any user of `umfs` (none found in the held userland).

## 7. Routine index

The routines of the sections above, with the address and size read from the kernel's symbol and debug records, all in `6.5.30/unix.IP35`. The claim checker does not parse this index, so the addresses and sizes were compared by hand.

- `ether_input` (`6.5.30/unix.IP35`, 0xc0000000001c29f8, 1136 bytes) receives a frame from a driver; calls `snoop_input2`, `snoop_input`, `drain_input`, `dlsap_find`, `mfethermatch` and `network_input`. Established.
- `network_input` (`6.5.30/unix.IP35`, 0xc0000000001bfcf8, 340 bytes) queues a packet on the receiving CPU's protocol thread; calls `mutex_spinlock`, `mutex_spinunlock` and `m_freem`; returns 0, or 132 when the queue is full. Established.
- `network_input_unqueued` (`6.5.30/unix.IP35`, 0xc0000000001bfe4c, 108 bytes) calls the queue's handler in the caller's context; returns 0, or 124 when no handler is set. Established.
- `network_input_setup` (`6.5.30/unix.IP35`, 0xc0000000001bfc9c, 92 bytes) stores a handler for a queue number; calls `cmn_err_tag` for a number out of range. Established.
- `netproc` (`6.5.30/unix.IP35`, 0xc0000000001bff44, 268 bytes) the protocol thread body; calls `process_network_callouts`, `mutex_spinlock`, `mutex_spinunlock` and `m_freem`. Established.
- `netisr_init` (`6.5.30/unix.IP35`, 0xc0000000001c011c, 344 bytes) creates the protocol threads; calls `init_max_netprocs`, `kmem_zalloc` and `xthread_setup`. Established.
- `ip_init` (`6.5.30/unix.IP35`, 0xc0000000001bc3bc, 412 bytes) registers `ip_input`; calls `network_input_setup`. Established.
- `arp_init` (`6.5.30/unix.IP35`, 0xc0000000001ba5b8, 32 bytes) registers `netproc_arpinput`; calls `network_input_setup`. Established.
- `raw_init` (`6.5.30/unix.IP35`, 0xc0000000001ab244, 136 bytes) registers `raw_protocol_input`; calls `network_input_setup`. Established.
- `ip_input` (`6.5.30/unix.IP35`, 0xc0000000001bc79c, 2740 bytes) calls `ipfilter_kernel`, `ip_dooptions`, `ip_reass` and `ip_forward`. Established.
- `ip_output` (`6.5.30/unix.IP35`, 0xc0000000001a2a54, 3664 bytes) sends through the interface's `if_output` slot at +0x68. Established.
- `ether_attach` (`6.5.30/unix.IP35`, 0xc0000000001c2778, 432 bytes) sets up an Ethernet interface; calls `if_attach`, `rawif_attach`, `mfnew` and `st_et_attach`. Established.
- `ether_output` (`6.5.30/unix.IP35`, 0xc0000000001c2e68, 1140 bytes) calls `arpresolve`, `ndp6_resolve`, `looutput`, `m_copy` and `route_valid`. Established.
- `looutput` (`6.5.30/unix.IP35`, 0xc0000000001c23fc, 756 bytes) the loopback transmit routine; calls `snoop_input`, `drain_input`, `m_datacopy` and `network_input`. Established.
- `loattach` (`6.5.30/unix.IP35`, 0xc0000000001c2368, 148 bytes) sets up `loif`; calls `if_attach` and `rawif_attach`. Established.
- `if_attach` (`6.5.30/unix.IP35`, 0xc0000000001b1234, 364 bytes) links an interface into the global list; calls `init_mutex`, `spinlock_init` and `mrupdatef`. Established.
- `rawif_attach` (`6.5.30/unix.IP35`, 0xc0000000001a4b20, 328 bytes) registers an interface for raw-socket capture; calls `rawif_fixlink`, `mrupdatef` and `mrunlock`. Established.
- `rawif_lookup` (`6.5.30/unix.IP35`, 0xc0000000001a4e38, 128 bytes) finds a raw-interface record by name; calls `strncmp` and `mraccessf`. Established.
- `snoop_input` (`6.5.30/unix.IP35`, 0xc0000000001a5fe0, 44 bytes) calls `snoop_input2`. Established.
- `snoop_input2` (`6.5.30/unix.IP35`, 0xc0000000001a600c, 1208 bytes) calls `snoop_match`, `sfmatch`, `m_copy` and `raw_input`; returns 0 or 1. Established.
- `drain_input` (`6.5.30/unix.IP35`, 0xc0000000001a6540, 352 bytes) calls `raw_input`; returns 0 or 1. Established.
- `dlsap_find` (`6.5.30/unix.IP35`, 0xc0000000001c3b88, 112 bytes) looks up a registered data-link service access point. Established.
- `register_dlsap` (`6.5.30/unix.IP35`, 0xc0000000001c3bf8, 84 bytes) adds a data-link service access point; returns 0, or -2 on failure. Established.
- `is_add_stripe` (`6.5.30/unix.IP35`, 0xc0000000001c75a4, 512 bytes) creates the `is` interface; calls `is_reserve_udp_port`, `is_extract_unit` and `is_reorder_thread_start`. Established.
- `fmfind` (`6.5.30/unix.IP35`, 0xc000000000216978, 180 bytes) looks up a STREAMS module by name; calls `fmhold` and `fmrele`. Established.
- `strdrv_push` (`6.5.30/unix.IP35`, 0xc0000000002134c0, 264 bytes) pushes a named module on a stream; calls `fmfind`, `qattach` and `fmrele`. Established.
- `qattach` (`6.5.30/unix.IP35`, 0xc000000000213fb8, 756 bytes) attaches a module's queues; calls `allocq`, `setq`, `qdetach` and `fmhold`. Established.
- `vfs_getvfssw` (`6.5.30/unix.IP35`, 0xc00000000028c2f4, 276 bytes) finds a file system type by name; calls `strcmp`, `mutex_spinlock` and `mutex_spinunlock`. Established.
- `nfs_mount` (`6.5.30/unix.IP35`, 0xc0000000003caa3c, 652 bytes) calls `nfs_loadargs`, `nfs_processargs` and `bsd_copyin`. Established.
- `nfs_processargs` (`6.5.30/unix.IP35`, 0xc0000000003ca674, 968 bytes) calls `ifa_ifwithaddr`. Established.
- `umfscall` (`6.5.30/unix.IP35`, 0xc0000000003b64d0, 28 bytes) the call 1228 body; calls `nopkg`. Established.
- `fsys_load` (`6.5.30/unix.IP35`, 0xc000000000284d70, 120 bytes) loads a file system module; calls `mutex_lock`, `filesys_check`, `mloadfile` and `filesys_init`. Established.
- `filesys_init` (`6.5.30/unix.IP35`, 0xc000000000284b6c, 280 bytes) looks up a module's symbols; calls `mversion_chk`, `kern_malloc`, `strncpy`, `mfindname` and `filesys_insert`. Established.
- `filesys_check` (`6.5.30/unix.IP35`, 0xc000000000284c84, 236 bytes) checks a new type name against the table; calls `strcmp`, `fsys_alloc` and `mutex_spinlock`; returns 0, or one of the error numbers 50, 94 and 95. Established.
- `fsys_alloc` (`6.5.30/unix.IP35`, 0xc0000000002849a8, 200 bytes) finds a free `vfssw` slot; calls `mutex_spinlock` and `mutex_spinunlock`. Established.

## Review note

Independent review, 2026-11-21 (not the author). `ifioctl`'s capability test (bit 36) and every `is_ioctl` case (request codes and callee names) were re-read in `6.5.30/unix.IP35` and hold. `gif_ioctl` was re-read in `ipv6.a(if_gif.o)`: the codes, the 16 and 32 byte copies, error values 22, 124 and 126, the MTU bounds 1280 and 8192, capability bit 36 and the 0x41 flag store hold, and the IP30 and IP35 members are byte-identical to the IP27 one. Error fixed: the object compares fourteen request codes, not twelve (the six no-ops make the difference), in both the IP27 and the IP32 members; the page now says fourteen. Not re-read: the `gifconfig` strings and table, the `ifioctl` default arm, and the autofs data block stores.
