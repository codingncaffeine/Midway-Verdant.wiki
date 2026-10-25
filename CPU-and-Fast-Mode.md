# CPU and Fast Mode

The console's CPU is a 733.333 MHz Intel Pentium III "Coppermine" on a 133.333 MHz front-side bus (multiplier 5.5), with 128 KiB of L2 cache, MMX and SSE and no SSE2. The project runs it two ways behind one interface: a **hardware-virtualised fast mode** (on Linux through KVM, the default and the way to play) and a **reference interpreter and recompiler** of our own (`--cpu p6`, checked against the fast mode instruction by instruction; its runs repeat exactly; not play speed). This page documents the backend interface, the KVM backend in detail, the guest clock, and the interpreter with its role as the reference.

On a host without `/dev/kvm`, or on a platform with no hypervisor backend (Windows today), `--cpu kvm` reports why and exits; `--cpu p6` runs anywhere.

## The backend interface

`CpuBackend` is everything the machine needs from a CPU, whichever way it is implemented. The machine owns the bus, the devices, the scheduler and the lock that serialises device access; a backend calls back into the machine on every exit and takes interrupts from it. Devices never touch the backend.

| Operation | Meaning |
|---|---|
| `init(machine)` | Prepare the virtual CPU against the machine's memory; fails with a message when the host cannot provide it |
| `reset()` | Power-on state: real mode at the reset vector, TSC at zero |
| `start()`, `stop()`, `join()` | Run on the backend's own thread; stop at the next exit; wait for the thread |
| `kick()` | Wake the CPU because an interrupt line changed or a stop was requested; safe from any thread |
| `stop_reason()`, `stop_detail()` | None, requested, triple fault or internal error, with a message |
| `stats()` | Exits (by reason and by injected vector), MMIO and port exits, HLT exits, interrupt-window exits, kicks, EINTR exits |
| `read_regs()` | General registers, segment selectors, control registers and the TSC, for the end-of-run report |
| `set_dirty_tracking()`, `take_dirty_pages()` | Which RAM pages the guest wrote since the last call, for the capture instruments |
| `owns_timeline()`, `timeline_cycles()` | Whether the backend's instruction stream is the master clock (the interpreter) or the timeline follows another source (KVM) |
| `report()` | Backend-specific lines for the end-of-run report |

`make_fast_backend` returns the platform's hypervisor backend or a reason it cannot. On platforms other than Linux it returns "no hardware virtualization backend on this platform yet".

## The KVM backend

### What the guest sees

**CPUID** is presented as a Coppermine Pentium III: vendor string "GenuineIntel", maximum basic leaf 2, signature family 6, model 8, stepping 10. The feature word advertises FPU, VME, DE, PSE, TSC, MSR, PAE, MCE, CX8, SEP, MTRR, PGE, MCA, CMOV, PAT, PSE36, MMX, FXSR and SSE; no SSE2 and no APIC is used. Leaf 2 carries cache descriptors; the extended range is empty. The firmware takes the paths it took on the console because it sees the CPU it expects. The exact signature and feature word are the documented values; hardware confirmation is outstanding (see the ledger).

**TSC.** The guest's time-stamp counter counts 733.333 MHz of guest time (`KVM_SET_TSC_KHZ`, hardware TSC scaling where the host has it). With the guest clock (below), guest time inside the guest runs several times faster than the host's, and the TSC is scaled to match. If the host cannot scale the TSC, the backend traces that the guest TSC runs at the host rate. The TSC starts at zero at reset.

**Registers at reset.** Real mode, code segment selector 0xF000 with its base at 0xFFFF0000 and instruction pointer 0xFFF0 (physical 0xFFFFFFF0, inside the boot ROM overlay), CR0 at its power-on value, other segments zero-based with 64 KiB limits. Intel hosts need two helper addresses set for real-mode guests; they are set and are harmless elsewhere.

### Memory

