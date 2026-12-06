# ide for IP30: how its Heart tests treat a widget error

`ide` is the standalone diagnostic that installs as `sbin/stand/ide.IP30` on the 6.5.30 media. It is not in
`root/`; this page was read from the unchanged media file, an ELF64 big-endian image with no symbol table, whose text
starts at 0xa800000020800000. All addresses below are virtual addresses in that image. Nothing was run.

Question: does `ide` expect a Heart widget error (poll for it, clear it or ignore it)?

## The check on entry: the error must be clear (software expectation, established from the code)

The Heart check-out test at 0xa800000020883944 to 0xa800000020883ac0 reads the Heart interrupt status register
(physical 0x0ff10030, through 0x900000000ff10030) and masks off bit 50 (the timer). If anything else is set it
prints a failure. When bit 63 (widget error) is set it also reads the cause register (0x0ff10040) and prints it, and
when cause bit 16 is set it reads the widget error type at `+0x60` of widget 8 (physical 0x18000060) and prints that.
It then reads widget `+0x10` and `+0x18` (the error address halves) and fails on non-zero. So `ide` starts from the
state "no widget error latched" and treats a latched one as a hardware fault, not something to clear.

## The deliberate wait: poll ISR bit 63 up to 255 times, then require cause bit 16

A separate routine at 0xa800000020877818 (called once, from 0xa8000000208844bc) is the only wait-for-error
code found:

1. It loads a counter of 255 and reads the interrupt status register (0x0ff10030) in a loop, testing bit 63 and
   decrementing the counter each time bit 63 is clear (0xa800000020877844 to 0xa800000020877858).
2. If the counter reaches zero first it prints a message and returns 1 (failure) (0xa8000000208778f4).
3. If bit 63 sets, it reads the cause register (0x0ff10040) and tests bit 16 (0x10000). Set: returns 0 (success).
   Clear: prints the cause and returns 1.

The caller reads `+0x60` of widget 8 just before the wait (0xa8000000208844b4) and again after it. What store
provokes the error was not traced from this call site; the poll implies the test is built so that an error does
arrive, and it counts the absence of one as a failure. So **for that test, `ide` expects the widget error**: it
polls, it does not clear it inside the wait, and it requires both ISR bit 63 and cause bit 16. Established for the
wait routine; whether `ide` itself stores to widget 14 (physical 0x1e130400) is **unknown** (no instruction forming
that constant was found in the text).

## What a model must therefore do

Leave ISR bit 63 and cause bit 16 set after a write that nothing answers (so the wait routine's two tests pass), and
have both clear in the idle state (so the entry check passes). The wait is bounded at 255 reads of the status
register, so a model that sets bit 63 late, after a delay longer than 255 reads, fails the test.
