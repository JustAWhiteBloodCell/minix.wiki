# Files, disks and UFS

**Status:** done, with the limits at the end.

## What and why

| Change | Why |
|---|---|
| UFS1 and UFS2 from FreeBSD 15.2, with `newfs`, `fsck_ffs`, `tunefs`, `dumpfs`, `growfs` ([03d2d941d](https://github.com/JustAWhiteBloodCell/minix/commit/03d2d941d)) | A file system for real disks, with good repair tools; a step to ZFS |
| devfs on `/dev`, with FreeBSD names ([cfbb303f7](https://github.com/JustAWhiteBloodCell/minix/commit/cfbb303f7), [bb5409e77](https://github.com/JustAWhiteBloodCell/minix/commit/bb5409e77)) | `/dev` had about 550 nodes, most for devices that do not exist |
| `lsblk` ([82b1c59bb](https://github.com/JustAWhiteBloodCell/minix/commit/82b1c59bb)) | See the disks, partitions and mounts |
| virtiofs ([291895d65](https://github.com/JustAWhiteBloodCell/minix/commit/291895d65), [eeb964e37](https://github.com/JustAWhiteBloodCell/minix/commit/eeb964e37)) | Share a directory with the host |
| `openat` and the other `*at` calls ([c20e70269](https://github.com/JustAWhiteBloodCell/minix/commit/c20e70269)) | OpenRC and most current programs |
| `/dev/fd`, limits for open files, `O_RDWR` for named pipes ([14ff14c86](https://github.com/JustAWhiteBloodCell/minix/commit/14ff14c86), [7a910bb3b](https://github.com/JustAWhiteBloodCell/minix/commit/7a910bb3b), [bfbb39068](https://github.com/JustAWhiteBloodCell/minix/commit/bfbb39068)) | Gaps that the bash tests showed |

## UFS

The FreeBSD code is not changed. A library, `libfbsdvfs`, gives it the parts of the FreeBSD kernel that it needs: vnodes, the buffer cache, and a disk queue. The service has a [receive pool](Enhancement-Services-on-all-CPUs), so requests for different files run at the same time. See [docs/ufs.md](https://github.com/JustAWhiteBloodCell/minix/blob/master/docs/ufs.md).

UFS found a kernel bug at its first request: a reply from a pool thread had the wrong sender, and VFS stopped. Only VFS had used that call before, and VFS never needed the correct answer ([03d2d941d](https://github.com/JustAWhiteBloodCell/minix/commit/03d2d941d)).

The tests run in virtual machines: the programs, UFS1 and UFS2, and 8 processes at the same time. After each unmount, `fsck_ffs` must find no error. When UFS came in, the `ufs`, `threads`, `dtrace` and `bash` suites passed; the runs of `regress`, `apic`, `fbsdkpi` and `posix` were not complete. **No test on a real disk is recorded.**

`newfs` makes file systems with *soft updates* switched on. The MINIX-CS server accepts them, but writes metadata in the safe and slower way.

## devfs

A node in `/dev` now exists only while a driver serves it. The names are those of FreeBSD (`vtbd0s1`, not `c0d0p0`), and `/dev/minix` has links with the MINIX names that do not depend on the driver. One disk image thus starts from virtio and NVMe.

This turned a small habit into a problem: drivers were started with the name of their node, but the node now comes *after* the driver. A restart of the network service failed for that reason. The boot scripts now use numbers.

## virtiofs

Speed for 64 MB in QEMU, from the harness README:

| | virtiofs | virtio disk | IDE disk |
|---|---|---|---|
| Read | 0.09 s | 0.33 s | 10.0 s |
| Write and sync | 0.14 s | 0.45 s | **270 s** |

The IDE column is why the virtual machines use virtio disks ([62fea120d](https://github.com/JustAWhiteBloodCell/minix/commit/62fea120d)).

## A disk full of copies

After OpenRC came in, the root file system was 93 % full. The program that makes the image did not know hard links: one OpenRC program with many names became many files. Hard links in the image gave back 15 MB on `/` and 50 MB on `/usr` ([edbe1c27e](https://github.com/JustAWhiteBloodCell/minix/commit/edbe1c27e)).

## Open

* UFS has no soft updates, journals, snapshots, quotas or ACLs, and the system cannot start from UFS.
* The system does not start from a SATA (AHCI) disk.
* A file disk (`vnd`) whose file is on the *root* file system can stop the system: the two wait for each other. Put the file on `/usr` or `/home`.
* `lsblk` does not show new partitions until something looks up their names, for example `ls /dev/vnd0s1`.
