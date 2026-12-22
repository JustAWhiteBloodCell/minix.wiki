# Terminals and job control

**Status:** done.

## What

Ctrl+C, Ctrl+Z, `jobs`, `bg` and `fg` work in `sh`, `ksh` and `bash`. A background job that reads from the terminal stops (`SIGTTIN`), and so does one that changes the terminal settings (`SIGTTOU`).

## Why

Ctrl+C did nothing in `ksh`. It looked like a problem of the keyboard. The cause was larger: MINIX had no process groups inside a session. `setpgid` was the same as `setsid`, so each job got a session of its own and lost its terminal.

## How

1. PM keeps the session and the group of each process, and the terminal drivers keep the foreground group ([ca1c0ec47](https://github.com/JustAWhiteBloodCell/minix/commit/ca1c0ec47)).
2. `SIGSTOP`, `SIGTSTP`, `SIGTTIN` and `SIGTTOU` stop a process. Before, they **ended** it ([4a5531aca](https://github.com/JustAWhiteBloodCell/minix/commit/4a5531aca)).
3. The NetBSD job control code in `sh` could be switched on without a change ([391a64226](https://github.com/JustAWhiteBloodCell/minix/commit/391a64226)).
4. The terminal asks PM if a process may read ([5d1bcfc9f](https://github.com/JustAWhiteBloodCell/minix/commit/5d1bcfc9f)) or change the settings ([5270fa692](https://github.com/JustAWhiteBloodCell/minix/commit/5270fa692)).

## What we saw

* **Some boots failed during this work,** about 1 of 36. The problem was there before. The cause was a [clock bug](Enhancement-SMP-and-scheduling), not job control ([1fc1a95cf](https://github.com/JustAWhiteBloodCell/minix/commit/1fc1a95cf)).
* **A stopped job that continued too early.** `bg` continues a job. The terminal must then check its read again, because the job is still in the background ([5d5ad3caa](https://github.com/JustAWhiteBloodCell/minix/commit/5d5ad3caa)).
* **SSH lost the last output.** When a program ended, the terminal threw away the text that nobody had read yet. `ssh -t host command` showed nothing. Now the last text stays until it is read ([1bd33705e](https://github.com/JustAWhiteBloodCell/minix/commit/1bd33705e)).
* **Ctrl+C failed again three days later,** on about one of three boots. This time the cause was the order of messages in the [parallel VFS](Enhancement-Services-on-all-CPUs) ([3be5661a7](https://github.com/JustAWhiteBloodCell/minix/commit/3be5661a7)). The tests for job control found it.

## Open

If a debugger continues a process, it also continues a process that a stop signal stopped.
