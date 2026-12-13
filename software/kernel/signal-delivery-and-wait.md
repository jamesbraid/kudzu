# Signal delivery to a thread, `sigreturn` and the context it restores, `wait4` resource usage

Three facts a port of a threaded runtime (Go, a language VM, a debugger) needs from IRIX 6.5: how a signal aimed at one thread reaches that thread (`pthread_kill`, `PR_THREAD_KILL`, `sigtouthread`), whether `sigreturn` honours a changed exception PC (`EPC`, `sc_pc`, `uc_mcontext`), and what the per-child `struct rusage` returned by `wait4` / `waitid` / `waitsys` contains. Source is the 6.5.7 kernel and the 6.5.7 `libpthread`; all findings are Established for that release. The 6.5.30 kernel confirms the entry points already named in [syscalls.md](syscalls.md) (`sigreturn`, 0xc0000000002705f4 in `unix.IP35`) and [process-model.md](process-model.md) (`waitsys` and `waitsys_wrapper`); the bodies of the restore routines were not read in the 6.5.30 binary.

## Thread-directed signals

1. Library. `pthread_kill(thread, sig)` rejects a bad signal number with EINVAL and an unknown thread with ESRCH; signal 0, or a signal the process ignores, is a no-op. Sending to the calling thread: unless the thread's mask blocks the signal, the library briefly widens the virtual processor's mask to the thread mask plus `SIGPTRESCHED`, which keeps a reschedule signal from moving the delivery to another pthread, issues `prctl(PR_THREAD_CTL, PR_THREAD_KILL, 0xffff, sig)` (0xffff selects the calling kernel thread), and puts the mask back. Sending to another thread: the signal joins that thread's pending set. If the thread blocks it and is not waiting for it in `sigwait`, it simply stays pending until unblocked; otherwise the library flags the thread as signalled and wakes it through `intr_notify`, and that thread later raises the signal on its own virtual processor with the same `prctl`. Every thread-directed signal therefore reaches the kernel as one aimed at a kernel thread, and each pthread's pending set and mask are kept in user space.
2. Kernel entry. `prctl` request 21 (`PR_THREAD_CTL`) with sub-request 4 (`PR_THREAD_KILL`): the caller must itself be a pthread-type kernel thread (otherwise EPERM). The second argument is the target kernel thread id (the value for "self" is taken from the thread's per-process data area), the third the signal number. The call walks the process's kernel threads (not inactive ones) for the id and, if found, hands the signal to `sigtouthread` with no siginfo record. It returns 0 on success, ESRCH when no live thread has that id.
3. Delivery to the thread (`sigtouthread` then `sigtouthread_common`, thread record locked): the signal is dropped if its action is ignore, or if it is one of the default-ignored signals (SIGCONT, SIGPWR, SIGWINCH, SIGCLD, SIGURG, SIGIO) with no handler and no tracing. `SIGCONT` always clears pending stop signals and restarts a job-control-stopped thread; a stop signal clears pending `SIGCONT`. Otherwise it is added to the thread's pending set. A held signal stops there, unless the thread is in a signal wait for it. `SIGPTRESCHED` never interrupts a system call. Otherwise an interruptible sleeper is woken (`thread_interrupt`), a stopped thread is released only for `SIGKILL`, and a thread running at base level is posted to its run queue (and always for `SIGALRM`, `SIGVTALRM`, `SIGPROF`); a thread running in a non-interruptible state takes it at its next return to user level.
4. A signal sent to a process with `kill` goes through `sigtopid` and the process's own signal-vector routine, not through this thread path: it is not pinned to one thread.

Not read here: the 6.5.30 body of the `prctl` case (its `PR_THREAD_KILL` is Established only in 6.5.7 source) and the process-directed thread choice.

## Does `sigreturn` honour a changed `EPC`

Yes, on every path. `sigreturn(scp, ucp, signo)` (called by the library's signal trampoline) takes the old `sigcontext` path when `scp` is nonzero and the `ucontext` path (chosen by ABI: o32, n32, 64-bit) when it is zero. All paths set the user's exception PC from the copied-in context and then return to it; none compares it with the value the kernel saved, validates it, or adds an instruction length.

- `sigcontext` path: the PC is set from `sc_pc` unconditionally. The general registers are restored only for the bits set in `sc_regmask`; the multiply registers always.
- `ucontext` path, context made by `getcontext`: the PC comes from the register slot `uc_mcontext` holds for it (the slot after the cause slot).
- `ucontext` path, context made by signal delivery (a nonzero extra-context pointer in the record): the kernel also saved a 64-bit copy of each register. If the extra block is not adjacent to the record the 32-bit slot value is used. If it is adjacent, each register (PC included) is taken from the saved 64-bit value only when its low 32 bits still equal the 32-bit slot; if a handler changed the slot, the changed 32-bit value is sign-extended and used. So writing the PC slot in a handler changes where execution resumes, for o32 and n32 callers; for 64-bit callers (`irix5_64_restorecontext`) the register is copied whole. Established (source).
- The floating-point state is restored only if the context flags it (`UC_MAU`, or `sc_ownedfp` with regmask bit 0), with the FP exception bits cleared from the control/status word.

## `wait4` per-child resource usage

`wait4` and `waitid` end in `waitsys` ([process-model.md](process-model.md#waitsys-how-it-chooses-and-reaps-a-child)); when the caller passes a usage pointer, the value copied back is the reaped child's process-wide record `prxy_ru`, copied by the reap routine. `ruadd` adds it to the caller's own children-total (`p_cru`), and the child's `p_cru`, which holds its own already-reaped descendants, was folded into `prxy_ru` when the child exited. So a child's rusage covers the child, all its threads, and the descendants it reaped. Fields:

| Field | What fills it |
|---|---|
| `ru_utime`, `ru_stime` | per thread user and system run time, added into the process record when each thread exits (kernel timers `AS_USR_RUN`, `AS_SYS_RUN`) |
| `ru_maxrss` | largest resident set seen at a clock tick, in 1 KB units (pages times page size / 1024); `ruadd` takes the maximum, not the sum |
| `ru_minflt`, `ru_majflt` | counted in the fault handler per process (a major fault adds the number of pages brought in for the read-ahead path) |
| `ru_nvcsw`, `ru_nivcsw` | voluntary and involuntary context switches, counted at switch time |
| `ru_nsignals` | one per signal delivered |
| `ru_inblock`, `ru_oublock`, `ru_msgsnd`, `ru_msgrcv` | added by the block-I/O and message accounting hooks |
| `ru_ixrss`, `ru_idrss`, `ru_isrss`, `ru_nswap` | no writer found in the kernel source scan (a search for stores finds only readers in the accounting and `/proc` code), so these report 0 (Inferred from the absence of a writer) |

A 32-bit caller gets the record converted to the narrower layout (`irix5_rusage`); the conversion copies the fields above. A child that is waited with `WNOWAIT`, or whose parent ignores `SIGCLD`, is not reaped for usage (the usage is not copied back).
