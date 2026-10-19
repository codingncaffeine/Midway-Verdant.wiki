# NV2A GPU

The NV2A is the console's graphics processor and northbridge: an NV20-family ("Kelvin") GeForce 3 derivative at 233.333 MHz sharing the 64 MiB of system RAM with the CPU (unified memory). It sits behind the AGP bridge on PCI bus 1 (function 1:0.0, see [[PCI and Memory Map]]). This page documents the GPU as the project has built it: the register file and the blocks the firmware touches, the pushbuffer walker and its FIFO thread, the capture format, and the pipeline that turns the command stream into pictures (Kelvin state machine, vertex-program and register-combiner translators, texture decoder, Vulkan renderer), both live and in the offline replay tool.

## What is live and what is offline

| Piece | In the running machine (`--gpu`, and the libretro core) | Offline (`mv-pbcap`) |
|---|---|---|
| Register file, interrupts, PTIMER, retrace and raster line | Yes | - |
| FIFO pusher: RAMHT lookups, DMA objects, pushbuffer walk | Yes, on a FIFO thread | Replays a capture |
| Notifier writes, semaphore releases, flip stalls, reports | Yes | - |
| Kelvin state machine | Yes | Yes |
| Vertex-program and combiner translators, texture decoder | Yes | Yes |
| 2D engine (surfaces, image blit) | Yes | Yes |
| Vulkan renderer | Yes | Yes |
| Scanout (with the video overlay and colour table) | Window, libretro core, PNG instruments | PNG files |
| Method capture (`--capture`) | Writer | Reader |

Without `--gpu` the GPU is a register store with the pushbuffer walker, notifier and semaphore execution and nothing is drawn; the picture is then only what the CPU writes into the frame buffer. With `--gpu` (always on in the libretro core) the walker feeds every Kelvin method to the state machine as the stream is consumed, a frame ends at each semaphore release, and render targets reach guest RAM when something reads them (see "The live renderer" below). The offline tool replays a capture through the same code, which makes a rendering fault reproducible without the console files.

## Register blocks

BAR0 is a 16 MiB block. The firmware first places it at an early address during the boot ROM's initialisation script and later moves it to its final address (see [[PCI and Memory Map]]); the device follows its BAR. Offsets from BAR0:

| Block | Offset | Registers used by the firmware (as modelled) |
|---|---|---|
| PMC | 0x000000 | BOOT_0 (chip identity), INTR_0 0x100 (read-only aggregate), INTR_EN_0 0x140, ENABLE 0x200 |
| PFIFO | 0x002000 | INTR 0x2100 and INTR_EN 0x2140, RAMHT 0x2210, RAMFC 0x2214, RUNOUT_STATUS 0x2400, CACHES 0x2500, CACHE1 PUSH0 0x3200, PULL0 0x3250, STATUS 0x3214, DMA_PUSH 0x3220, DMA_INSTANCE 0x322C, DMA_PUT 0x3240, DMA_GET 0x3244 |
| PTIMER | 0x009000 | INTR 0x9100, INTR_EN 0x9140, NUMERATOR 0x9200, DENOMINATOR 0x9210, TIME_0 0x9400, TIME_1 0x9410, ALARM_0 0x9420 |
| PFB | 0x100000 | 0x100410 (write-buffer-cache command, bit 16) |
| PGRAPH | 0x400000 | INTR 0x400100 (write one to clear), INTR_EN 0x400140, RDI index/data 0x400750/0x400754, PATT_COLOR0 0x400B10, the per-subchannel object cache and CTX_SWITCH1-5 |
| PCRTC | 0x600000 | INTR 0x600100 (write one to clear), INTR_EN 0x600140, START 0x600800, RASTER |
| PRMCIO | 0x601000 | CRTC index/data 0x6013D4/0x6013D5, input status 1 at 0x6013DA |
| PRAMDAC | 0x680000 | PLL coefficient registers 0x680500/0x680504/0x680508 read back what was written; general control (16-bit scanout format); the colour table ports 0x6813C7-0x6813C9 |
| PRAMIN | 0x700000 | Instance memory: RAMHT, RAMFC and object instances |
| USER | 0x800000 | Channel 0 DMA_PUT 0x800040 and DMA_GET 0x800044 (a GET write reaches the pusher), the reference counter |

The 16 MiB window is one flat array of words indexed by byte offset, PRAMIN included, read and written in place. Everything not listed is a plain remembered register: writes are stored, reads return the stored value, all accesses are traced in the `gpu` category.

### Behaviours the firmware polls for

These are the answers the boot chain needs; each is a case where the model had to be taught by the firmware (see the ledger).

