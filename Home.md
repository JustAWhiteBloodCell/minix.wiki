# MINIX-CS

MINIX-CS is a spin of MINIX 3.4. It keeps the MINIX idea: a small kernel, with the drivers and the servers as user processes. To that it adds a 64-bit port, SMP, kernel threads, a current compiler, DTrace, UFS from FreeBSD, and drivers for current hardware.

![Xorg on MINIX-CS: a shell with lsblk, and a DTrace script that counts the messages of each process](images/x11-dtrace.png)

*MINIX-CS amd64 with 4 CPUs in QEMU. The lower window counts the messages that each process sends while `ls -lR /usr/include` runs. VFS and the file system server MFS send the most.*

## Start here

| Page | Content |
|---|---|
| [Building](Building) | What the host needs, and how to build nodes, disk images and USB images |
| [Using MINIX-CS](Using-MINIX-CS) | Start a system, log in, use X11, the network, services and disks |
| [Testing and debugging](Testing-and-debugging) | Test suites, captures of stuck systems, event traces, DTrace, core files |
| [Testing on real hardware](Testing-on-real-hardware) | Build, restart and test a real computer from a distance |

## What we changed, and what we saw

[Enhancements](Enhancements) is the list of all changes with their status. Each area has a page that tells what the change is, why we made it, and what we saw: measurements, bugs and dead ends.

* [amd64 port](Enhancement-amd64)
* [SMP and scheduling](Enhancement-SMP-and-scheduling)
* [IPC and time](Enhancement-IPC-and-time)
* [Threads](Enhancement-Threads)
* [Services on all CPUs](Enhancement-Services-on-all-CPUs)
* [Memory](Enhancement-Memory)
* [Files, disks and UFS](Enhancement-Files-and-disks)
* [Terminals and job control](Enhancement-Job-control)
* [Compiler and userland](Enhancement-Compiler-and-userland)
* [Devices and drivers](Enhancement-Devices-and-drivers)
* [Graphics](Enhancement-Graphics)
* [Network](Enhancement-Network)
* [Harness and DTrace](Enhancement-Harness-and-DTrace)

[Known problems](Known-problems) tells what does not work, what is slower, and what nobody has tested.

## Goals

* **Near goal:** the LXQt desktop. Its base (threads, C++17, shared memory, the XCB libraries) is there. Qt, GLib and D-Bus are not ported.
* **North star:** a Debian distribution on the MINIX-CS kernel and servers, Linux virtual machines that drive some devices, and ZFS.

The [roadmap](https://github.com/JustAWhiteBloodCell/minix/blob/master/docs/roadmap.md) has all work items.

## How to read the numbers

The numbers come from commit messages and from the documents in `docs/`. Links such as [4adbcfa27](https://github.com/JustAWhiteBloodCell/minix/commit/4adbcfa27) go to the commit. Most measurements ran in QEMU with KVM, on one development computer that also did other work. Compare a "before" value only with the "after" value next to it, not with a value of a different section.