Memory is a set of KVM memory slots; anything else exits to the bus.

| Slot | Guest range | Backing |
|---|---|---|
| RAM | 0 to the installed size (64 MiB) | One host buffer, large-page aligned |
| RAM alias | 0xF0000000, same size | The **same** host buffer, so the GPU-side alias sees the same bytes |
| Flash | 0xFF000000, 16 MiB minus 4 KiB | The mirrored flash window, read-only |
| Top page | 0xFFFFF000, 4 KiB | The flash page with the boot ROM overlaid, swapped for the plain page when the ROM hides (see [[Flash and Boot ROM]]) |

Read-only slots require `KVM_CAP_READONLY_MEM`; the backend refuses to start without it. Memory-mapped I/O (anything not in a slot) exits as `KVM_EXIT_MMIO` and is dispatched to the bus (8-byte accesses are split in two). Port I/O exits as `KVM_EXIT_IO` and is dispatched to the bus's port table, including string operations repeated `count` times.

### Interrupts

The kernel never uses the local or I/O APIC, so the backend runs **without an in-kernel interrupt controller** and the two 8259s are user-space devices (see [[MCPX Legacy Devices]]). Before every `KVM_RUN`, under the machine lock, the backend:

1. advances the master timeline to the host clock (firing due device events),
2. asks the PIC pair for a pending vector,
3. if the guest can take it (interrupt flag set, the vCPU ready for injection), acknowledges the PIC and injects the vector with `KVM_INTERRUPT`; otherwise requests an interrupt window so the guest exits as soon as it can accept one.

A `HLT` with interrupts enabled sleeps on a condition variable until a device raises a line or a stop is requested; the machine's timer loop wakes it. The kernel itself never executes `HLT` while idle (see "The idle loop" below).

### The kick

Devices run on other threads (the machine's timer loop). When one raises an interrupt it must get a vCPU that is inside `KVM_RUN` out of the hypervisor promptly, and a vCPU that is about to enter `KVM_RUN` must not sleep through it. The mechanism is `immediate_exit`:

- `kick()` sets `immediate_exit` in the shared run area and sends the thread a signal.
- The signal handler sets `immediate_exit` too, so a `KVM_RUN` entered after the signal has been delivered leaves at once instead of sleeping (the race the KVM documentation describes for this flag).
- The vCPU thread clears `immediate_exit` just before each entry and treats `EINTR` as "kicked: loop around to inject or stop".
- The flag is written with atomic stores by the signal handler, by `kick()` on the io thread and by the vCPU thread's reset before `KVM_RUN`, and the handler preserves `errno`. A plain byte written from several threads was a data race: a ThreadSanitizer build reported 109 races on it, and after the change boots a title for 30 seconds of console time with the vCPU, io and APU threads without a report. The vCPU thread is named `mv-vcpu` so `top -H` and profilers can tell it from the frontend's thread.

**The lesson behind this design.** An earlier arrangement used a signal that stayed blocked outside `KVM_RUN`. A kick arriving while the signal was blocked was never consumed, so `KVM_RUN` returned `EINTR` forever: 5.8 million exits and a frozen guest. The signal must stay deliverable and its handler must set `immediate_exit`.

### Exits

| Exit | Handling |
|---|---|
| IO, MMIO | Dispatched to the bus |
| HLT | Counted; sleep until a line is raised or a stop is requested |
| IRQ window open | Counted; loop to inject |
| INTR | Loop (a kick) |
| SHUTDOWN | A triple fault; the backend reads the registers and stops with `triple fault at cs:eip` |
| FAIL_ENTRY, INTERNAL_ERROR, anything else | Stop with the hypervisor's reason |

### Time: the guest clock

In the fast mode the console's time is **the work its CPU did**, never the host's clock (`--guest-clock cputime`, the default; `--guest-clock wall` is the old timeline). Guest time advances with the vCPU thread's CPU time, scaled by `--fast-cpu-scale` (default 2: a host core is several times a Pentium III at 733 MHz), through the guest and the short exits it makes. A long exit (the GPU's pusher and renderer, a paused frame, the thread descheduled) and the host running something else cost the console nothing.

