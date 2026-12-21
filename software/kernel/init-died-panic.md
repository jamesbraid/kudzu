# The "init died (why = N, what = 0xN)" panic, and what init does first

What the IRIX kernel's `init died (why = 3, what = 0xb)` panic means (why values 2 and 3, `what` 0xb = SIGSEGV), how to tell a genuine fault at the init program counter from a failed signal delivery (the `sendsig` failure signature), and which routine runs at user address 0x0fae43a0 and what it expects at stack slot 0x7fff2fb0 (`__exec_rld`, the dynamic-loader entry in the n32 mips4 C library). Kernels read: `6.5.30/unix.IP27` and `6.5.22/unix.IP27` (same code shape in both, addresses below are 6.5.30 unless marked), with the structure and names confirmed in the IRIX 6.5.7 source. The user-space routine is read from `6.5.30/usr/lib32/mips4/libc.so.1`. Ratings follow [AGENTS.md](../../AGENTS.md): established, observed, software expectation, inferred, approximation, unknown.

## Short answers

| Question | Answer | Grade |
|---|---|---|
| What are why codes 2 and 3? | They are the `CLD_*` child-status codes passed as the first argument of `exit`: 1 exited normally (`what` = status), 2 killed by signal `what` with no core file, 3 killed by signal `what` with a core file written. `what` = 0xb is signal 11, SIGSEGV. | Established |
| What separates 2 from 3 in the exit path? | `psig` runs the default action for the signal. If the signal is in the core-dump set (SIGSEGV is) it calls the core writer; a non-zero result gives `exit(3, sig)`, zero gives `exit(2, sig)`. The writer returns zero without writing when the core resource limit is 0, the credential's real and effective ids differ, the process was "blasted" for memory use, or the core file cannot be created. So why = 3 means a core file was actually written (init's current directory took it). | Established |
| Did init take SIGSEGV during exec or after it was running? | After exec had finished and user code was running. A failure after the exec point of no return does not raise SIGSEGV: the kernel sends SIGKILL (what = 9, so why = 2) and logs an alert "was killed; the old process-image was not removed" or "was killed; Dynamic Loader ... ". why = 3, what = 0xb needs a SIGSEGV that reached its default action, which only a user-mode fault (or a failed signal delivery, below) produces. | Established (source 6.5.7; `exit`, `psig` instructions in 6.5.22 and 6.5.30) |
| Genuine fault at init's PC, or `sendsig` failure? | Genuine fault, when init has not installed a SIGSEGV handler. `psig` only reaches the "delivery failed, make it SIGSEGV" branch from inside the branch for a caught signal; for a default-disposition signal it goes straight to the core and exit step. The panic line is the same either way (3, 0xb), so it cannot tell them apart; the handler state can. A process still inside the loader entry has no handler. | Established for the branch structure; inferred that init has no handler at that point (fresh exec resets caught signals) |
| What runs at 0x0fae43a0? | `__exec_rld`, entry point of the n32 mips4 C library (`usr/lib32/mips4/libc.so.1`, 6.5.30, symbol 0x0fae4390, also the ELF entry). 0x0fae43a0 is its fifth instruction, `lw a0,16(sp)`. | Established |
| What does it expect at stack slot 0x7fff2fb0? | `argc`, the 32-bit word at the initial stack pointer (the routine first moves sp down 16, so 16(sp) is the original sp). In that run the original sp was 0x7fff2fb0. | Established for the instruction; inferred that 0x7fff2fb0 is that run's initial sp (it is the load's address) |

## `exit` and the panic

`exit` (6.5.30 `unix.IP27` 0xc000000000209308; 6.5.22 0xc0000000002046a0) tests the process id of the calling thread's process against 1 right after entry (0xc000000000209340 to 0xc000000000209348) and, for init, calls `cmn_err` with level 0 (the panic level) and the format "init died (why = %d, what = 0x%x)", passing its two arguments (call at 0xc000000000209604). Nothing else in `exit` runs first, so no accounting or parent notification happens. Established.

