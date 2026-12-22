# Building

All builds go through the harness, `harness/bin/mxh`. It compiles MINIX-CS in a Podman container, so the host needs no compiler and no root access.

## What the host needs

* Linux on x86-64 with KVM (`/dev/kvm`). Without KVM, QEMU is approximately 10 times slower.
* Python 3.10 or later. The harness uses only the standard library.
* QEMU: `qemu-system-x86_64`, `qemu-system-i386` and `qemu-img`.
* Podman.
* Optional: `virtiofsd` (shared directories), `fuse3` (mounts of MINIX disks), `gdb` (captures and core files).
* For USB images: `grub-mkrescue`, `xorriso`, and the GRUB modules for BIOS.

## The usual build

```sh
git clone https://github.com/JustAWhiteBloodCell/minix.git
cd minix
export PATH=$PWD/harness/bin:$PATH

mxh build --arch amd64 --smp
```

The first build compiles the Clang cross compiler and takes approximately 30 to 60 minutes. Later builds compile only what changed.

| Option | Effect |
|---|---|
| `--arch amd64` | Builds the 64-bit port, the target of all current work. **Without this option you get i386.** |
| `--smp` | Builds the kernel and the servers for up to 8 CPUs |
| `--x11` | Also builds X11. The first time, it clones the X11 sources. |
| `--full` | Goes through all directories, also if only the kernel and the services changed |

The build writes to `.mxh/` in the checkout. Each complete build is a *snapshot* in `.mxh/builds`, and a link points to the last one: `latest-amd64-smp` for the command above. `mxh build list` shows the snapshots. Set `MXH_JOBS` for the number of jobs.

Next: [start the build in a virtual machine](Using-MINIX-CS).

## A disk image that you can keep

```sh
mxh build qcow2 --arch amd64 --smp
```

This makes `.mxh/qcow2/minix-cs-amd64-smp.qcow2`: a 13 GB disk with GRUB, a root file system of 1 GB, `/usr` with 8 GB and `/home` with 4 GB. Changes stay on the disk. Add `--x11` for X11, or `--image-only` to use the last build.

```sh
qemu-system-x86_64 -accel kvm -m 2048 -smp 2 \
    -drive file=.mxh/qcow2/minix-cs-amd64-smp.qcow2
```

It starts from a BIOS on an IDE, virtio or NVMe disk. **Do not use a SATA (AHCI) disk:** the system does not start from it yet.

![The GRUB menu of the disk image](images/boot-menu.png)

## A USB image for a real computer

Unpack the GRUB modules for BIOS once (Debian and Ubuntu package names):

```sh
apt-get download grub-pc-bin
dpkg-deb -x grub-pc-bin_*.deb .mxh/grub/root
```

Then make the image from the last build:

```sh
mxh build usb --arch amd64 --smp
```

The result is `.mxh/usb/minix-cs-amd64-smp.img`. To write it to a stick, find the name of the stick with `lsblk` first. `dd` erases the device that you give it.

```sh
dd if=.mxh/usb/minix-cs-amd64-smp.img of=/dev/sdX bs=4M conv=fsync
```

* The root file system is in memory. All changes are lost at shutdown.
* The image starts no disk driver, so it does not touch the disks of the computer.
* Set the firmware to legacy (CSM) boot and disable Secure Boot. There is no UEFI boot yet.
* If GRUB says "out of memory", make a smaller image: `--sets minix-base`.
* `--overlay DIR` copies the files of a directory into the image, for example SSH keys. Keep that directory outside the checkout.

To test a real computer again and again without touching it, see [Testing on real hardware](Testing-on-real-hardware).

## How long a build takes

The tools, the compiler results and the downloaded sources are in one cache that all worktrees of the repository share. Times for amd64 SMP with 16 jobs ([ca2aa2518](https://github.com/JustAWhiteBloodCell/minix/commit/ca2aa2518)):

| Build | Time |
|---|---|
| First build, empty cache | 42 min |
| First build of a second worktree, tools in the cache | 4 min 37 s |
| Kernel, PM, PCI and procfs changed | 1 min 9 s |
| Nothing changed, all directories | 1 min 45 s |

Builds of different worktrees wait for each other, because each build uses all CPUs. The cache was not tested with i386 builds or with amd64 builds without SMP.

## Rules that prevent trouble

* Do not change source files while a build runs.
* Do not set `MXH_STATE` to the state directory of a different checkout for a build. The build then replaces the objects of that checkout with yours.
* The harness does not see changes in files that git ignores. Use `--full` for these.

The [harness README](https://github.com/JustAWhiteBloodCell/minix/blob/master/harness/README.md) has all options, and also the network boot and CMake cross builds.
