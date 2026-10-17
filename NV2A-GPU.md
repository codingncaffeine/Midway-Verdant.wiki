# NV2A GPU

The NV2A is the console's graphics processor and northbridge: an NV20-family ("Kelvin") GeForce 3 derivative at 233.333 MHz sharing the 64 MiB of system RAM with the CPU (unified memory). It sits behind the AGP bridge on PCI bus 1 (function 1:0.0, see [[PCI and Memory Map]]). This page documents the GPU as the project has built it: the register file and the blocks the firmware touches, the pushbuffer walker, the capture format, and the offline pipeline that turns a captured command stream into pictures (Kelvin state machine, vertex-program and register-combiner translators, texture decoder, Vulkan renderer).

## What is live and what is offline

| Piece | In the running machine | Offline (`mv-pbcap`) |
|---|---|---|
| Register file, interrupts, PTIMER, retrace window | Yes | - |
| FIFO pusher: RAMHT lookups, DMA objects, pushbuffer walk | Yes | - |
| Notifier writes and semaphore releases | Yes | - |
| Method capture (`--capture`) | Yes | Reader |
| Kelvin state machine | Not wired | Yes |
| Vertex-program and combiner translators, texture decoder | Not wired | Yes |
| Vulkan renderer | Not wired | Yes |
| Scanout to a window | No | PNG files |

In the running machine the GPU is a register store with a pushbuffer walker. It consumes the stream the kernel writes (about 159 thousand methods and fourteen frames in a captured run), executes the synchronisation methods the CPU waits on, and logs or captures everything else. The renderer exists and renders a captured stream, but nothing in a live run reaches it yet.

## Register blocks

BAR0 is a 16 MiB block. The firmware first places it at an early address during the boot ROM's initialisation script and later moves it to its final address (see [[PCI and Memory Map]]); the device follows its BAR. Offsets from BAR0:

| Block | Offset | Registers used by the firmware (as modelled) |
|---|---|---|
| PMC | 0x000000 | BOOT_0 (chip identity), INTR_0 0x100 (read-only aggregate), INTR_EN_0 0x140, ENABLE 0x200 |
| PFIFO | 0x002000 | INTR 0x2100 and INTR_EN 0x2140, RAMHT 0x2210, RAMFC 0x2214, RUNOUT_STATUS 0x2400, CACHES 0x2500, CACHE1 PUSH0 0x3200, PULL0 0x3250, STATUS 0x3214, DMA_PUSH 0x3220, DMA_INSTANCE 0x322C, DMA_PUT 0x3240, DMA_GET 0x3244 |
| PTIMER | 0x009000 | INTR 0x9100, INTR_EN 0x9140, NUMERATOR 0x9200, DENOMINATOR 0x9210, TIME_0 0x9400, TIME_1 0x9410, ALARM 0x9420 |
| PFB | 0x100000 | 0x100410 (write-buffer-cache command, bit 16) |
| PGRAPH | 0x400000 | INTR 0x400100 (write one to clear), INTR_EN 0x400140, RDI index/data 0x400750/0x400754 |
| PCRTC | 0x600000 | INTR 0x600100 (write one to clear), INTR_EN 0x600140, START 0x600800 |
| PRMCIO | 0x601000 | CRTC index/data 0x6013D4/0x6013D5, input status 1 at 0x6013DA |
| PRAMDAC | 0x680000 | PLL coefficient registers 0x680500/0x680504/0x680508 read back what was written |
| PRAMIN | 0x700000 | Instance memory: RAMHT, RAMFC and object instances |
| USER | 0x800000 | Channel 0 DMA_PUT 0x800040 and DMA_GET 0x800044 |

Everything else is a plain remembered register: writes are stored, reads return the stored value, all accesses are traced in the `gpu` category.

### Behaviours the firmware polls for

These are the answers the boot chain needs; each is a case where the model had to be taught by the firmware (see the ledger).

