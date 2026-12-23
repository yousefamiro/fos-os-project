# FOS: a small x86 kernel

FOS is a small 32-bit x86 operating system kernel written for an operating systems course. It boots on its own, sets up paging and a physical memory manager, schedules environments, provides inter-process communication through mailboxes, channels and semaphores, handles traps and system calls, and runs user programs that are linked into the kernel image. It is developed and run under the bochs emulator.

The project is a course template plus the modules each student was assigned. The part described under "What I worked on" at the end is my own; everything else is the template and my teammates' modules.

## Directory layout

- `boot/` — the boot loader: `boot.S` starts in real mode, switches to protected mode and jumps into the kernel; `main.c` loads the kernel ELF image; `sign.pl` stamps the boot sector signature; `Makefrag` is its build fragment.
- `inc/` — headers shared by the kernel and user programs: basic types, `memlayout.h`, `mmu.h`, `x86.h`, `queue.h`, `error.h`, `syscall.h`, `ipc.h` and the rest of the common definitions.
- `kern/` — the kernel itself: `entry.S` (kernel entry point), `entrypgdir.c` (the initial page directory), `init.c` (early setup and the main kernel loop), `kernel.ld` (linker script), plus the subdirectories below.
- `kern/cmd/` — the command prompt: line reading, the command table and the command implementations.
- `kern/conc/` — concurrency primitives: spinlocks, sleep locks, semaphores, channels and the big kernel lock.
- `kern/cons/` — console output and the kernel `printf`.
- `kern/cpu/` — CPU and interrupt controller setup, the clock, the schedulers (round robin, MLFQ and priority round robin) and context switching.
- `kern/disk/` — the page file manager used as backing store for page replacement.
- `kern/ipc/` — the mailbox IPC implementation, `ipc.c`. This is where my module lives.
- `kern/mem/` — physical memory management, paging helpers, the kernel heap, the user heap, shared memory and the working set (page replacement).
- `kern/proc/` — environment (process) management, the table of user programs and the priority manager.
- `kern/tests/` — kernel-side test commands for the heap, the scheduler, priorities, the working set and the dynamic allocator.
- `kern/trap/` — trap and interrupt entry and dispatch, the fault handler, system call dispatch and the kernel debugger.
- `lib/` — the user-space library linked into every user program: `printf`, string functions, system call stubs, the user heap, locks, semaphores and `ipc.c`.
- `user/` — the user programs and test programs that are compiled into the image.
- Root files: `GNUmakefile`, `.bochsrc` and `.bochsrc-debug` (bochs configuration), `BIOS-bochs-latest`, `BIOS-bochs-latest_2-3` and `VGABIOS-lgpl-latest` (emulator firmware), `bochscon.bat` and `FOS_Developer_Console.bat` (Windows launchers), `coding` (the coding style), `CON`, `.gdbinit` and `Readme_Project_Port_To_ModernGCC.txt`.

## What the kernel does

**Boot.** `boot/boot.S` runs in real mode, enables protected mode with a flat segment layout, and `boot/main.c` reads the kernel ELF from the boot disk and transfers control to it. `kern/entry.S` sets up the initial page directory from `kern/entrypgdir.c` and calls into `kern/init.c`.

**Memory.** A physical page allocator hands out frames; each environment gets its own page directory and page tables through the paging helpers. There is a kernel heap and a user heap, each with a selectable placement strategy: first fit, best fit, next fit, worst fit or a custom fit. Shared memory lets environments map the same frames, and the working set manager implements page replacement — FIFO, CLOCK, modified CLOCK, LRU and OPTIMAL — with `kern/disk/pagefile_manager.c` as the backing store.

**Scheduling.** `kern/cpu/sched.c` provides three schedulers: round robin with a configurable quantum, a multi-level feedback queue, and a priority round robin with a starvation threshold. Contexts are switched in `kern/cpu/context_switch.S`.

**IPC, channels and semaphores.** `kern/ipc/ipc.c` implements named mailboxes that environments can create, connect to as a sender or a receiver, and exchange messages through, with blocking send and receive and a broadcast operation. `kern/conc/channel.c` provides blocking queues used to park environments, `kern/conc/ksemaphore.c` provides kernel semaphores, and `lib/semaphore.c` exposes user semaphores.

