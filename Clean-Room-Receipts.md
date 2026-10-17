# Clean-Room Receipts

This page is the project's **provenance ledger**: one auditable list of the load-bearing hardware facts the implementation rests on, each tied to *where it came from* and *how it was confirmed*. It exists so the clean-room claim, that every device was derived from public documentation and from the firmware's own observed behaviour and never copied from another emulator or from leaked material, can be checked at a glance instead of reconstructed by reading a dozen pages.

**Division of labour.** This ledger carries the *provenance* (source tier and confirmation); the subsystem pages carry the *explanation* (what the fact means and how the code uses it). Every row links to the page that explains it, and nothing is explained twice. If a subsystem page and a row ever disagree, the disagreement is itself the bug.

**Source tiers** are the Source Ladder of [[Clean-Room Methodology]], used verbatim:

1. **Observation**: the console's own firmware running on the emulated machine, and the traces and captures taken of it. Supplied by the person running the emulator; never redistributed.
2. **Doc**: public specifications and datasheets (8259A, 8254, MC146818, ACPI, PCI 2.2, ATA/ATAPI, AC'97, OHCI, the NXP DSP56300 Family Manual, envytools / nouveau NV20-family documentation, the NV_register_combiners and NV_vertex_program extension texts).
3. **Community RE**: xboxdevwiki, Bunnie Huang's AIM-2002-008, Michael Steil's work, the Xbox-Linux project, a board-level factory debug guide, nxdk and its pgraph tests.
4. **Behavioural, read not copied**: another project's *observed behaviour* consulted for a narrow question and reimplemented from scratch. The project is named in the row.

**Reading the "How it was confirmed" column.** A *trace band* is a window of guest time or a rate the boot must land inside; a *named test* is a unit test of that name; a *symptom* is what went wrong when the model had the fact wrong. Facts that are known from a public page but have never been seen in a trace are collected in the last section, **Documented, not yet confirmed by trace**, and are never upgraded by assumption.

This is the marquee list, not every micro-fact; the subsystem pages hold the long tail. The clearest illustrations of the discipline are the rows where the model was wrong and the firmware was right: the viewport constants, the pitch-layout clear, the timer clock, the blank EEPROM, the DSP's running-bit wait, and the kick signal.

## Boot chain and MCPX

| Fact | Source | How it was confirmed | Explained on |
|---|---|---|---|
| The reset vector lies in a 512-byte boot ROM overlaid on the top of the flash window; a write of bit 1 to the LPC bridge's configuration register 0x80 hides it. | 3 (xboxdevwiki, Bunnie) + 1 | ROM hidden at about 5.5 ms of guest time by exactly that write; smoke-test band 1 to 50 ms. The boot continues to the kernel with the overlay gone. | [[Flash and Boot ROM]] |
| A flash image smaller than the 16 MiB window repeats to fill it. | 3 (xboxdevwiki Flash) | Named test `Flash.ImageIsMirroredAndTheRomOverlaysUntilHidden`; the firmware finds its code in a 1 MiB image. | [[Flash and Boot ROM]] |
| The boot ROM places the NV2A at an early address (BAR0 low in memory, BAR1 at 0xF0000000), the SMBus controller at I/O 0xC000 and 0xC200 and the ACPI block at 0x8000; the kernel later moves the GPU's BAR0 to its final address. | 1 | PCI configuration trace (`--trace pci`); the register file is used at the later address afterwards. | [[PCI and Memory Map]] |
| The second-stage loader is decrypted into RAM before the ROM hides itself, and its signature appears in RAM. | 3 + 1 | RAM-marker milestone at about 5.7 ms; smoke-test band 1 to 50 ms. | [[Boot Process]] |
| The loader reads four SMC challenge bytes and writes a two-byte response; an all-zero challenge makes it shut the console down. | 3 (xboxdevwiki, factory debug guide) + 1 | Milestone at about 7.9 ms with a non-zero challenge and any response accepted; the boot continues. | [[SMBus SMC and EEPROM]] |
| The kernel is decompressed to RAM as an executable image before it is entered. | 3 + 1 | Executable-header milestone at about 10.3 ms; smoke-test band 2 to 100 ms. | [[Boot Process]] |
| RAM is sized by probing above 64 MiB; an open bus reads all ones, so the kernel concludes 64 MiB. | 1 + 2 (PCI bus semantics) | Probe accesses appear in the unmapped-MMIO report; the kernel proceeds with the 64 MiB map. | [[PCI and Memory Map]] |
| This firmware writes nothing to the POST port; milestones must come from RAM markers and device events. | 1 | Zero POST codes across every traced boot. | [[MCPX Legacy Devices]] |
| The kernel unmasks interrupts and uses the 8259 pair only; no APIC is used, so the fast mode needs no in-kernel interrupt controller. | 3 + 1 | Timer interrupts injected through user-space 8259s land at 950 to 1050 per second. | [[CPU and Fast Mode]] |
| **A kick signal that is blocked outside `KVM_RUN` is never consumed; `KVM_RUN` then returns `EINTR` forever.** The signal must stay deliverable and its handler set `immediate_exit`. | 1 (model wrong) | Symptom: 5.8 million exits and a frozen guest; fixed by the handler design, and the exit counters in the end-of-run report would show a recurrence. | [[CPU and Fast Mode]] |

## Legacy PC devices

| Fact | Source | How it was confirmed | Explained on |
|---|---|---|---|
| **The 8254 input clock is 1.125 MHz.** The public page says only "about 6% off a PC". | 3 + **1** | The kernel programs channel 0 in mode 2 with a reload of 1125 for one millisecond; the injected timer interrupt rate lands in the 950 to 1050 band. | [[MCPX Legacy Devices]] |
| A new PIT count takes effect on the next input clock; modes 2 and 3 reload on the gate's rising edge; the count is derived from elapsed cycles, not ticked. | 2 (8254) | Named tests `Pit.ModeTwoPeriodProducesIrqEdgesOnTheTimeline` and `Pit.ModeThreeSquareWaveAndModeZeroOneShot`. | [[MCPX Legacy Devices]] |
| The 8259 pair is edge-triggered with cascade on IRQ2, ICW4 in 8086 mode, and returns the IRQ7 vector for a spurious request. | 2 (8259A) + 1 | Named tests `Pic.EdgeRequestsPriorityAndEoi` and `Pic.SlaveCascadesThroughIrq2AndMaskingWorks`; the kernel's initialisation words are accepted. | [[MCPX Legacy Devices]] |
| ELCR bits for IRQ 0, 1, 2, 8 and 13 are always edge; the kernel marks two slave lines level. | 2 + 1 | Write masks follow the datasheet; the traced ELCR writes are stored as written. | [[MCPX Legacy Devices]] |
| The RTC is read in 24-hour BCD with interrupts off; the update-in-progress bit is set for the last 244 microseconds of each second. | 2 (MC146818) + 1 | Named test `Rtc.TimeRegistersFollowTheTimelineAndPeriodicInterruptsFire`; the kernel's register A and B writes are honoured. | [[MCPX Legacy Devices]] |
| ACPI PM1 control with SLP_EN and a sleep type requests a power transition. | 2 (ACPI) | Implemented from the specification; the traced boot never requests sleep, so it is exercised by construction only. | [[MCPX Legacy Devices]] |
| Ports the kernel probes for a Super I/O (only development kits populate it) read as all ones. | 3 + 1 | The probe appears in the unmapped-port report and the boot proceeds. | [[MCPX Legacy Devices]] |

## PCI

| Fact | Source | How it was confirmed | Explained on |
|---|---|---|---|
| Configuration mechanism #1 at 0xCF8/0xCFC, with BARs sized by writing all ones and reading back. | 2 (PCI 2.2) | Named test `Pci.ConfigMechanismOneReachesDevicesAndBarsSizeThemselves`; the firmware sizes and places every BAR it uses. | [[PCI and Memory Map]] |
| Configuration reads of functions 0:0.1 and 0:0.2 freeze real hardware, so the model answers all ones. | 3 (xboxdevwiki) + 1 | The kernel's scan reads every function on bus 0, including these, and does not hang. | [[PCI and Memory Map]] |
| The function list, device IDs, classes and interrupt lines. | 3 (per-function dumps on xboxdevwiki) | The functions the firmware uses (LPC, SMBus, IDE, GPU, APU) are found and configured by the kernel's scan. | [[PCI and Memory Map]] |
| Configuration register 0x8C of the LPC bridge enables the IDE and network functions. | 3 + 1 | Written by the second-stage loader and again by the kernel before any IDE access. | [[PCI and Memory Map]] |
| RAM is also reachable through a GPU-side alias at 0xF0000000; both views are the same bytes. | 3 + 1 | Named test `Bus.RamIsReachableDirectlyAndThroughTheGpuAlias`; captured textures and render targets resolve through the alias. | [[PCI and Memory Map]] |

## SMBus, SMC and EEPROM

| Fact | Source | How it was confirmed | Explained on |
|---|---|---|---|
| The SMBus controller's register layout (status, control, address, data, command) and cycle types. | 3 (xboxdevwiki) + 4 (the public Linux driver for the same controller family, bit layout only) | Named test `Smbus.CyclesTakeBusTimeAndReachTheRightSlave`; every traced transaction completes. | [[SMBus SMC and EEPROM]] |
| **Failure is collision, protocol error or timeout, not the wiki sample's constant.** | 4 (Linux driver) over 3 | The model and its test follow the driver's bit layout; the sample's fatal-status constant is not used. | [[SMBus SMC and EEPROM]] |
| A cycle takes nine bit-times per byte at 100 kHz, one extra byte for a read's repeated start. | 2 (SMBus) | Timing asserted in the same named test. | [[SMBus SMC and EEPROM]] |
| The SMC version reads as three characters, one per read, and a write resets the cursor. | 3 + 1 | Read by the boot ROM's script and again by the kernel; both accepted. | [[SMBus SMC and EEPROM]] |
| The EEPROM's first 20 bytes are a hash and the next 28 an RC4-enciphered block keyed from the hash; both come from HMAC-SHA1 under a 16-byte key held in the kernel. | 3 (xboxdevwiki Hard Drive page) + 2 (FIPS 180-1, RFC 2202) | Named tests `Crypto.Sha1KnownAnswers`, `Crypto.HmacSha1Rfc2202`, `Crypto.Rc4KnownAnswersAndRoundTrip`, `Eeprom.GeneratedImageVerifiesWithItsKeyOnly`; the kernel accepts a generated image. | [[SMBus SMC and EEPROM]] |
| Each EEPROM section carries a one's-complement checksum chosen so the section sums to all ones. | 3 | Named test `Eeprom.SectionChecksumMakesTheReadAlgorithmAllOnes`; the kernel accepts the sections. | [[SMBus SMC and EEPROM]] |
| **The emulator needs no Microsoft key.** The EEPROM key is read at run time from the running kernel's exports in guest RAM. | 1 | An image generated this way is accepted by the kernel that supplied the key. | [[SMBus SMC and EEPROM]] |
| **A blank EEPROM leaves the kernel idling.** | 1 (model wrong) | Symptom: the kernel read all 128 words of an all-zero image and sat in its idle loop; after generation the boot went on to unlock the disk. | [[SMBus SMC and EEPROM]] |
| The disk's unlock password is `HMAC-SHA1(hdd_key, model || serial)`, trimmed of trailing spaces and zero-padded to 32 bytes. | 3 (xboxdevwiki) + 1 | The password the kernel presents matches the model's, the disk unlocks, and a planted mismatch is refused. | [[IDE and Storage]] |

## IDE and storage

| Fact | Source | How it was confirmed | Explained on |
|---|---|---|---|
| The disk powers up locked under the ATA security feature set; at the maximum security level the master password cannot unlock it; media commands are refused while locked. | 2 (ATA) + 1 | The unlock path is exercised by the kernel; the refused-mismatch trace is the control. | [[IDE and Storage]] |
| Reading the status register acknowledges the interrupt, the alternate status does not, and a command written while BSY is set is lost. | 2 (ATA) | The kernel's traced IDE traffic runs to completion on these rules. | [[IDE and Storage]] |
| The DVD drive is an ATAPI device that, with no medium, answers test-unit-ready with "not ready, medium not present". | 2 (ATAPI/MMC) + 1 | The kernel's drive initialisation (set features, identify packet, test unit ready, request sense) is accepted and the boot goes on. | [[IDE and Storage]] |
| The kernel writes a configuration sector to the disk after the unlock. | 1 | Observed as a sector write after the unlock; the image changes. | [[IDE and Storage]] |

## NV2A: FIFO, PGRAPH, shaders, textures and render targets

| Fact | Source | How it was confirmed | Explained on |
|---|---|---|---|
| Pusher format: method headers with type, count, subchannel and method; jumps, calls and a return; handles resolve through the RAMHT hash into instance memory; DMA objects give base and limit. | 2 (envytools) | About 159 thousand methods of a real boot walked without an unknown header; named tests `Pushbuffer.DecodesMethodsJumpsCallsAndReturns` and `Pushbuffer.StopsAtAnUnknownHeaderAndOutsideTheDmaObject`; every handle the stream binds resolves. | [[NV2A GPU]] |
| The kernel's idle wait reads FIFO, PGRAPH and PMC interrupt status as zero and CACHE1 and the runout buffer as empty. | 1 | Reading them that way lets the kernel submit its stream; recorded as the answers the GPU gives. | [[NV2A GPU]] |
| A write to bit 16 of the PFB command register starts an operation that clears the bit itself; the kernel waits on it. | 1 | The boot passes the wait once the bit self-clears. | [[NV2A GPU]] |
| The CRTC input-status register shows a vertical-retrace bit the kernel polls; interrupt status registers are write-one-to-clear. | 2 + 1 | A retrace window and a vblank interrupt at 59.94 Hz satisfy the polls; the window length is an approximation (see the last section). | [[NV2A GPU]] |
| The animation releases a counting semaphore once per frame, and the CPU waits on notifier and semaphore writes. | 1 | Executing NOTIFY and the release keeps the stream moving; the release doubles as the frame marker in captures. | [[NV2A GPU]] |
| **The viewport scale and offset reach vertex programs only through constant slots 58 and 59**, because the fixed-function transform state lives in the same constant file. | 2 (envytools XF-context table) + **1** | Symptom: every vertex collapsed to one point until the fixed-function registers were aliased into the constants; named test `VshInterpreter.PlacesTheBootAnimationsGeometryOnItsTarget` keeps it. | [[NV2A GPU]] |
| **The kernel clears a render target in pitch layout and draws into the same memory in swizzled layout.** | 1 | `SET_SURFACE_FORMAT` carries the pitch type for the clear and the swizzled type for the draws; the surface keeps its images across the switch and the faces render. | [[NV2A GPU]] |
| **The console's vertex program divides by w itself, and w is often negative for visible geometry.** The host rasteriser clips w <= 0, so it is handed the magnitude. | 1 | Geometry renders only with the magnitude; the interpreter test confirms the program leaves a screen-space position. | [[NV2A GPU]] |
| A program leaves its position in screen space (pixels, depth units, w kept) and the hardware applies no viewport after it. | 4 (xemu's documented epilogue, behaviour only) + 1 | The translator's clip-space conversion places the animation's geometry on its target in the interpreter test. | [[NV2A GPU]] |
| The vertex program's 128-bit instruction field layout. | 4 (xemu's table; abaire's public-domain decoder agrees) | Named tests `Vsh.TranslatesTheBootAnimationsOwnProgram` and the interpreter tests agree with the translator. | [[NV2A GPU]] |
| Register combiner semantics: inputs mapped, AB and CD products or dots, sum or mux, outputs clamped to [-1, 1], final combiner `D + mix(C, B, A)`. | 2 (NV_register_combiners) | Named tests `Psh.UniformsDecodeFactorsFogAndAlphaReference` and `Psh.TranslatesTheBootAnimationsCombiners`; the faces render with the animation's combiners. | [[NV2A GPU]] |
| Swizzled textures are a Morton interleave of x, y and z, x first. | 3 (nxdk) + 2 (envytools) | Named test `Texture.SwizzledOffsetsInterleaveXFirst`; swizzled images, mip chains, DXT blocks and cube faces decode in the other named texture tests. | [[NV2A GPU]] |
| **The kernel renders at 1280x480 and downsamples into the 640x480 frame buffer; the scanout is not 1280 wide.** | 1 | The frame's only draw samples the 1280x480 linear buffer into the surface PCRTC START points at, which resolves the open width question. | [[NV2A GPU]] |
| Render targets are RAM: they are written back before a texture reads them and at frame end. | 1 (unified memory) | The animation renders environment faces to targets and samples them as textures; named test `Vulkan.RendersATriangleIntoGuestRam` checks the bytes that land in RAM. | [[NV2A GPU]] |
| RAM written by the CPU (hypervisor dirty log of both RAM slots) or by a device (bus record) is exactly what a replay needs. | 1 | A capture replayed offline renders pictures from the captured RAM alone; named tests `Capture.RoundTripsEveryRecordType` and `BusDirty.DeviceWritesMarkPagesOnlyWhenTracking`. | [[NV2A GPU]] |

## APU and DSP56300

| Fact | Source | How it was confirmed | Explained on |
|---|---|---|---|
| The APU works in 32-sample frames at 48 kHz, 1500 frames per second, with GP FIFO 0 feeding the codec interface during the boot animation. | 3 (xboxdevwiki APU) | Consistent with the offline run: one 32-sample frame per frame to FIFO 0. | [[APU and DSP56300]] |
| **Interrupt status bit 0 is a derived summary**: set while another enabled bit is pending and bit 0 is enabled, and the PCI line follows it. The kernel's handler answers "not mine" unless it is set. | 4 (the public reference emulator, behaviour) + 1 | Earlier probes that raised single bits were treated as spurious and moved nothing (model wrong); named tests `ApuRegisters.*`, and the kernel's handler now runs and services the trap. | [[APU and DSP56300]] |
| **The kernel's audio wait is a voice handshake.** It runs a looping 32-sample voice, turns it off, and waits until the hardware reports the voice idle through a front-end trap (method 0x8000, the voice handle as parameter). | 1 (model wrong) | With the setup engine the trap fires on the next frame after the voice-off, the kernel resumes and starts more voices, and its GPU stream grows from about 159 thousand methods over 14 frames to about 285 thousand over 25. Earlier text blaming the GP's DMA is superseded. | [[APU and DSP56300]] |
| Voice methods decode into 0x80-byte voice structures in RAM; each frame an active voice advances `32 x 2^(pitch/4096)` samples, wraps at the end offset when LOOP is set and otherwise ends; a retired voice is unlinked and, with the idle-voice force bit set, traps the front end, further traps queueing until the host rewrites FECTL. | 3 (public register listing) + 1 | Named tests `ApuVoices.VoiceOnLinksAtTheTopOfItsListAndTheEngineRetiresItAtTheBufferEndWithATrap` and `ApuVoices.ALoopingVoiceWrapsAndRetiresOnlyWhenTurnedOffAndQueuedTrapsWaitForTheFrontEnd`; the kernel's handler accepts the trap. | [[APU and DSP56300]] |
| The voice processor window answers a free-entry count at +0x10 before each method; the scatter-gather size registers hold the highest valid entry index; a FIFO ring's current pointer below base starts at base and at or past end refuses. | 3 + 1 | The kernel proceeds with a count of 0x80; its FIFO table has two pages (index 1) and its 8 KiB ring runs base 0 to end 0x2000. Named tests `ApuRegisters.*`, `ApuGp.*`. | [[APU and DSP56300]] |
| **In the register form of MOVEP, W = 1 writes the peripheral**, as in the immediate form. | 2 (manual page 13-135) + 1 (model wrong) | Symptom: the audio program never loaded its DMA pointers and only the first list ran. Named test `DspCore.RegisterFormPeripheralMovesWriteWithWSetAndReadWithWClear`. | [[APU and DSP56300]] |
| The audio program's frame: frame 0 clears its memories and halts; each later frame runs three DMA lists (31 reads and 14 writes of 128 bytes, then one 128-byte interleaved 2 x 32 16-bit block to output FIFO 0), 46 transfers and 5,888 bytes. | 1 | Live and offline; `DspDma.TheKernelsGpProgramRunsFramesAgainstTheCapturedMemory` expects 3 output frames and 138 transfers over four frames. | [[APU and DSP56300]] |
| Scratch and FIFO address spaces are concatenations of 4 KiB pages listed in RAM tables of 8-byte entries, physical address first. | 3 + 1 | The tables in captured RAM resolve to a runnable program and a working FIFO write path. | [[APU and DSP56300]] |
| On release from reset the DSP loads its program from the first 0x800 words of scratch and starts at P:0. | 3 + 4 (the public reference emulator, behaviour) | The firmware's audio program starts and runs frames. | [[APU and DSP56300]] |
| The DSP opcode table is generated from the manual's own encoding pages, plus a short list of hand corrections. | 2 (NXP DSP56300 Family Manual) | Named tests `DspDecode.KnownWordsFromTheManual` and `DspDecode.EveryWordOfTheKernelsGpProgramDecodes`. | [[APU and DSP56300]] |
| **A loop address names the last word of the loop's final instruction.** | 2 + 1 | Named test `DspCore.HardwareLoopRepeatsAndRestoresState`; the firmware's audio program completes its frames. | [[APU and DSP56300]] |
| **PC-relative displacements are from the instruction's own address.** | 2 + 1 | Named test `DspCore.BranchesAreRelativeToTheInstruction`; the program runs. | [[APU and DSP56300]] |
| DMA command blocks, buffer ids and the five sample formats. | 3 (xboxdevwiki DSP page) + 4 (the public reference emulator, behaviour) | Named tests `DspDma.ScratchToXMemoryIn24BitLsbFormatAndBack` and `DspDma.CircularScratchWrapsAndWritesTheOffsetBack`; the program moves 128 bytes per frame to FIFO 0. | [[APU and DSP56300]] |
| **The DSP program waits to *observe* the DMA running bit.** An engine that completes instantly leaves it waiting; the engine stays busy for at least 16 cycles. | 1 (model wrong) | Found while bringing up the program: it polls for the running bit after starting a list, so an engine that finished at once could never be seen running. With a minimum busy time the program halts at the end of each frame. | [[APU and DSP56300]] |
| The program halts itself at the end of each frame, using a small part of a 106,666-cycle budget. | 1 | Measured in the offline run of four frames, 16,000 to 18,000 cycles once the pointers load; named test `DspDma.TheKernelsGpProgramRunsFramesAgainstTheCapturedMemory`. | [[APU and DSP56300]] |

## ACI and AC'97

| Fact | Source | How it was confirmed | Explained on |
|---|---|---|---|
| The controller has the ICH AC'97 register layout in one 4 KiB window (mixer at +0x000, bus master at +0x100: PCM in, PCM out, microphone, S/PDIF at +0x00, +0x10, +0x20, +0x70) plus two I/O BARs; GLOB_STA shows the codec ready at bit 8. | 2 (Intel ICH AC'97 description) + 3 | The kernel's initialisation (cold reset release, codec-ready read, volume writes, channel setup) is accepted; named test `Aci.ChannelResetHaltsAndClearsAndTheGlobalStatusShowsTheCodecReady`. | [[ACI AC97]] |
| Descriptor lists of 32 entries (buffer address; length in 16-bit samples, IOC bit 31, BUP bit 30) are consumed at 96,000 samples per second, a buffer completing as one event on the timeline. | 2 + 1 | Named tests `Aci.PcmOutWalksItsDescriptorsAtTheSampleClockAndInterruptsOnCompletion` and `Aci.AnEightKibBufferPlaysOutInTheBandOfItsSampleCount` (42.6 to 42.8 ms). The rate equals the GP's 128 bytes per 1500 Hz frame. | [[ACI AC97]] |
| **Writing LVI while halted resumes from the prefetched index even when the value is unchanged.** The kernel re-arms its single 8 KiB buffer that way; empty descriptors complete at once. | 1 (model wrong) | A model that resumed only on a changed value left the single buffer stopped; named test `Aci.ReArmingTheSameLastValidIndexReplaysTheSingleBufferAndTheSpdifMirrorStaysSilent`. | [[ACI AC97]] |
| **The S/PDIF channel mirrors PCM out and reports no interrupt.** | 1 (model wrong) | Symptom: with an S/PDIF interrupt the kernel never acknowledged it and the line stormed; the same named test keeps it silent. | [[ACI AC97]] |
| CR.RR resets the channel (CIV, LVI, PIV zero, SR = DCH) and does not stick; the kernel polls it back to zero. | 2 + 1 | Named test `Aci.ChannelResetHaltsAndClearsAndTheGlobalStatusShowsTheCodecReady`. | [[ACI AC97]] |

## Documented, not yet confirmed by trace

These are known from a public page and used by the model, but no trace, band or test has shown them against hardware. They keep this label until one does.

| Fact | Source | Status | Explained on |
|---|---|---|---|
| The CPU's CPUID signature (family 6, model 8, stepping 10) and feature word. | 3 | The firmware boots with it; hardware comparison outstanding. | [[CPU and Fast Mode]] |
| The guest TSC runs at 733.333 MHz. | 3 | Scaling is requested from the hypervisor; calibrated wall-clock agreement not yet banded. | [[CPU and Fast Mode]] |
| The NV2A core clock (233.333 MHz) and the PTIMER numerator/denominator relation. | 3 | Used for the timeline conversion and timestamps; not compared with hardware. | [[NV2A GPU]] |
| The NV2A identity value (BOOT_0). | 3 | The firmware accepts the value. | [[NV2A GPU]] |
| The vertical-retrace window length (20 of 262 lines). | 1 (approximation) | Satisfies the kernel's poll; the real window has not been measured. | [[NV2A GPU]] |
| The ACPI PM timer rate (3.579545 MHz) and the meaning of the MCPX-specific PM registers (GPE enables and a toggled GPIO). | 2 + 1 (accesses only) | Registers stored and traced; semantics unknown. | [[MCPX Legacy Devices]] |
| SMC register values: tray state, AV pack encoding, interrupt reasons, and the meaning of the scratch flags. | 3 (xboxdevwiki, factory debug guide) | Read by the kernel; no kernel behaviour that depends on them has been seen. | [[SMBus SMC and EEPROM]] |
| ATA transfer timing (Ultra DMA mode 2 at 33 MB/s plus about 80 microseconds of command overhead). | 2 | Bounded from the public ATA tables; not measured on hardware. | [[IDE and Storage]] |
| The shadow-compare function numbering. | 3 (nxdk) and 4 (xemu) disagree on values 1 to 6 | The model uses xemu's order; neither reading confirmed by a hardware test. | [[NV2A GPU]] |
| The D3D colour byte order of vertex type 0, attribute numbers 5 to 8, the first texture-format field's context-DMA select, and the swizzle of non-square textures. | 3 + 4 | Used as documented; open until a pgraph test or a hardware image confirms them. | [[NV2A GPU]] |
| The DSP core clock (about 160 MHz) and the manual's cycle table (the core counts one cycle per word until it is applied). | 2 + 3 | Frame-time headroom is large, so the offline run cannot tell. | [[APU and DSP56300]] |
| ICH resume semantics, the S/PDIF interrupt bit position in GLOB_STA, and the console's S/PDIF control word. | 2 + 3 | Behaviour chosen to satisfy the kernel; not compared with hardware. | [[ACI AC97]] |
| The role of the NV2A's BAR2 and the placements of the functions that have no device yet. | 3 | Sized and relocatable; not used by the traced boot. | [[PCI and Memory Map]] |
