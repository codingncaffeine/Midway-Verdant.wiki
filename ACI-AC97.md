# ACI AC97

The audio codec interface (ACI, PCI 0:6.0) is the MCPX's AC'97 controller. It takes the stereo sample stream the APU's global processor writes into a FIFO ring in RAM and feeds it, through bus-master DMA, to the AC'97 codec. Its register layout follows the Intel ICH AC'97 controller, with the console's additions (a S/PDIF channel and a few control words). This page documents the controller as implemented, what the kernel does to it, and what is open.

## Placement

| Item | Value |
|---|---|
| PCI function | 0:6.0, device 0x01B1, class 0x040100, IRQ line 6 |
| BAR0 | I/O, 256 bytes: the codec mixer |
| BAR1 | I/O, 128 bytes: the bus master |
| BAR2 | Memory, 4 KiB: the same registers memory-mapped, mixer at +0x000 and bus master at +0x100 |

The kernel programs the interrupt controller's edge/level register so that IRQ 6 is level-triggered (observed). The model drives the line as a level.

## Register map (BAR2 offsets)

The bus master has one block per channel, at +0x100 plus the channel base:

| Channel | Base | Notes |
|---|---|---|
| PCM in | +0x00 | Present, not consumed |
| PCM out | +0x10 | The channel the boot animation uses |
| Microphone | +0x20 | Present, not consumed |
| S/PDIF out | +0x70 | The console's addition |

Per-channel registers (offsets within the channel block):

| Offset | Register | Behaviour |
|---|---|---|
| +0x00 | BDBAR | Physical address of the descriptor list |
| +0x04 | CIV | Current index value |
| +0x05 | LVI | Last valid index |
| +0x06 | SR | Status, 16 bits; bits 2-4 are write-one-to-clear |
| +0x08 | PICB | Position in the current buffer, computed from elapsed time |
| +0x0A | PIV | Prefetched index value |
| +0x0B | CR | Control: run (RPBM), reset (RR), and the interrupt enables LVBIE, FEIE, IOCE |

Global registers: GLOB_CNT at +0x12C (the kernel writes it once to release the cold reset), GLOB_STA at +0x130, and the codec access semaphore CAS at +0x134, which reads as free.

**GLOB_STA** reads with the codec-ready bit (bit 8) set, and carries the channel interrupt bits for PCM in, PCM out and microphone at bits 5, 6 and 7.

**Mixer.** The mixer registers at +0x000 are 16-bit codec registers, stored. A write to register 0x00 resets the codec; register 0x26 reads sections-ready in its low nibble. Master volume and PCM-out volume are accepted. Vendor-ID registers read zero.

### Status and control bits

Bit names are from the public ICH register description.

| SR bit | Name | Meaning |
|---|---|---|
| 0 | DCH | DMA controller halted |
| 1 | CELV | Current equals last valid |
| 2 | LVBCI | Last valid buffer completion interrupt (write one to clear) |
| 3 | BCIS | Buffer completion interrupt status, set by IOC (write one to clear) |
| 4 | FIFOE | FIFO error (write one to clear) |

| CR bit | Name | Meaning |
|---|---|---|
| 0 | RPBM | Run/pause bus master |
| 1 | RR | Reset registers (self-clearing) |
| 2 | LVBIE | Last valid buffer interrupt enable |
| 3 | IOCE | Interrupt on completion enable |
| 4 | FEIE | FIFO error interrupt enable |

The kernel's run value enables the bus master together with LVBIE, IOCE and FEIE, so every completion raises the line.

### How it fits with the APU

| Stage | Rate | Where |
|---|---|---|
| APU frame clock | 1500 per second | [[APU and DSP56300]] |
| Processor output | 32 stereo samples (128 bytes) per frame = 192,000 bytes per second; the EP writes 256 samples every eighth frame | FIFO 0 ring in RAM, 8 KiB |
| ACI consumption | 96,000 16-bit samples per second = 192,000 bytes per second | PCM out descriptor list |

The two rates are equal by construction, which is why the kernel can point the PCM out list at the very ring the processors write. The ring wraps every 42.67 ms. The controller plays the ring milliseconds behind where the encode processor writes it (every frame before the newest has finished), and it does not wait for the processors' frame in flight before it reads: the hardware runs the processors alongside the CPU too, so titles keep that lead.

## Descriptor lists

A list has 32 entries of two dwords: the buffer's physical address, then a control dword. In the control dword:

- bits 15:0 are the buffer's length in **16-bit samples** (so 0x1000 means 8 KiB),
- bit 31 is IOC (interrupt on completion),
- bit 30 is BUP (buffer underrun policy).

Samples are 16-bit stereo at 48 kHz, so the channel consumes **96,000 samples per second**. A 0x1000-sample buffer lasts 42.67 ms.

## Timing and behaviour

A buffer completes on the master timeline, one event per buffer, and the bus master reads it **as it plays it**, 32 samples at a time at the sample clock. The processors write the ring the controller is playing, so a copy taken when the buffer completes would stitch each 42 ms buffer together from two passes of the ring (the boot sound had about 28 clicks a second, a title's music hundreds). PICB is computed from the time elapsed in the current buffer.

- **IOC** sets BCIS in SR (and the interrupt follows if IOCE is enabled).
- **Last valid buffer.** When CIV equals LVI at a completion, the channel sets LVBCI and carries on: the MCPX's controller does not halt at the last valid buffer as the Intel and AMD controllers do. It continues through the list, empty descriptors completing at once, and back round to the first. The kernel depends on it: it programs one descriptor over the APU's 8 KiB output ring, never advances the last valid index while the boot sound plays, and only acknowledges the status. This is inferred from the kernel's behaviour and marked to verify on hardware.
- **Resume.** Writing LVI while a channel is halted resumes it from the prefetched index, **even when the value written is the same**. Empty descriptors (length zero) complete at once.
- **Reset.** CR.RR resets the channel: CIV, LVI and PIV go to zero, SR to DCH. The bit does not stick, so the kernel's poll for it returning to zero succeeds.
- **Interrupt.** The line is high when any channel has `(BCIS and IOCE) or (LVBCI and LVBIE) or (FIFOE and FEIE)`.
- **S/PDIF channel.** It mirrors PCM out (the same buffer) and reports **no interrupt**.
- **Samples** are handed to a sink callback as they are consumed; there is no resampling (48 kHz is native). The libretro core's sink collects them and each `retro_run` hands the frontend exactly the whole stereo frames the console played since the last call, with silence only while the PCM output is halted (and at most a quarter second kept if the frontend stops calling). `mv-retro-host --wav FILE` writes them as a 48 kHz stereo WAV.

## What the kernel does

Observed in the trace, in order:

1. Releases the cold reset (GLOB_CNT) and reads GLOB_STA expecting the codec to be ready; reads the access semaphore.
2. Powers the codec up through the mixer, resets the PCM out and S/PDIF channels and polls the reset bit back to zero.
3. Sets master and PCM-out volume.
4. Points PCM out and S/PDIF at their descriptor lists, writes a control word of the console's own to the S/PDIF channel, and sets CIV and LVI to zero.
5. Starts both channels with run, LVBIE, FEIE and IOCE.

Each list is **one entry**: one 8 KiB buffer, IOC and BUP set, which is exactly the GP's output FIFO 0 ring (see [[APU and DSP56300]]). LVI is 0, so it is a single buffer that the kernel re-arms by writing LVI again when the channel halts.

## Instruments

- `--trace aci` enables the controller's trace lines.
- The runner's end-of-run report counts the controller's register reads and writes.

## Tests

- `Aci.PcmOutWalksItsDescriptorsAtTheSampleClockAndInterruptsOnCompletion`
- `Aci.ChannelResetHaltsAndClearsAndTheGlobalStatusShowsTheCodecReady`
- `Aci.AnEightKibBufferPlaysOutInTheBandOfItsSampleCount`: the buffer completes within a band of 42.6 to 42.8 ms.
- `Aci.ReArmingTheSameLastValidIndexReplaysTheSingleBufferAndTheSpdifMirrorStaysSilent`

## What the traces taught

- The channel reset bits must self-clear, or the kernel polls forever.
- The S/PDIF channel must not interrupt. An early model gave it an interrupt the kernel never acknowledged, and the line stormed.
- Writing LVI with its current value while halted must resume the channel; a model that resumed only on a changed value left the single buffer stopped.

## Open items

- Sound output in the SDL shell: the window does not play the sink's samples; the libretro core is the audio path today.
- PCM in and microphone capture are not consumed.
- Documented, not yet confirmed by trace: the exact bit position of the S/PDIF interrupt in GLOB_STA, the resume semantics against the original ICH, the meaning of the console's S/PDIF control word, and codec identity registers.
- Pausing a channel (clearing run) drops the buffer in flight and restarts it when run is set again; this is a guess.

Provenance for each fact above: see [[Clean-Room Receipts]].