Why: when every device timer ran on the wall clock, host load and the renderer stopped the CPU while the clock kept running, so the boot animation fell behind its own sound clock and the kernel never cued its closing jingle under load. With the guest clock, the animation renders the same number of frames loaded or not (the pace test passes pinned to two busy cores), and the libretro core runs exactly one console frame per `retro_run`, holding the CPU at the vblank.

- The guest's TSC runs at the same scaled rate, and every long exit is taken back off it through the vCPU's TSC offset; the guest's own TSC writes are trapped so the account stays right. The TSC still leads console time by a small amount over a long run (tenths of a second in a minute) because it follows wall time through short exits that leave the CPU; an instrument names both parts.
- The io thread fires device events on the clock read live, in parallel with the guest; a timer on the vCPU thread fires them itself when the io thread is late (late timer ticks under load fell from 2840 to 27, worst interrupt latency 0.3 ms).
- **Late timer ticks are delivered, not lost.** The vCPU and the timeline are not in lockstep, so an IRQ0 edge could arrive while the previous one was still latched and the 8259 merged them; the kernel saw about 850 ticks a second and its clock ran 15 % slow. As KVM's in-kernel PIT and QEMU's delay policy do, an edge that finds IRQ0 still latched goes to a backlog (bounded at 200) and is raised again at each acknowledge.
- `--speed S` keeps the console's time to S times the host clock (default 1; 0 runs as fast as the host allows, for tests and captures).

The fast mode is labelled as such, because it gives no cycle accuracy: instruction timing is whatever the host does.

### The idle loop

The kernel never executes `HLT`: with nothing to run it spins `STI, NOP, NOP, CLI` and looks for deferred procedure calls and a ready thread, so an idle console burned host time at the guest clock's rate (one title's attract mode spent about 70 % of its host time in that loop by an EIP profile). Once the kernel is in RAM, its two such loops (the idle thread's, and one that only retires DPCs) are found by their shape and each gets a hardware execution breakpoint on its second `NOP`, where interrupts are enabled and the loop has not yet looked for work. A hit with no interrupt injected since the previous hit means the loop went round, looked and found nothing: the CPU halts as at `HLT`, guest time skipping to the next event (the TSC moves as far, and the GPU's FIFO thread finishes first); any other hit steps over the breakpoint with the resume flag. On one CPU only an interrupt can give the idle loop work, so the guest cannot tell. Results: one attract mode ran 16 % faster, a race 8 % faster, idle-bound titles up to 2.6 times; displayed frames, a 23-title frame-count sweep, the boot animation's frames and jingle, and an open-source SDK's audio sample (byte-exact) are unchanged. `MV_IDLE_SKIP=0` lets it spin; the breakpoint instruments (`--break-eip`, `--break-mmio`) take the debug registers and turn it off.

### Dirty-page tracking

A capture (`--capture`) enables dirty logging on both RAM slots before the first run, and `take_dirty_pages` reads and merges the logs; the bus's own record of device writes is merged separately (see [[NV2A GPU]]). The record of device-written pages is atomic words (`fetch_or` to mark, `exchange` to take), because the APU's thread writes RAM too.

