# Debugging and Tooling

Everything here is headless. The emulator has no window yet, and the tools were built to make bring-up observable without one: a runner that prints what the firmware did, a trace facility that stamps every line with the timeline, a capture format that lets the renderer be developed offline, and a gate that keeps every push honest. This page documents each tool and the lessons about tooling that cost time.

## The headless runner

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
| `--smc-scratch N` | The SMC scratch flags the kernel reads at boot |
| `--seconds N` | Run for N seconds of host time (default 5) |
| `--until EVENT` | Stop early at a milestone: `rom-hidden`, `bootloader`, `kernel` |
| `--trace LIST` | Comma-separated trace categories (below) |
| `--trace-file FILE` | Write the trace there instead of stderr |
| `--rtc-time UNIX` | Fix the clock's start for a deterministic run |
| `--dump-ram FILE` | Write the guest RAM to FILE when the run ends |
| `--capture FILE` | Write a pushbuffer capture for offline replay |
| `--version`, `--help` | |

Exit status: 0 on a finished run, 1 when the machine could not be set up (a missing file, no KVM), 2 on a usage error or an unknown option, trace category or milestone.

### The end-of-run report

After the run the runner prints what happened, in a form that tests and humans both read:

- Why it stopped (time limit, milestone, CPU stopped, power off), with host and guest time.
- The milestones with their guest times: ROM hidden, SMC challenge, second-stage loader, kernel image, power off.
- The kernel's version, read from its image in guest RAM, and whether the EEPROM was generated.
- The POST codes seen (usually none).
- CPU exit counters by reason, MMIO, port, HLT and interrupt-window exits, interrupts injected by vector, kicks and EINTR exits.
- SMBus transactions, GPU register traffic, vertical blanks, FIFO method count, semaphore releases and notifies, any pushbuffer error.
- The audio processors: frames run, cycles used (last and maximum), DMA transfers and bytes, the FIFO 0 current pointer, and any problem the core reported; the voice engine: voices turned on and retired, front-end traps, whether the front end is trapped now, and FECTL, status and enable; the AC'97 controller's register traffic.
- IDE command, sector and unlock counters; the drive's lock state; DVD packet count.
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
| `apu` | APU register traffic, voice methods, front-end traps |
| `aci` | AC'97 controller register traffic and descriptor activity |

`--trace-file` keeps a trace out of the terminal for long runs. Combine `--seconds`, `--until` and `--rtc-time` for a deterministic bounded trace.

## Milestones

The machine loop polls device state and two RAM markers and stamps the guest time when each is first seen: the boot ROM hidden (the LPC hide bit), the SMC challenge answered, the second-stage loader's signature in RAM, the kernel's executable header in RAM, and a power-off request. `--until` ends the run at one of them. A milestone in a band is the project's coarsest regression test (see [[Boot Process]]).

## Capture and replay

`--capture FILE` records the GPU's command stream and the RAM it needs; `mv-pbcap` reads it. Both are described on [[NV2A GPU]]. The commands:

```
mv-pbcap summary FILE
mv-pbcap methods FILE
mv-pbcap replay FILE [N]
mv-pbcap shaders FILE FRAME DRAW
mv-pbcap render FILE DIR [N]
```

`summary` and `methods` check the stream itself; `replay` runs the Kelvin state machine; `shaders` prints one draw's state and generated GLSL; `render` runs the Vulkan renderer and writes a PNG per surface a frame touched plus the scanout surface. A capture holds RAM pages, including kernel code, so it is never committed; `*.mvcap` is ignored.

The boot animation's faces are dim; brighten a copy of a PNG with an image tool to look at it. The original is never edited.

### MV_RENDER_DEBUG

A comma-separated list of overrides read when the renderer is created:

| Switch | Effect | Use |
|---|---|---|
| `flat` | White fragments | If a flat render shows the shape, the geometry is right and the combiners give black; if nothing shows, nothing rasterises |
| `nodepth` | Depth test and write off | Separates a depth-state fault from a geometry fault |
| `nocull` | Culling off | Separates a winding or cull-mode fault from a projection fault |
| `noblend` | Blending off | Separates a blend-state fault from a colour fault |

A draw that is invisible even under `flat` is either outside the target or clipped by the host rasteriser; moving the viewport in a throwaway probe tells the two apart.

## The offline probe technique

When a processor misbehaves, a small throwaway program linked against the core library drives it offline against captured RAM and logs its peripheral traffic, with values, frame by frame. That is how the DSP's register-form MOVEP direction was found: the audio program's DMA pointers never appeared in the logged writes, only the first list ran. Reading what the kernel does at the hardware boundary (the wait it spins on, the interrupt bits its handler requires) was done on the person's own dump by observation; nothing of the firmware is reproduced.

## Tests

The suite is GoogleTest (more than sixty unit tests), covering the clock and scheduler, the bus and PCI, the interrupt controllers, timer and clock, SMBus, the EEPROM and crypto primitives, the pushbuffer walker, the capture format, the Kelvin state machine, both shader translators, the vertex-program interpreter, the texture decoder, the Vulkan renderer, and the DSP decoder, core and DMA engine. Tests that need a capture or a Vulkan device skip when they are absent.

Rules the tests follow:

- **Timing checks are bands**, with a floor and a ceiling.
- **A control must fail when the fault is planted.** Where a test claims a refusal (an unlock refused, a nonsense shader refused), the test also proves the refusal fires.
- **Observation code does not change state.**
- **Every new test is run twice** before it is trusted, and a test that would touch real user data does not exist: tests use temporary files and, for the machine, isolated state.
- **Windows and Linux both run the suite.** A failed test is re-run once on its own in CI; passing the second time marks it flaky (a warning) and failing twice fails.

### The boot smoke test

`tests/boot/boot-smoke.sh BUILD_DIR` boots a real boot ROM and flash image for two seconds of host time with a fixed clock, then checks the milestones against their bands (see [[Boot Process]]), the interrupt rate (950 to 1050 injected timer interrupts per second) and the final register state (protected mode, the instruction pointer in the kernel's range). It reads the paths of the dumps from an untracked file and **skips** (exit 77) when the file, the dumps or `/dev/kvm` are missing. CI has no dumps and never will; the gate is where it runs.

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