**Traps and system calls.** `kern/trap/trapentry.S` and `trap.c` take interrupts and exceptions, `fault_handler.c` handles page faults and protection faults, and `syscall.c` dispatches system calls to the kernel implementations. The user-side stubs live in `lib/syscall.c`.

**Command prompt.** `kern/cmd/command_prompt.c` reads a line from the console and dispatches it through the table in `kern/cmd/commands.c`. The commands cover `help`, `kernel_info`, `meminfo`, `runall`, `printall`, `killall`, `kill`, `cls`, the page replacement selectors (`fifo`, `clock`, `modclock`, `optimal`, `lru`), the heap placement selectors (`uhfirstfit`, `uhbestfit`, `uhnextfit`, `uhworstfit`, `uhcustomfit` and the `kh*` equivalents for the kernel heap), the scheduler switches (`schedRR`, `schedTest`, `setStarvThr`), the buffering toggles (`buff`, `nobuff`, `modbuff`, `nomodbuff`, `modbufflength`) and a set of lab and debugging commands such as `rm`, `gpt`, `nr`, `fp`, `sm` and `ft`.

## Build and run

The build needs a toolchain that targets 32-bit x86 ELF: either the `i386-elf-` cross compiler, or a host `gcc` whose `objdump -i` reports `elf32-i386`. The `GNUmakefile` detects the prefix itself and uses `GCCPREFIX` from `conf/env.mk` if you need to set it by hand.

Build everything, including the kernel image and the user programs:

```
make all
```

Run it under bochs with the configuration in the repository root:

```
make bochs
```

`make bochs` builds `obj/kern/bochs.img` and starts bochs with it. On Windows the two `.bat` files start bochs with the cross toolchain directories already on the path. `make clean` removes the build output.

## What I worked on

The IPC#2 module, which I call ABC2. It is the seven items marked `PROJECT'26.IM#5] IPC#2` in the source. These seven functions were my responsibility; the rest of the kernel is the course template and my teammates' modules.

### [1] `sys_ipc_create_mailbox` — `kern/ipc/ipc.c`

Creates a named mailbox owned by the calling environment.

1. Takes the global mailbox list lock and checks the total number of mailboxes in the system against `MB_MAX_LIST_SIZE` (256).
2. Walks the mailbox list looking for a mailbox with the same owner and the same name; a match means the caller already has that mailbox.
3. Allocates a `struct Mailbox` from the kernel heap.
4. Takes the caller's handle lock and takes a free handle from its handle table.
5. Zeroes the mailbox, records the owner, copies the name with `strlcpy` (bounded by `NAMELEN`), sets the message count to zero and the capacity to `MB_MAX_MESSAGES` (128), initialises the message list, the two blocked-environment channels (senders and receivers) and the mailbox spinlock.
6. Points the new handle at the mailbox, marks it `MB_OWNER`, and links the handle into the environment's handle list and the mailbox into the global list.
7. Returns the handle with the top bit cleared, so the caller gets a positive handle value.

Errors: `E_MB_LIST_FULL` when the system already holds 256 mailboxes, `E_MB_EXIST` when the caller already owns a mailbox with that name, `E_NO_MEM` when the mailbox allocation fails, `E_MB_HANDLES_FULL` when the environment has no free handle (the mailbox allocation is freed first).

### [2] `sys_ipc_delete_mailbox` — `kern/ipc/ipc.c`

Destroys a mailbox and disconnects everyone from it.

1. Resolves the handle through `ipc_get_mailbox` with `MB_OWNER`, so only the owner can delete it.
2. Takes the global list lock, then the mailbox lock, and frees every queued message.
3. Collects the registered sender and receiver environment IDs into a local array and clears the mailbox's arrays.
4. For each registered environment, removes its handle from that environment's handle list and frees the handle.
5. Removes and frees the owner's own handle.
6. For every environment blocked in the mailbox's sender or receiver channel, allocates an invalid-mailbox message (`MSG_SEND_INV_MB` for blocked senders, `MSG_RCV_INV_MB` for blocked receivers), drops it into that environment's own mailbox and wakes one of its receivers. Then both channels are woken so the blocked environments return.
7. Removes the mailbox from the global list. The mailbox structure is freed only if no environment was blocked on it; otherwise it is left allocated because the woken environments still reference it while they unwind.