Callers that matter: `rexit` (the `exit` system call, why = 1), the `psig` default action (why = 2 or 3, `what` = signal), and the kernel threads' own exits (why = 1, `what` = 0). In `psig` (6.5.30 0xc0000000001bc34c to 0xc0000000001bc3c0; 6.5.22 call sites 0xc0000000001bc334 and 0xc0000000001bc340) the core step is a call at 0xc0000000001bc378; its result selects the `li a0,3` (0xc0000000001bc3ac) or `li a0,2` (0xc0000000001bc3a8) before the `exit` call. Established.

## Where a user SIGSEGV comes from, for an init that dies in the loader

For the path from a user TLB miss to SEXC_SEGV see [ip27-user-fault-and-tlb-second-context.md](ip27-user-fault-and-tlb-second-context.md). In short, SIGSEGV is raised when no region covers the address, or the region's read permission is clear, or a region-specific fault callback refuses; a missing file page or an I/O error gives SIGBUS, not SIGSEGV; a fault whose address is past the end of the mapped file data is zero-filled with no error.

## `__exec_rld` at 0x0fae4390 (6.5.30 mips4 n32 C library)

Every dynamic program's interpreter is the C library, whose ELF entry is `__exec_rld` ([userland-abi-and-loader.md](../userland/userland-abi-and-loader.md#how-a-program-is-started), steps 3 and 4). In `usr/lib32/mips4/libc.so.1` (6.5.30; text segment at 0x0f9e0000, data segment at 0x0fb44000) it is at 0x0fae4390 and is 140 bytes. Read in full:

1. 0x0fae4390: `bal` to the next-but-one word (position-independent global pointer setup, `daddu gp,gp,ra` at 0x0fae43b0), then `addiu sp,sp,-16`.
2. 0x0fae43a0: `lw a0,16(sp)`. This loads `argc` from the initial stack pointer. `a1` is set to sp+20, the address of `argv[0]` (the word after `argc`).
3. It computes the address of the first `envp` entry as `argv` + 4 * (`argc` + 1), then walks forward word by word to the null that ends `envp`; the word after that null is the start of the auxiliary vector.
4. 0x0fae43dc: `lw t9,-29220(gp)`, a global-offset-table load, then `jalr t9` at 0x0fae43ec with `a0` = the `envp` pointer. The table slot is at 0x0fb50bd8 (gp is 0x0fb57dfc); the file holds 0x0fa8cda8 there, which is `__get_rld`. `__get_rld` returns the address of the run-time linker's entry, found by reading the `rld` file (see the userland page).
5. If the result is not positive it executes `break 10`; otherwise it restores sp and jumps to the returned address with `a0` = the word at the original sp+4, which is the first `argv` pointer, `a1` = `envp`, `a2` = the auxiliary-vector pointer.

So the routine needs, at the initial sp: `argc`, the `argv` pointers, a null, the `envp` pointers, a null, then the auxiliary vector; the data page holding the library's own global-offset table (0x0fb44000 and up, file-backed, 0x0fb50bd8 here) must contain the real `__get_rld` address. Established.

Consequence for a null-jump death: if the page that holds 0x0fb50bd8 comes in zero-filled instead of with its file contents, `t9` is 0, `jalr t9` jumps to address 0, the instruction fetch at 0 finds no region, and the process takes a genuine SIGSEGV with PC = 0, default action, `exit(3, 0xb)` and the init-died panic. This matches the way the panic arises with no signal-delivery code between the last user fault and PC 0. Inferred (the trace that motivated the question is model behaviour; this is a reading of the instructions that fits it).

## Not settled

- Whether the 6.5.22 n32 mips4 library has the same `__exec_rld` bytes: the 6.5.22 file is held but not read for this page. Unknown.
- What other 6.5.30 library file a machine maps at 0x0fae4000 (o32 `lib/libc.so.1` and non-mips4 `lib32/libc.so.1` place `__exec_rld` at 0x0faf9f10 and 0x0fae5110): the page text above applies to the mips4 n32 file, the only one of the held libraries whose bytes at 0x0fae43a0, 0x0fae43dc and 0x0fae43ec match the quoted instructions. Established for the match.