- **Chip identity.** PMC BOOT_0 identifies the chip as the retail revision A2, which the BIOS X-codes clock at 233 MHz. The firmware accepts it. Documented; not yet confirmed against hardware.
- **PFB command bit.** A write setting bit 16 of 0x100410 starts a frame-buffer cache operation and the bit clears when the operation finishes. The model completes it at once. The kernel waits on this.
- **Idle waits.** Before and between submissions the kernel reads PFIFO INTR, CACHE1 STATUS bit 4 (empty), RUNOUT STATUS bit 4 (empty), PGRAPH INTR and PMC INTR and expects them to show idle. With the pusher on its own thread (below), the registers that report its progress or idleness (GET, the reference counter, CACHE1 status, DMA_PUSH, runout, PGRAPH status and the pattern colour register) wait until it has finished what it was given, so a polling guest sees what it would see with the pusher inline; every other register reads live state. The register 0x2080 (PFIFO delay) is also read.
- **Retrace and raster line.** The kernel polls the CRTC input-status register (0x6013DA) for the vertical-retrace bit (bit 3; bit 0 is display-inactive). The model produces a retrace window at the start of every frame period: 20 of 262 lines of a 59.94 Hz frame. PCRTC_RASTER counts the scanline through the frame, for titles that wait for the vertical blank by polling it. The window length is an approximation.
- **Display-mode latch.** Software's toggle of the display-mode latch is acknowledged at the next vblank.
- **Vertical blank interrupt.** A per-frame event raises PCRTC INTR bit 0; PMC INTR_0 aggregates it with the other sources (bit 8 PFIFO, 12 PGRAPH, 16 PVIDEO, 20 PTIMER, 24 PCRTC), and the line to the interrupt controller (IRQ 3) is `INTR_EN_0 bit 0 AND any aggregate bit`. Status registers are write-one-to-clear.
- **PTIMER.** The counter is derived from the master timeline: GPU cycles (233.333 MHz = 700/3 MHz, so one GPU cycle is exactly 22/7 CPU cycles) scaled by DENOMINATOR over NUMERATOR. TIME_0 holds the low 27 bits shifted left five; TIME_1 the upper bits; writes to either move the counter. ALARM_0 raises PTIMER INTR bit 0 when TIME_0 next reaches it, as a scheduler event on the guest clock rescheduled by every alarm, rate, time and enable write. The rate relation is documented, not yet confirmed by trace.
- **Registers software reads back.** The puller's SET_REFERENCE (method 0x50) writes CACHE1_REF, which the USER window reads back, and a DMA_GET write through the USER window reaches the pusher. DMA_CTL reads its translation-valid bit and the RAMDAC's PLL test counter its four lock bits. SET_OBJECT fills PGRAPH's per-subchannel object cache and each method copies its subchannel's entry into CTX_SWITCH1-5, where software-method handlers read the class. The pattern class's SET_MONOCHROME_COLOR0 (class 0x44, method 0x310) lands in PGRAPH PATT_COLOR0 (0x400B10): Direct3D pushes a value through it and polls the register to know the engine has reached that point.
- **Flip stalls.** The 3D class's flip indices (read, write and modulo, in PGRAPH SURFACE) count: FLIP_INCREMENT_WRITE advances the write index, FLIP_STALL holds the puller while the next buffer is the one on the screen, and the display's write of bit 1 to PGRAPH INCREMENT advances the read index and lets it go on, as titles double- and triple-buffer.
- **Reports.** GET_REPORT writes its 16-byte report (the timer, a count, status done) through the report DMA object. The count says every pixel passed, because there are no occlusion queries yet.
- **Display.** The CRTC register file gives the scanout's start (27 address bits), width, height and pitch. A 16-bit front buffer (R5G6B5 or X1R5G5B5 by the RAMDAC's general control bit 12) is widened for the window, the libretro core and the scanout pictures. The VGA-style colour table behind ports 0x6813C7-0x6813C9 is modelled and every scanout pixel goes through it, before the video overlay. The PVIDEO overlay (YUV 4:2:2 to RGB, scaled, optionally colour-keyed) is drawn over the frame; a STOP request clears the buffers in use.

## FIFO: RAMHT and DMA objects

### Handles to objects

A method on a channel names an object by a handle; the hardware resolves it through the **RAMHT** hash table in instance memory:

- Table base is `(PFIFO_RAMHT & 0x1F0) << 8` in instance memory; the index width is `((PFIFO_RAMHT >> 16) & 3) + 9` bits.
- The hash folds the handle in slices of that many bits by XOR (and mixes the channel number, zero for the only channel the firmware uses).
- An entry is two dwords, `{handle, context}`. A collision is resolved by scanning the table.
- The context's low 16 bits give the instance address in 16-byte units; the object is the four dwords at `instance x 16` in instance memory. Context type bits distinguish DMA and software objects from graphics objects.

Every object the boot animation's stream binds resolved through this path.

### DMA objects

A DMA object (class 0x02, 0x03 or 0x3D) is three dwords: the class with an adjust field in the high bits of dw0, the limit in dw1, the frame address and flags in dw2. The base is `(dw2 & 0xFFFFF000) | adjust`; the limit is the last valid offset. The model treats the base as a physical address. The pushbuffer's own DMA object spans RAM from physical zero, so PUT and GET behave as physical addresses.

### Graphics objects bound by the boot animation

| Subchannel | Class | Role |
|---|---|---|
| 0 | 0x97 | Kelvin, the 3D engine |
| 2 | 0x39 | Memory-to-memory format |
| 3 | 0x9F | Image blit |
| 4 | 0x62 | 2D surfaces |

Context DMA objects bound by the stream include notifier, vertex A and B, colour, zeta, state, semaphore and report objects, all spanning RAM.

## The pushbuffer walker

The CPU feeds the GPU through a ring of 32-bit words in RAM, reached through the DMA object that PFIFO CACHE1 is bound to. The walker is the pusher and puller's front half.

When DMA_PUT is written (directly or through the channel-0 mirror at 0x800040) or the DMA_PUSH enable is set, the walker runs from GET to PUT, with a guard that bounds the work done per run. Each word is one of:

| Word | Meaning |
|---|---|
| Low two bits `01` | Jump to the dword-aligned target in the word |
| Top bits `001` with low bits clear (old style) | Jump to bits 28:2 |
| Low two bits `10` | Call: push the following address, jump to the target (stack of 64) |
| `0x00020000` | Return |
| Method header | Bits 31:29 type (0 increasing, 2 non-increasing), bits 28:18 count, bits 15:13 subchannel, bits 12:2 method |

Method headers are followed by `count` data dwords delivered one by one to a sink, each with its subchannel, method and value; an increasing header advances the method number by four per dword. An unknown header, a fetch outside the DMA object's limit, a call stack overflow or a return with an empty stack stops the run, records the reason, and leaves GET where it stopped.