The live renderer needs to know when the CPU rewrites a texture or render target but not every written page. Logging the whole of RAM re-protected every written page at each harvest and the faults counted as guest time (a CPU-heavy racing title's CPU time per frame fell from 7.3 to 2.6 ms with logging off). The backend therefore enables `KVM_CAP_MANUAL_DIRTY_LOG_PROTECT2` with the log initially set: KVM protects only the pages the emulator clears, which are the pages under textures and render targets; large pages stay everywhere else. A page written once is reported once. Without the capability the backend logs every page as before. `MV_DEBUG_NO_WRITE_TRACKING=1` turns tracking off as a measurement control.

### What the traces confirmed

- With a boot ROM and flash supplied, the CPU runs from the reset vector, the ROM hides at about 5.5 ms of guest time, the second-stage loader appears at about 5.7 ms and the kernel's image at about 10.3 ms.
- The kernel's 1 ms timer interrupt reaches the guest at 1000 Hz: 950 to 1050 over a two-second run.
- The run ends with the kernel in its idle loop (protected mode, in the kernel's address range) and the boot smoke test checks the register state.

## The reference core

`--cpu p6` runs our own Pentium III interpreter behind the same `CpuBackend` interface. Its instruction stream is the master timeline: the scheduler advances at every deadline the core crosses and before every device access, so events fire at exact cycles, and `HLT` sleeps the clock to the next event. Milestones are polled on the timeline, so their timestamps are deterministic.

**Instruction set.** Prefixes and both opcode maps; real and protected mode with cached descriptors; paging with 4 KiB and 4 MiB pages and the accessed and dirty bits; exceptions and interrupt delivery through the IVT and IDT with stack switches; the privileged instructions; the MSRs and CPUID as the Coppermine answers them; the x87 unit (run on the host's own x87 under the guest's control word, with a skip for the extended-precision tests where the host has no 80-bit x87), MMX aliased on the x87 stack, and SSE under the guest's MXCSR. Lazy flags record which bits an instruction leaves undefined.

**Cycle model.** A P6 pipeline model: 4-1-1 decode, a 40-uop reorder buffer, issue to ports 0-4 with Pentium II/III uop counts and latencies through a register scoreboard, in-order retirement, L1 and L2 tag arrays, a branch target buffer with a return stack, and uncached device latencies. The run summary reports IPC, misses, mispredicts and stalls. Under it the boot animation's timing against a recording of a real console is the check available without hardware; the cycle constants themselves need a hardware timing measurement that a video cannot give, so they stay modelled values.

**The oracle.** `--oracle` adds a second KVM vCPU on the same RAM and flash. It replays every instruction from the interpreter's pre-state with the interpreter's device reads answered from its log, then compares registers, segments, control registers, flags, the FPU state and the buffered memory writes. A divergence is printed with both states and the hardware's view is adopted, so one run finds many bugs. KVM single-steps with the trap flag, which an entry must carry itself and which an MMIO write's retirement drops, so such a step ends at its exit. The oracle found, among others, that an x87 push clears C1, that FSTP to a register clears C1, that the unary SSE ops read their source lane, and that C1 after an arithmetic op is the host's round-up bit read in the same asm block as the op.

About twenty unit tests pin the decoder forms, the flag rules on asymmetric cases, strings, real-mode interrupts, the switch to protected mode, paging and a page fault through the IDT.

Why it exists alongside the fast mode, which is the way to play:

1. Its runs repeat exactly (the same instructions, interrupts and pictures every time), so a change can be checked against a recorded run of several games, which a hardware-virtualised guest cannot give.
2. The fast mode boots the machine and lets every device be developed against a running kernel; the interpreter is checked against it instruction by instruction.
3. It tells a device bug from a CPU bug: a title that fails the same way on both cores has a device fault.

A recompiler that keeps the interpreter's accounting is built and produces identical runs. Running a 733 MHz Pentium III cycle-timed at play speed is beyond what any emulator of this era's CPUs achieves, so the project plays on the fast mode and keeps this core as its reference.

## Open items

- A Windows hypervisor backend (WHPX) is not started; Windows runs the interpreter only.
- The exact CPUID signature and feature word, and the TSC frequency, are documented values, not confirmed against hardware.
- In the fast mode, guest instruction timing is not modelled beyond the scaled CPU time; device timing is exact in guest cycles.
- The interpreter is not yet fast enough for play, and its cycle constants are modelled.

Provenance for each fact above: see [[Clean-Room Receipts]].
