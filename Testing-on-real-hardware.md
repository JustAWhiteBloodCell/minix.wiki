
With this method, a person does not have to be at the computer. The host
builds MINIX-CS, starts the computer over the network, and tests it over
SSH. Each new build takes approximately 4 minutes from power cycle to
first test.

## What you need

* A computer with a BIOS (legacy boot) and an Ethernet card that iPXE
  supports (most Intel and Realtek cards).
* A firmware setting that starts the computer when power comes back
  ("AC power recovery", "After power failure: power on"). Many desktop
  computers and mini PCs have it.
* A smart plug that you can control from the host. We use a TP-Link
  Kasa smart plug with the `python-kasa` tool
  (`kasa --host PLUG off`, `kasa --host PLUG on`). Any plug or power
  switch with a command-line tool or an API works.
* A way to start iPXE from USB: a USB stick with `ipxe.usb`, or a
  network KVM with virtual media (for example a JetKVM). The stick or
  the KVM stays connected.
* A host on the same network, with a DHCP server on that network.

## How it works

1. The host builds MINIX-CS and makes the netboot files:
   `mxh build netboot --arch amd64 --smp --sets minix-base --overlay OVERLAY --url http://HOST:PORT/`.
   The overlay holds the public SSH key for root and the test programs
   (`harness/netboot/hwkit.sh` compiles them on the host).
2. A web server on the host gives the files (`python3 -m http.server PORT`
   in `.mxh/netboot`).
3. The host turns the plug off, waits 10 seconds, and turns it on. The
   computer starts, iPXE gets the boot script from the host, and GRUB
   loads the kernel and the RAM disk over HTTP. The root file system is
   in RAM, and the system does not use the disks of the computer
   (`disks=no`).
4. The host waits until the computer answers SSH. It finds the address
   from the MAC address of the computer (`ip neigh`).
5. The host runs the tests over SSH (`harness/netboot/hwtest.py`): the
   regression programs and the `vfsbench` timings.

`harness/netboot/hwloop.sh` does all steps with one command. Put your
settings in `~/.config/mxh/hw.env` (the comment at the top of the script
lists the variables): the URL, the MAC address, the power off and on
commands, the SSH key and the overlay. Keep that file and the key out of
the repository.

## Tips

* Some computers cannot load a large RAM disk. If GRUB stops the
  download of `mod06_memory`, use `--sets minix-base`.
* A boot option for one run: `hwloop.sh --boot-opt ipc_fast=1`.
* Keep the SSH host keys in the overlay, so that the host key of the
  computer stays the same for each build.
* If the computer does not answer, power-cycle it once more. Then look
  at its screen (a network KVM helps).

The details of each step are in `harness/README.md`, section
"Network boot" and "Tests on a real computer over the network".

## Example: an Intel NUC with a smart plug

Our test computer is an Intel NUC (NUC6i7KYK, 8 CPUs, 32 GB). Its
firmware turns it on when power comes back, and a TP-Link Kasa smart
plug gives it power. A JetKVM network KVM holds `ipxe.usb` as a virtual
USB disk and shows the screen when a boot fails.

The iPXE menu (from a QEMU virtual machine that starts the same netboot
files with `-drive file=ipxe.usb -device e1000`; the NUC shows the same
menu). After 5 seconds iPXE starts GRUB from the host:

![iPXE menu](images/real-hardware/1-ipxe-menu.png)

The GRUB menu on the NUC, seen through the JetKVM. The default entry
uses all CPUs:

![GRUB menu on the NUC](images/real-hardware/nuc-grub-menu.png)

The end of the boot (virtual machine). sshd starts, and the host can
log in:

![Boot to the login prompt](images/real-hardware/3-boot-login.png)

The output of one run on the NUC (`hwloop.sh`, master with UFS). The
computer answered SSH 218 seconds after the power came back:

```
hwloop: power cycle
hwloop: ADDRESS answers SSH after 218 s
FAIL  ipc_guest: IPC affinity moves at most one user process to the CPU of a server
FAIL  c11_libc: aligned_alloc and timespec_get (C11) are in libc
FAIL  phdrs: exec accepts a program header table after byte 512
FAIL  resolver: the DNS resolver of libc gets an answer and times out
FAIL  aio: POSIX asynchronous I/O
FAIL  devfs_newdisk: /dev lists the partitions of a disk that a running driver gets, without a lookup
FAIL  kint_window: the return from a system call takes no interrupt in kernel mode
FAIL  locale_utf8: setlocale(3) loads a UTF-8 locale in a dynamic program
regress: 80 passed, 8 failed, 40 not run
vfsbench: getpid n=1 1.43 us/call wall 0.287 s
vfsbench: getpid n=8 16.93 us/call wall 3.385 s
vfsbench: lseek n=1 1.80 us/call wall 0.359 s
vfsbench: lseek n=8 13.97 us/call wall 2.793 s
vfsbench: fstat n=1 8.70 us/call wall 1.741 s
vfsbench: fstat n=8 62.44 us/call wall 12.488 s
```

X also runs from the RAM disk. Make the image with
`--x11 --sets "minix-base xbase xetc xserver"`, and put the fonts of
`/usr/X11R7/lib/X11/fonts/misc` into the overlay: with the set `xfont`
the RAM disk (810 MB) is too large for the NUC. Then `startx` on the
console of the NUC:

![X on the NUC](images/real-hardware/nuc-x11.png)

If the RAM disk is too large for the memory of the computer below
4 GB, GRUB stops with this message:

![GRUB: out of memory](images/real-hardware/nuc-err-out-of-memory.png)

Four of the failures come from the test set-up (no disk, no DNS server,
no `vnconfig` in `minix-base`, a static program), and three occur only
in static programs.