The first method on a subchannel (method 0, SET_OBJECT) binds an object; the sink resolves the handle through RAMHT and remembers the class per subchannel.

### Methods the walker executes

Every method goes to the sink. The methods the CPU waits on are executed by the GPU block itself:

- **SET_CONTEXT_DMA_NOTIFIES** (0x180) records the notifier's handle for the subchannel; **NOTIFY** (0x104) writes a 16-byte notifier carrying the PTIMER timestamp at the start of that DMA object.
- **SET_CONTEXT_DMA_SEMAPHORE** (0x1A4), **SET_SEMAPHORE_OFFSET** (0x1D6C) and **BACK_END_WRITE_SEMAPHORE_RELEASE** (0x1D70): the release writes its value to the semaphore address. Titles release a counting semaphore once per frame; the release doubles as the frame marker for the renderer, for capture and for replay.
- **Software methods.** A no-operation carrying data traps PGRAPH and holds the FIFO until software handles it; the walker stops and resumes in the middle of a header.
- **Flip stalls and reports** (see above).

Everything else (class 0x97's state and draws, the 2D classes 0x62 and 0x9F) goes to the Kelvin state machine and the 2D engine. The state machine's method decoder is a table: which of its forms a method takes (a program or constant word, an XF context slot, an array format or offset, a vertex-data or immediate form with its attribute and component, a draw method) is decided once for each of the 2048 method slots, by the same checks in the same first-match order, so a word costs one lookup and a switch.

Tests: `Pushbuffer.DecodesMethodsJumpsCallsAndReturns` and `Pushbuffer.StopsAtAnUnknownHeaderAndOutsideTheDmaObject`.

## The FIFO thread

By default (`MV_FIFO_THREAD=0` runs the pusher inline) the pusher runs on a thread of its own, in the fast mode without a capture:

- The GPU has its own lock, always taken after the machine lock. A kick (a PUT or DMA_PUSH write, a released stall) wakes the thread, which walks in chunks of 128 methods, publishes GET as it goes and lets waiting register accesses in between.
- A read of DMA_GET returns the progress published so far, as the hardware's does; a read that would see the value the last read saw (a poll) waits for the next chunk, outside guest time. The registers that report idleness wait until the thread is idle (see above); writes to the FIFO's own registers other than a kick wait too.
- An interrupt the thread raises is handed to the CPU thread (a flag and a kick) and applied under the machine lock at the next exit. A halted CPU lets the thread finish before it skips time. Timestamps the thread writes take the guest time of the last register access.
- A scheduler event a lead after each kick (`MV_FIFO_LEAD_US`, default 2000 microseconds of guest time) makes the CPU wait for work still in flight, so the GPU never takes longer than that in guest time. The vblank waits for the thread to finish what was queued.
- Write tracking is read on the CPU's thread at the kick. Reading KVM's dirty log from the FIFO thread re-protected pages and flushed the vCPU's TLB under the guest and doubled its CPU time per frame, so the watches the renderer asks for on the thread are queued and applied at the vCPU's next exit, conservatively.

Measured on the project's own runs: a racing title's frame cost fell from 13.45 ms inline to 12.5 ms threaded with the title at 60 frames a second, an on-rails shooter's from 10.2 to 9.4, and a 30-frame racer's from 18.5 to 17.1; a fourth title was unchanged because the audio processors bound it. The boot animation renders every frame of a run (2947 of 2947) with its jingle on time. The thread is not run under ThreadSanitizer (the GPU driver crashes there).

## Capture and offline replay

`midway-verdant --capture FILE` writes a **pushbuffer capture**: the command stream as the walker saw it, plus everything needed to replay it with no console attached. The format is a small binary stream with a magic and a version, then records, each a one-byte type followed by its fields:

| Record | Contents |
|---|---|
| Pages | First page, count, and the 4 KiB pages: RAM contents as of the next pusher run. Written for every page the CPU or a device wrote since the previous run. |
| Method | Subchannel, class and method packed into one dword, then the value |
| Object | The handle and the four instance-memory dwords it resolved to |
| Run | The timeline cycle count, GET and PUT when a pusher run begins |
| Register | Offset and value of a scanout-related write (PCRTC and PRAMDAC blocks) |

Dirty pages come from two places: the hypervisor's dirty log for both RAM slots (direct and alias), and the bus's own record of device writes, merged and coalesced into runs. A capture logs every page the guest writes (the live renderer watches only the pages under textures and render targets; see "The renderer" below), and a capture is written only with the pusher inline. A reader refuses a file with the wrong magic (`Capture.RefusesAForeignFile`). A capture carries RAM contents, including kernel code pages, so it is never committed; `*.mvcap` is ignored by the repository.

`mv-pbcap` reads captures:

| Command | Output |
|---|---|
| `summary FILE` | Pusher runs, methods by class and method, frames (one per 3D semaphore release), draws and clears per frame, pages carried |
| `methods FILE` | Every method as `class method value`, one per line (for diffing against traces) |
| `replay FILE [N]` | Runs the Kelvin state machine over N frames: draws, vertices, primitives, texture and surface formats per frame, fetch errors |
| `draws FILE FRAME` | A per-draw listing of one frame |
| `textures FILE FRAME DRAW DIR` | The textures one draw samples, with their colour and alpha means, written as pictures (every cube face) |
| `shaders FILE FRAME DRAW` | The state, the vertex-program listing and both GLSL shaders of one draw |
| `render FILE DIR [N [FIRST_PNG [STRIDE]]]` | Renders N frames through the Vulkan backend; pictures are written from frame FIRST_PNG, every STRIDE-th frame: every surface a frame touched as `frameNN_ADDRESS.png`, and the scanout surface as `frameNN_scanout.png`. It also prints the renderer's time by part, its submissions and the times the CPU waited for the GPU |

A capture can be replayed through a newer renderer and compared picture by picture with an older one, which is how renderer changes are checked for regressions: every scanout surface of the replayed captures stays pixel-identical across the performance work described below.

Tests: `Capture.RoundTripsEveryRecordType`, `BusDirty.DeviceWritesMarkPagesOnlyWhenTracking`.

## The Kelvin state machine

Class 0x97's methods land in a register file indexed by method number. The state machine also decodes the packed fields of the surface, texture, combiner and transform registers on demand, and hands clears and draws to a render sink. Streaming methods have their own behaviour.

### Streaming memories

- **Vertex program**: `SET_TRANSFORM_PROGRAM_LOAD` (0x1E9C) sets the slot; writes to the `SET_TRANSFORM_PROGRAM` window (0x0B00-0x0B7C) fill four words per instruction and auto-increment the slot. `SET_TRANSFORM_PROGRAM_START` (0x1EA0) sets the entry.
- **Constants**: `SET_TRANSFORM_CONSTANT_LOAD` (0x1EA4) sets the slot; the `SET_TRANSFORM_CONSTANT` window (0x0B80-0x0BBC) fills four words per constant, 192 constants in all. The console's own convention numbers them -96 to 95, so `c[k]` in a program is slot `k + 96`.
- **Execution mode** (`SET_TRANSFORM_EXECUTION_MODE`, 0x1E94): bits 0-1 select fixed function (0) or program (2).

### The XF context

The hardware keeps the fixed-function transform state in the same 192-slot constant file (the public table of "XF context" slots in the register database):

| Slots | Content |
|---|---|
| 0-3 | Composite matrix |
| 4-7 | Projection |
| 8 + 8i, 12 + 8i | Model-view matrix i and its inverse |
| 0x28-0x2F, 0x30-0x37 | Lights, spots |
| 0x38, 0x39 | Eye position, fog |
| 0x3A, 0x3B | Viewport scale, viewport offset |
| 0x3C-0x3F | General constants |
| 0x40 + 8i, 0x44 + 8i | Texgen planes and texture matrix of texture i |

Writes to the fixed-function registers (matrices, `SET_VIEWPORT_SCALE` 0x0AF0, `SET_VIEWPORT_OFFSET` 0x0A20, eye position, fog parameters, texgen planes, texture matrices) are aliased into those slots. This matters: in program mode the viewport registers reach the vertex program **only** through slots 58 and 59 (0x3A, 0x3B).

### Vertex data

- **Array format** (`SET_VERTEX_DATA_ARRAY_FORMAT`, 0x1760 + 4i, 16 attributes): bits 0-3 type, bits 4-7 component count (0 disables the attribute), bits 8-31 stride. Types: 0 D3D colour bytes, 1 signed 16-bit normalised, 2 float, 4 OpenGL-style unsigned bytes, 5 signed 16-bit unnormalised, 6 packed 11/11/10 signed normalised.
- **Array offset** (0x1720 + 4i): bit 31 selects DMA vertex B, otherwise A; the rest is the offset.
- **Draw**: `SET_BEGIN_END` (0x17FC; values 1 points through 10 polygon, 0 end), indexed draws through `ARRAY_ELEMENT16` (0x1800, two 16-bit indices per word) and `ARRAY_ELEMENT32` (0x1808), `DRAW_ARRAYS` (0x1810) ranges, `INLINE_ARRAY` (0x1818) interleaved words.
- **Immediate vertices**: the `SET_VERTEX_DATA` families (4f, 2f, 2s, 4s, 4ub, and the named float, short and byte forms) fill an immediate vertex; a vertex completes on its position's last component.
- **Constant and missing attributes.** An array with a stride of 0 is a constant: every vertex reads its first element. A disabled array attribute (size 0) and an attribute no vertex of an immediate batch sets read the attribute's current value: the last immediate value written, or what the last array or inline draw left (its last vertex; a stride-0 array's first element). The state machine latches that after each draw.
- **Short immediate setters** also set the components they leave out, to those of (x, 0, 0, 1): `SET_TEXCOORDn_2F` gives z = 0 and w = 1, as the 2S forms and `SET_VERTEX_DATA2F` do. The weight setters (`SET_WEIGHT1F` to `4F`, attribute 1) and `SET_FOG_COORD` (attribute 5, the value in all four components) write their attributes.
- `fetch_vertices` resolves a batch to flat float4 attribute arrays and a rebased index list from guest RAM through the vertex DMA objects, honouring their limits; an out-of-range read makes the batch unusable and reports an error.