- **Chip identity.** PMC BOOT_0 reads `0x02A000A1` (the NV2A identity, revision A1). The firmware accepts it. Documented; not yet confirmed against hardware.
- **PFB command bit.** A write setting bit 16 of 0x100410 starts a frame-buffer cache operation and the bit clears when the operation finishes. The model completes it at once. The kernel waits on this.
- **Idle waits.** Before and between submissions the kernel reads PFIFO INTR, CACHE1 STATUS bit 4 (empty), RUNOUT STATUS bit 4 (empty), PGRAPH INTR and PMC INTR and expects them to show idle. CACHE1 STATUS and RUNOUT STATUS therefore read "empty" always; PGRAPH never reports busy. The register 0x2080 (PFIFO delay) is also read.
- **Retrace.** The kernel polls the CRTC input-status register (0x6013DA) for the vertical-retrace bit (bit 3; bit 0 is display-inactive). The model produces a retrace window at the start of every frame period: 20 of 262 lines of a 59.94 Hz frame. The window length is an approximation.
- **Vertical blank interrupt.** A per-frame event raises PCRTC INTR bit 0; PMC INTR_0 aggregates it with the other sources (bit 8 PFIFO, 12 PGRAPH, 16 PVIDEO, 20 PTIMER, 24 PCRTC), and the line to the interrupt controller (IRQ 3) is `INTR_EN_0 bit 0 AND any aggregate bit`. Status registers are write-one-to-clear.
- **PTIMER.** The counter is derived from the master timeline: GPU cycles (233.333 MHz = 700/3 MHz, so one GPU cycle is exactly 22/7 CPU cycles) scaled by DENOMINATOR over NUMERATOR. TIME_0 holds the low 27 bits shifted left five; TIME_1 the upper bits. The rate relation is documented, not yet confirmed by trace.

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

### Graphics objects seen in the boot animation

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

Drawing methods are only logged (or captured) in the running machine. The methods the CPU waits on are executed:

- **SET_CONTEXT_DMA_NOTIFIES** (0x180) records the notifier's handle for the subchannel; **NOTIFY** (0x104) writes a 16-byte notifier carrying the PTIMER timestamp at the start of that DMA object.
- **SET_CONTEXT_DMA_SEMAPHORE** (0x1A4), **SET_SEMAPHORE_OFFSET** (0x1D6C) and **BACK_END_WRITE_SEMAPHORE_RELEASE** (0x1D70): the release writes its value to the semaphore address. The boot animation releases a counting semaphore once per frame; the release doubles as the frame marker for capture and replay.

Tests: `Pushbuffer.DecodesMethodsJumpsCallsAndReturns` and `Pushbuffer.StopsAtAnUnknownHeaderAndOutsideTheDmaObject`.

## Capture and offline replay

`midway-verdant --capture FILE` writes a **pushbuffer capture**: the command stream as the walker saw it, plus everything needed to replay it with no console attached. The format is a small binary stream with a magic and a version, then records, each a one-byte type followed by its fields:

| Record | Contents |
|---|---|
| Pages | First page, count, and the 4 KiB pages: RAM contents as of the next pusher run. Written for every page the CPU or a device wrote since the previous run. |
| Method | Subchannel, class and method packed into one dword, then the value |
| Object | The handle and the four instance-memory dwords it resolved to |
| Run | The timeline cycle count, GET and PUT when a pusher run begins |
| Register | Offset and value of a scanout-related write (PCRTC and PRAMDAC blocks) |

Dirty pages come from two places: the hypervisor's dirty log for both RAM slots (direct and alias), and the bus's own record of device writes, merged and coalesced into runs. A reader refuses a file with the wrong magic (`Capture.RefusesAForeignFile`). A capture carries RAM contents, including kernel code pages, so it is never committed; `*.mvcap` is ignored by the repository.

`mv-pbcap` reads captures:

| Command | Output |
|---|---|
| `summary FILE` | Pusher runs, methods by class and method, frames (one per 3D semaphore release), draws and clears per frame, pages carried |
| `methods FILE` | Every method as `class method value`, one per line (for diffing against traces) |
| `replay FILE [N]` | Runs the Kelvin state machine over N frames: draws, vertices, primitives, texture and surface formats per frame, fetch errors |
| `shaders FILE FRAME DRAW` | The state, the vertex-program listing and both GLSL shaders of one draw |
| `render FILE DIR [N]` | Renders N frames through the Vulkan backend; every surface a frame touched goes to DIR as `frameNN_ADDRESS.png`, and the scanout surface as `frameNN_scanout.png` |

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

