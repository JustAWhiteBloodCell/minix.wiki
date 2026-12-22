# Compiler and userland

**Status:** done on amd64.

## What

| Program | Version | Commit |
|---|---|---|
| Clang, LLVM, libc++ | 13 (from NetBSD 10) | [5d16193ab](https://github.com/JustAWhiteBloodCell/minix/commit/5d16193ab) |
| bash | 5.2.37 | [ffbe0b7fb](https://github.com/JustAWhiteBloodCell/minix/commit/ffbe0b7fb) |
| OpenSSL | 3.5 LTS | [2310d6e0c](https://github.com/JustAWhiteBloodCell/minix/commit/2310d6e0c) |
| curl | 8.24.0, with the Mozilla certificates | [2310d6e0c](https://github.com/JustAWhiteBloodCell/minix/commit/2310d6e0c) |
| OpenSSH | 10.6 | [29af15381](https://github.com/JustAWhiteBloodCell/minix/commit/29af15381) |
| OpenRC | 0.64.4 | [26c4c6be7](https://github.com/JustAWhiteBloodCell/minix/commit/26c4c6be7) |
| libffi, xcb-util, libxkbcommon | 3.4.6, 0.4, 0.5.0 | [ca657979c](https://github.com/JustAWhiteBloodCell/minix/commit/ca657979c), [7352e23aa](https://github.com/JustAWhiteBloodCell/minix/commit/7352e23aa), [33be54385](https://github.com/JustAWhiteBloodCell/minix/commit/33be54385) |
| CMake cross builds | | [999969af9](https://github.com/JustAWhiteBloodCell/minix/commit/999969af9) |

Also: UTF-8 locales ([f71559380](https://github.com/JustAWhiteBloodCell/minix/commit/f71559380)) and all POSIX operators in the arithmetic of `sh` ([d959bf484](https://github.com/JustAWhiteBloodCell/minix/commit/d959bf484)).

## Why

MINIX 3.4 had Clang 3.6 and OpenSSL 1.0.1p. LXQt needs C++17. A current SSH and TLS are the minimum for a computer on a network. OpenRC gives services with dependencies and brings up the network at boot.

## What we saw

### Clang 13 and a system that did not start

The new compiler puts C++ and C constructors in a different section of the program file. The start code of MINIX ran only the old section. So one constructor in VFS did not run, and the boot stopped after the line "Started VFS" ([5d16193ab](https://github.com/JustAWhiteBloodCell/minix/commit/5d16193ab)).

The new warnings also found real bugs: `fetch` compared a value with itself, `sysctl` ran only the first line of a loop, and `backup` cut long paths.

We took the compiler from NetBSD 10 and not the newest one, because it comes with makefiles that work without CMake. LLVM 3.6 is gone ([51170247a](https://github.com/JustAWhiteBloodCell/minix/commit/51170247a)). The price: the compiler passes for live update were written for an older LLVM and do not compile.

### curl and SSH as tests of the system

Each large program found gaps in the system, and we repaired the system, not the program:

* The headers defined `uint64_t` also as a macro, and OpenSSL builds names from it ([2310d6e0c](https://github.com/JustAWhiteBloodCell/minix/commit/2310d6e0c)).
* `select` on `/dev/null` gave an error, so `ssh` stopped when its input was `/dev/null` ([d37b71553](https://github.com/JustAWhiteBloodCell/minix/commit/d37b71553)).
* `poll` said that a pipe had data when *any* copy of its write end closed. `sshd` then read and waited forever. After some logins, it refused new connections ([d37b71553](https://github.com/JustAWhiteBloodCell/minix/commit/d37b71553)).

### bash as a test

The test suite of bash showed four gaps: named pipes with `O_RDWR`, `exec` of a directory, the limit for open files, and `/dev/fd`. All four are closed ([bfbb39068](https://github.com/JustAWhiteBloodCell/minix/commit/bfbb39068), [7a910bb3b](https://github.com/JustAWhiteBloodCell/minix/commit/7a910bb3b), [14ff14c86](https://github.com/JustAWhiteBloodCell/minix/commit/14ff14c86)).

### 4.3 seconds

The CPU time of a process started again at 0 after 4.3 seconds: a multiplication in 32 bits. A test had failed "now and then" because of it. `clock()` was also 10 times too large ([dcb9ad990](https://github.com/JustAWhiteBloodCell/minix/commit/dcb9ad990)).

## Open

* Qt, GLib and D-Bus, thus LXQt, are not ported. See the [gap list](https://github.com/JustAWhiteBloodCell/minix/blob/master/docs/lxqt-port-gaps.md).
* OpenSSL does not use its AVX code, because the kernel does not save the AVX registers.
* Daemons from pkgsrc need their own OpenRC script.