Tests: `Kelvin.StoresRegistersAndDecodesSurfaceAndTextureFields`, `Kelvin.ProgramAndConstantLoadsAutoIncrement`, `Kelvin.IndexedDrawFetchesArraysFromMemory`, `Kelvin.DrawArraysAndOutOfRangeArraysReportAnError`, `Kelvin.InlineArrayInterleavesEnabledAttributes`, `Kelvin.ImmediateVerticesCompleteOnPosition`, `Kelvin.ClearsAndSemaphoresReachTheSink`.

## Vertex programs

Each program instruction is 128 bits, four little-endian words. An instruction may pair a MAC operation with an ILU operation; both read their operands before either writes.

| Word | Bits | Field |
|---|---|---|
| 1 | 25-27 | ILU op: nop, mov, rcp, rcc, rsq, exp, log, lit |
| 1 | 21-24 | MAC op: nop, mov, mul, add, mad, dp3, dph, dp4, dst, min, max, slt, sge, arl |
| 1 | 13-20 | Constant index |
| 1 | 9-12 | Input attribute index |
| 1 | 8, 0-7 | Operand A negate, swizzle |
| 2 | 28-31, 26-27 | Operand A temporary register, source mux (R, V, C) |
| 2 | 25, 17-24, 13-16, 11-12 | Operand B negate, swizzle, temporary, mux |
| 2 | 10, 2-9, 0-1 | Operand C negate, swizzle, temporary (high) |
| 3 | 30-31, 28-29 | Operand C temporary (low), mux |
| 3 | 24-27, 20-23, 16-19, 12-15 | MAC write mask, MAC/ILU temp destination, ILU write mask, output write mask |
| 3 | 11, 3-10, 2, 1, 0 | Output is a register (else constant), output address, output mux (MAC or ILU), relative addressing with A0, final instruction |

