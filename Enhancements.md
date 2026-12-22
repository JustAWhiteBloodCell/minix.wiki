# Enhancements

This page lists what MINIX-CS adds to MINIX 3.4. The work started on 13 December 2026, on top of the last MINIX commit of November 2018. Up to 21 December 2026 it is about 345 commits.

**Status:** *done* means that it is on `master` and works as the page describes. *Partly* means that it works, with the limits in the last column.

| Area | What | Status | Limits |
|---|---|---|---|
| [amd64](Enhancement-amd64) | 64-bit kernel, servers and userland; up to 64 GB of memory | Done | No PCID, no AVX, no UEFI |
| [SMP](Enhancement-SMP-and-scheduling) | Up to 8 CPUs on i386 and amd64, x2APIC, tickless idle, load balance | Done | One big kernel lock; a rare failure with 4 CPUs |
| [IPC](Enhancement-IPC-and-time) | Reply and receive in one call, priority donation, time page, 1000 Hz | Done | |
| [IPC](Enhancement-IPC-and-time) | IPC without the big kernel lock | Off by default | **Slower** than the normal path; cause unknown |
| [Threads](Enhancement-Threads) | Kernel threads, NetBSD libpthread, TLS, AIO, kqueue, message queues, semaphores | Done | No debugger for threads; no `epoll` |
| [Services](Enhancement-Services-on-all-CPUs) | Threads in drivers and in VFS, on all CPUs | Partly | VFS: calls on files are parallel, the others not; PM, VM and MFS have one thread |
| [Memory](Enhancement-Memory) | `mprotect`, shared memory, writable shared file mappings, cache modes for devices | Done | Shared file mappings that you can write: MFS only |
| [Files and disks](Enhancement-Files-and-disks) | devfs, `lsblk`, UFS from FreeBSD, virtiofs, `*at` calls | Done | UFS is new, not tested on a real disk; no soft updates, no boot |
| [Job control](Enhancement-Job-control) | Process groups, Ctrl+C, Ctrl+Z, `bg`, `fg` | Done | |
| [Userland](Enhancement-Compiler-and-userland) | Clang 13, C++17, bash 5.2, OpenSSL 3.5, curl, OpenSSH, OpenRC | Done | clang modules for live update not ported |
| [Drivers](Enhancement-Devices-and-drivers) | NVMe, USB 3, MSI, HD Audio, device tree | Partly | Sound and USB disks tested only in QEMU |
| [Graphics](Enhancement-Graphics) | A shim that runs FreeBSD and Linux drivers; Intel i915; X11 on amd64 | Partly | i915 is off by default; tested on one computer |
| [Network](Enhancement-Network) | Gigabit line rate into the computer, modern virtio-net | Done | |
| [Harness](Enhancement-Harness-and-DTrace) | Virtual machines, tests, captures, traces, build cache | Done | |
| [DTrace](Enhancement-Harness-and-DTrace) | `ipc` and `profile` providers, stacks | Partly | No `fbt`, `pid`, `sched` or `sdt` |

## Designs without code

These documents are on `master`, but the code is not there or not complete:

* [Safe C library calls](https://github.com/JustAWhiteBloodCell/minix/blob/master/docs/safe-c-calls.md): replace `strcpy`, `strcat` and `sprintf`, and turn on the stack protector. No call is changed yet.
* [Removal of locks](https://github.com/JustAWhiteBloodCell/minix/blob/master/docs/lock-removal.md): 14 steps to a kernel and servers without global locks. The first steps are done.
* [Packages and updates](https://github.com/JustAWhiteBloodCell/minix/blob/master/docs/packaging.md): first the NetBSD sets and pkgsrc, then the Debian tools.
* [DRM](https://github.com/JustAWhiteBloodCell/minix/blob/master/docs/drm.md): a driver for the virtual GPU of QEMU, for Wayland and 3D.

## Lessons that apply to all areas

* **Measure before you build.** Three planned features were not built, because a measurement showed no gain: messages in registers, a direct process switch, and worker threads in PM.
* **In a virtual machine, a VM exit is the cost to look for.** One read of a timer register on each return to user mode made system calls 6 times slower.
* **More CPUs show old bugs.** Most of the bugs that we found with SMP and threads were in the code before our change. The change only made them probable.
* **A revert is a good first step, not an answer.** We reverted a network change because a computer froze. The change was correct; it exposed a bug in VFS.
