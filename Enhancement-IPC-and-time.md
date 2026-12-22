# IPC and time

**Status:** done, except the path without the kernel lock, which is **slower** and off by default.

## What and why

MINIX does its work with messages, so the cost of a message is the cost of everything.

| Change | Result |
|---|---|
| A server replies and waits for the next request in one kernel call ([fcf846a8b](https://github.com/JustAWhiteBloodCell/minix/commit/fcf846a8b)) | 2 kernel entries for each call to PM, not 3 |
| The services do not use SSE registers by accident ([fcf846a8b](https://github.com/JustAWhiteBloodCell/minix/commit/fcf846a8b)) | No register save for each call |
| Programs read the time from a shared page ([8fcfc61e4](https://github.com/JustAWhiteBloodCell/minix/commit/8fcfc61e4)) | about 3400 → 75 cycles |
| A server works with the priority of its caller ([dfaaaebc9](https://github.com/JustAWhiteBloodCell/minix/commit/dfaaaebc9)) | longest wait 400–800 ms → less than 0.1 ms |
| The clock ticks 1000 times each second ([9fb933088](https://github.com/JustAWhiteBloodCell/minix/commit/9fb933088)) | a sleep of 1 ms takes 2.2 ms, not 33 ms |
| Threads park in the kernel, not in PM ([5e8813c80](https://github.com/JustAWhiteBloodCell/minix/commit/5e8813c80)) | 11.5 → 0.015 messages to PM for each graphics request |

## What we saw

### The compiler used the FPU behind our back

A call to VFS took 5 kernel entries, but VFS made only 2 IPC calls. The other entries were traps: the compiler used SSE registers to copy messages, and the first SSE instruction after a process switch makes the kernel save the FPU state. That cost about 1800 cycles, two times for each call.

We compile the services without implicit FPU use now:

| Call | Before | After |
|---|---|---|
| `getpid` (PM) | 2970 cycles, 3 entries | 2530 cycles, 2 entries |
| `fcntl` (VFS) | 5630 cycles, 5 entries | 3290 cycles, 2 entries |

The complete posix suite went from 1492 to 1352 seconds ([fcf846a8b](https://github.com/JustAWhiteBloodCell/minix/commit/fcf846a8b)).

### A direct switch gives nothing

L4 kernels switch from the caller to the server without the scheduler. We measured the parts of a switch first. The choice of the next process took less than 33 cycles. The entry, the exit and the page table load are the large parts, and a direct switch does not remove them. We did not build it ([6610c014e](https://github.com/JustAWhiteBloodCell/minix/commit/6610c014e)).

The same happened with worker threads in PM: a short call waited at most 0.15 ms behind the `fork` of a process with up to 512 MB. That was not the problem to solve next ([21d14609e](https://github.com/JustAWhiteBloodCell/minix/commit/21d14609e)).

### Priority inversion, step by step

A process with high priority called PM while busy processes used the CPU. The call took up to 800 ms, because PM itself had to wait. The fix had three parts, and each was found by measuring again:

1. The caller gives its priority to the server. The wait went down, but was still 200 ms at times.
2. When the time slice of the caller ends, it waits for the scheduler process. The scheduler also needs the priority.
3. VFS talks to file systems with a different kind of message. The priority must follow that too ([1a4b35ae5](https://github.com/JustAWhiteBloodCell/minix/commit/1a4b35ae5)).

The time that a server uses now also counts against the caller. A process cannot get more CPU time by making a server do the work.

### 1000 Hz and the 49-day bug

At 1000 Hz, a 32-bit tick counter overflows after 49.7 days. We started the counter 60 seconds before that point and found three wrong clocks. One was there before: to set the clock *back* by one second moved it *forward* by 2³² ticks ([9fb933088](https://github.com/JustAWhiteBloodCell/minix/commit/9fb933088)).

### The fast path that is slower

The kernel lock lets one CPU at a time send messages. For the common hand-off, we built a path that takes the lock in shared mode, so that several CPUs can do it at the same time ([020f52cfd](https://github.com/JustAWhiteBloodCell/minix/commit/020f52cfd)). It passed most tests. It is also slower, even with one CPU:

| Call | CPUs, processes | Lock only | Fast path |
|---|---|---|---|
| `getpid` | 1, 1 | 1.15 µs | 1.22 µs |
| `lseek` | 1, 1 | 1.41 µs | 1.67–1.69 µs |
| `fstat` | 1, 1 | 4.58–4.59 µs | 4.87–5.03 µs |
| `lseek` | 4, 4 | 3.97–4.00 µs | 5.36–5.44 µs |
| `fstat` | 4, 4 | 20.2–20.7 µs | 21.7–22.2 µs |

*"Lock only" is the new lock without the fast path. Before the new lock, the last `fstat` value was 18.1 to 18.5 µs; the other values were almost the same. The host had a high load, so these measurements must be repeated.*

A part of the cause: the path refused every call to VFS, after it had already paid for the attempt. That is fixed ([77d61c5a5](https://github.com/JustAWhiteBloodCell/minix/commit/77d61c5a5)), but the path still holds the lock longer than the normal one, and we do not know why. Some checks of priority and affinity also fail with it. It stays off (`ipc_fast=1` turns it on) until it is faster and correct ([40e54c054](https://github.com/JustAWhiteBloodCell/minix/commit/40e54c054)). These values are from before the shared lock of VFS. The [design document](https://github.com/JustAWhiteBloodCell/minix/blob/master/docs/ipc-without-bkl.md) has the details.

### Memory order

One test failed in about 30 % of its runs: a reply came two times, and another reply was lost. The kernel copied a table entry with one string instruction, and such a copy does not write its bytes in order. The other CPU saw "done" before the data was there. The flags are now read first and written last ([8b36a8f29](https://github.com/JustAWhiteBloodCell/minix/commit/8b36a8f29)).

### A Git lesson

The commit with the first table did not compile the code that we tested. A partial `git add` with `--unidiff-zero` put blocks in the wrong place, and one of them made `NOTIFY` run the code of another call. The next commit repaired it from the tested build ([45a2c7edc](https://github.com/JustAWhiteBloodCell/minix/commit/45a2c7edc)).
