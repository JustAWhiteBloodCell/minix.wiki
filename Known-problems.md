# Known problems

This page is for the state of `master` on 21 December 2026.

## Do not do this

| Action | What happens |
|---|---|
| Start from a SATA (AHCI) disk | The root file system does not mount. Use virtio, IDE or NVMe. |
| Put the file of a `vnd` disk on the root file system | The system can stop. Use `/usr` or `/home`. |
| Use QEMU `-vga std` with X11 | Xorg selects its `vesa` driver, which stops the guest. Use `-vga vmware`, as the harness does. |
| Connect a node to an open network | The harness has a root shell without a password on a serial port, and the disk image has no root password. |

## Slower than it should be

* **`ipc_fast=1`:** the IPC path without the exclusive kernel lock is slower than the normal path. It is off. See [IPC and time](Enhancement-IPC-and-time).
* **Calls that go to a file system** do not get faster with more CPUs, because MFS has one thread. Four processes do only about 1.5 times the calls of one. See [Services on all CPUs](Enhancement-Services-on-all-CPUs).
* **`lseek` in one process** is 12 % slower since VFS has a shared lock.
* **Each process switch flushes the TLB.** PCID is designed, not built.

## Failures that we have seen

| Problem | How often | Cause |
|---|---|---|
| Posix test 79 fails and does not end | Sometimes with 4 CPUs | Unknown |
| `arc4random` gives the same numbers in parent and child after `fork` | About 1 of 6 `regress` runs on SMP; not when the check runs alone | Unknown |
| A boot stops while it waits for the disk | About 1 of 100 | Probably the host: a halted virtual CPU does not wake |
| VM stops at a `fork` when all memory is in use | Can be repeated | A page stays in use after VM frees it |
| `cat` ran without end | One time | Unknown |

## Not there

* UEFI boot, an installer, ZFS
* LXQt, Qt, GLib, D-Bus
* `epoll`, `eventfd`, `timerfd`
* AVX registers, thus the fast AVX code of OpenSSL
* Wireless network, external USB hubs
* Debugging of programs with threads

## No recorded test

* UFS, NVMe, USB sticks and sound on a real computer
* i915 on a computer other than one Intel NUC
* The volume controls of the sound driver
* i386 with the build cache

## Not hardened

MINIX-CS is a development system. The stack protector and `_FORTIFY_SOURCE` are off for the full system. There is a [design](https://github.com/JustAWhiteBloodCell/minix/blob/master/docs/safe-c-calls.md) to change that, but no code yet.
