# CPU and Fast Mode

The console's CPU is a 733.333 MHz Intel Pentium III "Coppermine" on a 133.333 MHz front-side bus (multiplier 5.5), with 128 KiB of L2 cache, MMX and SSE and no SSE2. The project has a plan for two ways of running it behind one interface: a **hardware-virtualised fast mode** (built, on Linux through KVM) and a **cycle-counted interpreter** (not started). This page documents the backend interface, the KVM backend in detail, and why the interpreter is the accurate path and the fast mode its oracle.

Today only the fast mode exists. On a host without `/dev/kvm`, or on a platform with no backend, the runner reports why and exits.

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

`make_fast_backend` returns the platform's hypervisor backend or a reason it cannot. On platforms other than Linux it returns "no hardware virtualization backend on this platform yet".

## The KVM backend

### What the guest sees

**CPUID** is presented as a Coppermine Pentium III: vendor string "GenuineIntel", maximum basic leaf 2, signature family 6, model 8, stepping 10. The feature word advertises FPU, VME, DE, PSE, TSC, MSR, PAE, MCE, CX8, SEP, MTRR, PGE, MCA, CMOV, PAT, PSE36, MMX, FXSR and SSE; no SSE2 and no APIC is used. Leaf 2 carries cache descriptors; the extended range is empty. The firmware takes the paths it took on the console because it sees the CPU it expects. The exact signature and feature word are the documented values; hardware confirmation is outstanding (see the ledger).

**TSC.** The guest's time-stamp counter is scaled to 733.333 MHz (`KVM_SET_TSC_KHZ`, hardware TSC scaling on AMD hosts) so a second of guest TSC is a second of wall time, the rate software calibrates against. If the host cannot scale the TSC, the backend traces that the guest TSC runs at the host rate. The TSC starts at zero at reset.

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

A `HLT` with interrupts enabled sleeps on a condition variable until a device raises a line or a stop is requested; the machine's timer loop wakes it.

### The kick

Devices run on other threads (the machine's timer loop). When one raises an interrupt it must get a vCPU that is inside `KVM_RUN` out of the hypervisor promptly, and a vCPU that is about to enter `KVM_RUN` must not sleep through it. The mechanism is `immediate_exit`:

- `kick()` sets `immediate_exit` in the shared run area and sends the thread a signal.
- The signal handler sets `immediate_exit` too, so a `KVM_RUN` entered after the signal has been delivered leaves at once instead of sleeping (the race the KVM documentation describes for this flag).
- The vCPU thread clears `immediate_exit` just before each entry and treats `EINTR` as "kicked: loop around to inject or stop".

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

### Time

In the fast mode the master timeline follows the host clock converted to guest cycles: each exit and each timer-loop wake advances the scheduler to "now", firing due events in order. The same device code is meant to run under the interpreter, where the timeline would be driven by instruction cycle counts instead. The fast mode is labelled as such, because it gives no cycle accuracy: instruction timing is whatever the host does.

### Dirty-page tracking

When a capture is requested (`--capture`), the backend enables dirty logging on both RAM slots before the first run. `take_dirty_pages` reads the log for each slot and merges them; the bus's own record of device writes is merged separately by the GPU capture code (see [[NV2A GPU]]).

### What the traces confirmed

- With a boot ROM and flash supplied, the CPU runs from the reset vector, the ROM hides at about 5.5 ms of guest time, the second-stage loader appears at about 5.7 ms and the kernel's image at about 10.3 ms.
- The kernel's 1 ms timer interrupt reaches the guest at 1000 Hz: 950 to 1050 over a two-second run.
- The run ends with the kernel in its idle loop (protected mode, in the kernel's address range) and the boot smoke test checks the register state.

## The cycle-counted core (not started)

The accurate path is a Pentium III interpreter of our own, with per-instruction cycle costs from Intel's and public instruction-timing tables, a configurable L1/L2/DRAM penalty model, and interrupt latency modelled. It would cover the full IA-32 the Coppermine executes: x87, MMX, SSE, protected mode, segmentation, paging with 4 KiB and 4 MiB pages, the PAT and MTRR semantics software can observe, exceptions, the TSC, the model-specific registers the kernel touches.

Why it exists alongside the fast mode:

1. A hardware-virtualised guest runs at host speed with no cycle count, so it can never be the accurate path.
2. The fast mode **boots the machine today** and lets every device be developed against a running kernel before the interpreter exists.
3. **Differential testing.** Running the same boot on KVM and on the interpreter and diffing the device-visible traces (the sequence of port and MMIO accesses and interrupt injections) is the fastest way known to make an interpreter correct. Every diff is a bug in one of them, and the KVM side is the oracle.
4. Players want full speed before the accurate core can deliver it.

The interpreter plugs into the same bus and the same master clock through the same interface, which is why devices never talk to a backend. Nothing of it exists yet; the interface and the fast mode are the foundation.

## Open items

- A Windows hypervisor backend (WHPX) is not started.
- The exact CPUID signature and feature word, and the TSC frequency, are documented values, not confirmed against hardware.
- In the fast mode, guest instruction timing is not modelled; device timing is exact in guest cycles but the CPU between exits runs at host speed.

Provenance for each fact above: see [[Clean-Room Receipts]].
