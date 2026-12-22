# Devices and drivers

**Status:** partly done. The table tells where each driver was tested. "No" means that no commit or document records such a test.

| Driver | Tested in QEMU | Tested on a real computer |
|---|---|---|
| NVMe disks ([2aef1c474](https://github.com/JustAWhiteBloodCell/minix/commit/2aef1c474)) | Yes, also boot | No |
| USB 3 controller, keyboard, mouse ([ce002f04b](https://github.com/JustAWhiteBloodCell/minix/commit/ce002f04b), [3e7022fbb](https://github.com/JustAWhiteBloodCell/minix/commit/3e7022fbb)) | Yes | Yes |
| USB sticks with hot-plug ([55c305b11](https://github.com/JustAWhiteBloodCell/minix/commit/55c305b11)) | Yes | No |
| Intel I219 Ethernet ([3e7022fbb](https://github.com/JustAWhiteBloodCell/minix/commit/3e7022fbb), [03828f6d4](https://github.com/JustAWhiteBloodCell/minix/commit/03828f6d4)) | No (QEMU does not have it) | Yes |
| HD Audio ([f6b1f48a5](https://github.com/JustAWhiteBloodCell/minix/commit/f6b1f48a5), [7fcaf3b39](https://github.com/JustAWhiteBloodCell/minix/commit/7fcaf3b39)) | Yes | No |
| Virtio 1.0 disks and network ([bffb2b843](https://github.com/JustAWhiteBloodCell/minix/commit/bffb2b843), [e804808c8](https://github.com/JustAWhiteBloodCell/minix/commit/e804808c8)) | Yes | – |
| Intel graphics | Starts without a GPU | Yes, see [Graphics](Enhancement-Graphics) |

The real computer is an Intel NUC with a Skylake processor (NUC6i7KYK).

## What else

* **MSI:** interrupts as messages, for devices whose normal interrupt line does not work ([03828f6d4](https://github.com/JustAWhiteBloodCell/minix/commit/03828f6d4)).
* **A device tree:** the PCI devices and their drivers are in `/sys`, and `/dev/devctl` gives an event when a device or a driver comes or goes ([911b2f150](https://github.com/JustAWhiteBloodCell/minix/commit/911b2f150), [59769ef35](https://github.com/JustAWhiteBloodCell/minix/commit/59769ef35)).
* **USB and network boot images** for real computers ([2aef1c474](https://github.com/JustAWhiteBloodCell/minix/commit/2aef1c474), [4293f23fb](https://github.com/JustAWhiteBloodCell/minix/commit/4293f23fb)).

## Why

The first start on the NUC came to the login prompt, and then no key worked. The computer has no PS/2 controller, and MINIX had no USB driver for PCs. Virtual machines do not show such problems.

## What we saw

### An interrupt that never comes

The network of the NUC was slow and then stopped. The network controller shared an interrupt line with USB. It never used that line, so the driver ran only when the USB controller had something to say. With the USB driver stopped, the receive queue filled and stayed full. The controller needs MSI, and MINIX had none ([03828f6d4](https://github.com/JustAWhiteBloodCell/minix/commit/03828f6d4)).

Behind it was a second bug: a burst that filled the receive queue looked the same as an empty queue, and the driver waited forever.

### A driver that stopped still interrupts

After the USB driver was stopped, one key press froze the machine. The controller still sent its interrupt, and nobody answered. The driver now switches the interrupts off before it ends ([ce002f04b](https://github.com/JustAWhiteBloodCell/minix/commit/ce002f04b)).

### Stacks are small

The first NVMe driver died at the first open of the disk. It kept 10 KB of data on a stack of 8 KB ([2aef1c474](https://github.com/JustAWhiteBloodCell/minix/commit/2aef1c474)).

### Two bytes

A virtio 1.0 network card got no address. Its packet header has 12 bytes, not 10, so each packet was 2 bytes off, in both directions ([e804808c8](https://github.com/JustAWhiteBloodCell/minix/commit/e804808c8)).

### Sound uses NetBSD code

FreeBSD has a sound driver too. The userland of MINIX-CS comes from NetBSD, so the NetBSD driver and its programs need fewer changes. The driver files are not changed; a small library gives them the kernel functions that they need ([ff611def7](https://github.com/JustAWhiteBloodCell/minix/commit/ff611def7)). Programs play and record, and two programs can play at the same time. The volume control has never been tested, because the virtual sound card has none.

### Network boot needs memory two times

The network boot loader iPXE downloaded everything and then said "Requested memory not available". It keeps the files and then copies them, so it needs the size two times below 4 GB. We let it start GRUB, which loads each file directly to its place. That is slower in QEMU: 2 minutes, against 11 seconds ([5d26ae156](https://github.com/JustAWhiteBloodCell/minix/commit/5d26ae156)).

## Open

* No external USB hubs.
* No UEFI boot, and no start from SATA (AHCI) disks.
* If RS ends a driver that shares its interrupt line with the disk, the system can stop.
