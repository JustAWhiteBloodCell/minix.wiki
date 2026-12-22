# Harness and DTrace

**Status:** the harness is done. DTrace has two providers.

## The harness

### What

`mxh` builds MINIX-CS, runs it in up to 16 virtual machines, tests it, and saves the state of a machine that hangs. It is Python without other packages, and needs no root access. [Testing and debugging](Testing-and-debugging) tells how to use it.

### Why

An operating system that hangs gives no error message. Without a fast way to run, stop and look, each bug costs hours. The harness was the first commit series of the project, and all numbers in this wiki depend on it.

### What we saw

* **One of three boots hung** before any other work. The idle loop enables interrupts and halts. KVM can deliver the interrupt with the address of the halt instruction, and the kernel then halted again with interrupts off. After the fix, 56 of 56 boots worked ([50888fb6d](https://github.com/JustAWhiteBloodCell/minix/commit/50888fb6d)).
* **Lost characters.** The serial port of QEMU has no flow control. A slow reader got 57481 of 64512 bytes. The driver now stops the interrupts of the port when its buffer is full ([a7d6b32fc](https://github.com/JustAWhiteBloodCell/minix/commit/a7d6b32fc)).
* **Tests in parallel.** `mxh check` did 5379 seconds of tests in 1221 seconds, on 6 virtual machines ([1076cc643](https://github.com/JustAWhiteBloodCell/minix/commit/1076cc643)).
* **The trace of all CPUs** came next, because a debugger shows where the CPUs are, but not how they got there ([8d69d25d4](https://github.com/JustAWhiteBloodCell/minix/commit/8d69d25d4)).
* **Builds.** A second worktree needed the full 42 minutes again, mostly for the compiler. With a shared cache it takes 4 min 37 s ([ca2aa2518](https://github.com/JustAWhiteBloodCell/minix/commit/ca2aa2518)).

### How a capture works

The harness saves the complete memory of the virtual machine. It then walks the page tables of a MINIX process in that memory and writes a core file for it, so GDB can show the variables of VFS or the kernel ([89a8d470a](https://github.com/JustAWhiteBloodCell/minix/commit/89a8d470a)). `mxh revive` starts the saved machine again. In one case that alone was the answer: the frozen machine continued, so its own state was correct.

## DTrace

### What

`dtrace` from NetBSD, with its D language, runs on amd64 and i386 ([4eeda454b](https://github.com/JustAWhiteBloodCell/minix/commit/4eeda454b)). The providers:

* `ipc`: each message and each kernel call. In MINIX a system call is a message, so this takes the place of the `syscall` provider.
* `profile`: samples of what each CPU does.

![A D script counts the messages of each process](images/x11-dtrace.png)

### How

In other systems, the small programs of DTrace run in the kernel. In MINIX-CS the kernel only writes a record, about 150 lines of code, and a driver runs the D program later. The kernel stays small, and a probe that is off costs one test. The price: a D program cannot stop a process at the moment of the event, and each active probe writes a record, also if the D program ignores it. The design is in [docs/dtrace.md](https://github.com/JustAWhiteBloodCell/minix/blob/master/docs/dtrace.md).

### What we saw

* `stack()` was empty at first, because the action runs after the event. The kernel now writes the stacks into the record, but only when a program asks for them ([2eac75f41](https://github.com/JustAWhiteBloodCell/minix/commit/2eac75f41)).
* DTrace found the reason for slow `stat` calls: 4456 of 6236 samples of one CPU were in a single wait loop of VFS ([c54c8ab67](https://github.com/JustAWhiteBloodCell/minix/commit/c54c8ab67)).
* Some of our tests now count kernel calls with DTrace. A change that makes VM call the kernel more often fails a test.

### Open

There are no probes for functions (`fbt`), user programs (`pid`), the scheduler (`sched`) or fixed points in the servers (`sdt`). `dtrace -c` and the variable `curpsinfo` do not work.
