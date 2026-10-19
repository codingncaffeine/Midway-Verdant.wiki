# Architecture

Midway Verdant is a library (`mvcore`) that holds a machine, plus thin programs that drive it. The machine is every device of the console on **one bus** and **one master timeline**, with a CPU backend running the firmware against them. This page explains the structure and, for each major choice, the reason. The per-device pages carry the register-level detail; this page is the map.

## The machine on one bus and one timeline

### One bus

`Bus` is the physical address space and the port space of the machine. RAM is a host buffer; devices register MMIO regions (4 KiB pages) and port ranges; the GPU-side alias of RAM at 0xF0000000 is served by the bus itself. An access to nothing is logged (coalesced per page) and reads as all ones, like an open bus. PCI configuration cycles go through `PciBus`, which owns ports 0xCF8-0xCFF and dispatches to functions that map and unmap their own ranges as their BARs change.

Devices never touch the CPU backend. Both backends (see below) plug into the same bus and the same clock, so a device is written once. A device that interrupts raises a line on the interrupt controller; the controller tells the backend which vector is pending. See [[PCI and Memory Map]].

### One master timeline

The scheduler keeps a timeline in **CPU cycles at 733.333 MHz** (the front-side bus's 133.333 MHz times 5.5, exactly 2200/3 MHz). Every device derives its clock from it by an **exact ratio**, expressed as integers and converted with a 128-bit multiply-divide so there is no rounding drift:

| Clock | Rate | Relation |
|---|---|---|
| CPU core / TSC | 733.333 MHz | The timeline itself |
| NV2A core | 233.333 MHz (700/3) | One GPU cycle is exactly 22/7 CPU cycles |
| 8254 timer input | 1.125 MHz | Confirmed by the kernel's divisor |
| ACPI PM timer | 3.375 MHz | The rate the kernel's performance-counter frequency reports; all 32 bits count |
| Audio | 48 kHz in 32-sample frames | 1500 frames per second |
| RTC | 32.768 kHz divider chain | |
| SMBus | 100 kHz bit time | |
| IDE | Ultra DMA mode 2 | 33 MB/s plus command overhead |
| DSP56300 cores | About 160 MHz | The manual's cycle counts, one per word for now |

Ceiling variants of the conversions guarantee an event never lands before its time. The timeline is a `u64` of cycles, which lasts about 800 years.

In the accurate mode (`--cpu p6`) the interpreter's instruction stream drives the timeline. In the fast mode the timeline follows **the work the virtual CPU did** (its thread's CPU time, scaled), not the host's wall clock; see [[CPU and Fast Mode]]. Device events are fired by the io thread on the live clock, and by the vCPU thread itself when the io thread is late.

Device work is **event-scheduled** on the timeline. There is no "instant" completion: an SMBus byte takes nine bit-times, an ATA sector takes its transfer time, a DSP DMA takes one cycle per byte moved plus a floor, a PIT edge is an event at the cycle it would occur. The scheduler is a binary heap of events; advancing to a time fires every event whose time has come, in time order, including events that reschedule themselves into the same window. It is single-threaded by contract: whoever calls into it holds the machine lock. It keeps the host time spent inside each event's handler, by event name, for profiling.

Why this design:

- **Determinism.** The same inputs produce the same run, which is what makes record and replay, bisectable regressions and differential testing possible.
- **Observable orderings match the console.** Interrupts are raised at the cycle they would be, and a GET pointer, a semaphore write or a status bit changes at a modelled time, never "when the backend happened to finish".
- **One definition of time.** Every wait in every test is a band on the same clock.

### The GPU exposes state on the timeline, pixels asynchronously

Rendering runs on the Vulkan device while everything the CPU can observe (GET progress, semaphore releases, PGRAPH idle, vblank, FIFO interrupts) is exposed on the timeline. The pusher runs on a FIFO thread of its own by default (the CPU reads a published GET instead of waiting for the whole queue, and a scheduler event a short lead after each kick makes the CPU wait for work still in flight, so the GPU never takes longer than that in guest time). Render targets live on the GPU and reach guest RAM when something reads them. See [[NV2A GPU]].

### The audio processors run beside the CPU

The APU's frame event walks the voices and fills the GP's mix buffer under the machine lock, then hands the GP's and EP's run to an APU thread and returns; the next frame waits for it. Everything that reads the processors' state from the machine's side waits for the frame in flight, so what the CPU observes is what it would observe with the frame run inline. See [[APU and DSP56300]].

