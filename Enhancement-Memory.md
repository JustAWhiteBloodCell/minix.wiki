# Memory

**Status:** done, with limits for writable file mappings.

## What and why

| Change | Why |
|---|---|
| `mprotect`, guard pages, read-only program text ([51f8d0473](https://github.com/JustAWhiteBloodCell/minix/commit/51f8d0473)) | Thread stacks need guard pages; libraries were writable |
| Memory objects: pages that do not belong to one process ([23e7fe8f2](https://github.com/JustAWhiteBloodCell/minix/commit/23e7fe8f2)) | Shared memory, graphics buffers |
| `shm_open`, `memfd_create`, a memory file system on `/dev/shm` ([23e7fe8f2](https://github.com/JustAWhiteBloodCell/minix/commit/23e7fe8f2)) | Qt, Wayland, X11 |
| Writable shared mappings of disk files ([e3213254c](https://github.com/JustAWhiteBloodCell/minix/commit/e3213254c)) | Databases and many tools use them |
| Drivers give pages to processes and take them back ([80da2c2d0](https://github.com/JustAWhiteBloodCell/minix/commit/80da2c2d0), [b1ab014e1](https://github.com/JustAWhiteBloodCell/minix/commit/b1ab014e1)) | Graphics drivers move their buffers |
| Cache modes for mappings ([2262dffff](https://github.com/JustAWhiteBloodCell/minix/commit/2262dffff)) | Graphics memory must not go through the cache |
| A reserve of free pages for the servers | A program that uses all memory must not stop VFS |

## What we saw

### 256 mappings stopped the system

VM counted the users of a page in 8 bits. A program that mapped one page of a file 300 times made the count overflow, and VM stopped, and the system with it. For shared memory, a limit of 200 mappings avoided the overflow: the next mapping gave `SIGSEGV`. The count now has 32 bits, and the structure did not even become larger ([26cf77fde](https://github.com/JustAWhiteBloodCell/minix/commit/26cf77fde)).

### Shared memory that was not shared

`MAP_SHARED | MAP_ANON` gave the child of `fork` a copy ([23e7fe8f2](https://github.com/JustAWhiteBloodCell/minix/commit/23e7fe8f2)). `mmap` with `PROT_NONE` gave memory that you could write ([51f8d0473](https://github.com/JustAWhiteBloodCell/minix/commit/51f8d0473)).

### Files and the order of things

VM and the file system use the same pages for a mapped file. The missing part was a message: "a process wrote to this block". The file system now also gives a disk block to a page in a hole of the file. The write-back must come before the close of the file, so the queue from VM to VFS keeps its order ([e3213254c](https://github.com/JustAWhiteBloodCell/minix/commit/e3213254c)).

### Cache modes are easy to measure

A test maps the same kind of buffer in three modes ([2262dffff](https://github.com/JustAWhiteBloodCell/minix/commit/2262dffff)):

| Mode | Read | Write |
|---|---|---|
| Write-back | 67 µs | |
| Write-combining | 4038 µs | 51 µs |
| Uncached | 4246 µs | 2878 µs |

Before the change, all three were 67 µs for reads: the setting had no effect.

### Fewer calls from VM to the kernel

VM is a process, so it asks the kernel for things. On amd64 it did this much too often.

| Work | Before | After |
|---|---|---|
| Page table calls in 4000 page faults ([0c6b25ee7](https://github.com/JustAWhiteBloodCell/minix/commit/0c6b25ee7), [1bec9fad6](https://github.com/JustAWhiteBloodCell/minix/commit/1bec9fad6)) | about 4 for each fault | 371 in total |
| Time of a fault on new memory ([0c6b25ee7](https://github.com/JustAWhiteBloodCell/minix/commit/0c6b25ee7)) | 3.5 µs | 2.2 µs |
| Kernel calls to clear and copy pages, 200 × fork and exec ([06bffb2d7](https://github.com/JustAWhiteBloodCell/minix/commit/06bffb2d7)) | 7595 | 0 |
| 1000 × fork and exec ([411315ce0](https://github.com/JustAWhiteBloodCell/minix/commit/411315ce0)) | 0.49 s | 0.27 s |

VM now sees all physical memory itself, so it can clear a page without the kernel. The difficult part is a page that was just freed: the kernel on another CPU can still write to it. Freed pages wait until VM has entered the kernel again ([06bffb2d7](https://github.com/JustAWhiteBloodCell/minix/commit/06bffb2d7)).

## Open

* Only MFS supports writable shared mappings. ext2 gives `ENODEV`.
* If a file becomes shorter, its mappings keep the old pages.
* `write` from a mapping of the same file can wait for itself.
* When all memory is in use, other programs get `SIGSEGV` when they need a page. A `fork` at that moment can stop VM.