Output registers: 0 position, 3 and 4 diffuse and specular, 5 fog, 6 point size, 7 and 8 back diffuse and specular, 9-12 texture coordinates 0-3. The ILU ops RCP, RCC, RSQ, EXP and LOG take a scalar (the x swizzle replicated). A paired MAC and ILU send the ILU result to R1 or the output; R12 mirrors the output position.

**Layout sources.** The field layout comes from two public decoders that agree (a behaviour read of xemu's table and abaire's public-domain nv2a_vsh_cpu decoder); semantics come from the NV_vertex_program OpenGL extension text plus the Kelvin additions.

### The translator

`vsh_translate` decodes each instruction (and disassembles it for the `shaders` command), then emits a Vulkan GLSL vertex shader with the program's constants in one uniform block and the varyings the fragment side expects. The hardware's arithmetic rules are kept: a product with a zero factor is zero whatever the other factor is; RCC clamps the reciprocal's magnitude to [2^-64, 2^64]; LIT clamps its exponent.

The hardware's program leaves the output position in **screen space**: x and y in pixels, z in depth units, all already divided by w, with w kept for perspective-correct interpolation. The hardware does not apply a viewport after the program. The host rasteriser wants clip space, so the translator's epilogue undoes the conversion (`x' = (2x - W)/W * w`, `y' = (2y - H)/H * w`, `z' = z / zmax * w`) using the render target's size and the depth range. The sign of w carries no meaning once the program has divided (w is often negative for visible geometry in the boot animation's cube-face cameras); a host rasteriser clips w <= 0, so the host gets `|w|`. The 1/16-pixel truncation of screen coordinates is kept.

### The interpreter

`vsh_interpreter` runs the same semantics on the CPU for one vertex. It is an instrument (what does this program do with this vertex?) and an oracle for the translator, never a rendering path. Tests: the interpreter's screen-space epilogue test, `VshInterpreter.PlacesTheBootAnimationsGeometryOnItsTarget` (the animation's geometry lands inside its render target), `Vsh.DecodesWhatTheEncoderWrote`, `Vsh.TranslatesAndCompilesAHandWrittenProgram`, `Vsh.RefusesNonsenseGlslAsAControl`, `Vsh.TranslatesTheBootAnimationsOwnProgram`.

## Pixel pipeline

### Texture stages

`SET_SHADER_STAGE_PROGRAM` (0x1E70) sets five bits per stage. The translator implements the NV20 texture-shader operations as the public NV_texture_shader specification and Direct3D's pixel-shader instructions define them:

| Mode | Operation |
|---|---|
| 0 | None: the stage reads (0, 0, 0, 0) |
| 1, 2, 3 | 2D projective, 3D projective, cube map |
| 4 | Pass-through: the coordinates clamped to [0, 1] become the colour |
| 5 | Clip plane: each component's test from `SET_SHADER_CLIP_PLANE_MODE` (0x17F8); any failing component discards the fragment |
| 6, 7 | Bump environment: (du, dv) from the source stage's blue and green bytes offset the stage's (s, t) through the stage's 2x2 matrix; mode 7 also scales the texel by the source's red times the luminance scale plus offset |
| 8 | BRDF: no public description; the stage reads zero |
| 9, 0xA | Dot-product lookups: 2D texture at the previous stage's dot and its own; replace the fragment's depth with their ratio |
| 0xB | In stage 2, looks the normal itself up, taking stage 3's dot early |
| 0xC, 0x12 | The eye vector (held in the q coordinates of stages 1-3, or from `SET_EYE_VECTOR` for 0x12) reflected about the dot-product normal into a cube map |
| 0xD, 0xE | The dots of stages 1-3 as a volume or cube-map coordinate |
| 0xF, 0x10 | Dependent reads: 2D lookup at the source stage's (alpha, red) or (green, blue) |
| 0x11 | The dot alone |

A dot stage takes the dot product of its (s, t, r) with an earlier stage's colour, mapped first by `SET_DOT_RGBMAPPING`: 0..1, the three minus-one-to-one conventions of a signed byte, the two-16-bit-halves (HILO) form or its hemisphere forms. Modes 0x13 and up are reserved and skip the draw. A projective stage over a depth-format texture becomes a shadow compare. The bump-environment matrix word order and the BRDF mode are not confirmed by any public document.

### Register combiners

The combiner count is in `SET_COMBINER_CONTROL` (0x1E60, bits 0-7, 1 to 8 stages). Per stage, the colour and alpha input control words (`0x0AC0 + 4i`, `0x0260 + 4i`) carry four inputs A B C D of eight bits each: bits 7-5 the mapping (unsigned identity or invert, expand normal or negate, half-bias normal or negate, signed identity or negate), bit 4 the alpha channel select, bits 3-0 the register (zero, constant 0, constant 1, fog, the two vertex colours, texture 0-3, the two scratch registers, and the two derived sources). The output control words (`0x1E40 + 4i`, `0x0AA0 + 4i`) carry the AB, CD and sum destinations, the dot-product flags, the mux flag and the scale/bias operation. Constants are in `0x0A60 + 4i` and `0x0A80 + 4i`, and the final combiner (A B C D, then E F G) in `0x0288` and `0x028C`: `rgb = D + mix(C, B, A)`, alpha from G.

