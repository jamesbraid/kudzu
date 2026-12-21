# IP27 kernel: scheduler clock, the "Probable lost interrupt!" warning, and what Linux does with Count and Compare

How IRIX on an Origin 200/2000 (IP27) drives its scheduler tick, how the warning "CPU n hasn't seen a scheduler clock interrupt in N seconds ... Probable lost interrupt!" is built, and whether mainline Linux touches the same CP0 registers. Names a searcher may use: CP0 Count, CP0 Compare, `counter_intr`, `resetcounter`, `early_counter_intr`, `SRB_SCHEDCLK`, `CAUSE_IP8` (0x8000, hardware IP7), `PI_RT_COUNT`, `PI_RT_COMPARE_A`, `hwperf_overflowed_intr`, `counter_intr_warn_cycles`, 47 seconds, 2^32 ticks, `hub-rt`, `idle`, WAIT.

Grades as in [AGENTS.md](../../AGENTS.md): **established** = read in full in the binary or defined by the 6.5.7 source (IRIX names, own words); **observed** = emulator capture (model evidence, not hardware). **Software expectation** and **inferred** are as in [AGENTS.md](../../AGENTS.md), and so are **approximation** and **unknown**. Binary: `6.5.30/unix.IP27` unless stated.

## Tick source on IP27 (established)

- The IP27 scheduler clock is the R10000 CP0 Count/Compare timer, not the hub real-time comparator. `intr` (0x392d8) lists the scheduler clock as Cause bit `CAUSE_IP8` (0x8000, hardware IP7, table index 7); its entry starts as `early_counter_intr` (0x47bb4, 28 bytes: `resetcounter` with interval 0xf0000000) and the clock setup later replaces it with `counter_intr` (0x457a0, 728 bytes) through `setrtvector`, which is `cause_intr_connect` for that Cause bit. While it runs, only the profile clock, device 1 and error lines stay enabled (`SR_HI_MASK`). The dispatcher around it is in [ip27-interrupt-dispatch-and-preemption.md](ip27-interrupt-dispatch-and-preemption.md).
- `resetcounter` (0x535d4, 84 bytes) is the re-arm: it saves Status and writes Status 0x80 (interrupts off), reads Count and Compare; if Count has not reached Compare, or the interval is smaller than the overshoot (Count minus old Compare), or the corrected interval is under 1000, it uses 1000 (0x535f0 to 0x53610); it then writes Count = 0, Compare = interval and restores Status. The same routine is on IP30 ([ip30-timer-compare-rearm.md](ip30-timer-compare-rearm.md)).
- The profile clock (`CAUSE_IP6`, `SRB_PROFCLK`, hub register `PI_PROFILE_COMPARE`) and the timeout clock (`CAUSE_IP5`, `SRB_TIMOCLK`, hub registers `PI_RT_COMPARE_A` and `_B`, one per slice) are separate Cause lines driven by the hub; on IP27 they do not share Compare with the scheduler tick. The 6.5.7 source multiplexes the tick and a faster clock on one Compare only under the IP30 build. **Established** (source).
- `counter_intr` first calls the frame-scheduler hook when its flag (word at 0xffffffffffffc6a0) is set, otherwise tests for a performance-counter overflow (`hwperf_overflowed_intr`, 0x57c9c, whose processor-implementation test is explained in the other page) and, when none, runs the tick: it reads the hub real-time counter through a pointer held at gp-24608 and subtracts the previous tick's value kept in the per-processor area at 0xffffffffffffc5b8, calls `resetcounter` with the interval and calls `clock` (0x1b22d4).

## The warning text (established)

The strings in the 6.5.30 image: "CPU %d hasn't seen a scheduler clock interrupt in %d seconds, EPC 0x%x, RA: 0x%x\n         %s" at 0x3f6098, "Probable lost interrupt!" at 0x3f6040, "Probably caused by splhi or spl7 delaying the interrupt" at 0x3f6060. They are printed from `counter_intr` (cmn_err call at 0x45a58) as a warning (or a panic when a tunable flag at gp-29364 is set). Logic, from the instructions at 0x45938 to 0x45a58 and the 6.5.7 source:

1. Elapsed = hub real-time counter now minus the previous tick's (zero for the first tick). This is in hub real-time ticks, 800 ns each (1.25 MHz): the divisor is 1,250,000 (0x1312d0, 0x459ec/0x459f0).
2. It fires when elapsed is at least a threshold: the variable at gp-32400, or, when the word at gp-29368 is between 1 and 255, that many seconds scaled by 1,250,000 and halved as the instructions at 0x4589c to 0x458c4 compute it. The 6.5.7 source also skips it while a kernel debugger flag is set; the binary's test is not separately read.
3. N = elapsed / 1,250,000 (integer, so 47.7 s prints 47).
4. wrap = 4294 / (the CPU's Count rate in MHz, the word at 0xffffffffffffc740), integer. On a 180 MHz processor Count runs at half that, 90 MHz, so wrap = 47 (2^32 / 90 MHz = 47.7 s).
5. The trailing line is "Probable lost interrupt!" when N is in [wrap - 2, wrap + 2], otherwise "Probably caused by splhi or spl7 delaying the interrupt" (0x45a0c to 0x45a4c).

So "Probable lost interrupt!" is IRIX's own fingerprint of a gap near one full 32-bit Count wrap, measured on the hub clock. A gap of 44 s on a 97.5 MHz Octane or 12 s on a 350 MHz R16000 shows the same pattern with that CPU's wrap length.

Capture record (observed, model run, not hardware): the single-CPU Origin 200 install incident whose console printed "CPU 0 hasn't seen a scheduler clock interrupt in 47 seconds, EPC ..., RA ..." carried the "Probable lost interrupt!" line on every occurrence examined (five of five captures, none without it). So yes: the warning in the captured incident was this warning, with the Count-wrap suffix, i.e. IRIX itself diagnosed a Compare armed a full wrap ahead.

## What mainline Linux does with CP0 Count and Compare on IP27 (established, Linux v7.2-rc7 source)

- IP27 does not use the CP0 timer as its clock event. `SGI_IP27` selects neither `CEVT_R4K` nor `CSRC_R4K` nor `SYNC_R4K`. The clock event is `hub-rt`, the hub real-time comparator: `rt_next_event` writes `PI_RT_COMPARE_A` (one per slice), the handler acknowledges by writing `PI_RT_PEND_A`, the interrupt is `IP27_RT_TIMER_IRQ` (CPU IRQ base + 4, Cause IP4 in Linux numbering), the clock source is `PI_RT_COUNT` read from node 0 at 800 ns per cycle (1.25 MHz), 52 bits. `mips_clockevent_init` returns an error without `CEVT_R4K` and no Count clocksource is registered without `CSRC_R4K`.
- So mainline IP27 Linux **never writes Compare or Count in normal operation**; Count is not even read as a clocksource. The only writes of Compare in generic MIPS code that IP27 could reach are in `machine_hang` (write 0 to Compare, only reached when a halt or power-off hook returns; IP27's restart, halt and power-off hooks all spin forever and never return) and in the SMP/hotplug helpers that IP27 does not select. Linux therefore cannot serve as evidence that a model's Compare/Count writes are correct, and it never arms the IP4 "real-time" line the way IRIX's real-time clock does (IRIX uses that line for timeouts, Linux for the tick).
- IRIX and Linux differ in the same way for the idle loop (see [idle-and-wait-loops.md](idle-and-wait-loops.md)).

## Unknown

- Initial value of the warning threshold variable at gp-32400 (not read): settled by dumping the `.data` word at the linked address.
