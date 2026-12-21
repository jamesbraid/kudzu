# IP27: how a slave processor is launched (launch block, wake-up, kernel against PROM)

How a second, third or fourth processor on an IP27 node (Origin 200/2000, Onyx2) is started: the per-processor launch block (`launch_t`, magic `0xaddbead2addbead3`), where it lives, what is written to it, the interrupt that wakes the target, who stamps the magic, and whether the kernel uses the PROM's launch vector or writes the block itself. Grades: established (IRIX 6.5.7 source read in full, and the 6.5.22 and 6.5.30 `unix.IP27` binaries where an address is given), software expectation (source only, no shipped PROM image decoded), inferred, unknown. **Observed** and **approximation** are as in [AGENTS.md](../../AGENTS.md).

## Short answers

| Question | Answer | Grade |
|---|---|---|
| Where is the launch block? | In the target node's own memory, found through the node's own directory (KLDIR, at node offset `0x2000`) entry 0. On IP27 the entry gives offset `0x2400`, size `0x400`, count 2, stride `0x200`: processor A's blocks start at node offset `0x2400`, B's at `0x2600`. One array per node, not one structure on node 0. | established |
| Layout of a block? | See [the table below](#launch-block). 0x100 bytes of fields and padding per processor, placed at the directory's 0x200 stride. | established (source) |
| What wakes the target? | A write of `(10 + slice) \| 0x100` to the pending-interrupt modify register (hub offset `0x90`) of the target node's hub, through the remote-hub window. Interrupt 10 is processor A and 11 is processor B (`IP27PROM_INT_LAUNCH`). Not an NMI. | established |
| What does the PROM slave loop poll? | It polls its own pending bit (10 + its slice) for a bounded number of iterations, then the block's busy word, flashing the LEDs between turns. | established (source) |
| Does the kernel write the block directly? | No. It calls the PROM's launch routine through the compatibility-segment vector `0xbfc00038` (`IP27PROM_LAUNCHSLAVE`), which does the writes. | established (binary) |
| Who stamps the magic, and when? | The slave, in the PROM loop, each time it (re)enters the loop. The launching processor never writes it. | established (source) |
| Is the launch pointer in KLCONFIG? | No. KLCONFIG gives only a component's slice (`physid`); the launch address comes from the KLDIR entry. | established |
| What are the state values `0xe1`, `0xe2`, `0xe5`, `0xe6`? | Not launch states. They are bytes of the system-controller arbitration handshake on the hub's I2C controller (below). The launch poll returns 0, 1 or 2. | established |

## Launch block

Offsets in the per-processor launch block, in the order of the source's `launch_t`:

| Offset | Field | Meaning |
|---|---|---|
| +0x00 | `magic` | `0xaddbead2addbead3` when the slave is waiting; written by the slave |
| +0x08 | `busy` | nonzero from the moment the launcher requests a call until the called routine returns to the loop |
| +0x10 | `call_addr` | routine for the slave to call |
| +0x18 | `call_addr_c` | one's complement of `call_addr`; the slave tests that the two add to -1, which rejects a half-written request |
| +0x20 | `call_parm` | one 64-bit argument |
| +0x28 | `stack_addr` | stack pointer for the routine, or zero to keep the slave's own |
| +0x30 | `gp_addr` | global pointer for the routine, or zero to keep |
| +0x38, +0x40, +0x48 | `bevutlb`, `bevnormal`, `bevecc` | exception-vector addresses for the boot-exception handlers |
| +0x50 to +0xff | pad | |

Launch states (`LAUNCH_POLL` result): 0 done, 1 sent (the slave has not yet cleared the complement word, so it has not seen the request), 2 received (busy still set, the routine is running). No other value exists. Established.

## Where the block is

Each node has a directory of 64-byte entries at node offset `0x2000`. Entry 0 (`KLI_LAUNCH`) is the launch area: its offset field holds a node-relative offset (no node number is stored), its size is `0x400`, count 2, stride `0x200`. The address of processor `slice`'s block is the uncached base, ORed with the node number shifted to the node field (bit 32 in the usual mode, bit 31 in the small-system mode), plus offset plus stride times slice. Because the entry stores no node number there is no step in which it must be corrected after node numbers are assigned; the directory entry for the global master's own node and the other nodes are written by the PROM's `init_kldir` routine, called once per node by the master PROM and again by each node's local master after memory initialisation. The PROM's later memory clear skips the first minimum-bank-size bytes of each node, so the directory and the launch area survive the renumbering of nodes. Established (source).

The IP27 directory's configuration entry (entry 1) is documented in [the KLCONFIG format page](../../formats/klconfig/README.md#finding-a-nodes-first-board); entry 0 is the one that matters here.

## What the launcher writes

The PROM routine at `IP27PROM_LAUNCHSLAVE` (compatibility-K1 `0x1fc00038`, the vector the kernel and the PROM both call) takes node, slice, routine, parameter, stack and global pointer, and in order:

1. writes `call_addr`, then its complement into `call_addr_c`, then `call_parm`, `stack_addr`, `gp_addr`;
2. sets `busy` to 1;
3. writes `(10 + slice) | 0x100` to hub offset `0x90` (the pending-interrupt modify register; bit `0x100` selects "set") of the target node's hub, at the remote-hub window address: the I/O base `0x9200000000000000`, plus the node number shifted left 32 (31 in small-system mode), plus `0x1000000` for the hub's register space and `0x800000` for the processor-interface block. 

There is no barrier or acknowledgement between the stores and the interrupt in the source. `IP27PROM_WAITSLAVE` (`0x1fc00040`) waits for the slave to return to its loop and `IP27PROM_POLLSLAVE` (`0x1fc00048`) returns the 0, 1 or 2 above. Established (source).

## What the slave does

The PROM slave loop (`IP27PROM_SLAVELOOP`, `0x1fc00010`, `launch_loop` in the source) works out its block from its own node number (from the hub's node-identity field, so the node number must already be programmed) and its processor number, then:

1. clears its pending bit (10 + slice), writes the magic and zeroes `busy`, `call_addr`, `call_addr_c`, `call_parm`, `stack_addr`, `gp_addr` and the exception-vector words;
2. waits, flashing LED codes (`0x45` loop, `0x46` interrupt seen, `0x47` call, `0x48` done), polling its pending bit for 20,000 iterations and then reading `busy`;
3. on a request, checks the magic, a nonzero `busy`, and that `call_addr` plus `call_addr_c` equals -1, clears the complement word before the call, loads the stack and global pointer when they are nonzero, calls the routine with `call_parm` and, when it returns, goes back to step 1.

A poke that arrives early (before the block holds the magic) or with a mismatching complement is ignored, and the loop re-stamps and zeroes the block. Established (source). No IP27 PROM image is decoded in this repository; the sequence is a software expectation of the PROM that matches the kernel's calls in the binaries.

### When the magic is stamped, relative to reset and node-number assignment

Software expectation (6.5.7 PROM source; no PROM image decoded). The stamp is always the slave's own, at the top of the slave loop, and the loop is entered in three ways:

- **Cold or hard reset.** Every processor runs the whole PROM start-up first. The loop is entered at the very end of that start-up, after hub initialisation and the barriers between the two processors of a node, so after the node's number is programmed. A node with a console gets its number from the global master's discovery (advertised in the hub's second scratch register); a headless node's number is written into its node-identity field by the master through the network. The loop reads that field to find its block, so a stamp cannot precede the number. The master also writes the node's directory entries (launch, NMI and the rest) before the slaves are launched; it does not write the magic. Hub resets on this path come in pairs when the first one came from the system controller, so the stamp that counts is the one after the second.
- **Restart vector for slaves.** The PROM's slave-restart entry re-initialises the processor and its TLB and jumps straight into the loop, so the stamp is repeated with the node number unchanged. This is what puts a slave back after a launched routine or the master's final push.
- **Soft reset and non-maskable interrupt.** The soft-reset handler only resets the I2C controller. After a non-maskable interrupt with no OS vector set, the PROM reaches the loop only through its console-handling path, which sends the processors that should wait there to it.

The window in which a launching processor must not poke is therefore from that processor's reset until its first stamp. A poke in the window is lost: the loop clears its pending bit before stamping, so nothing is delayed, it is dropped. The launcher's wait routine takes a timeout, so an early launch would show as a slave that never ran (inferred). Unknown: how long the window is on real hardware, which depends on PROM start-up time and was not measured; it would be settled by timing the interval between the reset and the first loop-entry LED code on the node.

## Kernel against PROM

- The kernel's `allowboot` (`6.5.30/unix.IP27` 0xc000000000044380, 1240 bytes; `6.5.22/unix.IP27` 0xc000000000043b20) loads the vector `0xbfc00038` (`lui` 0xbfc0, `ori` 0x38 at 0xc0000000000444a0 and 0xc0000000000444a8) and calls it with `jalr` at 0xc000000000044588: node from the processor's data area (halfword at +1060), slice (byte at +1312), a cached address of the kernel's per-node copy of the boot routine, parameter 0, the processor's boot stack (+1088) and global pointer 0. It writes no launch block and never loads the magic constant (no `lui 0xaddb` in either kernel). IP35 `allowboot` (6.5.30 0xc00000000006603c) builds the same vector (`lui` at 0xc0000000000660a4, `ori` at 0xc000000000066100, `jalr` at 0xc0000000000661d0). Established (binary).
- The kernel starts every enabled processor in turn, with no per-processor wait or poll, then sleeps on a boot barrier with a timeout of a constant times the lesser of the processor count and 40. A processor that never arrives gets the console line "Processor #%d did not start!" and the panic "Cannot start without all CPUs" (both strings are in 6.5.22 and 6.5.30). Established (binary strings; the timeout constant from source).
- The PROM's own launches (system-initialisation, node traversal, clock check and the master's final push) call the same vector, but target short PROM helpers with a PROM stack (`IP27PROM_STACK_A` plus 1024 on the target node) and return into the slave loop; the master uses `IP27PROM_SLAVELOOP` to put slaves back. The kernel's boot routine never returns to the PROM loop. So the mechanism is the same and what differs is the routine called, the stack and what happens afterwards. Established (source).

## The bytes `0xe1`, `0xe2`, `0xe5`, `0xe6`

An address near `0x1a20000` in the remote-hub window is hub offset `0x220000`, the hub's built-in I2C controller (data register at +0, status/control at +8). The bytes in question belong to the system-controller arbitration the PROM and kernel run on that bus (`i2c_arb` in the source): a processor writes a signal byte of `0xe0 + code` (the bus's arbitration address `0x70` shifted left once, plus a code), then the same value plus 8 as the "indication", reads the status register (bit 0 clear means the bus is busy) and compares the data register with its signal; the signal must hold for 250 microseconds. The code is the I2C slot times 2 plus the processor number in the PROM and standalone code and 0 in the kernel, so codes 1, 2, 5 and 6 give `0xe1`, `0xe2`, `0xe5`, `0xe6`, and the indication bytes are `0xe9`, `0xea`, `0xed`, `0xee`. The status value `0x89` is the pending-interrupt, last-received-bit and bus-not-busy bits together. None of this is a launch state. Binary: `i2c_arb` at 0xc00000000009ac64 in `6.5.30/unix.IP27` (load-immediate 224 and 232, 250 microsecond window; also `6.5.22/unix.IP27` 0xc00000000009c530). Established.

## Unknown

- The IP27 PROM image's own copy of these routines is not decoded here; the PROM half above is the 6.5.7 source's and is a software expectation. A disassembly of the compat-K1 `0x1fc00038` routine in a held IP27 PROM image would settle it.