## Two CPU backends

| Backend | Role | State |
|---|---|---|
| Our own cycle-counted Pentium III core (`--cpu p6`) | The **accurate** path: a full IA-32 interpreter with a P6 pipeline cycle model; its instruction stream is the master clock | Built, checked against KVM instruction by instruction; not yet fast enough for play |
| KVM hardware virtualisation (`--cpu kvm`, the default) | The **fast mode**, and the oracle for differential testing | Built; Linux only |

A virtualised guest runs at host speed with no cycle count, so it can never be the accurate path. It is kept because it boots the machine, so every device can be developed against a running kernel; because running the same boot on both backends and diffing the device-visible traces is the fastest known way to make an interpreter correct (`--oracle`); and because players want full speed before the accurate core reaches it. Details in [[CPU and Fast Mode]].

## The embeddable core boundary

`mvcore` contains no window, input or audio-output code. Nothing from `src/core` through `src/nv2a` includes a UI header. The runner and the tools are clients of the library, and so is the libretro adapter:

- The **libretro core** (`midway_verdant_libretro`, `src/libretro`) is built beside the shell. It runs one console frame per `retro_run` (holding the CPU at the vblank), hands over the scanout with the video overlay and the whole stereo frames the AC'97 controller played, maps the four RetroPads onto the console's pads (rumble goes back), keeps the console's files in `<system>/midway-verdant`, creates a blank hard drive on demand, and caches compiled shaders beside them. With frame pipelining (core option `midway_verdant_pipeline`, on by default) the CPU runs into the next frame while the frontend presents the current one, at the cost of up to a frame of extra input latency. It has no SDL: the frontend owns the window, the audio device and the controllers.
- The standalone **SDL3 shell** (`midway-verdant`) shows the scanout in a window, drives pad 1 from the first SDL gamepad or the keyboard, and doubles as the headless runner with the instruments of [[Debugging and Tooling]].
- A **C ABI** header wrapping the core for any language is not built.

Threads inside the core are allowed, as other libretro cores do. The core takes a host clock and a lock, never a window.

## Choices and their reasons

**C++23, CMake and Ninja, warnings as errors.** Every shipping low-level console emulator is C or C++. The hot paths (two DSP56300 interpreters at 1500 frames per second, pushbuffer parsing, texture decode and swizzle, a future x86 core) want native code, and the hypervisor interfaces are C APIs. The build treats warnings as errors from the first commit; "0 errors, N warnings" is not green.

**Vulkan only, shaders through glslang.** Vulkan is the one API that covers Linux and Windows (and macOS through a translation layer). There is no OpenGL path. The NV2A's vertex programs and register combiners are translated to shaders: GLSL emitted by the translators, compiled to SPIR-V by glslang at run time, with an on-disk cache of the SPIR-V and of the driver's pipeline cache. glslang is a build dependency (installed or fetched pinned); the Vulkan loader itself is opened at run time so a machine without a driver reports "no Vulkan" instead of failing. Software rendering is out of scope. Correctness is to be judged against hardware reference images from the community's pgraph tests, which are not yet scored. A direct SPIR-V emitter instead of GLSL is a later possibility once the translators are stable.

