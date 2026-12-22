# Testing and debugging

## Run tests

```sh
mxh test node2 --suite smoke                    # one suite on one node
mxh check --build latest-amd64-smp \
    --suites smoke,threads,regress --cpus 2     # suites in parallel, each on a new node
```

`mxh check` creates its own nodes. It keeps a node with a failure, stopped, so that you can examine it.

| Suite | What it checks |
|---|---|
| `smoke` | The harness and the basic tools (1 minute) |
| `regress` | One check for each bug that we found |
| `threads` | TLS, libpthread, signals, `fork` and `exec` with threads |
| `posix` | The MINIX test programs (approximately 30 minutes on one node) |
| `apic` | Clock, CPUs, interrupts, VM exits of a system call |
| `dtrace`, `bash`, `libs`, `cmake`, `curl` | These programs and libraries |
| `ufs`, `nvme`, `usb`, `net`, `audio` | File system and drivers, with the devices of QEMU |
| `fbsdkpi` | The FreeBSD and Linux driver shim |
| `clock`, `himem` | The clock on a busy host, memory above 4 GB |
| `usb-boot`, `qcow2-boot`, `amd64-boot`, `amd64-init`, `amd64-disk` | The images and the boot |
| `kyua` | The NetBSD tests (hours) |

Rules of the project: find the root cause first, then write a test that fails before the fix and passes after it. The test stays in the `regress` suite.

Some checks measure time. They can fail on a busy host. Run such a check again alone before you believe it.

## A system that does not answer

Do not stop it. Save its state first:

```sh
mxh capture node2 --reason "boot stops after VFS"
mxh inspect                            # what each process waits for
mxh inspect CAPTURE vfs --ex bt        # GDB on the memory of VFS
mxh inspect CAPTURE kernel             # GDB on the kernel
mxh revive CAPTURE                     # continue the stopped machine under GDB
```

The report shows each process and the process that it waits for. If processes wait for each other in a circle, it says "deadlock". The harness makes a capture itself when a node does not boot or a test gets no answer.

## The order of events on all CPUs

The kernel can keep the last 1024 events of each CPU. This showed the cause of most of our SMP bugs.

```sh
mxh up node2 --cpus 4 --ktrace all
# make the problem occur
mxh capture node2
mxh inspect --timeline --last 200
mxh inspect --timeline --cpu 1 --match pm
```

## DTrace

DTrace runs on the system itself and needs no special build. Count the messages of each process for three seconds:

```d
/* ipc.d */
ipc:::send { @[execname] = count(); }
tick-3s { trunc(@, 8); exit(0); }
```

```sh
dtrace -q -s ipc.d
```

The providers are `ipc` (`send`, `receive`, `notify`, `kcall`, `kresult`) and `profile`. `stack()` and `ustack()` work. There is no `fbt`, `pid` or `syscall` provider, and `dtrace -c COMMAND` does not work: start the command yourself. `dtrace -l` lists the probes.

## Core files

```sh
mxh pull node2 /tmp/core.698 /tmp/cores/
mxh core /tmp/cores/core.698 --ex bt
```

## Benchmarks

```sh
mxh bench --node node2 --label base
mxh bench --node node2 --label new      # after your change
mxh bench list
mxh bench compare BASE NEW
```

Use the same host and the same node settings, and stop other work on the host.