`SET_SHADER_STAGE_PROGRAM` (0x1E70) sets five bits per stage: 0 none, 1 2D projective, 2 3D projective, 3 cube map, 4 pass-through, 5 clip plane, 6-7 bump environment, 8 BRDF, 9-18 the dot-product and dependent-read modes. The translator handles none, 2D and 3D projective, cube, pass-through and clip plane; any other mode is reported as not supported yet when a draw uses it. A projective stage over a depth-format texture becomes a shadow compare.

### Register combiners

The combiner count is in `SET_COMBINER_CONTROL` (0x1E60, bits 0-7, 1 to 8 stages). Per stage, the colour and alpha input control words (`0x0AC0 + 4i`, `0x0260 + 4i`) carry four inputs A B C D of eight bits each: bits 7-5 the mapping (unsigned identity or invert, expand normal or negate, half-bias normal or negate, signed identity or negate), bit 4 the alpha channel select, bits 3-0 the register (zero, constant 0, constant 1, fog, the two vertex colours, texture 0-3, the two scratch registers, and the two derived sources). The output control words (`0x1E40 + 4i`, `0x0AA0 + 4i`) carry the AB, CD and sum destinations, the dot-product flags, the mux flag and the scale/bias operation. Constants are in `0x0A60 + 4i` and `0x0A80 + 4i`, and the final combiner (A B C D, then E F G) in `0x0288` and `0x028C`: `rgb = D + mix(C, B, A)`, alpha from G.

The maths follows the NV_register_combiners specification: inputs mapped, AB and CD products or dot products, sum or mux on r0.a, outputs clamped to [-1, 1]. The translator emits GLSL per stage, plus the alpha test, with the fragment shader's inputs described by a key so equal states share a compiled shader.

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
| 8-bit | Y8, AY8, A8, I8 (palettised, A8R8G8B8 palette) |
| 16-bit | A1R5G5B5, X1R5G5B5, A4R4G4B4, R5G6B5, A8Y8, R6G5B5, G8B8, R8B8 |
| 32-bit | A8R8G8B8, X8R8G8B8, A8B8G8R8, B8G8R8A8, R8G8B8A8 |
| Compressed | DXT1, DXT3, DXT5 (4x4 blocks of 8 or 16 bytes) |
| Depth | 16-bit, 24-bit fixed and float with 8 bits spare, Y16 |

Most formats exist in a swizzled and a linear variant. Each decodes to one of three host pixel layouts. An unsupported format shows as magenta.

**Swizzle** is a Morton (Z-order) interleave of x, y (and z for volumes), x first, bit by bit up to the longest dimension; once the shorter dimensions are used up, the longer dimension's remaining bits are appended above. The non-square arrangement is documented, not yet confirmed against a known image. **Linear** textures use `IMAGE_RECT` and a pitch (CONTROL1 bits 16-31). Cube faces follow one another at an aligned stride.

Tests: `Texture.SwizzledOffsetsInterleaveXFirst`, `Texture.DecodesASwizzledArgbImageWithMipLevels`, `Texture.DecodesLinearFormatsWithPitchAndPalettes`, `Texture.DecodesDxt1BlocksAndCubeFaces`.

## Surfaces and the Vulkan renderer

### Surfaces

`SET_SURFACE_FORMAT` (0x0208): bits 0-3 colour format (1 X1R5G5B5 variants through 8 A8R8G8B8, 9 B8, 10 G8B8), bits 4-7 depth (1 Z16, 2 Z24S8), bits 8-11 type (1 pitch/linear, 2 swizzled), bits 12-15 anti-aliasing (none, 2x horizontal, 4x), and for swizzled surfaces log2 width and height in bits 16-31. `SET_SURFACE_CLIP_HORIZONTAL/VERTICAL` (0x0200, 0x0204), `PITCH` (0x020C, colour in the low half, depth in the high), `COLOR_OFFSET` (0x0210) and `ZETA_OFFSET` (0x0214), both through the colour and zeta DMA objects.

Clears: `SET_COLOR_CLEAR_VALUE` (0x1D90), `SET_ZSTENCIL_CLEAR_VALUE` (0x1D8C), `CLEAR_SURFACE` (0x1D94: bit 0 depth, bit 1 stencil, bits 4-7 colour channels) with a clear rectangle (0x1D98, 0x1D9C).

### The renderer

The Vulkan renderer is a render sink. Its design follows from unified memory: **a render target is RAM**.

