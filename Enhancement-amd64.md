# amd64 port

**Status:** done. amd64 is the target of all current work. i386 still builds.

## What

The kernel, the servers, the drivers and the userland run in 64-bit mode, from the same source tree as i386. A program that compiles on i386 compiles on amd64 with no change. The system uses up to 64 GB of memory, starts on all CPUs, and runs X11. The design is in [docs/amd64.md](https://github.com/JustAWhiteBloodCell/minix/blob/master/docs/amd64.md).

## Why

MINIX 3.4 runs on 32-bit x86 and ARM. Current software, large virtual machines and Debian need 64 bits.

## How

The work had 11 stages, each with a test. A 64-bit kernel came only in stage 4:

1. Make the message size a constant of the architecture, and test that on i386 ([87a5968db](https://github.com/JustAWhiteBloodCell/minix/commit/87a5968db)). A message has 64 bytes on i386 and 128 bytes on amd64.
2. The compiler, the headers and the libraries ([4b5b9a487](https://github.com/JustAWhiteBloodCell/minix/commit/4b5b9a487), [3d1a66858](https://github.com/JustAWhiteBloodCell/minix/commit/3d1a66858)).
3. A kernel that prints its banner and runs one process ([e7c93343f](https://github.com/JustAWhiteBloodCell/minix/commit/e7c93343f)), then the page tables in VM and a shell ([25dc2fe79](https://github.com/JustAWhiteBloodCell/minix/commit/25dc2fe79)).
4. Signals, `ptrace`, core dumps, the disk image, and all test suites ([f2a9fdfc0](https://github.com/JustAWhiteBloodCell/minix/commit/f2a9fdfc0), [76191c8b3](https://github.com/JustAWhiteBloodCell/minix/commit/76191c8b3), [46158f0de](https://github.com/JustAWhiteBloodCell/minix/commit/46158f0de)).
5. Memory above 4 GB, APIC and ACPI, SMP, X11 ([ea35333e3](https://github.com/JustAWhiteBloodCell/minix/commit/ea35333e3), [a0f55ed23](https://github.com/JustAWhiteBloodCell/minix/commit/a0f55ed23), [d711df4c5](https://github.com/JustAWhiteBloodCell/minix/commit/d711df4c5), [3243b34c3](https://github.com/JustAWhiteBloodCell/minix/commit/3243b34c3)).

A 64-bit kernel cannot be loaded by a multiboot loader directly. The build converts the finished kernel to a 32-bit file with a small 32-bit start, as Linux and Xen do.

## What we saw

### Two IPC ideas that we did not build

L4 kernels send short messages in registers. We planned the same. Then we measured: a `getpid` round trip took about 2680 cycles on amd64 and 3430 on i386, and the two message copies were about 40 of those cycles. Less than 2 % was not worth a second path in each IPC stub ([74d5ca432](https://github.com/JustAWhiteBloodCell/minix/commit/74d5ca432)).

The `syscall` instruction was worth it: one kernel call takes about 260 cycles, against 400 with `int` ([e6fceaabc](https://github.com/JustAWhiteBloodCell/minix/commit/e6fceaabc)).

### Bugs that hid on i386

The port found bugs that were there for years:

* The guest clock ran **7 times too fast** with the APIC. A multiplication overflowed 32 bits ([a0f55ed23](https://github.com/JustAWhiteBloodCell/minix/commit/a0f55ed23)).
* PCI interrupts were edge triggered in APIC mode. Two devices on one line lost interrupts, and the boot stopped in the disk driver ([a0f55ed23](https://github.com/JustAWhiteBloodCell/minix/commit/a0f55ed23)).
* A read through a NULL pointer in the scheduler did no harm on i386, because the kernel maps low memory there. On amd64 it stopped the boot ([d711df4c5](https://github.com/JustAWhiteBloodCell/minix/commit/d711df4c5)).
* A process that RS started had no information about its thread-local storage. One test service crashed when it ended ([a0f55ed23](https://github.com/JustAWhiteBloodCell/minix/commit/a0f55ed23)).

### Memory above 4 GB is more than a larger page table

With 6 GB, the first problem was that the machine did not find its disk: QEMU puts device registers above 4 GB, and the PCI server ignored such addresses. The second was that VM gives out memory from the top. All driver buffers were then above 4 GB, and two drivers wrote 0 as the high half of the address. Buffers for devices now come from below 4 GB ([ea35333e3](https://github.com/JustAWhiteBloodCell/minix/commit/ea35333e3)).

### The clock on a busy host

A virtual machine that started while the host was busy measured a processor clock of **17134 MHz instead of 3295 MHz**. The kernel counted timer interrupts, and these come late when the host does not run the virtual CPU. It now asks KVM or the processor, or polls a hardware counter. The error went from 420 % to 0.0 % ([c4b369823](https://github.com/JustAWhiteBloodCell/minix/commit/c4b369823)).

### One missing bit

The kernel marked its own pages as global, so that a process switch does not remove them from the TLB. No code switched the feature on. With the bit set, a `getpid` round trip on 2 CPUs went from 1.11 to 0.90 µs ([b6423de45](https://github.com/JustAWhiteBloodCell/minix/commit/b6423de45)).

## Open

* **PCID** (tags in the TLB): each process switch flushes the TLB. The design is ready, but the development computer has an AMD processor on which KVM cannot offer PCID.
* **AVX:** the kernel saves only the SSE registers.
* **UEFI:** only BIOS boot works.
