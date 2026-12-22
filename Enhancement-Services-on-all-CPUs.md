# Services on all CPUs

**Status:** partly done. Drivers of the FreeBSD shim, UFS and VFS have threads on all CPUs. In VFS, the calls on files run at the same time; pipes, sockets, devices and changes of names still run one at a time. PM, VM and MFS have one thread.

## What

* A system service can have threads ([5b3f5e837](https://github.com/JustAWhiteBloodCell/minix/commit/5b3f5e837)).
* The threads of a service form a *receive pool*. The kernel gives a request to a thread on the CPU of the caller, and that thread does the work and replies ([c1b993477](https://github.com/JustAWhiteBloodCell/minix/commit/c1b993477)).
* The workers of VFS are such threads ([8bfe13e28](https://github.com/JustAWhiteBloodCell/minix/commit/8bfe13e28), [679296b32](https://github.com/JustAWhiteBloodCell/minix/commit/679296b32)).

## Why

The rule of the project: a server is not tied to a CPU. A system call must run the code of the server on the CPU of the caller. A server with one thread does the work of all CPUs in one queue.

Before the pool, a driver with threads was no better. The first thread received each request, gave it to a worker, and sent the reply, because a caller accepts a reply only from the endpoint that it called. That is two hand-offs for each request.

## What we saw

### Graphics requests

One small request to a test graphics driver in QEMU:

| Step | Time |
|---|---|
| Threads that park through PM | 33.4 µs |
| Threads that park in the kernel ([5e8813c80](https://github.com/JustAWhiteBloodCell/minix/commit/5e8813c80)) | 14.6 µs |
| The pool threads receive and reply ([5569ff06a](https://github.com/JustAWhiteBloodCell/minix/commit/5569ff06a)) | 5.7–10.8 µs |
| The caller moves to the CPU of its pool thread ([43eaf441a](https://github.com/JustAWhiteBloodCell/minix/commit/43eaf441a)) | 4.7–4.8 µs |

VFS then still sent all requests from its own CPU, so the driver did all work there. VFS now tells the kernel for which process it works. The part of the requests that ran on the CPU of the client went from 647 to 1967 of 2000. Three clients with work in the driver took 0.71 s, not 1.29 s ([78b8c0037](https://github.com/JustAWhiteBloodCell/minix/commit/78b8c0037)).

### VFS, first step: threads with one lock

50000 calls for each process, on 4 CPUs:

| Call | One VFS process | VFS with threads |
|---|---|---|
| `lseek`, 4 processes | 0.717 s | 0.199 s |
| `fstat`, 1 process | 0.188 s | 0.210 s |
| `fstat`, 2 processes | 0.433 s | **0.800 s** |
| `fstat`, 4 processes | 1.031 s | 1.090 s |

A call that only VFS does is faster. A call that also needs MFS is **not** faster, and with two processes it was slower: MFS has one thread, and now more calls cross to its CPU. With threads, creating and deleting files took 11 % longer in the benchmarks, and a small compile 9 % longer; `fork` and `exec` took 9 % less ([8bfe13e28](https://github.com/JustAWhiteBloodCell/minix/commit/8bfe13e28)).

### VFS, second step: a shared lock

The lock of VFS now has two modes. `read`, `write`, `lseek`, `close`, `fstat`, `stat`, `access` and `open` of an existing file take it in shared mode and run at the same time. Everything else takes it alone ([2da8109d9](https://github.com/JustAWhiteBloodCell/minix/commit/2da8109d9), [806311620](https://github.com/JustAWhiteBloodCell/minix/commit/806311620)). VFS also asks a file system with one call, not with a message and a separate reply.

Time of one call in µs, 4 CPUs, against VFS with only the exclusive mode:

| Call | 1 process, before | 1 process, after | 4 processes, before | 4 processes, after |
|---|---|---|---|---|
| `stat` | 11.1 | 8.4 | 43.1 | 23.5 |
| `open` and `close` | 8.3 | 6.9 | 37.1 | 20.4 |
| `read` | 6.1 | 4.7 | 20.1 | 13.2 |
| `fstat` | 5.9 | 4.7 | 19.5 | 13.0 |
| `lseek` | 1.42 | **1.59** | 4.4 | **4.5** |

`lseek` got slower: it never goes to a file system, so it pays for the shared mode and gains nothing. And 4 processes do only 1.4 to 1.5 times the calls of one. The cause is not known; the big kernel lock is a possible one.

### The bugs of a parallel VFS

This was the most difficult work of the project. Each fix showed the next problem:

1. **A lock that never became free.** A thread waited for a lock on the same CPU as its owner, and the kernel did not switch between threads of the same priority. The lock is now a ticket lock whose waiters go to sleep ([679296b32](https://github.com/JustAWhiteBloodCell/minix/commit/679296b32)).
2. **Two objects for one file.** Two threads opened the same named pipe, and the reader and the writer got different pipes. This bug was there before ([679296b32](https://github.com/JustAWhiteBloodCell/minix/commit/679296b32)).
3. **Messages out of order.** Two threads received two messages, and the later one was handled first. In a test, `poll` said "ready" **1899 of 4000 times** when there was nothing to read. To a user it looked like this: Ctrl+C did not work after some boots. The kernel now numbers the messages ([3be5661a7](https://github.com/JustAWhiteBloodCell/minix/commit/3be5661a7)).
4. **The order made it slow.** In some boots, `stat` in 4 processes took 20 to 40 times as long as in one. The threads waited for their turn in a loop, on the CPU that the thread before them needed ([c54c8ab67](https://github.com/JustAWhiteBloodCell/minix/commit/c54c8ab67)).
5. **A race that needs a loaded host.** A turn came at the same moment as the end of the wait, and VFS stopped ([10c945272](https://github.com/JustAWhiteBloodCell/minix/commit/10c945272)).
6. **A fix that broke pipes.** A change for sockets marked files as closed too early, and a writer no longer learned that the reader was gone ([8c0a9d2c7](https://github.com/JustAWhiteBloodCell/minix/commit/8c0a9d2c7), [efcf01938](https://github.com/JustAWhiteBloodCell/minix/commit/efcf01938)).

7. **Lost data with `O_APPEND`.** While VFS looked up a file, another process could open, change and close it. VFS then had an old size, and the next append went to the wrong place. A test showed it, and VFS now asks for the size again in this case ([806311620](https://github.com/JustAWhiteBloodCell/minix/commit/806311620)).
8. **A request that looked like a reply.** A file system called VFS while a thread of VFS waited for its answer. The kernel gave the call to that thread as the answer ([37587ce72](https://github.com/JustAWhiteBloodCell/minix/commit/37587ce72)).
9. **Three old panics.** A test that stops the socket driver under load found three ways to stop VFS. All were there before the shared lock ([7fc23b6d8](https://github.com/JustAWhiteBloodCell/minix/commit/7fc23b6d8), [85e6700a1](https://github.com/JustAWhiteBloodCell/minix/commit/85e6700a1)).

### Why a parallel compile is not faster

This was measured before the shared lock of VFS. 8 compiles took 0.27 s with 1 job, and 32 compiles took 1.12 s with 4 jobs: no gain. The trace showed the boot CPU busy all the time and the other CPUs 80 % idle, because VM, MFS and PM ran there. A compile makes about 2000 page faults, and each is a message to VM.

What helped until now: cheaper page faults (3.5 → 2.2 µs, [0c6b25ee7](https://github.com/JustAWhiteBloodCell/minix/commit/0c6b25ee7)), idle CPUs that poll, and [CPUs for PM and MFS](Enhancement-SMP-and-scheduling). The next steps are the calls that change names in VFS, and threads in VM. See [docs/service-threads.md](https://github.com/JustAWhiteBloodCell/minix/blob/master/docs/service-threads.md) and [docs/lock-removal.md](https://github.com/JustAWhiteBloodCell/minix/blob/master/docs/lock-removal.md).

## Limits

RS can replace a running service with a new version (*live update*). It cannot do this for a service with threads. It restarts such a service.