Errors: whatever `ipc_get_mailbox` returns — `E_MB_NOT_EXIST` for a handle that is not in the caller's handle list, `E_MB_INV_REQUEST` for a bad connection type, `E_MB_INV_OWNER` when the caller is not the owner. On success it returns 0.

### [3] `sys_ipc_connect` — `kern/ipc/ipc.c`

Connects the calling environment to someone else's mailbox as a sender or a receiver.

1. Rejects any connection type other than `MB_SENDER` or `MB_RECEIVER`.
2. Takes the global list lock and searches for a mailbox with the given owner ID and name.
3. Refuses if the caller is the owner of that mailbox.
4. Checks the sender array and then the receiver array for the caller's environment ID.
5. Picks the array for the requested role and scans it for a free slot.
6. Takes the caller's handle lock and allocates a handle; records the caller in the chosen slot and points the handle at the mailbox with the requested connection type.
7. Returns the handle with the top bit cleared.

Errors: `E_MB_INV_REQUEST` for an invalid connection type or when the caller owns the mailbox, `E_MB_NOT_EXIST` when no mailbox with that owner and name exists, `E_MB_ENV_CONNECTED` when the caller is already registered as a sender or a receiver, `E_MB_OPER_FAILED` when the array for that role is full (64 senders or 64 receivers), `E_MB_HANDLES_FULL` when the caller has no free handle.

### [4] `sys_ipc_disconnect` — `kern/ipc/ipc.c`

Undoes a connection.

1. Walks the caller's handle list to find the handle and reads its connection type.
2. Refuses to disconnect the owner's handle.
3. Resolves the mailbox through `ipc_get_mailbox` with that connection type.
4. Takes the mailbox lock, clears the caller's ID from the sender or receiver array, and releases the lock.
5. Removes the handle from the caller's list and frees it.

Errors: `E_MB_NOT_EXIST` when the handle is not in the caller's list, `E_MB_INV_REQUEST` when the handle belongs to the owner, plus whatever `ipc_get_mailbox` returns. On success it returns 0.

### [5] `ipc_get_mailbox` — `kern/ipc/ipc.c`

The internal helper the other functions use to turn a handle into a mailbox pointer, with the caller's claimed role as a check.

1. Reconstructs the handle pointer by setting the top bit of the passed handle.
2. Walks the current environment's handle list under its handle lock to confirm the handle belongs to it.
3. Rejects a connection type that is not owner, sender or receiver.
4. If the caller is the mailbox owner, returns the mailbox straight away.
5. If the caller asked for `MB_OWNER` but is not the owner, refuses.
6. Otherwise checks that the caller really is registered in the sender or the receiver array for the requested type.
7. Writes the mailbox pointer through the out parameter when it is not null.

Returns 0 on success. Errors: `E_MB_NOT_EXIST` when the handle is not in the caller's list, `E_MB_INV_REQUEST` for an invalid connection type or when the caller is not registered for the role it asked for, `E_MB_INV_OWNER` when the caller claims ownership of a mailbox it does not own.

### [6] `ipc_broadcast` — `lib/ipc.c`

The user-space entry point for a broadcast.

1. Rejects a null message.
2. Rejects a message whose length exceeds `MSG_MAX_SIZE` (128) unless it is a null message.
3. Checks that the message names the caller as its sender and `UINT_MAX` as its receiver, which is how a broadcast is addressed.
4. Calls `sys_ipc_broadcast` and panics if the kernel reports a negative result.

Returns 0 on success; `E_MB_OPER_FAILED` for the three validation failures. A negative return from the kernel call is a panic rather than a return value, the same way `ipc_send` and `ipc_receive` treat it.

### [7] `sys_ipc_broadcast` — `kern/ipc/ipc.c`

The kernel side of the broadcast: one message delivered to every receiver connected to the mailbox.