The maths follows the NV_register_combiners specification: inputs mapped, AB and CD products or dot products, sum or mux on r0.a, outputs clamped to [-1, 1]. The translator emits GLSL per stage, plus the alpha test, with the fragment shader's inputs described by a key so equal states share a compiled shader. The alpha test compares the fragment's alpha rounded to 8 bits with the 8-bit `SET_ALPHA_REF`, so EQUAL and NOTEQUAL behave as they do on 8-bit hardware.

### The fixed-function transform pipeline

Execution mode 0 is generated as GLSL from the state: skinning through up to four model-view matrices, the normal into eye space (normalised on request), the eight lights of `SET_LIGHT_ENABLE_MASK` (infinite, local with range and attenuation, spot with the falloff curve), the colour sources of `SET_COLOR_MATERIAL` with the scene ambient and material emission, the specular power curve, local eye and separate specular, texgen per coordinate (eye and object linear, sphere, reflection and normal maps) with the texture matrices, and the fog coordinate per `SET_FOG_GEN_MODE`. The output position goes through the composite matrix, is divided by w and offset by the viewport offset in XF slot 0x3B, the epilogue the program mode's own output also lands in.

Tests: `Psh.ModulateTextureByDiffuseCompiles`, `Psh.UniformsDecodeFactorsFogAndAlphaReference`, `Psh.TranslatesTheBootAnimationsCombiners`.

## Textures

`SET_TEXTURE_OFFSET` (0x1B00 + 0x40i), `FORMAT` (+0x04), `ADDRESS` (+0x08), `CONTROL0` (+0x0C), `CONTROL1` (+0x10), `FILTER` (+0x14), `IMAGE_RECT` (+0x1C), `PALETTE` (+0x20), `BORDER_COLOR` (+0x24).

- **FORMAT**: bits 0-1 context DMA, bit 2 cube map, bit 3 border source, bits 4-7 dimensionality (1, 2, 3), bits 8-15 colour format, 16-19 mip levels, 20-31 log2 width, height and depth.
- **ADDRESS**: wrap U (bits 0-3), V (8-11), P (16-19): repeat, mirror, clamp to edge, clamp to border, clamp.
- **CONTROL0**: bit 30 enable; min and max LOD in 4.8 fixed point; anisotropy; colour key mode.
- **FILTER**: LOD bias (5.8 signed), minify filter (nearest, linear, and the four mipmapped combinations, convolution), magnify filter.

### Colour formats decoded

| Class | Formats |
|---|---|
| 8-bit | Y8, AY8, A8 (white with the byte as alpha), I8 (palettised, A8R8G8B8 palette) |
| 16-bit | A1R5G5B5, X1R5G5B5, A4R4G4B4, R5G6B5, A8Y8, R6G5B5, G8B8, R8B8 |
| 32-bit | A8R8G8B8, X8R8G8B8, A8B8G8R8, B8G8R8A8, R8G8B8A8 |
| Compressed | DXT1, DXT3, DXT5 (4x4 blocks of 8 or 16 bytes) |
| Video | Linear YUV 4:2:2 in both byte orders (YUY2 and UYVY): every two pixels are four bytes with both lumas and one shared U and V, converted with BT.601 video-range arithmetic (the same function the video overlay uses) |
| Depth | 16-bit and 24-bit fixed (the 24-bit form is X8Y24: depth in bits 31-8, stencil below it, the word a Z24S8 surface's write-back stores), linear and swizzled float, 16-bit float with its own range, Y16 |

Most formats exist in a swizzled and a linear variant. Each decodes to one of three host pixel layouts. An unsupported format is refused and the stage samples a placeholder. The A8 form follows the reference emulator's table and is to be confirmed against the pgraph test goldens.

**Swizzle** is a Morton (Z-order) interleave of x, y (and z for volumes), x first, bit by bit up to the longest dimension; once the shorter dimensions are used up, the longer dimension's remaining bits are appended above. The non-square arrangement is documented, not yet confirmed against a known image. **Linear** textures use `IMAGE_RECT` and a pitch (CONTROL1 bits 16-31). Cube faces follow one another at an aligned stride.

Tests: `Texture.SwizzledOffsetsInterleaveXFirst`, `Texture.DecodesASwizzledArgbImageWithMipLevels`, `Texture.DecodesLinearFormatsWithPitchAndPalettes`, `Texture.DecodesDxt1BlocksAndCubeFaces`.

## Surfaces and the Vulkan renderer

### Surfaces

`SET_SURFACE_FORMAT` (0x0208): bits 0-3 colour format (1 X1R5G5B5 variants through 8 A8R8G8B8, 9 B8, 10 G8B8), bits 4-7 depth (1 Z16, 2 Z24S8), bits 8-11 type (1 pitch/linear, 2 swizzled), bits 12-15 anti-aliasing (none, 2x horizontal, 4x), and for swizzled surfaces log2 width and height in bits 16-31. `SET_SURFACE_CLIP_HORIZONTAL/VERTICAL` (0x0200, 0x0204), `PITCH` (0x020C, colour in the low half, depth in the high), `COLOR_OFFSET` (0x0210) and `ZETA_OFFSET` (0x0214), both through the colour and zeta DMA objects. An anti-aliased surface is stored 2x wide or 2x2; the program's pixel positions, the scissor and the clear rectangle are logical and scale with it. A G8B8 target is two bytes a pixel.

Clears: `SET_COLOR_CLEAR_VALUE` (0x1D90), `SET_ZSTENCIL_CLEAR_VALUE` (0x1D8C), `CLEAR_SURFACE` (0x1D94: bit 0 depth, bit 1 stencil, bits 4-7 colour channels R, G, B, A) with a clear rectangle (0x1D98, 0x1D9C). The clear value is read in the target's colour format (R5G6B5 and X1R5G5B5 take their fields from the value's low half; the X formats write their unused bits as zero or one by variant) and only the selected channels are written. A clear of some channels is a full-screen triangle with a write mask, scissored to the clear rectangle; a clear of all four is an attachment clear.

