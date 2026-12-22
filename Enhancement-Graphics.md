# Graphics

**Status:** partly done. X11 works on amd64 with the virtual graphics card of QEMU. The Intel driver works on one real computer and is **off by default**.

## What

MINIX-CS runs the Intel graphics driver of Linux (`i915`) as a user process. Nobody ported the driver itself. It runs on layers:

```
i915 driver            Linux code, from the FreeBSD drm-kmod project
DRM core               the same source
LinuxKPI               FreeBSD's Linux interface
libfbsdkpi             our library: the FreeBSD kernel interface
MINIX-CS               threads, memory objects, PCI server
```

`libfbsdkpi` gives FreeBSD drivers what they expect from a kernel: devices, locks, timers, DMA, interrupts, pages. The [UFS server](Enhancement-Files-and-disks) uses it too. The design is in [docs/device-model.md](https://github.com/JustAWhiteBloodCell/minix/blob/master/docs/device-model.md).

## Why

A graphics driver for current hardware is too large to write again. With the FreeBSD interface, more drivers can follow. And when the driver fails, only one process ends: RS starts it again.

## The way to a picture

1. The FreeBSD device tree, locks and threads in a process ([7582cf833](https://github.com/JustAWhiteBloodCell/minix/commit/7582cf833)).
2. LinuxKPI, then a small Linux driver for a test device of QEMU ([63daf251a](https://github.com/JustAWhiteBloodCell/minix/commit/63daf251a), [01ffea3e7](https://github.com/JustAWhiteBloodCell/minix/commit/01ffea3e7)).
3. Buffers that programs can map ([52af01cd6](https://github.com/JustAWhiteBloodCell/minix/commit/52af01cd6), [d1e7bb48d](https://github.com/JustAWhiteBloodCell/minix/commit/d1e7bb48d)).
4. The DRM core, tested with a driver without hardware ([69faaa8be](https://github.com/JustAWhiteBloodCell/minix/commit/69faaa8be)).
5. i915 compiled and linked ([b2f644f13](https://github.com/JustAWhiteBloodCell/minix/commit/b2f644f13)). QEMU has no Intel GPU, so from here only a real computer can tell.
6. On the NUC: 10 page flips in 331 ms at 1920×1080 and 30 Hz, which is one flip for each picture ([a0713be91](https://github.com/JustAWhiteBloodCell/minix/commit/a0713be91)). Then 100 jobs on each of two engines of the GPU, 216 and 223 µs each ([d8460273b](https://github.com/JustAWhiteBloodCell/minix/commit/d8460273b)).
7. Xorg with the Intel driver.

## What we saw with Xorg

Each fix brought Xorg one step further. All of these are in our layers or in the build, not in the Linux driver:

| Symptom | Cause |
|---|---|
| "No devices detected" | `fstat` gave the wrong device number for a cloned device ([4631cb464](https://github.com/JustAWhiteBloodCell/minix/commit/4631cb464)) |
| A symbol was missing | The acceleration code was not compiled, because MINIX once had no threads ([de9b03bc1](https://github.com/JustAWhiteBloodCell/minix/commit/de9b03bc1)) |
| Crash at address 0 | A mapping call did nothing and reported success; and the X driver sent an uninitialized field ([6c807b50e](https://github.com/JustAWhiteBloodCell/minix/commit/6c807b50e)) |
| Mapping of tiled buffers failed | The code that registers the graphics memory is in a part that we do not build ([fbb8c1576](https://github.com/JustAWhiteBloodCell/minix/commit/fbb8c1576)) |
| One CPU busy forever | `sched_yield` called itself ([30ca667af](https://github.com/JustAWhiteBloodCell/minix/commit/30ca667af)) |
| The whole computer stopped in a circle test | [Threads parked through PM](Enhancement-Threads) ([5e8813c80](https://github.com/JustAWhiteBloodCell/minix/commit/5e8813c80)) |

After the `sched_yield` fix, the X benchmark for 100×100 rectangles reached 274000 each second ([30ca667af](https://github.com/JustAWhiteBloodCell/minix/commit/30ca667af)).

## Use it

The driver starts at boot only if `/etc/rc.conf` has:

```sh
i915=YES
```

The firmware files of Intel are not in the system. The driver looks for them in `/lib/firmware/i915`.

## Open

* The X driver does not know the exact GPU of the NUC, so it uses its general code.
* There is no Mesa for this driver, thus no 3D.
* Other Intel computers are not tested.
* There is no Wayland. It needs `epoll`, input devices as in Linux, and a seat manager.