- **Surfaces keyed by guest address.** Each colour/depth pair is an image pair kept by the physical address of its colour buffer. When the guest reuses memory with another layout, the renderer finishes the old surface first.
- **Write-back.** Rendered surfaces are written back into guest RAM (swizzled where the surface is swizzled) when a texture is about to read them and at frame end, so render-to-texture and the final picture both go through memory as they do on the console. The first policy chosen is correctness first; a cache comes later.
- **Textures** are decoded from RAM through the texture decoder and cached until the RAM they came from is written (`invalidate`).
- **Pipelines** are created from the Kelvin state (topology, blend, depth, stencil, cull, colour mask) and cached by key, with shader modules cached by program and combiner key. A draw uploads its vertices as sixteen vec4 attributes, its uniforms and descriptors from per-frame rings.
- **Shaders** are GLSL emitted by the translators and compiled to SPIR-V through glslang (`glsl_compiler`, thread-safe after the first call).
- **The Vulkan loader is opened at run time**: every entry point is fetched through it, so there is no link-time dependency on a Vulkan SDK; a machine without a driver reports "no Vulkan" instead of failing to start. The render tests skip without a device.

Test: `Vulkan.RendersATriangleIntoGuestRam` draws a triangle through the state machine and checks the bytes that land in RAM.

### Debug switches

`MV_RENDER_DEBUG` is a comma-separated list read when the renderer is created:

| Switch | Effect | What it separates |
|---|---|---|
| `flat` | Every fragment is white | "Nothing rasterises" from "the combiners give black" |
| `nodepth` | Depth test and write off | A depth-state fault from a geometry fault |
| `nocull` | Face culling off | A winding or cull-mode fault from a projection fault |
| `noblend` | Blending off | A blend-state fault from a colour fault |

## Findings

Three results that changed the model, found by running the firmware's own stream through the renderer:

1. **The viewport reaches vertex programs only through constant slots 58 and 59.** The first renders collapsed every vertex to one point because the program reads two constants that no `SET_TRANSFORM_CONSTANT` ever writes. The hardware keeps viewport scale and offset in the XF context; aliasing the fixed-function registers into the constant file fixed it. The program reads the two slots to map its output to pixels.
2. **The kernel clears a target in pitch layout and draws into it in swizzled layout.** `SET_SURFACE_FORMAT` carries the pitch type for the clear and the swizzled type for the draws into the same 256x256 target. A uniform clear is layout-independent, so the surface keeps its images across the switch.
3. **The vertex program divides by w itself**, with a reciprocal-clamp op, so w is often negative for visible geometry; hence the host receives the magnitude (see above).

What the first pictures show: in the first 230 ms the stream renders **six 256x256 environment faces** (two frames each) using cube-map texture stages and a depth-texture shadow compare, then downsamples a **1280x480 linear buffer into the 640x480 frame buffer** that PCRTC START points at. The "1280 wide" question is therefore answered: it is a 2x horizontal supersample, not a 1280-wide scanout. The faces are dim (the shadow-compare function is set to NEVER), which is correct for the inputs; the visible animation needs the kernel's timeline, which needed the audio processor's voice handshake (see [[APU and DSP56300]]) and now stops at the fixed-function transform mode the renderer lacks.

## Open items

- The animation timeline's advance (needs the live audio device), and with it the visible output.
- Wiring the state machine and renderer into the live machine on a GPU thread: state on the timeline (GET progress, semaphores, idle, vblank at modelled cycles), pixels asynchronous.
- Scanout from PCRTC START into a window.
- The 2D classes (surfaces 0x62, image blit 0x9F, memory-to-memory 0x39) are bound by the firmware but not yet exercised; their method layouts are documented.
- **Documented, not yet confirmed by trace**: the shadow-compare function numbering (the public headers and the xemu table disagree on which of values 1 to 6 is which comparison; the model uses xemu's order), the D3D colour byte order of vertex type 0, attribute numbers 5-8, the first texture format field's context-DMA select, the PTIMER rate, the retrace window length, the swizzle of non-square textures.
- Fixed-function transform (execution mode 0): a draw in that mode is skipped with a "not implemented yet" message. Vertex-program mode is what is translated. Anti-aliased surfaces, point sprites and PVIDEO are not implemented.

Provenance for each fact above: see [[Clean-Room Receipts]].
