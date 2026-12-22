# SMP and scheduling

**Status:** done, with one big kernel lock. Up to 8 CPUs.

## What

* The kernel runs on all CPUs, on i386 ([ac81cc69d](https://github.com/JustAWhiteBloodCell/minix/commit/ac81cc69d)) and amd64 ([d711df4c5](https://github.com/JustAWhiteBloodCell/minix/commit/d711df4c5)).
* A process that calls a server moves to the CPU of the server, if that CPU is free (*IPC affinity*).
* The scheduler puts busy processes on idle CPUs.
* An idle CPU looks for work for 50 µs before it halts, and an idle system takes no clock ticks.
* On 4 or more CPUs, PM, MFS and PFS each get a CPU of their own.

## Why

Each system call in MINIX is a message to another process. If that process is on another CPU, the call must wake that CPU, and the reply must wake the first one. The first SMP kernel was correct, but slower than one CPU for much of the work. Most of this page is the way out of that.

## What we saw

### One register read made everything slow

The first performance problem was not in SMP. `getpid` took 5.8 µs with the local APIC and 0.9 µs without it. The kernel read the timer register on each return to user mode, and in a virtual machine each such read is a trap to the host.

A flag for each CPU replaced the read. Results on amd64 with 2 CPUs ([4adbcfa27](https://github.com/JustAWhiteBloodCell/minix/commit/4adbcfa27)):

| Benchmark | Before | After |
|---|---|---|
| 500 × fork and exec | 2.830 s | 1.204 s |
| 1000 × create and delete a file | 1.040 s | 0.628 s |
| Write 64 MB | 2.697 s | 0.596 s |
| Read 64 MB | 1.425 s | 0.270 s |
| Compile a small program | 0.649 s | 0.122 s |

*Smallest of 3 runs. The host had other load.*

### Calls between CPUs

Each step removed traps from a call to a server on another CPU:

| Step | Result |
|---|---|
| x2APIC mode ([980d0ba77](https://github.com/JustAWhiteBloodCell/minix/commit/980d0ba77)) | `getpid` with 2 CPUs: 25 → 13.5 µs |
| The caller moves to the CPU of the server ([c576ddc28](https://github.com/JustAWhiteBloodCell/minix/commit/c576ddc28)) | 12 traps → 0 for each call; the complete test run: 351 → 85 s |
| An idle CPU polls before it halts ([a9686bbbe](https://github.com/JustAWhiteBloodCell/minix/commit/a9686bbbe)) | 0.79 → 0.01 halts for each call |
| A poll that finds work does not touch the timer ([0b8c07b81](https://github.com/JustAWhiteBloodCell/minix/commit/0b8c07b81)) | `getpid` to another CPU: 7.1 → 1.9 µs; `stat`: 93 → 21 µs |

### Affinity was too strong

After that, a compile with 4 jobs took 4 times as long as with 1 job. Affinity moved *every* process that made system calls to the boot CPU. The kernel only looked for processes that ran there at that moment, and did not see the ones that waited. Now each CPU takes at most one such guest ([1c0109c76](https://github.com/JustAWhiteBloodCell/minix/commit/1c0109c76)).

### The big kernel lock

Four processes that call `getpid` on 4 CPUs waited for the lock longer than they held it. The trace showed why: the kernel sent interrupts to other CPUs and set timers *while it held the lock*, and each of these is a trap to the host. We moved them after the release. A call on 4 CPUs cost 7.7 times a call on 1 CPU before, and 1.8 to 2.0 times after ([434d8c701](https://github.com/JustAWhiteBloodCell/minix/commit/434d8c701)).

### Tickless idle also repaired the clock

An idle system took a clock interrupt 60 times each second, and its time was 1.5 % slow, because each tick came a little late and the kernel counted interrupts. The kernel now counts time with the TSC. The rate went from 0.9848 to 1.0003 of the host time, and the wakeups from 59.5 to 29.8 each second ([3f2a6653f](https://github.com/JustAWhiteBloodCell/minix/commit/3f2a6653f)). Most of the rest was one daemon that read a file 20 times each second. It now waits for events ([59769ef35](https://github.com/JustAWhiteBloodCell/minix/commit/59769ef35)).

### Services on their own CPUs

32 compiles with 4 jobs on 4 CPUs take 0.94 s with PM, MFS and PFS on their own CPUs, against 1.07 s. On 2 CPUs there was no gain, so there it is off ([4564b4c68](https://github.com/JustAWhiteBloodCell/minix/commit/4564b4c68)).

### Bugs that only SMP shows

* **A stopped process that ran.** The debugger stopped a process, but the other CPU continued to run it. When the process ended, the kernel freed page tables that a CPU still used, and the machine reset ([d711df4c5](https://github.com/JustAWhiteBloodCell/minix/commit/d711df4c5)).
* **A thread that wrote into the child of `fork`.** The CPU of another thread kept its old TLB entry and could write to pages that were already shared with the child. It failed in 12 of 20 test rounds on amd64 ([d711df4c5](https://github.com/JustAWhiteBloodCell/minix/commit/d711df4c5)).
* **One boot in 36 failed.** Two clocks were the cause: the kernel put one clock in its messages, and RS compared it with another. The difference was one tick, but as an unsigned number it was very large, so RS stopped a healthy service ([1fc1a95cf](https://github.com/JustAWhiteBloodCell/minix/commit/1fc1a95cf)).
* **A process in the wrong queue.** The scheduler looked at a process, released the lock for a moment, and then moved it. In between, it became ready on the old CPU ([09db17187](https://github.com/JustAWhiteBloodCell/minix/commit/09db17187)).

## Open

* A parallel compile still does not get faster with more CPUs in proportion: VM, MFS and PM have one thread each. See [Services on all CPUs](Enhancement-Services-on-all-CPUs).
* With 4 CPUs, one part of posix test 79 can fail and then not end. The cause is not known.
* In about 1 of 100 boots, a halted virtual CPU did not wake for an interrupt. The saved state of the guest is correct, and the machine continues when it is loaded again, so we suspect the host.