**SDL3 for the shell.** Window and input (gamepads through SDL's game-controller layer) in one portable stack. The shell shows the scanout and takes input; the libretro core leaves window, audio and controllers to the frontend. In-emulator menus, a debugger and audio output from the window are not built.

**Our own DSP56300 interpreter and voice processor.** Written from the public manual and the wiki's APU documentation. There is no shortcut: the code the kernel and games upload to the two DSPs has to run.

**Raw sparse disk images; XISO and Redump discs.** Raw 8 GiB sparse images are the simplest; a blank retail-layout drive is created on demand, and a qcow2 image is converted to raw outside the emulator. Game discs are read either as bare XISO or as full-dump images by detecting the game partition's offset, on a reader thread.

**GoogleTest, bands not point values.** Unit tests use GoogleTest. Timing assertions are **bands** (a floor and a ceiling), never point values. Devices are tested without a CPU, through the bus. Boot tests use the person's own dumps from untracked paths and skip when absent, because CI has no dumps. The GPU's oracle is hardware reference images from the community's pgraph tests, scored per release, region-diffed not pixel-compared. See [[Debugging and Tooling]].

**GPL-3.0.** And because the other emulators for this console are GPL-2, no code is copied from them; see [[Clean-Room Methodology]].

## Threads

| Thread | Work |
|---|---|
| vCPU (`mv-vcpu`) | The `KVM_RUN` loop (or the interpreter). MMIO and port exits are dispatched to the bus inline, under the machine lock |
| Machine loop / io thread | Fires scheduled events on the live clock, kicks the vCPU when a line is asserted, watches for milestones |
| FIFO thread | The PFIFO pusher and the Kelvin state machine and renderer behind it; takes the GPU lock after the machine lock |
| APU thread | The GP's and EP's frames; the CPU waits for it only where it reads their state |
| DVD reader | The disc image's reads and read-ahead; a second idle-priority thread warms the page cache |
| Frontend | Takes input, presents frames. Nothing heavy runs on it |

The rule is that nothing heavy runs on the UI thread, a device owns its state, and cross-thread access goes through a lock, an atomic or a single-producer hand-off; reads that need a value block the vCPU for the answer. The record of RAM pages devices wrote is atomic words because the APU and FIFO threads write RAM too.

## Repository layout

```
CMakeLists.txt, cmake/        warnings, Vulkan headers (fetched), glslang (installed or fetched)
src/core/        machine (device graph, run loop, milestones, warm reset), bus, clock, guest clock, scheduler, kernel image reader, version
src/cpu/         backend interface; kvm/ the fast mode; p6/ our interpreter, its cycle model and the KVM oracle
src/mcpx/        LPC bridge, 8259 pair, 8254, RTC, POST and ISA odds and ends, PM block, network controller
src/pci/         PCI configuration space and mechanism #1
src/flash/       flash window and the boot ROM overlay
src/smbus/       SMBus controller, SMC, EEPROM image generator, temperature monitor, encoder
src/ide/         IDE controller, ATA disk, ATAPI drive, disk image, DVD image, blank-drive formatter
src/crypto/      SHA-1, HMAC-SHA1, RC4 from their specifications
src/nv2a/        register store and pushbuffer walker, capture, scanout, video overlay; pgraph/ (Kelvin state, texture decoder, 2D engine, replay);
                 shaders/ (vertex program and combiner translators, interpreter, glslang wrapper); vulkan/ (loader, device, renderer)
src/apu/         APU device, voice setup engine, processor wrapper; dsp/ (decoder, core, DMA engine, generated opcode table)
src/aci/         AC'97 controller
src/debug/       trace facility, PNG writer
src/usb/          the two OHCI host controllers, the root hubs and hub, the gamepad
src/libretro/    the libretro core and its RetroPad mapping
src/ui/          the SDL3 shell and headless runner
src/tools/       mv-pbcap, mv-retro-host, mv-dsp-bench, mv-fatx
tests/unit/      GoogleTest suites
tests/boot/      boot smoke test (needs the person's own dumps; skips otherwise)
tests/tools/     scan controls
tools/           gate, push, pre-commit scan, identity audit, CI test wrapper
.github/         CI workflows
```

### Code map

| Piece | Where | Page |
|---|---|---|
| Machine, bus, clock, scheduler | `src/core` | this page |
| KVM backend | `src/cpu/kvm` | [[CPU and Fast Mode]] |
| Interrupt controllers, timer, clock, PM block | `src/mcpx` | [[MCPX Legacy Devices]] |
| PCI, memory map | `src/pci`, `src/core/bus.*` | [[PCI and Memory Map]] |
| Flash, boot ROM | `src/flash` | [[Flash and Boot ROM]] |
| SMBus, SMC, EEPROM | `src/smbus`, `src/crypto` | [[SMBus SMC and EEPROM]] |
| IDE, disk, DVD | `src/ide` | [[IDE and Storage]] |
| USB controllers and gamepad | `src/usb` | [[USB and Network]] |
| libretro core | `src/libretro` | this page |
| GPU | `src/nv2a` | [[NV2A GPU]] |
| APU and DSP | `src/apu` | [[APU and DSP56300]] |
| AC'97 controller | `src/aci` | [[ACI AC97]] |
| CPU interpreter and oracle | `src/cpu/p6` | [[CPU and Fast Mode]] |
| Runner and tools | `src/ui`, `src/tools`, `tools` | [[Debugging and Tooling]] |

Boot, as the firmware drives this machine, is described on [[Boot Process]].