### The 2D engine

The surfaces object (class 0x62) and the image blit (class 0x9F, SRCCOPY) run in the live GPU and in the replay. A blit first writes back any render target it reads and any unsaved rendering in its destination, then invalidates the textures it overwrote and marks the render targets over its destination so the next pass into one reloads it from RAM. The boot animation renders its finished logo, copies it into a texture with the blit and shows the copy for the closing seconds.

### The renderer

The Vulkan renderer is a render sink. Its design follows from unified memory: **a render target is RAM**, but the live machine keeps targets on the GPU and moves them through memory only when something needs to look.

- **Surfaces keyed by guest address.** Each colour/depth pair is a device image kept by the physical address of its colour buffer. When the guest reuses memory with another layout, the renderer finishes the old surface first. A new target over another target's dirty colour or depth starts from what that one rendered (written back first), and a new target evicts the targets its colour overlaps; targets nothing drew into or sampled for ten seconds retire.
- **Pitch-linear regions.** A pitch-linear target inside an existing one of the same pitch, formats and anti-aliasing is a rectangle of its image, drawn through a view whose viewport, scissor and clears follow it, as the memory is on the hardware. A texture over a rectangle of a region reads a GPU copy of it, retaken after the region was drawn into.
- **Depth buffers belong to their address.** The target that last drew with a depth address owns its contents. Another target binding it takes them (a GPU copy of both aspects when the shapes match, otherwise through RAM); a target whose image held another address hands that back to RAM first; a new depth image loads what RAM holds (Z16, or Z24S8 split into depth and stencil); a CPU or 2D write into the memory hands the contents back to RAM so the next pass reloads them. A depth buffer is bound only by a draw that tests depth or stencil or by a clear of them. Sampling a depth buffer (shadow maps, depth read as colour) uses the owner's image.
- **Write-back.** A Z24S8 surface reaches RAM with the stencil byte below the 24 depth bits. Targets are written back when the GPU idles or a frame ends with something dirty, when the 2D engine reads them, when a texture that cannot sample them in place is about to read them, and for the scanout at the vblank. A frame with several dirty targets records all their copies into one region of a read-back buffer and waits once.
- **Render targets sampled on the GPU.** A texture with a target's address and size and a format of the same bytes (A8R8G8B8, X8R8G8B8, the fixed-point 16- and 24-bit depths, one level) binds the target's colour image, an alpha-one view of it, or a depth-only view, behind one barrier. A draw that samples the very target it draws into reads a copy taken on the GPU, retaken only after the target was drawn into or cleared. A Z24S8 depth buffer read as an A8R8G8B8 texture at its own address (a glare masked by depth) is converted on the GPU: depth and stencil are copied into a buffer, packed by a compute pass into the words RAM would hold (depth in bits 31-8 above the stencil byte, integer-exact), and copied into a colour image.
- **CPU writes are tracked by page.** Only the pages under textures and render targets are watched (KVM's manual dirty-log protect, with the log initially set; a capture, or a host without the capability, logs every page). A texture whose pages were written has its texels and palette hashed and is kept when the bytes are the same, so a neighbour rewritten every frame in a shared page does not force a decode; only changed bytes decode again. A render target the CPU writes is reloaded from RAM before it is drawn into again.
- **Textures** are decoded from RAM through the texture decoder and cached; replacing a stale texture retires the old image until its frame's fence.
- **Pipelines** are created from the Kelvin state (topology, blend, depth, stencil, cull, colour mask, polygon offset as depth bias) and cached by a key without padding bytes, with shader modules cached by program and combiner key. A draw packs only the attributes that have per-vertex data into the vertex ring, and the sixteen constants follow once per draw; uniform blocks are uploaded only when they differ from the last block of their kind, and a draw keeps the frame's last descriptor set when it would bind the same offsets, views and samplers.
- **Three frames in flight.** Each frame owns a command buffer, a fence, a descriptor pool and its own region of the vertex, index and uniform rings. Texture and target uploads go through a staging ring and are recorded into the frame's command buffer. A draw that no longer fits a ring submits the batch so far and starts over rather than being skipped.
- **Shaders** are GLSL emitted by the translators and compiled to SPIR-V through glslang (`glsl_compiler`, thread-safe after the first call). A translated shader's SPIR-V is stored under a shader cache folder by a 64-bit hash of its stage and GLSL source (a second hash and the SPIR-V magic are checked on load; files are written under a temporary name and renamed), and pipelines are created through a `VkPipelineCache` loaded at start and written back when the renderer closes. A second run loads its shader compiles from disk. The libretro core keeps the folder beside the console's files.
- **The Vulkan loader is opened at run time**: every entry point is fetched through it, so there is no link-time dependency on a Vulkan SDK; a machine without a driver reports "no Vulkan" instead of failing to start. The render tests skip without a device.
- **Other rules.** The host position is multiplied back by the signed w, so triangles reaching behind the eye clip at w = 0. A shadow lookup compares the stored depth against r (the texel's function of r clamped to the depth range). Surfaces are read back through a host-cached buffer and scattered into the swizzled layout by typed loops.

Tests: `Vulkan.RendersATriangleIntoGuestRam` draws a triangle through the state machine and checks the bytes that land in RAM; further render tests carry controls (a draw into a target the 2D engine rewrote fails without the reload; a decal under polygon offset fails with the bias forced to zero).

### Debug switches

`MV_RENDER_DEBUG` is a comma-separated list read when the renderer is created:

| Switch | Effect | What it separates |
|---|---|---|
| `flat` | Every fragment is white | "Nothing rasterises" from "the combiners give black" |
| `nodepth` | Depth test and write off | A depth-state fault from a geometry fault |
| `nocull` | Face culling off | A winding or cull-mode fault from a projection fault |
| `noblend` | Blending off | A blend-state fault from a colour fault |
| `nofog` | Draws as if fog were off | A fog fault from a colour fault |
| `flipfront` | Swaps the front-face winding | A winding fault from a cull fault |
| `drawid` | Paints each draw's index into the frame and lists the indices with their state (vertex shader, program mode, depth, colour mask, stencil, clip, surface format, blend factors, texture 0, clears) | Which draw produces a wrong pixel |
| `showv0` | Paints the interpolated diffuse colour | A vertex-colour fault from a combiner fault |
| `skipblend` | Leaves out every blended draw | Whether a blended pass causes a fault |
| `shadow1` | Lights every shadow lookup | A shadow-map fault from a lighting fault |
| `noshadow` | Every shadow-map comparison passes | The same, from the other side |
| `white:N` | Replaces the results of the texture stages in bitmask N with white before the combiners | Which stage carries a fault |
| `texlog` | Lists every texture decode (address, format, size, filter word), every new render target (address, size, layout, formats), each draw's layout into a target and every write-back; every 50th cube map's six faces as a picture | How a stage was matched to a target |
| `texdump` | Writes the first decode of each texture to `scratch/texdump`; `MV_TEXDUMP_EVERY=N` dumps every Nth decode | What a texture really holds |
| `vshdump` | Writes each new vertex shader's disassembly and GLSL to `scratch/vshdump` | What a program does |
| `roundtrip` | The old path that writes a sampled target back and decodes it again | A control for sampling in place |

A draw that is invisible even under `flat` is either outside the target or clipped by the host rasteriser; moving the viewport in a throwaway probe tells the two apart. `MV_VK_VALIDATE` enables the Vulkan validation layers.

## Findings

Results that changed the model, found by running the firmware's and the titles' own streams through the renderer:

1. **The viewport reaches vertex programs only through constant slots 58 and 59.** The first renders collapsed every vertex to one point because the program reads two constants that no `SET_TRANSFORM_CONSTANT` ever writes. The hardware keeps viewport scale and offset in the XF context; aliasing the fixed-function registers into the constant file fixed it. The program reads the two slots to map its output to pixels.
2. **The kernel clears a target in pitch layout and draws into it in swizzled layout.** `SET_SURFACE_FORMAT` carries the pitch type for the clear and the swizzled type for the draws into the same 256x256 target. A uniform clear is layout-independent, so the surface keeps its images across the switch.
3. **The vertex program divides by w itself**, with a reciprocal-clamp op, so w is often negative for visible geometry; hence the host receives the magnitude (see above).
4. **Memory the 2D engine writes is stale on the GPU.** A title reset a blur buffer each frame with an image blit and drew into it additively; the renderer kept the target on the GPU and drew over its old copy, so the blur accumulated to white and washed the whole scene. The 2D engine's write now marks the targets over its destination, and the next pass reloads them.
5. **Page-level write tracking needs content checks.** A texture shares its 4 KiB pages with data the title rewrites every frame; treating each write as a change decoded one title's textures over a hundred thousand times in a run and held it at one to three frames a second. Hashing a stale texture before decoding it again removed the cost.
6. **A register the guest polls must change.** A title that pushed a value through the pattern class and polled PGRAPH's copy of it spun forever until the method was stored; a flip counter that never advanced let the GPU draw into the buffer being scanned out.

What the first pictures showed, and how they fit the later ones: in the first 230 ms the stream renders **six 256x256 environment faces** using cube-map texture stages and a depth-texture shadow compare, then downsamples a **1280x480 linear buffer into the 640x480 frame buffer** that PCRTC START points at. The "1280 wide" question is answered: it is a 2x horizontal supersample, not a 1280-wide scanout. The animation then runs on the kernel's timeline, which depends on the audio processor's voice handshake (see [[APU and DSP56300]]).

## Open items

- A scored comparison against hardware reference images from the community's pgraph tests; the renderer is judged by pictures and capture replays so far.
- Pixel-level differences remain between which target's depth reaches RAM last when two targets share a depth buffer, and the glare composite of one title differs by seven pixels by one step after depth binding changed.
- **Documented, not yet confirmed by trace**: the shadow-compare function numbering (the public headers and the reference table disagree on which of values 1 to 6 is which comparison; the model uses the reference table's order), the D3D colour byte order of vertex type 0, attribute numbers 5-8, the first texture format field's context-DMA select, the PTIMER rate, the retrace window length, the swizzle of non-square textures, the bump-environment matrix word order, the B8 and G8B8 targets' output channels, and the A8 texture's colour.
- BRDF texture mode, occlusion queries, point sprites and w-buffered polygon-offset slopes are not implemented.
- Cost still open on draw-heavy titles: write-backs and GPU waits at frame ends, and register polls of PGRAPH status that the FIFO thread cannot hide.

Provenance for each fact above: see [[Clean-Room Receipts]].
