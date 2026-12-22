# Using MINIX-CS

There are two ways to run MINIX-CS on your computer. A **node** is a virtual machine that the harness manages: best for tests and development. The **disk image** is a normal virtual disk that you keep: best to try the system. [Building](Building) tells how to make both.

## Nodes

```sh
mxh up --build latest-amd64-smp node2      # create and start
mxh exec node2 -- uname -a                 # run a command as root
mxh console node2                          # log in; Ctrl-] disconnects
mxh push node2 hello.c /root               # copy to the node
mxh pull node2 /root/a.out /tmp            # copy from the node
mxh screenshot node2 screen.png
mxh status
mxh down node2                             # stop, keep the disk
mxh destroy node2                          # stop and delete the disk
```

The names are `node1` to `node16`. `mxh check` uses the nodes from `node4`, so use `node1` to `node3` for your own work.

A node keeps the build that it was created with. To use a new build:

```sh
mxh destroy node2
mxh up --build latest-amd64-smp node2
```

| Option of `mxh up` | Effect |
|---|---|
| `--cpus N` | Number of CPUs (default 2 for SMP builds) |
| `--memory MB` | Memory (default 1024) |
| `--gui` | Shows the screen in a window |
| `--share DIR` | Mounts a host directory on `/mnt/host` |
| `--root-bus nvme` | Puts the system disk on an NVMe controller |
| `--boot-opt NAME=VALUE` | Gives a boot option to the kernel |

> **Warning:** nodes are for development. The harness gets a root shell without a password through a serial port, and a guest can change all files in a shared directory.

## The disk image

Start `minix-cs-amd64-smp.qcow2` in QEMU or import it into libvirt:

```sh
virt-install --name minix-cs --memory 2048 --vcpus 2 --osinfo generic \
    --disk minix-cs-amd64-smp.qcow2,bus=virtio --import
```

Log in as `root` on the console. There is no password, so set one with `passwd` before you put the system on a network.

![The boot: the MINIX services start first, then OpenRC starts the daemons](images/boot-console.png)

## Services

There are two kinds of services:

* **Drivers and servers** belong to RS, the reincarnation server. Control them with `minix-service`, for example `minix-service down xhci`.
* **Daemons** belong to OpenRC. Use `rc-status`, `rc-service sshd restart` and `rc-update add NAME default`. The scripts are in `/etc/init.d` and the settings in `/etc/conf.d`.

Put your own start commands in `/etc/local.d/NAME.start`. MINIX-CS does not read `/etc/rc.local`.

## Network

At boot, `dhcpcd` gets an address for each Ethernet interface. `curl` with the Mozilla certificates, `ssh`, `scp` and `sftp` are in the base system, and `sshd` starts at boot. To log in with a key:

```sh
mxh push node2 ~/.ssh/id_ed25519.pub /root
mxh exec node2 -- 'mkdir -p /root/.ssh && cat /root/id_ed25519.pub >> /root/.ssh/authorized_keys && chmod 700 /root/.ssh && chmod 600 /root/.ssh/authorized_keys'
mxh ssh node2
```

## X11

Build with `--x11`, start the node, and run `startx`. The screen is 800x600. `mxh up --gui` shows it, and `mxh screenshot` saves it. There is no `xorg.conf`. The session is `twm` with `xterm` and the classic X programs. LXQt does not run yet.

On a computer with Intel graphics there is also an `i915` driver. It is off by default. See [Graphics](Enhancement-Graphics).

## Programming

`clang` 13 is in the image and compiles C++17:

```sh
clang++ -std=c++17 -pthread hello.cc -o hello
```

`bash`, `sh` and `ksh` have full job control. For projects with CMake, use the cross build with the toolchain file `minix/cmake/minix-amd64.cmake`.

## Disks

`lsblk` lists the disks, with the options of the Linux command:

![lsblk and df on the disk image](images/shell-lsblk.png)

The disks have FreeBSD names:

| Disk | Name | First slice |
|---|---|---|
| virtio | `vtbd0` | `vtbd0s1` |
| SATA or IDE | `ada0` | `ada0s1` |
| NVMe | `nda0` | `nda0s1` |
| USB stick | `da0` | `da0s1` |

The links in `/dev/minix` (`c0d0p0` and so on) do not depend on the driver. The file system table of the disk images uses them.

### Make a UFS file system

UFS1 and UFS2 come from FreeBSD, with their programs. `newfs` erases the partition.

```sh
newfs /dev/vtbd1s1
mount -t ufs /dev/vtbd1s1 /mnt
umount /mnt
fsck_ffs /dev/vtbd1s1
```

To try it without a second disk, use a file as a disk. Put the file on `/usr` or `/home`, **not on the root file system**: a file disk on the root file system can stop the computer (see [Known problems](Known-problems)).

```sh
dd if=/dev/zero of=/usr/tmp/ufs.img bs=1m count=64
vndconfig -c vnd0 /usr/tmp/ufs.img
newfs /dev/vnd0
mount -t ufs /dev/vnd0 /mnt
umount /mnt
vndconfig -u vnd0
```

If the computer stopped before the unmount, UFS refuses to mount for writing. Run `fsck_ffs` first.

## Boot options

Give these with `mxh up --boot-opt NAME=VALUE`, or edit the GRUB entry.

| Option | Effect |
|---|---|
| `no_ipc_affinity=1` | A process stays on its CPU when it calls a server |
| `idle_poll_us=N` | How long an idle CPU looks for work before it halts (default 50; 0 halts at once) |
| `svc_cpu=pm=1,mfs=2` | The CPUs of the services with one thread |
| `hz=N` | Clock ticks for each second (default 1000) |
| `no_tickless=1` | A clock interrupt at each tick, also when idle |
| `no_x2apic=1` | The older mode of the interrupt controller |
| `watchdog=1` | The NMI watchdog |
| `ipc_fast=1` | An experimental IPC path. **It is slower**, see [IPC and time](Enhancement-IPC-and-time) |
| `disks=no` | No disk driver at boot |