1. Rejects a null message.
2. Resolves the handle with `ipc_get_mailbox` as `MB_SENDER`, so only a connected sender can broadcast.
3. Rejects a data message longer than `MSG_MAX_SIZE`.
4. Copies the mailbox's receiver array under the mailbox lock.
5. For each receiver: resolves the environment, skips it if it no longer exists or has no mailbox, allocates a copy of the message, stamps that receiver's ID into it, and forces the type to `MSG_DATA` (or zeroes the length for a null message).
6. Drops the copy into the receiver's own mailbox if there is room, waking one blocked receiver; if the mailbox is full the copy is freed and counted as a failure.
7. Returns the number of receivers that could not be delivered to, so 0 means everyone got it.

Errors: `E_MB_INV_REQUEST` for a null message, `E_MB_INV_MSG` for an oversized data message, and whatever `ipc_get_mailbox` returns (`E_MB_NOT_EXIST`, `E_MB_INV_REQUEST`, `E_MB_INV_OWNER`). The delivery failures are not error codes; they come back as the positive count of receivers that were skipped.

### Blocking on a mailbox

The sleep itself happens inside the course-provided send and receive calls, but the channels those calls sleep on are created by my module, and my delete and broadcast functions are what wake the processes or tell them the mailbox is gone. Line numbers refer to `kern/ipc/ipc.c`.

**Where the channels come from.** `sys_ipc_create_mailbox` (line 266) initialises the two channels every mailbox carries: `init_channel(&nowMail->blockedSenders, "blocked_senders")` and `init_channel(&nowMail->blockedReceivers, "blocked_receivers")` at lines 312-313. Without that initialisation send and receive would have nothing to sleep on.

**Where a process actually sleeps.** These two are the given functions, not one of my seven, but they are the other half of the same machinery:
- `sys_ipc_send` (line 193): when the target mailbox is full it runs `while (mb->msgsCnt >= mb->msgsMaxCnt) sleep(&(mb->blockedSenders), &(mb->lk));` at lines 218-220. The sender sleeps on the receiver's `blockedSenders` channel and releases the mailbox lock while it sleeps.
- `sys_ipc_receive` (line 228): when the mailbox has no messages it runs `while (mb->msgsCnt == 0) sleep(&(mb->blockedReceivers), &(mb->lk));` at lines 249-251.
- Waking them up: a successful send calls `wakeup_one(&(mb->blockedReceivers))` at line 224; a successful receive wakes a blocked sender, with `wakeup_all` if the mailbox is now empty and `wakeup_one` otherwise (lines 257-260), so senders are let in one at a time as room appears.

**What my delete does to blocked processes.** `sys_ipc_delete_mailbox` (line 331) cannot simply free the mailbox, because environments may be asleep on it:
- It walks `nowMail->blockedSenders.queue` (line 406) and, for each blocked sender, allocates a message of type `MSG_SEND_INV_MB` (line 421), puts it into that sender's own mailbox and wakes one of that mailbox's receivers (line 427).
- It does the same for `nowMail->blockedReceivers.queue` (line 432) with `MSG_RCV_INV_MB` (line 447) and the same wake (line 453).
- Then it wakes both channels, `wakeup_all(&nowMail->blockedSenders)` and `wakeup_all(&nowMail->blockedReceivers)` (lines 458-459), so every blocked environment returns from its sleep, finds the invalidation message in its own mailbox, and learns that the mailbox it was waiting on no longer exists.
- Finally it frees the mailbox structure only when nothing was blocked on it (`blockedCnt == 0`, line 466). Otherwise the structure is left allocated, because the environments that just woke still hold pointers to it while they unwind.

**Broadcast and blocked receivers.** `sys_ipc_broadcast` (line 636) never blocks. For each receiver it looks at that receiver's own mailbox; if the mailbox is full (`localMail->msgsCnt >= localMail->msgsMaxCnt`, line 697) it frees the copy, counts that receiver as a failed delivery and moves on, so a slow receiver cannot stall the sender. When the copy is queued it calls `wakeup_one(&localMail->blockedReceivers)` (line 706), which wakes a receiver that was asleep waiting for a message.

**Which of the seven own which piece:** create [1] makes the channels, delete [2] invalidates the mailbox and wakes everything blocked on it, broadcast [7] wakes a blocked receiver after each delivery, and `ipc_get_mailbox` [5] is the resolver that send, receive and broadcast all call first to reach the mailbox under the caller's role. Connect [3] and disconnect [4] do not touch the blocked lists.
