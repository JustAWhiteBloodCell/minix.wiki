# Threads

**Status:** done. The open parts are at the end.

## What

A process can have more than one kernel thread. Each thread has its own slot in the kernel, its own registers, signal mask and thread-local storage. All threads share the memory, the open files, the process ID and the working directory. `libpthread` is the NetBSD library.

On this base came: C++ `std::thread`, POSIX and System V message queues, POSIX semaphores between processes, asynchronous I/O, `kqueue`, `pselect`, `sigaltstack` and guard pages for thread stacks. The design is in [docs/kernel-threads.md](https://github.com/JustAWhiteBloodCell/minix/blob/master/docs/kernel-threads.md).

## Why

MINIX 3.4 had only threads in user space. If one thread waited in `read`, all threads waited. Qt, GLib and D-Bus, thus the LXQt desktop, need real threads.

## How

In MINIX, everything that can wait has an endpoint. So a thread is a process slot that shares its page table with the first thread of the process ([3f479a58b](https://github.com/JustAWhiteBloodCell/minix/commit/3f479a58b)). The kernel needed little new code: a thread starts like a `fork` that does not copy the memory. The hard part was in the servers, which all assumed that one slot is one process.

## What we saw

### The first test told us the wrong thing

The survey for LXQt said that `__thread` worked. The test program was compiled with optimization, and the compiler had removed the access that would fail. In reality the first access crashed ([bb05ae2d7](https://github.com/JustAWhiteBloodCell/minix/commit/bb05ae2d7), [32c978545](https://github.com/JustAWhiteBloodCell/minix/commit/32c978545)).

### `pread` was not one operation

`pread` was `lseek`, `read`, `lseek`. With two threads on one file, **17712 of 35426 reads** gave data from the wrong place. The position is now a part of the request to VFS ([901d586b4](https://github.com/JustAWhiteBloodCell/minix/commit/901d586b4)).

### `fork` and `exec` with threads

* The child of `fork` could wait forever. Another thread of the parent held the lock of the dynamic linker at that moment, and the child got a copy of the lock without its owner ([a12256b0e](https://github.com/JustAWhiteBloodCell/minix/commit/a12256b0e)).
* A `fork` while another thread waited for a page of a file stopped VM, thus the system ([9e66d7daf](https://github.com/JustAWhiteBloodCell/minix/commit/9e66d7daf)).
* `exec` in a thread must happen in the first thread, because that slot *is* the process. PM first checks the program file, then ends all other threads, then takes the first thread out of any call that it waits in ([d9db5e5ac](https://github.com/JustAWhiteBloodCell/minix/commit/d9db5e5ac)).

### Flags with the same value

A process whose main thread had ended did not react to `SIGTERM`. Two features used the same bits: "stopped by job control" and "the main thread waits for the others" ([4f0c25968](https://github.com/JustAWhiteBloodCell/minix/commit/4f0c25968)). We made the same mistake two days later with a privilege flag for VFS, and found it before the commit ([8bfe13e28](https://github.com/JustAWhiteBloodCell/minix/commit/8bfe13e28)).

### Threads can stop a system through PM

At first, each wait and each wake-up of a thread was a message to PM. That was correct and simple. Then a graphics driver with many threads ran under load: about 240000 messages each second went to PM, and all other processes waited. The computer still answered `ping`, but no program ran. Threads now park and wake in the kernel ([5e8813c80](https://github.com/JustAWhiteBloodCell/minix/commit/5e8813c80)):

| | Before | After |
|---|---|---|
| Messages to PM for each graphics request | 11.5 | 0.015 |
| Time of one request, 2 CPUs | 33.4 µs | 14.6 µs |

The first version was slow for two threads on two CPUs: 19 µs for each hand-off. Now the thread that wakes moves to the CPU of the one that goes to sleep, and it takes 1.1 µs.

### An endless loop between two libraries

Xorg used all of one CPU in a graphics test. `sched_yield` in libpthread called a function of libc, but the dynamic linker connected that name to libpthread itself, and the function called itself forever. It occurred only when a program loads libpthread later, through a driver module ([30ca667af](https://github.com/JustAWhiteBloodCell/minix/commit/30ca667af)).

## Open

* A debugger cannot examine the threads of a process with `ptrace`.
* `_lwp_suspend` and `_lwp_continue` are not available.
* `dlclose` does not notice that an object still has destructors for `thread_local` data.
* There is no `epoll`, `eventfd`, `timerfd` or `signalfd`.
