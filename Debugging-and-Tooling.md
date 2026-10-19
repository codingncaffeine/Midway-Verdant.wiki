# Debugging and Tooling

The emulator runs in a window or as a library, but the tools were built to make bring-up observable without looking at a screen: a runner that prints what the firmware did, a trace facility that stamps every line with the timeline, a capture format that lets the renderer be developed offline, a headless libretro host, profiling and per-frame cost instruments, and a gate that keeps every push honest. This page documents each tool and the lessons about tooling that cost time.

## The runner

```
midway-verdant --mcpx FILE --bios FILE [options]
```

| Option | Meaning |
|---|---|
| `--mcpx FILE` | The 512-byte MCPX boot ROM dump (required) |
| `--bios FILE` | The flash image: 256 KiB, 512 KiB or 1 MiB (required) |
| `--eeprom FILE` | A 256-byte EEPROM image; generated there from the kernel's key when missing |
| `--hdd FILE` | A raw hard-disk image (8 GiB retail layout); no drive on the cable without it |
| `--hdd-unlocked` | Present the disk unlocked instead of locked with the EEPROM's key |
| `--dvd FILE` | A game disc image (XISO or full dump) in the DVD tray |
| `--create-hdd FILE` | Write a blank 8 GB retail-layout drive and exit |
| `--smc-scratch N` | The SMC scratch flags the kernel reads at boot |
| `--cpu kvm\|p6` | The CPU: the hardware-virtualised fast mode (default) or our interpreter |
| `--oracle` | With `--cpu p6`: check every instruction against a KVM vCPU and report divergences |
| `--gpu` | Render the console's graphics live on the host's Vulkan device |
| `--window` | Show the scanout in an SDL3 window (Escape or closing it ends the run); the first gamepad or the keyboard drives pad 1 |
| `--snapshots DIR` | With `--window`: save what the window shows every 2 seconds as a BMP |
| `--scanout-pngs DIR` | Save the scanout as a PNG every 15th vblank, named by guest milliseconds |
| `--luma-log FILE` | The scanout's guest time and mean luma at every vblank, to line a run up against a recording |
| `--press B@FROM-TO` | Hold a button on pad 1 over a range of vblanks (`a b x y black white lt rt start back up down left right`), so a headless run reaches menus and gameplay |
| `--seconds N` | Run for N seconds of host time (default 5) |
| `--guest-seconds N` | Stop after N seconds of the console's own time |
| `--speed S` | Keep the console's time to S times the host clock (default 1; 0 as fast as the host allows) |
| `--guest-clock cputime\|wall`, `--fast-cpu-scale K` | The fast mode's timeline (see [[CPU and Fast Mode]]) |
| `--until EVENT` | Stop early at a milestone: `rom-hidden`, `bootloader`, `kernel` |
| `--reset-at S` | Press the front-panel reset S seconds in (a warm reboot) |
| `--trace LIST` | Comma-separated trace categories (below) |
| `--trace-file FILE` | Write the trace there (buffered, so traced runs keep the guest's timing) instead of stderr |
| `--rtc-time UNIX` | Fix the clock's start for a deterministic run |
| `--dump-ram FILE` | Write the guest RAM to FILE when the run ends |
| `--capture FILE` | Write a pushbuffer capture for offline replay |
| `--watch HEX,...` | Log every change of these physical RAM words |
| `--break-eip HEX,...` | Log the registers and stack the first time execution reaches an address (hardware breakpoints in the fast mode, up to 4) |
| `--break-mmio ADDR[=VALUE][*N]` | Log the registers and stack at a guest write to a device register |
| `--break-smbus AA:CC` | Log the registers and stack when SMBus address AA gets command CC written |
| `--version`, `--help` | |

The break instruments log the CPU registers and the stack (with a page walk); a `--break-eip` report also gives CR3 and the code bytes around the instruction pointer (48 either side, read through the guest's page tables, for disassembling offline), and `MV_WATCH_AT_BREAK=REG+HEX[*N]` arms a hardware write watch on a register plus an offset once the break is reached, logging every write there with the writer's registers and stack. Together they find what a stalled title waits on.

Exit status: 0 on a finished run, 1 when the machine could not be set up (a missing file, no KVM), 2 on a usage error or an unknown option, trace category or milestone.

### The end-of-run report

After the run the runner prints what happened, in a form that tests and humans both read:

- Why it stopped (time limit, milestone, CPU stopped, power off), with host and guest time.
- The milestones with their guest times: ROM hidden, SMC challenge, second-stage loader, kernel image, power off.
- The kernel's version, read from its image in guest RAM, and whether the EEPROM was generated.
- The POST codes seen (usually none).
- CPU exit counters by reason, MMIO, port, HLT and interrupt-window exits, interrupts injected by vector, kicks and EINTR exits.
- SMBus transactions, GPU register traffic, vertical blanks, FIFO method count, semaphore releases and notifies, any pushbuffer error.
- The audio processors: frames run (the EP's too), cycles used (last and maximum), DMA transfers and bytes, the bytes each processor moved through each FIFO with the rings' registers, and any problem the core reported; the voice engine: voices turned on and retired, front-end traps, whether the front end is trapped now, and FECTL, status and enable; the mix's peak; the AC'97 controller's register traffic.
- IDE command, sector and unlock counters; the drive's lock state and, for each drive, its status, error and last command, with the bus master's state (a command still in flight is visible); DVD packet count.
- With `--gpu`: the scanout registers (where the display reads: start, size, pitch, depth), every render target, why draws were skipped, mid-frame submits, and the pusher's host time on the CPU thread.
- The CPU registers and the PIC and PIT state.
- Unmapped MMIO pages and ports with read/write counts: the first place to look when the firmware does something the model does not yet cover.
- The capture's size when `--capture` was given.

The unmapped-access list is the most useful single instrument. A firmware that polls an address nothing answers shows up there as a count; the fix is usually to add the register, and the trace says what the firmware expects.

## Trace categories

`--trace LIST` takes any of these, or `all`. Each line carries the timeline cycle, the category and the text.

| Category | Events |
|---|---|
| `post` | Writes to port 0x80 |
| `pci` | Configuration space reads and writes, including functions that do not exist |
| `smbus` | Every SMBus transaction with slave, command and data |
| `mmio` | Accesses to unknown or logged memory-mapped registers |
| `pio` | Accesses to unknown or logged ports; IDE commands; PM block writes |
| `irq` | Interrupt acknowledges and injected vectors |
| `flash` | Flash and boot ROM events, including ignored flash writes |
| `cpu` | Backend events: reset state, exits, faults |
| `boot` | Boot-chain milestones recognised from behaviour; SMC events; EEPROM generation; disk lock state |
| `timer` | PIT and RTC programming |
| `gpu` | NV2A register traffic and the method stream (capped at 200,000 lines) |
| `apu` | APU register traffic, voice methods, front-end traps, every FIFO write and the frame clock; the playing voices twice a second; each VOICE_ON with its buffer's level, peak and zero crossings; each release with its rates, envelope phases and level; the RMS level of every mix bin that carried sound and of what the GP and EP wrote; where a stereo sound turns mono |
| `aci` | AC'97 controller register traffic and descriptor activity |
| `usb` | Per-transfer-descriptor and register lines of the host controllers |

`--trace-file` keeps a trace out of the terminal for long runs. A libretro core run takes `MV_TRACE=apu,boot,...` and `MV_TRACE_FILE` instead. Combine `--seconds`, `--until` and `--rtc-time` for a deterministic bounded trace.

## Milestones

The machine loop polls device state and two RAM markers and stamps the guest time when each is first seen: the boot ROM hidden (the LPC hide bit), the SMC challenge answered, the second-stage loader's signature in RAM, the kernel's executable header in RAM, and a power-off request. `--until` ends the run at one of them. A milestone in a band is the project's coarsest regression test (see [[Boot Process]]).

## Capture and replay

`--capture FILE` records the GPU's command stream and the RAM it needs (the pusher then runs inline); `mv-pbcap` reads it. Both are described on [[NV2A GPU]]. The commands:

```
mv-pbcap summary FILE
mv-pbcap methods FILE
mv-pbcap replay FILE [N]
mv-pbcap draws FILE FRAME
mv-pbcap textures FILE FRAME DRAW DIR
mv-pbcap shaders FILE FRAME DRAW
mv-pbcap render FILE DIR [N [FIRST_PNG [STRIDE]]]
```

`summary` and `methods` check the stream itself; `replay` runs the Kelvin state machine; `draws` lists one frame's draws; `textures` writes the textures one draw samples; `shaders` prints one draw's state and generated GLSL; `render` runs the Vulkan renderer and writes a PNG per surface a frame touched plus the scanout surface, and prints the renderer's time by part, its submissions and its GPU waits. A capture holds RAM pages, including kernel code, so it is never committed; `*.mvcap` is ignored.

Replaying the same capture through the renderer before and after a change and comparing every scanout surface is the regression check for renderer work: the performance changes described on [[NV2A GPU]] were each held to byte-identical pictures on replayed captures of several titles.

### MV_RENDER_DEBUG

A comma-separated list of overrides read when the renderer is created. The full table (`flat`, `nodepth`, `nocull`, `noblend`, `nofog`, `flipfront`, `drawid`, `showv0`, `skipblend`, `shadow1`, `noshadow`, `white:N`, `texlog`, `texdump`, `vshdump`, `roundtrip`) is on [[NV2A GPU]]. Each separates one class of fault from the rest: a flat render that shows the shape means the geometry is right and the combiners give black; `white:N` replaces the results of the texture stages in bitmask N with white before the combiners and finds which stage carries a fault; `drawid` paints each draw's index into the frame and lists the indices with their state.

## Live instruments

**Per-frame cost log.** `MV_FRAME_LOG=FILE` writes a line per `retro_run` with where the frame's host time went, sampled while the CPU holds at the vblank: the period between frames, the wait, the vCPU's time in the guest, exit handlers, device events, pacing, the pusher and the renderer's parts (draws, vertex fetch, textures, uploads, submits and waits, write-backs), the setup engine, the wait for the processors' thread, counts (draws, decodes, write-backs, GPU waits, flips) and the host time in disc and disk image I/O. It is what found the costs the performance work removed.

**Sampling profiler.** `MV_PROFILE_EIP=1` samples where the guest is at every kick and prints the hottest addresses when the CPU thread ends: it finds spin loops that make no exits. With the FIFO thread it also profiles the samples taken while the thread had work. A sampling profiler that is not the core's parent can attach to a libretro host started with `MV_ALLOW_PROFILER=1` (otherwise Yama's `ptrace_scope` 1 allows only ancestors). The scheduler keeps the host time spent inside each event's handler, by event name, with the count of firings.

**The unload report.** When the libretro core unloads a game it logs how much console time ran, the frames rendered and the display flips (the frame rate the console actually showed), and the voices the sound started, in order (a cue the console never reached shows as a missing voice). It also reports, as counters and host times:

- the guest's first `HLT` with interrupts off (how the kernel stops after a bug check), with registers and stack, so a title that crashed shows its bug-check code and arguments instead of looking like a hang;
- the registers read most with the last value read (a title spinning on one shows at once, where a trace changed the timing enough to hide it), and what ends each pusher run's overlap window;
- the renderer's share of the pusher's time (draws and their parts, shader compiles, submits and fence waits, write-backs and device copies), write-backs by cause, targets sampled in place, depth conversions, kept textures, skipped draws, the renderer's notes, and shader-cache hits;
- the host time inside each device event and the APU frame's parts (setup engine, GP, EP), the time the machine waited for the processors' thread, idle-voice reports and memory fences;
- the kernel's idle-loop addresses with their hits and halts, the guest clock's accounts and the TSC against it (including the short exits' wall time beyond their CPU time), and per-pad poll, report and class-request counts;
- the host time spent in disc and disk image I/O.

**Voice instruments.** `MV_DEBUG_VOICES=41,4a` mixes only the listed voices; `MV_DEBUG_VOICE_DUMP=HEX` writes that voice's buffer, as the engine decodes it, to a WAV at the rate its pitch plays it. `MV_DEBUG_GP_FRAME=N` and `MV_DEBUG_EP_FRAME=N` (and `MV_DEBUG_EP_RUNS=K`) trace one processor frame (instructions, DMA blocks, the pointer table); `MV_DEBUG_GP_SNAPSHOT=N` writes the GP's whole state before APU frame N.

**Switches for controls.** `MV_FIFO_THREAD=0` runs the pusher inline, `MV_FIFO_LEAD_US` sets the FIFO thread's lead, `MV_APU_THREAD=0` runs the audio processors inline, `MV_IDLE_SKIP=0` lets the kernel's idle loop spin, `MV_IDLE_RETRAP=0` keeps the old report-once idle protocol, `MV_DEBUG_NO_WRITE_TRACKING=1` turns page tracking off, `MV_GUEST_CLOCK` and `MV_FAST_CPU_SCALE` set the fast mode's timeline, `MV_VK_VALIDATE=1` enables the Vulkan validation layers. Each exists so that a suspected cause can be switched off and the run compared with the same run unchanged.

## Other tools

**`mv-retro-host`** is a headless libretro frontend for testing the core the way a frontend drives it: `mv-retro-host CORE.so SYSTEM_DIR [GAME] --frames N` plus `--png-every K DIR [--png-from N --png-to M]` (pictures of chosen frames), `--press BUTTON@FROM-TO` (RetroPad buttons held over frame ranges), `--option KEY=VALUE` (core options: `midway_verdant_pads`, `midway_verdant_drive`, `midway_verdant_pipeline`), `--wav FILE` (the core's audio as a 48 kHz stereo WAV), `--frontend-ms N` (spend N ms after each frame, as a frontend presenting it would) and `--realtime` (call `retro_run` no faster than the core's frame rate, as a display-synced frontend does). It reports audio frames per call and the number of `retro_run` calls slower than one and than two frame times, the hitches a frontend would show.

**`mv-dsp-bench SNAPSHOT FRAMES [--check|--hist]`** runs a snapshot of the APU's global processor (written with `MV_DEBUG_GP_SNAPSHOT`) for a number of frames inside the real processor wrapper (DMA memory reads as zeros): it times the compiled and the reference execution path, compares their whole state after every frame with `--check`, or lists the busiest program addresses with `--hist`.

**`mv-fatx ls|get IMAGE PARTITION ...`** reads files out of a hard-disk image's FATX partitions (see [[IDE and Storage]]), which is how a test program's results and a title's saves are read off the drive.

## The offline probe technique

When a processor misbehaves, a small throwaway program linked against the core library drives it offline against captured RAM and logs its peripheral traffic, with values, frame by frame. That is how the DSP's register-form MOVEP direction was found: the audio program's DMA pointers never appeared in the logged writes, only the first list ran. Reading what the kernel does at the hardware boundary (the wait it spins on, the interrupt bits its handler requires) was done on the person's own dump by observation; nothing of the firmware is reproduced.

## Tests

The suite is GoogleTest (about two hundred unit tests), covering the clock and scheduler, the bus and PCI, the interrupt controllers, timer and clock, SMBus, the EEPROM and crypto primitives, the pushbuffer walker, the capture format, the Kelvin state machine, both shader translators, the vertex-program interpreter, the texture decoder, the 2D engine, the video overlay, the Vulkan renderer, the DSP decoder, core (both execution paths) and DMA engine, the APU, the AC'97 controller, IDE and the disc images, USB, the network controller, the guest clock, the P6 core, and the RetroPad mapping (every control pressed alone moves exactly its Xbox control's byte or bit). Tests that need a capture or a Vulkan device skip when they are absent.

Rules the tests follow:

- **Timing checks are bands**, with a floor and a ceiling.
- **A control must fail when the fault is planted.** Where a test claims a refusal (an unlock refused, a nonsense shader refused), the test also proves the refusal fires.
- **Observation code does not change state.**
- **Every new test is run twice** before it is trusted, and a test that would touch real user data does not exist: tests use temporary files and, for the machine, isolated state.
- **Windows and Linux both run the suite.** A failed test is re-run once on its own in CI; passing the second time marks it flaky (a warning) and failing twice fails.

### The boot smoke tests

`tests/boot/boot-smoke.sh BUILD_DIR` boots a real boot ROM and flash image for two seconds of host time with a fixed clock, then checks the milestones against their bands (see [[Boot Process]]), the interrupt rate (950 to 1050 injected timer interrupts per second) and the final register state (protected mode, the instruction pointer in the kernel's range). It reads the paths of the dumps from an untracked file and **skips** (exit 77) when the file, the dumps or `/dev/kvm` are missing. CI has no dumps and never will; the gate is where it runs.

`tests/boot/av-smoke.sh BUILD_DIR [--load] [--write-baseline]` checks the boot animation's pace and sound through the libretro core the way a frontend runs it: 720 frames (12 seconds of console time) headless, then the closing jingle's voice started, the animation rendered within 2 percent of the frames of a run of the same length without the GPU, and, against a stored baseline, the sound's level in every second within 1 dB. With `--load` the core runs pinned to two cores with four busy loops on them: because guest time is the virtual CPU's work, the same checks must pass under host load. It skips without the console files.

## The gate and the push flow

Two scripts keep the main branch always buildable and always green.

**`tools/gate.sh [N]`**, before a push: a fresh Release configure and build with warnings as errors; the content scan over every tracked file; the scan controls; then the whole test suite the way CI runs it, N times (default 2), pinned to two CPUs. The pinning is deliberate: CI runners have two to four CPUs, and a thirty-two-thread development machine hides interleavings they see. It prints `GATE PASSED` or `GATE FAILED` and keeps logs. It is meant to run in the background while work continues.

**`tools/push.sh [COMMIT]`**: runs the scans (content and identity audit), pushes the commit to a `gate` branch, waits for CI to run it on **Linux and Windows**, and moves the main branch to it only if the run is green. A red run prints the failed jobs and the failing assertions and leaves main as it was. The run's own conclusion decides, not the watcher's exit code, because a transient server error mid-watch ends the watch early.

One commit is made per finished system; commits stay local; one gate and one push per batch.

### CI

The workflow runs on pushes to main and the gate branch and on pull requests: Linux (GCC 14) and Windows (MSVC) each configure and build with warnings as errors, run `tools/ci-test.sh`, and the Linux job also runs the scan controls. Content and identity are checked before push.

## The content and identity scans

- **`tools/precommit-scan.sh`** refuses console dumps and game data by extension, by magic bytes, by exact size, by known hash, personal patterns and conversational wording; see [[Clean-Room Methodology]] for what each check looks for. It runs on the staged changes by default, on every tracked file with `--all`, and on named files with `--files`. Exit 0 is clean, 1 is a finding, 2 means the scan could not run (and it never reports clean in that case).
- **`tests/tools/scan-controls.sh`** plants one of each forbidden kind of file and requires a refusal for every one, and a pass for a clean file.
- **`tools/identity-audit.sh`** checks every author and committer in local and remote history against the project identity.

## Gotchas learned

Build and toolchain:

- **MSVC is stricter than GCC.** An `std::optional<u8>` built from an `int` does not compile on MSVC; `<span>` and `<string>` must be included where they are used rather than reached transitively. Secure-CRT warnings are switched off and external-header warnings muted for MSVC.
- **`-Wextra` casts.** `cond ? enum_value : 0u` needs an explicit cast.
- **Vulkan struct initialisation.** The API's idiom (`VkFoo x{VK_STRUCTURE_TYPE_...}` with the rest zeroed) trips `-Wmissing-field-initializers`, and `VK_MAKE_API_VERSION` trips `-Wold-style-cast`. Both are silenced on the Vulkan files only, so the rest of the tree keeps the strict flags.
- **glslang's SPIR-V header** is at `glslang/SPIRV/...` in an installed package and `SPIRV/...` in the source tree; the build looks for both.
- **The KVM header is not ISO C++** (flexible array members), so that one file is built without `-Wpedantic`.
- **Windows refuses to delete a file a reader still holds.** Close capture readers before removing the file, and make a failed open leave no handle behind.

Instruments:

- **Test encodings by hand carefully.** For the DSP, an immediate short move puts its data in bits 15-8; a branch to itself is displacement zero.
- **An instrument must not mutate what it observes**, or the observation is of the instrument.
- **Tests never touch a real profile or the desktop.** Machine runs use scratch disk copies and temporary state; GUI-capable runs go under a virtual display and a private message bus that activates nothing; audio goes to a null sink.
- **A scan that cannot see the fault is worse than none.** Hence the planted controls.
