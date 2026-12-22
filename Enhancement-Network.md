# Network

**Status:** done for the Intel gigabit controller and virtio.

## What

TCP went from 22 MB/s into the computer and 10.5 MB/s out of it to the speed of a gigabit line. All values are from an Intel NUC on a local network:

| Change | Into the NUC | Out of the NUC |
|---|---|---|
| Start | 22 MB/s | 10.5 MB/s |
| Receive window of 256 KB, send queue of 64 KB ([87ce6c02f](https://github.com/JustAWhiteBloodCell/minix/commit/87ce6c02f)) | 85 MB/s | 43 MB/s |
| *Later build, new measurement* | 29–30 MB/s | 39–42 MB/s |
| Network driver on CPU 1 ([223b64df3](https://github.com/JustAWhiteBloodCell/minix/commit/223b64df3)) | 109–116 MB/s | 39–42 MB/s |
| Send queue of 256 KB ([726fb6303](https://github.com/JustAWhiteBloodCell/minix/commit/726fb6303)) | 113 MB/s | 90–115 MB/s |

The third row is lower than the second for data into the NUC. The commits do not tell why, so do not read the table as one series.

## Why

The CPU of the NUC was almost idle, but the transfer was slow. The other side waited for permission to send: with a window of 16 KB, only 16 KB can be on the way at any time.

## What we saw

### The correct change that froze the computer

With the larger window, the NUC stopped after some hundred megabytes through SSH: no `ping`, black screen. QEMU did not show it, because its network is about ten times slower. With the change reverted, everything ran. So we reverted it ([ce1dcd1da](https://github.com/JustAWhiteBloodCell/minix/commit/ce1dcd1da)).

The real cause was in VFS. While one thread prepared a `select` call, the answer for an earlier one could arrive and find a half-finished entry. VFS stopped on an assertion, and the system with it. SSH uses `select` on a socket and on pipes together, and the faster network made the moment likely.

A test makes this happen in QEMU within 20 seconds. After the fix it did 885543 `select` calls without a failure ([d02988785](https://github.com/JustAWhiteBloodCell/minix/commit/d02988785)). Then the network change came back ([a56bd3872](https://github.com/JustAWhiteBloodCell/minix/commit/a56bd3872)), and SSH went from 19 to 38 MB/s.

### All work on one CPU

The network stack and the driver both ran on the boot CPU, while 7 CPUs were idle. A service configuration could name a CPU, but the scheduler ignored it. The number got lost in a message ([223b64df3](https://github.com/JustAWhiteBloodCell/minix/commit/223b64df3)).

The move had a side effect: the driver read its statistics each second, and on its own CPU that woke two CPUs each time. It now reads them each 10 seconds ([f6db3c5cc](https://github.com/JustAWhiteBloodCell/minix/commit/f6db3c5cc)).

### Names and defaults

* `dhcpcd` starts on each Ethernet interface at boot ([26c4c6be7](https://github.com/JustAWhiteBloodCell/minix/commit/26c4c6be7)).
* A program that asks for a very small receive buffer now gets the minimum, as on Linux, and not an error ([87ce6c02f](https://github.com/JustAWhiteBloodCell/minix/commit/87ce6c02f)).

## Open

* No wireless network. The long-term plan is a Linux virtual machine that drives the adapter.
* No packet filter.
